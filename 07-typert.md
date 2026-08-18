# 07 · typert —— 编译期与运行时的同一事实

> dsh 地图几乎全在**运行时**；typert 是唯一讲「编译期怎么把类型变成代码」的维度——一份「类型图」同时喂编译期 RPC 代码生成和运行时 schema 注册表。

## 四包分工

| 包 | 职责 | 形态 |
|---|---|---|
| `protocol` | 轻量协议（decorator / InvocationDescriptor / lookup） | 零依赖 |
| `generator` | 源类型树 → `TypeGraph` → 产物 | 构建期库 |
| `registry` | 运行时反射 + schema + lookup | `ctx.typert` |
| `loader` | 发现 Loader 条目、注册生成的宿主产物 | 用 `ctx.loader`+`ctx.typert` |

## 核心机制

- **「类型图」= 编译期分析的中间表示**：generator 先把源类型树转成独立于编译器的 `TypeGraph`；emitter 只吃 TypeGraph，不碰 AST / typechecker。同一 TypeGraph 喂多个 emitter（host / remote-client / client / cordis-catalog），每个 emitter 是纯函数——「类型事实提取一次，多产物投影」。
- **双用锚点 = canonical `typeSymbol`**：编译期用它生成 Zod codec，运行时 registry 用同一 key lookup schema。一致性不靠对象 identity，靠「同一 symbol key + 同一生成模型 + wire 行为」。
- **lookup = 「wire 上只有 ID，Host 上才有活对象」**：`Agent` 等复杂对象不过 wire，`TypertLookupMap` 声明 wire identity，provider resolve id → 活对象。稳定 wire 声明在 resolver 卸载后保留 → 不把 wire 值降级当普通 JSON（fail-closed）。

## 读源码从哪入手

| 文件 | 看什么 |
|---|---|
| `packages/typert/protocol/` | 轻量协议 |
| `packages/typert/generator/` | TypeGraph IR + 双模式 analyzer/emitter |
| `packages/typert/registry/` | 运行时注册表 |
| `packages/typert/loader/` | 发现 + 注册 |
| `docs/subsystems/typert.md` | 官方对照 |
