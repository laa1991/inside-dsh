# subagent 深挖 —— 递归委托的完整机制

> 本文是 [02-subagent.md](./02-subagent.md) 的展开版：地图给全景骨架，本文给逐机制细节。
> 本文记录的不只是「是什么」，更是「为什么这样设计」。

---

## 0. 定位

subagent 是 dsh 的 capability seam 之一，提供**递归委托**：一个 agent 可以启动子 agent（`spawn`/`fork`/外部进程），子 agent 还能再委托。它是所有 capability seam 里最复杂的一条——因为「递归」本身引入了两个别的 seam 没有的难题：

1. **无限递归**（子生子生子）——靠**深度单调递增**解决；
2. **越权**（子拿到比父更大的权限）——靠**权限单调收窄**解决。

两个难题都是「单调不变量」解的，这是 subagent 最独特、最可迁移的设计。

---

## 1. 三角色

与其他 capability seam 一样，subagent 也是「SD / Provider / Consumer」三角色：

| 角色 | 实体 | 说明 |
|---|---|---|
| SD | `SubagentRuntime`（`ctx.subagents`） | `packages/subagent/subagent/src/index.ts`。registerProvider / start / startContinuable / followup / interrupt / reportFrom / listChildren / listDescendants / drainContinuableDescendants |
| Provider | `SubagentProvider` 接口 | 6 个实现，见 §8 一览 |
| Consumer | `tool-subagent` / `tool-subagent-control` / `tool-subagent-report` | 模型通过工具委托、控制（list/interrupt）、child 报告 |

**SD 的 4 个事件**：`subagent/provider-added`、`subagent/provider-removed`、`subagent/start`、`subagent/end`。

**provider 是按名注册的多 provider registry**（`registerProvider`，重名 `DUPLICATE_PROVIDER` reject），**仿 LLM adapter registry，不是单 executor**（对比：bash 是单 executor）。这一点决定了 subagent 能同时挂 in-process fork、out-of-process acp、外部 CLI（claude-code/codex）等异构后端。

`assertCapabilities` 把 `SubagentStartRequest` 的 4 个可选能力字段映射成 `SubagentCapabilities`（4 个 boolean），provider 缺哪个就 `UNSUPPORTED_CAPABILITY` reject loud。

---

## 2. 两种 child

### 2.1 one-shot（`start()`）

`start(request)` → `SubagentRun { id, localAgent?, result, dispose }`。一次前台委托 + 一个结果 + `dispose()`，**无续跑、无 steering、无后代**。

- provider 在 **fulfill 前拥有 setup**、reject 前清理 partial 资源。
- **fulfillment 是唯一发布点 + ownership-transfer 边界**：fulfill 后所有权转给 holder，后续 turn/infra 失败通过 `run.result` 的 stopReason 结算，而不是 reject。
- `settleRun`（run-settlement.ts）把 stopReason 映射成 `JobOutcome`（completed / killed / failed）。

### 2.2 continuable（`startContinuable()`）

durable Session + 至多一个 process-local **Activation**（重建的 child Agent，可跑多个 FIFO turn，后代存活就常驻）。

**关键架构断言**（continuation.ts 文件头注释）：

> An Activation is not a request, result, cancellation, or Task boundary: it may execute many FIFO turns and stays resident while descendants it created are still running. **No continuable path creates a Task or an intermediate result-bearing wrapper.**

即：continuable 不引入「请求/结果/Task」这些中间产物，只有「一个 Session + 一个常驻 Agent」。

**provider 对 continuable 的参与退化成纯 data 贡献**：`prepareContinuable → ContinuableCreateSpec`（只有 seed）。之后 manager 拥有 identity / composition / Agent / prompt / cold-resume / disposal，provider **永远看不到** child 的 Agent/handle/turn/teardown。文件头注释的原话：「这是 DATA，不是 capability」——continuable 的能力发现用「方法存在性」（有没有 `prepareContinuable`），而 one-shot 的能力发现用静态 flags。

**两种能力发现机制对比**：
- start-time 能力 = 静态 flags（`outputSchema`/`depthLimit`/`toolFilter`/`persona`），缺失 fail-loud（`UNSUPPORTED_CAPABILITY`）；
- continuable 能力 = 方法存在性（`prepareContinuable` 存在即能力）+ TS narrowing。

前者枚举式（适合「一篮子 feature」），后者存在式（适合「整个生命周期模式」）。

---

## 3. 递归安全的双单调性

### 3.1 深度单调递增（防无限递归）

三个文件协作：`depth.ts`（delegationDepthOf）、`child-agent.ts`（resolveChildDepth）、`types.ts`（maxDepth）。

- `resolveChildDepth(parent, maxDepth) = parent.depth + 1`，`maxDepth` 是绝对上限（`SubagentDepthError` if > maxDepth）。
- **`delegationDepthOf = Math.max(header.delegationDepth ?? 0, runtime ?? 0)`**——这是核心。

**为什么 `Math.max` 是关键**（depth.ts 注释）：`header.delegationDepth` 是持久化的**单调地板**，runtime 传的 `subagentDepth` 只能加深、不能减浅。因为**冷恢复的 child 会带着 fresh options 来**——如果从 0 重新计数，它就能像 top-level 一样继续委托，绕过深度限制。所以 header 里记的深度是「这个会话历史上最深的一次委托」，恢复时必须从那个地板继续往上数，而不是归零。

这是「单调不变量 + 持久化地板」的经典形态：**状态可以越变越「紧」，但不能越变越「松」，恢复时信任地板。**

### 3.2 权限单调收窄（防越权）

`child-agent.ts` 的 `applyChildComposition` + `captureDelegatedPolicyOverrides` + `appendDelegatedPolicyOverrides`。

