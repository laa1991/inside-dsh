# compaction 深挖 —— append-only 逼出的 replace 设计，两级漏斗的完整机制

> 本文是 [architecture-map.md](./architecture-map.md)「三、compaction」的逐机制展开。概览只看「两级漏斗 + replace 节点」，这里挖到：锁的时间点语义、shadow-price 计量协议、tool-pairing 的增量平衡缓存、invariant 的两阶段提交验证、stability 分级、KV-cache 复用到底怎么做到、以及 `summary must be smaller` 的落地校验。
>
> 三角色：SD（`packages/compaction/compaction`，`ctx.compaction`）+ 两个 provider（`compaction-basic` 调 LLM 摘要、`compaction-tool-result-pruner` 免费裁剪）+ Consumer（`command-compact`，`/compact` 命令）。

## 0. 定位：可选 capability，词汇不占 spine

compaction 是一个**可选 capability**，不是 agent-loop spine 的一部分——所以它的词汇住在 `@deepseek-ai/dsh-compaction`，不进 `core.md`。但与 bash 不同，这个 seam 的接口**必然依赖** `dsh-session` 和 `dsh-llm`：它的动词作用在 agent-owned 的 `Session` 上，durable summary 事件用 `ContentBlock` 词汇。

`CompactionEngine extends Service`（抽象类，不是 interface），inject 是构造期 `super(ctx, 'compaction')`。provider 靠 subclass `CompactionEngine` 实现。seam **不拥有定价 API**——`ctx.tokenMeter` 单例拥有 estimation + replay，backend 拥有 retention + 事件排序 + routed 摘要调用。

## 1. SD：三动词 + 错误分类 + checkpoint 独立 leaf

### 1.1 三个抽象动词，语义各异

| 动词 | 触发者 | owner | stability | 低于阈值 |
|---|---|---|---|---|
| `compactIfNeeded(agent, trigger, signal)` | 自动（pressure / context-overflow） | current-turn（编号） | whole-surface | return `null` |
| `compactNow(agent, signal, sourceCommandId?)` | 手动 idle（`/compact`） | null（standalone） | selected-span | return `null`（不写） |
| `compactRegion(start, end, agent, signal?)` | 显式范围 | 由实现定 | — | 强制 |

- `CompactionTrigger = 'pressure' | 'context-overflow'`——自动 caller **声明为什么**在跑策略，实现可对 confirmed overflow 比普通 pressure 更激进。
- `ManualCompactAgentContext` 的 `runMaintenance(task)`：只在 agent idle 时跑非 turn 维护操作，扣住后续 waking input 直到 settle；agent 已 active 时**同步 throw**。
- `ManualCompactionError` 六 code：`busy` / `cancelled` / `changed` / `summary` / `commit` / `persistence`。`changed` 和 `summary` **leave surface unchanged 但仍 close + persist 失败的 attempt**；`commit` 可能 follow partial mutation；`persistence` 是「内存 bracket 已 close 但 flush 失败」。

### 1.2 checkpoint 是 cordis-free 的 leaf

`checkpoint.ts` 是纯 type/value/predicate 出口（**无 cordis import、无 module augmentation**），所以 client 和 wire 程序能命名 checkpoint source **而不加载 host plugin 的 Context merge**（`dsh-commands/brand` 的形状）。

- `COMPACT_CHECKPOINT_MARKER = { kind: 'plugin', plugin: 'compact' }`（冻结）。
- `compactCheckpointSource(compactionId, sourceCommandId?)` → 构造 replacement user message 的 provenance，冻结。
- `isCompactCheckpointSource(source)` → 识别持久化 checkpoint（`kind==='plugin' && plugin==='compact'`），**独立于任何一个 backend**。
- **为什么需要**：replacement `user/message` 用这个 source，让 consumer 能「识别 + 关联」这次 compaction，而不用知道是哪个 backend 写的。`compactionId` 是事务身份（correlate），predicate 是识别（recognize），两者解耦。

## 2. 事件词汇：四个 log-only 事件 + shadow-price 协议

