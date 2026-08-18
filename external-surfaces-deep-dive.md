# 对外面 deep-dive —— api / acp / sdk 三个「向外」的边界

> 本文是 [06-external-surfaces.md](./06-external-surfaces.md) 的展开。06 一篇只给了三层各自的**定位**；本文把 api 的 `remotes → gateway → connection → webserver` 四段 carrier、acp 的 bridge、subagent-acp 的 out-of-process driver、sdk 的 runtime 协议，逐函数逐字段铺开。
>
> 机制本体（typert 怎么把类型变成代码）单独写在 [typert-deep-dive.md](./typert-deep-dive.md)。本文的 api 段大量引用它——读 api 段之前建议先看 typert。

---

## 0. 全景：三个「对外面」+ 一条 carrier 链

```
对外面（都在 spine 之外，边界明确）：
  api    —— 把 harness 的 Remote 服务暴露给同进程/浏览器/Electron 的消费者
  acp    —— 把 harness agent 暴露给「程序化客户端」（JSON-RPC stdio，automation-only）
  sdk    —— 从「另一进程」驱动 harness runtime（stdio JSON-RPC）

api 的 carrier 链（同进程内/浏览器内，唯一 carrier 是 connection）：
  remotes（事件转发 allowlist + agent lookup）  —— 语义层
  gateway（dispatch 全流程 + 17 错误码）        —— RPC 语义层
  connection（唯一 HTTP carrier + trust fence）  —— 物理层
  webserver（node:http 路由注册）                —— 物理层底座
```

三条边界的本质区别：**api** 是「同 harness 内的 Remote 对象」跨 wire；**acp** 是「harness agent」作为一个**标准协议 server**（interoperability）；**sdk** 是「从另一个完整进程」驱动 harness（caller 提供 runtime executable + cordis.yml）。

---

## 1. remotes —— api 的语义层（事件转发 + agent lookup）

`packages/api/remotes/src/{remote-events.ts,index.ts,types.ts,agent-lookup.ts,client/index.ts}`。

### 1.1 `API_REMOTE_FORWARDED_EVENTS` —— 单一控制点

```ts
export const API_REMOTE_FORWARDED_EVENTS = [
  'agent-preset/selected', 'commands/change', 'credentials/updated',
  'cordis/request-run', 'cordis/request-run-resolved',
  'cordis/dynamic-package', 'cordis/dynamic-retract',
  'cordis/inspect-query', 'cordis/inspect-query-resolved',
  'llm/adapters-updated', 'settings/document-updated',
] as const   // 11 个事件名
```

这个数组是**两件事的单一事实来源**：

1. **Host → consumer 的事件转发**：哪些 Host 事件能被推给 Remote consumer。
2. **`ctx.remote.$on` 的合法 key 集**：consumer 只能订阅这个集合里的名字。

编译期形状门：

```ts
API_REMOTE_FORWARDED_EVENTS satisfies readonly TypertForwardableEvent[]
```

`satisfies`（不是 annotation）保证：如果某个名字**不是 `TypertForwardableEvent`**（即绑了 Scope、或返回非 void），编译直接报错——**允许转发的事件集不可能包含「carrier 表达不了的形状」**。`TypertForwardableEvent` 的定义见 typert-deep-dive §1.5。

`types.ts` 里把「选择」merge 进 protocol 的空接口：

```ts
declare module '@deepseek-ai/dsh-typert-protocol' {
  interface TypertRemoteEventSelection extends Record<ApiRemoteForwardedEvent, true> {}
}
```

于是 protocol 的 `TypertRemoteEvent = Extract<keyof Events, keyof TypertRemoteEventSelection>` 被收窄成这 11 个。

**`index.ts` 的 `apply()` 是空的**——remotes 的贡献只在 Client 侧 mount（见 §1.3）。

### 1.2 `agent-lookup.ts` —— agent / session lookup 的 provider

```ts
createApiRemoteAgentResolver(ctx, options) => (sessionId) => Promise<ApiRemoteAgentResult>
```

职责：

- 配置 `typeCtx.typert.lookups.configure('agent' | 'session', ...)`（lookup provider）和 `typeCtx.typert.contexts.configureHost('agent', ...)`（Context provider）。**这是 typert-deep-dive §2.5/§2.6 的 lookup/context 机制在 api 侧的落地**——`Agent` 对象不过 wire，wire 上只有 `sessionId`。
- per-identity `resumes` Map：**dedup** 同一个 agent 的多次 resolve，`finally` 里 delete。
- `hasApiRemoteSubagentOwner`：`origin === 'subagent'` 或 parentSession 被 subagent 拥有——**subagent 所有权围栏**。被 subagent 拥有的 session 不能被外部 Remote 以「这个 agent」身份调用（否则外部队列会干扰 subagent 的递归委托）。
- `ApiRemoteLookupError`：`agent-busy` / `session-not-found` / `internal`。
- `inspectApiRemoteSession`：诊断入口。

这个 resolver 被**两处共享**：legacy API Proxy 和 Typert lookup。一个 resolver，两种消费。

### 1.3 `client/index.ts` —— 5 个 Remote 贡献的挂载

```ts
export const inject = ['remote']
export function apply(ctx) {
  // 依序 mount 5 个贡献，unwind 时逆序
  commandsRemote / goalsRemote / dynamicRemote / pluginInventoryRemote / messageFeedbackRemote
}
```

- 这 5 个是「Client 侧的 Remote namespace」：consumer 通过 `ctx.remote.commands.*` / `ctx.remote.goals.*` 等调用 Host 服务。
- 同时 re-export carrier client 类型 + payload 词汇表，并 `declare module '@deepseek-ai/cordis' { interface Context { remote: TypertClientRemote } }`。

