# 04 · compaction —— 两级压缩漏斗

> compaction 压缩的对象是「模型上下文 token」，不是「账本存储」。账本里的冗余是「一次付、永久赚」，模型 token 才是「每次付、要压 99%」。

## 核心洞察：append-only 逼出 replace 设计

账本只追加不删，压缩不能「删历史」，只能**追加一个 replace 节点，把旧区间在投影里遮住**。这比「删」更强：删除只能「少」，replace 还能**可逆 + 可审计**（被 shadow 的原文仍在账本里）。

## 两级漏斗：先免费，后付费

| 路径 | 手段 | 成本 | 场景 |
|---|---|---|---|
| ① 免费裁剪 `ctx.toolResultPruner` | 确定性 head/middle/tail | 零 LLM | 单个 tool result 超长 |
| ② 付费摘要 compaction-basic | 调一次 LLM 浓缩 | 一次调用 | 历史整体太长 |

压力触发 → 先跑 ① → 重计量 → 缓解则**跳过 ②**（省那次 LLM 调用）。

## 摘要压缩（调模型）的关键点

- **落地校验**：摘要 token ≥ 被 shadow 原文 → **拒绝**（`summary is not smaller`）。压缩必须真省 token。
- **不递归**：压缩调用本身是独立一次 `ctx.llm.stream()`（`purpose: 'compaction'`），绕过 agent-loop。
- **复用 KV cache**：压缩指令 append 成 final user message（非独立 system prompt）→ 前缀和正常请求逐字节一致。

## 免费裁剪（不调模型）

- 确定性 head/middle/tail（默认 threshold 8192 / head 4096 / tail 1024 码点），replace 保留完整 event data 只改 content。
- **shadow-price 事件**：每次 replacement 前同步 append `compaction/prune`（记 shadowedTokenCount），消费者只读不记、无状态减法。

## 读源码从哪入手

| 文件 | 看什么 |
|---|---|
| `packages/compaction/compaction/src/index.ts` | 三动词 + 锁 |
| `packages/compaction/compaction-basic/src/summarizer.ts` | 摘要 + KV cache 复用 |
| `packages/compaction/compaction-tool-result-pruner/src/index.ts` | 免费裁剪 |
| `docs/subsystems/compaction.md` | 官方子系统文档（对照） |