`types.ts` 用 `declare module '@deepseek-ai/dsh-session/types'` 声明合并进 `SessionEventMap`。四个事件**全是 log-only**——记录锁/摘要/范围/计量，**不 join surface**（`SurfaceEventType` 故意不扩展；只有 produce message 的事件能进模型）。摘要本身骑在一个独立的 `user/message` 上（`surfaceOp: {op:'replace'}`）——这是 summary compaction 的**唯一 surface mutation**。

| 事件 | payload | 角色 |
|---|---|---|
| `compaction/start` | `{compactionId, sourceCommandId?, turn}` | 拿 log 记录的锁；`turn: number` = 编号的自动 turn，`null` = 独立手动 |
| `compaction/summary` | `{summary, rawOutput?, llmStreamCall?, shadowedRange, shadowedSeqs, shadowedTokenCount, provider, model, maxTokens?, usage?}` | 安全摘要投影 + 完整 output + 计量 + 调用 envelope |
| `compaction/end` | `{compactionId, sourceCommandId?, turn, error?}` | 释放锁，`error` 记失败 attempt |
| `compaction/prune` | `{shadowedRange, shadowedSeqs, shadowedTokenCount}` | 免费裁剪的 shadow-price（pruner 专用） |

### 2.1 `llmStreamCall` 判别联合

`compaction/summary` 的尾部是一个**判别联合**：

```
} & (
  | { rawOutput: ContentBlock[]; llmStreamCall: true }   // 恰好消费一次 ctx.llm.stream()，必须记完整 output
  | { rawOutput?: ContentBlock[]; llmStreamCall?: never } // 未标记的 template/remote summarizer
)
```

**语义**：`llmStreamCall: true` 表示「这个摘要恰好识别出一次通过本 context `ctx.llm.stream()` 的调用」，此时**必须**记完整 `rawOutput`——让 one-shot 请求从 log + code 可重建，且「哪个 model 写了这个摘要」有 durable 答案（reconstructability Agent Note）。未标记的 `rawOutput` 不识别调用路径。

### 2.2 shadow-price 协议（replacement 的计量相邻）

`compaction/summary` 和 `compaction/prune` 的注释里都写明同一协议：

> 一个 surface `replace` 事件被它**紧前面**的计量事件定价（summary 型 compaction 是 `compaction/summary`，prune 是这个 `compaction/prune`），该事件声明「被替换的精确范围的 heuristic token 价格」，所以纯消费者能**无状态减法**，不用 retain per-node 价格。replacement **必须**紧跟着这个事件**同步 append**。

即：**每个 replace 前同步相邻 append 一个 shadow-price 事件，记「盖掉值多少」**。消费者只读、不记。这是「事件溯源里 replace 可审计」的解法——replace 记「谁被盖」，shadow-price 记「盖掉值多少」。

## 3. tool-pairing：平衡缓存（content 派生 + 增量 fold）

compaction 改变 surface position，所以安全的 cut 从**当前 surface 顺序的 tool-call/result content** 派生，而不是 step marker。

### 3.1 平衡定义

一个 cut 是 balanced ⟺ 没有未闭合的 tool-call 跨越它。`eventDelta`：
- `assistant/message` → `+`（content 里 tool-call 块的数量）
- `tool/result` → `-1`
- 其它 → 0

### 3.2 增量 fold 的 `BalanceCache`

```
interface BalanceCache {
  generation: number            // surface replaceGeneration 快照
  cutBalanced: readonly boolean[] // N 个 seq → N+1 个 cut；entry i = seq i 之前的 cut，最后一个是 tail 之后
  indexBySeq: Map<number, number> // 每个 event seq 的当前 surface position
  inProgressToolCalls: number   // 处理完 tail 后的未闭合 tool-call 数
}
const balanceCacheBySession = new WeakMap<Session, BalanceCache>()
```

`balanceCache(session)` 的三种情况：
1. 无缓存 / `generation` 变了 / 缓存比 surface 长 → **rebuild**（从空 surface 状态 re-fold，leading cut 平凡 balanced）。
2. 缓存比 surface 短 → `extendCache` 只 fold **未见的 tail**（增量）。
3. 相等 → 直接返回。

