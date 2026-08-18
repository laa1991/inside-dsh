# capability provider 落地层 deep-dive

> 本文挖「四个 capability seam 的 Service Provider 落地实现」——即 [05-capability-providers.md](./05-capability-providers.md)「落地层（fs / shell / subprocess / sandbox）」。它回答的问题是：**一个抽象 seam（SD 契约）怎么在真机器上落地，落地时每层划清了哪条「只对自己的事实负责」的边界。**
>
> 与另外两份 deep-dive 的分工：
> - [subagent-deep-dive.md](./subagent-deep-dive.md) = subagent 协作层（谁 spawn 谁、谁 fork 谁、谁消费）；
> - [compaction-deep-dive.md](./compaction-deep-dive.md) = 上下文压缩层（锁即时间点、影子价格、两阶段提交）；
> - **本文 = 四个执行 capability（进程 / shell / 文件 / 沙箱）的落地栈**。
>
> 阅读前提：SD 契约层（`dsh-subprocess` / `dsh-shell` / `dsh-sandbox` / `dsh-fs` 四个 `Service` 抽象）已在 [05-capability-providers.md](./05-capability-providers.md) 前半段讲清，本文默认你已了解 `SubprocessRuntime` / `ShellExecutor` / `SandboxProvider` / `FileSystem` 这四张抽象面。

---

## §1 四层堆栈：自下而上的依赖与「事实所有权」

四个 capability 不是平行的，是一条**自下而上的栈**：

```
fs（文件事实 + 事件门）
 └─ sandbox（confine 只 wrap argv，不执行）
     └─ shell（执行 + 首因分类）
         └─ subprocess（进程事实，最底层原语）
```

依赖方向是**单向向上的**：`dsh-fs-sandbox` 继承 `dsh-fs-local`（读路径原样继承，只在写路径加 policy 栅栏）；`dsh-bash-sandbox` 继承 `dsh-bash-local`，通过 `ctx.sandbox.confine()` 把自己要 spawn 的 argv 包一层；`dsh-sandbox-local` 通过 `ctx.subprocess` 概念上的 `spawnSync` 做 probe、通过 spawn 语义做 runner；`dsh-subprocess-local` 是最底层，直接 `node:child_process`。

**这条栈的核心纪律是「每层只对自己的事实负责，不越界分类」**——这是本文最重要的一个洞察，四个 seam 各有各的「事实」和「非事实」：

| 层 | 它对什么事实负责 | 它**拒绝**对什么负责（推给谁） |
|---|---|---|
| subprocess | 进程退出事实：`exitCode` / `signal`，**仅此而已** | 超时 / 取消 / 命令没跑 的分类 → 推给 caller（shell） |
| shell | 执行分类：`timedOut` / `aborted` / `exitCode` / `signal` 的首因 | 文件写没写进去 → 推给 fs；denial 是「命令跑了但被拒」→ 自己分类但要结构化 |
| sandbox | confine：wrap 出一个 `ConfinedArgv`（argv + 该 wrap 的 enforcement/denial/runner-failure 事实） | **不执行**（caller spawn）；不分类（那是 shell 的事） |
| fs | 文件事实：`version`、`before/after` diff basis、targetKey 身份 | policy 是「事件门」不是「服务」；kernel 级隔离 → 推给 shell 的沙箱 |

这个表是全文的地图。下面每一节展开一层，把「这条边界具体长什么样」讲透。

---

## §2 subprocess 落地层：`SubprocessRuntime` 的最底层原语

文件：`packages/subprocess/subprocess-local/src/{index,spawn,terminal,process-inspector}.ts`

### 2.1 三个动词，各有各的「无默认」

`LocalSubprocessRuntime extends SubprocessRuntime` 实现三个抽象动词，语义被注释钉死：

- `resolveExecutable(cmd, opts)` —— 只做「找到可执行文件」，**不 spawn**。规则：绝对路径 + 已验证存在 → 直接用；裸名 → 走 PATH；**带分隔符的相对路径直接拒绝**（`./foo` 不隐式转成 cwd 下查找——「隐式」是这个 seam 的敌人）。
- `spawn(spec)` —— 全显式的 `SubprocessSpawnSpec`，**没有一项有默认值**：`argv` / `cwd` / `stdio` / `graceMs` / `signal` / `env` 全部必填。调用者想用哪个 disposition 就得显式写。
- `spawnTerminal(spec)` —— 交互式终端，返回 `SubprocessTerminalHandle`（`write` / `inspectForeground` / `signalForeground` / `terminate`）。

「全显式无默认」是这个 seam 的核心气质：一个 harness 的底层进程原语**不能替上层猜**「这个命令要不要超时、超时多少、在哪个目录跑、要不要继承环境」。默认值是隐式契约，隐式契约在插件架构里就是「每个 consumer 各自猜」，猜出来的分歧就是 bug。

### 2.2 `argv` 永不被 shell 解释

`spawn` 的 `argv` 是**数组**，直接交给 `child_process.spawn(argv[0], argv.slice(1))`，中间没有任何字符串拼接再 `sh -c` 的路径。这意味着「注入」在 subprocess 层天然不存在——`shell` 层才是那个**主动**把整条命令串拼进 `bash -c` 的地方（见 §3），而不是 subprocess 层「不小心」拼的。

### 2.3 树级终止是唯一的终止动词

`SubprocessHandle.terminate()` 只做一件事：**树级终止**——`SIGTERM` → 等 `graceMs` → 仍未退则 `SIGKILL`，作用于整个进程组（不是单个 pid）。没有「杀单个子进程」「只杀孙子」的动词。这是刻意收窄：**终止的语义只有「整棵树」一种**，调用者不能（也不需要）表达更细的粒度——更细的粒度意味着 harness 要去理解进程树的内部结构，那就越界了。

### 2.4 `done` 只报退出事实，不报「为什么退」

`SubprocessOutcome` 只有两个字段：`exitCode: number | null` 和 `signal: NodeJS.Signals | null`。**没有 `timedOut`、没有 `aborted`、没有 `killed` 分类**。进程「怎么死的」——是超时、是被取消、还是自己退的——**由 caller（shell 层）去归类**，因为只有 caller 知道它当初设了什么 `graceMs`、什么 `signal`、有没有 deadline。subprocess 层看到的是一个「退出码为 X 或被信号 Y 杀掉」的裸事实，它拒绝把这个裸事实解释成任何带语义的结论。

> 这是「事实所有权」最纯粹的一例：**裸事实（发生了什么）和分类（这意味着什么）必须分层**。底层报裸事实，上层做分类。如果底层硬要分类，就等于底层在替所有上层预设了「哪些 exitCode 算超时」，一旦某个上层有不同语义，底层就错了。

### 2.5 OutputCollector：有界尾保留 + 可选全量溢出

文件 `spawn.ts` 里的 `OutputCollector` 类。核心机制：

- **尾保留（tail-keep）**：内存里只留最后一小段输出（错误和最终结果通常簇拥在末尾），超出部分丢弃内存副本。
- **可选全量溢出（spill file）**：当调用者要求「完整输出」时，把完整流写到磁盘溢出文件；否则只留 tail。
- **溢出文件的安全创建**：`open(spillPath, 'wx', 0o600)` —— `x` 是 O_EXCL（文件必须不存在，防符号链接预埋），`0o600` 是 owner-only，**随机后缀**防猜名。三件套一起，才敢往一个可预测目录写流。
- **溢出丢弃**：若溢出文件写超 `maxSpillBytes`，直接 `unlink` 丢弃溢出，内存 tail 仍在（宁可不给完整输出，也不无限占磁盘）。