---

## 2. webserver —— node:http 路由注册底座

`packages/host/webserver/src/index.ts`（`@deepseek-ai/dsh-host-webserver`）。

> 这是 api carrier 链的**物理底座**，但值得单列，因为它**完全不知道 harness 概念**——只提供 HTTP 路由注册 + fallback 座位。

### 2.1 `WebServer extends Service`

```ts
class WebServer extends Service {
  private readonly exact   = new Map<string, WebRoute>()       // 精确 pathname
  private readonly prefixes = new Map<string, WebRoute>()       // 前缀
  private readonly upgrades = new Map<string, WebUpgradeRoute>() // 精确 upgrade path
  private readonly upgradedSockets = new Set<Duplex>()
  private readonly indexTaps: ((html: string) => string)[] = []
  private fallback: WebRoute['handler'] | undefined
}
```

四个注册动词，**每个都 throw 重复**：

- `register({kind, path, handler})`：`kind: 'exact' | 'prefix'`。**重复 (kind, path) throw**——「路由模式是组合层契约，碰撞 = 配置错误」。
- `registerUpgrade({path, handler})`：精确 upgrade path，重复 throw（一个 socket 只能有一个协议 owner）。
- `registerFallback(handler)`：**单一 fallback 座位**，第二个注册 throw（两个 fallback 无法组合）。启动期间没被认领的请求先回 404，直到 owner 注册。
- `tapIndex(transform)`：index.html 变换，注册顺序执行（`applyIndexTaps`）。

### 2.2 `[Service.init]` —— 监听 + 请求分发 + 升级处理

```ts
async [Service.init]() {
  const handle = async (req, res) => {
    const rawPath = new URL(req.url ?? '/', 'http://x').pathname
    const route = this.match(rawPath)          // exact → 最长前缀
    if (route) return await route.handler(req, res)
    const fallback = this.fallback
    if (fallback === undefined) { res.writeHead(404); res.end(); return }
    await fallback(req, res)
  }
  this.server = createServer((req, res) => {
    handle(req, res).catch(err => {             // last-resort：一个坏请求不能杀掉进程
      this.ctx.logger.warn(err)
      if (res.headersSent) { res.destroy(); return }
      res.writeHead(400); res.end()
    })
  })
  // upgrade：无 route 则 destroy socket；有 route 则 track + 分发，handler reject 也 destroy
  ...
  // 监听：once('error', reject) 保证 listen 失败 = FAILED fiber
  // 关闭：closeAllConnections + 显式 destroy 所有 upgradedSockets（Node 不把 upgrade socket 算进 closeAllConnections）
}
```

**`match(pathname)`**：先 exact 表，miss 后**最长前缀**——`prefix.length` 更大的优先（`/api` 之于 `/api/foo` 之类）。这个最长前缀匹配是「前缀路由歧义」的唯一裁决规则。

**监听失败 = reject = FAILED fiber**（boot 报告失败 fiber），这是「路由注册错误不静默」的物理层兜底。

---

## 3. api 的 carrier 链（remotes → gateway → connection）

### 3.1 connection —— 唯一 HTTP carrier（物理层）

`packages/client/connection/src/{index.ts,rpc.ts,rpc-host.ts,api-path.ts,api-request-trust.ts,http-bridge.ts,websocket-downlink.ts,client/*.ts}`。

**一句话：Gateway 只注册 ownership matcher + RPC handler，不注册 HTTP route；Connection 独占 `/api` route + rpcId + envelope + serialization + trust + error transport。** 所以 HTTP → WebSocket 迁移不改变业务调用接口（迁移不刺穿 Remote 层）。

#### 3.1.1 `api-path.ts` —— 三个路径常量

```ts
API_PATH = '/api'
MUX_EVENTS_PATH = '/api/events.mux'
HOST_EVENTS_PATH = '/api/events.host'
```

**Host 和 Client 两半都从这里 import**，单一事实来源，不会两端写不一致的字符串。

#### 3.1.2 `rpc.ts` —— RPC 权威与处理器

```ts
type ConnectionRpcAuthority = 'trusted-host' | 'loopback'
type ConnectionRpcHandler = (endpoint: string, payload: unknown, signal?: AbortSignal) => Promise<unknown>
```

- `HostConnectionRpc.handle` / `intercept`
- `ClientConnectionRpc.call`

#### 3.1.3 `rpc-host.ts` —— HostConnectionService

```ts
class HostConnectionService extends Service {
  // channel registry（通用 RPC channel）+ /api interceptor + createSharedFetchHandler
}
```

- `register` / `registerInterceptor`：注册 RPC channel 或 interceptor。**interceptor 是「match 谓词 + handler」**，Gateway 用它 `intercept('/api', endpoint => this.claimsEndpoint(endpoint), handler, {authority:'trusted-host'})`。
- `createSharedFetchHandler`：interceptor match 命中走 interceptor，否则 fallback。
- `rpcFetchHandler`：POST-only（否则 405）、`application/json` 校验（否则 415）、`clientRequestSchema.safeParse`（envelope 校验）、`message.method === endpoint` 检查，然后调 handler，返回 fullResponse。
- `endpointFromPath`：segment 校验，拒绝 `''` / `'.'` / `'..'` / 非 segment。
- `assertChannel`：`CHANNEL_PATTERN` 校验，拒绝 `/api` 作为 reserved channel 名。

#### 3.1.4 `api-request-trust.ts` —— trust fence（DNS-rebinding + cross-site + Origin）

