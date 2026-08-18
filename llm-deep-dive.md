# llm deep-dive —— adapter seam：请求怎么发出、响应怎么解析、失败怎么归一

> 本文是 spine 里 **llm** 段的展开，也是 spine 的**最后一段**。它在「capability seam 三角色」里是一个特殊例子——横切一节明说：「LLM seam 就把 SD+Consumer 折进 `dsh-llm`（Consumer 是 loop 本身），adapters 是 Provider」。所以这个包**既是 SD（`LlmRuntime` 拥有 `ctx.llm`）又是 Provider 契约（`LlmAdapter` abstract），消费者是 agent-loop 自己**——没有第三方的 consumer 包。
>
> 一句话定位：llm 是「**每次模型调用的最后一道闸**」——`llm/stream` waterfall 是唯一拦截点（agent-loop 的 request-reconstruction 不变量、llm 自己的 stream-grammar 不变量都挂在这里）；`LlmRuntime` 管 adapter 注册表和可拦截的流式调用；`LlmAdapter` 是 provider wire 的抽象；`BlockAssembler` 把原始 chunk 流拼成不可变 message；`normalizeLlmFailure` 把 adapter 抛出的任意值归一成可序列化的失败事实。
>
> 与已写几篇的衔接：system-prompt 讲「模型看到的世界观怎么组装」，这篇讲「组装好的请求怎么发出去、adapter 的响应怎么解析回 message、失败怎么变终端 finish chunk」。agent-loop `step()` 里 `assembler.push(chunk)` 和 `executeToolCalls` 之后的一切，都落在这篇的 `LlmRuntime.stream` / `BlockAssembler` / `adapterStream`。

---

## 0. 包地图（1 包 14 文件）

```
packages/llm/llm/src/
  index.ts             LlmRuntime 服务 + LlmAdapter abstract + PreparedLlmCall + 注册表原子交换
  types.ts             GenerateOptions / StreamChunk / ContentBlockMap / FinishReasonMap / TokenUsage / ToolSchema
  message.ts           Message（不可变单表示）+ MessageSourceMap + ContextForm + create*Message
  assembler.ts         BlockAssembler（增量 chunk→message，max-tokens 丢 tool-call）
  error.ts             HarnessError + 规范 code + 正则分类器 + errorChain（hostile-safe）
  adapter-failure.ts   normalizeLlmFailure（任意 thrown 值 → 可序列化 LlmFailure）
  call-config.ts       LlmCallConfig + callConfigEquals + markAgentLoopRequest + deepFreeze
  retry-policy.ts      RetryPolicyConfig（normal/always）+ resolveRetryPolicy
  brand.ts             MessageId / CallId / ProviderRequestId / ReasoningEffortId（Branded）
  content.ts           contentHasImage（递归图遍历）+ materializeBlock（单一构造点）
  api-key.ts           normalizeApiKey（printable-ASCII 传输不变量）
  attribution.ts       APP_IDENTITY + userAgent（强制 User-Agent，不可抑制）
  never.ts             assertNever（closed-union 穷尽性）
  invariant.ts         llm stream-grammar 不变量 + adapters-updated registry 可读不变量
```

---

## 1. 三角色在本包的落点 —— SD+Consumer 折叠

这是本包最特殊的地方，横切一节用它当「不预防性拆分」的反例：

```
SD + Consumer   LlmRuntime（`ctx.llm`，SD）+ agent-loop（Consumer，直接消费 LlmRuntime 而不是独立接口）
                  │ 继承
Provider 契约    LlmAdapter（abstract class：stream 是唯一 required 方法）
                  │ 实现
Provider 实现    deepseek 直连 / pi-ai 库 / 各 provider adapter（`registerAdapter(providers, adapter)`）
```

**为什么 SD+Consumer 不拆**：LLM 只有一个 conceivable provider（`LlmAdapter`）且只有一个 consumer（agent-loop 自己），所以 SD 和 Consumer 折进 `dsh-llm`，adapters 是 Provider。没有第二个 consumer 之前，不留 `dsh-llm-consumer` 接口层。

**`ToolSchema` 声明在 llm 包**（不是 dsh-tools 也不是 dsh-system-prompt）——因为它是 `GenerateOptions` 的一部分（`tools?: ToolSchema[]`），而 `dsh-tools` 的 `ToolDefinition` 和 `dsh-system-prompt` 的 `PromptAssembly` **都 import 它**。这是「词汇归到它的 model-facing 边界」的一个落点：schema 是「喂给模型的东西」，所以归到 model 调用的包。

---

## 2. `llm/stream` waterfall —— 唯一拦截点

```ts
'llm/stream'(this: LlmRuntime, options: GenerateOptions, next: () => AsyncIterable<StreamChunk>): AsyncIterable<StreamChunk>
```