`extendCache` 的关键纪律：**先验证 tail 再 mutate 缓存**——corrupt append 不能留下半推进的状态（`tool/result` 无匹配 tool-call 会 throw，此时缓存还没改）。generation 检查保证 replace 后缓存不会错配到旧 surface。

两个导出：`toolPairingBalancedBefore(session, seq)`（seq 前一个 cut）和 `After`（seq 后一个 cut）。都校验 seq 在当前 surface 成员里，缺失/孤儿 result 都 throw。

## 4. invariant：compaction 事件流的运行时状态机验证

这是主包 `invariant.ts`——最复杂的不变量。它验证 compaction 事件流的**完整状态机**，不只是一个字段断言。

### 4.1 验证的单事务状态机

`SessionTrace = { openTurn, compaction? }`，`CompactionTrace = { compactionId, sourceCommandId, startSeq, turn, summarized }`。验证规则：

- **单事务**：`compaction/start` 时不能有 open compaction；`summary`/`end` 必须有 matching start；id 必须匹配；`sourceCommandId` 跨事务稳定。
- **turn 边界**：`turn/start` 和 `turn/end` **不能 cross 一个 open compaction**——每个 live bracket 必须在 turn boundary 的一侧（`validateTurnBoundary`）。
- **owner 约束**：numbered bracket 必须 append 在它名字的 turn 里；standalone（null）必须在 turn 之间（`validateOwner`）。
- **summary 约束**：`summarized` 不能重复；`shadowedSeqs` 非空；`shadowedRange` 首尾必须匹配 `shadowedSeqs` 首尾；`shadowedTokenCount` 非负整数。
- **end 约束**：成功的 `end`（无 `error`）必须有一个 `summary`；带 `error` 的 end 不需要。

### 4.2 孤儿锁（stale orphan）

`inheritedOrphanStartSeqs`：一个 `compaction/start` 之后没有 `end`，但更后面有一个 `session/end-seed`——这个 start 是**早先 lifecycle 的 stale 证据**。seed 时跳过这些 bracket 的 turn-boundary veto（它们马上要被清掉，不该 veto repair）。

`assertCompactionInactive` 复用同一判断：unmatched start 存在，但 `latestEndSeedSeq > unmatchedStart.seq` → 是 stale，**不 busy**，忽略。

### 4.3 两阶段提交（pre-commit staging）

```
ctx.on('internal/dispatch', ...)  // pre-commit：validate + staged.set(event, {session, transition})
ctx.on('session/event', ...)      // committed：apply（trace.compaction = applyCompactionTransition）
```

- `internal/dispatch` 阶段 validate 事件并 stage 一个 transition，**不 mutate trace**。
- `session/event` 阶段 apply transition，并断言「compaction 事件在 staged 里」——`candidate === undefined || candidate.session !== session → fail('compaction event published without pre-commit validation')`。
- **保证任何 committed 的 compaction 事件都经过了 pre-commit 验证**。

**关键注释**：`/* jscpd:ignore-start */` ——「Event owners keep precommit staging local so their vocabularies never move into a central helper」。即每个 event owner 自己持有 pre-commit staging 状态，**不把词汇搬进中央 helper**。这是「显式接口 + 单一事实来源」的对偶：staging 是 owner-local 的，中央不 import 具体事件词汇。

## 5. provider-basic：自动触发的双路径

`BasicCompactionEngine extends CompactionEngine`，`inject = ['llm', 'tokenMeter', 'sessions']`。`static Config`（schemastery）：`thresholdRatio`/`retainRatio`/`retainTokens`/`summarizationProvider`/`summarizationModel`/`maxTokens`/`compactionRetries`/`maxOverflowRetries`/`modelPolicies`/`auto`（默认 true）。

### 5.1 `auto` 挂的四个 listener

`_registerAutomaticCompaction()`：

1. `agent/pre-step` → 每个 step 前 `compactIfNeeded(agent, 'pressure', signal)`。失败 catch 后 warn 并 `next()`（**turn 继续**）。`TargetPressureConfigError` 用 `warnedPressureConfigTargets` 做 warning suppression（同一 target 只 warn 一次）。
2. `agent/status` idle → `overflowRetries.delete(agent)`。
3. `session/event` `assistant/message` → `overflowRetries.delete(agent)`——**一次成功响应重置 overflow-recovery 序列**（即使 tool call 让同一 turn 继续下一个 request）。
4. `agent/request-error` → 见 5.3。

