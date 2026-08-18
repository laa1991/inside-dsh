# session log deep-dive —— 事件溯源地基（唯一事实来源）

> 本文是 [01-session-log.md](./01-session-log.md)（事件溯源地基）的展开。01 一篇已经把**概念**讲得很全（三态投影、Surface 机制、请求可重建、version refusal、fork/resume、持久化 seam）；本文钻进**代码**，把每个文件的具体函数、字段、校验、时序铺开。
>
> 一句话定位：`Session` 是 append-only 的 typed `SessionEvent` log，agent 完整交互历史的**唯一事实来源**。LLM message history 是**派生**的（`deriveMessages()`），从不单独存储；replay/fork = 用已有 log 做 seed。持久化是姊妹问题（见 persistence），本文聚焦「log 本身的机制」。

---

## 0. 文件地图（10 个文件）

```
packages/core/session/src/
  types.ts            SessionEvent / SessionHeader / SessionEventMap / SurfaceOp / TurnEndReasonMap
  surface.ts          deriveEventMessage（per-node 投影）+ SurfaceManager（增量 fold）+ 全套校验
  index.ts            Session 类 + SessionStore（append 时序 + 三段事务 + fork）
  json.ts             lossless-JSON 校验 + 单遍快照（isJsonValue / snapshotJsonValue）
  known-event-types.ts  生成的 KNOWN_SESSION_EVENT_TYPES 全集（~45 个）
  preparation.ts      SessionPreparation（未发布 Session 的所有权）
  request-header.ts   EpochHeader 的 canonicalHeader / headerEquals / foldRequestHeader
  chunk-rows.ts       assistant/chunk delta run 的 lossless 存储打包（~56× 压缩）
  repair.ts           interruptedTurnClosers（崩溃尾巴的合成闭合）
  invariant.ts        session-invariant companion（两阶段关系校验）
```

---

## 1. `SessionEvent` 结构（types.ts）—— 真 discriminated union

### 1.1 结构本体：mapped type over `SessionEventType`

```ts
export type SessionEvent<T extends SessionEventType = SessionEventType> = {
  [K in SessionEventType]: {
    type: K
    seq: number     // 单调 = log.length（含 chunk，可 verbatim 持久化）
    time: number    // epoch ms
    data: SessionEventMap[K]
    ignorable?: true
  } & (K extends SurfaceEventType ? {
    sourceEventSeqs?: number[]
    surfaceOp?: SurfaceOp
  } : object)
}[T]
```

**这是「真 discriminated union over `type`」**——不是独立的 `type`/`data` union。所以 `switch(event.type)` 窄化 `event.data` **无 cast**。`sourceEventSeqs`/`surfaceOp` 是**条件字段**：用 `K extends SurfaceEventType ? {...} : object` 让这两个字段**只在 Surface 变体上存在**——compiler 在 `append()` call site 强制（见 §4 的 `append` 签名）。

### 1.2 `ignorable?: true` —— fail-closed 扩展钩子

```ts
ignorable?: true
```

语义：reader 遇到**不认识的 `type`** 且**无此标记** → **refuse（拒绝重建）而非静默跳过**，因为「不认识的 required event 可能改变 log 其余部分的解释」。writer 只在「纯信息性记录，丢失不影响重建」时设 `true`。**默认 required**——忘标一个 marker 只会 over-refuse（不便），而不会静默 resume 一个被掏空的 session。

### 1.3 `SurfaceOp` —— append 还是 replace

```ts
export type SurfaceOp =
  | 'append'
  | { op: 'replace'; start: number; end: number }   // start/end 是 inclusive 的 surface node seq
```

`SurfaceIntent{surfaceOp, sourceEventSeqs?}` 是 append 时传入的 surface 放置意图。`sourceEventSeqs` 完整列出「本事件 cites 的已知 source-event seqs」；`assistant/message` 可用「present 的空数组」表示「已知空 provider stream」，其余 surface event 若 present 必须非空。

### 1.4 `SurfaceEventType` —— 只 3 个消息产生事件

```ts
export type SurfaceEventType = 'user/message' | 'assistant/message' | 'tool/result'
```

**只有这三个 type 能带 `SurfaceOp`/`sourceEventSeqs`**，也只有它们能上「模型可见 surface」。