### 2.6 树活性 / PID 复用防护

这是 subprocess 层最硬核的一块，直接对应「进程死了但 PID 被复用」这个经典竞态：

- `treeAlive(pid)`：用 `kill(-pid, 0)`（进程组探测）判断整棵树还活着；在 Linux 上还要额外做 **zombie 检测**（`linuxProcessGroupHasLiveMembers` 读 `/proc`，把状态在 `Z`/`X`/`x` 的僵尸进程排除——僵尸进程对 `kill -0` 仍返回「活着」，但已经不算 live member 了）。
- `observeTreeExit(pid)`：**单例观察者**，第一次确认「整棵树已死」后，就把这个 pid 标记为「永久不再发信号」的边界。这是防 PID 复用的关键：如果树死了之后 pid 又被复用成别的进程，观察者**不会**再对这个 pid 发终止信号（避免误杀复用者）。「第一次确认死亡」是不可逆的（no-more-signals boundary）。
- `ProcessIdentity`（terminal.ts）：terminal 的 teardown 用 `{ pid, started }` 双元组标识根进程，`started` 来自 `/proc/pid/stat` 第 19 字段（进程启动时刻）。当根进程死后 pid 被复用，`started` 不同 → 识别出「这不是原来的根」→ **不会**对复用后的进程做 teardown 升级。

### 2.7 process-inspector：跨平台进程内省

`ProcessInspector` 接口做三件事，Linux 走 `/proc`，macOS 走 `ps`：

- `parseProcStat`：解析 `/proc/pid/stat`——注意 comm 字段**带括号**，里面可能含空格/右括号，所以不能按空格 `split`，要找到第一个 `(` 和最后一个 `)` 来剥出 comm。这是个著名的坑（进程名含 `)` 会破坏 naive 解析）。
- `linuxProcessGroupHasLiveMembers`：遍历 `/proc/pid/task/*`，读每个线程的 state，非 `Z`/`X`/`x` 才算 live。
- `isStdinWaiting`：Linux 读 `/proc/pid/task/tid/syscall` 找阻塞在 `select`/`poll`/`epoll` 上的 fd，再去 `/proc/pid/mem` 读对应 fd set 判断 stdin 是否在等待集合里；macOS 退回 `ps`。用途：判断一个终端前台进程是否「正等着读 stdin」——决定 `signalForeground` 要不要发 SIGINT。

---

## §3 shell 落地层：`ShellExecutor` 的执行与「首因分类」

文件：`packages/shell/bash-sandbox/src/{index,helpers}.ts`、`packages/shell/shell-env/src/index.ts`、`packages/shell/shell/src/render.ts`（bash-local 的 resolve 语义见 SD 层）

### 3.1 request → resolve → spec：显式 > 隐式

shell 层的 `ShellExecRequest`（可选字段：`workdir` / `timeoutMs` / `stdin` / `env` / `dshEnv` / `sandboxPolicy`）经过 `resolve()` 变成 `ShellExecSpec`（**全必填**）。这一步把「调用者没说清的部分」用部署默认或空值**显式地**补全。

这里的关键不是「有默认值」，而是**默认值被提前到 resolve 这一步显式固化，而不是在 spawn 深处临时猜**。resolve 之后，`run(spec)` 拿到的 spec 不再有任何隐式，可以放心地「spec 说什么就执行什么」。

### 3.2 `ShellRunResult`：四个互斥字段的首因分类

`ShellRunResult` 有四个**互相独立**的字段：`timedOut` / `aborted` / `exitCode` / `signal`。它表达的不是「进程死没死」，而是「**这次执行的首因是什么**」：

- 正常退出 → 只有 `exitCode`；
- 被信号杀 → 只有 `signal`；
- 超时 → `timedOut: true`（首因是 deadline，进程是被 harness 掐死的，`exitCode` 无意义）；
- 取消 → `aborted: true`。

首因分类来自 timeout-deadline 库（一个独立的 deadline 时钟），而不是 shell 层自己猜。**这就是 §2.4 说的「上层做分类」的落地**：subprocess 报裸 `exitCode`，shell 层用 deadline 知识把「裸 exitCode 137」升级成「首因 = 超时」。

### 3.3 `run` 的 reject 语义：只有基础设施故障才 reject

`ShellExecutor.run()` 的契约是**不对称的**：

- 非零 exit / 超时 / abort → **resolve**（作为结果字段返回，不 reject）；
- 基础设施故障（spawn 失败、runner 根本没跑起来）→ **reject**。

这个不对称极其重要：一个「命令成功跑完但返回了非零」不是异常，是**正常的结果**，不该走异常路径；只有「命令压根没跑」才配 reject。它把「命令失败了」（业务结果）和「执行失败了」（基建故障）切开。

而 `start()`（后台执行）**永不 reject**：spawn 失败也 settle 成 `killed`（一个带 `runnerFailed` 标记的 ShellProcess），因为后台进程的调用方拿到的是一个「进程对象」，不是同步结果——它需要这个对象活着才能去 `kill` / 读输出，所以失败也要封装成「一个已经死了的进程对象」，而不是抛异常把调用方晾在半空。

### 3.4 SandboxBashExecutor：confine 只 wrap argv

`SandboxBashExecutor extends LocalBashExecutor`，它**只加了一件事**：在执行前把 `['bash', '-c', command]` 交给 `ctx.sandbox.confine(argv, policy)` 包一层，然后用包出来的 argv 去 spawn。

- `danger-full-access` 模式 → 直接 `super.run()`，不 confine（confine 本身就是「包一层限制」，全访问 = 不包）。
- 其他模式 → `confine(['bash','-c',command], policy)` 得到 `ConfinedArgv`，然后 `runArgv(spec, confined.argv)`。

关键：**confine 返回的是一个新 argv（`[bwrap, ...profile, '--', 'bash', '-c', command]` 这种），而不是一个「会自己 spawn 的沙箱对象」**。沙箱 provider 不 spawn（见 §4），shell 层才是那个 spawn 的人。这个「wrap 和 spawn 分离」是 sandbox 和 shell 之间最干净的边界。

### 3.5 runner-failure 压过 denial（命令没跑 > 命令被拒）

`helpers.ts` 的分类器是本层最精妙的部分，四件套：

- `isRunnerSpawnFailure(error, argv[0], workdir)`：判断「spawn 报的 ENOENT/EACCES」是不是** runner 本身没跑起来**（而不是命令没跑起来）。三个条件同时成立才算：code 是 ENOENT/EACCES、`error.path` 精确等于 `argv[0]`（runner 的路径）、workdir 独立可进（`isUsableWorkdir`，排除「workdir 都进不去」的混淆）。workdir 是**分类时**才检查的（不是 spawn 时原子检查）——注释明确承认这是 TOCTOU，但「并发替换 workdir 只会改变归因，不会导致一次未受限执行」。
- `classifyRunnerFailure(exitCode, stderr, rules)`：判断「runner 跑起来了，但拒绝了它的 profile，命令没执行」。条件是：非零退出 + 可选 exit-code 门（`allowedExitCodes`）+ stderr 某一行命中 `fatalSignatures`，且这行**不是**被 `informationalLines` 精确排除的信息行。Landlock 的 `allowedExitCodes: [125]` + `fatalSignatures: ['landlock-run: ']` + `informationalLines: ['landlock-run: partial enforcement (older Landlock ABI)']` 是范例——它知道「这条信息行不是失败」，所以即使它含关键字也不误判。
- `classifyDenial(result, signatures)`：命令**跑起来了**，但被内核拒了（read-only fs / permission denied / access is denied），stderr 命中 `denialSignatures`。
- `matchesSignature`：大小写不敏感的 stderr 子串匹配（Windows 内核的错误方言是大小写混杂的）。