```ts
isTrustedApiRequest(req)  // Host fence（DNS-rebinding，loopback 或 trustedHosts）
                          // + sec-fetch-site !== 'cross-site'
                          // + Origin-exact-match
```

三层 fence：

1. **Host fence**（DNS-rebinding 防御）：请求的 Host header 必须是 loopback 或 `trustedHosts` 里的合法项。
2. **`sec-fetch-site`**：浏览器发出的请求若标 `cross-site`，直接拒。
3. **Origin-exact-match**：Origin 必须精确匹配（不能子域、不能不同 port 语义）。

配套：

```ts
PRIVILEGED_METHODS = new Set([...15 个方法...])
// agentPreset.read/copy/openDocument/remove, host.pickDirectory/openPath,
// settings.*, credentials.*, llm.discoverModels
```

**这 15 个方法即使在 trusted-host 部署也强制 loopback**——特权方法（读/复制/打开文档、选目录、设置、凭据、发现模型）永不向非 loopback 开放。注释明确：**`trustedHosts` 是「DNS-rebinding fence」，显式地「不是 authentication」**。

`assertTrustedAuthority`：load 时校验 trustedHosts 里每一项都是 canonical WHATWG authority，非 canonical 直接 fail-loud（load 失败，而不是运行时才发现）。

`canonicalAuthority` / `isTrustedAuthority`：`isTrustedAuthority` 支持「port-less host 匹配任意 port」或「exact port」。

#### 3.1.5 `http-bridge.ts` —— node:http ↔ WHATWG fetch 桥

```ts
DEFAULT_MAX_REQUEST_BODY_BYTES = 160 * 1024 * 1024   // 160MB
```

- **客户端断开检测**用 `res.on('close')` + `writableEnded`，**不是 `req` 的 'close'**——因为在 SSE 下 `req` 的 'close' 会过早触发。
- **SSE 背压**：drain/close 语义。
- **413**：content-length 超限，或流式上传途中超限。

#### 3.1.6 `websocket-downlink.ts` —— 两条下行 WebSocket

```ts
class WebSocketDownlinks {
  // noServer WSS，两条下行 path：/api/events.mux + /api/events.host
}
```

- **下行 only**：client 发消息 = 协议违规，`close 1008 "downlink only"`。
- `pump` 出错发 `failureFrame`。
- `rejectWebSocketUpgrade`：negotiation 前写 raw 403。

#### 3.1.7 `client/*` —— Client 半

- **`client/index.ts`**：`apply` 按 `?fixture` URL 参数选 `FixtureApiClient` 或 `WebApiClient`；`ctx.provide('connection', handle)`；`ConnectionHandle{api, isLoopback, hostDescription, rpc, start}`。
- **`client/connection.ts`**：`ConnectionController`。connect / pump / reconnect 循环，**指数退避**（cap/2..cap jitter），`streamOpenTimeoutMs = 3000` 默认，**严格 readiness 握手**（describe + 两个 stream 都 open 才算 connected），sink 异常隔离（`callSink` 吞掉单个 sink 的 throw）。
- **`client/rpc.ts`**：`createWebConnectionRpc`。fetch POST，`randomUuid` rpcId 关联，`serverResponseSchema.parse` 校验 envelope，rpcId mismatch 检查，`resolveBase` → `location.origin` 或 `INTERNAL_BASE 'http://dsh.internal'`，`assertTarget`。
- **`client/api.ts`**：**中央契约 re-export 点**。注释强调：浏览器里**永远不要 import package 根**，`./api` 和 `./client` 是 browser-safe 通道；`resultOf<T>`。

### 3.2 gateway —— RPC 语义层（dispatch 全流程）

`packages/api/gateway/src/{index.ts,types.ts,client/index.ts}`。

#### 3.2.1 `TypertGatewayService`（Host 侧）

```ts
class TypertGatewayService extends Service {
  constructor(ctx) {
    // inject: ['typert']
    ctx.inject(['connection'], c => c.connection.rpc.intercept(
      '/api',
      endpoint => this.claimsEndpoint(endpoint),
      (endpoint, payload, signal) => this.dispatchRpc(endpoint, payload, signal),
      { authority: 'trusted-host' },
    ))
  }
}
```

**Gateway 只做 `rpc.intercept`，不注册 HTTP route**（呼应 §3.1）。

`claimsEndpoint(endpoint)`：`local.get(endpoint)` 命中，或 `hasSeen(endpoint)`，或 `srcClaims`（SRC 模式：`Reflect.get(original, 'typertRemote')` + `remoteMethods(original)` 拼出 endpoint）。

`invoke()` 的完整 dispatch：

1. **`resolveDescriptor`**：strict → src 双模式。**`hasSeen`（withdrawn）→ `definition-unavailable`**（不是 `method-not-found`）——这是 fail-closed 的关键：一个曾经存在过、但当前已卸载的 endpoint，报「定义不可用」而非「方法不存在」。
2. **`srcDescriptor`**：`methodParameterNames`（`Function.prototype.toString` 解析 JS 函数签名）；lookup 检测用 `lookups.definitions()`（稳定 wire 声明）；context 用 `contexts.getHost`；`result: {mode:'src-json'}`。
3. **`assertExactArguments`**：wire `args` 的字段必须与 descriptor 参数**精确匹配**。`acceptsMissing` 仅当「json 参数 + acceptsUndefined」或「src-json」；**lookup id 永不可省略**。
4. **`resolveReceiverContext`** / **`resolveParameter`**：JSON decode / lookup resolve。provider mismatch 检查；`TypertLookupFailure` 原样穿透（保留业务 identity）。
5. **`Reflect.apply`** 调真方法。
6. **`decode`**：strict → `schema.parse` 再 `assertJsonValue`；src-json → 只 `assertJsonValue`。
7. **`rpcFailure`**：业务错误 + `TypertLookupFailure` 保留 identity，其余 → `internal`。

