# persistence backend deep-dive —— 持久化 seam 的落地

> 本文是 [01-session-log.md](./01-session-log.md)「持久化 seam」的展开。01 一篇一句话带过「`SessionPersistence` 抽象服务，两 backend（jsonl/sqlite），write-behind 缓冲，`session/flush` 每 turn end drain，崩溃恢复合成 `turn/end {reason:'interrupted'}`」；本文钻进**代码**，把 SD 契约、coordinator 编排、write-behind、preparations、两个 backend 的物理字节、zstd 帧、checkpoint 时机全部铺开。
>
> 一句话定位：session log 是「唯一事实来源」，persistence 是把它**落到 durable 介质**的那层。它不改动 log 的语义——只解决「什么时候写」「写到哪」「写崩了怎么恢复」。核心张力是**「append-only + 崩溃」**：怎么在不重写已提交事件的前提下，把一次中途断电留下的 torn tail 恢复成一个 balanced log。

---

## 0. 包地图（4 个包，18 个文件）

```
packages/session/
  session-persistence/           SD 契约 + coordinator + write-behind + preparations
    src/index.ts                 SessionPersistence 抽象服务（SD）+ 读/写 API 契约
    src/coordinator.ts           PersistenceCoordinator（backend-agnostic 编排）
    src/write-behind.ts          SessionWriteBehind（per-session 有界批量写）
    src/preparations.ts          SessionPreparations（冷读共享 + 独占 reservation + LRU）
    src/revision.ts              SessionPersistenceRevision（branded 不透明 token）
    src/invariant.ts             no-op（持久化正确性靠 backend round-trip + crash-tail 测试）
  session-persistence-jsonl/     文件 backend（一 session 一 append-only 文件，zstd 帧）
    src/index.ts                 JsonlSessionPersistence + PersistenceBackend<JsonlTornMarker>
    src/format.ts                路径消毒 + header line + SessionLogScanner + scanLog
    src/win32.ts                 Windows durable namespace（MoveFileExW WRITE_THROUGH）
    src/zstd.ts                  scanZstdFrames（不解压的帧扫描）+ compress/decompress
    src/zstd-private-decoder.ts  Node 私有同步解码器（优化）
    src/zstd-public-decoder.ts   public one-shot 回退
    src/invariant.ts             no-op
  session-persistence-sqlite/    行 backend（event→row 1:1，无独立 artifact）
    src/index.ts                 SqliteSessionPersistence + PersistenceBackend<number>
    src/schema.ts                DDL + openDatabase + scanRows（与 jsonl 同语义的 torn-tail）
    src/invariant.ts             no-op
  session-checkpoint-policy/     语义耐久检查点（何时 flush 的 policy）
    src/index.ts                 3 个 waterfall 检查点（llm/stream · tools/execute · agent/pre-step）
    src/invariant.ts             no-op
```

---

## 1. 这个 seam 的三角色 —— 多了一个「coordinator」

capability seam 的三角色（SD / Provider / Consumer）在这里有一个**关键变形**：Provider 角色被**再拆成两层**。

```
SD           SessionPersistence（抽象服务，读/写 API 契约）
              ↑ delegate
编排          PersistenceCoordinator（backend-agnostic：缓冲、串行化、cursor、adoption、崩溃修复排序、dispose）
              ↑ 调用
存储原语      PersistenceBackend<TornMarker>（6 个 durable 原语：loadStored / readStoredRevision /
              loadStoredFrom? / appendBatch / commitRepair / list + locate?/close?）
              ↑ 实现
两个 backend   jsonl（文件字节）  sqlite（行）
```

**为什么拆**：两个 backend 共享 ~95% 的写路径逻辑（per-id 串行、cursor 推进、legacy 拒绝、unknown-type 校验、live adoption、崩溃修复排序、dispose quiescence）。把这些塞进每个 backend 会重复。所以 coordinator 是「**backend-agnostic 的编排层**」，backend 只实现「我这一种介质的 6 个 durable 原语」，其余全部下沉。

`PersistenceBackend<TornMarker>` 是**泛型在 torn-marker 上**的——jsonl 的 torn marker 是 `{truncateTo: number, recoveredEvents: SessionEvent[]}`（字节 offset + 从残缺帧里抢救出的完整事件），sqlite 的 torn marker 是 `number`（从哪个 seq 开始删）。coordinator 把它当**完全不透明**的 token 在 `loadStored` 和 `commitRepair` 之间 round-trip，不读内容。

---

## 2. SD 契约（session-persistence/src/index.ts）

`SessionPersistence extends Service`，`super(ctx, 'sessionPersistence')`。公开 API 有 8 个方法，**读路径和写路径的语义边界写得极其精确**：