- 每个 child 注入 `SUBAGENT_DELEGATION_CONTEXT`（order 120，系统提示词的一节）：「权限范围在启动时固定，不能从内部扩大；需要 approval 的操作自动拒绝」。
- **approval 被 pin 到 `'never'`**——无论 parent 自己是什么 approval policy，delegated child 一律 `never`（不能 ask，只能在这个 sandbox 范围内行动）。
- sandbox 只捕获 parent 的**显式 override**（`captureDelegatedPolicyOverrides`），**不捕获** deployment default 或 one-shot grant。
- 这些 policy 作为 `source: 'delegation'` 事件 append 进 child 自己的 log（`appendDelegatedPolicyOverrides`）→ **child 的有效 policy 能从它自己的 log 单独重建**。

**为什么 append 进 child 的 log**：这样 cold resume 时，resume 路径「replay persisted events」就自然带上了 policy，**不需要在 resume 时重新捕获 parent 的 policy**（parent 可能已经变了、甚至已经不在了）。这是「状态进 log，恢复从 log 重放」在 subagent 层的落点。

**两个单调性合起来 = 递归委托既不会无限递归，也不会越权。** 这就是 subagent 允许 agent 无界嵌套子 agent、而不会失控的原因。

---

## 4. descriptor：durable 身份 vs activation 契约的划界

`descriptor.ts` + `descriptor-seed.ts`。

- `SUBAGENT_DESCRIPTOR_VERSION = 2`；`subagent/descriptor` 是 **log-only、model-hidden、between-turn** 事件。
- 两种数据形状：`OneShotSubagentDescriptorData { version, mode:'one-shot', provider, label? }` vs `ContinuableSubagentDescriptorData { version, mode:'continuable', provider, label, agentProvider?, agentModel?, persona?, toolFilter? }`。
- `snapshotSubagentDescriptor`（创建时拍快照）+ `foldSubagentDescriptor`（恢复时折叠，**第一个事件权威**，后到同型不重写）。

**核心设计：刻意 snapshot 显式字段，而非 merge-extensible `AgentOptions`。**

为什么（descriptor.ts 注释）：`AgentOptions` 是 merge-extensible 的，任何插件都能往里塞字段，其中可能有「不是 JSON 值」的扩展。如果 descriptor 直接存 `AgentOptions`，一个无关的扩展值（比如一个函数、一个符号）就能让 continuation 失败——因为它无法序列化进 durable log。所以 descriptor **只显式挑出「续跑需要的那几个字段」**（provider/model/persona/toolFilter），snapshot 它们。

**刻意省略的两个字段**（划界的精髓）：
- **`subagentDepth`**——不存，因为 cold resume 信任 header 的 `delegationDepth` 单调地板（§3.1），存了反而是第二份可能漂移的事实。
- **`outputSchema`**——不存，因为它是「某次 activation 的结果契约」，不属于「durable composition」。下次 resume 出的 activation 可能有不同的 outputSchema 需求。

这条划界回答了一个普遍问题：**「什么属于 durable 身份/可恢复 composition」vs「什么属于单次 activation」**。答案：能决定「这个 child 复活成什么」的（provider/model/persona/toolFilter）进 descriptor；只决定「某一次跑完输出什么形状」的（outputSchema）不进。

### 4.1 descriptor-seed：怎么落进 log

`seedDescriptorTurn(childId, seed, descriptor)`：

```
const staged = Session.create(childId, seed)
staged.append('subagent/descriptor', descriptor)
return [...staged.events]
```

**Staging through a `Session`**（而不是手拼 event）——这样 sequence number 的分配、lossless-JSON 校验都走 durable log 的同一条规则，**seed 的合法性 = log 的合法性**，不引入第二套序列化。

---

## 5. continuation manager：residency 的完整机制

`continuation.ts`（1483 行，`SubagentContinuationManager`）——continuable 的所有权全部在这里。

### 5.1 Activation 的结构

```ts
interface Activation {
  childId: SessionId            // durable child（这个 Activation 是它的一个 epoch）
  parentSession: SessionId      // durable direct parent（settlement 交付要靠它）
  provider: string              // descriptor 里记的 provider 名
  handle: AgentHandle           // 保留的 live Agent，settlement 时 dispose 恰好一次
  ancestry: WeakSet<Agent>      // materialize 时观察到的 live 祖先（授权中断用）
  ownedChildren: Set<SessionId> // 它拥有的 child Activation 的 id（非空阻塞 settlement）
  observer: ActivationObserver  // 发这个 epoch 的 start/terminal 边
  disposal: Promise<void> | undefined  // memoized disposal 事务
  accepted: Set<MessageId>      // 已接受但还没看到出 inbox 的 message id
  announced: boolean            // 是否接受过任何 delivery
  poke: PromiseWithResolvers<void>  // settlement watcher 重新观察的信号
}
```

几个字段的设计意图：
- **`parentSession` 单独存**：settlement 交付必须能「在 child handle 已经没了之后」解析 parent。`ancestry` 不能回答它——`WeakSet` 不可枚举，child 自己的 header 只能通过一个 handle 已经释放的路径到达。
- **`ancestry: WeakSet<Agent>`**：Weak 成员保留 host-scope identity，但「中间祖先离开 registry」时不保留那个祖先的 runtime。

### 5.2 residency 是「派生」不是「状态机」

```ts
private stateOf(activation): ActivationState {
  if (activation.handle.agent.status === 'running' || activation.accepted.size > 0) return 'running'
  if (activation.ownedChildren.size > 0) return 'waiting'
  return 'settled'
}
```

三态（`running`/`waiting`/`settled`）是**纯函数**，从两个已有事实推导：
- `Agent.status`（quiescence）
- `ownedChildren.size`（还有没有未 dispose 的子代）

**没有第二份状态存**。这呼应 dsh 一贯的「状态是投影，不是存储」。`stateOf` 的注释特别强调：`Agent.status` **单独不够**——它在「接受的 waking send」和「microtask 承认它」之间保持 `idle`，所以同步 inbox 观察者会看到 `settled` 而其实 turn 已经排队了。这就是下一个机制要补的洞。