**三者的优先级是硬性的**：`runner failure > denial`。因为「命令没跑」和「命令跑了但被拒」是根本不同的两个事实，而 denial 的 stderr 可能恰好含有 runner 失败的关键字。代码里 `run()` 先查 runner failure（命中则抛 `SandboxUnavailableError`，命令没跑），再查 denial（命中则标记 `denied`，命令跑了）。

### 3.6 per-process 事实：为什么不能用一个「最新 wrap」

`SandboxBashExecutor` 里有个 `processFacts = new Map<ShellProcess, {...}>`，把每个后台进程的 confinement 事实（mode / enforcement / denialSignatures / runnerFailureRules / runnerProgram / workdir）**按进程存**，settle 时 `onProcessDone` 按进程取出、用完即删。

为什么要 per-process 而不是「存一个 latest wrap」？注释给了明确理由：**「providers may vary enforcement and diagnostic dialect between overlapping calls」**——两个并发的 confined 调用可能用不同的 runner（比如一个 probe 到 bwrap、另一个 landlock），或不同模式（一个 read-only 一个 workspace-write）。如果只存「最后一次 wrap 的事实」，那么 A 进程 settle 时可能拿着 B 进程的 denialSignatures 去分类 A 的 stderr，**把 A 的失败分到 B 的方言上**。per-process Map 让每个进程的 settle 分类都用它自己被 confine 时的那份事实。

### 3.7 shell-env 命名空间所有权：注册表 + 保留键 + 每 execution 重建

`ShellEnvRegistry`（`dsh-shell-env`）管理 `DSH_*` 环境变量的**命名空间所有权**：

- 内置事实（`DSH_HOME` / `DSH_SHELL='1'` / `DSH_SESSION_ID`）由注册表自己拥有；插件通过 `register(contributor)` 贡献键，注册时做**键所有权冲突检测**——两个插件贡献同一个键 → 报错（而不是静默覆盖）。
- 保留键（reserved）不可被插件占用。
- **每次 model shell 调用都重建快照**：ambient 环境里的 `DSH_*` 先被丢弃（防宿主环境污染），再由注册表快照注入。也就是「环境里的 DSH_* 只信注册表，不信 ambient」。
- `collect(execution)` 产出排序冻结的快照，值非 string 或未声明的键 → throw。

这个设计的本质：**环境变量是一个全局可写的命名空间，如果谁都能写，冲突和污染就在所难免；注册表把它变成一个「谁声明、谁拥有」的账本**，冲突在第一个命令跑之前就能检测到，而不是在某次诡异的运行时污染里。

### 3.8 render.ts：`parseExitStatus` 的反向解析

`parseExitStatus` 从渲染后的文本里恢复 `[exit code: N]` / `[killed by signal: X]` 这类 marker。因为 **replay 只保留渲染后的文本**（不保留结构化结果），所以终端要恢复「退出 pill」只能从文本反解析。解析到 marker 后会把它从 body 里**移除**——否则退出码会显示两次（pill 一次、正文里残留的 marker 一次）。

---

## §4 sandbox 落地层：confine 只 wrap，不执行，不分类

文件：`packages/sandbox/sandbox-local/src/{index,profiles}.ts`、`packages/sandbox/sandbox-policy/src/{index,session-mode}.ts`

### 4.1 `confine(argv, policy) → ConfinedArgv`：三个「不」

`SandboxProvider.confine` 是纯函数式的 **wrap**，它：

1. **不执行** —— 只返回一个新的 argv（runner 前缀 + profile 参数 + `--` + 原 argv），spawn 是 caller 的事；
2. **不分类** —— 它返回的 `ConfinedArgv` 携带 `enforcement`（full/partial）、`denialSignatures`（该 runner 的拒绝方言）、`runnerFailureRules`（结构化 RunnerFailureRule），但**不**判断「这个命令会成功还是被拒」——那是 shell 层 settle 时用这些事实去算的；
3. **不静默 passthrough** —— 平台没有可用 runner 时，**抛 `SANDBOX_UNAVAILABLE`**（fail-closed），而不是「原样返回 argv 让命令裸跑」。**「未受限执行」是这个 seam 的绝对红线**。

`ConfinedArgv` 携带 `denialSignatures`（后端特有的拒绝方言，比如 bwrap 的 `read-only file system`、Windows ACL 的 `access is denied` / `access to the path` / `permission denied`）和 `runnerFailureRules`（结构化的 `RunnerFailureRule`），这两样是「把后端的事实交给 shell 层去分类」的**接口**——sandbox 层知道每个后端的方言，但拒绝自己下结论。

### 4.2 平台 runner 链：先按平台选，再 probe 仲裁

`PLATFORM_CHAINS` 把每个平台映射到一个**有序候选链**：

```
linux:  ['bwrap', 'landlock']
darwin: ['seatbelt']
win32:  ['windows-acl']
```

选择规则是「**先按平台，再 probe**」——注释强调这个顺序：**probe 是仲裁，不是重新验证一个没有替代品的选择**。所以：

- 链里只有一个候选（darwin 的 seatbelt、win32 的 windows-acl）→ **直接选中，不 probe**（`STATIC_ENFORCEMENT` 给一个静态 enforcement 声明）。probe 的价值只在「有多个候选要排序」时存在。
- 链里有多个（linux 的 bwrap + landlock）→ 按顺序 probe，第一个「能用」的胜出。

每个 rung 的 probe 是**功能性的**（不是「二进制在不在」）：bwrap probe 是 `bwrap --ro-bind / / --dev /dev --proc /proc --die-with-parent -- true` 跑成功；Seatbelt probe 是 `sandbox-exec -p <真实 read-only profile> -- true` 跑成功；Landlock probe 返回的不只是「能不能用」，还有 **enforcement 完整度**（full vs per-ABI-partial，因为老 Landlock ABI 不能完整限制）。probe 超时必须是正有限数——`assertPositiveFinite` 专门防 `spawnSync({timeout: 0})` 被 Node 解释成「无超时」的坑。

### 4.3 enforcement 的诚实性：Windows ACL 是 partial

`STATIC_ENFORCEMENT` 表里 bwrap/landlock/seatbelt 都是 `full`，**唯独 windows-acl 是 `partial`**。为什么？注释给了两个硬理由：

1. `WRITE_RESTRICTED` 的 restricting list **必须保留 Everyone**（否则进程初始化失败），而外部对象若给 Everyone 写权限，受限进程仍然写得了；
2. **NTFS hard link 能把一个已授权的 workspace 文件别名到 workspace 之外**的路径，ACL 管不住这个别名。

所以后端**诚实地**报告 partial，而不是吹嘘「完整隔离」。这个诚实直接喂给模型上下文（见 §4.5 的 `renderPolicyContext`），模型就不会误以为 Windows 下它完全被关住了。

### 4.4 profiles.ts：三种 profile 方言，共享 writableRoots

