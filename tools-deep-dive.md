# tools 深潜：`ctx.tools` 的 guarded pipeline

> `@deepseek-ai/dsh-tools` —— 1 包 10 文件。工具注册表 + 模型呈现模式（native/code/both）+ pre/guard/around/post/result 执行流水线。
>
> 这是 spine 的「推理-行动」落点里「行动」的一半：agent-loop 把模型吐出的 tool-calls 交给 `ctx.tools.execute()`，这里负责把它变成一次受控的、可审计的、可重建的副作用。地图里那句判断——`ctx.tools` 是 **core**（工具注册表 + guarded pipeline），tool-fs/tool-bash 是它的 consumer，工具本身不走「三角色」——本篇把这句话拆开。

---

## 〇、包地图：10 个文件按「声明 → 校验 → 执行 → 呈现 → 代码模式」排

| 文件 | 行数 | 角色 | 一句话 |
|---|---|---|---|
| `index.ts` | 1947 | **本体** | `ToolRuntime`：注册表（register/restrict/guard/presentAs）+ 三阶段 scheduler + 事件词汇 + 结果归一化 |
| `schema.ts` | ~1100 | 参数 DSL | `defineTool` + `ValueSchemaSpec` + `InferValue`/`InferArgs` 类型推断 + `validateArgs` |
| `json-schema.ts` | 657 | 输出契约 | enforced JSON Schema 子集 + stack-safe 校验（schema walk + value walk） |
| `presentation.ts` | 390 | 呈现词汇 | `ToolCallView`/`ToolResultView` 的 `card`-tagged render-intent union |
| `code-mode.ts` | 674 | 代码模式 | `run_code` transport + 每 run 调度器（driver lane）+ SDK binding |
| `ts-types.ts` | 294 | SDK 渲染 | JSON Schema → TypeScript `declare const tools` |
| `py-types.ts` | 819 | SDK 渲染 | JSON Schema → Python `Protocol` + `TypedDict` |
| `types.ts` | ~60 | 事件类型 | `tool/code-dispatch-start`/`tool/code-dispatch` 两个 log-only SessionEvent |
| `testing.ts` | ~40 | 测试夹具 | `defineContentToolFixture` |
| `invariant.ts` | ~130 | 不变量 | 单调 pipeline 阶段 + code-dispatch enclosure |

依赖方向：`index.ts` 是唯一从 Cordis 挂载的 Service；`schema.ts`/`json-schema.ts` 是纯函数库（`index.ts` 和 `code-mode.ts` 都吃它们）；`code-mode.ts` 反向 `import` `index.ts` 的 `TOOL_RUNTIME_SCHEDULER`（循环 import，靠 type-only + 符号常量打破）；`ts-types.ts`/`py-types.ts` 是纯投影，被 `index.ts` 的 `SDK_RENDERERS` 表按 `codeRuntime.language` 查找。

---

## 一、注册表：一个 `ScopedLayers`，四个贡献表，一次 `view()` 遍历

### 1.1 `ToolLayer` —— ScopeLayer 的实例

```ts
class ToolLayer implements ScopeLayer {
  readonly tools: NamedEntries<ToolDefinition>          // 命名工具，重复名抛错
  readonly restrictions = new AnonymousEntries<CompiledToolRestriction>()  // allow/deny 掩码
  readonly guards = new AnonymousEntries<ToolGuard>()    // 单调 guard
  mode: ToolPresentationMode | undefined                 // 单 cell，非 entry table
}
```

四个贡献里三个用 entry table（可叠加），**mode 用单 cell**——理由写在注释里：「which form does the model see」是事实，两个答案（native + code）是矛盾不是 merge，所以遮蔽而非聚合。

`ToolRuntime` 持有 `layers = new ScopedLayers(scope => new ToolLayer(scope), () => this.ctx.emit('tools/change'))`。第二个参数是「层变化时」回调——这就是 `tools/change` 事件（emit，**不过 scope filter**：全局变化关心每个 agent 的下一次 assembly，所以 scoped listener 也要收到所有变化，见 §7 事件词汇）。

### 1.2 四个注册方法，四种「写」的语义

| 方法 | 写进哪张表 | 作用域约束 | fail 条件 |
|---|---|---|---|
| `register(def)` | `tools`（NamedEntries.insert） | 全局或 `agent.ctx` | output 契约缺失 / schema 不支持 / `timeoutMs` 非法 / 名字是 `run_code` |
| `restrict(filter)` | `restrictions`（append） | **仅 scoped** | 空 filter / 名字 `run_code` / 未知全局名 / 全局 context |
| `guard(fn)` | `guards`（append，`notify:false`） | 全局或 scoped | 无（返回 disposer） |
| `presentAs(mode)` | `mode`（单 cell） | **仅 scoped**，一 scope 一声明 | 已有 mode / 全局 context |

`register` 的 output 契约校验是**结构性**的（`output.render` 必须是 function、`presentationMeta` 若有必须是 function），`assertSupportedJsonSchema(output.schema)` 是**语义**的（见 §4）。`run_code` 名字无条件保留——因为「任何 agent 都可能给自己选 code mode」，一个在 deployment default 下空闲的名字，会在 preset 挂载的瞬间变成碰撞。