### 1.5 `SessionEventMap`（merge-extensible）+ 每个事件的语义

```ts
'turn/start': { turn: number }
'turn/end':   { turn: number; reason: TurnEndReason }   // success commit；loop 不在 turn 边界 await flush
'step/start': { turn: number; step: number }
'step/end':   { turn: number; step: number }
'user/message': UserMessage   // 直接 prompt / synthetic inject / goal continuation，source 区分
'assistant/chunk': { turn, step, chunk: StreamChunk }   // token 级 replay 保真
'assistant/message': { turn, step, message: AssistantMessage, usage?: TokenUsage }
'tool/call':  { turn, step, callId: CallId, name, arguments: string }   // raw args 原样未 parse
'tool/result': { turn, step, message: ToolResultMessage, error?, meta? } // meta MUST JSON
'todo/write': { todos: TodoItem[] }       // 全列表快照，last-write-wins，log-only
'request/header': { header: EpochHeader; reason: RequestHeaderReason }
'request/context': RequestContext
'session/end-seed': Record<string, never>  // seed 边界，空 payload
```

`TurnEndReasonMap` 也是 merge-extensible：`completed` / `aborted{reason}` / `blocked` / `error{LlmFailure}` / `'max-tokens'` / `interrupted`。

### 1.6 `SessionHeader` —— 事件 log 之外的不可变存储元数据

```ts
interface SessionHeader {
  version, id, createdAt,
  cwd?, parentSession?, seedLength?, origin?: 'subagent', delegationDepth?, agentPreset?
}
```

**关键设计**：header **不在 event log 里**——它是 storage concern，不是 replayable conversation state。`delegationDepth` 持久化（递归预算 survive restart）；`seedLength` 是 durable fork-lineage 边界（区别于 `Session.firstLiveSeq` 的 in-process 构造事实，见 §4.3）；`agentPreset` 持久化（resume 若恢复不同 composition 会 replay 模型无法再行动的 history）。

---

## 2. 三态投影（surface.ts）—— 一份 log，多个投影

### 2.1 `deriveEventMessage` —— THE per-node 投影规则

```ts
export function deriveEventMessage(event: SessionEvent): Message | null {
  switch (event.type) {
    case 'user/message':    return event.data          // verbatim pass-through
    case 'assistant/message':
      if (event.data.message.content.length === 0) return null  // 空 content 只为 host usage，不进 transcript
      return event.data.message
    case 'tool/result':     return event.data.message
    default:                return null   // 非 surface event 投影到 no message
  }
}
```

**非穷尽 switch 是刻意的**（merge-extensible union，无 `assertNever`）。注释强调：**不要在这里加 per-type framing**（如 `<context>`）——framing 是 caller-owned（producer 把 framing 烤进 `content`，如 agent-instructions 的 `<system-reminder>`），否则要在 event `meta` + 专用 renderer 里做，保持这个投影是 verbatim pass-through。

**这个函数是「投影是纯代码不是 LLM 调用」的具体化身**：外部 reconstructor 和 live `Session.deriveMessages` fold 的是**同一个函数**，所以「重建的 messages」和「live cache 的 messages」必然一致。

### 2.2 `SurfaceManager` —— 增量 fold（append 就加一条，replace 才 rebuild 那一块）

```ts
export class SurfaceManager implements SessionSurface {
  private _state = createFoldState()           // { nodes: number[], replaceGeneration: number }
  private _lastProcessedSeq: number
  private _pendingPlan: { event, expectedSeq, plan } | undefined
}
```

三个 getter（`nodes` / `replaceGeneration`）都在读到 `_lastProcessedSeq < baseSeq + log.length - 1` 时先 `_processDelta()`。**这是「增量缓存免费」的机制**：

- `append` 只 `validateNext(event)` 把候选 plan 存进 `_pendingPlan`（**不 mutate 已提交 surface**），plan 里的校验（seq 连续、surface 合法性、provenance、tool-result rewrite）若失败就 throw，**surface 不会部分突变**。
- `_processDelta()` 从 `_lastProcessedSeq+1` 折到 log 尾，遇到 `_pendingPlan` 匹配就 apply 存好的 plan，否则重新 `applySurfaceEvent`。
- `applySurfacePlan`：`append` → `nodes.push(seq)`；`replace` → `nodes.splice(startIdx, endIdx-startIdx+1, seq)` + `replaceGeneration += 1`。