### 5.2 两个触发路径的差异

`compactIfNeeded` 里 `switch (trigger)` 两个 case 都是空 body（`break`），真正的差异在后续分支：

**pressure 路径**：
1. `routedTarget(session)` 拿最新 durable routed request 的 provider/model（无则 return null）。
2. `ctx.llm.resolveModelInfo` 拿 contextWindow → `resolveCompactSpec(policy, window)` 算 `thresholdTokens = floor(window × 0.8)`。
3. `measurement.totalTokens < thresholdTokens` → return null（**快满才压**）。
4. `prune`（可选）→ remeasure → 仍超阈值才继续。
5. **循环 `compactionRetries+1` 次**：`selectCompactableRange` → `compactRegion` → remeasure → 低于阈值 return result。
6. 循环耗尽仍超阈值 → throw。

**context-overflow 路径**（provider 确认溢出，强制）：
1. 不看 threshold。
2. `prune`（可选）→ remeasure。
3. `selectCompactableRange(..., retainTokens=0)`——**保留 0 tail，强制一次有用的平衡缩减**。
4. `compactRegion` 一次。

### 5.3 overflow 恢复的重试语义

`agent/request-error` handler，`failure.code === CONTEXT_WINDOW_EXCEEDED_CODE`：

- 记录 `generation = session.surface.replaceGeneration`。
- 跑 `compactIfNeeded(agent, 'context-overflow')`。
- **成功 + `replaceGeneration > generation`** → `overflowRetries.set(agent, retries+1)`，返回 `{kind:'retry'}`。
- **失败但 `replaceGeneration > generation`**（prune 落地了但 summary 失败）→ 同样是 retry：「A model-free prune can land before later summary work fails. That durable reduction is sufficient retry proof」——prune 的 durable reduction 足够证明值得重试，不能因为可选第二段 throw 就丢弃它。cancellation 仍优先（`signal.aborted` 时不 retry）。
- `maxOverflowRetries` 上限，超了 `next()`（保留原始 request error）。

**为什么需要 `overflowAgents: WeakMap<Session, Agent>` + `overflowRetries: WeakMap<Agent, number>` 双向**：`agent/request-error` 带 agent，`session/event`（成功响应）带 session 不带 agent，所以要用两个 weak map 双向关联来清理重试计数。

### 5.4 `summarize()` 是唯一 subclass 覆写 hook

`summarize(input, agent, signal?)` 是 `protected` 方法——**唯一**的 subclass customization 点。replay 和 durable mutation 策略**固定**，保证每个 pricing 决策都用单例 token meter。默认实现 `summarizeWithLlm`。

## 6. region：选界 + 单事务 + stability 分级 + 落地校验

### 6.1 `selectCompactableRange`（head-anchored 选界）

1. 校验 `meter` 的 surface 和 session surface 一致（长度 + seq 逐位）——**corrupt surface 检测**。
2. 从尾部倒着累加 token 到 `retainTokens`（默认 `floor(window × 0.16)`）→ `keepFromIdx`。
3. `while keepFromIdx > 0`，`toolPairingBalancedBefore` 回退到 balanced cut（**不切 tool-call/result 配对**）。
4. `keepFromIdx === 0` → return null（没有可压缩范围）。
5. 返回 `{ start: surfaceNodes[0], end: surfaceNodes[keepFromIdx-1] }`——**总是 head-anchored**（压缩最旧历史，保留最近 tail）。

### 6.2 `compactSurfaceRegion` —— 单事务

