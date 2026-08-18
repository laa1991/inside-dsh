# 05 · capability providers —— 落地层能力栈

> 一条**自底向上的能力栈**，每一层只对自己的事实负责：

```
fs        文件系统 seam（原子文本操作 + 观察策略）
  ↑ 共享同一执行世界
shell     bash 执行 seam（resolve/run/start）
  ↑
sandbox   进程约束 seam（wrap argv 到文件效果策略）
  ↑
subprocess 进程树原语 seam（spawn/spawnTerminal）  ← 最底层
```

## 每层一句话

| 层 | 职责 | 关键约束 |
|---|---|---|
| **subprocess** | `spawn`/`spawnTerminal`/`resolveExecutable` | argv 永不被 shell 解释；树级终止是唯一动词；`done` 只报 exit facts 不做 cause 分类 |
| **shell** | `request → resolve() → spec` | `ShellRunResult` 的 timedOut/aborted/signal/exitCode 各自独立字段 |
| **sandbox** | `confine(argv, policy)` 只 wrap argv 不执行 | **静默不约束的 passthrough 违法**（fail-closed） |
| **fs** | policy 是**事件门不是 service** | 文件 IO 无超时（本地 syscall 无法 kill in-progress fsync） |

## 两条跨层洞察

1. **共享执行世界**：fs 和 subprocess 共享同一执行世界，`fs.processPath(target)` 返回「subprocess 能打开的绝对路径」——这是「把 fs/subprocess 指向远程沙箱，Bash/PTY/LSP 一起跟着换」的机制本体。
2. **分层正交责任**：subprocess 不分类 cause（bash executor 分类）、sandbox 不执行（consumer 执行归因）、fs policy 是事件门不是 service。

## 读源码从哪入手

| 文件 | 看什么 |
|---|---|
| `packages/subprocess/subprocess/src/` | 进程树原语 |
| `packages/shell/shell/src/` | request/spec split + 结果四字段 |
| `packages/sandbox/sandbox/src/` | confine 只 wrap + fail-closed |
| `packages/fs/fs/src/` | 事件门（write-intent / edit-intent / observed） |
| `docs/subsystems/{filesystem,shell,subprocess,sandbox}.md` | 官方对照 |