### 2.3 surface 的完整校验链（`planSurfaceEvent`）

一个 surface 候选要过 4 关：

1. **`surfaceOpOf(event)`**：非 surface-eligible 但带 surfaceOp/sourceEventSeqs → throw；surface-eligible 但无 surfaceOp → throw；replace 形状必须 `{op,start,end}` 且 start/end 是 safe seq。
2. **`replacementRange`**：start/end 必须在当前 surface `nodes` 里找到（`indexOf`），且 `startIdx <= endIdx`。
3. **`assertProvenance`**：sourceEventSeqs 必须是数组、dense、非负 safe int、无重复、**全部早于当前 seq**（`source >= event.seq` 即 throw）、且 **replace 时必须包含每一个被 shadow 的节点**。
4. **`assertToolResultRewrite`**：`tool/result` 的 replace **必须只重写恰好一个当前 tool/result 节点**，且除 content 外不能改任何字段（把两个事件的 `message.content[0].content` 置 null 后 `isDeepEqualJson` 对比）。

**`isDeepEqualJson` 是自写的 browser-safe 深比较**（替代 `node:util` 的 `isDeepStrictEqual`，避免 vite 打包炸）——因为 surface.ts 是 browser-safe subpath，不能 import `node:`。

### 2.4 人可见投影的分水岭

`isAppendSurfaceEvent`（`surfaceOp === 'append'`）vs `isReplacementSurfaceEvent`。**transcript（人可见）读 append-origin 事件**，因为「模型可见 surface 刻意 shadow 掉 replace 区间」——一个落地的 replace 会 erase 用户已经看过的对话，而 transcript 要保留它。replacement copy 是 model-only。

---

## 3. lossless-JSON 单遍快照（json.ts）

### 3.1 边界定义

```ts
export type JsonValue = null | boolean | number | string | JsonValue[] | { [key: string]: JsonValue }
```

`walkJsonValue(value, detach)` 迭代遍历，拒绝：非有限 number、`-0`、BigInt/function/symbol/undefined、**环引用**（`ancestors` Set）、**sparse array**（`Reflect.ownKeys` 数 ≠ length+1）、**exotic object**（`Map`/`Set`/`Date`/class instance——通过 prototype 检查 `hasPlainObjectPrototype`/`hasPlainArrayPrototype`）。

### 3.2 为什么单遍

```ts
export function snapshotJsonValue<T>(value: T): T | undefined {
  return walkJsonValue(value, true) as T | undefined
}
```

**「一次读 per property」**：迭代器在**同一个 task 里读 + 校验 + 拷贝**每个嵌套值，所以 **stateful getter 不能「给 validation 一个值、给 storage 另一个值」**。这就是 §4 `append` 里 `dataSnapshot = snapshotJsonValue(data)` 的深层原因——不是「先 `isJsonValue` 校验再 `JSON.stringify` 拷贝」两遍（那会开一个 TOCTOU 窗口）。

`isJsonValue` 是同一边界的 no-detach 版本（`toJSON` 被忽略、getter 会跑——所以持久化边界用 snapshotter，不用它）。

**prototype 检查的深度**：`hasIntrinsicConstructor` 用 `Function.prototype.toString.call(constructor) === 'function Array() { [native code] }'` 判定「intrinsic 构造器」——拒绝 subclass / forged prototype，还处理跨 realm。

---

## 4. `append` 时序（index.ts）—— hot path 的完整编排

### 4.1 `append` 签名（编译期强制 surface 元数据）

```ts
append<T extends SessionEventType>(
  type: T,
  data: SessionEventMap[T],
  ...opts: T extends SurfaceEventType ? [opts: SurfaceIntent] : []
): SessionEvent<T>
```

**rest tuple `...opts`**：`type` 是 SurfaceEventType 时**必须**传 `SurfaceIntent`，非 surface 时**不能**传。`turn/start`、`assistant/chunk` 这类事件在 call site 就被编译器拒绝带 surfaceOp。

### 4.2 完整时序（每一步为什么这样排）