| 方法 | 语义边界 |
|---|---|
| `locate(meta)` | backend 的独立本地 artifact 位置（**不读/不建/flush/不 materialize**）。sqlite 返回 `undefined` |
| `supportsRawArtifacts` | 是否暴露逐 session 的 verbatim raw artifact（jsonl `true` / sqlite `false`） |
| `create(meta)` | 注册元数据。**可 lazy materialize**——建了但没 append 的 session 不在 `list` 里（abandoned 不留下任何东西） |
| `append(id, events)` | 持久化一个 contiguous batch。**resolve 即 durable**。first event 的 seq 必须等于 stored next-seq |
| `prepare(id)` | resume 用的「精确未发布 Session」；dispose 释放未发布 reservation |
| `load(id)` | 读 immutable balanced 逻辑视图，**提交所需的 cold recovery**（合成缺失 closers，只丢 torn 尾） |
| `inspect(id)` | 读 immutable 逻辑视图，**不提交 recovery 不 publish**（cold torn 尾在内存里合成 closers，物理尾不动） |
| `readFrom(id, fromSeq)` | 从 fromSeq 起读的 detached 物理 suffix 读（read-model 从 watermark 续读） |
| `list()` / `listSnapshots()` | 元数据 listing（不 parse 全 log）；后者多带一个 cheap revision |

**三个关键区分**（这些是「读」的语义精度，不在 session-log 那层）：

1. **`load` vs `inspect`**：`load` **提交**崩溃修复（把合成 closers 写盘），`inspect` **只借**（torn 尾在内存合成，物理字节不动）。前者给 resume，后者给「看一眼」。
2. **`prepare` vs `load`**：`prepare` 返回**独占的未发布 `Session`**（有 reservation，可被 `dispose` 释放），`load` 只返回 `SessionInspection`（不可变 header + events）。
3. **`readFrom` 是 detached suffix read**：no preparation cache、no torn-tail 截断、no 合成 closers、no coordinator state 发布。它是「**read-model 从 watermark 续读**」的原语（projection cache 只折 checkpoint 之后的尾巴）。

`revision`（revision.ts）是一个 `Branded<'SessionPersistenceRevision'>`——**backend 拥有的不透明 token，既标识一个 storage source，又标识该 log 的一个 revision**。它让「轻量观察」（`listSnapshots`）不必 parse 全 log 就能比较「这个 log 变了没」。

---

## 3. coordinator —— 写路径编排（coordinator.ts）

### 3.1 两个 in-memory 结构 + per-id 串行链

```ts
private states = new Map<SessionId, SessionState>()      // keyed by session id（NOT live Session）
private live   = new Map<Session, LiveSessionState>()     // keyed by 精确的 live Session
private retirements = new Map<SessionId, Promise<void>>() // 已 dispose、尾巴还在 drain 的
private chains   = new Map<SessionId, Promise<unknown>>() // per-id 串行链
```

`SessionState` 是 per-session 写状态：`{ meta, cursor(下一个要 append 的 seq), materialized(懒建是否已产 durable artifact), owner?(live Session) }`。**`materialized` 区分「未用的 id」和「已持久化的 collision」**（reclaim 逻辑靠它）。

### 3.2 `serialize` —— per-id 串行的核心

```ts
private serialize<T>(id, op, signal?): Promise<T> {
  const prior = this.chains.get(id) ?? Promise.resolve()
  const next = prior.then(run, run)          // run 无论 prior 成败都跑（error 不毒链）
  const tail = next.then(() => undefined, () => undefined)
  this.chains.set(id, tail)                   // 吞掉 rejection，只为下一个 waiter 保链
  void tail.then(() => { if (this.chains.get(id) === tail) this.chains.delete(id) })
  return signal === undefined ? next : observeQueuedAbort(next, signal, () => started)
}
```

**每 session id 一条 promise 链**，同一 id 的并发 flush / flush-race-load 永远不 interleave 存储写。两条纪律：**(1) 串行化公开方法绝不能互调（死锁）**——它们调 unserialized 的 `*Core` helper；**(2) error 不毒链**——一个 op 失败，链还活着，下一个 waiter 照跑（caller 通过 `next` 看到真实 rejection）。

### 3.3 append 时序（写路径的最热路径）