- **`next()` 到 resolved adapter 的 stream**，或 listener **yield 自己的 chunk 流来短路**（retry / replay / routing 都能在这做）。
- **loop-built request 是 frozen + branded 的**：事件声明里明说「A LOOP-built request carries the process-local `markAgentLoopRequest` identity and arrives deep-frozen (mutation throws)」——它的内容是 session log 的纯函数（reconstructability），所以 listener **只读不写**；hand-built call 不带 marker，但它的 messages 已经遵守不可变创建契约。
- **两个 invariant 都挂在这里**（都 `{global: true, prepend: true}`）：
  - `dsh-agent-loop/invariant`：request-reconstruction（`JSON.stringify(options.messages) === session.deriveMessages()`）。
  - `dsh-llm/invariant`：stream grammar（`validateStream` 包一层校验块语法）。

**`prepend` 的意义**：这两个校验必须跑在「任何 short-circuiting replay listener」之前，否则一个 replay listener 静默短路了 stream，校验也被跳过。这是 session-log 那篇「enforcement」和 agent-loop 那篇「prepend 防短路」的同一个机制，在这里第三次出现。

---

## 3. 三类身份 —— `Branded` ids

`brand.ts` 定义了四个 `Branded<'...'>` id（`MessageId`/`CallId`/`ProviderRequestId`/`ReasoningEffortId`）。`Branded<B>` 原语本身在 `@deepseek-ai/dsh-brand`（零依赖 type-only 包），所以**任何跨边界 id 的 owner 都能 brand 而不用依赖 dsh-llm**。

- **`MessageId`**：一条 message 跨 inbox / log / model-request 边界的稳定身份（`createMessage` 里 `MessageId(crypto.randomUUID())` 生成）。
- **`CallId`**：关联 model 发的 tool-call 和它的 result。**provider 发（真 adapter）或 mock/assembler fallback 合成**（`BlockAssembler.assemble` 里 `CallId(\`call-${index}\`)`）。
- **`ProviderRequestId`**：provider 发的 request id，跨包边界保留诊断。
- **`ReasoningEffortId`**：adapter 拥有的某模型可选 reasoning effort。

**关键**：这些是 **nominal typing**（品牌类型），不是 `string` 别名。同样一个 string 值，`MessageId` 和 `CallId` 在类型上不能互换。这是「identity 不串线」的编译期保证，呼应 session-log 的 `seq`/`sourceEventSeqs` 溯源、agent 的 `scopeKey`/`agentId`——**跨边界身份都用品牌类型**。

---

## 4. `Message` —— 不可变单表示 + 双轴来源

### 4.1 一个表示，三处共用

```ts
export interface Message {
  readonly id: MessageId
  readonly role: 'system' | 'user' | 'assistant'
  readonly content: ContentBlock[]
  readonly source: MessageSource
}
```

**一个 `Message` 表示被 delivery / durable history / model requests 三处共用**（文件头注释：`One immutable message representation shared by delivery, durable history, and model requests.`）。`createMessage`/`createUserMessage`/`createAssistantMessage`/`createToolResultMessage` 全部 `freezeMessage(structuredClone(...))`——**构造即冻结，id 即 `crypto.randomUUID()`**。

`createAssistantMessage` 强制 `source: { kind: 'model', ...input.source }`——provenance（provider/model/replayState）必须来自 model。

### 4.2 双轴来源：`MessageSource.kind` vs `ContextForm`

这是 message.ts 最深的设计（`ContextForm` 的注释写了一整段）：

- **`MessageSource.kind` 回答「谁产出了这条」**：`user` / `plugin` / `model` / `tool`。
- **`ContextForm` 回答「这是什么种类的东西」**，与 kind **刻意正交**——几个 producer 共享一个 form，一个 producer 可以跨 session 发多个 form。

`ContextForm` 的六个值全是 **semantic，绝不 visual**：

| form | 语义 | 强制字段 |
|---|---|---|
| `instructions` | 从 workspace 文件读出的指令 | — |
| `catalog` | 会话可用项目录，变化时重发 | — |
| `snapshot` | 当前状态，同 producer 的后发快照取代先发 | `sections`（named contributions） |
| `notice` | 刚发生的一次性说明，不取代任何东西 | `summary`（≤120 chars） |
| `relay` | 另一个 agent 发给这条的 | — |
| `recall` | 从另一个 session 的 log 里捞出、可能途中压缩 | — |

**注释的精髓**：「颜色、图标、排序、折叠默认值是 consumer 的事，绝不许进这个 union」。`ContextFormed` 是 discriminated-by-`form` 的 union——producer 选了 form 就必须带它需要的字段（`notice` 必须有 `summary`，`snapshot` 必须有 `sections`），漏了就是类型错误。