```ts
append(type, data, opts?) {
  const dataSnapshot = snapshotJsonValue(data)            // ① data 单遍校验 + 快照
  if (dataSnapshot === undefined) throw '...non-JSON...'
  assertSupportedRequestHeader(type, dataSnapshot, ...)    // ② 拒绝 legacy delta/fallback
  const surfaceMetadataSnapshot = snapshotJsonValue(surfaceMetadata)  // ③ surface 元数据也快照
  if (entry?.appending) throw '...cannot reenter...'       // ④ 重入守卫
  const event = deepFreeze({                                // ⑤ 组装 + deepFreeze
    type, seq: this.log.length, time: Date.now(),
    data: dataSnapshot, ...surfaceMetadataSnapshot,
  })
  this.surfaceManager.validateNext(event)                   // ⑥ surface 候选计划（不 mutate）
  if (entry) entry.appending = true
  try {
    // ⑦ collect callbacks（ctx.events.dispatch('emit') 解析 listener snapshot）
    // ⑧ log.push(event) + eventsSnapshot = undefined
    // ⑨ invokeContainedSessionObservers（per-listener 隔离）
    return event
  } finally {
    entry.appending = false
    if (entry.detachRequested && !entry.announcing) entry.detach()
  }
}
```

要点：

- **① 在 ⑥ 之前**：data 先变 immutable snapshot，再进 surface 校验——surface 校验读的是已快照的值。
- **④ 重入守卫**：`entry.appending` 标志防「一个 append 的 observer 回调里再 append」。
- **⑤ `deepFreeze`**：event 一进 log 就冻结，`data` 是已快照的。所以 `events` getter 返回的 snapshot 里，**cast 或普通 JS 都无法改写 durable history**。
- **⑦→⑨**：`collectSessionCallbacks` 在 push **之前**解析 listener snapshot（Cordis 的 dispatch check），但回调在 push **之后**跑——「listener snapshot resolves before the log push, but callbacks run after it」。observer 失败 **per-listener 隔离**（`invokeContainedSessionObservers` 逐个 try/catch + 异步 rejection 打日志），**不改变 return value、不阻止后续 listener**。
- **`finally` 里 `detach`**：append 期间若被请求 detach（`detachRequested`），等 append 边界收口后再执行 detach（见 §5.3）。

### 4.3 `firstLiveSeq` vs `header.seedLength`

```ts
readonly firstLiveSeq: number   // = 构造 seed 的长度（无 seed 则 0）
```

- **`firstLiveSeq`**：in-process 构造事实——「本进程第一个 append 的 seq」。构造 seed **不 emit** `session/event`，所以 replay 的 consumer（telemetry adoption）从这里开始。
- **`header.seedLength`**：**durable fork-lineage 边界**——一个 resumed session 的构造 seed 是它的**完整存储 log**，而 header 保留原始 fork 值。
- **`session/end-seed`** 是 `firstLiveSeq` 的 durable 投影：构造器在 seed 后 append 它（若 seed 尾不是它）。**只有构造器能写它**——invariant 故意不约束它（一个 plugin append 它会把之前所有 live 括号静默分类成 seed history）。

---

## 5. `Session` 的三个增量 fold cache（index.ts）

`Session` 用「缓存 fold + seq 水位」维护三个派生投影，**每个事件只 fold 一次**：

### 5.1 `requestHeader()` —— EpochHeader fold

```ts
private headerFold: EpochHeader | undefined
private headerFoldSeq = 0
requestHeader() {
  if (this.headerFoldSeq < this.log.length) {
    this.headerFold = deepFreeze(foldRequestHeader(this.log.slice(this.headerFoldSeq), this.headerFold))
    this.headerFoldSeq = this.log.length
  }
  return this.headerFold
}
```

`foldRequestHeader`（request-header.ts）是纯离线重建路径：fold `request/header` 事件，非 header 跳过，取最新 `canonicalHeader`。**`deepFreeze` 在更新时**——fold 是 by-reference 暴露的 session state，consumer 就地 mutate 会 desync 后续比较，所以 mutate 直接 throw。

`canonicalHeader` 把空 system/空 tools 变 absent（匹配请求怎么 build）；`headerEquals` 用 `callConfigEquals` + `adapterDefaults` + system + tools（tools 按序 `JSON.stringify` 比）。**loop 用 `headerEquals` 避免 log 未变的 header**（`reason: 'change'` 只在真变时 append）。