### 5.3 两个防竞态设计

**（a）`disposal` 字段「presence 即 admission cutoff」**

`dispose(activation)` 的第一行是同步的 `activation.disposal = completion.promise`，**然后**才启动异步的 `finishDisposal`。所以「开始 teardown」和「关闭 admission」是同一个原子动作：

- racing delivery 在 `locks.run(childId, ...)` 的 critical section 里检查 `activation.disposal !== undefined`；
- 要么在赋值前赢得 admission（投进还活着的 handle），
- 要么看到 disposal 已存在，**等 `disposal` 完成后再 cold-resume 一个新 Activation**（followup 的 `while(true)` + `disposal.then(() => undefined)` 然后 retry）。

注释原话：「Presence IS the admission cutoff: it is assigned synchronously when disposal begins, so no delivery can join a handle being torn down.」

**（b）`accepted` 集挡 idle 窗口**

`admitWaking` 在 `Agent.followup()` **之前** `activation.accepted.add(messageId)`（因为 followup 同步发 inbox 事件，观察者必须先看到这个 Activation 是 busy 的）。然后 `agent/inbox/claimed` / `agent/inbox/discarded` 监听器里 `accepted.delete(messageId)`。

这样 `stateOf` 的 `accepted.size > 0` 就能区分「真 quiet」和「已接受但 turn 还没被承认」。**挡住的是 `Agent.status` 在 `followup()` 到 microtask 之间的 idle 假象。**

### 5.4 ChildLock：per-child 串行化

```ts
class ChildLock {
  private tails = new Map<SessionId, Promise<unknown>>()
  run<T>(childId, operation): Promise<T> {
    const previous = this.tails.get(childId) ?? Promise.resolve()
    const result = previous.then(operation, operation)
    const tail = result.then(() => undefined, () => undefined)  // 吸收 rejection
    this.tails.set(childId, tail)
    ...
  }
}
```

每个 durable child 的 delivery / release / disposal **线性化**。尾部吸收 rejection，所以一个失败的 critical section 不会 reject 无关的后续 caller。`watchSettlement` 在 `locks.run` 里**决定是否 settle + 开始 disposal**，保证「并发 delivery 要么在事务打开前赢 admission，要么等 release 后 cold-resume」——不靠 lock 会 race 出一个「delivery 看到一个即将被撕、但还没 resident 的 handle」。

### 5.5 cold resume：从不 dispatch 过 provider

`coldResume(parent, childId, content, options)` 的步骤：

1. `persistence.inspect(childId)` 读持久化 session；
2. `authorizeLineage` 授权（只有 durable child 的 exact live direct parent 能 continue）；
3. `foldSubagentDescriptor(loaded.events.slice(loaded.meta.seedLength ?? 0))` —— **fold 只 fold 孩子自己的 suffix**；
4. `materialize`（`ownerCtx.agents.resume({ resumeSessionId: childId, ... })`）——**resume，不是 create**；
5. `submitMaterialized`。

三个关键点：

- **「从不 dispatch 过 provider」**——persisted Session 已含初始前缀（含 delegation policy 事件），descriptor 是**全部**重建输入。provider 连「复活」都不需要在场。这是「provider 退化成纯 data 贡献」的最强证明。
- **`slice(seedLength)` 为什么要跳过 seed 前缀**：fork seed 会 replay parent 的 log，当 parent 自己也是 continuable child 时，那段 log 可能带 **ANCESTOR 的 descriptor**。不 slice 的话，fold 会把祖先的 descriptor 当成这个 child 自己的。
- **`meta.seedLength` 来自 `childSessionMeta`**（§5.8），创建时记下，恢复时用它切 suffix。

### 5.6 settlement：精确时序 + 三种投递

`watchSettlement` 的 loop：

```
while (disposalOf(activation) === undefined) {
  await Promise.race([agent.whenIdle(), poke.promise])
  settling = await locks.run(childId, () => {
    if (disposal !== undefined || stateOf !== 'settled') return { settling: false }
    return { settling: true, done: dispose(activation) }
  })
  if (!settling.settling) { ... re-observe ...; continue }
  await settling.done
}
```

**为什么 settle 决定必须在 child lock 里做**：不在 lock 里，delivery 可能「看到一个即将被撕、但还没 resident 的 handle」。在 lock 里做，delivery 要么赢 admission、要么等 release。

`finishDisposal` 的时序（`dispose` 内部的完整 teardown）：

1. `wake(activation)` + `agent.cancel({ kind: 'parent' })` —— **stop top-down，在第一个 await 前**（慢的 descendant cleanup 可以延迟 release，但不能让这个 ancestor 继续模型/工具工作）；
2. 递归 `dispose(children)` —— **release 保持 child-first**（每个 owned child 完成 dispose，这个 handle 才移除）；
3. `await idle`（quiesce，因为还在跑的 turn 会继续 append 事件，flush 盖不住）；
4. `flushFinalState`（best-effort session flush）；
5. `observer.capture(agent)`（趁 child 还 live 抓 child-dependent 边数据）；
6. `await handle.dispose()`；
7. `activations.delete(childId)`；
8. `notifySettlement`（**在 releaseOwnership 之前**）；
9. `releaseOwnership(childId)`；
10. `observer.settle(failure)`。

**`notifySettlement` 为什么必须在 `releaseOwnership` 之前**：release 后，parent watcher 一个 microtask 后醒来、发现「无子 + quiet」、dispose 一个 `cancel()` 清 inbox 的 Agent——这条 notice 正坐在那个 inbox 里。先 notify 再 release，notice 在 parent 还被这个 child 钉住（不能判 settled）时投递。

**`notifySettlement` 从不阻塞 disposal**：delivery 失败只 log（`ctx.logger.warn`），因为「retry 一条 notice 会把整个 ancestry 钉在 `waiting` 里」。

**三种投递**（对应 parent 三种状态）：