```ts
async append(id, events) {
  const batch = snapshotJsonValue(events)      // ① 单遍 lossless-JSON 校验 + 快照（防 TOCTOU）
  if (batch === undefined) throw '...non-JSON...'
  return this.serialize(id, () => this.appendCore(id, batch))
}

private async appendCore(id, events) {
  assertSupportedEvents(events, id)           // ② 拒绝 retired 词汇（request/header-delta / mode/set / fallback）
  if (events.length === 0) return
  this.preparations.assertWritable(id)        // ③ 未发布 reservation 独占时拒写
  let state = this.states.get(id)
  if (state === undefined) state = await this.adopt(id)   // ④ 不在内存 → adopt（读盘 + 修复 + 建 state）
  for (const [i, event] of events.entries())  // ⑤ 连续性契约
    if (event.seq !== state.cursor + i) throw `...seq mismatch...`
  await this.backend.appendBatch(state.meta, events, state.materialized)  // ⑥ durable 写 = 事务
  state.materialized = true                    // ⑦ 提交后立刻标记 + 推进 cursor
  state.cursor += events.length
  this.preparations.invalidate(id)             // ⑧ 让缓存 preparation 失效
}
```

**关键决策**：

- **① 在 serialize 之前**做快照（注释明确）：`snapshotJsonValue` 单遍读每个属性，stateful getter 不能给 validation 一个值、给 persist 另一个值。`check 之后 structuredClone` 会重读 accessor，把 exotic 值 sanitize 成看似合法的 record——单遍 materializer 让「被检查的值」就是「被持久化的值」。
- **unknown-type guard 只在 read 侧**（`assertEventsSupported` 在 load，不在 append）：append 时拒绝 unknown type 会让 live session 的 durability 半路卡死——**「下次 load 响亮拒绝」比「写卡死」便宜**（这是 session-log-version-mechanism Agent Note 里明确 owned 的 trade-off）。
- **legacy-shape 拒绝在共享边界**（`appendCore` 也跑 `assertSupportedEvents`）：一个 stale JS plugin 不能持久化一个 backend 拒绝 load 的 retired shape。

### 3.4 崩溃修复排序（prepareCore → commitPrepared）

```ts
prepareCore(id):
  stored = backend.loadStored(id)
  assertStoredId(id, meta); assertVersion(meta)
  storedEvents = adoptStoredEvents(events, id)        // legacy upgrade + snapshot
  closers = interruptedTurnClosers(storedEvents)      // 合成缺失 closers（见 session-log repair）
  balanced = [...storedEvents, ...closers]
  session = ctx.sessions.prepare(id, { seed: balanced, meta, seedSource: 'persistence' })
  inspection = freeze({ meta: session.header, events: freeze(balanced) })
  return { inspection, session, revision, sessionLength, tornMarker, closers }

commitPrepared(source):
  if (!await isPreparedSourceCurrent(source)) return undefined   // ① revision 仍 current？
  if (source.tornMarker !== undefined || source.closers.length > 0) {
    await backend.commitRepair(meta, tornMarker, closers)        // ② 修复改变 durable revision
    return undefined                                             //     → reload，不把旧内存视图关联到新 revision
  }
  // ③ 无修复 → 建 ownerless durable state（cursor = inspection.events.length）
  state = existing ?? { meta, cursor, materialized: true }
  state.cursor = cursor; state.materialized = true
  this.states.set(id, state)
  return { source, state }
```

**`revision retry` 收敛**：`prepare`/`load`/`inspect` 都是 `for(;;)` 循环——`isPreparedSourceCurrent` 用一个 `readStoredRevision` 确认「读到的东西还没被别人改」。若修复本身改了 revision（`commitRepair`），就 `return undefined` 让外层重新 load，**把新修的 graph 和新的 revision 关联**，而不是把旧内存视图贴上错误的新 revision。外部持续 writer 可能延迟收敛（注释明说）。

**`preparation` 的冻结语义**：`backend.loadStored` 返回的每个 header/event graph 必须 fresh、互相 unaliased、backend 不 retain——因为 preparation **原地 freeze 并 publish 它们**。

### 3.5 live adoption —— onCreated 的 4 个 case

`session/created` 触发 `initFor(session)`，最终到 `onCreated`，按「backend 是否 track 这个 id + artifact 是否存在」分 4 个 case：

1. **已 track** → no-op（或 ownerless state 被 first live session claim，**条件是 cwd scope 和 seed 都 match**；否则 collision）
2. **未 track，artifact 存在且是同 cwd 的 seq-aligned prefix** → `adoptLivePrefix`：truncate torn tail（**不合成 closers**——live Session 还是 authority，可能稍后 append 真的 step/turn end），绑定 owner，持久化 live suffix
3. **未 track，artifact 存在但不同 cwd 或不是 prefix** → **REJECT（collision）**
4. **未 track，无 artifact** → 全新 session：`createCore`（lazy）注册 meta + 持久化 seed 一次