`restrict` 里的一个刻意语义（`view()` 的实现注释专门讲它）：**限制过滤的是 scope 继承到的面（global + 祖先层），绝不过滤它自己的层**。这个豁免是「per-child capability filter」必须保住的：delegation runtime 把 child 的 reporting/structured-output 工具注册进 child 自己的层，一个命名 child 可用能力的 filter 不能把「child 用它来回答的机制」剥掉。注释还记录了一次真实的教训：曾把豁免集读成「global 层」而非「not mine」——那只在「所有 model-facing 工具都在 host composition」时成立；preset 把它们挪到 agent 面之后，它们成了祖先贡献，child 的 filter 就静默地不再约束任何东西了。

### 1.3 `view(scope)` —— 一次遍历导出四个事实

```ts
interface ToolView {
  visible: ReadonlyMap<string, ToolDefinition>   // 限制后可见的
  knownNames: ReadonlySet<string>                // 限制前的 capability 名（prompt-order 校验用）
  restrictableNames: ReadonlySet<string>         // 当前可被 restrict 命名的全局名
}
```

导出顺序是关键：

1. `chainLayers(scope)` —— 祖先链，最远祖先在前，自己最后。
2. `peek(scope)` —— **chain-blind**，这是 scope **拥有**而非继承的唯一一层（`own`）。
3. `inherited` map = global tools 打底，链上每层（跳过 own）同名**遮蔽**。
4. 对 `inherited` 每个名字：进 `knownNames` + `restrictableNames`，然后 **`layers.every(layer => layer.admits(name))`** —— 链上任何一层的 restriction 都能 mask 掉它（限制相交）。
5. own 层的注册**最后**写入，遮蔽 inherited 且**绕过上一步的 filter**。
6. 若 `modeFor(scope) !== 'native'`，`visible.set(RUN_CODE_NAME, requireCodeTransport())` —— 传输工具解析在能力过滤**之外**（限制不能去掉它），且 per scope（一个 native agent 不该因为「进程里别的 agent 用 code」就在自己的 dispatch 表里找到 `run_code`）。

`modeFor(scope)` 走 `chainLayers` 倒序找最近的 `mode`，否则 `defaultMode`。`collapses(name, scope, nested)` = `!nested && modeFor(scope)==='code' && name !== RUN_CODE_NAME`——**用 `modeFor` 而非 `defaultMode`** 是安全相关的一行：一个 native deployment 下被 agent preset 给了 `code` 的 agent，如果读 deployment default 就会「宣布一个 surface、执行另一个 surface」，正是这个 collapse 要堵的 bypass。

`resolveExecution(name, scope, nested)` = `get` 之后再过 `collapses`——被 collapse 的调用 `undefined`，走 executor 的 `UNKNOWN_TOOL` 路径，和「真的没注册」表面一致。

---

## 二、一个 value，三个投影：结果归一化的哲学

这是整个 tools 包最核心的一条线，地图里那句「session 账本哲学在 tool 层的镜像」。

**`execute(args, exec)` 返回 canonical `value`（lossless JSON）**，然后：

```
value (execution-local，不入 durable)
 ├─ render(args, value)        → content   → model-facing（入 durable tool/result）
 └─ presentationMeta(args, value) → meta   → UI 呈现（入 durable tool/result）
```

`ToolExecutionSuccess` 的字段故意这么分：`value` 注释「deliberately omitted from durable events」；`ToolExecutionFailure` 用 `value?: never` 类型禁止失败携带成功值。

### 2.1 `createSuccessResult` —— 成功值的五步

1. `snapshotToolValue(tool.name, candidate)` —— 把 body 返回值快照成 lossless JSON（`snapshotJsonValue` 返回 `undefined` 就抛 `ToolOutputError`）。
2. `validateJsonSchemaValue(tool.output.schema, detached, 'value')` —— 过输出契约（§4）。violations 非空抛 `ToolOutputError`。
3. `deepFreeze(detached)` —— canonical value 冻结。
4. `tool.output.render(exec.arguments, value)` —— 投影成 content，再 `snapshotProjection`（必须是 lossless JSON）。
5. 若 `exec.parent === undefined && presentationMeta` 存在 → `presentationMeta` 投影成 `meta`。**只有 top-level 调用才投影 meta**——嵌套 sub-dispatch 的 meta 不给（`CodeDispatchLog` 的注释说「the outer curated result」才是进历史的）。
6. `concludesTurn` 从 `concludingExecutions` WeakSet 读。

### 2.2 `normalizeDispatchResult` —— around-wrapper 的结果也要过契约

`tools/execute` wrapper 可以自己 return 一个 `ToolExecutionResult`（timeout/retry/metrics 场景）。它先查 `canonicalResults.get(result) === exec.token`——**已经是本 dispatch 的 canonical 结果就直接 pass**；否则失败结果原样归一，成功结果拿 `result.value` 再跑一遍 `createSuccessResult`（所以 wrapper 换的 value 同样被 schema 校验）。

### 2.3 `materializeFinalResult` —— 一次权威落地

成功时 `value` 单独 `deepFreeze({ ...detached, value })`——content/meta/additionalContexts 走 `materializePresentation`（`snapshotJsonValue` + `deepFreeze`），`value` 挂在外层。这样 `value` 保持 execution-local 的完整类型，而 durable 部分（content/meta）已经是 lossless JSON。

`markCanonical(exec, result)` 用 `canonicalResults` WeakMap 记录「这个 result 属于这个 exec.token」——这是 `normalizeDispatchResult` 识别「wrapper 原样 pass」的关键，也是防「同一个 result object 被多个 dispatch 当成 canonical」的 fence。

---

## 三、三阶段 scheduler + 单调 guard + 取消契约