| 投递 | parent 状态 | 行为 |
|---|---|---|
| `followup` | idle | 普通 turn（wake quiescent agent） |
| `steer` | busy | 注入 inbox——`Inbox.claim()` 一次拿整个 next-step batch，多个 child 一起 settle 只花 **one step 而非 one turn each** |
| `inject` | 已 closing | 注入但不 wake（teardown 不是开 turn 的理由），`keepInbox:false` 的 cancel 会 durable clear 掉它 |

注释解释了 `steer` vs `inject` 的边界：`followup()` 在 quiescent Agent 上会开 turn，`cancel()` 不 arm 对付之后的 turn，所以 closing 期间到达的 notice 若 `followup` 会「花一次模型请求在一个 host 即将 dispose 的 Agent 上——每树层一次（每层自己的 notice 又 wake 上一层）」。

### 5.7 drain：child-first 森林释放

`drain()` / `drainDescendants(parents)`：

- **先同步关闭 admission**（`draining = true`），再 await 所有已 admit 的 materialization 到 publication 或 rollback；
- 算「root」= 不被任何 live Activation 拥有的 Activation，`disposeRoots` 递归 child-first；
- sibling branches 独立 drain（一个失败记录但不断其余，aggregate 只在全部 settle 后 reject）；
- `closingScopes` 记「开始 teardown 的 exact root + 它的 live lineage」，条目保留到那个 exact root 离开 registry——**关闭 admission 但不 poison 一个后来的同 id replacement**。

### 5.8 childSessionMeta：可重建的关键

`childSessionMeta(parent, childDepth, lineageSeedLength)` 记：`cwd` / `agentPreset` / `parentSession` / `origin:'subagent'` / `delegationDepth` / `seedLength`。

- **`agentPreset` 从 parent 的 live scope chain 读，不是 header**——parent 可能 blank-run 时切换了 preset，header 还记旧名。不记 preset，cold read 会按 deployment default 重建 turn，工具集对不上。
- `seedLength` = `prepared.seed?.length`，就是 §5.5 里 `slice(seedLength)` 切 suffix 的依据。

---

## 6. lifecycle：epoch 的 start/end 配对

`lifecycle.ts`——continuable epoch 和 one-shot run **共享同一套 start/end 词汇**，所以观察者看不到「这次是 materialize / wake / cold-resume 出来的」。

`ActivationObserver` 的四个方法（**package-private，不是扩展点**）：

| 方法 | 时机 | 作用 |
|---|---|---|
| `start(child)` | epoch resident 后 | `boundary = child.session.events.length`，发 `subagent/start` |
| `capture(child)` | dispose 前、child 还 live | `finalAssistantOutput(events.slice(boundary))`，算 stopReason + output |
| `terminal(failure)` | capture 后 | 返回 stopReason + output（failure 时 override 成 `error`） |
| `settle(failure)` | disposal outcome 已知后 | 发 `subagent/end` |

**关键：`boundary` 的存在**——cold resume 会 replay 之前的 turn，这个 epoch 的 telemetry 必须来自「它自己产生的 suffix」，不是整个 session（否则一个没开 turn 的 epoch 会 report 上一个 epoch 的 answer）。

**`epochStopReason` 从 child 自己的 log 派生，不是从 disposal 派生**：

```ts
function epochStopReason(events): SubagentResult['stopReason'] {
  const { end, droppedUnrun } = foldConsumedWork(events)
  switch (end?.data.reason.kind) {
    case 'max-tokens': return 'max-tokens'
    case 'aborted' | 'interrupted': return 'aborted'
    case 'error': return 'error'
    case 'blocked': return 'refusal'   // 预步拒绝——丢弃了 child 已 claim 的输入
    case undefined | 'completed': return droppedUnrun ? 'aborted' : 'completed'
    default: return 'error'
  }
}
```

注释原话：「teardown succeeding says nothing about whether the model errored, hit its token ceiling, or was cancelled」——disposal 成功不告诉你模型到底怎么了，所以 stopReason 必须从 log 的 turn 结束事实推导。**记录过的失败赢过 cancellation**（停掉一个已经失败的 child，不把它的失败变成 cancellation）。这是「结果从 log 恢复，不续跑内存状态」的又一例证。

---

## 7. 枚举：三层 ladder 投影

`list-children.ts`——`listChildren` / `listDescendants`，**只读枚举，无 query service，不加载 Agent、不 resume**。

**live-preferred corpus**：`persistence.list()` 的 header 先铺，`sessions.list()` 的 live session 覆盖同 id（live 记录 wholesale 赢）。

**三层 ladder**（`resolveCandidateRows` + `resolveColdIdentity`）：

| 层 | 适用 | 机制 | 成本 |
|---|---|---|---|
| 1. registry watermark snapshot | live child | `projections.snapshot(live).values.subagent` | 零 log read |
| 2. durable projection-cache row | cold child，且 **seq gate** | `cache.cachedSnapshot(header)`，仅当 `cached.seq >= seedLength` | 零 inspect |
| 3. persistence inspection fold | 其余 cold child | `persistence.inspect` + `projections.restore({}, events, 0)` | 一次读盘 |

**seq gate 的精确语义**（第 2 层，最容易错）：cache 的 identity **只在 `seq >= seedLength` 时才是 final**。因为 child 自己的 descriptor 一旦 append 就 immutable，但一个「creation-window checkpoint」可能 carry 的是 fork seed 里 replay 的 **ANCESTOR descriptor**（seq 低于 seedLength）。不满足 seq gate 就 fall through 到 authoritative re-fold——**derived data 不能 outrank 权威 re-fold**。

**`sameLifecycle` 防「同 id 重发布」泄漏**：`persistence.inspect` 后，用 7 个 immutable header 字段（`LIFECYCLE_WITNESS_KEYS = version/id/createdAt/cwd/parentSession/seedLength/delegationDepth`）证明 inspected log 仍属于 enumerated 的 lifecycle。一个「child 删除后同 id 重新 publish 给另一个 owner」的 session 不能泄漏进旧 parent 的 listing。

