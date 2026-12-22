# 14 · Agent 接入终端（深入解析）

[← 返回导航](README.md) · 上一篇：[13-runbook.md](13-runbook.md) · 关联页：[03-electron-main.md](03-electron-main.md) · [07-native.md](07-native.md)

本章回答一个问题：**Claude Code / Codex 这类 CLI agent 是怎么"跑进"Orca 终端面板，并且被 Orca 感知和遥控的？**

## 1. 设计理念：宿主，而非集成框架

Orca 不改造 agent、也不要求 agent 支持任何专有协议。CLI agent 在 Orca 眼里就是 **PTY 里的一个普通 TUI 子进程**。工程投入集中在两侧：

| 侧 | 目标 | 手段 |
|---|---|---|
| **承载侧** | agent 跑得稳、活得久 | daemon 化 PTY 管线（Rust 宿主持有伪终端） |
| **感知侧** | Orca 看得懂 agent 在干什么 | 进程观察 + 转义序列 + 托管 hooks 三层证据 |

结果是零侵入：agent 侧只需要它原生支持的 hook 配置（claude 的 `settings.json`、codex 的 `config.toml`）。*"if it runs in a terminal, it runs in Orca"* 正是这套架构的直接推论。

## 2. PTY 管线：终端面板的物理底座

每个终端 pane 背后是一条四层管线；agent 进程只是最底层被 PTY 承载的子进程：

```mermaid
flowchart TD
    subgraph R["渲染进程（React）"]
        X["xterm 终端面板<br/>TerminalPane · pty-transport"]
    end
    subgraph M["Electron 主进程"]
        A["pty IPC 适配<br/>ipc/pty · DaemonPtyAdapter"]
    end
    subgraph D["常驻 daemon 进程树"]
        H["TerminalHost 会话<br/>Session · scrollback · tombstone"]
        P["Rust PtySession（orca-terminal-host）<br/>openpty / ConPTY · 帧协议 pty-bridge-v1"]
        C["claude TUI（任意 agent CLI）<br/>agent 子进程"]
    end
    X -->|"pty:spawn · 输入 write"| A
    A -->|"createOrAttach · NDJSON socket"| H
    H --> P --> C
    H -.->|"pty:data 输出流"| X
```

### 2.1 创建链路（pane 建立 / 在 pane 里跑 agent）