**`adoptLivePrefix` 与 cold repair 的关键区别**：HMR/reload 时 live Session 还活着，是 authority——所以只 truncate torn tail（`commitRepair(meta, tornMarker, [])`），**不把 open turn 当 interrupted 闭合**。cold load 才会合成 closers。这是「崩溃恢复的对象是「已死的 session」还是「还活着的 session」」的分水岭。

`seedCoversPrefix`：`JSON.stringify` 逐事件比——live session 的 seed 是否精确复现已持久化的 prefix。claim 前必须过这关，否则「一个新 session 复用了 id，会把 leading events 当成已写过滤掉」。

### 3.6 dispose 的 quiescence 顺序

```ts
ctx.effect(() => async () => {
  const errors = await settledErrors([...this.live.keys()].map(s => this.flush(s)))  // ① flush 所有 live
  while (this.chains.size > 0) await Promise.allSettled([...this.chains.values()])   // ② 等所有串行链排空
  if (errors.length > 0) throw new AggregateError(errors, `${name} dispose failed`)
  await this.backend.close?.()                                                        // ③ 最后关 backend
}, `${backend.name} write path`)
```

**disposer 在 listeners 之前注册**——Cordis 逆序 teardown，所以「event admission 关闭」先于「这个 final drain 达到 quiescence 并关 backend」。close 失败只加 teardown context，不 mask 已经 capture 的 drain AggregateError。

---

## 4. write-behind —— 有界批量写（write-behind.ts）

`SessionWriteBehind` 是 per-session 的 pending 事件 + 固定 batching deadline + active write + failure retention + quiescence barrier。

```ts
private pending: SessionEvent[] = []
private timer: ReturnType<typeof setTimeout> | undefined
private active: Promise<void> | undefined     // 当前 active write
private barrier: Promise<void> | undefined    // flush 的 quiescence barrier
private deadlineExpired = false               // active write 超预算
private automaticPaused = false               // 失败后自动路径暂停
```

**几个机制细节**：

- **`enqueue` 是 `structuredClone(event)`**：copy 一份 frozen live event 到 persistence-owned queue，独立于 producer。
- **固定 deadline**（`maxDelayMs`，默认 200ms）：队列 idle 收到第一个事件时 `armTimer`；deadline 到 → `onDeadline`。**若 active write 已跑，记 `deadlineExpired = true`**，active 结束后 `continueAutomatic` 立刻再写（**「超预算的 active write 用完了一次 budget」**）。
- **`flush` 是 barrier**：`cancelAutomaticWait` + 建 barrier + drain。**并发 flush 者 join 同一个 barrier**。barrier 在「观察到空队列的同一个 job 里」被 close 掉再 resolve caller——这样之后的 enqueue 会开自己的 window，而不是 stranded 在一个已 settle 的 barrier 后面。
- **失败 retention**：`startWrite` 失败时 `this.pending = batch.concat(this.pending)`——**按序保留 batch**，然后 `automaticPaused = true`（后台自动写暂停，等 flush 重试），`reportBackgroundFailure` 打 warn（不 reject producer）。`flush` 的 durable retry 失败会 reject。
- **`startWrite` 的 batch 是 `splice(0)` 稳定前缀**：取出 pending 全部作为 batch，write 期间新 enqueue 的进新 pending，不污染在写的那批。

---

## 5. preparations —— 冷读共享 + 独占 reservation（preparations.ts）

`SessionPreparations` 是「一个 coordinator 的冷读共享池」，状态机是 `loading → ready → committing → reserved`。

```ts
type PreparationPhase = 'loading' | 'ready' | 'committing' | 'reserved'
interface PreparationEntry<Source, CommitState> {
  id, result: Promise<Source>, phase,
  source?, reservation?, reservationSettled?, settleReservation?
}
```

**机制**：

- **共享 in-flight 读**：`entryFor` 用 `Promise.withResolvers` 建 deferred，同一 id 的并发 `inspect`/`reserve` await 同一个 `entry.result`。`load()` 立刻开始（`entryFor` 内 `loading = load()`）——注释：**「start immediately so a same-tick serialized append queues behind this read」**。
- **独占 reservation**：`reserve` 等 result 就绪 → 循环等到 phase 变成 `ready`（committing/reserved 时 await `reservationSettled`）→ 设 phase `committing` → 跑 `commit(source)`（可能触发 durable repair）→ 成功设 `reserved`。
- **LRU 驱逐**：`touch` 把 entry 移到 Map 尾（Map 保序），`ready` 数超 `capacity`（默认 5）时驱逐最老的 `ready`。
- **`invalidate` / `assertWritable`**：append 后 `invalidate(id)` 让缓存失效；`committing`/`reserved` 阶段 `assertWritable` 拒写（未发布 reservation 独占）。
- **`reservationFor` 是「精确 Session」匹配**：resume 发布时验 `entry.source?.session === session`，别名 Session 拒绝。
- **`observeQueuedAbort`**：给 queued observer 一个 prompt cancellation 视图，但**不取消共享 work**（shared operation 的 settle 仍是权威）。