**`CONTEXT_SUMMARY_MAX_CHARS = 120` + `boundContextSummary`**：notice 的 summary 坐一条折叠 transcript row 且落 durable log，而它的输入（task label、goal、tool args）是 caller 文本、自身无长度，所以 summary 要截到 120 字符防膨胀。

---

## 5. `StreamChunk` 原始流协议 + `BlockAssembler`

### 5.1 七种 chunk

```ts
type StreamChunk =
  | { type: 'block-start'; index: number; blockType: ContentBlockType }
  | { type: 'text-delta'; index: number; text: string }
  | { type: 'reasoning-delta'; index: number; text: string }
  | { type: 'tool-call-delta'; index: number; id: CallId; name?; argumentsDelta: string }
  | { type: 'block-end'; index: number; block: ContentBlock }
  | { type: 'usage'; usage: TokenUsage }
  | { type: 'finish'; reason: FinishReason; replayState?: unknown }
```

**契约**（types.ts 注释）：`block-end` 带组装好的 block；adapter 在**终局 finish 之前**发 usage、之后什么都不发；tool arguments 保持 raw JSON string；adapter 可以 throw，但 `LlmRuntime.stream()` 把它归一成终局 `error`/`aborted` finish 再暴露给 consumer。

**`replayState`**：finish chunk 上的 **adapter-private lossless-JSON state**，用于重放成功响应。它和 session-log 的 replay fidelity、agent-loop 的 request-reconstruction 是一家人——「能重放」不只是 message 能重建，连 adapter 内部的 provider 状态也要能存下来。

### 5.2 `BlockAssembler` —— 增量 chunk→message 的单一算法

```ts
class BlockAssembler {
  private partials = new Map<number, PartialBlock>()
  private order: number[] = []         // 保持 stream order
  private _usage / _finish / _replayState
}
```

- **`push(chunk)`**：`block-start` 开 partial；delta 追到 open partial（**已 block-end 关闭的 partial 忽略 straggler**——malformed stream 不能让 misbehaving adapter 撑爆内存或污染已完成 block）；`block-end` **first close wins**（忽略 re-close，保证 streamed output 和 final block 一致）；`usage`/`finish` 落字段。
- **`blocks()`**：按 stream order 组装每个 index 的 block。**max-tokens 截断时丢掉 tool-call**（`blocks.filter(block => block.type !== 'tool-call')`）——max-token 截断的 tool-call 无法安全执行，所以整个丢。open block 从累计 delta 组装（未知类型没被 block-end 关闭则 throw）。
- **`message(source)`**：`createMessage({ role: 'assistant', content: this.blocks(), source })`——默认 source 是 `{kind:'plugin', plugin:'dsh-llm/assembler'}`，但 agent-loop 会传 model provenance。
- **`finish` getter 默认 `{kind:'stop'}`**：stream 结束没发 finish chunk → 视作正常 stop（但 llm/invariant 会 fail 这个——见 §13）。

**`materializeBlock`（content.ts）是单一构造点**：text/reasoning/tool-call block 的形状只有一处定义，chunk assembler 和 stream adapter 都走它，「block 的构造不能在 producer 之间漂移」。

---

## 6. `LlmError` + `LlmFailure` + `normalizeLlmFailure` —— 失败的三层

### 6.1 `HarnessError`（error.ts）—— 错误基类

```ts
class HarnessError extends Error {
  readonly code: string     // 稳定机器路由码，绝不 parse message
  constructor(message, code, options?) { this.code = code; this.name = new.target.name }
}
```

**`code` 和 `message` 分离**：`code` 是 stable programmatic 分类（`NO_ADAPTER`/`RATE_LIMIT`/`INVALID_ARGS`/`INVARIANT`），`message` 是人读文本。注释反复强调「route on `code`, never by parsing `message`」。

**四个规范 code**：
- `CONTEXT_WINDOW_EXCEEDED_CODE = 'CONTEXT_WINDOW_EXCEEDED'`
- `QUOTA_EXCEEDED_CODE = 'QUOTA'`
- `EMPTY_RESPONSE_CODE = 'EMPTY_RESPONSE'`（响应正常完成但零 content block——provider 偶尔发退化 completion，adapter 把它归成失败而不是空 assistant message，因为空 message 静默结束 turn、用户和 loop 都没东西可做；重试安全）
- `INVALID_CREDENTIAL_CODE = 'INVALID_CREDENTIAL'`（credential 提供但不能用——malformed 而非 absent，与 `MISSING_CREDENTIAL` 区分，因为修复方式不同；**刻意在默认 retryable 集之外**——malformed credential 每次尝试都同样失败）