#### 3.2.2 `assertJsonValue` —— 深度 JSON 安全

拒绝：non-finite（`Infinity`/`NaN`）、cycle、sparse array、symbol 属性、非 data 属性。**这是「wire 上只能有 JSON」的运行时兜底**——即使 schema 漏了，边界值也不能是函数/循环对象。

#### 3.2.3 17 个 `TypertGatewayErrorCode`

`TypertGatewayError` 有 `code` / `endpoint` / `field`，**message 里不带边界值**（避免把敏感边界值泄进日志）。`InvokeRemoteRequest{namespace, method, args, signal?}`，`TypertGateway{invoke}`，`declare module cordis Context { typertGateway }`。

### 3.3 client —— `ClientRemoteService`（无 Proxy 的命名空间投影）

`packages/api/gateway/src/client/index.ts`。

```ts
class ClientRemoteService {
  // inject: ['typert', 'connection']
}
```

- **`$mount(contribution)`**：`validateContribution` → `typert.remotes.register` → install descriptors；unwind 逆序。
- **`$on` / `$dispatch`**：事件订阅 / 分发（`$dispatch` 是 carrier 在收到转发帧后调用，consumer 只 `$on`）。
- **`install`**：direct + scoped 两种。
- **`invokeMethod`**：scoped 优先用 Client Context binder 的 identity；否则 direct；否则「scoped 无 identity」。
- **`invoke`**：parse codecs，`connection.rpc.call('/api', endpoint, {args}, signal)`。

**核心设计：不用 `Proxy`**。每个 namespace 变成一个 `RemoteNamespaceService`（Cordis service key `remote.<namespace>`），方法用 `Object.defineProperty` **getter** 安装：

- getter 捕获 `callerCtx`（调用发生时的 Cordis Context），
- 调 `invokeRemote`。

**为什么不用 Proxy**：Proxy 无法稳定地「捕获调用发生时的 Context」（Cordis 的 Context 是「当前 fiber」概念，getter 在访问时捕获比 Proxy trap 更贴合 fiber 语义）。

`scopedProjection`：从 descriptor 里选出「唯一 lookup 参数」（context 或 scope 模式），args 建在 `Object.create(null)` 上（无原型污染面）。

`requireStrictDescriptor`：**Client 永远 strict**。`parse` / `withdrawn` / `carrierFailure` 处理结果。

---

## 4. acp —— automation-only 的 ACP server

`packages/acp/acp/src/{index.ts,codec.ts}`（`@deepseek-ai/dsh-acp`）。

> **定位**：把 harness agent 暴露给**受信任的程序化客户端**，走 JSON-RPC stdio。**interoperability transport，不是 presentation/human-interaction 层**。只携带 prompt 文本、committed assistant 文本、cancellation、one-shot permission 决策；presentation 和人交互特性留在 harness 的 UI 模块。

### 4.1 `apply` 的结构

```ts
export const inject = ['agents']     // bridge 创建并拥有 agent；其余都是 agent 组合的职责
```

- `agents = ctx.agents`，`sessions = new Map<SessionId, SessionRecord>()`。
- `SessionRecord{agent, dispose, inflight}`，`inflight` 是 `{resolve, reject, messageId, turn, endReason}`——**一个 inflight 槽，一次只能一个 prompt**。
- 用 `@agentclientprotocol/sdk` 的 `AgentSideConnection` + `ndJsonStream`，`PROTOCOL_VERSION`。

### 4.2 `makeAgent` 的五个 handler

1. **`initialize`**：单版本。`agentCapabilities: { image:false, audio:false, embeddedContext:false }`，`authMethods: []`。**不 advertise 富内容能力**（见 codec 的 `promptHasUnsupportedContent`）。
2. **`authenticate`**：空实现（`Promise.resolve()`）。
3. **`newSession(params)`**：`validateSessionParams`（cwd 必须绝对路径、拒绝 `additionalDirectories`、拒绝 `mcpServers`），`SessionId(randomUUID())`，`agents.create({sessionId, meta:{cwd}, agentOptions})`。**无 preset 组合**——注释说 ACP bundle 把 model-facing rows 留在 host plane，agent 从 global layer 读。`closed` 竞态保护：创建后若已 closed，`dispose` 并 throw。
4. **`prompt(params)`**：
   - 单 inflight 检查（已有 inflight 即 `invalidParams`）
   - `promptHasUnsupportedContent`（只支持 text + resource_link）
   - `acpPromptToText`（文本化），空文本 `invalidParams`
   - **「不驱动已退役 agent」契约**：`ctx.agents.get(record.agent.id) !== record.agent` 即 `internalError`——agent-loop-only reload 会 dispose loop 的 agent 但 bridge 记录还在，必须先对 live registry 校验（否则一个 disposed machine 会静默吞掉 item）。
   - `createUserMessage` + `agent.followup(message)`，用 `whenIdle()` 结算。
   - **结算语义**：`whenIdle` 后，`inflight.endReason` 存在则 `turnEndToStopReason`（`max-tokens` → `end_turn`，不是 prompt-level stop reason）；无 endReason 则 `cancelled`（turnless slot，admission 丢弃了 prompt）。
5. **`cancel(params)`**：`record.agent.cancel({kind:'user'})` + `settlePrompt(record, 'cancelled')`。