### 5.2 `requestContext()` —— 路由元数据 fold

类似，fold `request/context` 事件取最新。**不参与请求重建或 header 相等**——只 log 当 route 或 capacity 变化时。

### 5.3 `deriveMessages()` —— 派生历史 fold（三缓存：nodes + generation + 结果）

```ts
private derived: Message[] = []
private derivedNodes = 0
private derivedGeneration = 0
deriveMessages() {
  const surface = this.surface
  const nodes = surface.nodes
  const generation = surface.replaceGeneration
  if (generation !== this.derivedGeneration) {   // replace 发生过 → 整体 rebuild
    this.derived = []; this.derivedNodes = 0; this.derivedGeneration = generation
  }
  for (const seq of nodes.slice(this.derivedNodes)) {   // 只投影未见过的 node
    const msg = this.deriveEventMessage(this.log[seq]!)
    if (msg) this.derived.push(msg)
  }
  this.derivedNodes = nodes.length
  return [...this.derived]   // fresh array，但 Message 对象是 shared + deep-frozen
}
```

**「每节点投影一次，replace 时 rebuild」的精确实现**：`replaceGeneration` 变 → 全清重建；否则只从 `derivedNodes` 投影新增。返回 fresh array（later append 不 grow caller 已持有的数组），但 `Message` 对象 **shared + deep-frozen**——content 复用已冻结的 durable event data，**cache 不需要第二次 deep clone**，且 consumer 仍不能 mutate log。

---

## 6. `SessionStore` —— 三段事务 + fork（index.ts）

### 6.1 三段事务：`prepare` → `enter` → `announce`

为什么拆成三段？因为「session 的 teardown 必须和它的 loop **有序**」——若 session 生命周期折进 agent 自己的 effect（而非独立的 sibling effect），fiber unload 时 session + agent 作为**一条有序链**拆除，而不是 racing sibling effects（后者会在 driver 的 closing events commit 前就移除 publication hook，丢掉它们）。

```ts
create(id?, options?) {
  const session = this.prepare(id, options)
  this.ctx.effect(function* () {
    yield this.enter(session)     // ① 先 yield detach disposer
    this.announce(session)        // ② 再 announce
  }, 'sessions.create()')
  return session
}
```

**rollback safety 的关键顺序**：`yield this.enter(session)` 先于 `announce`——若 `session/created` 的一个同步 throw veto，generator effect 会 dispose 已 yield 的 disposer，把 attach 回滚，而不是泄漏 store entry + publication hooks。

`prepare` 负责：mint id（`session-<n>` 计数器，`do...while` 防碰撞）、查重、`seedSource === 'persistence'` 走 `Session.fromRestore`，否则 build header + `Session.create`。

`enter` 负责：`scopeTarget(session, scopeOf(this.ctx))` 绑 carrier、装 `attachments` + store、**再查一次重复**（`prepare`/`enter` 是公开跨包原语，caller 可能在两者之间插任意 work）、返回 detach disposer。detach 时若 `announcing || appending` → 设 `detachRequested = true` 延后。

`announce` 负责：`session/created` 精确一次，**mark before emit**（`entry.announced = true` 先于 dispatch——若 dispatch throw，rollback 仍能 pair 一次 partial creation 与 disposal；listener 不能递归创建第二个 lifecycle edge）。

### 6.2 四个 Cordis 事件的 `@mode`

- `session/created` / `session/disposed` / `session/event`：`@mode emit`（同步，throw veto / 隔离）。
- `session/flush`：`@mode parallel`（awaited 并行耐久 checkpoint）。

`flush(session)` 是**唯一 flush 入口**（store 拥有 carrier），返回「是否至少一个 durability listener 参与」，throw 第一个 listener 失败（在所有 settle 之后）。

### 6.3 fork —— 稳定前缀 + OPEN_TURN 拒绝

```ts
fork(source, boundary?, childSessionId?)
```

`_forkSeed` 的边界校验：boundary 默认 source 最后一个 event seq；必须是 non-negative safe int；`boundary < events.length`；`events[boundary].seq === boundary`（contiguous）；**`findLast` turn 边界，若是 `turn/start` → `OPEN_TURN` 拒绝**（不静默 clip 到 open turn 内）。然后 `slice(0, boundary+1)`。

