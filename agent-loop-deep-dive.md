# agent-loop deep-dive —— 推理-行动循环本体

> 本文是 spine 上半段（session → system-prompt → tools → agent → agent-loop → llm）中 **agent + agent-loop** 两个包的展开。session-log 那篇讲了「事实怎么记」，这篇讲「**循环怎么转**」——`ReactLoopAgent` 的状态机、turn/step 边界、每一步怎么从 session log 派生请求、工具调用怎么并发调度、以及「Model-visible ⟺ logged」不变量在哪里被**代码强制**（不只是文档声明）。
>
> 一句话定位：agent 是「抽象层」（live registry + 工厂委托 + initiator 作用域 + 机器扩展点的事件词汇），agent-loop 是「具体驱动」（`ReactLoopAgent` 状态机 + 工厂 + 纯请求折叠 + 工具调度）。两者合起来是「每次 AI 调用的必经路径」。

---

## 0. 包地图（2 包 15 文件）

```
packages/core/agent/         抽象层：registry + 工厂契约 + initiator + 事件词汇
  src/index.ts               AgentRegistry（live registry + 工厂委托 + AsyncLocalStorage initiator）
  src/runtime-types.ts       Agent 接口 + AgentStatus + PreStepDecision + 机器扩展点事件词汇
  src/types.ts               agent/inbox/spliced durable 事件（merge-extensible 注入 SessionEventMap）
  src/inbox.ts               Inbox（pending-message 列表的 replay-once 投影）
  src/consumed-work.ts       foldConsumedWork（log 如何记账「消耗的工作」）
  src/dispatch.ts            agentEvents 融合派发器（scope carrier + payload 注入 agent）
  src/model-selection.ts     installModelSelection（可变 model 选择耦合到 prompt/request）
  src/invariant.ts           agent/status 无重复转移不变量

packages/core/agent-loop/   具体驱动：ReactLoopAgent + 工厂 + 纯折叠 + 工具调度
  src/agent.ts               ReactLoopAgent（THE 状态机：phase/turn/step/kick/preStep/step/buildRequest）
  src/index.ts               AgentLoop 工厂（create/resume/prepare/publish/dispose + 配置驱动）
  src/constants.ts           DEFAULT_MAX_PARALLEL_TOOL_CALLS = 10
  src/invariant.ts           request-reconstruction 不变量（llm/stream prepend 校验）
  src/request-build.ts       resolveSeedConfig + finalizeRequest（纯请求折叠）
  src/runtime-context.ts     RuntimeContextProjection（durable 动态 runtime context 快照）
  src/tool-calls.ts          executeToolCalls（有界滚动池调度器）
```

---

## 1. Agent vs AgentLoop —— 又是一次三角色递归

capability seam 的三角色在这里**第三次出现**（第一次是 shell 的 SD/Provider/Consumer，第二次是 persistence 的 SD/coordinator/backend）：

```
SD        AgentRegistry（`ctx.agents`：live registry + 工厂委托 + initiator 作用域）
            │ 委托
契约      AgentFactory（agent 包里的接口：createAgent / resume —— consumer 不依赖 agent-loop 包）
            │ 实现
Provider  AgentLoop（`@deepseek-ai/dsh-agent-loop`：工厂 + ReactLoopAgent 驱动）
```

**关键**：`AgentFactory` 接口放在 `dsh-agent` 上（不是 `dsh-agent-loop`），所以 consumer（比如 ACP bridge）**只依赖 `ctx.agents` 编程，不 import 具体 loop 包**——`setFactory` 由 loop 在构造时注册。`AgentHandle` 是「owned agent + disposer」——disposer 是 **capability**，只有 holder 能拆掉这个 agent；但注册工厂的 provider 也是**结构 owner**（scoped agent 依赖 provider 的 service API），provider unload 会停并 drain 它造的所有 live handle。

`AgentRegistry` 本身还做两件大事：

