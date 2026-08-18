# system-prompt + scope deep-dive —— 模型可见内容的组装工厂

> 本文是 spine 里 **system-prompt** 段的展开，但它必须先讲清一个更底层的横切原语：**`dsh-scope`**（scoped 注册原语）。system-prompt 的整个结构（`ScopedLayers` + `NamedEntries`/`AnonymousEntries` + `scopeTarget`）都建在 scope 上；scope 本身是 spine 之外、被 session/tools/agent/agent-loop/subagent 共用的「怎么把注册挂到某个 context/agent 名下」的机制。
>
> 一句话定位：**scope 是「scoped 注册」的地基，system-prompt 是「每步模型输入」的组装注册表**。两者合起来回答：模型每步看到的 system prompt / 工具 schema / 变量，怎么从一堆 plugin 的贡献里**确定性**地拼出来，又怎么被 per-agent scope **遮蔽/覆盖**。
>
> 与已写几篇的衔接：session-log 讲「事实怎么记」，persistence 讲「怎么落盘」，agent-loop 讲「循环怎么转」；这篇讲「**每次模型调用前，喂给模型的『世界观』怎么组装**」——它是 agent-loop `buildRequest` 里 `resolveSeedConfig → systemPrompt.assembleForStep` 那一跳的上游。

---

## 0. 包地图（2 包 6 文件）

```
packages/core/scope/          地基：scoped 注册原语（spine 之外，被多处共用）
  src/index.ts                 createScope / scopeOf / ScopeKey + scopeParents + bindScopeParent
                               + scopeTarget（routing-only 事件 carrier）/ isScopeCarrier
  src/store.ts                 ScopedLayers（global eager + scoped lazy）+ NamedEntries + AnonymousEntries
  src/invariant.ts             scope 派发不变量（carrier 存在性 + carrier key ≡ 事件 subject）
  src/scoped-events.generated.ts  生成的事件→routing-subject resolver 映射（不可手改）

packages/core/system-prompt/  消费方：prompt 组装注册表
  src/index.ts                 SystemPrompt 服务（section/context/suppressRuntimeContext/tools/variable
                               + assemble 的精确时序 + renderPrompt/interpolate 严格插值）
  src/invariant.ts             system-prompt 组装结果不变量（validateAssembly）
```

（`scoped-events.generated.ts` 是生成的——`pnpm run gen-scoped-events` 从事件声明 + 真实 `scopeTarget` 调用点派生 resolver 映射，把「这个事件用 args 里哪个字段当 routing subject」编译成一张表。）

---

# Part I —— `dsh-scope`：scoped 注册原语

## 1. 一个关系，两个方向（scope 的核心心智模型）

scope 包的注释开宗明义：**一个 `scopeParents` WeakMap 同时驱动两条相反方向的继承**。

```
注册视图：继承「向下」    子 scope 看见祖先的 layers（ScopedLayers，最近者遮蔽最远者）
事件准入：延伸「向上」    tagged 在祖先的 listener 收到 descendant key 派发的事件（绝不反方向）
```

```ts
const scopeParents = new WeakMap<ScopeKey, ScopeKey>()   // 唯一事实来源
```

- **`ScopeKey = object`**：opaque、identity-compared 的 scope 身份。是 object 不是 string——它靠引用相等，不靠命名，所以「两个同名 scope」天然就是两个 key，没有撞名问题。
- **`scopeChainOf(key)`**：`[key, parent, grandparent, …]`，nearest-first。
- **`bindScopeParent(key, parent)`**：**一次性绑定**——已绑定的 key 再绑 throw；只有返回的 `ScopeParentBinding.rebind(next)` 能重链。这个 `rebind` 就是「blank-session recompose」操作用的（换个 parent 重新组合），它的合法性由 holder 保证（**这个关系看不见 session log 里记了什么**，所以只有 holder 能保证「旧 parent 下产出的东西已不再被 retained」）。**每次 bind/rebind 都查环**（`linkScopeParent` 走 parent 链，撞回 key 即 throw），因为每个 chain consumer 都走到 root，环会死循环。