- `validateSurfaceRegion`：start/end 在 surface 里 + 不反向 + 边界 balanced（before/after）。
- `inspectCompactionEntryState`：倒着扫 events，独立拿三样（`openTurn` / `unmatchedCompactionStart` / `latestEndSeedSeq`），扫到 `compaction/end` 就停（说明最近事务已 close）。
- `assertCompactionInactive`：unmatched start 存在且不在 end-seed 之前 → busy。
- owner 判定：`options.owner === null`（手动）需 `openTurn === null`（idle）；`current-turn`（自动）需 `openTurn !== null`。
- **同步相邻 append `compaction/start`**（锁），然后才进入异步 summarize。
- `prepareCompaction` → `summarizeCompaction`（调 summarize + frameSummary + `createUserMessage` + **落地校验**）→ `assertStable` → `commitCompactionBody` → append `compaction/end`（`closed=true`）→ `completeCompaction`。

**落地校验**（在 `summarizeCompaction`）：`framedSummaryTokenCount >= shadowedTokenCount → throw 'summary is not smaller than the shadowed content'`。**压缩必须真省 token，否则不落地。**

### 6.3 两种 stability 分级

`assertStable: StabilityCheck` 二选一：

- `whole-surface`（自动）：`isDeepStrictEqual(current.nodes, prepared.measurement.nodes)`——整个 surface 不能变（因为 turn 里会注入上下文）。
- `selected-span`（手动 idle）：只校验选中 span 的 shadowedSeqs 和 pricing 不变；**span 外新增的节点 remain visible、不 invalidate summary**。因为 idle 注入可以坐在 marker pair 之间。

**为什么分级**：自动 compaction 跑在 open turn 里，任何新消息都会改 surface；手动 compaction 是 idle 的，只有选中 span 要稳，其它注入可以共存。用「需要多稳」匹配「并发注入的形态」。

### 6.4 失败：宁可留 unmatched start，不造假结束

```
catch (error) {
  failure = { error, stage: closing ? 'commit' : stage }
  if (!closing) {
    closing = true
    try { session.append('compaction/end', { ...lifecycle, error: errorChain(error) }); closed = true }
    catch (closeError) { failure = { error: closeError, stage: 'commit' } }
  }
}
```

失败时尝试 append 带 `error` 的 `compaction/end`（锁 matched）。**如果这个 end 本身 append 失败**，就留下 unmatched start（可检测的崩溃痕迹）。这与「假结束」（append 一个不带 error 的 end 谎称成功）相对——**宁可留可检测的孤儿锁，也不造假成功**。

错误分类 `throwManualFailure`：`commit`（stage='commit'）→ `changed`（SurfaceChangedError）→ `summary`（其它）。手动 path 的 `flush` 失败单独映射 `persistence`。

### 6.5 `buildSummarizationInput`

header 的 `system`/`tools` + `shadowedSeqs` 每个的 `deriveEventMessage`（surface 顺序）。**这就是「复用的对话前缀」**——摘要调用先复用 system prompt、tools、region 消息，再 append 指令。

## 7. summarizer：KV-cache 复用的摘要调用

### 7.1 指令 append 成 final user message（不是独立 system prompt）

`COMPACTION_INSTRUCTION` 是 8 个 section 的结构化 checkpoint 模板（Primary Request / Key Concepts / Files / Errors / Pending / Current Work / Next Step / Critical Context + Rules）。**它作为 final user message append 在 replayed conversation 之后**，而不是独立的 summarizer system prompt。

**为什么**：让辅助调用是「最近一次 routed request 的逐字节前缀」——复用 conversation 自己的 system prompt、tools、message 前缀在前，压缩指令在后——所以 provider 的 **KV cache 被复用而不是 invalidate**，几乎只花最后一条指令的成本。

### 7.2 `summarizeWithLlm`

- target 解析：`configured`（config 里的 summarizationProvider/Model）?? `latest`（`session.requestHeader()?.config`）?? `agentTarget`（agent.options）。三者都没有 → throw。
- messages = `input.messages` + `createUserMessage(COMPACTION_INSTRUCTION, source: {kind:'plugin', plugin:'dsh-compaction-basic'})`。
- `GenerateOptions`：`purpose: 'compaction'`，`sessionId: agent.session.id`，`maxTokens`，`signal`。
- `ctx.llm.stream` → `BlockAssembler`。
- `finishError`：`error`/`aborted` → fail-closed；`max-tokens` → `'summarization truncated at the token cap (incomplete checkpoint)'`。
- `summaryText`：拒绝 image（`UNSUPPORTED_CONTENT`），只留 text block。