1. **initiator 作用域**（`AsyncLocalStorage<Agent>`）：把「发起这次调用的 Agent」穿过 process-local 的异步 driver 链。`currentInitiator()`（可选，agentless 调用也支持）vs `requireInitiator()`（契约禁止 agentless 时用）vs `withInitiator`/`withoutInitiator`。**这是 tool-calls 里 `ctx.agents.requireInitiator()` 找到 agent 的机制**。注释反复强调：ambient presence **既不是 liveness proof 也不是 authorization**——subject/owner 显式，worker/process/persistence/wire 边界处 identity 显式。
2. **typert lookup**：`agent` lookup 注册（`parameter: 'agent'`，wire 上只有 `agentId` = SessionId），还有 `contexts.registerHost('agent')` 把 agentId resolve 成 `Agent.ctx`。

---

## 2. 机器的事件词汇（runtime-types.ts）—— 全是扩展点

`Agent` 接口 + Cordis Events 里 16 个事件，分成三类：

**生命周期（emit）**：`agent/created` / `agent/disposed` / `agent/status`（`idle` ⇄ `running`）/ `agent/inbox/inserted` / `agent/inbox/claimed` / `agent/inbox/discarded` / `agent/session-start`。

**机器的扩展点（waterfall / serial）**—— 这是「插拔」在 loop 里的精确位置：

| 事件 | mode | 语义 |
|---|---|---|
| `agent/pre-step` | waterfall | 拒绝一个 proposed step，或替换进入它的 messages。`next()` 保留当前 messages |
| `agent/request` | waterfall | 替换 frozen call config。`next()` 得到 machine 会用的 config（首个请求是 agent options，之后是 logged header）。**不能 mutate messages**（模型可见内容必须走 logged channel） |
| `agent/request-error` | waterfall | 处理一次失败的 model-request。返回 `{kind:'retry'}` 而不调 `next()` = 接管恢复；否则默认 `undefined` 让失败 terminal |
| `agent/turn-stopping` | serial | turn 即将关闭：模型无欠响应（无 live tool call、无 fresh steering）。**awaited 在 boundary commit 前**——listener 反对就 `steer(...)`，machine 重读 inbox：fresh steering 再跑一步，没有就关 turn。**数据决定，listener 顺序改不了结果** |

**错误通知（emit）**：`agent/error`。

`PreStepDecision = {kind:'reject'} | {kind:'enter', messages}`；`RequestErrorAction = {kind:'retry'} | undefined`；`AgentStatus = 'idle' | 'running'`（`maintenance` 对外仍报 `idle`）。

`agent/turn-stopping` 的注释尤其精确：**「inverse control（提前停工具循环）也是 data」**——一个 tool result 带 `concludesTurn` 就在它的 step 结束 turn；而 turn 关闭**绝不短路已经提交的 next-step work**（same-step 的 additionalContexts 或 racing steering 仍跑，turn 只在 inbox drain 后关）。

---

## 3. Inbox —— pending-message 的 replay-once 投影（agent/inbox.ts）

Agent 有两个 **durable pending-message 列表**：`next-turn`（每个 turn 一条）和 `next-step`（下个 step boundary 的输入）。Inbox 是它们的投影，**replay-once**（构造时从 `session.header.seedLength` 起重放 `agent/inbox/spliced` 事件）。

```ts
type InboxState = Record<'next-turn' | 'next-step', UserMessage[]>
```

**durable splice 事件**（types.ts 注入 SessionEventMap）：

```ts
'agent/inbox/spliced': { target, start, removedCount?, inserted, outcome?: 'canceled' }
```

**核心纪律（`mutate`）**：**durable event 在 live projection mutate 之前提交**——同步 `session/event` observer 读的是 pre-splice 列表，能从 normalized coordinates 重建被删的消息。

**`validate` 的双重检查**：splice 坐标必须落在当前 projection 内，且 splice 后（跨两个列表）**不能有重复 message id**。所以 inbox 是「pending identity 唯一」的强保证。

**`claim`（step-boundary 读）**：先取全部 next-step，若 target 是 `next-turn` 再取 1 条 queued turn，对每条 claimed 发 `notifications.claimed(message, turn)`。**纯删除**（durable splice 是 deletion）。`clear()` 先清 next-step 再清 next-turn。

**`agent/status` 生命周期**：waking delivery 进入 `running` 同步（在 reserve cancellation 后）；`idle` 表示没有 driver 残留。

---

## 4. ConsumedWork —— 「消耗的工作」怎么记账（agent/consumed-work.ts）