`bwrapProfileArgs` / `landlockProfileArgs` / `seatbeltProfileArgs` 各自把 `SandboxPolicy` 翻译成该 runner 的 profile 语法：

- bwrap：`--ro-bind / / --dev /dev --proc /proc --die-with-parent`，workspace-write 时再加 `--tmpfs /tmp` + `--bind <workspace> <workspace>`（把工作区从 ro 里挖出来重 bind 成 rw）。
- Landlock：`readOnly: ['/']` + `readWrite: ['/dev/null', ...(workspace-write ? ['/tmp', workspaceRoot] : [])]`。
- Seatbelt：SBPL `(deny file-write*)` + 允许 `/dev/null` + `(allow file-write* (subpath <root>) ...)`。

**关键纪律**：Seatbelt 的可写根来自共享的 `writableRoots(policy)` 函数（§4.6），所以 Seatbelt 的 kernel grant 和进程内 fs 栅栏**用同一个函数、永远不会漂移**。

### 4.5 SandboxPolicyService：session 事件作为 override 存储

`dsh-sandbox-policy` 是 **policy 的单一 owner**（`ctx.sandboxPolicy`）。它回答「当前这个 session 的文件效果模式是什么」：

- `resolve({ session, mode })` 的三级优先级：**显式批准的 mode override > session 的最后一个 `sandbox/mode` 事件 > 部署默认**。
- workspace 根 = session 的 immutable cwd（有 session 时）或 fallback root（agentless / 无 cwd session）。
- `session-mode.ts`：`effectiveSandboxMode(events)` 是**纯 fold**——从后往前扫 session 事件，返回最后一个 `sandbox/mode` 的 mode。`setSandboxMode(session, mode)` 就 append 一个 `sandbox/mode` 事件。

**override 的存储是 session log 本身**，不是外部 config。这带来三个性质（注释里都写明了）：override 靠 replay 天然存活重启、两个 session 永远看不到彼此的状态（log 是 per-session 的）、没有外部 config store 要维护。事件是 **log-only**（类似 `approval/*` 先例，不带 `surfaceOp`，不进模型 transcript）——模型上下文里写的是 policy 的**渲染文本**（`renderPolicyContext`），而不是这条原始事件。

`renderPolicyContext` 是「描述 policy 但不罗列 capability」的典范：read-only 时它明确告诉模型「**不要因为 policy 而拒绝一个需要的修改，去试试工具，看它返回的 denial/escalation 指引**」——把「policy 是地板不是天花板」这件事直接写进模型能读到的文本里。

### 4.6 writableRoots：fs 和 bash 共用的单一事实来源

`roots.ts` 的 `writableRoots(policy)` 返回 workspace-write 模式下的可写根集合 = `workspaceRoot + /tmp + tmpdir()`，canonical 化（`realpathSync.native`，失败则回退 as-spelled 保守处理）后去重；read-only 下为空。

这个函数是**跨 capability 的单一事实来源**：Seatbelt profile（kernel 层）和 fs-sandbox 的 containment 检查（进程内层）都调它。如果不共用，两个实现各自写一遍「可写根集合」，就会漂移——比如 fs 说 `/tmp` 可写、Seatbelt 说 `/tmp` 不可写，同一个操作在两条路径上得到矛盾的结果。

---

## §5 sandbox-windows-acl：Windows 的 ACL restricted-token runner

文件：`packages/sandbox/sandbox-windows-acl/src/*.ts`（12 个文件）

这是四个 seam 里**最硬核、最深**的一层——它把一个 GitHub POC（`huoyaoyuan/windows-acl-restrict-poc @ 10e4dfb`）移植成了 fail-closed 的生产实现。它在 Windows 上复刻了「文件写隔离」：bwrap/Seatbelt 用 kernel 层（mount namespace / SBPL），Windows 没有等价物，于是用 **WRITE_RESTRICTED token + 能力 SID 的 DACL 交集** 自造了一个。

### 5.1 WRITE_RESTRICTED 机制：restricting SID 交集

核心是 `CreateRestrictedToken` 的三个 flag 之一 `WRITE_RESTRICTED`（另两个 `DISABLE_MAX_PRIVILEGE` 去提升、`LUA_TOKEN` 造受限用户 token）。WRITE_RESTRICTED 的意义：**这个 token 的写访问 = 它的 restricting SID 列表里每个 SID 的写 ACE 的交集**。

于是「写隔离」被翻译成：给目录加一个**只有本 sandbox 拥有的能力 SID** 的写 ACE，然后造一个 restricting list 里含这个 SID 的受限 token。受限进程的写权限 = 各 SID 的写权限交集，能力 SID 的 ACE 只存在于「我授权的目录」上，所以进程**只能写那些目录**。

- 但「交集」也继承了其他 restricting SID 的 ambient 写 ACE——keep-alive 的 logon SID + Everyone。这就是 §4.3 说的 partial 来源：Everyone 的 ambient 写权限是必须保留的（否则 DLL init 死 0xC0000142、CNG 失败 pwsh 崩 0xE0434352），而保留 Everyone 就意味着「给 Everyone 写权限的外部对象」仍可写。
- 两个列表（read-only 的 `[logon, Everyone]` 和 workspace-write 的 `[logon, Everyone, workspace SID, temp SID]`）**共享 keep-alive 组，只差能力 SID**。`Authenticated Users` / `INTERACTIVE` / `LOCAL` 从**两个列表里都被排除**——AU 会让 CIM（WMI）不可用，且关闭了 C:\ 根树创建逃逸（standing AU ACE）；INTERACTIVE/LOCAL 关闭了 Public 树写逃逸。

### 5.2 双 SID 能力：确定性的 workspace SID + 随机的 temp SID

`workspace-sid.ts` 派生出两个能力身份：

- `workspaceWriteSid(workspaceRoot)` = `sha256(canonicalPath)` 前两个 uint32 各 `% (2**30-1) + 1`，拼成 `S-1-4-<first>-<second>`。**确定性**：同一个 workspace 永远同一个 SID（跨 session、跨 server 重启、跨调用）。这是「workspace ACE 复用」的前提。
- `tempWriteSid(tempDir)` = `sha256('temp\0' + tempDir)` 同样算法，但**第三 subauthority 固定为 1**（`S-1-4-x-y-1`），域分离 workspace SID（两个 subauthority）和 temp SID（三个）。

为什么 temp 要用独立 SID？注释给了直接理由：**workspace SID 是共享的（同 workspace 的所有 session 用同一个），如果 temp 也共享这个 SID，兄弟 session 就能用 workspace 能力进入彼此的 temp 树**。所以 temp 目录每个 session 一个随机路径 + 独立 SID。

SID 字符串本身不是秘密（注释明说），它的权力**完全由命名它的 ACE 定义**——ACE 只在 workspace 树和该 session 的私有 temp 上存在。

### 5.3 站立 workspace ACE（跨 session 复用缓存）vs 可撤销 temp ACE

`grant.ts` 的 `AclWriteGrant` 把路径分成两类：

- **standing paths**（workspace 根）：ACE 是「跨 session 复用缓存」，**dispose() 永不撤销**。因为一旦撤销，下一个 session 就要**重新 propagate 整棵树**（eager inheritance，大 workspace 上要几分钟）。不撤销，则下次 provision 命中「exact-ACE skip」（见 5.4）。
- **revocable paths**（private temp）：ACE **可撤销**，dispose() 撤销它——一个 inheritable ACE 绝不能活得比它 session 的 temp 目录久。