### 4.3 事件桥接 —— 只发「committed assistant text」

```ts
ctx.on('session/event', (session, event) => {
  // 只处理 assistant/message 里的 text（长度>0）和 image（转成 "[image attachment <id>]" 文本）
  // raw chunks / reasoning / tools / plans / titles / retry markers = presentation 或 trace 数据，不上 automation wire
})
```

`turn/end` 时：`error` → **立即** `rejectFromError`（模型失败马上作为 prompt 错误），其余 → 存 `endReason` 等 `whenIdle` 结算。

### 4.4 permission —— one-shot，永不推断 durable grant

```ts
ctx.on('approval/request', (request, next) => {
  // 只有 bridge 拥有的 agent 且有 callId 才处理
  conn.requestPermission({
    options: [
      { optionId: 'allow-once', kind: 'allow_once' },
      { optionId: 'reject-once', kind: 'reject_once' },
    ],
  })
  // outcome 'cancelled' → 'cancelled'；'allow-once' → 'allowed-once'；否则 'rejected'
})
```

**「one-shot 选择」是这个 bridge 的 machine policy**——从不知名的 client response 推断 durable grant。

### 4.5 teardown —— `quiesce()` + 结构化 drain

```ts
const quiesce = () => {
  closed = true
  // 先 cancel 所有 + settle 所有 inflight（bridge 自己的活先停，不 await 期间继续跑 model/tool）
  // 然后结构化读 subagents：ctx.get('subagents') as ContinuableDrain | undefined
  //   → drainContinuableDescendants(records.map(r => r.agent))  child-first
  // 然后 Promise.allSettled 所有 dispose()
}
```

**`ContinuableDrain` 是结构性声明的**——不 import subagent 包，只声明 `drainContinuableDescendants(parents: Agent[]): Promise<void>`，`ctx.get('subagents')` 拿不到就 `undefined`。**这样 acp 包不为一个 shutdown hook 依赖 subagent seam**。

### 4.6 `codec.ts` —— 纯翻译

- **`turnEndToStopReason`**：`completed`→`end_turn`、`max-tokens`→`max_tokens`、`aborted`→`end_turn`（hook/别的 owner 中断是 ordinary quiescence）、`interrupted`→`cancelled`、`blocked`/`error`→`end_turn`。
- **`acpPromptToText`**：text block 原样拼接；`resource_link` → `[resource_link name=... uri=...]` 文本引用（让 baseline client 能指文件，而不是静默丢弃）。
- **`promptHasUnsupportedContent`**：有 text/resource_link 之外的 block（image/audio/embedded）即 true——**拒绝而不是静默丢弃**，因为 bridge 没 advertise 这些 capability。

---

## 5. subagent-acp —— out-of-process 的 ACP subagent provider

`packages/subagent/subagent-acp/src/{index.ts,run.ts}`（`@deepseek-ai/dsh-subagent-acp`）。

> **定位**：把「一个 ACP 子进程」包装成 `SubagentProvider`。每个 child 有**自己的进程、session、model、tools**，不共享 Cordis context，不 advertise 任何 parent-enforced start capability。它读 `request.parent` 的**唯一一件事**是 session 的 workspace cwd。

### 5.1 `index.ts` —— AcpProvider

```ts
export const inject = ['subagents', 'subprocess']
```

`AcpProvider implements SubagentProvider`：

```ts
readonly capabilities = { outputSchema: false, depthLimit: false, toolFilter: false, persona: false }
readonly inheritsParentContext = false
```

**为什么 capabilities 全 false**：out-of-process child 无法 honor `outputSchema`/`maxDepth`/`toolFilter`（这些需要进程内共享结构），service 在 `start` 跑之前就拒绝需要它们的请求。

Config：`providerName`(默认 `acp`) / `command` / `args` / `cwd` / `permission`(`allow`|`reject`, 默认 `reject`) / `env` / `disposeEofGraceMs`(默认 6000) / `disposeGraceMs`(默认 3000)。

**`resolveCwd`** 的三级决策（关键防坑）：

1. config `cwd` 覆盖存在 → 用它（load 时已 `resolve()` 成绝对路径 + 校验可进入目录）
2. 否则 `request.parent.session.header.cwd`，`undefined` 则 **throw**（不能回退到 harness 进程 cwd——一个 server 进程服务多个 session，各自 cwd 不同）
3. 显式拒绝空字符串 `''`（`path.resolve('')` 会静默回到 launch dir，重新引入被移除的 fallback）

`assertUsableCwd` 里用了 **`accessSync(path, X_OK)` 而不是只 `statSync().isDirectory()`**：mode-600 目录 `statSync` 判 true，但 subprocess cwd 需要 `X_OK`，否则 spawn 报 EACCES。

### 5.2 `run.ts` —— startAcpRun（客户端驱动）

`startAcpRun(request, spec)` 的完整生命周期：

**spawn**：`spec.spawn({argv, cwd, stdio: {stdin:'pipe', stdout:'pipe', stderr:'inherit'}, graceMs, env})`。**走 `ctx.subprocess.spawn` 而不是本地 `child_process`**——child 骑 shared scrub、tree-scoped teardown、service-owned lifetime。stderr `inherit`（诊断留在 parent stderr），只有 ACP stdout 贡献 result。

**startup 竞态**（`Promise.race` 三方）：

```ts
await Promise.race([
  initialize + newSession,      // 成功 arm
  spawnFailed,                  // spawn 失败（done 的 reject）
  cancelSettled.then(throw),    // 本地 cancel
])
```