**问题**：turn/step 词汇**本身不能回答**「这个 turn 消耗了哪些 work」。一个 turn 在第一个 step 前停下，留下的 `turn/end` 形状和「rejection 或 empty claim 产生的 balanced no-op turn」**一模一样**——单独读 turn 要么把 cut-short work 记成 finished，要么把每个 no-op 判成有罪。

**缺失的事实是 inbox 自己的记录**：`Inbox` 用 `removedCount` 记每次 mutation，用 `outcome:'canceled'` 标记「取消」，把「claim 了输入的 turn」和「work 被 drop 没 run」分开。

`foldConsumedWork(events)` 单遍 fold，维护 `stepped`/`claimed`/`open`：

- `turn/start` → open = turn
- `step/start` → stepped.add(turn)
- `agent/inbox/spliced`：`outcome === 'canceled'` 且 `inserted.length === 0` → `droppedUnrun = true`（**replacement 让 work 以新 id 保持 pending，所以只有「什么都不留的 cancellation」才 drop**）；否则 open 非空 → claimed.add(open)
- `turn/end` → `stepped.delete(turn) || (claimed.delete(turn) && accountsForClaim(reason))` 就 `end = event`

`accountsForClaim`：只有 `completed` 返回 `false`（claim 被 rewrite 掉后 nothing left to run）；`blocked`/`aborted`/`interrupted`/`error` 都返回 `true`（blocked end 也是那输入的 ending——pre-step rejection 丢弃了 claimed messages）。

---

## 5. ReactLoopAgent 状态机（agent-loop/agent.ts）—— THE 循环

### 5.1 Phase

```ts
type Phase =
  | { kind: 'idle'; lastTurn: number }
  | { kind: 'maintenance'; abort; lastTurn; wakeRequested: boolean }
  | { kind: 'running'; abort; turn; step; wakeRequested: boolean }
```

`status` getter：`idle`/`maintenance` → `'idle'`，`running` → `'running'`。`setPhase` 只在 status 翻转时 emit `agent/status`。

### 5.2 wake 与 latch（`send` / `wakeDriver`）

- `send(message, target, wakeup)`：**waking input 不能 join 一个 aborted activity**——所以 `wakingAfterAbort = wakeup && phase !== idle && abort.signal.aborted`，此时 target 落到 `next-turn`。插入后 `wakeDriver(wakingAfterAbort)`。
- `wakeDriver`：非 idle 时，`reason.kind !== 'disposed'` 且（maintenance 或 wakeAfterAbort）→ **latch `wakeRequested`**（converge 时 replay）；disposed 永不 latch（teardown 不等 model turn）。idle 时直接开 driver，`loopCtx.agents.withInitiator(this, () => this.kick())`——**整个 driver 跑在 initiator 作用域里**。
- 注释里点了一个 bug-fix 背景（`cancel-convergence wake latch`）：**idle 时发的 wake 永远开 turn boundary，即使消息被清掉**；只有 latched replay 在 queue 不再持有 wake 时才 suppress。

### 5.3 `turn()` —— 一个 turn 的生命周期

```
append 'turn/start' {turn}
phase.turn = turn; turnEnds = null; target = 'next-turn'
loop {
  signal.throwIfAborted()
  step = phase.step + 1
  decision = preStep(target, {turn, step})
  reject → turnEnds = {kind:'blocked'}; return false
  turnEnds && decision.messages.length === 0 → break          // 没有新输入，关 turn
  phase.step === 0 && decision.messages.length === 0          // 被移走的 waking message
    → turnEnds = {kind:'completed'}; return false              //   拥有 initial turn boundary，但零 model 调用
  append 'step/start' {turn, step}
  phase.step = step
  for message of decision.messages → append 'user/message' {surfaceOp:'append'}
  stepEnd = await step(stepPrompt)
  if turnEnds === null || turnEnds.kind !== 'max-tokens' → turnEnds = stepEnd   // max-tokens sticky
  finally append 'step/end' {turn, step}
  if turnEnds && inbox.nextStep.length === 0 → serial 'agent/turn-stopping'
  if turnEnds && inbox.nextStep.length === 0 → break
  target = 'next-step'
}
finally append 'turn/end' {turn, reason: turnEnds!}
if !inbox.hasPending → return false
phase.abort = new AbortController(); phase.wakeRequested = false; phase.step = 0
return true   // 还有一个 turn
```