### 7.3 合并旧摘要（二次压缩增量）

`frameSummary`：`CHECKPOINT_PREAMBLE` + `<compacted-summary>` 开标签 + summary + 闭标签。

指令里的 rule：**「If the conversation already contains a `<compacted-summary>` block, it is a PRIOR checkpoint. Do not copy it forward verbatim: preserve still-true facts, drop stale ones, and merge newer information into a single consolidated summary」**——二次压缩**增量合并**旧摘要，不 verbatim copy forward。

`CHECKPOINT_PREAMBLE` 让 replacement user message 成为 established context：「Treat the captured context as established background and build on it without restating it」。

## 8. config：解析（override + 互斥 + fail-loud）

- 默认：`thresholdRatio=0.8`, `retainRatio=0.16`, `maxTokens=8192`, `compactionRetries=1`, `maxOverflowRetries=1`, `auto=true`。
- `retainRatio` 和 `retainTokens` **互斥**（`validatePolicy`）；`retainRatio` 必须 `< thresholdRatio`（`validateRatioRetention`）。
- `summarizationProvider`/`summarizationModel` 必须**成对**（空或非空，`validateSummarizationPair`）。
- `modelPolicies`：exact provider/model override，**重复 target fail load**（` ` join key 判重）。
- `resolveCompactSpec`：`thresholdTokens = floor(window × thresholdRatio)`；`retainTokens` 显式或 `floor(window × retainRatio)`；`retainTokens >= thresholdTokens → TargetPressureConfigError`。
- `validateKeys`：未知 key throw——**stale/misspelled key 不被 default 藏住**。

## 9. pruner：免费裁剪（head/middle/tail + 码点切分）

`ToolResultPruner extends Service`，`inject = ['tokenMeter']`（因为要 pricing shadow-price 事件）。

- Config：`thresholdChars=8192`（码点）, `headChars=4096`, `tailChars=1024`。校验 `head + marker + tail <= threshold`。
- `pruneContent`：按 **Unicode code point** 切（`Array.from`，不 split surrogate pair），保留 head/tail，中间换 `PRUNE_MARKER = '\n\n[... tool result middle pruned ...]\n\n'`。**诚实边界**：grapheme cluster 仍可能被切（码点边界 ≠ 字素簇边界）。
- 校验 replacement 必须更小且在 threshold 内（`charsAfter > threshold || charsAfter >= totalChars → throw`）。
- `pruneSession`：snapshot surface 里的 tool/result → 每个超预算的：
  1. `session.append('compaction/prune', {...})`——**同步相邻**的 shadow-price（`tokenMeter.estimateMessage`）。
  2. `session.append('tool/result', {...}, { surfaceOp: replace, sourceEventSeqs: [seq] })`——**保留完整 event data 只改 content**（`freezeMessage`），cite 被 shadow 的节点让 replay 恢复 replacement input。
- 返回 `PruneResult { pruned, charsRemoved }`（码点 savings 聚合）。

**tradeoff**：摘要压缩保护 KV cache（贵换省）；pruner 牺牲 KV cache（省换费）——但只在「反正要重建历史」时跑（作为 summary 前的免费预处理，能降下去就省了那次 LLM 调用）。

## 10. consumer：command-compact（thin adapter）

`/compact` 命令，`inject = ['commands', 'compaction']`。**无状态、无事件流**（invariant 空）。

- `executeCompact`：无参数才跑（否则 USAGE）；调 `ctx.compaction.compactNow(invocation.agent, invocation.signal, invocation.commandId)`。
  - `null` → `'No compactable history yet.'`
  - 成功 → `'Compacted N history items (~M tokens).'` + `sourceEventSeq: result.summarySeq`（presentation correlation）。
  - `ManualCompactionError` → `expectedFailure` 映射成 concise human-only 文本（6 code 各一条人话）。`changed`/`summary` 都提示「conversation unchanged; the attempt is recorded in the session log」。
  - signal.aborted → `'Compaction cancelled.'`（**cancellation 优先级高于 error 分类**）。