**projection fold 是单一分类权威**——list-children 模块**不 parse descriptor 自己**，全部 mode/label 从 projection registry 的 `subagent` unit 取值。

---

## 8. provider 实例：subagent-acp

`packages/subagent/subagent-acp/src/{index,run,invariant}.ts`——把 **ACP（Agent Client Protocol）当 transport** 接到 subagent seam，每个 child 一个独立进程。它是「subagent↔acp 双向链」的 client 侧（acp server 是「五、对外面」里的）。

### 8.1 capabilities 归零

```ts
readonly capabilities = { outputSchema: false, depthLimit: false, toolFilter: false, persona: false }
readonly inheritsParentContext = false
```

**为什么全 false**：out-of-process child **无法 honor** `outputSchema`/`maxDepth`/`toolFilter`——进程边界切断了 Cordis context。所以 provider 广告零能力，service 在 `start` 跑之前就 reject 需要这些能力的请求（fail-loud，不假装支持）。`inheritsParentContext = false` 也一样：out-of-process child 从零开始，父对话不跨进程边界。

**对比**：in-process 的 fork/spawn provider 能 honor 这些能力，因为它们共享 Cordis context。能力边界 = 进程边界。

### 8.2 cwd 解析（唯一从 parent 读的东西）

`resolveCwd(configured, request)`——**provider 唯一从 `request.parent` 读的字段是 session 的 workspace cwd**（`header.cwd`）。

- config `cwd` override → load 时 resolve + validate 一次；
- 否则 parent session `header.cwd`（最早可解析点 validate）；
- 都没有 → **fail loud**，不 fallback 到 harness process cwd。因为「一个 server 进程服务多个 session，每个有自己 cwd」，fallback 会把 child 静默绑到 server 的 launch 目录。

`isDirectory` 用 `accessSync(path, X_OK)` 探测，不是 `statSync().isDirectory()`——mode-600 目录 stat 是 true，但 subprocess cwd 需要 `X_OK`，否则 spawn EACCES。

### 8.3 permission 自动应答（无 human 面）

`requestPermission` 由 `PermissionPolicy` 自动应答，**没有 prompt surface 给 human**：

- `reject`（默认）——decline 每个 prompt，answer `cancelled` 让 child 不 proceed；
- `allow`——选第一个 `allow_once` 或 `allow_always` option，否则 `cancelled`。

### 8.4 credential scrub

env 是「credential-scrubbed parent env + 显式 override」。explicit key 到达 child，ambient secrets 不隐式泄漏；`DSH_*` entries 是 deployment facts，在 scrub **后** merge。

### 8.5 teardown ladder（cooperative，跨进程版）

`disposeAcpChild(child, eofGraceMs)`：

1. `child.stdin.end()`（stdin EOF）——child 的窗口 flush persistence + reap 自己的 nested subprocess；
2. `treeExitsWithin(child, eofGraceMs)`（默认 6s）——等 whole-tree exit；
3. 没退出 → `child.terminate()`（SIGTERM → grace → SIGKILL，默认 3s；POSIX waits，Windows 直接 force-terminate）；
4. `child.waitForExit()`——whole-tree exit proof（unbounded，是 process owner 的证明，不是第二个可溢出的 grace）。

### 8.6 stopReason 映射（acpStopReason）

| ACP StopReason | harness SubagentStopReason |
|---|---|
| `end_turn` | `completed` |
| `max_tokens` | `max-tokens` |
| `refusal` | `refusal` |
| `cancelled` | `aborted` |
| `max_turn_requests` | **`error`** |
| unknown | **`error`** |

`max_turn_requests`（child hit turn-request budget）没有 harness 等价、且意味着没 clean 完成——surface 成 generic failure，**不把 partial answer 当 success**。unknown variant 同理 fail-closed（ACP StopReason 是 closed wire union，但未来 SDK 可能加 variant）。

### 8.7 其它细节

- **lifecycle id 在 parent namespace mint**（`id = SessionId(randomUUID())`）：ACP session ids 只在 child server 内唯一，在 parent mint 防 fresh processes 碰撞。
- **`spawnFailed` 三向 race**：`Promise.race([init, spawnFailed, cancelSettled])` 做 startup 三向 race。`child.done` 成功 arm 永不 settle（`new Promise(() => {})`），失败 arm reject；clean exit 永不能赢 startup race（ACP connection 观察 stream 关闭来 bound 一个「退出但不说话」的 child）。
- **ACP 无完整 assistant message**：`AssistantOutputFold` 累积 `agent_message_chunk` 的 text；thoughts/tool calls/plans 消费但不 surface——subagent 只返回 final answer。
- **cancellation**：`requestCancel` 设 flag + best-effort ACP cancel，process teardown 仍是 authoritative；`collectOutput` 每次 return 时读，partial answer 在 cancel/error 后存活。
- **invariant 空**：`subagent-acp/invariant.ts` 的 `install` 是空函数——这个 package 暴露无独立事件序列或 mutable data relation，全部由 owning seam（subagent）的 contract 强制。

---

## 9. out-of-process 共享词汇（`out-of-process.ts`）

provider 侧共享词汇，供多个 out-of-process backend（acp / claude-code / codex / dsh-sdk）组合自己的 wire driver 时复用。文件头明确分工：「process machinery itself (spawn, env scrub, tree-scoped teardown) belongs to the `dsh-subprocess` seam」——这里只管 subagent seam 自己的契约，不碰进程机制。

四件套：

