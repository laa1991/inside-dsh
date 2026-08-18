# typert 类型图 deep-dive —— 编译期与运行时的同一事实

> 本文是 [07-typert.md](./07-typert.md) 的展开。07 一篇只给了「四包分工 + TypeGraph 概念 + SRC/LIB 双模式 + lookup + connection 是唯一 carrier」的高层骨架；本文把每一层的**具体字段、具体函数、具体时序**铺开。
>
> 一句话定位：dsh 的整个运行时是「插件 + seam」，几乎不讲类型；**typert 是唯一讲「编译期怎么把类型变成代码」的维度**。它解决一个具体问题——业务服务想被「外部」通过 wire 调用，但不想手写中心 API 接口、路由表、参数转换表、client stub、Zod schema。typert 用「一份类型图（TypeGraph）+ merge-extensible 的 type-level 声明」把这件事做成：类型事实提取一次，多个纯函数 emitter 各自投影出产物。

---

## 0. 四包物理布局与依赖方向

```
packages/typert/
  protocol/   —— 零依赖的「声明」层（types + decorator）
  registry/   —— 运行时反射注册表（ctx.typert）
  generator/  —— 构建期：源类型树 → TypeGraph → 产物
  loader/     —— 用 ctx.loader + ctx.typert 发现并注册生成产物
```

依赖方向（关键约束，倒置在哪）：

```
protocol  ←  零依赖，不 import cordis 的运行时值（只 import type）
   ↑
   ├── registry   （import protocol 的 type；zod 只在 registry）
   ├── generator  （import protocol 的 type；ts.Program 只在 generator）
   ├── loader     （import registry + protocol）
   └── business 包（import protocol 的 decorator，纯 type + 少量运行时函数）

        —— 反向：registry/generator 通过 `declare module` **增强** protocol 的
           空接口，而不是 protocol 依赖它们。
```

两个名字反复出现的「空接口」是整张图的心跳：

| 空接口（protocol 声明为空） | 谁在增强它 | 增强成什么 |
|---|---|---|
| `TypertLookupMap` | 业务包 / api 包 | `agent → SessionId` 等 Host 对象 ↔ wire identity 映射 |
| `TypertContextMap` | 业务包 / api 包 | `agent → SessionId` 等 scoped Context ↔ wire identity 映射 |
| `TypertRegistryContract` | registry | `register/get/resolve/list/getPackage/listPackages/toJSONSchema` |
| `TypertRemoteMap` | generator 产物 | 扁平 `namespace/method → (args) => Promise<RemoteResult<T>>` |
| `TypertRemoteNamespaceMap` | generator 产物 | 每个 namespace 的对象表面 |
| `TypertRemoteScopeMap` | generator 产物 | `ContextKey:namespace/method` 扁平映射 |
| `TypertRemoteEventSelection` | api/remotes | `Record<ApiRemoteForwardedEvent, true>` |
| cordis `Context` | protocol / registry / api | `typert` / `remote` / `typertGateway` / `webServer` |

这就是本文要反复回到的 **merge-extensible interface pattern**：一个包声明「空的合并接口」，别的包用 `declare module '@deepseek-ai/dsh-typert-protocol' { interface X { ... } }` 往里塞成员。TypeScript 会把所有声明合并成一个全局接口。**它是 dsh 里「单一事实来源」在 type-level 的载体**——稳定契约写在 protocol，各侧实现通过合并声明挂上去，谁也不用 import 谁的实现。

---

## 1. protocol —— 零依赖的「声明」层

`packages/typert/protocol/src/{types.ts,index.ts}`。types.ts 全 type + `declare module`，index.ts 只有 decorator 和一个 `WeakMap` 私有状态，**没有任何编译器 / Zod / Connection / 浏览器对象**。

### 1.1 类型级的两对「对象 ↔ wire」关联

```ts
declare const LOOKUP_HOST: unique symbol
declare const LOOKUP_WIRE: unique symbol
declare const CONTEXT_WIRE: unique symbol

export interface TypertLookup<Host, Wire> {
  readonly [LOOKUP_HOST]: Host
  readonly [LOOKUP_WIRE]: Wire
}
export interface TypertContext<Wire> {
  readonly [CONTEXT_WIRE]: Wire
}
```