**为什么两个方向不矛盾**：注册继承和事件准入是**两个不同的问题**。注册要「最近者胜」（shadowing 是覆盖语义），事件要「祖先能观察后代」（一个 standing composition 要能观察它组合下的每个 agent）。

## 2. `createScope` —— mint 一个 tagged context

```ts
export function createScope(ctx: Context, key: ScopeKey, options?): Scope {
  if (options?.parent !== undefined) bindScopeParent(key, options.parent)
  const fiber = ctx.plugin(scope)                       // 一个空 plugin 作 backing fiber
  const scoped: Context = fiber.ctx.extend({ [kScope]: key })   // tag 打在 context 上
  let disposing: Promise<void> | undefined
  return {
    ctx: scoped,
    rawDispose: fiber.dispose,                          // EXACT Cordis disposer
    dispose: () => (disposing ??= quiesceFiber(fiber)), // idempotent + 共享 quiescence
  }
}
```

- **`kScope` Symbol 是 tag**：`scopeOf(ctx)` 读 `(ctx as ...)[kScope]`。**derived context 继承 tag**（一个 `extend`、一个挂其下的 fiber 都带着同一 tag；嵌套 scope 最近 tag 胜）。
- **`Scope.rawDispose` 是 EXACT disposer**：一个 composite（generator）effect 可以 `yield this function`，让 scope 的 teardown 嵌套在**那个 yield 位置**——Cordis 按 function identity 去重嵌套 effect，若 yield 一个 wrapper 会让 scope 变成并发兄弟而不是嵌套。
- **`Scope.dispose()` 幂等 + 共享**：`disposing ??= ...` 让并发/重复调用 await 同一个 teardown，包括 `rawDispose` 已先调用底层 single-shot disposer 的情况。`quiesceFiber` 额外跟 fiber 的 `inertia`（异步 teardown 还没走完的部分）。

**一个关键的「信任」边界**：`createScope` 的 typed same-process key 是被信任的（`ScopeKey = object` 不是 from-wire）。scope **不是 sandbox 也不是 authority 边界**——它只是「可信同进程插件」的路由。

## 3. `scopeTarget` —— routing-only 事件 carrier

```ts
export function scopeTarget<T>(base: T, key: ScopeKey | undefined): Scoped<T> {
  const baseFilter = (base as ...)[CordisContext.filter]
  const carrier = {
    [CordisContext.filter](ctx: Context): boolean {
      if (baseFilter !== undefined && !baseFilter.call(base, ctx)) return false
      const tag = scopeOf(ctx)                          // listener 的 scope tag
      if (tag === undefined) return true                 // untagged listener 全局准入
      for (let cursor = key; cursor !== undefined; cursor = scopeParents.get(cursor))
        if (cursor === tag) return true                  // 走 dispatch key 的祖先链
      return false
    },
  }
  carrierKeys.set(carrier, key)
  return carrier as unknown as Scoped<T>
}
```

**三段 filter 逻辑**（要精确读）：
1. `base` 自己的 Cordis filter 先过（保留 subject/service 的既有 filter）。
2. **listener 无 tag → `true`**（untagged listener 全局收到，无论 dispatch key）。
3. **listener 有 tag → 从 dispatch key 出发走祖先链**，撞到 `tag` 才准入。即 **listener tag 是 dispatch key 的祖先**才收到。tag 在 dispatch key 之下 → 永远收不到（事件只向上流，从不向下）。

**`carrierKeys` WeakMap** 区分「有 key 的 carrier」和「无 key 的 carrier / 非 carrier」。`isScopeCarrier` 判「是不是 `scopeTarget` 造的」，`carrierKeyOf` 读它的 routing key。

