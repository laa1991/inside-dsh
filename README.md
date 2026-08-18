# Reading dsh — 给想读 DeepSeek Harness 源码的人的地图

> 这不是官方文档的转述，也不是营销号的盘点。
> 这是一个真跑过 dsh、真读过它源码的人，把自己逆向出来的结构整理成的导航图。
> 目的只有一个：让你跳过「从零逆向找路」这一步，直接站在结构上读。

## 对应版本

- **v0.1.0-rc.5**（developer preview，本地源码快照）
- dsh 快速迭代、明确声明会有破坏性变更。逐行细节可能已过时，但**结构骨架**——哪些层、哪个是咽喉、不变量守在哪——大概率稳定。

## 三块全景

dsh 由内向外分三块：

```
            对外面：api(远程BFF)  acp(自动化协议)  sdk(进程间驱动)
                        │ 复用 core + capability seams
            ┌───────────┴───────────┐
       capability seams（可插拔，三角色：SD / Provider / Consumer）
       subagent   compaction   fs   shell   sandbox   subprocess
            │
       spine（必经，唯一事实来源）
       session ─ system-prompt ─ tools ─ agent ─ agent-loop ─ llm
```

- **spine**：每次 AI 调用的必经路径。全书的中心不变量 `Model-visible ⟺ logged`（模型看到的内容，一定能从 log 重建）守在这里。
- **capability seams**：可选、可替换，换 provider 不碰 loop。
- **对外面**：把 harness 当服务 / 库 / 自动化端点暴露出去，复用上面两层。

## 怎么读这份地图

| 你的目的 | 读法 |
|---|---|
| 想理解 dsh 最核心的设计 | 先读 `01-session-log`（地基），再读 `02-subagent`（两个单调性） |
| 想写插件 / 改工具 | session → tools → capability seams |
| 想搞懂「为什么这么设计」 | 每篇末尾的「咽喉」和「不变量」标注 |
| 想读透某个模块的源码 | 读完对应地图，再读它的 deep-dive（逐文件机制） |

## 目录

### 地图 —— 概览（先读）

- [01 · session log —— 事件溯源地基](01-session-log.md)
- [02 · subagent —— 递归委托与两个单调性](02-subagent.md)
- [03 · tools —— 工具执行流水线](03-tools.md)
- [04 · compaction —— 两级压缩漏斗](04-compaction.md)
- [05 · capability providers —— 落地层能力栈](05-capability-providers.md)
- [06 · 对外面 —— api / acp / sdk](06-external-surfaces.md)
- [07 · typert —— 编译期与运行时的同一事实](07-typert.md)

### 深潜 —— 逐文件机制（读完对应地图再读）

| 深潜 | 展开自 |
|---|---|
| [session-log 深潜](session-log-deep-dive.md) | 01 · 逐函数展开事件溯源 |
| [persistence-backend 深潜](persistence-backend-deep-dive.md) | 01 · 姊妹篇，session log 怎么落盘 |
| [subagent 深潜](subagent-deep-dive.md) | 02 · 递归委托机制 |
| [tools 深潜](tools-deep-dive.md) | 03 · guarded pipeline 逐段 |
| [compaction 深潜](compaction-deep-dive.md) | 04 · 两级压缩漏斗 |
| [capability-providers 深潜](capability-providers-deep-dive.md) | 05 · 四个执行 seam 落地 |
| [external-surfaces 深潜](external-surfaces-deep-dive.md) | 06 · api/acp/sdk 逐函数 |
| [typert 深潜](typert-deep-dive.md) | 07 · TypeGraph 逐层 |
| [system-prompt 深潜](system-prompt-deep-dive.md) | spine · 模型世界观怎么组装 |
| [agent-loop 深潜](agent-loop-deep-dive.md) | spine · 每次 AI 调用怎么转 |
| [llm 深潜](llm-deep-dive.md) | spine · 最后一道闸 |