---

## 6. JSONL backend —— 一 session 一文件，zstd 帧（session-persistence-jsonl）

### 6.1 路径与文件布局（format.ts）

```
root/
  <projectKey(cwd)>/          # human-navigable 项目目录（--slug--，251 字符截断）
    <encodeSegment(id)>/      # session 目录
      session.jsonl.zstd       # 或 session.jsonl（compression='none'）
```

**`encodeSegment`**：因为 `SessionId` 是 **unvalidated branded string**，进路径前必须编码。`~XXXX` escape 掉所有不安全 code unit（`../`、绝对路径、NUL、separator、lone surrogate），**injective over ALL UTF-16 strings**——安全字符原样，`.`/`..` 特判成 `~002E`/`~002E~002E` 防 traversal。

**`projectKey`**：separator/`:` 变 `-`，不安全 unit 用同样 `~XXXX`，**intentionally lossy**（人眼可读的惯例），`--slug.slice(0, 251)--`。

**header line**：第一个 JSONL record 是 `type:'session'` tagged 的 header——reader 靠 `type` 区分 header 和 event 行。`delegationDepth` 默认 `0`（`?? 0`），可选字段 absent 时省略（**从不 null**）。

**`refuseForeignFormatVersion`**：在 `parseHeaderRecord` 里，**在验证当前 header shape 之前**就查 version——future format 可能根本不满足今天的结构检查，用户必须看到「升级 harness」，永远不是「corrupt」。

### 6.2 zstd 帧容器（zstd.ts）

**一个 durable batch = 一个独立的 checksummed zstd frame**。header 和 body 各一个 frame（`encodeMaterialization` 用 `Buffer.concat([headerFrame, eventFrame])`）。append 时每个 batch 一个 frame。

**`scanZstdFrames`**：**不解压**地扫描 concatenated 帧——读 magic（`0xFD2FB528`）、descriptor、single-segment/dictionary/content-size、逐 block header，算出每个完整帧的 `[start, end)`，EOF 打断最后一帧时返回 `tornStart`。**这是「恢复」的前提**：先结构上定位完整帧和残缺帧的边界，再决定 truncate 到哪、抢救什么。

**两个 decoder**（`createZstdFrameDecoder` 选择）：
- **`NodePrivateZstdFrameDecoder`**（优化）：Node 22/24/26 的私有 `_handle.writeSync` 同步解码，复用 native context + output chunk 跨帧。`privateZstdStream` 先 probe 私有 shape（`_handle`、`_writeState` 是 Uint32Array、`_defaultFlushFlag`、`kError` symbol），不兼容就拒绝优化。
- **`PublicZstdFrameDecoder`**（回退）：纯 one-shot `zstdDecompressSync` 每帧。

**`decompressZstdPrefix`**：用 `ZSTD_e_flush`（`finishFlush`）从**已知残缺帧**里抢救出已可用的 plaintext——suppress final-frame/checksum completion。

### 6.3 读的 revision-stable loop

`readStableFile`：`stat → readFile → stat`，两次 `fileRevision`（`dev:ino:size:mtimeNs:ctimeNs`）相等才返回——否则重试。**writer 在 stat 和 readFile 之间 append 会得到 torn physical file**，所以循环直到 revision 稳定。

### 6.4 torn-tail 恢复（readZstdPrefix）

```
scanZstdFrames(buffer) → { frames, tornStart }
decoder.decode(buffer, frames) → 逐帧 plaintext → SessionLogScanner.write()
scanner.checkpoint() → 完整帧里不能有 torn JSONL record（否则 corrupt）
tornStart !== undefined → decompressZstdPrefix(torn 帧) → scanner.write(recovered)
tornMarker = { truncateTo: tornStart, recoveredEvents: 抢救出的完整事件 }
```

**`SessionLogScanner`**：增量扫描完整 JSONL record——newline 搜索和 byte offset 留在 raw buffer 上，只有完整 record 才 decode UTF-8；跨写 fragments 要 copy（decoder 可能 reuse output buffer）。`consumeEventLine` 里 `decodeStorageRecord`（chunk-rows 的 pack 解码，见 session-log），seq 不连续 → issue（committed region 里 throw，tail 里 tolerate）。