**两个正则分类器**（`isContextWindowExceededError`/`isQuotaExceededError`）：把 OpenAI-compatible provider 和 library adapter 的「context 溢出」「quota 耗尽」措辞归一成一个布尔。adapter 把能拿到的 code/type/message 拼成一个 string 喂进来，**thrown 和 in-band 两种投递风格共用同一个分类器**。五个正则（`STRUCTURED_CONTEXT_OVERFLOW`/`TOO_LARGE_FOR_CONTEXT`/`EXCEEDS_MODEL_CONTEXT`…）都是「措辞必须显式指向 context 容量」才认——`exceeds` 只有对象明确是 model context 才安全。

### 6.2 `errorChain` —— hostile-coercion-safe 的 cause 链渲染

```ts
export function errorChain(value: unknown): string {
  const path = new Set<unknown>()   // 只有真环才标 circular，diamond 共享 cause 仍完整渲染
  const render = (current) => {
    if (path.has(current)) return '<circular cause>'
    ...
    // non-Error object：读 own 'message' descriptor（不调用 accessor）
    // AggregateError：成员 bracketed + '; ' join
    // cause：wrapper 重复 cause 原文时省略（避免噪音）
    return `${message}${members}${cause}`
  } catch { return '<unrenderable value>' }
}
```

**这段代码的防御性极强**：它喂 UI notice 和 log，所以**任何 hostile coercion（throwing toString / Symbol.toPrimitive / throwing message getter）都不许逃出**——内层 frame 各自 catch，只有 hostile node 塌成 `<unrenderable value>`，不是整条链塌。`path` 用 Set 在入口 add、finally delete，所以**只有真环**标 circular，diamond-shared cause（同一个 cause 被两条链共享）仍完整渲染。

### 6.3 `LlmError` —— 带可序列化 facts 的 typed error

```ts
class LlmError extends HarnessError {
  readonly failure: LlmFailure    // Object.freeze({ message, code, status?, providerRetryAfterMs?, requestId? })
}
```

构造器**逐字段验证**：message/code 非空、`status` 100–599 整数、`providerRetryAfterMs` 正有限、`requestId` 非空 string。`failure` 是 frozen 的可序列化快照——**live Error 旁边保留一份能过 wire 的事实**。

### 6.4 `normalizeLlmFailure` —— 任意 thrown 值 → LlmFailure

```ts
export function normalizeLlmFailure(value: unknown): LlmFailure {
  const error = value instanceof Error ? value : new HarnessError(thrownMessage(value), 'UNKNOWN', { cause: value })
  const carried = ownFailureSnapshot(error)      // 读 own 'failure' property（getOwnPropertyDescriptor，不调用 accessor）
  if (carried !== undefined && carried.code === ownErrorCode(error)) return carried
  return Object.freeze({ message: errorMessage(error), code: harnessErrorCode(error) })
}
```

**三层防御**：
1. **`ownFailureSnapshot`** 用 `getOwnPropertyDescriptor` 读 own `failure` 属性（**不调用 SDK 定义的 accessor**），再 `failureSnapshot` 逐字段 validate + detach（message/code 非空 string、status 合法、providerRetryAfterMs 正有限、requestId 非空 string），失败 → `undefined`。
2. **只有 `carried.code === ownErrorCode(error)` 才信 carried**——cross-package copy 保留了 own data 但丢了 class identity，所以「carried 的 code」必须和「own code property」一致才信。
3. 兜底 `{ message, code: harnessErrorCode(error) }`，其中 `harnessErrorCode` **只认 `HarnessError` 的 code，第三方 SDK code 不是我们的 taxonomy** → `UNKNOWN`。

**`thrownMessage` 也有 hostile 防御**：`String(value)` 若 throw → 返回 `'LLM adapter failed'`。

---

## 7. `LlmRuntime` —— adapter registry + 原子交换

### 7.1 `registerAdapter` —— all-or-nothing + 原子 replace

```ts
registerAdapter(providers, adapter): AdapterRegistrationHandle {
  const owned = new Set<string>()
  let released = false
  const dispose = this.ctx.effect(function* () {
    if (providers.length === 0) throw new LlmError(..., 'INVALID_ADAPTER')
    this.commitRoutes(owned, this.prepareRoutes(providers, adapter, owned))
    yield () => { released = true; 逐个 delete; owned.clear(); emitAdaptersUpdated() }
  }.bind(this), 'llm.registerAdapter()')
  const handle = (() => void dispose()) as AdapterRegistrationHandle
  handle.replace = (next) => {
    if (released) throw new LlmError(..., 'REGISTRATION_DISPOSED')
    this.commitRoutes(owned, this.prepareRoutes(next, adapter, owned))
  }
  return handle
}
```