| 环节 | 函数 | 位置 |
|---|---|---|
| 渲染层装配 | `connectPanePty`（装配 transport、输入/退出绑定等约 40 个 install*） | [connect-pane-pty.ts#L82](../src/renderer/src/components/terminal-pane/pty-connection/connect-pane-pty.ts) |
| 选择传输 | `installPaneTransport`（本地 IPC / 远程 runtime / SSH 三选一） | [pane-transport-bootstrap.ts#L33](../src/renderer/src/components/terminal-pane/pty-connection/host-ownership/pane-transport-bootstrap.ts) |
| 本地 transport | `createIpcPtyTransport` → `connectIpcPty`（connect 编排、绑定 ptyId、data/exit 监听） | [pty-transport.ts#L22](../src/renderer/src/components/terminal-pane/pty-transport/ipc/pty-transport.ts)、[ipc-pty-connect.ts#L46](../src/renderer/src/components/terminal-pane/pty-transport/ipc/ipc-pty-connect.ts) |
| 发起 spawn | `spawnIpcPty` → `window.api.pty.spawn` → IPC channel `pty:spawn` | [ipc-pty-spawn-request.ts#L55](../src/renderer/src/components/terminal-pane/pty-transport/ipc/ipc-pty-spawn-request.ts) |
| 通道白名单 | `pty:spawn` / `pty:attachPane` / `pty:readNewerDaemonHeldScreen` 等 | [backend-terminal-ipc-channels.ts](../src/shared/backend/backend-terminal-ipc-channels.ts) |
| 主进程受理 | `installPtySpawnIpcHandler` → `runPtySpawn`（状态机：preflight、env、agent-launch 计划、commit） | [spawn.ts#L32](../src/main/ipc/pty/ipc/spawn.ts)、[spawn-operation.ts#L54](../src/main/ipc/pty/spawn/spawn-operation.ts) |
| worktree 许可与派发 | `dispatchPtySpawn` → `executePtySpawn` → `provider.spawn` | [spawn-dispatch.ts#L13](../src/main/ipc/pty/spawn/spawn-dispatch.ts)、[spawn-execute.ts#L39](../src/main/ipc/pty/spawn/spawn-execute.ts) |
| provider 替换 | daemon 就绪后本地 provider 被替换为 `DaemonPtyAdapter`（`initDaemonPtyProvider`） | [registry.ts#L156](../src/main/ipc/pty/provider/registry.ts)、[daemon-provider-init.ts#L80](../src/main/daemon/providers/lifecycle/daemon-provider-init.ts) |
| daemon 侧 | `createOrAttachTerminalSession`（attach-or-spawn，spawn gate 限流）→ `spawnAndPublishSession`（建 Session 并发布） | [terminal-host-session-create.ts#L33](../src/main/daemon/terminal-host/terminal-host-session-create.ts)、[terminal-host-session-publish.ts#L42](../src/main/daemon/terminal-host/terminal-host-session-publish.ts) |
| 子进程规划 | `createPtySubprocess`（shell launch plan + 预检）→ `spawnNativeDaemonPty` | [pty-subprocess.ts#L71](../src/main/daemon/pty-subprocess/pty-subprocess.ts)、[native-pty-spawn.ts#L48](../src/main/daemon/pty-subprocess/native-pty-spawn.ts) |
| 原生 PTY | `spawnUnifiedPty` → `RustPtyHostClient.spawnPty` → Rust `PtySession::spawn`（真实 `openpty` / `CreatePseudoConsole`） | [pty-backend.ts#L291](../src/main/pty/rust-pty-host/pty-backend.ts)、[rust-pty-host-client.ts#L216](../src/main/pty/rust-pty-host/rust-pty-host-client.ts)、[pty_session.rs#L283](../native/orca-terminal-host/src/pty_session.rs) |

### 2.2 数据回流与输入

- **输出**：Rust 输出帧 → `dispatchEvent`（[rust-pty-host-client.ts#L266](../src/main/pty/rust-pty-host/rust-pty-host-client.ts)）→ daemon `Session`（[session.ts#L86](../src/main/daemon/sessions/session.ts)）→ 输出批处理（[daemon-session-streams.ts#L20](../src/main/daemon/server/daemon-session-streams.ts)）→ socket → 主进程 `sendPtyDataToRenderer`（`webContents.send('pty:data')`，按窗口限流，[payload.ts#L113](../src/main/ipc/pty/delivery/payload.ts)）→ preload 订阅分发 → `createPtyOutputProcessor`（[pty-output-processor.ts#L57](../src/renderer/src/components/terminal-pane/pty-transport/output/pty-output-processor.ts)）→ xterm。
- **输入**：xterm → 输入写队列 → `window.api.pty.write` → 主进程 provider.write → daemon `Session.write`（[session.ts#L135](../src/main/daemon/sessions/session.ts)）→ Rust `write_raw` / `fenced_write`（[pty_session.rs#L528](../native/orca-terminal-host/src/pty_session.rs)）。

### 2.3 两个关键设计

- **为什么有 daemon**：PTY 归 out-of-process daemon 持有，Electron App 重启后终端与 agent 继续存活；重连后用 `pty:readNewerDaemonHeldScreen` / `pty:reopenNewerDaemonTerminals` 找回屏幕与会话。端点所有权协议见 [src/main/daemon/AGENTS.md](../src/main/daemon/AGENTS.md)。
- **为什么是 Rust**：`openpty`/ConPTY 全手写 FFI、帧协议 `[u32 BE len][u8 kind][payload]`（16 MiB 上限，[wire.rs#L4](../native/orca-terminal-host/src/wire.rs)）、支持 daemon 热切换（`prepare_handover` 4 MiB 缓冲）；二进制缺失自动回退 node-pty（`ORCA_USE_RUST_PTY_HOST=0` 强制关闭）。

## 3. 身份识别：Orca 怎么知道 pane 里跑的是 agent

用户手动敲 `claude` 没有任何"注册"动作——识别是**被动观察 + 多源仲裁**：

| 证据源 | 实现 | 权重 |
|---|---|---|
| **进程表扫描** | `resolveAgentForegroundProcessWithAvailability`（[agent-process.ts#L131](../src/main/providers/foreground/agent-process.ts)）：POSIX 用 `ps` 扫 shell 后代中 `stat` 含 `+` 的前台进程，Windows 走进程身份表/Job；识别靠 `TUI_AGENT_CONFIG`（定义于 [tui-agent-config.ts#L351](../src/shared/agent-launch/catalog/tui-agent-config.ts)）把各 agent 的 `expectedProcess`/detect 命令建成查找表（[agent-process-recognition.ts#L55](../src/shared/agent-status/process/agent-process-recognition.ts)），并解开 `node`/`python` 解释器 argv 找真实命令 | 主证据 |
| **启动预识别** | Orca 自己发起的启动命令已知，spawn 时即绑定：`startupAgentRecognition`（[local-pty-launch-plan.ts#L208](../src/main/providers/local-pty/local-pty-launch-plan.ts)）；daemon 侧 `createPtyForegroundProcessTracker`（1s 缓存 + 输出热窗触发刷新，[foreground-process-tracker.ts#L45](../src/main/daemon/pty-subprocess/foreground-process-tracker.ts)） | 启动即绑定 |
| **终端转义序列** | 渲染进程从输出流解析 OSC 标题与 OSC 133 命令结束标记推导状态（[terminal-osc133-command-finished.ts](../src/shared/terminal/output/terminal-osc133-command-finished.ts)） | 兜底信号 |
| **托管 Hooks 上报** | `AgentTransitionDetector`（[agent-transition-detector.ts#L78](../src/main/agent-hooks/observations/agent-transition-detector.ts)）以 hook 事件行优先、标题兜底；pane 侧 `installPaneAgentIdentity` 汇总（[pane-agent-identity.ts#L34](../src/renderer/src/components/terminal-pane/pty-connection/agent-identity/pane-agent-identity.ts)） | **最终权威** |

做成仲裁而非单点的原因：agent 可能换别名、被 wrapper 包裹（如 claude-agent-teams 包住真实 claude）、或根本没有装 hooks——各源互补，识别表里还有"wrapper 配置不得覆盖 canonical 前台归属"的专门处理。

## 4. 主动启动：从聊天/新 worktree 拉起 agent

不新开通道，**复用同一条 `pty:spawn` 管线**，只是命令来源不同：

```
聊天 / 新 worktree
  → terminal.createAgentSession RPC            runtime/rpc/methods/terminal/agent-session.ts#L63
  → executeAgentLaunch / openAgentLaunch       agent-launch-executor.ts#L58/#L69（structured vs terminal 模式、建 worktree、交付 prompt）
  → runtime 复用或新建 pane                    orca-runtime-create-agent-session.ts#L184 → terminal-create.ts#L41
  → planAgentPaneLaunch                        orca-runtime.ts#L280（命令、env、账户、runtime 归因）
  → prepareHostAgentTerminalLaunch             runtime-agent-terminal-startup.ts#L307（构建启动命令与 launchConfig）
  → planPaneAgentLaunch                        spawn-agent-launch.ts#L53（pane spawn 前注入计划）
  → createLocalPtyLaunchPlan                   local-pty-launch-plan.ts#L204（shell/WSL/PowerShell 选择、命令是否走 shell args）
  → pty:spawn（带 launchAgent 计划）
  → daemon 经 shell-ready barrier 按序写入命令  terminal-host-session-publish.ts#L216
```

最后一跳的含义：命令不是直接 `execvp(claude)`，而是**等 shell 就绪后把 `claude …` 写进 PTY 输入**——从 agent 视角，Orca 主动启动与用户手动敲命令完全同构，一条代码路径服务两种入口。pane 生命周期与启动的互斥收尾见 [agent-launch-pane-attachment.ts#L37](../src/main/agent-launch/agent-launch-pane-attachment.ts)。

## 5. 感知通道：托管 Hooks 事件闭环

识别只解决"pane 里是谁"；要知道 agent **正在干什么**（开始回答、卡在提问、工具被拒），用的是各 agent CLI 原生的 hook 机制：

```mermaid
flowchart TD
    A["① Orca 安装托管 hook<br/>写入 agent 自己的配置文件"]
    B["② agent 触发事件<br/>PreToolUse · Stop · SessionEnd<br/>PermissionRequest · SubagentStop …"]
    C["③ hook 脚本回投<br/>POST 127.0.0.1:随机端口 + token"]
    D["④ AgentHookServer 消费<br/>状态行 · needs-you 通知 · 会话身份<br/>transcript 预取 · PreToolUse 决策"]
    A --> B --> C --> D
    D -.->|"会话期间持续循环"| A
```

### 5.1 安装与回投

| 环节 | 实现 | 位置 |
|---|---|---|
| 安装总控 | `installManagedAgentHooks`（含本地 CLI presence 检测） | [managed-agent-hook-controls.ts#L141](../src/main/agent-hooks/installation/managed-agent-hook-controls.ts) |
| Claude 事件表 | SessionStart/Stop/StopFailure/SubagentStop/PreToolUse/PermissionRequest/PostCompact/SessionEnd 写入 `~/.claude/settings.json` | [claude-managed-hook-events.ts#L13](../src/main/claude/hooks/claude-managed-hook-events.ts)、[hook-settings.ts#L62](../src/main/claude/hooks/hook-settings.ts) |
| Codex | notify hooks 写入 `~/.codex/config.toml` | [codex-hook-definition.ts#L31](../src/main/codex/hooks/definitions/codex-hook-definition.ts) |
| 脚本落盘 | 写入/原子替换托管脚本（含 statusline 变体） | [managed-hook-script-write.ts#L17](../src/main/agent-hooks/installation/scripts/managed-hook-script-write.ts) |
| 服务端 | `AgentHookServer`：node:http 绑 `127.0.0.1` 随机端口，端点+token 写文件 | [agent-hook-server.ts#L20](../src/main/agent-hooks/server/agent-hook-server.ts)、[agent-hook-startup.ts#L43](../src/shared/agent-hook-listener/transport/agent-hook-startup.ts) |

**跨平台投递矩阵**：

| 环境 | 投递方式 |
|---|---|
| POSIX | shell 脚本 + curl POST |
| Windows | Rust 二进制 [windows-agent-hook](../native/windows-agent-hook)（替代 `.cmd`+`curl` 的每事件进程开销） |
| WSL guest | guest 内起中继服务 + spool 落盘，经 [wsl-agent-hook-relay.ts#L29](../src/wsl-guest/wsl-agent-hook-relay.ts) 帧化回传 Windows 宿主 |
| SSH 远端 | SFTP 安装到远端家目录（[remote-managed-hook-installers.ts](../src/main/agent-hooks/installation)） |

### 5.2 消费：hook 数据的用途

hook payload 携带 agent 的 `session_id`，是 pane ↔ agent 会话绑定的最终依据。下游用途：

| 用途 | 实现 |
|---|---|
| pane 状态行 / last-status 持久化 | [last-status-store.ts](../src/main/agent-hooks/server/last-status-store.ts) |
| needs-you 通知与窗口推送 | [agent-status-window-push.ts](../src/main/agent-hooks/window/agent-status-window-push.ts) |
| pane ↔ agent/sessionId 身份 | [pane-agent-identities.ts](../src/main/agent-hooks/identity/pane-agent-identities.ts) |
| Stop 时 transcript 读取与预取（供聊天视图） | [server-stop-transcript-reads.ts](../src/main/agent-hooks/server/server-stop-transcript-reads.ts) |
| PreToolUse 决策（Orca 替 agent 决定并回显，8s 等待；PermissionRequest 126s 保持） | [claude-hook-decision-script.ts#L33](../src/main/claude/hooks/claude-hook-decision-script.ts) |

## 6. 聊天 UI 与终端：同一会话的两种视图

Native chat（[NativeChatView.tsx#L13](../src/renderer/src/components/native-chat/NativeChatView.tsx)）两种模式：

| 模式 | 数据通道 | 适用 |
|---|---|---|
| **structured** | 独立 provider 进程通道，不经 PTY：Codex 走 app-server JSON-RPC 子进程（[codex-app-server-connection.ts#L44](../src/main/codex/app-server/codex-app-server-connection.ts)）、Claude 走 agent SDK stream-json（[claude-structured-session-startup.ts](../src/main/claude/structured/startup)）、opencode 走 binder（[server-opencode-binder.ts](../src/main/agent-hooks/server/server-opencode-binder.ts)） | 纯聊天视图、远程、bot |
| **bridge** | 完全复用终端会话：读侧监听 transcript 文件（[transcript-watch.ts](../src/main/native-chat/transcript-watch.ts) + claude/codex 各自解码器，支持 WSL/zstd）；写侧把消息作为按键字节流写进 PTY（粘贴 + 延时回车，[native-chat-runtime-send.ts#L46](../src/renderer/src/components/native-chat/session/terminal/send/native-chat-runtime-send.ts)） | 终端里的 agent 换聊天视图 |

"同一会话"由 tab 层维护：pane 用 `paneKey`（worktreeId+tabId+leafId）与 ptyId 双向绑定（`syncPanePtyLayoutBinding`，[connect-pane-pty.ts#L316](../src/renderer/src/components/terminal-pane/pty-connection/connect-pane-pty.ts)）；tab layout 记录 `chatLeafId` 与视图模式，`useTerminalPaneChatState`（[use-terminal-pane-chat-state.ts#L16](../src/renderer/src/components/terminal-pane/chat/use-terminal-pane-chat-state.ts)）在同一 tab 上切换终端/聊天两个表面。**切换视图时 agent 没有被搬家，只是换了个镜头看它。**

## 7. 存活与恢复

| 机制 | 实现 | 说明 |
|---|---|---|
| **tombstone** | `TerminalHostTombstones`（上限 1000） | 被杀会话记录在案，防复用旧 ID |
| **渲染器重载重绑** | stable pane owner → `attemptStablePaneAttach`（[stable-pane-attach.ts#L45](../src/main/ipc/pty/pane/stable-pane-attach.ts)） | 重载后重绑存活 PTY |
| **孤儿收养** | [runtime-terminal-orphan-adoption.ts#L36](../src/main/runtime/terminal/adoption/runtime-terminal-orphan-adoption.ts) | 从 inventory 收养孤儿终端 |
| **App 重启收养** | `initDaemonPtyProvider` 保留/收养现有 daemon | PTY 一直归 daemon，App 重启无感 |
| **冷恢复** | scrollback 快照 + history seed 分块重放（[daemon-pty-spawn-request.ts#L250](../src/main/daemon/providers/adapter/daemon-pty-spawn-request.ts)） | 终端"原地复活" |
| **shell 历史隔离** | 按 worktree 注入独立 HISTFILE（[terminal-history.ts](../src/main/pty/history/terminal-history.ts)） | 各 worktree 命令历史不串 |

## 8. 两条进程通道的边界（易混淆点）

| 通道 | 进程模型 | 谁在用 |
|---|---|---|
| **PTY 通道**（本章） | Rust terminal-host 持 openpty/ConPTY，agent TUI 是其子进程 | 终端里的 TUI agent、bridge 聊天 |
| **结构化进程通道** | `supervisedPosixLaunch`（[provider-process-supervisor.ts#L232](../src/main/provider-process/provider-process-supervisor.ts)）+ C 程序 [provider-exec](../native/provider-exec)（门控 exec 父进程：fd 4-7 协议、subreaper、owner-pipe watcher） | codex app-server、claude SDK 等结构化后端（无 PTY） |

终端 TUI agent **不走** supervisor/provider-exec；两条通道在 `executeAgentLaunch` 处按 structured vs terminal 模式分流。

## 9. 新增一个 Agent 的接入清单

基于上述架构，接入一个新 CLI agent 的典型工作量：

1. **识别配置**：在 [tui-agent-config.ts](../src/shared/agent-launch/catalog/tui-agent-config.ts)（`TUI_AGENT_CONFIG`）登记：`expectedProcess`、detect 命令、`launchCmd`——进程表扫描与预识别立即生效；
2. **领域目录**：在 `src/main/<agent>/` 建同构目录（configuration/managed-runtime/hooks/structured/trust，参照 [03-electron-main.md](03-electron-main.md#provider-适配的同构模式)）；
3. **hooks 适配**：若该 CLI 支持事件回调（如 settings.json/config.toml hooks），加事件表与决策脚本（参照 [claude-managed-hook-events.ts](../src/main/claude/hooks/claude-managed-hook-events.ts)）；
4. **transcript 解码器**：若要支持 bridge 聊天视图，加 transcript 行解码器（[transcript-line-decoders-*](../src/main/native-chat/transcript-decoding)）；
5. **（可选）结构化后端**：若该 CLI 有 app-server/SDK 模式，加 app-server 连接接入 structured 聊天。

## 10. 关键函数速查

| 名称 | 位置 | 职责 |
|---|---|---|
| `connectPanePty` | [connect-pane-pty.ts#L82](../src/renderer/src/components/terminal-pane/pty-connection/connect-pane-pty.ts) | pane 会话总装配 |
| `installPaneTransport` | [pane-transport-bootstrap.ts#L33](../src/renderer/src/components/terminal-pane/pty-connection/host-ownership/pane-transport-bootstrap.ts) | 本地/远程/SSH transport 选择 |
| `installPtySpawnIpcHandler` | [spawn.ts#L32](../src/main/ipc/pty/ipc/spawn.ts) | `pty:spawn` 主进程入口 |
| `executePtySpawn` | [spawn-execute.ts#L39](../src/main/ipc/pty/spawn/spawn-execute.ts) | spawn 派发（provider.spawn） |
| `initDaemonPtyProvider` | [daemon-provider-init.ts#L80](../src/main/daemon/providers/lifecycle/daemon-provider-init.ts) | 连接/启动 daemon、注入 adapter |
| `createOrAttachTerminalSession` | [terminal-host-session-create.ts#L33](../src/main/daemon/terminal-host/terminal-host-session-create.ts) | attach-or-spawn 决策 |
| `spawnAndPublishSession` | [terminal-host-session-publish.ts#L42](../src/main/daemon/terminal-host/terminal-host-session-publish.ts) | 建 Session、写启动命令、发布 |
| `spawnUnifiedPty` | [pty-backend.ts#L291](../src/main/pty/rust-pty-host/pty-backend.ts) | Rust host 或 node-pty 兜底 |
| `PtySession.spawn` | [pty_session.rs#L283](../native/orca-terminal-host/src/pty_session.rs) | Rust 真实 openpty/ConPTY |
| `resolveAgentForegroundProcessWithAvailability` | [agent-process.ts#L131](../src/main/providers/foreground/agent-process.ts) | 前台 agent 进程发现 |
| `recognizeAgentProcess` | [agent-process-recognition.ts#L214](../src/shared/agent-status/process/agent-process-recognition.ts) | 进程名/命令行 → agent |
| `AgentTransitionDetector` | [agent-transition-detector.ts#L78](../src/main/agent-hooks/observations/agent-transition-detector.ts) | hook 行优先的状态转换追踪 |
| `executeAgentLaunch` | [agent-launch-executor.ts#L58](../src/main/agent-launch/agent-launch-executor.ts) | agent 启动总编排 |
| `planAgentPaneLaunch` | [orca-runtime.ts#L280](../src/main/runtime/orca-runtime.ts) | 宿主侧启动计划 |
| `createLocalPtyLaunchPlan` | [local-pty-launch-plan.ts#L204](../src/main/providers/local-pty/local-pty-launch-plan.ts) | 本地 PTY 启动计划（shell 选择等） |
| `installManagedAgentHooks` | [managed-agent-hook-controls.ts#L141](../src/main/agent-hooks/installation/managed-agent-hook-controls.ts) | 托管 hooks 安装总控 |
| `listenForAgentHooks` | [agent-hook-startup.ts#L43](../src/shared/agent-hook-listener/transport/agent-hook-startup.ts) | hook 回投端口监听 |
| `sendNativeChatMessage` | [native-chat-runtime-send.ts#L46](../src/renderer/src/components/native-chat/session/terminal/send/native-chat-runtime-send.ts) | bridge 模式：聊天 → PTY 字节流 |
