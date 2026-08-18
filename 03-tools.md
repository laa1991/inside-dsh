# 03 · tools —— 工具执行流水线

> `ctx.tools` 是 spine 的「行动」半（session 是「记」半）。先说清一个关键判断：**tools 是 core，不是 seam**——它没有 provider、不可替换；工具消费的是 `ctx.fs`/`ctx.shell` 这些 seam，而不是「实现」一个「工具 seam」。

## 一句话

`defineTool` 一次声明，把一个工具调用拆成四个可单独替换的面；`execute` 走一条三阶段的调度流水线。

## 四个面

| 面 | 字段 | 性质 |
|---|---|---|
| 定义面 | `name`/`description`/`parameters` | `schemas()` 显式 allowlist 投影，执行/超时/并发标记绝不泄漏 wire |
| 执行面 | `execute(args, exec)` → canonical value | body 只产出事实 |
| 输出契约 | `output: { schema, render, presentationMeta }` | value 强制过 schema；render/meta 是两个纯函数投影 |
| 呈现面 | `presentCall`/`presentResult` | render-intent union，纯函数、可 replay |

## 「一个 value，三个投影」（session 账本哲学在 tool 层的镜像）

`execute` 返回 canonical `value`（lossless JSON），投影成两层入 durable：

- `render` → `content`（模型看）
- `presentationMeta` → `meta`（UI 看）
- `value` 本身 execution-local，**不入 durable**

**replay 能重建 presentation，重建不了 canonical value**——这是刻意的分离。

## scheduler 三阶段

```
tool/call(logged)
 ├ prepare   准入（allow/deny/ask waterfall + 单调 guards）
 ├ dispatch  执行（around-dispatch timeout/retry）
 └ finalize  落地（归一化 → finalizeContent → tools/result 冻结）
```

两个硬约束值得注意：

- guards **只能 deny，不能 force-allow**（单调）
- `isConcurrencySafe(args)` **fail-closed**——只有 exact `true` 才 parallel

## 顺序轴 × 并行轴正交

执行拆成两个正交轴：**顺序轴**（policy / guard / result commit / result context 必须按模型调用顺序）+ **并行轴**（body dispatch 可 overlap，bounded rolling pool）。用「连续提交」（`committed` 只按连续 model-order 槽位推进）缝回去。

## 咽喉标注

- **render-intent union** 是「呈现面」的唯一咽喉——soft-validate 后 fallback generic，replay 任意旧参数不 throw。
- **`Arguments cannot be rewritten`** 是「改得动」的真正边界（history / audit / UI / execution 一致）。

## 读源码从哪入手

| 文件 | 看什么 |
|---|---|
| `packages/core/tools/src/index.ts` | `defineTool` + ToolRuntime 四张贡献表 |
| `packages/core/tools/src/schema.ts` | json-schema enforced 子集 + stack-safe walk |
| `packages/core/agent-loop/src/tool-calls.ts` | 调度：顺序×并行正交 + 连续提交 |
| `docs/subsystems/tools.md` | 官方子系统文档（对照） |