`sandbox-local` 里的 `LocalSandboxProvider` 持有一份 `workspaceGrants`（per workspace 的 standing grant，server 生命周期内复用）和 `tempCapabilities`（per session/workspace pair 的 revocable grant，provider dispose 时撤销 + 删目录）。materialize 是 **fail-closed** 的：temp grant 半途 materialize 失败，先把已加的 ACE 撤销、目录删掉，再把错误抛出去（AggregateError 聚合主错误 + 清理错误）。

### 5.4 exact-ACE skip：把 O(N) 的 propagate 变成 O(1)

`acl.ts` 的 `grantWrite` 是 **read-merge-write**：读目录当前显式 DACL，若已经有一个**精确等于**我要加的 ACE（Allow ACE + OI|CI 继承 + `GRANT_MASK` + 能力 SID），就**跳过 SetNamedSecurityInfoW 的 apply**——因为 apply 会触发 eager inheritance，把相同的 ACE 重新 propagate 到整棵树的每个子对象（大 workspace 上几分钟）。

`hasExactGrant` 逐字段比对 ACE（用 koffi 的 bounded offset 读，**不 memcpy、不做指针算术**），因为 ACE 的 SID 是 **inline 的**（嵌在 ACE 里，不是指针），读一个指针地址去 `EqualSid` 会读到垃圾（注释说「verified by gdb」）。任何「看起来 implausible」的 ACL 头（size < 8 或 > 1MB、aceSize 越界）都读作「没有 exact grant」，回退到 merge-apply 路径——**宁可多 apply 一次，也不在有歧义的二进制结构上做 unsafe 读**。