`spawnFailed` 是 `child.done.then(() => new Promise(() => {}), reject)`——**成功 arm 永不 settle（park 永久），失败 arm reject**。这样 spawn 失败能赢过「clean exit」，而 clean exit 永远赢不过 startup。

**result 竞态**（`Promise.race`）：`prompt()`（`conn.prompt` → `collectOutput` + `acpStopReason`）vs `cancelSettled`（→ `{output, stopReason:'aborted'}`）。

**`makeClient`**：

- `sessionUpdate`：`agent_message_chunk` → `fold.pushText(acpContentText(...))`，其余（thoughts/tool calls/plans）消费但不 surfacing——**subagent 只返回最终 answer**。
- `requestPermission`：auto-answer。`allow` 选第一个 `allow_once`/`allow_always`，否则 `cancelled`；`reject` 永远 `cancelled`。**不 surfacing 给 human**。

**`disposeAcpChild`**（共享 cooperative teardown 阶梯）：

```ts
child.stdin?.end()                          // tier-1：EOF，child 的 flush/persistence/reap 窗口
if (await treeExitsWithin(child, eofGrace)) return
child.terminate()                           // tier-2：SIGTERM → spec grace → SIGKILL
await child.waitForExit()                   // 进程 owner 的 exit proof
```

**`acpStopReason`**：`end_turn`→`completed`、`max_tokens`→`max-tokens`、`refusal`→`refusal`、`cancelled`→`aborted`、`max_turn_requests`→`error`（**没有直接 harness 等价，报 error 而不是 partial success**）、unknown → `error`。

### 5.3 两个 ACP 端的对称（重要）

- **acp（server）**：`AgentSideConnection` + `makeAgent`，`@deepseek-ai/dsh-acp`。
- **subagent-acp（client）**：`ClientSideConnection` + `makeClient`，`@deepseek-ai/dsh-subagent-acp`。

**同一个 ACP 协议，两个方向，在 subagent seam 上汇合**。server 侧 `prompt` 发 `agent_message_chunk`，client 侧 `sessionUpdate` 收它并 fold 成最终文本。server 侧 `requestPermission` 发 one-shot 选项，client 侧按 policy auto-answer。

---

## 6. sdk —— out-of-process runtime SDK

`packages/sdk/{protocol,server,client}/src/*`。

> **定位**：从**另一进程**驱动 harness runtime。protocol = wire 协议，server = stdio JSON-RPC 插件，client = TS 客户端（design twin 是 `python/sdk`）。

### 6.1 protocol —— newline-delimited JSON-RPC 2.0

`protocol/src/{transport.ts,types.ts,index.ts}`。

#### 6.1.1 `JsonRpcLineTransport` —— 帧解析

- **帧分类**（`handleLine`）：`id + method` = request，`id` alone = response，`method` alone = notification。**malformed line 忽略**（`JSON.parse` catch 后 return）。
- **错误码**：无 handler → `-32601 method not found`；handler throw → `-32603`（带 `error.message`）。
- **`request` 的 abort**：`signal` 中止时 `pending.delete(id)` + reject（**不留 pending 状态**，响应可能永不来）。id 用 `req_${randomUUID().replaceAll('-','')}`。
- **`objectParams`**：数组/标量 collapse 到 `{}`。
- **`flush()`**：空 barrier（`output.write('', cb)`）——用于 shutdown 前确保前面帧已写出。

#### 6.1.2 wire 类型（`types.ts`）

```ts
interface HarnessSdkRequestMap {
  'initialize':    { params: InitializeParams; result: InitializeResult }
  'session/prompt': { params: SessionPromptParams; result: SessionPromptResult }
  'shutdown':       { params: undefined; result: Record<string, never> }
}
interface HarnessSdkNotificationMap {
  'session.event':      SessionEventNotification      // 每个 session-log 事件，stream 时即发
  'session.status':     SessionStatusNotification     // 'idle' | 'running'
  'subagent.started':   SubagentStartedNotification   // in-runtime child session 创建
  'subagent.finished':  SubagentFinishedNotification  // in-process subagent run 结束（remote 不报）
}
```

`InitializeParams{cwd, provider, model, maxTokens?}`，`InitializeResult{serverInfo:{name:'deepseek-harness-sdk-runtime', version}}`。`SessionPromptParams{sessionId, contentBlocks}`（未知 id 惰性创建 agent+session），`SessionPromptResult{messageId}`（durable enqueue receipt）。

### 6.2 server —— `HarnessSdkJsonRpcServer`

`server/src/{index.ts,server.ts}`。

#### 6.2.1 `apply`（plugin entry）

```ts
export const name = 'sdk-jsonrpc-server'
export const inject = ['agents']     // 只要 agent factory；initialize 用 ctx.get() 读可选 LLM seam
```

- **stdout 保留给协议帧**，所以 tree 不能 load stdout logger。
- `disposeAndExit`：`transport.flush()` → `rootFiber.dispose()` → `exit(0)`。**单 exit task**（`exitTask ??=`）——两个 racing shutdown 不能 dispose root 两次或 exit 两次。
- `shutdown` 的 handler 返回后 `setImmediate(() => disposeAndExit())`——**先写响应帧，再 flush/dispose/exit**。
- `ctx.effect` 挂 `transport.start()`，dispose 时 `server.shutdown()` + `transport.close()`。

#### 6.2.2 `HarnessSdkJsonRpcServer` 状态

```ts
private cwd = process.cwd()
private provider = 'deepseek-official'
private model = 'deepseek-official'
private maxTokens: number | undefined
private llmFiber: { dispose(): Promise<void> } | undefined   // deepseek fallback adapter
private sessions = new Map<string, SessionRecord>()
private sessionCreations = new Map<string, Promise<SessionRecord>>()  // 去重并发创建
private disposers: (() => void)[] = []
```

