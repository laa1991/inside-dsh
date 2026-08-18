# 01 · session log —— 事件溯源地基

> 这是读懂 dsh 的**第一站**。整个框架的中心不变量 `Model-visible ⟺ logged` 就守在这里，后面几乎每一个机制——compaction、replay、subagent 的 durable 身份、审计——都建立在这块地基上。

## 一句话

`Session` 是一份 **append-only**（只追加、不修改）的类型化事件日志，是 agent 完整交互历史的**唯一事实来源**。喂给模型的 message 历史是从它**派生**的，从不单独存储。

## 最漂亮的一刀：一份 log，三个投影

全量 log 是「事实」，但不同的人看到的是不同的投影：

| 投影 | 是什么 | 由哪些事件构成 |
|---|---|---|
| **全量 log** | 事实（append-only） | 所有 `SessionEvent` |
| **模型可见投影** | 喂给 LLM 的 message 历史 | 只有 3 个 Surface 事件：`user/message`、`assistant/message`、`tool/result` |
| **人可见投影** | UI 里看到的 transcript | 读 append-origin 事件（surface 刻意 shadow 掉 replace 覆盖的范围） |

**为什么这是核心**：只有 Surface 事件进模型上下文，其余（turn/step 边界、chunk、tool/call 的原始参数、request header 快照）都是 log-only——记在账本里，但不进模型。这一刀决定了后面所有机制怎么设计。

## Surface 的 replace：append-only 逼出来的「改」

账本只追加、不能删。那「压缩历史」怎么办？

答案是 `replace` 节点：不动旧事件，而是**追加一个 replace 节点，把旧区间在投影里遮住**。compaction 就是靠它——log 永远 append-only，summary 只是 replace 节点。

- `SurfaceOp = 'append' | {op:'replace', start, end}`
- replace **可逆 + 可审计**（被遮住的原文还在账本里，比「删」更强）
- 这是「改历史」的 dsh 式解法：**不删，只遮**

## 投影是纯代码，不是 LLM 调用

`deriveMessages` / `foldSurface` 是确定性的循环（append 就加一条、replace 就换区间），不调模型。贵的是写摘要（压缩时调一次 LLM），便宜的「摆位置」是每次发请求前增量做。

## 咽喉标注

- **`deriveMessages()`** 是「模型可见内容」的**唯一咽喉**——所有进模型请求的内容都从这里过。它 cached（每节点投影一次）+ frozen（无法改写历史）。
- 不变量 `Model-visible ⟺ logged` 有独立 enforcement：用 fresh Session 独立重建请求，与 live cache 对比（cache 不能自证）。

## 读源码从哪入手

| 文件 | 看什么 |
|---|---|
| `packages/core/session/src/types.ts` | `SessionEvent` 的真 discriminated union + `seq`/`time`/条件 surface 字段 |
| `packages/core/session/src/index.ts` | `append()` 的 snapshot→validate→freeze→publish 时序 |
| `packages/core/session/src/surface.ts` | Surface 投影 + replace 机制 |
| `docs/subsystems/session.md` | 官方子系统文档（对照） |
| `docs/subsystems/persistence.md` | 持久化（姊妹问题：flush / 后端 / 崩溃恢复） |

## 值得注意的细节

- **版本 refusal**：`SESSION_FORMAT_VERSION = 0`；读到不认识的、非 `ignorable` 的事件 → **refuse 而非静默跳过**（宁 over-refuse，不静默 resume 一个被掏空的 session）。
- **fork / resume / replay**：`ctx.sessions.create(id, {seed})` 是低层原语；fork 选边界，若 prefix 结束在一个 open turn 内则 reject（不静默 clip）。
- **崩溃恢复**：open `turn/start` 没有 `turn/end` → 不 truncate，合成 `turn/end {reason:'interrupted'}`，保留中断前的 durable 事件。