- `TypertLookup<Host, Wire>`：Host 侧一个**活对象**（如 `Agent`）和它在 wire 上的 identity（如 `SessionId`）的**类型级**关联。注意这三个 `unique symbol` 是 `declare const`，运行时不存在——它们只用来把「类型参数对」编码成能 `infer` 的 nominal 形状，避免两个 `TypertLookup<A,B>` 因结构化类型相等而被误当同一类。
- 配套的 `TypertLookupHost<Lookup>` / `TypertLookupWire<Lookup>` / `TypertContextWire<ContextType>` 是 `infer` 提取器。

这一对（lookup 是「方法参数是活对象」，context 是「接收者是活 Context」）是**同一概念的两种落点**：`TypertLookup` 描述「某个**参数**不过 wire，只发 ID」，`TypertContext` 描述「某个**接收者（receiver）**不过 wire，只发 ID」。

### 1.2 `InvocationDescriptor` —— 本地反射，不是 wire message

这是整个 typert 协议里最重要的一个 type。它描述「一个被导出的方法调用」的完整形状，**只存在于本地（Host 侧和 Client 侧各生成一份）**，wire 上从不发它——wire 只发 `POST /api/<namespace>/<method>` + 具名 `args`。

```ts
export interface InvocationDescriptor {
  readonly id: string                    // 全局稳定生成 identity（<package>:... 的变体）
  readonly service: string               // Cordis service key（方法所在服务）
  readonly namespace: string             // wire namespace，默认 = service key
  readonly method: string                // 公共实例方法名
  readonly implementation?: string       // 当导出名是 alias 时，实际要 invoke 的成员名
  readonly invocation:                   // 接收者选择模式
    | { readonly kind: 'direct' }
    | { readonly kind: 'context'
        readonly context: string         // Context key（TypertContextMap 的 key）
        readonly wire: string            // 该 Context 的 wire 字段
        readonly codec: TypertCodec }
  readonly scope?: {                     // 可选：把「唯一的一个 lookup 参数」投影成 Context
    readonly context: string             // Context kind，Client binder 提供 identity
    readonly wire: string                // 被 Context identity 替换的 lookup 参数字段
  }
  readonly parameters: readonly InvocationParameterDescriptor[]
  readonly cancellation?: { readonly parameter: 'signal' }   // 传输取消注入在业务参数之后，不进 wire args
  readonly result: TypertCodec
  readonly sourceLocation?: InvocationSourceLocation   // 仅诊断用
}
```

**`InvocationParameterDescriptor`** 逐字段：

```ts
export interface InvocationParameterDescriptor {
  readonly name: string      // 源码参数名
  readonly wire: string      // wire `args` 对象里的必填 key
  readonly source: 'json' | 'lookup'   // JSON 直接传，还是 lookup 只发 ID
  readonly lookup?: string   // source==='lookup' 时的 lookup key
  readonly codec: TypertCodec
  readonly acceptsUndefined?: true     // 只有显式声明 `T | undefined` 才允许缺失字段 decode 成 undefined
}
```

**`TypertCodec` 是双模式的核心**：

```ts
export type TypertCodec =
  | { readonly mode: 'strict'; readonly typeSymbol: string; readonly schema: TypertSchema }
  | { readonly mode: 'src-json' }
```

- `strict`：LIB 模式，带 `typeSymbol`（canonical symbol，见 §3.4）+ 一个 `.parse()` 的 Zod schema。
- `src-json`：SRC 模式，只有「这是 JSON」的弱断言，没有任何 schema。

### 1.3 `RemoteResult<T>` —— carrier 失败折叠进 error 分支

```ts
export interface RemoteFailure {
  readonly code: string      // 开放的 code；闭集 RPC code union 属于 carrier 包（避免依赖倒置）
  readonly message: string
  readonly details: object
}
export type RemoteResult<T> =
  | { readonly ok: true; readonly value: T }
  | { readonly ok: false; readonly error: RemoteFailure }
```

设计点：**Remote face 自己把 carrier failure 折叠进 error 分支**，所以消费方不用 try/catch 去恢复一个 carrier 失败；只有「装配故障」（arity 错、方法未挂载、Context binder 缺失）才会 reject。`code` 留 `string` 开放是刻意的——封闭的错误码 union 属于 carrier（gateway），而 gateway 依赖 protocol，若 protocol 命名了 code union 就会**倒置这条依赖边**。