**关键：`ZSTD_DECODE_YIELD_INTERVAL_MS = 500`**——每 500ms `scheduler.yield()` 让出 event loop（frame-boundary 的 yield，一个 frame 仍是不分片的同步 decode），避免大 log decode 阻塞。

### 6.5 写的 crash-safety 三连（materialize + appendLines + repair）

**materialize**（首写，lazy）：
```
mkdir(root) → syncDir → mkdir(project) → syncDir → mkdir(dir) → syncDir
rejectExistingLog(finalPath)              # TOCTOU backstop
tmp = writeSyncedTempFile（open 'wx' 0o600 + writeFile + sync）
link(tmp, finalPath)                       # NOT rename()！
syncDir(dir)                               # 新 link 要 crash-durable 必须 fsync parent dir
rm(tmp)                                    # best-effort，失败不 reject
```

**为什么 `link()+unlink()` 而不是 `rename()`**：`link` 在 final path 已存在时 `EEXIST` 失败——**两个进程并发 materialize 同一 id 不能互相 clobber**；`rename` 会静默 overwrite。

**appendLines**（后续 append）：
```ts
open(path, 'a')
{ size: before } = stat()
writeFile(content); sync()
// 失败 → close + rollbackAppend（truncate 回 before）+ sync
```

**失败 rollback 的深层原因**：append 失败时若留着部分 bytes，**cursor 没推进但磁盘上多了半行**——retry 同 batch 会产生 duplicate seq。所以 `rollbackAppend` truncate 回 `before`，保持「磁盘 size = cursor」。

**repair**（torn tail truncate）：`truncate(path, offset)` + `sync`。

### 6.6 Windows durable namespace（win32.ts）

POSIX 靠「建目录 entry + fsync parent dir」发布新文件；**Windows 没有这个 fsync 契约**（Node 不暴露）。所以 Windows 用 native `MoveFileExW(..., MOVEFILE_WRITE_THROUGH)`：

```ts
moveFileExW(toNamespacedPath(existing), toNamespacedPath(replacement), MOVEFILE_WRITE_THROUGH)
```

**no replacement、no cross-volume copy fallback**（不设 `MOVEFILE_COPY_ALLOWED`）。`ensureDurableDirectoryWin32`：每个缺失目录先建 random staging sibling（`mkdtemp('.dsh-mkdir-')`），再 `MoveFileExW` 到 final name——race 时验 winner 是 directory 才 accept。Koffi 懒加载（非 Windows 进程永不 load）。

---

## 7. SQLite backend —— 行存储（session-persistence-sqlite）

### 7.1 三个 STRICT 表（schema.ts）

```sql
persistence_state(singleton=1, store_id)      -- store identity
sessions(id PK, version, created_at, cwd, parent_session, seed_length,
         origin, delegation_depth, agent_preset, incarnation, revision)
events(session_id FK, seq, type, time, data, source_event_seqs,
       surface_op, ignorable, PRIMARY KEY(session_id, seq))
```

- **`SCHEMA_VERSION = 15`**（breaking table-layout change 才 bump，与 session 自己的 `version`——event 词汇版本——正交）。
- **`application_id = 0x44534850`**：防「不相关的数据库」被 persistence 写入。
- **`sessions` 行的存在 = materialization 信号**：只有 first `append` 写它（lazy），建了没 append 的 session 没行 → 不在 `list`，与 jsonl「无文件直到首 append」镜像。
- **`incarnation`**：log materialize 时 assign 的 stable identity；**`revision`**：每个 mutating transaction `+1` 的 monotonic token。
- **`journal_mode`**：`wal` 默认（recorded durability model）；rollback-journal 模式（`delete`/`truncate`/`persist`）给 WAL 的 shared-memory 文件不工作的 filesystem（network mounts）；**`memory`/`off` 排除**——丢掉 journal durability 会静默违背 backend 承诺。
- **`openDatabase` 用 `BEGIN IMMEDIATE`**：持写锁 validate `user_version`/`application_id`/object count，防另一连接在 inspection 和 init 之间改 schema ownership。空库（`user_version=0`）初始化，非空不 versioned 的库和任何非 current version **拒绝**（不 in-place migrate）。

### 7.2 行映射（1:1 event→row）

`rowToEvent` 用 spread 让 surface 字段**只在声明它的 variant 上出现**（条件字段，呼应 session-log 的 discriminated union）；`envelopeBindings` 把 `sourceEventSeqs`/`surfaceOp` JSON.stringify 进 nullable TEXT 列，`ignorable` 是 nullable INTEGER。