**`prepareRoutes`（validate 不 mutate）+ `commitRoutes`（swap 一步到位）** 分离：
- `prepareRoutes`：非空 name、无重复、无 `DUPLICATE_ADAPTER`（已有且非本 registration 拥有）、`providerInfo` 的 `id === provider` + 非空 name。**全通过才返回，拒绝的 candidate 让 registry 原封不动**。
- `commitRoutes`：先 delete 本 registration 的旧 routes、再 set 新 routes，**一个同步 section 内完成**——`llm/adapters-updated` 就在这个「唯一 mutation 点」发，所以 replace 和首次注册**一模一样地 announce 自己**，no observer sees a gap。

**`released` 标志的微妙**：`owned` 空**不能**表示已 dispose（因为 `replace([])` 合法地让 live registration 持 0 路由），所以用单独的 `released` bool 区分「已释放」和「合法空集」。`replace` 在 `released` 后 throw `REGISTRATION_DISPOSED`——否则注册的东西没有 owner 来释放（leak）。

### 7.2 `emitAdaptersUpdated` —— 非否决 + 每个 listener 独立容器

```ts
private emitAdaptersUpdated(): void {
  // Cordis emit 用 Array.map：一个同步 throw 饿死后面的 listener
  let invariantFailure
  for (const listener of dispatch('emit', ['llm/adapters-updated'])) {
    try { listener() ... async rejection 也单独 catch }
    catch (error) {
      if (error.code === 'INVARIANT') { invariantFailure ??= error; continue }  // INVARIANT 仍浮出
      warnAdaptersListenerFailure(error)   // 其它失败只 warn
    }
  }
  if (invariantFailure !== undefined) throw invariantFailure
}
```

**registry notification 是非否决的**（一个 broken listener 不能 veto registry mutation），所以**每个 callback 独立 try/catch**。但 **`INVARIANT`-coded 失败仍要浮出**（`invariantFailure ??= error` 收集、最后 throw）——不变量失败是「检测到 bug」，不能像普通 observer 失败一样吞掉。async listener 的 rejection 也单独 `.then(undefined, warn)` 防 unhandled rejection。

### 7.3 `prepareCall` / `resolveCallConfig` / `resolveModelInfo`

- **`prepareCall(config, signal): PreparedLlmCall`**：把「config resolve」和「adapter registration 捕获」绑成一个 one-shot handle，`deepFreeze(structuredClone(resolved.config))`。**这是防 HMR 撕裂的关键**——见 §8。
- **`resolveCallFor`**：`resolveModelInfoFor` → materialize adapter default（`maxTokens`/`reasoningEffort` 从 exact-model capability 补）→ reasoning effort 校验（model 不支持显式 effort → `UNSUPPORTED_REASONING_EFFORT`，不 clamp 不 alias）。**`defaultEffort` 是 adapter 配置的默认，只在 caller 省略 effort 时物化**。
- **`resolveModelInfoFor`**：adapter 返回的 exact-model metadata 逐字段 validate（provider/id/name 匹配、context.contextWindow 正整数、defaultMaxTokens 正安全整数、reasoning efforts 无重复 + defaultEffort 必须在 efforts 里）。**显式 modality omission 是 negative capability**（下游 preflight 据此拒 image 准入）。

---

## 8. `PreparedLlmCall` —— registration + config 绑定，防 HMR 撕裂

```ts
interface PreparedLlmCall {
  readonly config: LlmCallConfig          // detached + deep-frozen，含 materialized adapter default
  readonly retryPolicy: ResolvedRetryPolicy
  readonly context?: LlmModelContext
  readonly adapterDefaults: LlmCallConfigAdapterDefaults
  stream(options: GenerateOptions): AsyncIterable<StreamChunk>
}
```

`stream()` 的**两个校验**：

```ts
if (dispatched) throw new LlmError('a prepared LLM call can only be dispatched once', 'INVALID_PREPARED_CALL')
if (!callConfigEquals(options, resolvedConfig)) throw new LlmError('config changed before adapter dispatch', 'INVALID_PREPARED_CALL')
dispatched = true
return this.streamWithRegistration(options, { registration, config: resolvedConfig })
```

- **dispatched-once**：一个 prepared call 只能发一次。
- **config 不变**：dispatch 时 options 的 call-config 字段必须和 prepare 时 resolve 的 config 一致。