1. **`NO_START_CAPABILITIES = Object.freeze({ outputSchema:false, depthLimit:false, toolFilter:false, persona:false })`**——out-of-process backend 的零能力广告（§8.1 的共享版本）。
2. **cwd 解析工具** `assertUsableCwd` / `validateConfiguredCwd` / `resolveChildCwd`——与 §8.2 同语义，但 **prefix 参数化**（供多个 plugin 复用各自的 diagnostic prefix）。
3. **`settleRunResult`**——out-of-process run result 的 settlement，**result 永不 reject**（seam 契约）：attempt 正常完成/拒绝、但 `cancelled()` 已 settle → `{ stopReason:'aborted' }`；另一个 rejection → flatten 成 `{ stopReason:'error' }` 通过 contained diagnostic sink（sink 自己 throw 也被 contain，不能 reject result）；abort listener 每个 path 都 remove。
4. **`subprocessRunHandle`**——发布 seam run handle：`dispose()` idempotent（memoized teardown）、`localAgent: undefined`（remote run 无本地 Agent）。

**共享词汇的采纳情况（读完全部 out-of-process provider 后验证）**：claude-code / codex / dsh-sdk **都** import 了这份共享词汇（`assertPositiveFinite` / `NO_START_CAPABILITIES` / `resolveChildCwd` / `validateConfiguredCwd` from `@deepseek-ai/dsh-subagent`），**只有 subagent-acp 用自己的副本**（单参数 `assertPositiveFinite(name,value)` + 自己的 `isDirectory`/`assertUsableCwd`）。

**`MAX_TIMER_DELAY_MS` 上限不在共享词汇里**：共享版 `assertPositiveFinite` 只查 `> 0` + finite。claude-code / codex 用共享版 + 在 `apply()` 里**单独** check `disposeGraceMs > MAX_TIMER_DELAY_MS`；subagent-acp 则把上限 check **合并**进自己的单参数 `assertPositiveFinite`（它的 teardown tier 依赖单个 Node timer）。dsh-sdk 的 grace 字段只过共享 `assertPositiveFinite`，无 `MAX_TIMER_DELAY_MS` check——它的 teardown 走 `shutdown` 协议交换而非单 timer。所以「共享词汇」抽的是**所有 out-of-process backend 共同的**部分（零能力广告 + cwd 解析 + 结果结算），把「各 product 特有的 timer 上限」留给 provider 自己在 apply 里做。

## 10. projection 单元（`projection.ts` + `projection-types.ts`）

subagent 定义两个纯 session 投影单元，喂 session-projection registry，供 §7 枚举和 UI 消费。

### 10.1 subagentTiming（key `subagentTiming`）—— active-turn 时长

折叠 turn 边界，累计「descriptor 之后」completed turns 的毫秒。`TimingState = { settledMs, active?, pendingTurnStart?, descriptorSeen }`：

- `turn/start`：`descriptorSeen` ? 开 `active:{since,through}` : 记 `pendingTurnStart`
- `subagent/descriptor`：把 `pendingTurnStart` promote 成 `active.since`（如果有），`settledMs=0` 复位，`descriptorSeen=true`
- `turn/end`：`descriptorSeen` ? 结算 `active` 累加 `settledMs += max(0, time-since)` : 清 `pendingTurnStart`
- 其它 event：`active.through` 前移

**每个 descriptor reset**（与 identity 同一纪律）：fork seed 可能含 ancestor descriptor + completed turns，healthy catalog 只承认「自己 suffix 里恰好一个 descriptor」，所以 **final reset 是 authoritative timing origin**。

### 10.2 subagentIdentity（key `subagent`）—— mode/label 身份

从 `subagent/descriptor` 事件 fold，**last-wins**。`descriptorIdentity(event)` 里 `foldSubagentDescriptor([event])` 失败（malformed/unknown-version）→ catch → `undefined` → identity 消失（reset 到 `null`）。

- `seq` 字段 = folded descriptor 的 `event.seq`——**这就是 §7 枚举 seq gate 的数据来源**（`seq >= seedLength` 证明 own-suffix identity）。
- **`null` ⟺ no valid descriptor**（missing / malformed / unrecognized-version 故意不加区分）。

**为什么 no-value 用 `null` 不用 `undefined`**（projection-types.ts 注释，可迁移的关键细节）：

> 投影值要过 JSON transport（浏览器 UI、API proxy）。`undefined` 字段在 `JSON.stringify` 时会被 **drop**，接收侧就保留 stale identity。`null` 是 serializable sentinel，survive 每一个 JSON push frame losslessly——所以「no value」必须用 `null`，不是 `undefined`。

### 10.3 stateVersion

两个单元都是 `stateVersion: 2`。identity 是「加了 `seq` 字段」时 bump 的——一个旧 checkpoint row 会 replay 进 schema 拒绝的值，所以必须 refold（version mismatch → 走权威 re-fold，呼应 §7 的 seq gate fall-through）。

## 11. activation-setup-registry（`activation-setup-registry.ts`）

continuable child 的「部署 capability 注入」注册表。**定位**（文件头）：manager 拥有 residency，这个 registry 拥有「plugin lifetime + unpublished setup + Activation disposal」三者之间的 join——**manager 不 import 具体 capability，也不知道有哪些 capability 存在**。

- `register(contribution: (childCtx) => () => void)` → 返回 idempotent undo（`removed` flag，**先关闭再 dispose**，所以 snapshotted 的 `apply()` 不能在 revocation 报告完成后 install）。
- `apply(childCtx)` → 遍历 live registrations，每个装进 child 的 unpublished scoped context，返回 `AgentSetupCommit`。
- **transaction 机制**：`TransactionState.invalidated`。一个 contribution 在 child 构建期间被 revoke → `commit()` throw `ACTIVATION_SETUP_REVOKED`（child 没建立）。installer 可以在 installation record 存在之前 revoke 自己 → dispose 那个 escaped record + invalidate batch。
- `childCtx.effect(() => releaseChild)` 把 child scope disposal 绑定到 release。
- `release` dispose **exactly once**（`released` flag），从两个 index（`registration.installations` + `byChild`）drop。