### 3.1 `TOOL_RUNTIME_SCHEDULER` —— 符号 keyed 的 @internal 入口

```ts
export const TOOL_RUNTIME_SCHEDULER: unique symbol = Symbol('@deepseek-ai/dsh-tools.scheduler')

readonly [TOOL_RUNTIME_SCHEDULER]: ToolRuntimeScheduler = {
  prepare: exec => this.prepareScheduledExecution(exec),
  dispatch: exec => this.dispatchScheduledExecution(exec),
  finalize: (exec, result) => this.finalizeScheduledExecution(exec, result),
  finish: (exec, result) => this.finishScheduledExecution(exec, result),
}
```

这就是地图里说的「scheduler 已拆三段」。它不在 named service API 里（`@internal`），唯一的消费者是 agent-loop 的 parallel scheduler 和 `code-mode.ts` 的 per-run scheduler。四个方法映射到两个返回值类型：

```
ScheduledToolPreparation:
  { kind:'dispatch'; exec }                    // 继续执行
  { kind:'post-result'; exec; result }         // 还需 post-execute
  { kind:'final-result'; exec; result }        // 已匹配 execute 失败语义，跳过 post-execute

ScheduledToolDispatch:
  { kind:'post-result'; result }
  { kind:'final-result'; result }
```

「post-result 还要 post-execute，final-result 已经落地」是这条线的核心区分：**pipeline 内失败（unknown-tool 之前的 deny、argument materialization 失败）是 final-result，body 之后的失败仍要过 post-execute**。这保证 post-execute 的语义是「一次 dispatch 之后」，而不是「一次成功之后」。

### 3.2 完整生命周期（8 段折叠进 3 阶段）

`execute()` = `prepareExecution(input, prepared => completeScheduledExecution(prepared))`。逐段：

**① `createExecution`**（准入前）：
- mint `token = createExecutionToken()`（`Symbol('dsh.tool.execution')`，identity 即 value）。
- `rootCallId = exec.rootCallId ?? callId`。
- **先捕获 `finalizeContent` 再 materialize arguments**——因为 `finalizeContent` 契约是「call 开始时快照 callback」，而一个 arguments getter 可能在 `snapshotJsonValue` 时替换/清掉已注册的 callback。
- `snapshotJsonValue(exec.arguments)` → 非 lossless 就抛 → `deepFreeze` 成 `execution.arguments`。
- **collapse denial 在 policy pipeline 之前**：`collapsed` 的调用直接 `final-result`，pre-execute/approval/guard **永远看不到**一个「只会失败」的调用。`ToolNotFoundError` 带 `reachableFrom`——名字可见、只是被 code collapse 拒绝时，错误里告诉模型「从 run_code program 里调」而非裸 `unknown tool`。
- 只有「collapsed 且非 aborted」才丢弃 finalizer；aborted 的 collapsed 调用保留 finalizer（取消契约要求 aborted result 也走 finalizer）。

**② `prepareExecution`**（准入）：
```
callerCancelled? → final-result (ABORTED_BEFORE_DISPATCH)
tools/pre-execute waterfall (carrier = scopeTarget(this, exec.agent))
  gate.kind === 'ask' → serviceAsk(exec, gate)
denialReason = decision allow ? guardReason(exec) : decision.reason
  denialReason → post-result (isError, 内容 "Error: <reason>")
callerCancelled? → post-result (ABORTED_BEFORE_DISPATCH)
→ dispatch
```

**③ `dispatchScheduledExecution`**（执行）：
```
tools/execute waterfall → dispatchToolBody
normalizeDispatchResult
attach deferredContexts（body defer 的 context 拼到 additionalContexts 前）
callerCancelled && !isError → cancellationResult（ABORTED / BEFORE_DISPATCH 二选一）
```

**④ `dispatchToolBody`**（body 本体）：
```
fuseToolSignals(callerSignal, wrapperSignal)   // 把 wrapper 换的 signal 与 caller 融合
isAborted(signal)? → ABORTED_BEFORE_DISPATCH
resolveExecution → tool 不存在抛 ToolNotFoundError
state.bodyInvoked = true
returned = await tool.execute(args, exec)
result = createSuccessResult
isAborted(signal)? → toolAbortedResult(result) : result   // 取消不 abandon body
finally: dispose() + 还原 wrapperSignal
```

**⑤ `finalizeScheduledExecution`**：`postExecute` → `finish`（callerCancelled 且非 error → cancellationResult）。

**⑥ `finishScheduledExecution`**（落地，双 materialize）：
```
materializeFinalResult(result)          // 第一次；失败 catch → toolErrorResult 再 materialize
applyFinalContent(exec, materialized)   // definition-owned 的最后一公里
materializeFinalResult(最终)            // 第二次
notifyResult(exec, finalResult)         // Object.freeze(exec) + emit tools/result
```

`notifyResult` 里 `Object.freeze(exec)` 先于 observers——**live 执行对象先冻死，再给 observers 只读的 WeakMap-keyable 视图**；listener 失败被 `reportFailure` 包含（sync throw 和 async rejection 都 catch）。

### 3.3 单调 guard —— 只能 deny，不能 force-allow

`ToolGuard = (execution) => string | undefined`。注释明确「guards have no allow result, so listener ordering cannot turn a denial back into permission」——这是和 `tools/pre-execute`（extensible waterfall）的关键区别：waterfall 里一个 listener 的 `next()` 可以换 allow/deny，而 guard 是**单调**的，任何 guard 返回 reason 就 deny，没有任何 guard 能救回一个被 deny 的调用。