**几个精确的语义**：

- **max-tokens sticky**：`if (turnEnds === null || turnEnds.kind !== 'max-tokens') turnEnds = stepEnd`——一旦某步撞到 token 上限，**后面的 normal completed step 不能把 turn 结果 downgrade**。
- **`phase.step === 0 && messages.length === 0` → completed**：一个被移走的 waking message（或 rewrite 成空的 enter decision）**仍拥有 initial turn boundary，但花零 model 调用**。
- **turn 结束条件是「数据」**：`turnEnds && inbox.nextStep.length === 0`——只有当「有 turn 结束 reason」**且**「next-step inbox 空了」才 break。`agent/turn-stopping` 给了 listener 一个 `steer()` 机会再喂一步。
- **错误结构化**：`signal.aborted` → `{kind:'aborted', reason}`；否则 `error instanceof LlmError ? error.failure : {message: errorChain(error), code:'UNKNOWN'}`。**每个 failure 都 flatten 成可序列化的 `LlmFailure`**。
- **turn 之间换新 AbortController**：`phase.abort = new AbortController()`——旧 controller 上设的 latch 变 stale，live driver 自己 claim queue。

### 5.4 `step()` —— 一个 step 的 model 调用循环

```ts
while (true) {
  { request, preparedCall } = await buildRequest(turn, step, tools, system, deriveMessages(), signal)
  assembler = new BlockAssembler(); chunkSeqs = []
  stream = preparedCall?.stream(request) ?? llm.stream(request)
  for await chunk → chunkSeqs.push(append 'assistant/chunk').seq; assembler.push(chunk)
  finish = assembler.finish
  if error/aborted → 'agent/request-error' waterfall → retry? continue : throw LlmError
  message = createAssistantMessage({ content: assembler.blocks(), source: {provider, model, replayState?} })
  append 'assistant/message' {surfaceOp:'append', sourceEventSeqs: chunkSeqs}
  if max-tokens → return {kind:'max-tokens'}
  toolCalls = message.content.filter(tool-call)
  if none → return {kind:'completed'}
  { concluded } = executeToolCalls(...)
  return concluded ? {kind:'completed'} : null     // null = 同 step 再跑一步（工具结果回喂）
}
```

**关键**：`assistant/message` 的 `sourceEventSeqs: chunkSeqs`——surface 事件 cite 所有它由之派生的 `assistant/chunk` seq（呼应 session-log 的 provenance）。**`null` return 是「同 step 内再跑一步」**——工具结果回喂模型，不关 step（step 是「一个模型调用 + 它的工具」还是「一个模型调用」？——从代码看，`step/start` 到 `step/end` 包着整个 `while(true)`，包括多次工具往返）。

### 5.5 `buildRequest` / `persistRequestState` —— 每次请求从 log 派生

```ts
buildRequest:
  seedConfig = resolveSeedConfig(options, session.requestHeader(), requestHeaderLogged)
  { config, preparedCall } = resolvePreparedCall(seedConfig, turn, step, signal)
  header = persistRequestState(config, preparedCall, system, tools)
  request = finalizeRequest(header, deriveMessages(), session.id, signal)
```

`persistRequestState`（**side-effecting**——append `request/header` + `request/context`）：

```ts
header = canonicalHeader({ config, adapterDefaults?, system?, tools? })
baseline = session.requestHeader()
if !requestHeaderLogged:
  append 'request/header' {header, reason: baseline === undefined ? 'initial' : 'resume'}
  requestHeaderLogged = true
else if baseline === undefined || !headerEquals(baseline, header):
  append 'request/header' {header, reason: 'change'}
// request/context：只在 provider/model/contextWindow 变了才 append
```

**`reason: 'initial' | 'resume' | 'change'`** 区分三种 header 落点。`headerEquals`（session-log 里的 fold cache）决定「log 未变时不重复 append header」。

---

## 6. 纯请求折叠（agent-loop/request-build.ts）

从 driver 抽出的两个纯函数（**可隔离单测**）：