### 1.4 decorator + 私有 marker 表（SRC 模式的运行时地基）

`index.ts` 里的关键：decorator **只写私有模块状态**，不碰编译器。

```ts
const markers = new WeakMap<object, Map<string, StoredRemoteMethodMarker>>()
```

- `@Remote`：直接方法（`invocation: {kind:'direct'}`），可选一个字符串参数当 `exportName`（导出名 ≠ 实现名）。
- `@RemoteScope(key, exportName?)`：Context 方法（`invocation: {kind:'context', context: key}`）。
- 两个 decorator 都用 `context.addInitializer(...)` 在类实例化时执行 `mark(prototype, method, invocation, exportName)`。**marker 挂在 prototype 上**（不是实例），所以 `remoteMethods(service)` 读 `Object.getPrototypeOf(service)` 再查 `markers.get(prototype)`。
- `mark()` 里有**冲突检测**：同名方法带不同 invocation marker（或不同 exportName）直接 throw——「同一方法不能既 direct 又 context」。

**`bindTypertRemote(service, serviceKey, options?)`** 返回 `Object.freeze({service, serviceKey, namespace})`——一个「可见的、可 inspect 的 binding」，**没有任何编译器注入的 metadata**。这是 Gateway 在 SRC 模式下发现「哪个服务暴露了哪些方法」的入口：

```ts
export abstract class TypertRemoteService<out T = never> extends Service<T> {
  readonly typertRemote: TypertGatewayBinding<this>
  protected constructor(ctx: Context, serviceKey: string, options = {}) {
    super(ctx, serviceKey)
    this.typertRemote = bindTypertRemote(this, this.name, options)
  }
}
```

业务服务两种声明方式二选一：(a) 字段 `typertRemote = bindTypertRemote(this, serviceKey)`，或 (b) `extends TypertRemoteService` 并在 `super(ctx, serviceKey)` 里自动绑。两者都让 `Reflect.get(original, 'typertRemote')` 能拿到 binding，再配 `remoteMethods(original)` 拿到方法表——这正是 gateway 的 `srcClaims`（见 external-surfaces 文档 §3.3）。

**`isTypertRemoteSegment`**：

```ts
const TYPERT_REMOTE_SEGMENT_PATTERN = /^[A-Za-z0-9_$.-]+$/
export function isTypertRemoteSegment(value: string): boolean {
  return value !== '.' && value !== '..' && TYPERT_REMOTE_SEGMENT_PATTERN.test(value)
}
```

namespace / method / lookup / Context segment 都必须过这个语法——因为同一字符串要**原样穿过 Connection 的 endpoint grammar**（`/api/<namespace>/<method>`）。`bindTypertRemote`、`Remote(exportName)`、`RemoteScope(key)` 都 `validateName` 调它，失败即 throw。

**`TypertLookupFailure<Failure>`**：lookup 策略拒绝时抛的异常，`readonly failure` 是边界 adapter 的 typed 载荷。Gateway 保留这个载荷而不是塌缩成 infrastructure failure（见 external-surfaces §3.4）。

### 1.5 事件转发的 type-level 门

```ts
export type TypertForwardableEvent = {
  [Event in keyof Events]: unknown extends ThisParameterType<Events[Event]>
    ? ReturnType<Events[Event]> extends void ? Event : never
    : never
}[keyof Events]
```

**只有「不绑 Scope、返回 void」的 Cordis 事件**才能被单向 Remote 转发——这是「carrier 能不能表达这个形状」的编译期谓词，不是「哪些事件被转发」的决策。哪个事件**真被转发**由 Host assembly 的 `TypertRemoteEventSelection` 声明：

```ts
export interface TypertRemoteEventSelection {}   // 空，等 api/remotes 增强
export type TypertRemoteEvent = Extract<keyof Events, keyof TypertRemoteEventSelection>
```

### 1.6 模板字符串类型把扁平映射折叠成「命名空间对象」

generator 产出的 `TypertRemoteMap` 是**扁平**的 `{ 'namespace/method': (...) => ... }`。消费侧要的是 `ctx.remote.namespace.method(...)`，于是 protocol 提供把这些扁平 key 折叠成嵌套对象的**模板字符串类型**：