`guardReason(exec)` 先 global 层，再 `chainLayers(exec.agent)` 链，最远祖先优先——第一个 reason 短路。

### 3.4 取消契约 —— 两个 code，一个「永不 abandon body」

```
TOOL_ABORTED                  = 'ABORTED'                  // body 已 invoke
TOOL_ABORTED_BEFORE_DISPATCH  = 'ABORTED_BEFORE_DISPATCH'  // body 未 invoke
```

`ToolCancellationState = { callerSignal, bodyInvoked }`，存 `cancellationStates` WeakMap，**在 wrapper-mutable execution 对象之外**——wrapper 能换 `exec.signal`，但不能碰到 caller signal 的原始记录。

`fuseToolSignals(caller, wrapper)`：单个 `AbortController`，**不嵌套 `AbortSignal.any`**；两边各挂一个 `{ once:true }` 的 abort listener，`dispose()` 移除，`controller.abort(reason)` 传播原 reason。这样 wrapper 换 signal 不能「detach caller 取消」——registry 在 body 前**把原始 caller signal 融回去**。

`dispatchToolBody` 的注释是这条契约的灵魂：**「Cancellation never abandons the body: a started promise reaches quiescence before its outcome becomes ABORTED」**。已经 start 的 body 让它跑完（`await tool.execute` 之后才看 `isAborted(signal)`），只是把结果替换成 `ABORTED`。`isAborted` 是「跨 await 读 live abort state」的包装，注释提醒不能当同步不可变。

---

## 四、json-schema.ts：enforced 子集 + 两个 stack-safe walk

这是「输出契约」的地基。shared by tool outputs / generated Code Mode types / subagents / workflows。

### 4.1 子集边界

`JsonSchemaNode` 只接受：`type`（单 type 字符串，**不支持 type array**）、`oneOf`（≥2 分支，且**禁止与 properties/required/additionalProperties/items/enum/const 并存**）、`properties`/`required`/`additionalProperties`（仅 object）、`items`（仅 array）、`enum`/`const`（仅 scalar）、annotation `description`/`title`/`default`/`examples`（不参与校验，但必须 lossless JSON）。

**不支持的 keyword 拒绝而非静默接受**——`CONSTRAINT_KEYWORDS` / `ANNOTATION_KEYWORDS` 两个 Set 之外的任何 key 都 push violation「not a supported keyword」。

### 4.2 realm-agnostic 的「plain JSON」判定

`isPlainJsonRecord` / `isPlainJsonArray` 用 `hasIntrinsicConstructor`（`Object.getOwnPropertyDescriptor(prototype, 'constructor')` + `constructor.name` + `Function.prototype.toString === 'function Object() { [native code] }'`）识别「本 realm 的 intrinsic 原型」——为的是跨 realm（worker/sandbox）的 plain JSON 值也能被正确判定，而不被 `instanceof` 的 realm 边界骗过去。`isPlainJsonArray` 还要求 dense（`Object.hasOwn(value, index)` 每个槽）+ 无额外 key（`Reflect.ownKeys(value).length === value.length + 1`，+1 是 `length` 本身）。

### 4.3 两个 stack-safe walk

**`checkSchemaNode`（schema 校验）**：`SchemaWalkTask` 显式任务栈（`enter`/`leave`/`one-of-tail`/`object-tail`），`seen` Set 检测 circular。`leave` 任务在子树访问完后 `seen.delete`——这是「DAG 允许、环拒绝」的实现：同一 schema node 可以被多引用（如两个 property 指向同一个子 schema），但自己不能套自己。所有 violation 收集（不 stop at first）——`JsonSchemaError.violations` 列全量，作者一次能改全。

**`checkValue`（value 校验）**：`ValueFrame` 显式调用帧（`phase: 'start'|'children'`、`kind?: 'oneOf'|'object'|'array'`、`children`/`childIndex`/`violations`/`tailViolations`/`matches`）。关键机制：

- **oneOf 的 exact-one**：子帧 `result.length===0` 才 `matches++`，收尾 `matches===1 ? [] : [must match exactly one]`。
- **`catches` 标志**：`frame.catches = !(nodeType !== undefined && !(SCHEMA_TYPES).includes(nodeType))`——只有「type 是合法类型」的帧才 catch。这是异常包含边界：一个 getter/proxy 抛异常时，`catch` 块 `while (failed !== undefined && !failed.catches) failed = frames.pop()` 往上弹到最近一个「会 catch 的帧」，`receive(losslessValueViolation(failed.path))`。**hostile value 无法让整个校验崩溃**。
- object 的 `additionalProperties:false` 检查是 `tailViolations`（子属性访问完后追加）；`required` 用 `!Object.hasOwn(frame.value, key) || frame.value[key] === undefined` 双重判断。

`validateJsonSchemaValue` 是 total 的——对任意值返回 path-qualified violations，空 = valid。

---

## 五、schema.ts：defineTool 的参数 DSL 与类型推断

（schema.ts 在前一 session 已深读，这里补上它和 index.ts 的咬合点。）

`defineTool` 编译 `parameters`（`ParameterSchemaSpec`，隐式 open object 根，每属性 `required: true`）和 `output`（`ValueSchemaSpec`）。**关键偏差**：`ParameterSchemaSpec` 的根是**隐式 open object**（不像 `output` 要显式 `{type:'object'}`），所以工具参数天然是「一个 args 对象」。`runSchemaCompiler` 是 stack-safe 迭代编译（`seen` Set 防 circular，`assignCompiledNode` 用 `Object.defineProperty` 避免 `__proto__` 语义）。