这是「依赖注入 + 生命周期 join」的范本：registry 是 manager 和 plugin 之间的中间层，把三个生命周期（plugin 存活、child 构建、Activation 释放）join 起来，保证「**no installation outlives either owner, and no removed contribution can be installed after revocation reports completion**」。

## 12. assistant-output（`assistant-output.ts`）

child final assistant output 的 **canonical selection rule**——backend run results 和 `subagent/end.lastAssistantMessage` 用**同一条规则**（单一事实来源）。

`AssistantOutputFold` 增量 fold：
- `push(event)`：`assistant/message` 非空 → candidate final answer；`assistant/chunk` 且 `text-delta` → extend streamed fallback。
- `pushText(text)`：transport 无 session event（ACP content chunk）时的 raw text 进**同一个** streamed fallback。
- `collect()`：**最后一个非空 assistant message，否则累计 streamed text，否则 `undefined`**。

细节：
- 空 content 的 message 只记 usage（loop 在 max-tokens step 无 executable blocks 后 append），**不 replace 早前 output**。
- **selection 独立于 stop reason**（`collect` 不关心 run 怎么结束）。

## 13. provider 生态一览（6 个 provider）

### 13.1 两类边界 = 进程边界 = 能力边界

| provider | 类型 | capabilities | inheritsParentContext | seed | transport |
|---|---|---|---|---|---|
| spawn | in-process | 全 true | false | 无 | 共享 cordis context，fresh child Agent |
| fork | in-process | 全 true | **true** | completed-turn prefix | 同上，seeded |
| acp | out-of-process | NO_START_CAPABILITIES | false | 无 | ACP 协议 |
| claude-code | out-of-process | NO_START_CAPABILITIES | false | 无 | Agent SDK → 官方 CLI |
| codex | out-of-process | NO_START_CAPABILITIES | false | 无 | `codex app-server --stdio` |
| dsh-sdk | out-of-process | NO_START_CAPABILITIES | false | 无 | stdio JSON-RPC → SDK |

**为什么 in-process 全 true、out-of-process 全 false**：in-process 的 child 是**同一个 Cordis context 上的 Agent**，parent 能在 child 的 creation window 里 enforce `outputSchema`/`maxDepth`/`toolFilter`/`persona`（scoped `restrict()`、shadowing persona section、递归 cap）。out-of-process 的 child 是另一个进程，Cordis context 被进程边界切断，这些 parent-enforced 能力无法 honor，所以广告零能力，service 在 `start` 前 reject（fail-loud，不 accept-then-ignore）。

### 13.2 spawn vs fork：seed 是唯一差异

- spawn：fresh child，`startInProcessRun(request, {})`，无 seed。
- fork：`completedTurnPrefix(parent)` = parent log slice 到最后一个 `turn/end`（`seq === array index`，所以 `slice(0, lastEnd.seq + 1)`；in-flight turn 不平衡，不能 replay 成合法 child session）。seed 长度 > 0 才传，空 seed 等价 fresh。

**`inheritsParentContext` 的精确语义**：只指「conversation-history 继承」，**不指** tool / service / scope / authority 继承。tool-subagent 的 `providerWording(inheritsConversation)` 据此生成不同的工具 description——fork 的 wording 是「它已经看到 conversation 的 completed turns，build on them freely」，spawn 的 wording 是「它看不到这个 conversation，给它 complete standalone prompt」。

### 13.3 fork 为什么不能 continuable

fork 的 `prepareContinuable` 带 TODO（issue #2124）：**没有 shipped composition 用它**，都 bind fork 到 `backgroundMode: one-shot`。原因：continuable child 的 `report` 工具和 prompt section 会 **precede** 继承的历史，defeat fork 存在的意义（prefix reuse）。要 reopen 需要「byte-identical child system prompt + tool schemas」。

### 13.4 共享 driver

spawn / fork 都调 `startInProcessRun`（`subagent-in-process-driver` 包）——in-process 的共享驱动：mint id、stamp cwd/lineage/depth、drive one-shot（含 outputSchema 的 structured capture）、map result。

## 14. consumer 层：模型怎么通过工具递归委托

### 14.1 tool-subagent（`subagent` 工具）—— 委托

最复杂的 consumer。三种 output kind：

| kind | 返回 | 走 |
|---|---|---|
| foreground | `runId` + `output` | `ctx.subagents.start()`，`settleForegroundRun` 收集 + dispose |
| background | `jobId` | `ctx.subagents.start()` 包成 Job（`jobs.start`），`settleStart` 结算 |
| continuable | `subagentId` | `ctx.subagents.startContinuable()`，立即返回 durable id |

- `backgroundMode: 'one-shot' | 'continuable'`（default one-shot）决定默认后台/前台 + 后台走 Job 还是 continuable。
- **provider lifecycle mirror**：`mount(provider)` 在 `subagent/provider-added` 里注册工具、`provider-removed` 里 dispose——因为 provider 可能后加载（backend fiber 后激活）。
- **capability 检查 fail at mount，不是 first delegation**：数字 `maxDepth` 但 provider 无 depthLimit → mount 时 throw；`continuable` 但 provider 无 `prepareContinuable` → mount 时 throw。
- `providerWording` 根据 `inheritsParentContext` 生成 description + prompt description。
- **`isConcurrencySafe: () => true`**：children 从不 mutate parent session；唯一 parent-owned write（tasks.start）是同步 commutative insertion。
- system prompt section `tool:subagent`（order 116.5，delegation policy 之后、child report 之前）。
- stopReason 映射 + `withPartialText`：非 `completed` 的 stopReason 变 error，但**保留 partial output**，让截断/取消的 child 的真实文本仍到达 parent model。

### 14.2 tool-subagent-control（`send_message` + `interrupt_agent`）—— thin adapter

