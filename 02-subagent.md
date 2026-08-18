# 02 · subagent —— 递归委托与两个单调性

> subagent 是 dsh 里**最独特**的一块。它解决「递归委托」的两个经典死法：**无限递归**和**越权**。dsh 用两个「单调性」一次性解决。

## 一句话

subagent = 让一个 agent 把工作委托给子 agent。可选 capability，多 provider 共存（`spawn` / `fork` / `acp` / `claude-code` / `codex` / `dsh-sdk`…）。

## 两个单调性（本块的精髓）

### 1. 深度单调递增 —— 防无限递归

`resolveChildDepth = parent.depth + 1`，`maxDepth` 是绝对上限。子 agent 的深度**只能比父深 1**，不能重置。

为什么「单调地板」是关键：child 冷恢复时，深度从持久化 header 读（`max(header.delegationDepth, runtime.subagentDepth)`）。如果冷恢复从 0 重计数，child 就能像 top-level 一样继续委托，绕过深度限制。所以 **header 是单调地板，runtime 只能加深、不能减浅**。

### 2. 权限单调收窄 —— 防越权

每个 child 注入 `subagent:delegation` 上下文，且 **approval 被 pin 到 `'never'`**（无论 parent 是什么 policy）。权限在启动时固定，不能从内部扩大。

两个单调性合起来 = 递归委托既不会无限递归，也不会越权。

## 两种 child

| 类型 | 是什么 |
|---|---|
| **one-shot** | `start()` → 一次前台委托 + 一个结果，无续跑、无 steering |
| **continuable** | durable Session + 至多一个 process-local Activation，可跑多个 FIFO turn |

continuable 值得注意：provider 对它的参与**退化成纯 data 贡献**（只给 seed），之后 manager 拥有 identity / Agent / prompt / teardown，provider 永远看不到 child 的 Agent。这是刻意的——「这是 DATA，不是 capability」。

## 咽喉 / 最值得注意的点

- **`childSessionMeta` = 可重建的关键**：记 `cwd` / `agentPreset`（从 parent 的 **live scope chain** 读，而非 header——parent 可能在 blank-run 时切换了 preset）/ `parentSession` / `delegationDepth` / `seedLength`。漏记 preset，冷恢复会按 deployment default 重建，工具集对不上。
- **durable 身份 vs activation 契约**刻意分离：descriptor snapshot 显式字段而非 merge-extensible `AgentOptions`，并**省略 `subagentDepth`**（信任 header 的单调地板）。

## 读源码从哪入手

| 文件 | 看什么 |
|---|---|
| `packages/subagent/subagent/src/depth.ts` | 深度单调 |
| `packages/subagent/subagent/src/descriptor.ts` | durable 身份（versioned log-only 事件） |
| `packages/subagent/subagent/src/continuation.ts` | continuable 的 activation / cold resume |
| `packages/subagent/subagent/src/list-children.ts` | 三层 ladder 枚举 |
| `docs/subsystems/subagent.md` | 官方子系统文档（对照） |