`InferValue`/`InferArgs` 类型推断**bounded 16 container levels** → 到 `JsonValue` 封顶——防止递归类型把 TS 编译器拖死。这个 16 和 py-types 的 `MAX_LIST_NESTING=180` 是同一类「边界保护」在不同层的表达（一个是编译期类型深度，一个是运行时 tokenizer 括号深度）。

`defineTool` 生成的 `execute` **先 `validateArgs` 再调 `userExecute`**——`ToolArgsError`（code `INVALID_ARGS`，`violations` 数组）。`presentCall`/`presentResult` 则**soft-validate**——mismatch 就 fallback `undefined`（generic 呈现），因为呈现是 best-effort，不该因为 presenter 写错就炸掉整个调用。

---

## 六、presentation.ts：render-intent 词汇

provider-neutral 的「这个调用在 UI 里长什么样」，分两个状态：

- **pending**（`presentCall`）：`ToolCallView = GenericCallView | TerminalCallView | DiffCallView`（`card` 判别）。
- **completed**（`presentResult`）：`ToolResultView = GenericResultView | TerminalResultView | DiffResultView | SearchResultView | ReadResultView | WebResultView`。

要点：

1. **`card` 是判别 tag**，UI 桥 switch 它，不用特判工具名。`kind`（`ToolCallKind`）是 icon/treatment 分类，和 `card` 是正交的两轴。
2. **search 用 `shape` 而非 `kind` 判别**（`matches` vs `paths`）——注释明确：`shape` 刻意避开 `ToolCallKind` 的 `kind`，防止和 icon-picking bridge 读 call view 的 `kind` 撞车。
3. **web 用 `kind` 判别**（`search`/`fetch`），注释说这个 `kind` 是 union 自己的判别，**不是** `ToolCallKind`——两个值刻意 match pending 的 `ToolCallKind`（`'search'`/`'fetch'`）让 call 和 result 读成一个 category，但新增 arm 是 union edit + consumer branch，不是任意 `ToolCallKind`。
4. **纯函数、可 replay**（注释反复强调）：UI 可能 live streaming 和 session-log replay 都调它，所以只能依赖 `args`（+ result）。`ReadResultView`/`WebSearchResultView` 的 `WebSource` 都是「render text 无法 lossless 承载」的结构，所以经 `presentationMeta` 投影（存进 session log）再被 `presentResult` 读回。
5. `WebSource` 是 `dsh-web` 的 `WebSearchSource` 的忠实投影——注释标注「Service Definition type 是权威，core 不能依赖 web SD，所以两边分开声明且**必须一起演化**」。

---

## 七、code-mode.ts：`run_code` transport 与每 run 调度器

这是 tools 包最复杂的单文件。`run_code` 是 Code Mode 的**唯一模型可直呼的工具**；程序内通过 SDK binding 调用其余工具，走嵌套 execution。

### 7.1 语言风味与 schema 的延迟解析

`RUN_CODE_FLAVORS`（`Record<string, RunCodeFlavor>`）+ `SDK_RENDERERS`（`Record<CodeSdkLanguage, ...>`）两张表都用 `satisfies Record<CodeSdkLanguage, ...>` 互相钉死——加一种后端语言是三处并行 edit（`CodeSdkLanguage` 成员 + flavor 表 + renderer 表），漏一处 typecheck 失败。但 prose（README 里命名值的文本）是任何 check 都够不着的——注释把「够不着 prose」列为已知边界。

`createRunCodeTool` 的 `description`/`parameters` 用 `Object.defineProperty` 装成 **getter**，在 `schemaOf` destructure 时**惰性**解析 runtime 的 language——因为 definition 在 registration 时 mint，runtime 当时可能还没挂。`resolveFlavor(peekRuntime)`：无 runtime → `TYPESCRIPT_FLAVOR`（只有 doc-catalog harvest 走这条，不喂模型）；有 runtime 但 language 无 flavor → fail loud（own-property 读，防 `toString`/`constructor` 解析到 Object.prototype 成员）。

### 7.2 执行：`runController` + driver lane + SDK binding

**run 级 abort**：`runController` 跟随 outer signal 进入（`exec.signal` abort → `runController.abort(reason)`），并在 run 以**任何**原因 settle 时 fire——让 in-flight sub-dispatch 被 abort（executor kill on signal）而非 orphan，queued-unstarted 被 abandon。

**binding(name)**：SDK 里 `tools.name(args)` 调到这里。
1. `runOver()` 检查（run 结束 → 抛 `run_code run is over`）。
2. `jsonNormalizeArgs` —— **双重快照**：`snapshotJsonValue` 出 `dispatched`，再 snapshot 出 `logged`。两个是 byte-identical JSON 但**不同对象**——「一个 tool mutating its args 不能让 log record 和它实际收到的 desync」。
3. `subCallId = CallId(\`${exec.callId}:code:${n}\`)`，`parent = exec.token`。
4. 走 `registry[TOOL_RUNTIME_SCHEDULER]` 的 staged interface（`prepare`/`dispatch`/`finalize`/`finish`）。
5. **settle 时先 `resolve` 程序的值**（`isError ? {message} : {value}`），**再** side work：`shapeDispatchLog`（`tools/code-dispatch-log` waterfall，可能换成 spill 的 preview+locator）+ `agent.session.append('tool/code-dispatch', ...)`。side work 进 `logWork` Set，由 run 收尾 drain——**listener/append 永不延迟 binding 或占 dispatch slot**。