- **`resolveSeedConfig`**：折 declared route + restored exact-model effort 进 seed。`requestProposal` 先把 adapter-derived 值剥掉（`adapterDefaults.reasoningEffort === true` 就删 `reasoningEffort`），让 plugin 看到的是「用户声明值」而非 adapter 推导值。`requestHeaderLogged` 决定是「fold persisted header」还是「从 options 新起」。返回 `deepFreeze(structuredClone(...))`。
- **`finalizeRequest`**：`markAgentLoopRequest(deepFreeze({...header.config, messages, system?, tools?, sessionId, signal}))`。**frozen + branded**——`markAgentLoopRequest` 是 invariant 识别 loop-built request 的标记。

---

## 7. 「Model-visible ⟺ logged」的代码强制（agent-loop/invariant.ts）

这是全地图最硬的一条不变量——**不是文档声明，是 `llm/stream` 的 prepend listener 每次请求都跑**：

```ts
ctx.on('llm/stream', (options, next) => {
  if (!isAgentLoopRequest(options)) return next()     // 只查 loop-built request
  if (!Object.isFrozen(options)) fail('a loop-built request must be frozen')
  if (options.sessionId === undefined) fail('must carry a session id')
  if (!ctx.sessions.get(options.sessionId)) fail('must carry a live session id')
  if (!Object.isFrozen(options.messages)) fail('messages must be frozen')
  if (!events.some(step/start)) fail('no step/start in session log')
  if (foldRequestHeader(events) === undefined) fail('no request/header')
  // 核心：dispatch-time durable derivation 必须等于发出的 messages
  if (JSON.stringify(options.messages) !== JSON.stringify(session.deriveMessages()))
    fail('log-reconstruction desync')
  // header 也逐字段对齐
  if (!headerMatches) fail('diverges from the folded request header')
  return next()
}, { global: true, prepend: true })
```

**`prepend`** 防「一个 short-circuiting replay listener 静默跳过检查」。`headerMatches` 逐字段比 `model/system/temperature/maxTokens/stop/tools`。

**这就是 §〇「enforcement」的具体代码**：fresh `Session` 独立重建（`deriveMessages()` + `foldRequestHeader()`）与 live cache 对比——cache 不能自证。

---

## 8. 工具调度器（agent-loop/tool-calls.ts）—— 有界滚动池

`executeToolCalls(ctx, turn, step, toolCalls, signal, acceptContext)` 调度一个 assistant step 的 tool calls。

**输入**：model 顺序的 `ToolCallBlock[]`，每个 `exec = { callId, name, arguments(parseArguments: raw? JSON.parse : raw), agent, signal }`。`agent = ctx.agents.requireInitiator()`——**initiator 作用域在这落地**。

**核心机制**：

- **`ctx.tools.executionMode(first.exec).kind`** 决定 grouping：`parallel` → 整个剩余组，否则单 call barrier（exclusive）。
- **`TOOL_RUNTIME_SCHEDULER`** 三个 prepare 结果：`dispatch`（异步 body）/ `post-result`（同步已产，要 finalize）/ `final-result`（已产）。
- **`fillPool`**：`while (!aborted && nextToStart < len && inFlight.size < maxParallelToolCalls)`——`maxParallelToolCalls`（默认 10）是**有界池**；parallel 组里 next call 若被 reclassify 成非 parallel 就 break（**registry 变化能造 barrier**）。
- **`commitReady`**：`committed` 只跨 **contiguous model-order slots** 推进——「dispatch 可重叠，policy/result/result context 保持 model-ordered」。
- **abort**：`appendSkippedToolCall` 给每个未 start 的 call 记录 `tool/call` + 合成 `tool/result`（`TOOL_ABORTED_BEFORE_DISPATCH`，isError）——**replay 保持 valid**。
- **scheduler failure**：stop 新 dispatch，`Promise.allSettled` 已 start 的，**不 fabricate tool result**，reject 第一个 failure（与 abort 不同——abort 是合法终止，scheduler failure 是内部错误，不该伪造结果）。

`appendToolResult` 把 `result.error.info` → `error`、`result.meta` → `meta`，`sourceEventSeqs: [callSeq]`（cite 它自己的 `tool/call`）。`concludesTurn` → `concluded`，回传到 `step()` 决定「工具结果直接结束 turn」。

---

## 9. 工厂的生命周期与 teardown（agent-loop/index.ts）