**为什么这么设计**（注释明说）：「The returned one-shot handle keeps that registration across header logging and dispatch, so **HMR cannot combine one adapter's capability result with another adapter**」。也就是：`prepareCall` 在 header 落盘**之前** resolve capability + 捕获 registration，dispatch 时用**同一个 registration**，中间即使 HMR 换掉 adapter，也不会出现「A adapter 的 capability 结果配 B adapter 的 stream」。**`adapterDefaults`**（`{reasoningEffort: true}`/`{maxTokens: true}`）标记「哪些 config 字段是 adapter 物化的而非 caller 提出的」——agent-loop 的 `resolveSeedConfig` 用它把 adapter-derived 值从 proposal 里剥掉。

---

## 9. `adapterStream` —— 最终 adapter 边界

```ts
private async * adapterStream(options, prepared?): AsyncGenerator<StreamChunk> {
  let iterator
  try {
    // registration resolve + config resolve + config 一致性校验 + forAdapter 剥 replay state
    const stream = adapter.stream(this.forAdapter(resolvedOptions, adapter))
    iterator = stream[Symbol.asyncIterator]()
  } catch (error) {
    yield adapterFailureChunk(error, options.signal)   // 选择/dispatch/构造失败 → 一个 terminal failure chunk
    return
  }
  let completed = false
  try {
    while (true) {
      try { item = await iterator.next() }
      catch (error) { completed = true; yield adapterFailureChunk(error, options.signal); return }  // 迭代失败 → failure chunk
      if (item.done) { completed = true; return }
      yield item.value   // 在 adapter-owned try 之外 yield：consumer/middleware 失败仍 rethrow
    }
  } finally {
    if (!completed) await iterator.return?.()   // 中断时调用 iterator.return 清理
  }
}
```

**这是「哪些失败归一、哪些 rethrow」的精确边界**（注释反复强调）：

- **归一成 terminal `error`/`aborted` finish chunk**：adapter 选择失败、dispatch 失败、iterator 构造失败、**迭代失败**。
- **仍然 throw**：middleware（`llm/stream` listener）、nested-call、cleanup、consumer 失败。

**`yield item.value` 在 adapter-owned try 之外**——一个 consumer/middleware 失败在 resuming 时进入 generator，它必须保持「被 throw」而不是被归一。`finally` 里 `!completed` 才 `iterator.return()`（中断时清理 adapter 的资源）。

**`adapterFailureChunk`**：`normalizeLlmFailure(error)` → `signal?.aborted || failure.code === 'ABORTED' ? {kind:'aborted'} : {kind:'error'}`。所以「被 abort」和「adapter 报 ABORTED」都归 `aborted` 终局。

---

## 10. `forAdapter` —— replay state 的 adapter 所有权剥离

```ts
private forAdapter(options, adapter): GenerateOptions {
  const messages = options.messages.map(message => {
    const source = message.source
    if (message.role !== 'assistant' || source.kind !== 'model' || source.replayState === undefined) return message
    if (this.adapters.get(source.provider)?.adapter === adapter) return message   // 同一 adapter 实例拥有历史 provider → 保留
    return freezeMessage({ ...message, source: { kind: 'model', provider, model } })  // 否则剥 replayState
  })
  if (无变化) return options
  const filtered = { ...options, messages }
  return Object.isFrozen(options) ? deepFreeze(filtered) : filtered
}
```

**`replayState` 只对「同一 adapter 实例拥有历史 provider 且拥有 target provider」时有效**（message.ts 的 `AssistantProvenance.replayState` 注释）。跨 adapter 时，历史 replayState 是另一个 adapter 的私有 lossless-JSON 格式，**必须剥掉**，否则会喂给不懂它的 adapter。这是「replay 保真」在 adapter 切换时的正确性边界。

---

## 11. retry-policy —— provider 拥有的重试策略

```ts
type RetryPolicyConfig = NormalRetryPolicyConfig | AlwaysRetryPolicyConfig
// normal: { mode:'normal', maxRetries?=2, retryableCodes?=[EMPTY_RESPONSE,RATE_LIMIT,SERVER,TIMEOUT,TRANSPORT], backoff? }
// always: { mode:'always', backoff? }   // 每个失败都重试，直到成功/取消/disposal
```

- **`resolveRetryPolicy(config, path)`**：validate（`validateKeys` 未知 key throw、maxRetries 非负安全整数、retryableCodes 非空无重复、backoff 各字段正有限 ≤ MAX_TIMER_DELAY_MS、initial ≤ max、jitterRatio 0–1）→ default → `Object.freeze` detach。
- **`ResolvedRetryPolicy` 在 `registerAdapter` 时捕获**（`adapter.providerRetryPolicy(provider) ?? resolveRetryPolicy(undefined, ...)`）——所以 policy 是「注册时 immutable 快照」，不随 adapter 后续变化。
- **`backoff` 是 bounded exponential + symmetric jitter**：`initialDelayMs`（500）/ `maxDelayMs`（10000）/ `jitterRatio`（0.1，symmetric 乘法范围）。
- **default retryable set 刻意排除 `INVALID_CREDENTIAL`**（malformed credential 每次同样失败，重试无意义）。