**`functions` namespace**：`Object.create(null)` + `Object.defineProperty(..., enumerable:true)`——一个注册名叫 `__proto__` 的工具必须是普通 own key（plain-object assignment 会撞 prototype setter 静默丢 binding）。枚举 `registry.schemas(exec.agent)`（**calling agent 的可见集**，scoped 加入、restricted global 消失），跳过 `run_code` 自己。

**driver lane（`drive`）**：单有序 lane，`PendingDispatch` 接口五段（`start`/`classify`/`abandon`/`commit`/`flight`/`settled`/`mode`）。每 pass：
1. commit head-of-line 已 settled 的 dispatch（`commit()` 跑 post-execute + context deferral + settle event，**submission 顺序**）。
2. 否则 start 队首（若 slot 空闲）：`classify()` **重读** `executionMode`（registry mutation 会让 queued 调用翻成 exclusive，和 native scheduler 的 lazy reclassification 一致），capacity 判断（`!exclusiveActive && (mode==='exclusive' ? inFlight.size===0 : inFlight.size<maxParallel)`）。
3. 否则 `await signal`（wakeup promise，在检查状态**之前**创建，防 settle/submission 在检查与 await 之间丢失）。

**这正是 agent-loop native scheduler 的同构镜像**：有序阶段（dispatch-start append、prepare、finalize/finish、context deferral、settle append）全在**一条 driver lane**里，绝不互相 overlap；只有 around-dispatch/body 阶段并发。`commit()` 里 exclusive 的 barrier 覆盖 post-execute——「later starts wait for the exclusive call's full pipeline」。

`commit()` 结尾：`while (logWork.size > maxParallel) await Promise.race(logWork)` —— 对 settle-event append 的**背压**（每个 task 持有一个完整 result，pool cap 限制它们的数量，超出则 ordered lane 等待，防 pending I/O/memory 无界增长）。

### 7.3 结算与失败

`runtime.run({ program, bindings, signal })` 之后（finally 里 `runController.abort('run_code settled')` + `drainDispatches()` 关 turn）。`result.error` → `CodeRunFailedError`（code `CODE_RUN_FAILED`，text 带 failure kind + captured logs），registry pipeline 转成结构化 `isError`，模型可自我纠正。

`presentCall`：generic card，`title = args.description`（模型写的 summary 是 always-visible UI label，bash description 先例），`rawInput = args.code`（程序本体）。**故意无 `presentResult`**：generic fallback 保持 title + 读 durable content，不把大 raw result 复制进 host view payload。

---

## 八、ts-types.ts / py-types.ts：同一 store 的两个投影

`schemas()`（native function calling）和这两个模块（generated SDK）是**同一注册表 store 的两个投影**。ts-types 是「较简单」的那个，py-types 是「把 TS 版所有坑 × Python 语法怪癖」的那个。

### 8.1 共享骨架：stack-safe schema→type walk

两边都是 `assertSupportedJsonSchema` 整树校验一次，然后显式帧栈遍历，读字段不带 cast（trusted-after-validation）。ts-types 的 `renderSupportedSchema` 和 py-types 的 `renderType` 的 walk 骨架**刻意对称**（`jscpd:ignore` 标注了这段 parallel）。

`jsonSchemaToTs`/`jsonSchemaToPy` 都是 **catch → 降级**（`unknown` / `Any`）——hostile/malformed schema 不炸 prompt assembly。

### 8.2 ts-types：`declare const tools`

`renderToolsSdk` 产出 `SDK_INSTRUCTIONS` + 一个 fenced ts block：
- `ToolArgsMap` / `ToolOutputMap` 两个 interface，`ToolName = keyof ToolOutputMap`。
- `declare class ToolCallError extends Error { readonly name: "ToolCallError"; readonly toolName: ToolName }`。
- `declare const tools: { [K in ToolName]: (args) => Promise<ToolOutputMap[K]> }`。

工具名 **lexicographic 排序** → byte-identical across assemblies。`renderKey`：bare identifier 或 `JSON.stringify`（quoted，每个名字都 reachable，无 aliasing）。`docLines` 把 description 折叠成单行 JSDoc 并 escape `*/`。

### 8.3 py-types：命名 `TypedDict` + 标识符/转义三连坑

这是全包最「engineering-gym」的文件，每一个决策都是一段「CPython 会怎么拒绝我」的论证：