```ts
export type TypertRemoteNamespace<Namespace extends string> = {
  [Endpoint in keyof TypertRemoteMap as Endpoint extends `${Namespace}/${infer Method}`
    ? Method : never]: TypertRemoteMap[Endpoint]
}
```

`TypertRemoteScopeNamespace<Namespace, ContextKey>` 同理，但 pattern 是 `${ContextKey}:${Namespace}/${infer Method}`（scoped 的 endpoint 带 Context 前缀）。`TypertRemoteScopeApi<ContextKey>` 进一步枚举某个 Context kind 能访问的所有 namespace。**这些类型在「编译期」就把「扁平 endpoint map」重新组织成「按 namespace 分组的对象」**——运行时 Client 端就是据此生成 `RemoteNamespaceService`（见 external-surfaces §3.5）。

---

## 2. registry —— 运行时反射注册表（`ctx.typert`）

`packages/typert/registry/src/{service.ts,index.ts,types.ts,client/index.ts}`。

### 2.1 三个全局 key 组合子

```ts
typertKey(packageName, name)          // `<package>#<name>`          —— 一个 schema 的全局 key
typertPackageKey(packageName, face)   // `<package>#<face>`          —— 一个 package-face model
typertEndpoint(descriptor)            // `<namespace>/<method>`      —— local/remote 调用的 endpoint
```

三个 key 各有自己的命名空间：schema 用 `#name`，package 用 `#face`，invocation 用 `/method`。**运行时一致性不靠对象 identity，靠「同一 symbol key + 同一生成模型 + wire 行为」**——Host 和 Client 各自持自己 realm 的 Zod 实例，但 key 是字符串，跨 realm 可比较。

### 2.2 `TypertRegistry` 的四个 store

```ts
export class TypertRegistry extends Service implements TypertRegistryContract {
  private readonly schemas   = new Map<string, TypertSchemaRecord>()
  private readonly packages  = new Map<string, TypertPackageRecord>()
  private readonly localStore:  DescriptorStore      // kind 'local'
  private readonly remoteStore: RemoteStore          // 内部再包一个 kind 'remote' 的 DescriptorStore
  private readonly lookupStore: LookupStore
  private readonly contextStore: ContextStore
}
```

对外暴露的四个 getter 对应 `TypertRegistryContract` 的四个成员：`local` / `remotes` / `lookups` / `contexts`。

### 2.3 `DescriptorStore` —— local 与 remote 共用的调用注册表

```ts
class DescriptorStore {
  private readonly entries = new Map<string, DescriptorEntry>()  // endpoint → {descriptor, owner}
  private readonly ids     = new Map<string, DescriptorEntry>()  // descriptor.id → entry
  private readonly history = new Set<string>()                    // 曾经存在过的 endpoint（永不清）
  private readonly changes: ChangeSource
}
```

四个关键行为：

1. **`validate(descriptors)`**：先 `validateInvocation` 逐字段（id/service/namespace/method 的 segment 语法、result codec、每个参数的 wire 字段唯一性、lookup 参数不能 `acceptsUndefined`、JSON 参数不能带 lookup key、cancellation 必须是 `'signal'`、scope 必须选中「唯一 lookup 参数」且 `parameter.lookup === scope.context`、context invocation 的 wire 字段不与参数 wire 重复）。然后检查 endpoint 和 id 是否与「本批内 + 已注册」重复——**重复即整批拒绝**。
2. **`commit(owner, descriptors)`**：写入 entries + ids + **history**（history 只增不减）。
3. **`withdraw(owner, descriptors)`**：按 owner 精确删除（`entry.owner !== owner` 就 continue——防「后 owner 误删前 owner」）。
4. **`hasSeen(endpoint)`** 读 `history`——**这是「withdrawn 之后仍能认出这个 endpoint 曾经存在过」的关键**。它支撑 gateway 的 `hasSeen → definition-unavailable`（而不是 `method not found`）的 fail-closed 语义（见 external-surfaces §3.4）。

**`ChangeSource`** 是所有 store 的事件源：`subscribe(ctx, listener)` 用 `ctx.effect` 挂生命周期，`emit(change)` 逐个调用 listener 并 `report` 吞掉 throw（一个 listener 抛错不能炸掉别的 listener）。

### 2.4 `RemoteStore` —— 消费者选择的 Remote 贡献