---

## 12. call-config —— 请求头状态的相等性与冻结

```ts
interface LlmCallConfig {
  provider, model, reasoningEffort?, temperature?, maxTokens?, stop?
}
```

- **`callConfigEquals`**：逐字段（含 `stop` 逐元素）相等——「proposed config 是真变化（值得落 header snapshot）还是旧值复述」的比较。agent-loop 的 `persistRequestState` 用它决定是否 `append request/header {reason:'change'}`。
- **`markAgentLoopRequest`/`isAgentLoopRequest`**：`AGENT_LOOP_REQUESTS = new WeakSet<GenerateOptions>()`——process-local 标记「这个 request 是 agent-loop 组装的」。`isAgentLoopRequest` 是 agent-loop/invariant 和 llm/invariant 判「要不要校验 loop-built request」的入口。
- **`deepFreeze`**：迭代式遍历（显式栈，非递归，避免 call-stack depth cap），`seen` WeakSet 防环，**`AbortSignal` 刻意跳过**（它是 request 的 live cancellation channel，冻结会 break abort）。这是 agent-loop `finalizeRequest` 里 `deepFreeze` 的本体。

**一个 TODO 暴露了未决点**：`// TODO(call-config-shape): Revisit which fields are epoch-level for cache reuse and where provider-specific request options belong.`——哪些字段算 epoch-level（影响 cache reuse）还没最终定。

---

## 13. 两个 invariant companion

### 13.1 llm stream-grammar invariant（`invariant.ts`）

```ts
ctx.on('llm/stream', (_options, next) => validateStream(next(), fail), { global: true, prepend: true })
```

`validateStream` 逐 chunk 强制流协议语法：
- 每个 chunk 的 `index` 非负安全整数。
- `block-start`：不重复 open 同一个 index。
- `text/reasoning/tool-call-delta`：必须命中**匹配类型**的 open block（`validateDelta`）。
- `block-end`：必须有 open block，且 `chunk.block.type === open 的 blockType`（关错类型 fail）。
- `usage`：至多一次。
- `finish`：**非 error/aborted 时 open block 必须为空**（正常完成不许有未闭合 block）；`finished = true`。
- 流结束没发 finish chunk → fail（`LLM stream ended without a terminal finish chunk`）。

**另一个 listener 挂在 `llm/adapters-updated`**：disposer-time emit 可能 outlive service-store entry，所以先 `ctx.get('llm')`，只有 live service 才查 `listProviders()` + `providerRetryPolicy()`，**查失败就是 violation**（notification 承诺了 registry 可读，只有这个承诺破了才会 throw）。

### 13.2 agent-loop request-reconstruction invariant（在 agent-loop 包，但挂在 llm/stream）

已在 agent-loop-deep-dive §7 展开。这里只强调它和 llm 的关系：**它挂在 `llm/stream`（`{global:true, prepend:true}`），所以它在 llm/invariant 之前跑**（同为 prepend 时按注册顺序）。两个 invariant 分工：agent-loop 的守「request 内容 = log 派生」，llm 的守「stream 语法 = 协议契约」。

---

## 14. 跨层洞察

1. **llm 是「SD+Consumer 折叠」的活例子**：`LlmRuntime`（SD）直接就是 agent-loop 消费的对象，没有独立 consumer 包；Provider 是 `LlmAdapter` abstract，adapters 实现它。这印证了横切一节的纪律「不预防性拆分」——只有一个 consumer 时不留接口层，痛点才产生拆分。

2. **`llm/stream` 是「Model-visible ⟺ logged」的**最后一道闸，也是**两个不变量共用的挂点**：agent-loop 的 request-reconstruction（内容对不对）和 llm 的 stream-grammar（流协议对不对）都 `prepend` 挂在这里。一个 `next()` 短路 replay listener 也必须先过这两道校验。

3. **失败的三层归一（`normalizeLlmFailure`）是对「不信任 SDK」的极致体现**：`getOwnPropertyDescriptor` 读 own 属性不调用 accessor、`carried.code === ownErrorCode` 才信 carried、`harnessErrorCode` 只认 HarnessError 的 code。**adapter 抛出的任意值（甚至 hostile throw）都能安全地变一个可序列化 `LlmFailure`**，而这个 failure 会进 session log 的 `tool/result`/`assistant/message` 的 source，成为可重放事实的一部分。