1. **`isBareIdentifier`**：`XID_Start XID_Continue*` + **NFKC 稳定**双条件。NFKC 是第二条件，因为 CPython 编译时 normalize 标识符而 JSON key 按原样比较——`ﬁeld`（NFKC→`field`）会被声明且可达为 `field`，SDK 会 advertise 一个 harness 从不接受的拼写。**版本 skew 是危险方向**：Node 22.23.1 报 Unicode 17.0，CPython 3.9.6 报 13.0.0，一个引擎表里新加但 CPython 表里没有的字符（Vithkuqi/Toto/Nag Mundari/Cyrillic TJE）会被裸发然后被 tokenizer 拒绝，整个 SDK block 崩掉。
2. **`RESERVED`**：Python hard keywords（`class`/`lambda`…）+ `__debug__`（CPython 编译期拒绝 assign）。**soft keywords（`match`/`case`/`type`/`_`）刻意缺席**——每个只在单一语法位置特殊，把 `match: str` 当字段是合法的，加进去只会把常见的 search/regex 工具字段无谓降级到 `dict[str, Any]`。
3. **`UNPRINTABLE`/`LONE_SURROGATE`**：Cc 控制字符（含 C1，Windows-1252 解码的 smart quotes/em dash）→ `\xNN`；unpaired surrogate → `\uNNNN`。CPython 拒绝 NUL 和 unpaired surrogate 出现在 source 任何位置（哪怕 docstring/comment），所以 `mode:'code'`（SDK 是唯一声明）下一个 schema description 里的字节就能让整个 block 不可 parse。
4. **`pyScalar`**：beyond-safe-range 整数走 `BigInt(value).toString()` 而非 `String`——`String(2**60)` 打印四舍五入的 `...847000` 而非精确 `...846976`，`BigInt` 是精确值（Python int 任意精度）。TS flavor 不需要这个（literal 被 JS parser 读回同一个 double）。
5. **`camelCase`**：NFKC-normalize，head 不合法加 `Tool` 前缀，Unicode 存活（`路径` → `路径`-based 类名）。**normalize 在 prefix 决策之后**——`Tool` + combining-mark head 会在 seam 处 compose（`Tooĺ`）。
6. **`MAX_CLASS_NAME_BASE=120` + `allocateClassName` collision counter**：child 类名从 parent 派生（`ParentChild`），不 cap 则单字段 object 链的每个名每层长一字段、总长 Θ(depth²)；per-base counter 让深链共享一个 capped base 时 allocation 摊销 O(1)。
7. **`MAX_LIST_NESTING=180`**：CPython tokenizer 拒绝 >200 同时 open bracket（`MAXLEVEL`），array 链更深就降级 `Any`。每 emission site 精确数了 open bracket 数（return annotation 181 / TypedDict field 181 / argument annotation 182 是最坏）。union length **故意不 cap**——长 `A|B|…` 链语法合法（只是 compile 时 C-recursion 在 5000 分支左右 RecursionError），而这是 prompt text 不编译，cap 掉反而丢了 pin 线性时间的深链测试。

`renderToolsSdkPy`：lexicographic 排序，`TypedDict` 类声明**先于** Protocol（嵌套类先于引用它的 parent），一个 `Tools(Protocol)`，每个可见工具一个 `async def name(self, args: XArgs) -> XOutput`。**exotic/reserved/underscore 名走 subscript comment**（`# tools["my-tool"](args) -> ...`）——三种 form 分三路 break（non-dunder `__token` name-mangle、dunder 在 `object`/`type` 上先解析、implicit special-method lookup 绕过 hook），一条规则盖全家族。`typing` import 行**只列实际用到的符号**（`TYPING_ORDER` 过滤 `state.typing`）。

---

## 九、事件词汇与不变量（types.ts / invariant.ts）

### 9.1 七个 registry 事件 + 两个 log-only session 事件

| 事件 | mode | scope filter | 语义 |
|---|---|---|---|
| `tools/pre-execute` | waterfall | agent-scoped | allow/deny/ask（`next()` = allow；无 approval 支持 → ask 变 deny） |
| `tools/execute` | waterfall | agent-scoped | around-dispatch（timeout/retry/metrics），只能换 `exec.signal` |
| `tools/post-execute` | waterfall | agent-scoped | accept/replace/enrich/block 归一化结果 |
| `tools/code-dispatch-log` | waterfall | agent-scoped | 换 `run_code` sub-dispatch 的 **durable log copy**（不是 model 看到的） |
| `tools/result` | emit | keyed by `exec.agent` | 冻结的 lossless-JSON 终局；listener 失败 contained |
| `tools/change` | emit | **unfiltered** | 注册/注销/scope 限制变化；故意不过 scope filter |
| `tool/code-dispatch-start` | log | — | SessionEvent（types.ts），`deriveMessages()` 忽略 |
| `tool/code-dispatch` | log | — | SessionEvent（types.ts），sub-dispatch settle 的 durable record |

`tools/change` 的 unfiltered 是刻意设计——一个 scoped listener 订阅这里要看到**每一次**变化（全局变化关心每个 agent 的下一次 assembly），所以不 scope-filter。`tools/result` 用 `scopeTarget(this, exec.agent)` 但标 emit、keyed by agent——冻结的终局快照，observers 拿不到 mutation/error channel。

### 9.2 invariant.ts：两条不变量

1. **单调 pipeline 阶段**：WeakMap `stages`（pre→execute→post），fail on repeat/skip。这和 §3.3 的 guard 单调是同一个「不能倒退」哲学在 registry 内部的表现。
2. **code-dispatch enclosure**：`dispatchRoots` WeakMap，rootCallId 一致性、parent 属于 root、`tool/code-dispatch-start` 必须在 open turn 内。`validateResult` 校验 exec/result/content 冻结、name/callId 非空。

---

## 十、横切洞察

### 10.1 「core 而非 seam」的完整论证

地图里那句判断在源码里落成三个事实：