```ts
class RemoteStore {
  private readonly packages = new Map<string, object>()   // package → owner
  constructor(private readonly descriptors: DescriptorStore) {}   // 复用 kind='remote' 的 DescriptorStore
}
```

`register(ctx, contribution)`：`validateSegment('Remote package name', ...)`，一个 package 只能注册一次（`packages.has` 即 throw），然后 `descriptors.validate` + `ctx.effect` 里 `packages.set` + `descriptors.commit`，dispose 时 withdraw。

### 2.5 `LookupStore` —— Host 对象 lookup 的 provider/resolver/definition 三层

```ts
class LookupStore {
  private readonly providers   = new Map<string, ProviderEntry<TypertLookupProvider>>()
  private readonly resolvers   = new Map<string, ProviderEntry<LookupResolverEntry>>()
  private readonly definitions = new Map<string, TypertLookupDefinition>()   // 稳定 wire 声明，provider 卸载后保留
  private readonly changes: ChangeSource
}
```

- **`register(ctx, key, provider)`**：校验 key/parameter/wire/hostTypeSymbol/wireTypeSymbol，key 不能重复注册；把 provider 的 `{key, parameter, wire, hostTypeSymbol, wireTypeSymbol}` 固化成 `TypertLookupDefinition` 存进 `definitions`。**关键 anti-drift 检查**：`if (known !== undefined && !lookupDefinitionEquals(known, definition)) throw`——同一个 lookup key 在本 registry 生命周期内**不许改变 wire 声明**（`lookupDefinitionEquals` 比四个字段）。
- **`configure(ctx, key, resolver)`**：替换「默认 resolve 策略」而不动 provider。key 只能 configure 一次。`get()` 时若存在 resolver，就返回「provider 的静态元数据 + resolver 的 resolve」合成的新 provider。
- **`get(key)`**：`providers.get(key)?.provider`，有 resolver 则用 resolver 的 resolve 覆盖。

**`definitions()` 的存在是为了 SRC 模式**：当一个 lookup provider 卸载（dispose）后，Gateway 仍要能认出「这个 wire 字段本来是 lookup」——从 `definitions` 拿稳定声明，把参数归类为 lookup 并 fail `lookup-unavailable`，**而不是把 wire 值降级当普通 JSON 传**（fail-closed）。

### 2.6 `ContextStore` —— Host resolver 与 Client binder

```ts
class ContextStore {
  private readonly hosts         = new Map<string, ProviderEntry<TypertHostContextProvider>>()
  private readonly hostResolvers = new Map<string, ProviderEntry<HostContextResolverEntry>>()
  private readonly clients       = new Map<string, ProviderEntry<TypertClientContextBinder>>()
  private readonly changes: ChangeSource
}
```

- `registerHost(ctx, key, provider)`：Host 侧的 Context resolver（wire id → 活 `Context`）。
- `configureHost(ctx, key, resolver)`：组合层覆盖默认 policy。
- `registerClient(ctx, key, binder)`：Client 侧的 identity binder（`identity(ctx) → Wire`，从调用方 Cordis Context 读身份）。
- `getHost(key)` / `getClient(key)` 同理带 resolver 覆盖合成。

三个 `ProviderEntry` 都 `{provider, owner}`，dispose 用 owner 精确删除。

### 2.7 `register()` —— 一个 package 贡献的原子批

`TypertRegistry.register(contribution)`（contribution 是 `TypertContribution`，见 §3.6）做三件事：`validatePackage`（face 只能是 `'host'|'client'`，`<package>#<face>` 唯一）→ `validateSchemas`（每个 `<package>#<name>` 唯一）→ `localStore.validate(invocations)`。然后**一个 `ctx.effect` 里原子地** set package + set 所有 schemas + commit invocations，dispose 时全部精确撤回。**任一步重复 = 整批拒绝**，不会出现「package 注册了但 schema 没注册」的中间态。

### 2.8 `TypertRegistryContract` 的 merge 增强

`index.ts` 里：