### 9.1 `prepare` —— 三个 owner 的 deactivation 融合

一个 agent 的生命周期被**三个 owner** 融合，各有自己的 reason：

```ts
abort = new AbortController()
callerSignal → onCallerAbort          // 调用者取消
ownership.signal → onFactoryTeardown  // 工厂 teardown
ownerCtx.effect → 返回 dispose(true)   // owner fiber unload
```

**在资源存在之前就注册 disposer**（over mutable slots）——「unload 在 scope 还在 mint 时到达，找到的是 working disposer 而非 leak」。`dispose` memoized（`disposing ??= ...`），**reverse teardown**：`cancel({kind:'disposed'}) → whenIdle() → scope.dispose() → detachAgent() → detachSession()`。

### 9.2 `publish` 的精确顺序

```ts
detachSession = agent.ctx.sessions.enter(session)
detachAgent = loopCtx.agents.enter(agent, ownerCtx.agent)
agent.ctx.sessions.announce(session)
loopCtx.agents.announce(agent)
emitAgentEvent(agent, 'agent/session-start', { source })
```

**session 先 announce，agent 后 announce**；`agent/session-start` 是「第一个 startup-driving 扩展点」。每个 announce 之间 `assertLive()`（同步 announce/session-start listener 可能已开始 teardown）。

### 9.3 `setup` 是「composition-only，never drives」

```ts
setupCommit = await raceAbort(setup?.(prepared.agent.ctx), prepared.signal, id)
setupCommit?.commit()       // 同步 commit 在 publication 边界前跑
return prepared.publish(source)
```

**Setup 在 mint `agentCtx` 之后、插入/announce session 或 agent 之前 await**——observer 永远看不到 partially configured world。`commit()` 在「每个 setup await settle 之后、registry publication 之前」同步调用，让 mutable provisioning 在 exact publication boundary 重验。setup throw / commit throw / owner disposal 都 rollback，不 publish 任何一个 id。

### 9.4 config-driven agents + resume 的 load barrier

`resumeWith` 的 load 用 `AbortSignal.any([options.signal, ownerAbort.signal, ownership.signal])` 融合三个取消源，`raceAbortCall` 在取消后 `releaseAbandoned`（`abandoned[Symbol.dispose]()` 释放 reservation）。`restoreOrCreateConfigured`：remount 时先 `resumeWith`，只有**真正 absent 的 artifact**（`list()` 里查不到 id）才 fall back 到 first create——corruption/backend failure 保持 loud。

---

## 10. RuntimeContextProjection —— durable 动态上下文（agent-loop/runtime-context.ts）

Agent 有一个「动态 runtime context」快照（工具状态、环境等，system-prompt 渲染），**只有变化时**才作为 `user/message` 追加。

- `retained: {seq, text} | null | undefined`：`undefined` = 从未有快照；`null` = 无 retained。
- `project(current, sections)`：retained 与当前相同 → 返回 `undefined`（不产生消息）；`current.length === 0` → `CLEARED` marker（"Current runtime context: none..."）；否则 `createUserMessage`，`source.kind === 'plugin' && source.plugin === SOURCE`（标记 owned）。
- `isOwned` 只认 `source.kind === 'plugin' && plugin === '@deepseek-ai/dsh-system-prompt'`——**其他 plugin 的 user/message 不动**。
- `session/event` listener：owned user/message → 更新 retained；`isReplacementSurfaceEvent` 且 cite 了 retained.seq → `retained = null`（被 compaction 替换掉 → 无 retained）。

---

## 11. Model selection（agent/model-selection.ts）

`installModelSelection(agentCtx, selection)` 把一个可变 model 选择**耦合到 prompt assembly 和 request routing**，两个 listener 保证「并发切换在**后一个 step** 生效，而不是把两个 surface 撕裂」：

- `system-prompt/assemble`：snapshot `selection.current` → 应用到 variables 的 provider/model，同时 `selection.assembled = selected`。
- `agent/request`：`next()` 拿到 config 后，用 `selection.assembled` 覆盖 provider/model/reasoningEffort。**absent effort 清掉 inherited effort**，恢复 selected model 的 provider/default。

---

## 12. 跨层洞察