**为什么叫 carrier**：`scopeTarget(subject, key)` 返回的 `Scoped<T>` **不暴露 subject 的属性**——它只有 routing state，真实 subject 由事件参数携带。类型上 `Scoped<T>` 是 opaque brand（`readonly [ScopedBrand]: T` 记录 subject 类型供 dispatch 检查，但不暴露属性）。所以 scope-filtered 事件在类型上**要求** carrier 作 `this`，用裸 subject 派发是编译错误。

## 4. `ScopedLayers` —— 一个 registry 的 global + 精确 scope 层

```ts
export class ScopedLayers<L extends ScopeLayer> {
  readonly global: L                                    // eager 构造
  private readonly scoped = new Map<ScopeKey, L>()      // lazy
  constructor(createLayer, onChange) { this.global = createLayer(undefined) }
}
```

四个读方法 + 一个写方法，每个的「链意识」都不同（这是最容易踩坑的地方）：

| 方法 | 链意识 | 语义 |
|---|---|---|
| `peek(scope)` | **刻意 chain-blind** | 读某 scope **自己的**贡献（restrictions/guards），**绝不静默继承祖先**。要用继承就显式 `chainLayers` |
| `chainLayers(scope)` | 走祖先链 | 现有 overlay，**最远祖先在前、精确 scope 最后**——调用方按序叠，最近者最后写 |
| `merge(scope, pick)` | 走祖先链 | 物化「global + 链上 shadow」，insertion-ordered，最近 scope 的 name 胜 |
| `effect(ctx, action)` | 由 `scopeOf(ctx)` 定 | 从**同一个 context** 导出「可见性 + effect ownership」 |

**`merge` 的实现**：`new Map(global.entries())` 起步，然后 `chainLayers(scope)` 里 `merged.set(name, value)` 逐层覆盖。所以「global 名 → 祖先 shadow → … → 最近 scope shadow」是最终有效表。

**`effect` 是「context 决定可见性 + ownership」的落点**：

```ts
effect(ctx, action, options): () => void {
  const scope = scopeOf(ctx)
  const notify = options.notify ?? true
  const dispose = ctx.effect(function* () {
    let layer: L, created = false
    if (scope === undefined) layer = this.global
    else { existing ?? (layer = createLayer(scope); scoped.set(scope, layer); created = true) }
    let undo
    try { undo = action(layer) }
    catch (e) { if (scope !== undefined && created && layer.isEmpty()) scoped.delete(scope); throw e }
    yield () => { undo(); if (scope !== undefined && layer.isEmpty()) scoped.delete(scope); if (notify) onChange() }
    if (notify) onChange()
  }.bind(this), options.label)
  return dispose
}
```

- **`scopeOf(ctx)` 同时决定「挂到哪个 scope」（可见性）和「effect 归属哪个 fiber」（ownership）**——这是 scope 包的「设计契约」：一个注册不可能「在一个 scope 可见、却随另一个 scope 销毁」。
- **undo 在 notify 之前安装**（`yield` 之前 `action` 返回 undo，`yield` 里先 `undo()` 再 `onChange()`）。所以 teardown 时先撤注册、后发 change 通知，观察者看到的是「已撤」状态。
- **exact-scope 层只在** complete aggregate 空时回收（`layer.isEmpty()`）。
- **`onChange` 在注册成功时同步发一次**（`yield` 之后那行），dispose 时再发一次。system-prompt 用它 emit `system-prompt/change`。

## 5. `NamedEntries` / `AnonymousEntries` —— 两个存储原语

**`NamedEntries<V>`**（insertion-ordered named，duplicate 由 caller 提供 diagnostic）：

```ts
insert(name, value): () => void {
  if (data.has(name)) throw duplicateError(name)
  data.set(name, value)
  let active = true
  return () => { if (!active) return; active = false; data.delete(name); if (data.size === 0) this.data = new Map() }
}
```