`grantWrite` 和 `revokeWrite` 都跑在 `withPathLock` 下——一个 per-path 的 `LockFileEx` 独占锁（锁文件路径 = `sha256(lowercased path)` 前 16 hex，放在 `GetTempPathW()\dsh-acl-locks\` 下）。因为 grant 是 **get-merge-set**（读当前 DACL、合并、写回），并发 sandbox 实例若不串行会互相 clobber 对方的 ACE。锁文件创建用 `OPEN_ALWAYS` + shared read/write **但 not delete**（可删除的锁文件能被另一个进程删掉重建，导致两个进程「持有同一把锁」）。

### 5.5 default DACL grant：piped stdio 的 pass-2 死结

`token.ts` 的 `setTokenDefaultDaclGrant` 解决一个极其隐蔽的问题：受限 token 的 default DACL **继承自用户**，只命名用户的 ambient SID，**不含任何 restricting SID**。于是受限进程创建的每个**新对象**（匿名 stdio 管道、sync 对象）的 DACL 都过不了写 pass-2 检查 → `ERROR_ACCESS_DENIED` → Node 表面是 `spawn EPERM` → **每个 piped-stdio 的孙子进程 spawn 都失败**。

解法：往 token 的 default DACL 合并一个 **restricting SID 的 full-access ACE**（private temp SID 优先，其次 workspace SID，read-only 用 Everyone）。这样「新对象自己的 DACL」能过 pass-2，而「新对象能否被创建」仍由父对象（目录）的 DACL 门控——文件还是只能在授权的树里创建，但管道能建了。**选 temp SID 优先**是为了防止一个 session 的 temp 树里的 default-DACL 对象拿到共享的 workspace 能力。

### 5.6 runner：argv 前缀包装 + 稳定契约 + 双模式

`runner.ts` 是被 spawn 的 **runner 进程**（argv 前缀 `[node, runner.js, '--workspace', <dir>, '--temp', <dir>, '--mode', <mode>, ['--write-sid', .., '--temp-write-sid', ..], '--', <argv...>]`）。它：

- 创建受限 token，把包装后的 argv **以 caller 的 stdio inherit** 方式 spawn（bytes 直通），mirror child 的 exit code，退出时撤销 temp grant（workspace ACE 站着）。
- **seam-managed 模式**（传了 `--write-sid` / `--temp-write-sid`）：caller 已经 materialize 好了 ACE 并自己拥有撤销权，runner `manageDacls: false` **既不 grant 也不 revoke**。
- **standalone 模式**（没传 SID pair）：workspace-write 把 `--temp` 当 ROOT，自己 `mkdtemp` 一个随机私有子目录、派生 temp SID、child 退出后删掉。
- **两种模式都重写自己环境的 TMP/TEMP** 到私有目录再 spawn（child 继承这个 block）。为什么用 `SetEnvironmentVariableW` 而不是显式 environment block？注释给了实证：**通过 koffi 传显式 block 到 `CreateProcessAsUserW` 会撞 `ERROR_INVALID_PARAMETER`**（`lpEnvironment` 必须 NULL）。

**失败契约**：runner 侧的每个失败（坏参数、缺目录、token/grant/spawn 错误）都 `stderr` 打一行 `windows-acl-run: <detail>` 然后 exit **127**。这正是 §3.5 里 `RUNNER_FAILURE_RULES['windows-acl'] = { allowedExitCodes: [127], fatalSignatures: ['windows-acl-run: '] }` 的对应物——**exit-gated**（`allowedExitCodes: [127]`）是为了防「受限命令恰好打印了签名」被误判成「runner 失败」。child **永不 unrestricted spawn**（fail-closed 的最后一道闸）。

exit code mirror 是 full-width 的（注释实证：child 退出 NTSTATUS `0xC0000005` → `GetExitCodeProcess` 读回 uint32 `3221225477` → `process.exitCode = 3221225477` → parent 的 `spawnSync.status` 观察到的就是 `3221225477`），PowerShell 的 `$LASTEXITCODE` 和 cmd 显示的是有符号视图 `-1073741819`，但**链路上没有任何截断或 masking**，所以不需要 remap。

### 5.7 spawn：管道 + kill-on-close job + PeekNamedPipe drain

`spawn.ts` 有两个 spawn 形态：

- `spawnSandboxed`（piped stdio）：三个匿名管道（stdin/stdout/stderr），stdin 立刻关（EOF），child 侧管道 handle 设为 inheritable，`CreateProcessAsUserW` 带 `STARTF_USESTDHANDLES`。host 侧关掉自己的管道副本（这样 child 退出时 `ReadFile` 读 EOF）。
- `spawnSandboxedInherited`（stdio 直通，runner 形态）：child 继承 caller 的 stdio handle（Node 启动时 `uv_disable_stdio_inheritance` 清了 inheritability，所以要**重新 enable inherit bit** 并显式走 `STARTF_USESTDHANDLES`，否则 child 拿到 INVALID std handle——注释说「verified the hard way」）。child **先 SUSPENDED 启动**，被 `AssignProcessToJobObject` 塞进 kill-on-close job 后，才 `ResumeThread`。

**kill-on-close job**（`createKillOnCloseJob`）是孤儿回收的 backstop：`JOB_OBJECT_LIMIT_KILL_ON_JOB_CLOSE` 在 job handle 关闭时杀掉 job 里所有进程。runner 持有这个 job handle，runner 死了（无论怎么死的），它的 confined child 也被 OS 杀——**不留下一个拿着受限 token 的孤儿进程**。`AssignProcessToJobObject` 失败时，suspended child 会被先 `TerminateProcess`（否则「关 handle 会把它永远留在 suspended 状态」）。

`drainPipe` 用 **`PeekNamedPipe` 轮询 + 1ms backoff**（不是 `setImmediate`，否则 busy-poll 满速空转）读到 `ERROR_BROKEN_PIPE`/`ERROR_NO_DATA`（child 关了管道端 = 干净 EOF）为止。`waitForExit`（`WaitForSingleObject`）**必须在两个 drain 都 resolve 之后**才调用——否则阻塞 event loop，starve 掉 drain，造成 pipe-buffer 死锁（POC 注释就警告过这个）。drain 先 resolve 是因为「child 关了管道端」本身就意味着 child 已经退出。

`quoteArg` 复刻 `CommandLineToArgvW` 的解析规则（反斜杠只在引号前翻倍，**包括末尾的收引号**——否则奇数个尾反斜杠会把收引号 escape 成字面字符，污染整条 command line）。

### 5.8 fail-closed 的落地：Win32Error + 每调用检查

`errors.ts` 的 `Win32Error extends Error` 带 `api`（失败 API 名）+ `win32Code`（精确错误码）。**每个** Win32 API 调用都检查返回：BOOL API 用 `throwLastError`（立刻读 `GetLastError`，因为别的 Win32 调用会 clobber 它），HRESULT 风格 API 用 `throwWin32`（返回值本身就是错误码）。

文件头注释点明了它存在的理由：**原 POC 忽略了每个失败调用，会静默地让 child 以 FULL unrestricted token 跑（fail-open）**——这个类就是为防止那个失败模式而存在的。整个包的「no child spawns unrestricted」不是一句口号，是**每一次 API 边界都 fail-closed** 堆出来的。

`ffi.ts` 是懒加载的 koffi 绑定表（非 Windows 进程永不 load Win32 库），每个函数签名都对照本机 MinGW 头文件验证过，struct layout 在 load 时对 `verify/abi-probe.cpp` 的 `static_assert` 做断言（`STARTUPINFOW.size !== abi.STARTUPINFOW_SIZE` → throw）。koffi 3 的 pointer 是 BigInt，用 `nativePtr` unique symbol 品牌化「不让它溜进数值上下文」。`NativePtr` 上的一堆 `decodeUint8At` / `decodePtrAt` 是「koffi.decode 带 offset，不 memcpy、不指针算术」的字段读原语。

`win32-abi.ts` 是纯常量表，但文件头记录了两个**实证排除**（都 verified on Win11 build 26200）：

1. **S-1-2-1（console logon SID）被排除**：POC 用 `CreateWellKnownSid(WinLocalLogonSid)` 造它失败（ERROR_INVALID_PARAMETER 87），留下垃圾 SID 使 `CreateRestrictedToken` 失败（ERROR_INVALID_SID 1337）；换正确的 `WinConsoleLogonSid` 能造出合法 S-1-2-1，但 child 仍死于 `STATUS_DLL_INIT_FAILED`（0xC0000142）。
2. **Console 隔离不可达**：该限制方案下 hidden console 会死 0xC0000142，所以 child 共享 host console，stdio redirection 走管道不受影响。

`GRANT_MASK`（`0x00110156` = `FILE_GENERIC_WRITE | DELETE | FILE_DELETE_CHILD` 去掉 `READ_CONTROL`）刻意**排除 WRITE_DAC / WRITE_OWNER**——给它们就会让 child 拿所有权或重写 DACL 逃逸 allowlist（安全边界）。

---

## §6 fs 落地层：文件身份、原子写、事件门

文件：`packages/fs/fs-local/src/{index,fsio}.ts`、`packages/fs/fs-sandbox/src/{index,containment}.ts`、`packages/fs/fs-observation-policy/src/{index,types}.ts`

### 6.1 realpath 派生的 targetKey：别名共享 stale guard

`fsio.ts` 的 `resolveLocalTarget` 返回 `{ displayPath, targetKey }`：

- `displayPath` = 绝对路径（symlink 不解析），给人看；
- `targetKey` = **realpath 身份**（`FsTargetKey(await realpath(path))`），做稳定 key 和 I/O 路径。

对**不存在的**目标，它 realpath 最近的已存在祖先，再 append 缺失后缀——这样「symlink 祖先在创建前后」身份都稳定。为什么要 realpath 派生身份？因为 **stale guard（版本检查）必须让别名共享同一个 guard**：`foo.txt` 和指向它的 symlink `bar.txt` 若有两个 targetKey，一个通过 foo 读、一个通过 bar 写，版本就对不上了。realpath 让所有拼写收敛到同一个 targetKey。

`FsTargetKey` 是 branded opaque 类型（`FsTargetKey(...)`），**consumer 绝不 parse 它**（它的内部格式 dev:ino:size:mtimeNs:ctimeNs 是 provider 私事）。

Windows 上的一个修复：POSIX 对 `afile/child.txt`（afile 是文件）报 ENOTDIR，Windows 报 ENOENT——所以 `resolveLocalTarget` 在 Windows 上 stat 一下 realpath 出来的祖先，恢复「非目录祖先」的语义区分（否则会把「穿过文件」误判成「不存在」）。

### 6.2 version：高分辨率的「新鲜度」签名

`versionOf(info)` = `dev:ino:size:mtimeNs:ctimeNs` 五元组拼成 opaque `FsVersion`。**dev+ino 是身份，size+mtimeNs+ctimeNs 是新鲜度**。这个组合让「文件被替换了」能被可靠检测（ino 变 or mtimeNs/ctimeNs 变），且纳秒精度让「写回后立刻再写」也能区分版本。

### 6.3 withLock：per-key 的 FIFO 串行化

`LocalFileSystem` 里 `private locks = new Map<string, Promise<unknown>>()`，`withLock(targetKey, op)` 把同一 targetKey 的变异操作**串行化**：

```
prior = locks.get(key) ?? resolved()
run = prior.then(op, op)        // 无论前一个成功失败，都轮到下一个
tail = run.then(noop, noop)     // 吞掉结果/错误，链上给下一个 waiter
locks.set(key, tail)
```

这样 read→guard→write 窗口不会交错，并发写/编辑**确定性地排序**（一个赢，其余看到新版本、按 stale 拒绝）。tail 是「吞掉结果但保持链活着」的巧妙设计——下一个 waiter 挂在 tail 上而不是 run 上，所以一个 op 的 reject 不会污染下一个 waiter 的链。

### 6.4 writeText / editText 临界区：版本检查 + 字面匹配 + 原子写

两个变异方法都在 `withLock` 内做「检查 + 写」：

- `writeText`：先 `probe` 看 existing，`replaceIfVersion` 意图 → 版本必须匹配否则 `FS_STALE_VERSION`；`createIfAbsent` 意图 → 目标必须不存在否则 `FS_NOT_OBSERVED`（**「盲覆盖」要你先读过**）；无意图 → 无条件但**仍是原子的**写。写之前可选地读 `before` diff basis（LF 规范化），写用 `writeFileAtomic`，写后 `probe` 拿新版本，返回 `{ operation: 'update'|'create', version, before, after }`。
- `editText`：**stale guard 在字面匹配之前**——基于旧读的 edit 报 `FS_STALE_VERSION`，而不是拿旧 oldString 去新内容上匹配报 `FS_EDIT_NOT_FOUND`/`FS_AMBIGUOUS_EDIT`（那会是误导性的错误）。然后 `readForEdit` 读当前内容（LF 规范化 + 检测 CRLF/LF 风格）、`applyLiteralEdit`（oldString 字面匹配，replaceAll 语义，0 命中 `FS_EDIT_NOT_FOUND`、多命中非 replaceAll `FS_AMBIGUOUS_EDIT`）、`restoreLineEndings` 还原行尾、原子写。

**行尾处理**是这里的细活：`readForEdit` 把 CRLF collapse 成 LF（内存规范形），编辑在 LF 上做，`restoreLineEndings` 按检测到的原风格写回（且先 `normalizeLineEndings` 再 join，防 CRLF 内容被翻倍成 `\r\r\n`）。diff basis（before/after）也用 LF——**CRLF 覆盖不能让 diff 读成「每行都变了」**。

### 6.5 writeFileAtomic：staging + 原子 publish

`fsio.ts` 的 `writeFileAtomic` 是「原子写」的完整落地：

1. 在目标同目录建一个**私有 staging 目录**（`.<basename>.<pid>.<uuid>.tmpdir`，`0o700`）+ 一个 staging 文件（`<basename>.tmp`，`open('wx', 0o600)`——`x`=O_EXCL 防预埋，`0o600`=owner-only）。
2. 写内容、`sync()`、chmod 到目标 mode（保留 POSIX 权限）、close。
3. **publish**（三种形态）：
   - `createIfAbsent` 意图 → **hard-link no-replace**（`link(temp, target)`），并发 creator 的文件被保留、本次写 `FS_NOT_OBSERVED`（`throwGuardedCreateFailure` 检查失败后 inspect target，区分「collision」和「不支持 hard link」）。
   - Windows 替换（目标已存在）→ `replaceFileWin32`（保留目标 descriptor 的安全语义）；若 staging 期间目标消失（ENOENT），回退 `rename`（已 copy 的 DACL 仍权威）。
   - 其他 → `rename(temp, target)`。
4. staging 目录 `rm`（**commit 后 cleanup 失败不使写失败**——owner-only 的 staging 残留不能把一个已 committed 的写变成失败）。

Windows 的 DACL 处理：新文件继承目标目录的 DACL；替换则把已有目标的 DACL **copy 到空 temp 上**再写。这是 Windows 特有的安全语义——`rename` 覆盖会丢原文件的安全描述符。

### 6.6 SandboxedFileSystem：canonicalize-then-contain 的 per-call fence

`fs-sandbox` 的 `SandboxedFileSystem extends LocalFileSystem`，**只 override 两个变异方法**，读路径原样继承（每个 mode 都允许读）。override 的写法：

```
override writeText(target, content, expected, signal, sandboxPolicy) {
  return super.writeText(await this.checkedTarget(target, sandboxPolicy), content, expected, signal)
}
```

`checkedTarget` 是 policy fence：read-only → 抛 `FS_SANDBOX_DENIED`；workspace-write → **重新 canonicalize**（`resolve` realpath 最深已有祖先，反映并发换掉的 symlink）→ 检查 containment → 返回**那个 fresh target**；danger-full-access → 原样返回。

两个关键设计：

1. **「检查-写同一个 target」**（checked identity is the mutated one）——不是「检查一个路径、写另一个路径」的 check-here-write-there TOCTOU。fence 检查后返回的 fresh target 就是接下来变异用的 target，中间没有「再解一次路径」的窗口。
2. **残余 TOCTOU 被接受**：祖先 symlink 在 containment 复查和 syscall 之间被换掉——这个窗口靠「delegate 前立刻 re-canonicalize」收窄，但不消除。注释明说这是**「containment，不是安全边界」**的 code-runtime 立场——**kernel 级隔离是 `ctx.shell` 的沙箱的活，fs 层只管「模型控制的路径」的信任码检查**。

denial 抛的是**结构化 `FS_SANDBOX_DENIED`**（不需要从 stderr 推文本——进程内 fence 精确知道自己拒了什么，不像 bash 的 kernel stderr 要猜）。escalation 重试在 tool 层（`dsh-tool-fs`），和 bash 的 escalation 对称。

### 6.7 containment：词法快路径 + 身份保守回退

`containment.ts` 的 `isPathUnder(path, root, caseSensitive)`：

1. **词法快路径**：`isLexicallyUnder`（比较前缀，Windows 不区分大小写）。正常 canonical 拼写走这里。
2. **身份保守回退**：拼写不同（Windows 长名/8.3 别名、大小写）时，从 target 往上走祖先，逐个 `stat` 比对 `dev+ino` 身份和 root 是否相同。

回退的存在是因为**「文本近似」会削弱 containment**（`PROGRA~1` vs `Program Files`），而身份比对识别别名**不弱化**。

### 6.8 fs-observation-policy：事件门，不是服务

`fs-observation-policy` **不注册 service**（`inject` 为空，只操作自己的 WeakMap）。它监听三个 `fs/*` 事件，做「观察状态 → 写意图」的决策：

- 状态：`WeakMap<owner, Map<targetKey, FsObservation>>`，owner 从 event actor 的 `agent.session` 派生（**弱引用**，session 被 GC 则状态自动释放），entry 的 discriminant 区分「confirmed absent」和「unseen」。
- `fs/write-intent`（单槽瀑布，**不调 next**）：unseen/absent → `createIfAbsent`；present → `replaceIfVersion`（观察到的版本）。
- `fs/edit-intent`（单槽）：unseen → `FS_NOT_OBSERVED`（「先读再改」）；absent → `FS_NOT_FOUND`；present → 观察版本作 CAS basis。
- `fs/observed`（**必须同步且不抛**）：记录权威观察。为什么必须同步不抛？注释点破：**emit 不等 promise，且成功的变异已经 commit 了**——事后记录观察不能再抛错把「已经发生的写」标成失败。

`FsObservationActor`（types.ts）是这个包的关键解耦：它只声明「我需要 `agent.session` 这个最小结构字段」，**不 import `dsh-tools`/`dsh-agent`/`dsh-session`**——tool 把自己的 exec 原样当 opaque object 传进来，plugin 做结构窄化。这是「最小结构视图」消解跨包依赖的典型：policy 只需要一个 WeakMap key，不需要了解 ToolExecution 的全部。

---

## §7 invariant companion 层：空壳 vs 真实的分界

每个包都有一个 `src/invariant.ts`，注册为 `ctx.invariants.register(PACKAGE_NAME, install)`。但**绝大多数是空壳**（`const install: InvariantInstaller = () => {}`），只有极少数有真实检查。这个「空壳 vs 真实」的分界本身就是设计信号：

**空壳 companion 的意义不是「检查」，是「占名」**——`ctx.invariants.register(PACKAGE_NAME, ...)` 保留了包名所有权，防止别的包用同名注册。所以每个包都带一个空壳 companion，即使它没有任何运行时不变式要查。

**什么时候才写真实 invariant？** 看那几个非空壳的：

- `fs/fs`（真实）：验证 `fs/write-intent`/`fs/edit-intent`/`fs/observed` 事件的 `targetKey`/`displayPath` 非空、`fs/observed` 的 present version 非空。
- `sandbox-policy`（真实）：验证 `sandbox/mode` 事件的 mode 是合法 `SANDBOX_MODES` 之一（replay 已加载的 + dispatch 新 append 的双路径）。
- （地图里还有 `workspace` 的 `domain/changed`、`goal-round-driver` 的调度事件，同一模式。）

**共同特征：这些包暴露了「独立的事件序列」**（fs 的决策/观察事件流、sandbox-policy 的 session 事件、workspace 的 domain 变化）。事件是**跨包共享的数据面**，别的包会读它、依赖它的形状——所以需要 invariant 锁住「事件的字段不空、枚举合法」。而像 subprocess-local、shell-env、fs-local 这些包，「不暴露独立事件序列或可变数据关系，只在它自己的 seam 边界上强制契约」——它们的 invariant 自然就是空壳，因为契约已经内嵌在每次调用的 fail-closed 检查里了（§2.4、§5.8）。

---

## §8 可迁移洞察

1. **裸事实与分类必须分层**。subprocess 报裸 `exitCode`/`signal`，shell 用 deadline 知识做首因分类（`timedOut`/`aborted`）。底层绝不猜上层语义。任何「底层硬分类」都是把未来某个上层的不同语义提前堵死。

2. **「检查-写同一对象」消解 TOCTOU**。fs 的 `checkedTarget` 返回 fresh target 且变异就用它（不是 check-here-write-there）；acl 的 grant 在 per-path 锁内 get-merge-set。凡是「检查一个东西、然后操作另一个等价物」的设计都要警惕中间窗口。

3. **身份派生要确定性 + 域分离**。workspaceWriteSid = sha256(canonical path) 是确定性复用缓存的前提；tempWriteSid 固定第三 subauthority 做域分离。确定性身份让「跨 session 复用」可能，域分离让「兄弟 session 串树」不可能。

4. **「无默认值」是插件架构的防分歧纪律**。subprocess 的 spec 全必填、shell 的 request→spec 提前固化默认。默认值若在深处临时猜，每个 consumer 各猜一份，分歧就是 bug。把默认提前到 resolve 一处固化。

5. **fail-closed 不是口号，是每次边界的堆砌**。Windows ACL 每个 Win32 调用检查返回（原 POC 就是忽略检查导致 unrestricted）；sandbox 无 runner 抛 `SANDBOX_UNAVAILABLE` 而非 passthrough；denial 分类宁可误判 runner 失败也不静默。安全边界上的「fail-open」是灾难级 bug，要一条调用一条调用地堵。

6. **per-instance / per-key 事实隔离，别用一个「最新值」**。bash-sandbox 的 `processFacts` Map（并发调用方言不同）、fs 的 `locks` Map（并发写交错）、observation 的 WeakMap（跨 session 污染）。凡是「多个活跃实体共享一个可变状态」，都要问：A 的 settle 会不会拿到 B 的事实。

7. **诚实报告能力边界**。windows-acl 报 `partial`（Everyone + hard link 逃逸），而不是吹「完整隔离」。这个诚实直接喂给模型上下文，模型就不会误以为被完全关住。能力边界的诚实是「工具和模型正确协作」的前提。

8. **锁文件可删除 = 锁可被击穿**。acl 的锁文件 shared read/write 但 **not delete**，防「另一个进程删掉重建，两个进程持有同一把锁」。任何基于文件的锁都要防「文件身份被替换」。

9. **事件门 ≠ 服务**。fs 的 policy 是 `fs/write-intent` 单槽瀑布事件（无状态、不注册 service、不调 next），`fs/observed` 同步不抛（因为变异已 commit）。「决策点」用事件门比用 service 更轻，且天然可叠加（多个 policy 都想插手时是瀑布而不是争 service 所有权）。

10. **「先读再写」是数据安全的强制门，不是礼貌建议**。fs 的 `createIfAbsent` 撞已有文件 → `FS_NOT_OBSERVED`；edit 没先读 → `FS_NOT_OBSERVED`。盲覆盖盲改被**拒绝**，强制走「读（拿到 version）→ 改（带 version guard）」。这个强制把「覆盖竞态」从「可能」变成「结构上不可能」。

11. **runner-failure 压过 denial 的优先级是硬性编码的**。「命令没跑」和「命令跑了但被拒」是两个根本不同的事实，且后者的 stderr 可能含前者的关键字。分类器先查 runner failure（exit-gated + informational-line 排除），再查 denial。

12. **publish 的失败语义要不对称**。writeFileAtomic 里 staging cleanup 失败不使已 committed 的写失败；但 publish 前的任何失败都要清 staging。commit 之后的「收尾」错误，和 commit 之前的「准备」错误，权重完全不同。

13. **测试 seam 要能 pin 住不确定性**。`FsIoInternals`（pin temp 名、override rename/link/replace）、`SandboxInternals`（override platform/chain/probe）、`LocalSubprocessRuntime.internals`——凡是「随机名、平台差异、真实 syscall」都要留 injectable 的 hook，否则「证明 O_EXCL 行为」「证明 fail-closed」这类测试没法写。

14. **环境变量是全局可写命名空间，要用注册表收口**。shell-env 的「谁声明谁拥有 + 冲突检测 + 每 execution 重建 + ambient 丢弃」——把「环境里塞什么」从「人人可写」变成「账本可审计」，冲突在第一个命令前可检测。

---

## 附：本 seam 源码清单

**SD 契约（抽象面，05 篇前半）：**
- `packages/subprocess/subprocess/src/{index,types}.ts` — `SubprocessRuntime` + 全显式 spec/handle/outcome
- `packages/shell/shell/src/{index,types,render}.ts` — `ShellExecutor` + request/spec/result + exit marker 反解析
- `packages/sandbox/sandbox/src/{index,escalation,roots}.ts` — `SandboxProvider.confine` + `WIDER_MODES`/`approveEscalation` + `writableRoots`
- `packages/fs/fs/src/{index,types}.ts` — `FileSystem` + opaque `FsTargetKey`/`FsVersion` + 13-code `FsError` 分类

**subprocess 落地：**
- `packages/subprocess/subprocess-local/src/{index,spawn,terminal,process-inspector}.ts`

**shell 落地：**
- `packages/shell/bash-sandbox/src/{index,helpers}.ts` — confine 只 wrap + runner-failure/denial 分类
- `packages/shell/pwsh-sandbox/src/{index,helpers}.ts` — bash-sandbox 的逐调用镜像（`jscpd:ignore` 标记的 deliberate mirror）
- `packages/shell/shell-env/src/index.ts` — `DSH_*` 命名空间注册表

**sandbox 落地：**
- `packages/sandbox/sandbox-local/src/{index,profiles}.ts` — 平台 runner 链 + probe + 全平台 profile
- `packages/sandbox/sandbox-policy/src/{index,session-mode}.ts` — 单一 policy owner + session 事件 override
- `packages/sandbox/sandbox-windows-acl/src/{index,runner,token,acl,grant,workspace-sid,spawn,path-boundary,errors,ffi,win32-abi}.ts` — Windows ACL restricted-token runner（12 文件）

**fs 落地：**
- `packages/fs/fs-local/src/{index,fsio}.ts` — `LocalFileSystem` + 原子写/literal edit/diff
- `packages/fs/fs-sandbox/src/{index,containment}.ts` — per-call policy fence + canonicalize-then-contain
- `packages/fs/fs-observation-policy/src/{index,types}.ts` — 事件门（观察状态 → 写意图）

**invariant companion：**
- 真实：`packages/fs/fs/src/invariant.ts`（fs 事件数据）、`packages/sandbox/sandbox-policy/src/invariant.ts`（sandbox/mode 事件）
- 空壳（占名）：subprocess/subprocess-local、shell/shell-env、sandbox/sandbox-local/windows-acl、fs/fs-local/fs-sandbox/fs-observation-policy 各自 invariant