```ts
declare module '@deepseek-ai/dsh-typert-protocol' {
  interface TypertRegistryContract {
    register(contribution: TypertContribution): TypertDisposer
    get(key: string): TypertSchemaRecord | undefined
    resolve(key: string): TypertSchemaRecord
    list(filter?: TypertSchemaFilter): TypertSchemaRecord[]
    getPackage(packageName: string, face?: TypertFace): TypertPackageRecord | undefined
    listPackages(filter?: TypertPackageFilter): TypertPackageRecord[]
    toJSONSchema(key: string, params?: z.core.ToJSONSchemaParams): z.core.JSONSchema.BaseSchema
  }
}
```

这就是「protocol 声明空接口，registry 增强它」的具体实例。`toJSONSchema` 用 `z.toJSONSchema(this.resolve(key).schema, params)` 把活 Zod schema 投影成 JSON Schema，**不缓存结果**（每次现算）。

**Client face 是同一实现**：`registry/client/index.ts` 的 `inject: []`（无依赖），`apply` 就 `new TypertRegistry(ctx)`——**Host 和 Client 用同一份 `service.ts`**。

---

## 3. generator —— 编译期分析（TypeGraph IR + analyzer + emitter）

`packages/typert/generator/src/{model.ts,analyzer.ts,emitter.ts,renderer.ts,workspace.ts,cordis-catalog.ts,tsdown-plugin.ts}`。

核心原则：**generator 先把源类型树转成独立于编译器的 `TypeGraph`（IR），emitter 只吃 TypeGraph，不碰 AST / typechecker**。这是「单一事实来源」的编译期形态——类型事实提取一次，多个 emitter 纯函数投影。

### 3.1 `model.ts` —— TypeGraph IR 的结构

```ts
// ~25 个 TypeNodeModel 变体
keyword / literal / parenthesized / reference / union / intersection / array / tuple /
object / function / constructor / indexed-access / operator / conditional / infer /
mapped / template-literal / type-query / import-type / predicate / this

// 一个类型声明
interface TypeDeclarationModel {
  id: SymbolId          // <package>:<file>#<name>
  kind: 'interface' | 'class' | 'alias' | 'enum'
  members: ...
  parts: ...            // merged interface 的多个声明部分
}

// 一个 face（host 或 client 各自独立编译的 TS program）
interface FaceModel { face, packages, graph }

// 整个工作区
interface WorkspaceModel { faces, crossFaceLinks }
```

**dual-face** 是这个 IR 的根本设定：host 和 client 是**两个独立编译的 TS program**，`WorkspaceModel` 里有 `faces` 和 `crossFaceLinks`（跨 face 引用）。这是「同一份源码，两个 realm 各自生成」的模型化。

### 3.2 `analyzer.ts`（~3114 行）—— 从 ts.Program 到 WorkspaceModel

关键类与函数：

- **`WorkspaceAnalyzer`**：`loadRegistrations`（通过 tsconfig 的 `projectReferences` 发现项目），`analyze()` → `WorkspaceModel`，`analyzeInBatches`（分批），`discoverPackages`，`indexSourceDeclarations`，`checkProject`。
- **`FaceAnalyzer`**：
  - `collectExports` / `analyzePackage`
  - `collectServices`：从 **`declare module '@deepseek-ai/cordis' interface Context/Events`**（即 Cordis 的合并声明）+ 显式 `@typert service` 标签发现服务
  - `collectInvocations`：从 `@Remote` / `@RemoteScope` decorator 发现方法
  - `gatewayBinding`：从 `typertRemote = bindTypertRemote(this, serviceKey)` 字段，或 `extends TypertRemoteService` 的 `super(ctx, serviceKey)` 里发现 binding
- **`resolvedRemoteCodecType`**：这是**编译期 RPC 机制里最巧妙的一步**。Remote 边界上作者写的 `ts.TypeNode` 可能是个 mapped/conditional/declaration-merged 类型（不是一个「能直接转成 codec」的具体结构）。这个函数**把该 TypeNode 穿过 checker 求值成具体的 `codecType` TypeNodeId**——于是那些「类型被 checker 展开后的」结果能被校验，而**不用给 emitter 教一套 TS 类型求值器**。环引用处理：`resolvedCycleReference` 生成 `${name}RemoteCodec` 别名声明。
- **`assertRemoteJsonType`**：拒绝 class 实例、callable、symbol key、非有限（non-finite）、unconstrained `any`/`unknown`。
- **`remoteBoundary`**：产生 `typeSymbol` = canonical `specifier#name`（来自 `publicRemoteType`）当类型是命名类型，否则回退到一个 fallbackTypeSymbol 字符串。
- **`targetForReference`**：分类一个引用的目标——declaration / type-parameter / cross-face / external / standard。
- **`convertType`**：`ts.TypeNode` → `TypeNodeModel`。
- **`symbolId`**：`${packageName}:${file}#${name}`。
- **write-mode**：`SourceEditQueued` → `applyEdit` → 重新 analyze（用于缺类型注解时的写回）。