`_resolveForkSource`：string → `get`（`SESSION_NOT_FOUND`）；object → `get(source.id)` + `live !== source`（`SESSION_NOT_LIVE`——防「fork 一个非 store 活实例的对象」）。

`SessionForkErrorCode` 5 个：`SESSION_NOT_FOUND` / `SESSION_NOT_LIVE` / `SESSION_ALREADY_EXISTS` / `INVALID_BOUNDARY` / `OPEN_TURN`。

### 6.4 typert lookup 注册（session seam 的「对象不过 wire」）

```ts
ctx.inject(['typert'], typeCtx => {
  typeCtx.typert.lookups.register('session', {
    parameter: 'session', wire: 'sessionId',
    hostTypeSymbol: '@deepseek-ai/dsh-session#Session',
    wireTypeSymbol: '@deepseek-ai/dsh-session/types#SessionId',
    resolve: sessionId => this.get(sessionId),
  })
})
```

配合 types.ts 里 `declare module typert-protocol { TypertLookupMap { session: TypertLookup<Session, SessionId> } }`——**这是 typert-deep-dive 里「lookup = wire 上只有 ID」模式在 session 上的落地**：wire 上只有 `sessionId`，Gateway 侧 resolve 成活 `Session`。

---

## 7. 持久化契约的三个物理件

### 7.1 `chunk-rows.ts` —— delta run 的 lossless 打包（~56× 压缩）

**问题**：provider stream token-sized delta，一个 session 存几百条近相同的 `assistant/chunk` 事件行，JSON envelope 比 payload 大 ~56×。

**方案**：把「连续同 block 同 kind 的 delta chunk」打包成**一行 storage row**——`text-chunks` / `reasoning-chunks` / `tool-call-chunks`。

```ts
type ChunkRow =
  | { type: 'text-chunks';      seq0: number; time0: number; data: TextRunData }
  | { type: 'reasoning-chunks'; seq0: number; time0: number; data: TextRunData }
  | { type: 'tool-call-chunks'; seq0: number; time0: number; data: ToolCallRunData }
```

**关键设计点**：

- **storage rows 不是 session events**：用 **bare（无 slash）type tag**，永进 `Session.events`、无 `SessionEventMap` 条目——reader 不可能混淆（precedent：JSONL header line 的 `session` tag）。
- **`classify` 白名单 exact shapes**：任何不完全认识的东西 → **verbatim 存储**——「unknown fields 或 future chunk variants 丢压缩，**永不丢数据**」。checks 是 structural 不是 type-trusted（因为输入来自 live typed appends **和 parsed fixture files**）。
- **`continues` 的精确性**：`next.seq === prev.seq + 1`、**safe-integer time gap**（`next.time - prev.time` 必须 safe，否则 float 减法会 round 出一个错的时间戳）、同 turn/step/index、tool-call 的 `name` 必须 presence + value 都匹配（mixed run 不可表示）。
- **`MIN_RUN = 3`**：低于 3 个成员，row 的 envelope 反而不如它替换的事件行省。**这是 format 常量不是 tunable**——两个 layout decode 完全一致，改它不 invalidate 已存 log。
- **time 编码为 gap（`dt: number[]`）**：成员 k 重建为 `seq0 + k`、`time0 + Σ前 k 个 gap`；gap 可负（wall clock 回拨）。
- **`validateRow` 重建边界**：`seq0 + payload.length - 1` 必须 safe、逐 gap 累加 time 必须 safe——**encoder 只 pack 全 safe 的 run，所以离开 safe 范围的值在 encoder image 之外，float 算术会 round 出静默 corruption，第一个 departure 一定被 catch**。
- **`decodeStorageRecord`**：row-tagged value validate + expand（malformed → **throw**，corrupt storage 当 event 处理会静默丢整个 run）；其余 verbatim pass-through。

### 7.2 `known-event-types.ts` —— 生成的 event 全集

```ts
export const KNOWN_SESSION_EVENT_TYPES: ReadonlySet<string> = new Set([
  'agent-preset/selected', 'agent/inbox/spliced', 'approval/asked', ... ~45 个
])
```