- **构造即订阅**四个 lifecycle（直到 shutdown）：`session/event` → `session.event`、`agent/status` → `session.status`、`session/created`（有 parent）→ `subagent.started`、`subagent/end` → `subagent.finished`。
- **`subagent/end` 只报 in-process child**：`if (!info.local) return`。注释强调「匹配 id 或 parent lineage 都不能确立 locality」——service 通过 child disposal 快照 provider name + local flag。parent 从 `carrierKeyOf(this)` 恢复（`this` 是 `Scoped<SubagentRuntime>`，`subagentParentOf` 用 `carrierKeyOf` 拿 `Agent`）。
- **`initialize`**：`maxTokens` 必须是正 safe integer；`resolve(cwd)`；`hasAdapterFor(provider)` 为 false 时，若 provider 不是 `deepseek-official` 则 throw，否则 `ctx.plugin(LlmDeepSeek, {})` 挂 fallback adapter。**fallback 只在 unowned 时挂**。
- **`prompt`**：`getOrCreateSession(sessionId)`，再「live registry 校验」（同 ACP bridge 的 `ctx.agents.get(...) !== ...` 防御），`createUserMessage` + `followup`，返回 `{messageId}`。**不把后续 activity 归给这个 prompt**（只返回 durable inbox identity）。
- **`shutdown`**：`performShutdown` 幂等（`shutdownTask ??=`）。顺序：settle 所有 pending creation → 逆序 pop disposers → `Promise.allSettled`（所有 handle.dispose + llmFiber.dispose）→ 失败聚合成 `AggregateError`。
- **`getOrCreateSession`**：`shuttingDown` 即 throw；已有返回；pending 返回；否则 `createSession` 存进 `sessionCreations`（`finally` 删除），并发去重。
- **`createSession`**：`ctx.agents.create({sessionId, meta:{cwd}, agentOptions:{provider, model, maxTokens?}})`。同样「无 preset 组合」。

### 6.3 client —— `HarnessClient` + `DeepSeekHarness`

`client/src/{client.ts,api.ts,types.ts,dispose.ts,index.ts}`。

> **关键前置**：client **在 harness context 之外运行**，所以它 `spawn` 直接走 `node:child_process` 而非 `dsh-subprocess` service——注释说这是「seam 的 documented exception for SDK-managed transports」。

#### 6.3.1 `HarnessClient`（低级协议 client）

```ts
export class HarnessClient {
  private child: ChildProcess | undefined
  private transport: JsonRpcLineTransport | undefined
  private stderrTail: string[] = []          // 保留 400 行
  private subscriptions = new Map<string, NotificationSubscriptionImpl>()
  private sessionParents = new Map<string, string>()   // child → parent，供树订阅
  private subscriptionSerial = 0
  private exitCode / spawnError / streamsSettled / closeTask
}
```

- **`start()`**：惰性 spawn，`stdio: ['pipe','pipe','pipe']`，`child.once('error')` 时 `transport.close()` + fail subscriptions（spawn 失败毁 pipe 没有 input 'end' edge，必须这里 fail pending）。stderr 按行 `appendStderr`（上限 400 行）。`streamsSettled` 等 stderr `close` + `exit` 都发生。**`child.once('close')` 才 `transport.close()`**（所有 stdio 已 settle，stdout 'end' 已 drain 完尾帧，此时 close 不丢响应）。
- **`request()`**：`exitCode/spawnError` 存在则先 `settleStreams` 再 throw `closedError`。**`requestTimeoutMs` 用 `AbortController`**——transport 的 abort 删 pending 条目，**但 server 侧 work 仍跑到 close**（没有 wire-level cancel）。transport 层失败 `settleStreams` + `closedError`（带 exit code + stderr tail）。
- **三个错误类**：`TransportClosedError`（进程没了/不可用）、`RequestTimeoutError`、`SdkProtocolError`（runtime 回应超出文档协议，如 `session/prompt` 响应没有 `accepted:true`）。
- **`subscribeSessionTree(sessionId)`**：client 端 scope（runtime 报每个 session，scope 在 client 做，mirror Python SDK）。用 `sessionParents`（从 `subagent.started` lineage 边记录）做 `isDescendantOf` 祖先判断。
- **`NotificationSubscriptionImpl`**：`queue` + `waiters` + `filter` + `failure`。**`push` 时 filter throw 只 fail 本 subscription**（detach，throw 变 terminal error），不打扰兄弟 subscription 或 transport read loop。`close()` 清 queue + fail（runtime-death 的 `fail()` 不清 queue，已 delivered 的仍可 `tryNext` drain）。
- **`close()`**：best-effort `request('shutdown')`（`shutdownTimeoutMs` 默认 1000）→ `disposeRuntimeProcess`（EOF → SIGTERM → SIGKILL 阶梯）→ `transport.close()` + fail subscriptions。

#### 6.3.2 `dispose.ts` —— 独立 teardown 阶梯

`disposeRuntimeProcess(child, {disposeEofGraceMs, disposeGraceMs}, platform)`：

1. `child.stdin?.end()`（cooperative flush）
2. `exitsWithin(child, eofGrace)` 命中则 return
3. **POSIX** `SIGTERM` → `exitsWithin(child, grace)`；**Windows** 跳过（Node 把 SIGTERM/SIGKILL 都 map 到 `TerminateProcess`）
4. `forceTerminateWithin(child, grace)`（SIGKILL + bounded exit edge）