**`storeIdentity`**：`file:{dev}:{ino}:{birthtimeNs}:store:{store_id}`（`:` 里是 `memory:store:{store_id}`）。`sqliteRevision = storeIdentity:incarnation:revision`。

### 7.3 torn-tail 与 jsonl **同语义**（scanRows）

sqlite 的崩溃恢复语义**刻意与 jsonl 对齐**（schema.ts 注释明说）。`scanRows` 两 pass：

1. **pass 1** 逐行 `rowToEvent`，parse 失败的 row 是「hole」（`data` 是 corrupt JSON，但 seq/type 列总在）。
2. **找最后一个 `turn/end`**（从后往前扫）。
3. **preserve contiguous prefix**：`i <= lastTurnEnd` 里的 hole 或 seq gap → **committed corruption，throw**；`lastTurnEnd` 之后的 → **torn tail，stop + tolerate**。
4. `preserved.length < rows.length` → `tornFrom = base + preserved.length`（**物理 delete 的起点**）。

**一个完整 interrupted turn 保留**（crash mid-turn 的已写 rows 在 prefix 里，合成 closers 补全）——与 jsonl「保留 committed bytes + 合成 closers」同构。

### 7.4 appendBatch / commitRepair 是「一个事务」

- **`appendBatch`**：`BEGIN → (lazy 时 writeRow) → 逐 event INSERT → UPDATE revision+1 → COMMIT`。**materialize-write 和 first event batch 原子 commit**——crash 在两者之间不能留下「materialized 但空」的 session（这是 coordinator 契约里明写的要求）。mid-batch 失败（duplicate seq 的 UNIQUE violation）→ ROLLBACK，stored log 不动。
- **`commitRepair`**：`BEGIN → DELETE seq>=tornMarker → INSERT closers → UPDATE revision+1 → COMMIT`。**与 jsonl 不同**——jsonl 是「truncate-then-append 两步 fsync」（契约不要求原子），sqlite 是**一个事务原子**。
- **`loadStoredFrom`**：sqlite 有 seek-capable suffix read（`SELECT ... WHERE seq >= fromSeq`），read 随 suffix 缩放，不读全 log。jsonl 无此 hook，coordinator 回退到读全 prefix 再 skip。

---

## 8. checkpoint-policy —— 「什么时候 flush」的语义 policy

`session-checkpoint-policy` 是**独立 plugin**（`inject: ['llm', 'sessionPersistence', 'sessions', 'tools']`），把「semantic durability checkpoint」放在 3 个 waterfall 边界，**fail-closed**（downstream adapter/tool body 不调用）：

```ts
ctx.on('llm/stream', (options, next) => {
  // sessionId 无 / session 不在 → 直接 next
  return session === undefined ? next() : afterCheckpoint(ctx, session, next)
})
// afterCheckpoint: 先 await ctx.sessions.flush(session)，再 yield* next()

ctx.on('tools/execute', async (exec, next) => {
  // 只对 top-level（exec.agent 有、parent 无）——nested dispatch 复用 outer call
  if (exec.agent === undefined || exec.parent !== undefined) return next()
  await ctx.sessions.flush(exec.agent.session)
  if (exec.signal.aborted) return abortedBeforeDispatchResult()   // flush 后才发现 aborted → 合成 result
  return next()
})

ctx.on('agent/pre-step', async ({ agent }, next) => {
  await ctx.sessions.flush(agent.session)   // 每个 request 前 persist 前一步提交的
  return next()
})
```

**语义**：
- **模型请求前**：delay 下游 stream 构造，直到「complete logged request prefix 已 durable」——**checkpoint rejection 阻止 adapter dispatch**。
- **工具副作用前**：top-level tool 在执行 body 前 flush 已记录的 call。flush 后若 signal 已 aborted，返回 `abortedBeforeDispatchResult()`（canonical「abort 在 dispatch 前」结果）。
- **下一步前**：`agent/pre-step` persist 前一步 committed 的一切（第一个 step 的 call 是 no-op，因为还没有 prompt intake）。

**与 write-behind 的关系**：write-behind 是「批量 + 延迟」，checkpoint-policy 是「**在哪几个语义边界上强制 flush**」。默认 200ms 的 batching 窗口 + 明确的 flush 点 = 既不每个 event 同步写（慢），也不无限缓冲（数据丢失窗口）。

---

## 9. 跨层洞察