**`AnonymousEntries<V>`**（insertion-ordered anonymous）：`Symbol()` 作 key，所以**相等的 value 仍是独立注册**（两个 plugin 各自 suppress 同一件事，互不合并、互不干扰）。

**两者共享一个「drained-generation」迭代器边界**：表 drain 到空时 `this.data = new Map()`，把已有迭代器从后续插入**摘开**——一个 nonempty 表 generation 内的迭代器是 live 的，drain 后它们不会追上新插入。这是一个微妙但重要的正确性保证（避免「迭代途中表被清空又填新值，旧迭代器读到新值」的越界）。

---

# Part II —— `dsh-system-prompt`：prompt 组装注册表

## 6. `PromptLayer` —— 一张 scope 层上的五张表

```ts
class PromptLayer implements ScopeLayer {
  readonly sections: NamedEntries<PromptSection>
  readonly contexts: NamedEntries<PromptContext>
  readonly runtimeContextSuppressors = new AnonymousEntries<true>()
  readonly toolProviders = new AnonymousEntries<ToolProvider>()
  readonly variables: NamedEntries<VariableProvider>
  constructor(scope) {
    this.sections = new NamedEntries(name => new Error(scope === undefined
      ? `prompt section "${name}" is already registered (for a per-agent override, register through that agent's \`agent.ctx\` instead)`
      : `prompt section "${name}" is already registered in this scope`))
    // contexts / variables 同构的 duplicate 诊断
  }
  isEmpty() { return 五个表全空 }
}
```

**注意 duplicate 诊断的两条路径**：global 层的报错额外提示「要 per-agent override，走 `agent.ctx` 注册」——把「撞名」直接指向正确的解决方式（遮蔽而非换名）。这是「命名即遮蔽」设计的用户体验落点。

## 7. 五个注册方法 —— 全是 `ScopedLayers.effect` 的薄封装

| 方法 | 表 | 语义 |
|---|---|---|
| `section(PromptSection)` | `sections` | `order` 非有限数 throw；scoped 遮蔽 global 同名 |
| `context(PromptContext)` | `contexts` | 同上；动态 runtime context 贡献 |
| `suppressRuntimeContext()` | `runtimeContextSuppressors` | `append(true)`；多个 suppressor 独立 disposable |
| `tools(provider)` | `toolProviders` | 每个 assembly 求值；返回 `{schemas, knownNames?}` |
| `variable(name, provider)` | `variables` | name 匹配 `/^[a-z][a-z0-9_]*$/`；`undefined` = 本 assembly 无值 |

**`PromptSection` 的 `complete?: true`**：把这条贡献当「完整 system prompt」。assembly 仍跑协作 waterfall（让 tools/contexts/variables 正常解析），**之后把这一条恢复成唯一 section**。多于一条 effective complete → assembly fail。

**`PromptSection.text` 是 `string | (ctx) => string`**：静态文本或每个 assembly 求值的 provider。文本可含 `{{variable}}`，**延迟到 `renderPrompt` 才插值**（组装时 unresolved）。

## 8. `assemble()` 的精确时序（本篇核心）

```ts
async assemble(context: AssembleContext = {}): Promise<PromptAssembly> {
  const scope = context.scope
  const scopeLayers = this.layers.chainLayers(scope)
  const runtimeContextSuppressed =
    !this.layers.global.runtimeContextSuppressors.isEmpty()
    || scopeLayers.some(layer => !layer.runtimeContextSuppressors.isEmpty())

  // ① variables：global 先，scope-chain 从远到近，最近者胜
  const variables = {}
  for (const [name, provider] of global.variables.entries()) variables[name] = provider(context)
  for (const layer of scopeLayers) for (const [name, provider] of layer.variables.entries()) variables[name] = provider(context)

  // ② sections/contexts：merge 物化 effective 表（最近 shadow 最远）
  const sectionByName = this.layers.merge(scope, l => l.sections)
  const contextByName = this.layers.merge(scope, l => l.contexts)

  // ③ tools：所有 provider（global + 链），collect schemas + knownNames
  const providers = [...global.toolProviders.values(), ...scopeLayers.flatMap(l => [...l.toolProviders.values()])]
  const collected = []; const knownNames = new Set()
  for (const provider of providers) {
    const result = provider(context)
    const schemas = result.schemas.map(({name, description, parameters}) =>
      ({ name, description, parameters: structuredClone(parameters) }))
    const acceptedKnownNames = result.knownNames ?? schemas.map(t => t.name)
    collected.push(...schemas); for (const n of acceptedKnownNames) knownNames.add(n)
  }

  // ④ 排序 + complete 检查
  const sectionDefinitions = [...sectionByName.values()].sort((a, b) => a.order - b.order)
  const completeSections = sectionDefinitions.filter(s => s.complete === true)
  if (completeSections.length > 1) throw new Error(`multiple complete prompt sections...`)

  // ⑤ 组装（text resolve 成 string，但仍未插值；complete section 在这里 snapshot）
  let completeSection: AssembledSection | undefined
  const sections = sectionDefinitions.map(section => {
    const assembled = { name: section.name, text: typeof section.text === 'function' ? section.text(context) : section.text }
    if (section.complete === true) completeSection = { ...assembled }
    return assembled
  })
  const assembly = {
    sections,
    contexts: runtimeContextSuppressed ? [] : [...contextByName.values()].sort(by order).map(resolve text),
    tools: orderTools(collected, this.toolOrder, knownNames),
    variables,
  }

  // ⑥ waterfall（scope-filtered，结果 authoritative）
  const transformed = await this.ctx.waterfall(
    scopeTarget(this, scope), 'system-prompt/assemble', assembly, context,
    () => Promise.resolve(assembly),
  )

  // ⑦ complete / suppressed 的「事后强制」
  if (completeSection === undefined && !runtimeContextSuppressed) return transformed
  return {
    ...transformed,
    sections: completeSection === undefined ? transformed.sections : [completeSection],
    contexts: runtimeContextSuppressed ? [] : transformed.contexts,
  }
}
```

**几个精确的语义**（这些是 system-prompt 的「设计气味」所在）：

1. **variables 用手写循环，sections/contexts 用 `merge`**——因为变量是 `name → provider` 求值（每层求值一次、最近胜），而 section/context 是 `name → definition` 遮蔽（只求值最终胜者）。两种遮蔽的**求值时机不同**：变量每个 layer 都跑 provider（最近覆盖），section 只有最终 winner 跑 provider。

2. **`completeSection` 是 waterfall 之前的 snapshot**：`complete === true` 时，把**已 resolve 文本**（未插值）复制进 `completeSection`。waterfall 之后 `sections: [completeSection]` **整个替换** waterfall 产出的 sections——listener 不能增删改这条 complete prompt。这就是事件声明里那句「A registered complete section is restored after this waterfall, so listeners cannot add to or replace that scope's system prompt」的机制本体。

3. **`runtimeContextSuppressed` 在 waterfall 之后仍强制 `contexts: []`**——listener 通过 waterfall 添加的 context 也会被清掉，但**负责那些事实的服务/策略/enforcement 不受影响**（suppressor 只拦渲染，不关底下的服务）。

4. **tools 的 `parameters` 用 `structuredClone`**——detach，防 provider 持有的 schema 对象被下游 mutate 污染 registry。

5. **普通路径 `return transformed`（不展开）**，special 路径才 `{...transformed, ...}` 覆盖——无 complete 无 suppress 时零拷贝，有才强制。

## 9. `orderTools` + `TOOL_ORDER_REST` —— 工具的 canonical 顺序

```ts
export const TOOL_ORDER_REST = '<unlisted-tools>'
```

- **无 `toolOrder`** → 纯 lexicographic（`compareToolNames`：code-unit 比较，locale-independent，跨机器一致）。
- **有 `toolOrder`** → `validateToolOrder` 先查「无重复 + 恰好一个 rest entry」（否则 load 时 throw）。`orderTools` 再：provider 返回 reserved name → throw；configured name 不在 `knownNames` → throw（报错列出已知工具名）；listed tools 占 listed 位置，unlisted tools 落到 rest entry 位置 lexicographic 排序。

**为什么是中心列表而非 per-plugin 权重**：见 `.agents/notes/.../2026-07-06-explicit-tool-order.md`。核心是「registration order 是 plugin-load artifact」——canonical 化让顺序**可复现**，不受加载顺序污染。`knownNames`（pre-restriction 名字宇宙）单独存在，是因为 toolOrder 可能列出「在某个 scope 被 restriction 隐藏、但在别的 scope 可见」的工具名——**未知名 fail，已知但被藏的名允许 absent**。

## 10. `interpolate` —— 严格 `{{var}}` 插值（render 阶段）

```ts
function interpolate(input, variables, kind): string {
  const text = input.text
  let result = '', last = 0
  for (let open = text.indexOf('{{'); open >= 0; open = text.indexOf('{{', last)) {
    const group = GROUP_AT.exec(text.slice(open))   // /^\{\{([^{}]*)\}\}/
    if (group === null) {
      if (text.indexOf('}}', open + 2) >= 0) throw malformed   // 后面有 }} 但当前不闭合 → 畸形
      result += text.slice(last, open + 2); last = open + 2; continue   // 孤立 {{ 无后续 }} → 字面量
    }
    const name = group[0].slice(2, -2)
    if (!VARIABLE_NAME.test(name)) throw malformed name           // 含 {{}} 空名也走这
    if (!Object.hasOwn(variables, name)) throw unknown            // 原型安全：{{constructor}} 是 unknown
    const value = variables[name]
    if (value === undefined) throw no-value                        // 注册了但本 assembly 无值
    result += text.slice(last, open) + value
    last = open + group[0].length                                  // 不重扫替换值
  }
  return result + text.slice(last)
}
```

**五个严格性**（fail-loud beats shipping malformed prompt）：
1. 孤立 `{{` 无任何后续 `}}` → **字面量 prose**（允许 `{` 当普通字符）。
2. `{{` 后不闭合但更远处有 `}}` → **throw 畸形**（如 `{{{model}}}`——第一个 `{{` 匹配到 `{{{`，`[^{}]*` 里撞 `{` 失败，而后面有 `}}`，判畸形）。
3. 空名 `{{}}` → 走畸形路径。
4. **`Object.hasOwn`** 而非 `name in variables` → `{{constructor}}`、`{{toString}}` 这类原型链名是 unknown（不会从 Object.prototype 漏）。
5. 替换值**不重扫**（`last = open + group[0].length` 跳过整个 `{{...}}`）——替换值里的 `{{` 不会再被当变量。

## 11. 四个 render 函数 + `StepPrompt` 单一 facade

- **`renderPrompt`** = `sections.map(interpolate).filter(non-empty).join('\n\n')`——插值、丢空、空行连接。
- **`renderContextSections`** = 每个 context 插值成 `{name, text}`，丢空。
- **`joinContextSections`** = `Current runtime context. This snapshot supersedes earlier runtime-context snapshots.\n\n` + 各段空行连接（空 → `''`）。
- **`renderStepPrompt(assembly)`** = `{ system, runtimeContextText, runtimeContextSections, tools }`——**context 只插值一次**（`runtimeContextSections` 先算，`joinContextSections` 用它 join），保证「joined text」和「named sections」一致，agent-loop 不用重复插值两遍。

**`StepPrompt` 是 agent-loop 消费的唯一 facade**（`assembleForStep(context) = renderStepPrompt(await assemble(context))`）——loop 不分别调 `renderPrompt`/`renderContextSections`/`joinContextSections`，避免三处不一致。

## 12. `PERSONA_SECTION` —— 「遮蔽槽」替换技巧

```ts
export const PERSONA_SECTION = 'deployment:persona'
export const PERSONA_ORDER = 0
```

构造函数里注册：
- `harness:identity`，order `-100`，text `You are an AI agent powered by DeepSeek Harness.`（固定 opener，`includeHarnessIdentity: false` 可关）
- `PERSONA_SECTION`，order `0`，text `config.persona ?? ''`（deployment 全局 persona 默认）

**为什么导出 `PERSONA_SECTION` 常量**：一个 composition（agent preset）要在**自己的 scope** 里注册**同名 section** 来遮蔽全局默认。**两边用同一个名字**，正是「替换而非重复」的机制——如果不共享名字，preset 的 persona 会和 deployment persona 拼成两段。注释明说：「both sides naming the same section is what makes the replacement work rather than duplicate.」

**order band 约定**：`-100` harness identity、`0` deployment persona、`100–199` tool guidance、其它负数排在 persona 前。band 是**离散约定**（避免同 order 靠注册顺序 tie-break——那是 plugin-load artifact）。

## 13. 两个 invariant companion

**scope-invariant**（`scope/src/invariant.ts` + generated）：
- 挂在 `internal/dispatch`，查每次派发：`scopedSubjectResolverFor(eventName)` 从 generated 表查「这个事件是 scope-filtered 的吗？routing subject 在 args 哪个字段？」
- **carrier 存在性**：scope-filtered 事件没 carrier → fail（提示「用 `agentEvents(ctx, agent)`」）。
- **carrier ≡ subject**：carrier key ≠ args 声明的 subject → fail（carrier key 和事件 subject 必须是同一对象）。

generated 表里的一个微妙例子：`'system-prompt/assemble': args => args[1]['scope']`——routing subject 是**第二个参数**（context）里的 `scope` 字段，不是第一个参数（assembly）。而 agent 系列事件是 `args[0]['agent']`。`'session/created'` 等是 `null`（presence-only，payload 不暴露 routing key）。**这张表是生成的**，因为手写会漂移（事件声明改了，resolver 没跟）。

**system-prompt-invariant**（`invariant.ts`）：
- 挂在 `system-prompt/assemble`（`{global: true, prepend: true}`），对 waterfall 的 **authoritative 结果** 做 `validateAssembly`：
  - section/context 名非空 + 唯一
  - tool 名非空
  - variable 名匹配 `/^[a-z][a-z0-9_]*$/` + value 是 string 或 undefined

**两个 invariant 各守一层**：scope 的守「派发路由正确」（carrier 对不对），system-prompt 的守「组装结果形状正确」（waterfall 产出的 assembly 合不合法）。

---

## 14. 跨层洞察

1. **scope 是一个关系、两个方向，且 `scopeOf(ctx)` 同时决定可见性和 ownership**——这是全包最深的抽象：注册时从 context 读 tag（决定挂哪层），effect 从同一 context 归 fiber（决定随谁销毁）。**不可能出现「在 A scope 可见、随 B scope 销毁」的分裂**。这是「scoped 注册」的正确性根，也是为什么 `ScopedLayers.effect` 要一肩挑两事。

2. **system-prompt 的「组装」是两层：`assemble`（resolve 成 string，未插值）→ `render`（严格插值）**。中间隔着一个 `system-prompt/assemble` waterfall。变量插值是**延迟的、严格的、fail-loud 的**——resolve 阶段不碰 `{{}}`，render 阶段才逐个校验（unknown/undefined/畸形全 throw）。这让「组装」可协作（waterfall 在插值前改 sections/tools/variables），而「渲染」确定性（纯函数 + 严格校验）。

3. **`complete` section 和 `suppressRuntimeContext` 是「事后强制」**——waterfall 是权威（authoritative），但这两条约束在 waterfall **之后** 再压一遍。区别在于：`complete` 是「替换 sections 为单一 snapshot」，「suppress」是「清空 contexts」。它们不改变 waterfall 的协作性质（tools/contexts/variables 仍照常解析），只在最终结果上盖一个硬约束。

4. **`order` 是离散 band 约定 + 显式 `toolOrder` 列表的双轨**：section 顺序靠 `order`（band 约定，同 order tie-break 是 plugin-load artifact，靠约定规避）；tool 顺序靠 `toolOrder`（显式列表 + rest entry，canonical 化对抗 registration order）。**两条轨都是「把 plugin-load artifact 从确定性里挤出去」**。

5. **`NamedEntries`/`AnonymousEntries` 的 drained-generation 边界是「迭代正确性」的隐性保证**——表清空即换新 Map，旧迭代器不再追上新插入。这类「看起来是性能优化、实际是正确性边界」的设计，和 session-log 的「append-only 让增量缓存免费」是同一类：**便宜的操作顺手换来强保证**。

6. **scope 是 spine 之外、但被 spine 多处共用的横切原语**——它不在 `session ─ system-prompt ─ tools ─ agent ─ agent-loop ─ llm` 这条线上，但 agent dispatch（`scopeTarget(agent, agent)`）、agent-loop 的 scope 创建、system-prompt 的 `ScopedLayers`、subagent 的 scope 嵌套（preset 是 standing parent scope）全建立在它上。**这就是为什么必须先讲 scope 才能讲清 system-prompt**——system-prompt 的「scoped shadow」语义 100% 是 scope 的 `ScopedLayers.merge`。

7. **`RuntimeContextProjection`（agent-loop）是 system-prompt 的「消费下游」**——agent-loop 的 `runtime-context.ts` 用 `source.plugin === '@deepseek-ai/dsh-system-prompt'` 识别「我拥有哪些 user/message」，把 `assembleForStep` 产出的 `runtimeContextSections` 落成 durable `user/message` 快照。system-prompt 组装（内存、每步）+ runtime-context 落盘（durable、变化时才 append）是「模型可见动态上下文」的两半：**组装是纯函数、落盘是增量投影**。

---

## 源文件索引

| 概念 | 文件 |
|---|---|
| createScope / scopeOf / ScopeKey / scopeParents / bindScopeParent / rebind | `packages/core/scope/src/index.ts` |
| scopeTarget / carrierKeys / isScopeCarrier / carrierKeyOf | `packages/core/scope/src/index.ts` |
| ScopedLayers（peek/chainLayers/merge/effect） | `packages/core/scope/src/store.ts` |
| NamedEntries / AnonymousEntries（drained-generation） | `packages/core/scope/src/store.ts` |
| scope 派发不变量（carrier 存在性 + subject ≡ carrier key） | `packages/core/scope/src/invariant.ts` |
| 事件→routing-subject resolver 映射（generated） | `packages/core/scope/src/scoped-events.generated.ts` |
| SystemPrompt 服务 + assemble 时序 + render/interpolate | `packages/core/system-prompt/src/index.ts` |
| system-prompt 组装结果不变量 | `packages/core/system-prompt/src/invariant.ts` |
| PromptLayer 五表 + duplicate 诊断 | `packages/core/system-prompt/src/index.ts`（`PromptLayer` class） |

---

> system-prompt + scope 挖穿。这是「模型每步看到的世界观」的组装工厂：`dsh-scope` 提供「scoped 注册」的地基（一个关系两个方向 + context 决定可见性与 ownership），`dsh-system-prompt` 在它上面拼出 sections/contexts/tools/variables 四类贡献，`assemble` 用 `ScopedLayers.merge` 物化 effective 表、跑 `system-prompt/assemble` waterfall、事后压 `complete`/`suppress` 两条硬约束，`render` 阶段严格插值产出 `StepPrompt`。