### 3.3 `emitter.ts` —— FaceModel → 产物

- **`FaceModelEmitter.emit`** → `ModelEmitResult { js, dts, remote? }`。
- **`SchemaEmitter`**：`TypeNodeModel` → zod 表达式。关键映射：
  - declaration 引用 → `z.lazy(() => name)`（因为声明可能互相引用，惰性求值破环）
  - generic 声明 → 变成**函数**，接收 `typeN$schema` 参数（泛型参数在调用处实例化）
  - heritage（继承）→ `z.intersection`
  - 各种修饰 → `.describe()` / `.optional()` / `.readonly()`
- **`renderJs`**：产出 TYPERT manifest（`package` / `face` / `schemas` / `invocations` / `model`）。
- **`renderDts`**：`export declare const TYPERT: unknown`——**故意是 `unknown`**，让业务包不依赖 runtime registry 的类型（解耦）。
- **`emitRemote`**：产出 `TYPERT_REMOTE`（带 descriptors）。
- **`renderRemoteDts`**：产出 `declare module '@deepseek-ai/dsh-typert-protocol'` 增强 `TypertRemoteMap` / `TypertRemoteNamespaceMap` / `TypertRemoteScopeMap`，每个方法签名是 `=> Promise<RemoteResult<${result}>>`。

### 3.4 `renderer.ts` —— TypeGraphRenderer

`renderType` / `renderMember` / `renderDeclaration` / `declarationClosureForMembers` / `declarationClosureForTypes`——把 TypeNodeModel 渲染回 TS 字符串（用于生成的 dts 里的类型签名 + cordis-catalog 的 docs）。

### 3.5 `workspace.ts` —— WorkspaceTypertGenerator

`discover` / `generate` / `validateExport`。**`validateExport` 断言 package 导出 `./typert` / `./client/typert` / `./remote` 且形状必须是 `lib/typert.{face}.{js,d.ts}`**——即生成产物的**精确 subpath + 文件形状**是编译期强校验的，导出不齐就 build 失败。

### 3.6 `cordis-catalog.ts` —— CordisCatalogProjector

- JSDoc 完整性门（缺 JSDoc 即门禁失败）
- `@mode` 校验（`emit` | `bail` | `waterfall` | `parallel` | `serial`）
- `renderRuntimeApi` → `SERVICE_API` / `EVENT_API` / `TYPE_API` / `queryServiceApi` / `queryEventApi`
- `renderPageRegion` → 带 `REGION_BEGIN` / `REGION_END` 标记的 docs 页

这是「同一个 TypeGraph 喂的第 4 个 emitter」——把类型事实投影成**文档**。

### 3.7 `tsdown-plugin.ts` —— typertPlugin

rolldown 的 transform 用 `ts.transpileModule` **lowering decorator**（因为 SRC 模式 decorator 是运行时 marker，构建期要把 decorator 语法降级），writeBundle 时 emit artifacts。

---

## 4. loader —— 自动注册生成产物

`packages/typert/loader/src/index.ts`：

- **`validateTypertManifest`**：校验 manifest 的 module/file 边界、`package` / `face` / `schemas`（zod v4 `_zod` 标记）/ `model` / `invocations` 字段。
- **`apply(ctx)`**：要求 `ctx.baseUrl`；**增量**（per-entry dirty-set）+ `internal/plugin` 时 microtask flush；**per-package 的 verdict/manifest cache 永不过期**（只增不减，配合 DescriptorStore 的 history 语义）；activation pass 把多个失败聚合进 `AggregateError`。

loader 的职责是「发现 Loader 条目 → 调 registry.register 注册生成的 Host 产物」，它自己不做任何分析。

---

## 5. 跨层机制总结（把上面串起来的几条线）

### 5.1 SRC vs LIB 双模式 —— 全图的张力来源