1. **「Provider 拆成 backend + coordinator」是 capability seam 三角色的递归**：seam = SD + Provider + Consumer；当 Provider 内部有两个实现共享 95% 逻辑时，Provider 再拆成「编排（coordinator）+ 存储原语（backend）」。泛型 torn-marker 是「coordinator 不认识物理编码」的精确表达——它 round-trip 一个不透明 token，让 jsonl 的「字节 offset」和 sqlite 的「seq」在同一编排下共存。

2. **「durable write 即事务」是统一的心智模型**：coordinator 里 `appendBatch` 之后才 `materialized = true; cursor += N`；sqlite 里写 row + INSERT 一个事务；jsonl 里 temp-write + fsync + link 是原子发布。**内存状态只在 durable commit 之后推进**——所以任何时刻「cursor」精确等于「磁盘上已确认的字节/行数」。

3. **torn-tail 的「preserve complete, truncate torn」是两 backend 刻意对齐的语义**：jsonl 靠「frame 边界 + scanner 的 committedBytes」，sqlite 靠「最后一个 turn/end 的 seq」。二者都保留「完整的中断 turn」，只丢「残缺的最后一条记录」。这是 §〇 说的「**不 truncate 已提交事件，合成 closers**」在两个介质上的同构实现。

4. **revision 是「读的不变量」而非「写的结果」**：revision 标识「一个 detached prefix」，`readStableFile` 的 stat→read→stat 循环、`isPreparedSourceCurrent` 的 read-back、`prepare/load` 的 `for(;;)` retry——都是「读要稳定地对应一个 revision」的机制。**外部持续 writer 会让收敛延迟，但不破坏正确性**（注释反复强调）。

5. **fail-closed 从 session-log 一路贯穿到介质层**：session-log 的 `ignorable`/version refusal，到 coordinator 的 unknown-type 拒绝、legacy 词汇拒绝、`assertStoredId`/`assertVersion`，到 jsonl 的 `refuseForeignFormatVersion`（在 shape 校验前）、encoding-mismatch 拒绝、`link()` 不 overwrite，到 sqlite 的 `application_id` 校验、`user_version` 拒绝、`memory/off` journal 排除。**每一层都是「宁可拒绝，不可静默错读/错写」**。

6. **append 失败 rollback（jsonl `rollbackAppend`）是「cursor 与字节对齐」的物理保障**：append-only 介质上，部分写 + 不 rollback = 磁盘 size > cursor，retry 同 batch 会 duplicate seq。所以「失败就 truncate 回 before」不是整洁问题，是「append-only + 可重试」的**正确性前提**。

---

## 源文件索引

| 概念 | 文件 |
|---|---|
| SD 契约（SessionPersistence 抽象服务） | `packages/session/session-persistence/src/index.ts` |
| 编排（coordinator：串行链/append/adoption/修复/dispose） | `packages/session/session-persistence/src/coordinator.ts` |
| 批量写（write-behind） | `packages/session/session-persistence/src/write-behind.ts` |
| 冷读共享 + reservation + LRU | `packages/session/session-persistence/src/preparations.ts` |
| 不透明 revision token | `packages/session/session-persistence/src/revision.ts` |
| jsonl backend + torn marker | `packages/session/session-persistence-jsonl/src/index.ts` |
| 路径消毒 / header line / scanner | `packages/session/session-persistence-jsonl/src/format.ts` |
| Windows durable namespace | `packages/session/session-persistence-jsonl/src/win32.ts` |
| zstd 帧扫描 / 压缩 / 抢救 | `packages/session/session-persistence-jsonl/src/zstd.ts` |
| 私有同步解码器 | `packages/session/session-persistence-jsonl/src/zstd-private-decoder.ts` |
| public 解码回退 | `packages/session/session-persistence-jsonl/src/zstd-public-decoder.ts` |
| sqlite backend + torn marker（seq） | `packages/session/session-persistence-sqlite/src/index.ts` |
| DDL / openDatabase / scanRows | `packages/session/session-persistence-sqlite/src/schema.ts` |
| 语义耐久检查点 | `packages/session/session-checkpoint-policy/src/index.ts` |

---

> 持久化 seam 挖穿。它回答了「session log 怎么落盘」：coordinator 管「何时 + 顺序」，backend 管「哪种介质 + 字节」，checkpoint-policy 管「在哪几个语义边界上强制 flush」。崩溃恢复的「preserve complete / truncate torn / 合成 closers」在两个介质上同构实现。
>
> 至此，§〇 session log + 本文的持久化落地，把「唯一事实来源」从内存到磁盘的完整链路都记录在案。地图上还没单独 deep-dive 的大块，还剩 spine 的**上半段**（system-prompt / tools / agent / agent-loop / llm）——那是「每次 AI 调用」的必经路径，和「Model-visible ⟺ logged」不变量守在最核心的地方。