`exitsWithin` 的 timer `.unref()`（pending grace 不阻止 parent loop 退出）；`forceTerminateWithin` 记 `accepted = child.kill('SIGKILL')`，超时报「SIGKILL was accepted/refused」。

#### 6.3.3 `DeepSeekHarness` + `HarnessSession`（高级 run API）

- **`DeepSeekHarness implements AsyncDisposable`**：`launch` spec + `cwd`/`provider`/`model`/`maxTokens`。**`cwd` 在 handshake 前 `resolve()` 成绝对**（child spawn 相对本进程 cwd，wire cwd 在 child 内再 resolve 一次，相对值会 double-resolve 成 `worker/worker`）。
- **`start()` memoized handshake**：失败时 `close()`（reap）+ 换 fresh `HarnessClient`，`this.closed` 为 true 则不再 retry。
- **`session(id?)`**：无 wire traffic，`session-${randomUUID()}`。
- **`HarnessSession.run(input, options)`**：`subscribeSessionTree(this.id)` → `client.prompt` 拿 `messageId` → **循环 `subscription.next()` 直到 `session.status` = `idle`**。用 `isInboxReceipt`（`agent/inbox/spliced` 里 `inserted` 含 `messageId`）确认「这是本 prompt 的 enqueue receipt」才开始 collect。`validatedSessionEvent` 在 wire 边界校验 `assistant/message` 的 content 形状（malformed runtime → `SdkProtocolError` 而非 type-invalid 数据）。
- **`RunResult{sessionId, finalResponse, events, notifications}`**：`finalResponse` 取最后一个 `assistant/message` 的 text 块拼接。

---

## 7. 跨层洞察（三条边界的共同骨架）

1. **「不驱动已退役 agent」防御在三个 server 里各写了一遍**：ACP bridge 的 `prompt`（`ctx.agents.get(...) !== ...`）、SDK server 的 `prompt`（同样的 live registry 校验）。原因相同——agent-loop-only reload 会 dispose loop 的 agent 但 server 的 session record 还在，retained agent 对 `followup()` 静默吞掉。这是「跨 reload 的 stale handle」这一类 bug 的统一防御。

2. **三种 teardown 阶梯收敛成同一个形状**：`stdin EOF（cooperative flush）→ SIGTERM → SIGKILL`。subagent-acp 的 `disposeAcpChild`、sdk client 的 `disposeRuntimeProcess` 都是这个形状；`dsh-subprocess` 的 `graceMs` 是它的 seam 抽象。不同点只在 EOF grace 的语义（child 需要更长窗口 flush persistence）。

3. **三个「对外面」各是一种 transport**：api = HTTP fetch carrier（connection，trust fence + WebSocket downlink）；acp = JSON-RPC stdio（`AgentSideConnection`/`ClientSideConnection`）；sdk = JSON-RPC stdio（`JsonRpcLineTransport`）。**protocol 是「数据形状」，carrier 是「怎么送」**，两者被刻意分开——acp 和 sdk 的 wire 类型在 protocol 包里定义，transport 独立。

4. **acp 是 api 的「标准协议」版本**：api 用 typert 把 Remote 服务编成 `POST /api/<ns>/<method>`，acp 用 ACP 把 agent 编成 `session/prompt`。前者是 dsh 私有的、编译期强类型的；后者是 interop 标准的、runtime 弱类型的。**同一个 agent 能力，两种对外形态**。

5. **trust fence 只在 api 的 connection 层**：DNS-rebinding Host fence + cross-site 标记 + Origin 精确匹配 + `PRIVILEGED_METHODS` loopback 钉死。acp 和 sdk 的 stdio transport **没有 trust fence**——它们的信任边界在「谁启动了这个进程」，由 caller 决定。

---

## 源文件索引

| 概念 | 文件 |
|---|---|
| 事件转发 allowlist + shape gate | `packages/api/remotes/src/remote-events.ts`, `index.ts`, `types.ts` |
| agent/session lookup resolver | `packages/api/remotes/src/agent-lookup.ts` |
| Client Remote 贡献挂载 | `packages/api/remotes/src/client/index.ts` |
| Gateway dispatch 全流程 + 17 错误码 | `packages/api/gateway/src/index.ts`, `types.ts` |
| Client RemoteService（无 Proxy） | `packages/api/gateway/src/client/index.ts` |
| 唯一 HTTP carrier + RPC host | `packages/client/connection/src/{index,rpc,rpc-host,api-path}.ts` |
| trust fence | `packages/client/connection/src/api-request-trust.ts` |
| node:http ↔ fetch 桥 + SSE 背压 | `packages/client/connection/src/http-bridge.ts` |
| 两条下行 WebSocket | `packages/client/connection/src/websocket-downlink.ts` |
| Client 半（controller/rpc/api） | `packages/client/connection/src/client/*.ts` |
| node:http 路由注册底座 | `packages/host/webserver/src/index.ts` |
| ACP server | `packages/acp/acp/src/{index,codec}.ts` |
| ACP out-of-process provider | `packages/subagent/subagent-acp/src/{index,run}.ts` |
| SDK wire 协议 | `packages/sdk/protocol/src/{transport,types,index}.ts` |
| SDK server | `packages/sdk/server/src/{index,server}.ts` |
| SDK client | `packages/sdk/client/src/{index,client,api,types,dispose}.ts` |

---

> 机制本体（typert）见 [typert-deep-dive.md](./typert-deep-dive.md)。本文的 api 段是 typert 的「消费者」视角；两篇合起来覆盖对外面 + typert 两块。