- `apply` 的 teardown 顺序（`ctx.effect`）：
  ```
  ctx.effect(function* () {
    yield async () => { await Promise.allSettled(active) }  // drain：先等 in-flight handler 静默
    yield ctx.commands.register({...})                       // 再注册
  })
  ```
  **复合 teardown 是 LIFO**，所以 drain 先于 register 的 dispose 执行——没有新 invocation 能进入 while already-started handler quiesce。`active` set 用 `void operation.then(retire, retire)` 双分支 retire 且不 rethrow，避免派生 observer promise 变成 unhandled mirror。

## 11. 可迁移洞察

1. **append-only 逼出 replace，replace 强于 delete**：账本只追加不删，压缩不能「删历史」，只能「追加 replace 节点 shadow 旧区间」。delete 只能「少」，replace 还能**可逆 + 可审计**（被 shadow 的原文仍在账本）。
2. **锁是时间点，不是容器**：`compaction/start` 先 append、`end` 最后——崩溃留**可检测孤儿锁**（start 无 end），而不是「假结束」。unmatched start 在更晚的 `session/end-seed` 之前 = 早先 lifecycle 的 stale 证据，忽略。**宁可留可检测的崩溃痕迹，也不造假成功。**
3. **shadow-price 协议**：replace 前同步相邻 append 一个计量事件记「盖掉值多少」，纯消费者无状态减法。这是「事件溯源里 replace 可审计」的解法——replace 记「谁被盖」、shadow-price 记「盖掉值多少」，消费者只读不记。
4. **落地校验「必须真省」**：`summary token >= shadowed token → 拒绝`。压缩的 value proposition 是省 token，不省就不落地，不追求「形式上压缩了」。
5. **两阶段提交验证**：invariant 在 `internal/dispatch`（pre-commit）validate + stage，在 `session/event`（committed）apply，并断言「committed 事件必有 staged transition」。任何 committed 的 compaction 事件都经过了验证。staging 保持 owner-local，不把词汇搬进中央 helper。
6. **stability 分级匹配并发注入形态**：自动（open turn）要 whole-surface 不变，手动（idle）只要 selected-span 不变。用「需要多稳」匹配「谁在并发写入」。
7. **KV-cache 复用靠「指令 append 成 final message」**：摘要调用复用 system/tools/messages 前缀 + append 指令，使调用是对话前缀的**逐字节前缀**，复用 provider warm cache——而不是独立 system prompt（那会 invalidate cache）。
8. **免费裁剪 vs 付费摘要的 tradeoff 显式化**：pruner 牺牲 KV cache（省换费）、摘要保护 KV cache（贵换省），但 pruner 只在「反正要重建历史」时跑。**先免费、后付费**的漏斗，免费那级降下去就省了那次 LLM 调用。
9. **surface position span ≠ 数字 seq interval**：replace 后 seq 非单调，`shadowedRange` 是 position span（start 可 > end），`shadowedSeqs` 是权威集合。这是「replace 破坏 seq 单调性」的直接后果，API 必须明说。
10. **溢出恢复的「durable progress = retry proof」**：即使 summary 失败，只要 prune 落地（replaceGeneration 前进），就 retry——prune 的 durable reduction 足够证明值得重试。cancellation 仍优先。
11. **seam 不拥有定价，单例拥有定价**：`ctx.tokenMeter` 单例拥有 estimation + replay，backend 拥有 retention + 排序 + routed 调用。责任切分让「定价」只有一个来源，backend 换策略不换定价。
12. **指令里写「合并旧摘要」**：二次压缩增量合并旧 checkpoint，不 verbatim copy forward——把「去重旧摘要」这个语义判断交给模型，代码只做可靠的部分（append + 校验）。

## 源文件（全部读毕）

**SD**：`packages/compaction/compaction/src/{index,types,tool-pairing,checkpoint,brand,invariant}.ts`

**provider**：
- `packages/compaction/compaction-basic/src/{index,region,summarizer,config,types,invariant}.ts`
- `packages/compaction/compaction-tool-result-pruner/src/{index,config,types,invariant}.ts`

**consumer**：`packages/compaction/command-compact/src/{index,invariant}.ts`

**官方子系统文档**：`docs/subsystems/compaction.md`