- `send_message` → `ctx.subagents.followup(parent, childId, msg, { source: { kind:'coordinator', form:'relay', senderSessionId } })`
- `interrupt_agent` → `ctx.subagents.interrupt(agentId, { kind:'ancestor', agent: caller })`
- **定位**（文件头）：「They perform no lifecycle routing of their own — residency, cold resume, and interrupt authorization belong to the subagent service」。工具是 thin adapter，不自己做 routing。
- **与 tool-subagent 分离**：「live apart from the provider-bound tool-subagent instances so multiple delegation tools share one control API」——多个 delegation tool 共用一个 control API。

### 14.3 tool-subagent-report（`report` 工具）—— §11 registry 的实际消费者

- `installReportTool(childCtx, ctx, delivery)` 装 `report` 工具 + prompt section `tool:report`（order 117）进每个 continuable in-process child 的 unpublished context。
- **通过 `ctx.subagents.registerContinuableSetup(...)` 注册**——这就是 §11 activation-setup-registry 的 contribution！**它揭示了 §11 的实际用途**：manager 不 import 具体 capability，tool-subagent-report 作为 contribution 把 `report` 工具注入每个 child，manager 完全不知道「report 工具」的存在。
- `reportDelivery: 'quiet' | 'wakeup'`（default wakeup）→ 对应 §5.6 的投递。
- `report` 工具语义：child 主动选内容报给 parent，不结束 turn；「only your direct parent receives it」；「a failed call may still have arrived, so do not blindly repeat it」。

## 15. 可迁移洞察（提炼）

1. **单调不变量保证递归安全**：深度单调递增 + 权限单调收窄。任何「递归/嵌套」系统（子任务、子进程、子上下文）都能用这个思路兜底——给深度一个单调地板，给权限一个单调上限。
2. **presence-as-cutoff**：用「一个字段的同步赋值」当 admission 门（`disposal` 赋值 = 关闭 admission），把「检查 + 开启 teardown」压成一个原子动作，避免检查-使用（TOCTOU）竞态。
3. **派生状态优于第二状态机**：`stateOf` 从两个已有事实推导 residency，不引入第二份要同步的状态。第二份状态必然漂移。
4. **derived data 不能 outrank 权威 re-fold**：seq gate 允许 cache 加速，但 cache 的 verdict 永远可被「权威 re-fold」推翻（fall through）。
5. **结果从 log 派生，不续跑内存状态**：`epochStopReason` 从 log 的 turn 结束事实推导，不从 teardown 结果推导——teardown 成功 ≠ 工作成功。
6. **durable 身份 vs 单次契约的划界**：descriptor 只 snapshot「复活需要」的显式字段，不存 merge-extensible 的整块对象（防非 JSON 扩展值破坏续跑）；不存「单次契约」（outputSchema）。
7. **provider 参与深度可以退化**：one-shot 是「full ownership until fulfillment」，continuable 是「纯 data 贡献（只给 seed）」——同一个 seam，两种 provider 参与深度，靠「能力 = 方法存在性」区分。
8. **serializable sentinel**：跨 JSON transport 的 no-value 用 `null` 不用 `undefined`——`undefined` 字段被 `JSON.stringify` drop，接收侧会保留 stale 值；`null` survive losslessly（§10.2）。
9. **manager/registry 分层 join**：manager 拥有 residency、不 import 具体 capability；registry 作为中间层 join「plugin lifetime + setup + disposal」，保证 no installation outlives either owner、no removed contribution installs after revocation（§11）。
10. **进程边界 = 能力边界**：in-process provider 广告全能力（parent 能在 child creation window 里 enforce outputSchema/depthLimit/toolFilter/persona），out-of-process 广告零能力（context 被进程边界切断，无法 honor）。honor 不了的能力宁可 **fail-loud reject 在 start 前**，也不 accept-then-ignore（§13.1）。
11. **字段语义必须精确收窄**：`inheritsParentContext` 只指 conversation-history 继承，不指 tool/service/scope/authority 继承。一个布尔字段名若语义模糊，调用方会误判「继承」的范围——providerWording 正是据此生成两种不同的工具 description（§13.2）。
12. **配置错误 fail at mount，不是 first use**：capability 不匹配（数字 maxDepth 但 provider 无 depthLimit；continuable 但 provider 无 prepareContinuable）在 `provider-added` 注册工具时 throw，不等到第一次委托。把「运行时偶发」的配置错误提前成「装配时必现」（§14.1）。
13. **thin adapter 不路由**：consumer 只做「模型参数 → service 调用」的翻译（followup/interrupt），lifecycle routing 归属 service。adapter 薄、service 权威，多个 delegation tool 才能共用同一个 control API（§14.2）。

---

## 源文件（全部读毕）

**core `subagent` 包**：`packages/subagent/subagent/src/{index,types,descriptor,descriptor-seed,child-agent,depth,continuation,lifecycle,list-children,run-settlement,client,projection,projection-types,activation-setup-registry,assistant-output,out-of-process,error}.ts`

**6 provider**：
- `packages/subagent/subagent-spawn-in-process/src/index.ts`（in-process fresh）
- `packages/subagent/subagent-fork-in-process/src/index.ts`（in-process seeded）
- `packages/subagent/subagent-acp/src/{index,run,invariant}.ts`（out-of-process，自有 `assertPositiveFinite` 副本）
- `packages/subagent/subagent-claude-code/src/index.ts`（out-of-process，共享词汇）
- `packages/subagent/subagent-codex/src/index.ts`（out-of-process，共享词汇）
- `packages/subagent/subagent-dsh-sdk/src/index.ts`（out-of-process，共享词汇）

**1 共享 driver**：`packages/subagent/subagent-in-process-driver/`（spawn/fork 都调 `startInProcessRun`）

**3 consumer**：
- `packages/subagent/tool-subagent/src/index.ts`（`subagent` 委托工具）
- `packages/subagent/tool-subagent-control/src/index.ts`（`send_message` / `interrupt_agent`）
- `packages/subagent/tool-subagent-report/src/index.ts`（`report` 工具，registry 的实际 contribution）