1. `ToolRuntime` 是**单一实现**，没有 `ToolProvider` 接口，没有「换一个工具注册表」的 hook。可插拔的能力在 **seam 层**（`ctx.fs`/`ctx.shell`/`ctx.llm`/`ctx.codeRuntime`），工具是它们的 **consumer**——tool-fs 消费 `ctx.fs`，`run_code` transport 消费 `ctx.codeRuntime`。
2. 唯一「provider 化」的痕迹是 `requireCodeRuntime` 的 `ctx.get('codeRuntime')`——但这是**可选后端**（`ctx.codeRuntime` 可能不存在，`mode:'native'` 时根本不需要它），不是「工具 seam」的 provider。注释明确：**故意不 static `inject`**，因为 inject 会让 `ctx.tools`（及其背后每个 tool plugin）被「code runtime 必须存在」绑架。
3. `@internal` 的 `TOOL_RUNTIME_SCHEDULER` 是唯一的「能被外部编排」的入口，但标了「not a plugin extension point」——编排面是真空。

### 10.2 `requireRuntime` idiom —— 能力闭包而非公共 API

`createRunCodeTool(registry, { requireRuntime, peekRuntime, maxParallel, shapeDispatchLog })` 把「只有 owning registry 能 mint 的操作」作为**闭包**传进 transport，不进 public service API。`shapeDispatchLog` 是 registry 的 private method（`tools/code-dispatch-log` waterfall 的唯一 invoker），transport 通过参数拿到它。这和 system-prompt/llm 深潜里的「SD 契约 vs Provider 实现」是同一个「变更率分离」纪律的低配版——工具层内部也维持「公开扩展点（waterfall 事件）vs 私有调用者（闭包）」的边界。

### 10.3 stack-safe walk 是全包的统一武器

schema 编译（`runSchemaCompiler`）、json-schema 校验（`checkSchemaNode`）、json-schema value 校验（`checkValue`）、ts-types 渲染（`renderSupportedSchema`）、py-types 渲染（`renderType`）、`run_code` 的 JSON 渲染（`renderJsonValue`）——**六处都是显式栈的迭代遍历**。这不是巧合：这些全要吃「任意深度」的 untrusted JSON（模型产出的 schema、工具产出的 value），递归会栈溢出。加上 llm 深潜里的 `deepFreeze`（也是迭代），可见「untrusted JSON 深度」是 harness 的一个系统性 threat model，解法统一成了「显式帧栈 + 边界 cap + 降级」。

### 10.4 取消是「一等公民」的三层表达

- **语义**：`ABORTED`（body 后）/`ABORTED_BEFORE_DISPATCH`（body 前）两个 code，让 policy 和 durable diagnostics 能区分「干了半截」vs「根本没干」。
- **机械**：`fuseToolSignals` 单 controller 融合 caller+wrapper，wrapper 换 signal 不能 detach caller 取消；`cancellationStates` 把 callerSignal 存 wrapper 之外。
- **契约**：body 永不 abandon（started promise 到 quiescence），collapse denial 在 policy 前，aborted 结果仍走 finalizer。

这三层和 agent-loop 深潜里的「turn 间换新 AbortController」+ llm 深潜里的「`deepFreeze` 跳过 AbortSignal」是同一条取消哲学在 spine 三个落点的三种表达。

### 10.5 「一个 value，三个投影」是 session 账本哲学的镜像

session 深潜里「`deriveMessages()` 派生、不单独存」和这里「`value` execution-local、content/meta 入 durable」是同一个账本哲学：**存「能从事实重建的投影」，不存「投影也能重建的事实」**。`value` 丢了也能从 content 重建吗？不能——但 content 才是模型要看的、meta 才是 UI 要看的，`value` 只是「这两个投影的中间产物」。这解释了为什么 `value` 故意不落 durable：落了也是冗余（模型不看、UI 不看、重建 presentation 用不到），且会让 lossless JSON 的账本被「中间态」污染。

---

## 十一、源文件索引

| 文件 | 关键导出 | 本篇章节 |
|---|---|---|
| `index.ts` | `ToolRuntime`, `ToolExecutionResult`, `ToolNotFoundError`, `ToolOutputError`, `TOOL_ABORTED*`, `TOOL_RUNTIME_SCHEDULER`, `ToolRuntimeScheduler` | §1–3 |
| `schema.ts` | `defineTool`, `ValueSchemaSpec`, `InferValue`/`InferArgs`, `validateArgs`, `ToolArgsError`, `runSchemaCompiler` | §5 |
| `json-schema.ts` | `assertSupportedJsonSchema`, `assertObjectJsonSchema`, `validateJsonSchemaValue`, `JsonSchemaError`, `isPlainJsonRecord`, `isPlainJsonArray` | §4 |
| `presentation.ts` | `ToolCallView`, `ToolResultView`, `ToolCallKind`, `FileLocation`/`FileDiff`, `ReadFileLine`, `WebSource` | §6 |
| `code-mode.ts` | `createRunCodeTool`, `RUN_CODE_NAME`, `CodeRunFailedError`, `CodeSdkLanguage`, `RunCodeBridgeOptions` | §7 |
| `ts-types.ts` | `jsonSchemaToTs`, `renderToolsSdk`, `ToolSdkSchema` | §8.2 |
| `py-types.ts` | `jsonSchemaToPy`, `renderToolsSdkPy` | §8.3 |
| `types.ts` | `CodeDispatchEventData`, `CodeDispatchStartEventData` | §9.1 |
| `testing.ts` | `defineContentToolFixture` | — |
| `invariant.ts` | 单调 stage + enclosure 不变量 | §9.2 |

源：`docs/subsystems/tools.md`、`docs/tool-execution-pipeline.md`、`packages/core/tools/src/*.ts`、`packages/core/agent-loop/src/tool-calls.ts`