1. **「机器」和「机器扩展点」是同一个事件词汇**：`agent/pre-step` / `agent/request` / `agent/request-error` / `agent/turn-stopping` 不是「插件 API」和「核心循环」两套东西——它们就是循环里 `dispatch.waterfall/serial` 的那几个 call site。**循环本身就是一个 waterfall 链的骨架**，plugin 在骨架上 hook。`agent/turn-stopping` 的「数据决定，listener 顺序改不了结果」是这种设计的极致：控制流也是 data（steer / concludesTurn），不是 imperative 权限。

2. **initiator 作用域是「进程内因果归因」的唯一机制**：`ctx.agents.requireInitiator()` 让 tool-calls 知道「谁在驱动这次调用」，而不用把 agent 显式传遍每个函数签名。但它**不是 liveness 也不是 authorization**——注释花了大量篇幅澄清这条边界（worker/process/persistence/wire 处 identity 仍显式）。

3. **`Model-visible ⟺ logged` 是每请求的运行时断言，不是设计原则**：agent-loop/invariant.ts 的 `llm/stream` prepend listener，每次模型请求都 `JSON.stringify` 对比 `deriveMessages()` 和 `foldRequestHeader()`。`prepend` 防短路。这是「投影是纯代码」的**自我验证**——derive 在 dispatch-time 重算一遍，和发出的请求逐字节比。

4. **`requestHeaderLogged` + `reason: initial/resume/change` 是「增量 header 落点」的最小协议**：首次请求 header 落 `initial`/`resume`（看有无 persisted header），之后只在 `headerEquals` 失败时落 `change`。这让「请求可重建」的 header 部分也是 append-only + 增量，呼应 session-log 的 fold cache。

5. **工具调度器的「model-ordered commit」是 replay 正确性的关键**：dispatch 可并发（有界池），但 `commitReady` 只跨 contiguous model-order slots 推进——`tool/result` 的落盘顺序就是 model 顺序，`sourceEventSeqs: [callSeq]` cite 自己的 call。abort 时未 start 的 call 补合成 error result，**保证 log 永远 balanced**（每个 `tool/call` 都有对应 `tool/result`），这是 session-log 的 invariant 在调度层的落点。

6. **「balanced no-op turn」是设计里反复出现的难题**：consumed-work.ts 开篇就说——turn/step 词汇区分不了「cut-short work」和「no-op turn」，所以 inbox 的 `removedCount`/`outcome:'canceled'` 是**额外的事实来源**。这是「log 只记事实，不记意图」的代价：意图（这个 turn 到底消耗了什么）必须从**多个事实**的交叉折叠里推出，而不是存一个字段。

---

## 源文件索引

| 概念 | 文件 |
|---|---|
| AgentRegistry（registry + initiator + 工厂委托） | `packages/core/agent/src/index.ts` |
| Agent 接口 + 机器事件词汇 | `packages/core/agent/src/runtime-types.ts` |
| inbox/spliced durable 事件 | `packages/core/agent/src/types.ts` |
| Inbox（pending 投影） | `packages/core/agent/src/inbox.ts` |
| ConsumedWork 记账 | `packages/core/agent/src/consumed-work.ts` |
| 融合派发器 | `packages/core/agent/src/dispatch.ts` |
| model selection | `packages/core/agent/src/model-selection.ts` |
| agent/status 不变量 | `packages/core/agent/src/invariant.ts` |
| ReactLoopAgent 状态机 | `packages/core/agent-loop/src/agent.ts` |
| AgentLoop 工厂 | `packages/core/agent-loop/src/index.ts` |
| request-reconstruction 不变量 | `packages/core/agent-loop/src/invariant.ts` |
| 纯请求折叠 | `packages/core/agent-loop/src/request-build.ts` |
| runtime context 投影 | `packages/core/agent-loop/src/runtime-context.ts` |
| 工具调度器 | `packages/core/agent-loop/src/tool-calls.ts` |

---

> agent-loop 挖穿。这是「每次 AI 调用」的本体：`ReactLoopAgent` 状态机在 turn/step 边界间转动，每一步从 session log 派生 frozen 请求，`llm/stream` 前的不变量逐字节验证「Model-visible ⟺ logged」，工具调用在 model-ordered 约束下并发调度。