| | SRC（source 启动，tsx） | LIB（构建/CI） |
|---|---|---|
| 跑 ts.Program？ | 否 | 是（完整 analyze） |
| decorator 落地 | `WeakMap` 记 method name + 参数名 | 编译期 `collectInvocations` |
| descriptor 怎么来 | 运行时从 JS 函数签名（`Function.prototype.toString` via `methodParameterNames`）拼 permissive descriptor | 生成 strict descriptor（带 Zod codec + typeSymbol） |
| codec | `{mode:'src-json'}`（只断言是 JSON） | `{mode:'strict', typeSymbol, schema}` |
| lookup 归类 | 从 `lookups.definitions()` 拿稳定 wire 声明 | 编译期 `resolvedRemoteCodecType` + `remoteBoundary` |

**Client 永远 strict codec**——弱 descriptor 只存在于 Host 侧，wire 契约仍严格。这是「不引入 loader hook 就能 source 启动」的代价最小的处理。

### 5.2 lookup = 「wire 上只有 ID，Host 上才有活对象」

`TypertLookup<Host, Wire>`（参数不过 wire）+ `TypertContext<Wire>`（接收者不过 wire）两条对称。`Agent` 等复杂对象**从不过 wire**：`TypertLookupMap` 声明 `agent → SessionId`，provider resolve id → 活对象。这跟 capability seam 的三角色**同构**（merge-declared 类型 + provider + Gateway consumer）。稳定 wire 声明在 resolver 卸载后**保留**（`LookupStore.definitions` + `lookupDefinitionEquals` anti-drift），所以 SRC 继续把参数归类为 lookup 并 fail `lookup-unavailable`，**不把 wire 值降级当普通 JSON**（fail-closed）。

### 5.3 merge-extensible interface pattern —— type-level 的单一事实来源

协议声明「空合并接口」，各侧 `declare module` 增强。收益：(a) 稳定契约集中在 protocol，(b) 实现方不互相 import，(c) TypeScript 合并出一个全局可查的接口。具体实例：`TypertLookupMap` / `TypertContextMap` / `TypertRegistryContract` / `TypertRemoteMap` / `TypertRemoteNamespaceMap` / `TypertRemoteScopeMap` / `TypertRemoteEventSelection` / cordis `Context`。

### 5.4 同一 TypeGraph 多产物

`typert.host`（Host 自身反射 + inbound Gateway 信息）/ `typert.remote-client`（Host Program 的**第二个 emitter**，对任意消费环境的 wire 投影，无 Host Cordis merge）/ `typert.client`（Client 自身反射）/ cordis-catalog（docs）。**每个 emitter 是纯函数**——同一 `TypeGraph` 提取一次，多处投影，互不污染。

---

## 源文件索引

| 概念 | 文件 |
|---|---|
| 类型级声明 + InvocationDescriptor + merge 接口 | `packages/typert/protocol/src/types.ts` |
| decorator + bindTypertRemote + markers WeakMap | `packages/typert/protocol/src/index.ts` |
| TypeGraph IR | `packages/typert/generator/src/model.ts` |
| ts.Program → WorkspaceModel（双模式/typeSymbol/codec） | `packages/typert/generator/src/analyzer.ts` |
| FaceModel → zod/manifest/dts/remote | `packages/typert/generator/src/emitter.ts` |
| TypeGraph 渲染回 TS | `packages/typert/generator/src/renderer.ts` |
| discover/generate/validateExport | `packages/typert/generator/src/workspace.ts` |
| cordis 目录投影 | `packages/typert/generator/src/cordis-catalog.ts` |
| rolldown transform + artifact | `packages/typert/generator/src/tsdown-plugin.ts` |
| 运行时四个 store | `packages/typert/registry/src/service.ts` |
| TypertRegistryContract 增强 | `packages/typert/registry/src/index.ts` |
| Client face | `packages/typert/registry/src/client/index.ts` |
| 自动注册 | `packages/typert/loader/src/index.ts` |

---

> 续接：本 deep-dive 停在「typert 机制本体」。它作为**机制**被 api 层消费的那一半（remotes 的 event 转发、gateway 的 dispatch、client 的 `RemoteNamespaceService`、connection 作为唯一 carrier、trust fence）写在另一份 [external-surfaces-deep-dive.md](./external-surfaces-deep-dive.md)。
