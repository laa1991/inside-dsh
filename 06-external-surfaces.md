# 06 · 对外面 —— api / acp / sdk

> 三个「对外」面都在 spine 之外，边界明确：把 harness 当服务 / 库 / 自动化端点暴露出去，复用 core + capability seams。

## 三个面

| 面 | 是什么 | 关键点 |
|---|---|---|
| **api** | Remote API 层（remotes→gateway→connection→webserver） | 用 **Typert** 做编译期 RPC 代码生成；复杂对象不过 wire，用 `TypertLookupMap` 声明 wire identity |
| **acp** | Agent Client Protocol server | 是 **interoperability transport，不是 presentation 层**；与 subagent-acp（client）同协议双向汇合 |
| **sdk** | out-of-process runtime SDK | caller 提供 runtime executable + cordis.yml，sdk 不 create/configure/build/launch 项目 |

## 读源码从哪入手

| 文件 | 看什么 |
|---|---|
| `packages/api/` | 四段 carrier |
| `packages/acp/` | ACP server |
| `packages/sdk/` | 进程间驱动 |
| `docs/api-gateway.md` | 官方对照 |