**生成物**（`scripts/gen-persistence-catalog.ts`，`pnpm run gen-persistence-catalog` 再生，`doc-sync` 里 `verify-persistence-catalog` 验 fresh）。**持久化 read path 拒绝解释含未知 type 的 log**（除非 event 带 `ignorable`）——这样的 log 可能由更新 harness 写出，静默跳过 required event 会重建错 session。downstream（repo 外）plugin events 不在此列表——它们的 registration surface 推迟到存在这类 consumer。

### 7.3 `json.ts` 的 `meta` 约束（三层分离的物理落点）

`tool/result = { message, error?, meta? }`：`message`（content）、`error`（内部失败 identity）、`meta`（tool-private presentation）。`meta` **MUST JSON-serializable**——`append` 的 `snapshotJsonValue` 校验、source 处 reject，durable log 才能在 replay 时 reproduce identical card。`value`（execution-local lossless）**不入 durable**。

---

## 8. 崩溃恢复（repair.ts）—— `interruptedTurnClosers`

```ts
interruptedTurnClosers(events): SessionEvent[]
```

扫一遍 log，维护 `openTurn` / `openStep` / `pendingCalls`（Map<CallId, {step, callSeq?}>）：

- `turn/start` → openTurn 设、pendingCalls.clear；`turn/end` → 全清。
- `step/start` → openStep；`step/end` → pendingCalls.clear。
- `assistant/message` 里的 `tool-call` block → pendingCalls.set（pending 直到同 callId 的 `tool/result`）。
- `tool/call` → 记 `callSeq`（合成 result 要 cite 它）。
- `tool/result` → pendingCalls.delete。

**balanced log → 返回 `[]`**（无 crash mid-turn）。否则合成 closers，seq 续接 `last.seq + 1`，time 复用 last（确定性，**永不 invent「未来」时间**）：

1. 对每个 unmatched call 合成 `tool/result`（error）：`callSeq !== undefined`（已 recorded 但无 result）→ `TOOL_OUTCOME_UNKNOWN` + **指导文本**「操作可能 side effect，先 verify 外部状态或问用户，不要盲目 retry」；否则 `TOOL_NOT_STARTED` + 「若仍需则 retry」。
2. `openStep !== null` → 合成 `step/end`（turn/end 时 step 还开是 invariant violation，必须先闭合 step 再闭合 turn）。
3. 合成 `turn/end { reason: { kind: 'interrupted' } }`。

`interrupted` 是**唯一 loop 不 emit 的 reason**——它只由 persistence backend 在 reload 一个 crash-orphaned turn 时合成，**保留 crash 前已 durable 的事件**（不 truncate）。

---

## 9. invariant companion（invariant.ts）—— 两阶段关系校验

`session-invariant` 是 companion plugin（`inject: ['invariants']`），校验**关系性** log 不变量（单字段校验已在 append/surface 做）。

### 9.1 `SessionTrace` 状态

```ts
{ lastSeq, openTurn, openStep, nextTurn, nextStep, pendingCalls: Set<CallId> }
```

### 9.2 `validateEvent` 的关系规则

- `seq` 必须严格递增（`event.seq <= lastSeq` → fail）。
- `turn/start`：不能 turn 还开；`data.turn === nextTurn`。
- `turn/end`：`data.turn === openTurn`；**不能有 open step**；`nextTurn += 1`。
- `step/start`：在 open turn 内；不能有 open step；`data.step === nextStep`。
- `step/end`：`requireOpenStep`；`pendingCalls.clear()`。
- `assistant/chunk` / `assistant/message` / `tool/call`：`requireOpenStep`（必须在 open step 内）。
- `tool/result`：`append` 时 `requireOpenStep` + callId 必须在 `pendingCalls`（除非 synthetic `TOOL_NOT_STARTED`）；`replace` 时必须在 open turn 内（重写是 durable turn work，不是二次执行）。
- `user/message`：无约束。`session/end-seed`：无约束（unbalanced seed 合法地放它在 open turn 内）。
- `todo/write` / `request/header` / `request/context`：必须在 open turn 内（core execution events must be turn-enclosed）。

### 9.3 两阶段：`internal/dispatch` 验证 → `session/event` 应用