4. **`replayState` 是「replay 保真」延伸到 adapter 私有状态的证据**：不只 message 能重建（request-reconstruction），连 adapter 内部「怎么重放这个 provider 响应」的状态也要能存（`finish.replayState`）。但它的 validity 受 adapter 实例所有权约束（`forAdapter` 跨 adapter 剥掉）——**replay state 是 adapter 私有的，所有权边界就是 replay 边界**。

5. **`adapterStream` 的「哪些归一、哪些 rethrow」是 seam 边界的最精确表达**：adapter 边界内的失败（选择/dispatch/构造/迭代）变 terminal finish chunk，边界外的失败（middleware/consumer）保持 throw。**「seam」就是这条线**——线内是 provider 的错，归一；线外是消费者的错，rethrow。

6. **注册表的原子性（`prepareRoutes` validate + `commitRoutes` swap + `released` bool）和 session-log 的「append 是事务」同构**：validate 不 mutate、commit 一步到位、observer 看不到中间态。llm 的 registry 是「live 服务注册」的原子性，session-log 是「durable 事件」的原子性，两个不同的「事务边界」用同一套「prepare→commit→announce」心智。

7. **`deepFreeze` 跳过 `AbortSignal` 是「冻结请求」和「活取消通道」的精确和解**：request 要 frozen（防 mutate 破坏 reconstructability），但 `signal` 是 live 的（要能被 abort）。所以 `deepFreeze` 遍历到 `AbortSignal` 就 `continue`——**冻结值、不冻结取消**。这是 `finalizeRequest` 里 `deepFreeze({...header.config, messages, signal})` 能同时成立的前提。

8. **`TokenUsage` 的 cache 字段是 DISJOINT**：`inputTokens`（未缓存输入）+ `cacheReadTokens`/`cacheWriteTokens`（分开报）。DeepSeek 把 cache hit 折进 `prompt_tokens` 的 adapter 要**减掉**。这对应 prefix-cache 稳定性的「billed input = 三者之和」——token 记账和 session-log 的「增量缓存免费」是同一套 cache 复用叙事的两面。

---

## 源文件索引

| 概念 | 文件 |
|---|---|
| LlmRuntime 服务 + LlmAdapter + PreparedLlmCall + 注册表原子交换 | `packages/llm/llm/src/index.ts` |
| GenerateOptions / StreamChunk / ContentBlockMap / FinishReasonMap / TokenUsage / ToolSchema | `packages/llm/llm/src/types.ts` |
| Message（不可变单表示）+ MessageSourceMap + ContextForm + create*Message | `packages/llm/llm/src/message.ts` |
| BlockAssembler（增量 chunk→message） | `packages/llm/llm/src/assembler.ts` |
| HarnessError + 规范 code + 正则分类器 + errorChain | `packages/llm/llm/src/error.ts` |
| normalizeLlmFailure（thrown → LlmFailure） | `packages/llm/llm/src/adapter-failure.ts` |
| LlmCallConfig + callConfigEquals + markAgentLoopRequest + deepFreeze | `packages/llm/llm/src/call-config.ts` |
| RetryPolicyConfig + resolveRetryPolicy | `packages/llm/llm/src/retry-policy.ts` |
| MessageId / CallId / ProviderRequestId / ReasoningEffortId | `packages/llm/llm/src/brand.ts` |
| contentHasImage + materializeBlock | `packages/llm/llm/src/content.ts` |
| normalizeApiKey | `packages/llm/llm/src/api-key.ts` |
| APP_IDENTITY + userAgent + attributionHeaders | `packages/llm/llm/src/attribution.ts` |
| assertNever | `packages/llm/llm/src/never.ts` |
| llm stream-grammar + adapters-updated invariant | `packages/llm/llm/src/invariant.ts` |

---

> llm 挖穿。这是 spine 的最后一段、每次模型调用的最后一道闸：`LlmRuntime` 管 adapter registry（validate/commit 原子交换 + 非否决通知），`llm/stream` waterfall 是唯一拦截点（request-reconstruction 和 stream-grammar 两个不变量都 prepend 挂这），`LlmAdapter` 是 provider wire 的抽象（`stream` 唯一 required），`adapterStream` 把 adapter 边界内的失败归一成 terminal finish chunk、边界外的失败保持 throw，`normalizeLlmFailure` 把任意 thrown 值（含 hostile）安全变可序列化 `LlmFailure`，`BlockAssembler` 把原始 chunk 拼成不可变 message。
>
> **至此 spine 六段（session → system-prompt → tools → agent → agent-loop → llm）全部挖穿**，每段都有独立 deep-dive：session-log / persistence-backend / system-prompt(+scope) / agent-loop(+agent) / llm。spine 的「Model-visible ⟺ logged」不变量在 session-log（机制）、agent-loop（enforcement）、llm（最后一道闸）三处闭合。