```ts
ctx.on('internal/dispatch', (_mode, eventName, args) => {
  // validateEvent → stagedTransitions.set(event, {session, trace, transition})
})
ctx.on('session/event', (session, event) => {
  // stagedTransitions.get(event) → applyTransition
})
```

**为什么两阶段**：`internal/dispatch` 在 append **提交前**跑（validateEvent 是纯函数，失败即 fail），把 transition **weakly key 到 event**；`session/event` 在 append 提交后跑，apply 已验的 transition。**一个后续 dispatch listener 可以 veto**——validation 是纯的，放弃 weakly keyed transition 不 advance 也不 retain session。`session/event` 若拿到「没有匹配 pre-commit validation」的 event → fail（publication 没经过验证）。

`seedSession` 在 `session/created` 和 `list()` 时把已有 log 全量 validate 一遍（`applyTransition(validateEvent(...))`）——**companion 与 live cache 的关系**呼应 §〇 的「enforcement」：fresh `Session` 独立重建 vs live cache 对比，cache 不能自证。

---

## 10. 跨层洞察

1. **「投影是纯代码，不是 LLM 调用」的完整闭环**：`deriveEventMessage`（per-node）+ `SurfaceManager`（增量）+ `Session.deriveMessages`（cache）三处 fold **同一个函数**。「贵」的写摘要（LLM）压缩时做一次，「便宜」的摆位置（投影）每次发请求前增量做。append-only 让增量缓存免费：append 加一条只加一条，replace 才 rebuild 那一块。

2. **「一次读 per property」的防 TOCTOU**：`snapshotJsonValue` 在单个 task 里读+校验+拷贝每个嵌套值，stateful getter 不能给 validation 一个值、给 storage 另一个值。这是 `append` 里先 snapshot 再 surface 校验的深层原因。

3. **三段事务是「有序 teardown」的通用解**：`prepare`/`enter`/`announce` 拆开，让 session 生命周期能折进 agent 自己的 effect，fiber unload 时 session+agent 作为一条链拆除。rollback safety 靠「先 yield detach 再 announce」——generator effect 在 throw 时 dispose 已 yield 的 disposer。

4. **`firstLiveSeq` vs `header.seedLength` 是「in-process 事实 vs durable lineage」的精确划分**：前者是本进程第一个 append 的 seq（构造 seed 不 emit），后者是 durable fork 边界（resumed session 的 seed 是完整 log）。`session/end-seed` 是前者的 durable 投影，但只有构造器能写——invariant 故意不约束它，因为它一被 plugin append 就会把 live 括号静默分类成 seed。

5. **fail-closed 是贯穿始终的默认**：`ignorable` 默认 required（宁 over-refuse 不 silent resume）、`SESSION_FORMAT_VERSION` bump 判据是 writer 视角（parse 无错 ≠ 正确）、chunk-rows 白名单（不认识 → verbatim 丢压缩不丢数据）、unknown event type 拒绝重建。**地基层的哲学是「宁可拒绝，不可静默错读」**。

---

## 源文件索引

| 概念 | 文件 |
|---|---|
| SessionEvent / Header / SurfaceOp / TurnEndReason | `packages/core/session/src/types.ts` |
| deriveEventMessage + SurfaceManager + surface 校验链 | `packages/core/session/src/surface.ts` |
| Session 类 + SessionStore（append/三段事务/fork） | `packages/core/session/src/index.ts` |
| lossless-JSON 单遍快照 | `packages/core/session/src/json.ts` |
| event 全集（生成物） | `packages/core/session/src/known-event-types.ts` |
| 未发布 Session 所有权 | `packages/core/session/src/preparation.ts` |
| EpochHeader canonical/equals/fold | `packages/core/session/src/request-header.ts` |
| chunk delta run 打包 | `packages/core/session/src/chunk-rows.ts` |
| 崩溃尾巴合成闭合 | `packages/core/session/src/repair.ts` |
| 关系不变量 companion | `packages/core/session/src/invariant.ts` |

---

> 地基已挖。session log 是「事件溯源 + 派生投影 + fail-closed 持久化」的完整实现。它上面的 seam（tools/subagent/compaction/对外面）都以它的事实来源为前提。持久化 backend 本身（jsonl/sqlite 两 backend + write-behind）是姊妹问题，见 `docs/subsystems/persistence.md`。
