# 03 · Electron 主进程（src/main）

[← 返回导航](README.md) · 上一篇：[02-architecture.md](02-architecture.md) · 下一篇：[04-renderer.md](04-renderer.md)

主进程约 178 个领域子目录，按**领域扁平分目录、一文件一职责**组织，文件名即模块职责。

## 1. 入口与启动流程

入口 [src/main/index.ts](../src/main/index.ts)：

1. 装早期守卫：致命信号、stdio 错误 sink、native sha256（~L78-91）。
2. Windows 句柄继承清理 + preflight（单实例锁、卸载清理、编译缓存生成，~L168-181）。
3. [L229](../src/main/index.ts) `registerMainProcessIpcHandlers()` 注册早期 IPC（含 deep link 消费）。
4. [L231](../src/main/index.ts) `app.whenReady().then(initializeMainProcessReady)`；失败走 profile-state 分级恢复（分歧副本选择 / 分区修复对话框）。

```mermaid
flowchart TD
    A["index.ts: whenReady"] --> B["startup/main-process-ready.ts#L9<br/>initializeMainProcessReady"]
    B --> C["main-process-ready-foundation.ts#L50<br/>initializeReadyFoundation<br/>激活策略/代理/证书/profile/WSL 对账"]
    C --> D["main-process-ready-runtime.ts#L238<br/>initializeReadyRuntimeServices<br/>Bun AOT + composeDesktopCore"]
    D --> E["core-desktop/desktop-core-composition.ts#L212<br/>composeDesktopCore<br/>账号服务·编排 DB·OrcaRuntimeService<br/>automations·plugins·浏览器自动化"]
    E --> F["startup/runtime-startup/main-process-runtime-launch.ts#L45<br/>installRuntimeRpc → OrcaRuntimeRpcServer"]
    F --> G["startup/main-window/main-window-controller.ts#L68<br/>openMainWindow"]
```

全局单例状态集中在 [startup/main-process-state.ts](../src/main/startup/main-process-state.ts)。

## 2. IPC 架构

- 组织：[src/main/ipc](../src/main/ipc) 按域分组（app、session、pty、worktrees、ssh、plugins、browser、skills、native-chat…），channel 为字符串字面量（`app:*`、`ui:*`、`nativeChat:*`）。
- 核心注册：[ipc/register-core-handlers/register-core-handlers.ts#L79](../src/main/ipc/register-core-handlers/register-core-handlers.ts) `registerCoreHandlers`（注入 store/runtime/各服务，幂等 `registration ??=`）；低频域用 `lazy-*-ipc-handlers.ts` 惰性注册。
- 消息信任：`ipc/renderer-requests/main-renderer-sender-trust.ts` 校验 full-trust sender。
- 推送方向：`window/app-window-routing.ts` 的 `sendToMainWindow/sendToAllFullWindows`。

## 3. Agent Provider 体系

三层结构：

| 层 | 目录 | 职责 |
|---|---|---|
| **宿主执行面** | [src/main/providers](../src/main/providers) | 与具体 CLI 无关：`accounts/`（多账号自动切换与冷却）、`local-pty/`（PTY 启动计划）、`foreground/`（前台进程发现 agent）、`ssh/`、`git/`、`shell-launch/` |
| **进程生成监管** | [src/main/provider-process](../src/main/provider-process) | `provider-process-spawn.ts`（经 `@orca/process-host` spawn）；`provider-process-supervisor.ts#L232` `supervisedPosixLaunch`（POSIX supervisor 脚本 + SIGUSR2 reap）；退出证明、输出排空、进程组回收 |
| **寄养中继** | [src/main/provider-relay](../src/main/provider-relay) | `provider-relay-channel.ts#L50` `ProviderRelayChannel`：把 agent 进程寄养到 daemon（bind/ack 批处理/断线重附）；daemon 侧协议在 `daemon/protocol/daemon-provider-relay-protocol.ts` |

### Provider 适配的同构模式

每个 Agent CLI 一个同构目录（claude、codex、gemini、opencode、copilot 等 30+），以 [src/main/codex](../src/main/codex) 为代表：

```
codex/
├── app-server/        # 核心：codex-app-server-connection.ts#L314 spawnCodexAppServerConnection
│                      #       JSON-RPC 帧协议、能力缓存；relay 模式 codex-app-server-relay.ts
├── managed-runtime/   # CLI 二进制下载与版本管理
├── configuration/     # 该 agent 的配置读写
├── hooks/             # 事件 hook 接入
├── structured/        # 结构化输出解析
└── trust/             # 信任边界
```

`claude/` 更大：`sdk-transport/`、`relay/claude-kept-agent-connection.ts`、`child-process/`（进程树 reaper）、`managed-runtime/claude-managed-runtime.ts#L37` `claudeManagedPlatform`（发布渠道管理）、`transcripts/`。

> Agent 如何被识别、启动并接入终端 pane 的完整链路（PTY 管线 / 身份识别 / 托管 hooks / 双视图），见专题页 [14-agent-terminal-integration.md](14-agent-terminal-integration.md)。

## 4. 终端 / Runtime / Daemon / Orcad

- **PTY**：[src/main/pty](../src/main/pty)。`rust-pty-host/rust-pty-host-client.ts#L216` `spawnPty` 连接 Rust 宿主二进制（详见 [07-native.md](07-native.md#orca-terminal-host)），失败回退 node-pty。
- **终端编排**：[src/main/runtime/terminal](../src/main/runtime/terminal)（driver、launch、layout、lifecycle、adoption、recovery、view），隶属 `OrcaRuntimeService`。
- **Daemon**：[src/main/daemon](../src/main/daemon) 独立常驻进程（`daemon/server/daemon-main.ts#L46` `startDaemon`），持有 PTY 与 agent 会话使终端在 App 重启后存活；`daemon/terminal-host/terminal-host.ts#L63` `TerminalHost` 管理会话/tombstone；端点所有权协议见 `daemon/endpoint/publication/`。
- **Orcad**：[src/main/orcad](../src/main/orcad) 可独立分发的服务端进程。`orcad/launcher.ts`（SHA256 校验后 handoff）、`orcad/host-runtime/orcad-entry.ts#L13` `startOrcad`、serve 模式 `orcad/serve-startup/orcad-command-startup.ts#L50`。
- **远端托管**：[src/main/managed-server](../src/main/managed-server) 负责远端 host 上 orcad 的安装/迁移/唤醒/退役事务（`lifecycle/orcad-managed-wake.ts`、`orcad-decommission-transaction.ts`）。

## 5. 工作区 / Git / 远程

- **[src/main/workspaces](../src/main/workspaces)**：`catalog/`（folder workspace 与 worktree 清单元数据）、`creation/`、`execution-host/`（项目→执行宿主路由）、`cleanup/`。注意：**不假设每个 workspace 都是 git worktree**（folder workspace 一等公民）。
- **[src/main/git](../src/main/git)**：`command-runner/git-exec-file.ts#L274` `gitExecFileAsync`、本地/WSL host 分流、`worktrees/`（原生 CoW clone helper `worktree-cow-clone-helper.ts#L110`）。
- **[src/main/source-control](../src/main/source-control)**：GitHub/GitLab/Bitbucket 托管评审、forge provider、PR 模板。
- **[src/main/ssh](../src/main/ssh)**：`connection/ssh-connection-manager.ts#L20` `SshConnectionManager`、认证、文件系统、端口转发、remote-exec、host-server。
- **[src/main/ephemeral-vm](../src/main/ephemeral-vm)**：云端临时工作区生命周期（`runtime-service.ts#L97` `provisionEphemeralVmRuntime`，suspend/resume/cleanup）。
- **[src/main/host](../src/main/host)**：Electron 原生能力薄层（`electron-http-client.ts`、`desktop-secrets-host.ts`、通知、utility worker hosts）。

## 6. 持久化

| 模块 | 职责 |
|---|---|
| [persistence/loading-store/store.ts#L77](../src/main/persistence/loading-store/store.ts) | `class Store` —— 持久化状态中枢：PersistedState + 领域组合（`store-domain-composition.ts`）、写调度、profile-state 权威 |
| [persistence/profile-state](../src/main/persistence/profile-state) | writer / 分歧恢复 / 隔离 |
| [sqlite/sync-database-runtime.ts#L37](../src/main/sqlite/sync-database-runtime.ts) | `loadDatabaseSync`：node:sqlite 同步读库；`versioned-cache-database.ts`、`row-cache/`；跨进程只读走 `foreign-sqlite-readers/` |
| [credentials](../src/main/credentials) | `encrypted-api-key-file-store.ts#L27` `createEncryptedApiKeyFileStore`、平台密钥库（macos-keychain / windows-dpapi / linux-secret-service） |
| [ai-vault](../src/main/ai-vault) | Agent 会话仓库扫描：`session-scanner.ts#L56` `scanAiVaultSessions`（discovery/scanners/parse-cache/prompts） |

## 7. Bots / Automations / Webhooks

- **[src/main/bots](../src/main/bots)**：bot-* 家族 —— 后台运行 `bot-background-run.ts`、deep link `bot-deep-link-open.ts`、`db-worker/` 独立入口、附件、账号阻塞；runtime 注入见 `runtime/construction/lazy-bot-runtime-hosts.ts`。
- **[src/main/automations](../src/main/automations)**：`automation-service.ts#L50` `class AutomationService` —— 定时/事件触发 dispatch、tick、run 记录、bot 联动。
- **[src/main/webhooks](../src/main/webhooks)**：`webhook-host-service.ts#L83` `class WebhookHostService` —— host ledger、cloud routes、规则检查、恢复清扫。

## 8. 浏览器 / Computer Use / 技能 / MCP / 插件

| 域 | 入口 | 说明 |
|---|---|---|
| 内置浏览器 | [browser/hub/browser-hub-loader.ts#L78](../src/main/browser/hub/browser-hub-loader.ts) | `loadBrowserHub` 惰性加载 BrowserHub；backends、CDP、guest-lifecycle、浏览器扩展 native messaging 宿主、下载、证书信任 |
| Computer Use | [computer/sidecar-transport/computer-sidecar-process.ts#L59](../src/main/computer/sidecar-transport/computer-sidecar-process.ts) | `ComputerSidecarProcess` 独立二进制 sidecar；`computer-provider-lifecycle.ts#L24` 生命周期；平台原生在 `native/computer-use-*` |
| 技能安装 | [skills/install/skill-install-transaction.ts#L129](../src/main/skills/install/skill-install-transaction.ts) | `installLocalSkillPackage` + cloud/sharing/bundle-archive/runtime-transfer（详见 [11-extensions.md](11-extensions.md)） |
| MCP | [mcp-servers/mcp-host-list.ts#L156](../src/main/mcp-servers/mcp-host-list.ts) | `readMcpHostList`：各 agent 配置文件解析、健康检查、插件 server 同步 |
| 插件 | [plugins/plugin-service.ts#L54](../src/main/plugins/plugin-service.ts) | `class PluginService`；隔离执行在 `workers/plugin-host-entry.ts`（独立构建入口）；贡献点/consent/installation/catalog |

## 9. 关键类与函数速查

| 名称 | 位置 | 职责 |
|---|---|---|
| `main()` | [src/main/index.ts#L231](../src/main/index.ts) | 入口：早期守卫 + preflight + whenReady 编排 |
| `initializeMainProcessReady` | [startup/main-process-ready.ts#L9](../src/main/startup/main-process-ready.ts) | ready 后总编排，含失败恢复 |
| `initializeReadyFoundation` | [startup/main-process-ready-foundation.ts#L50](../src/main/startup/main-process-ready-foundation.ts) | 激活策略/代理/证书/profile/WSL |
| `composeDesktopCore` | [core-desktop/desktop-core-composition.ts#L212](../src/main/core-desktop/desktop-core-composition.ts) | 组装 runtime、bots、automations、plugins |
| `OrcaRuntimeService` | [runtime/orca-runtime.ts#L66](../src/main/runtime/orca-runtime.ts) | 运行时中枢（终端/会话/编排/Bots） |
| `OrcaRuntimeRpcServer` | [runtime/rpc/server/runtime-rpc.ts#L20](../src/main/runtime/rpc/server/runtime-rpc.ts) | runtime 的 WS/RPC 服务端（远程配对、CLI 安全边界） |
| `registerCoreHandlers` | [ipc/register-core-handlers/register-core-handlers.ts#L79](../src/main/ipc/register-core-handlers/register-core-handlers.ts) | 注册全部核心 IPC 域 |
| `startDaemon` | [daemon/server/daemon-main.ts#L46](../src/main/daemon/server/daemon-main.ts) | 启动常驻终端 daemon |
| `TerminalHost` | [daemon/terminal-host/terminal-host.ts#L63](../src/main/daemon/terminal-host/terminal-host.ts) | daemon 内 PTY 会话宿主 |
| `ProviderRelayChannel` | [provider-relay/provider-relay-channel.ts#L50](../src/main/provider-relay/provider-relay-channel.ts) | daemon 中 agent 中继绑定/ack/重附 |
| `supervisedPosixLaunch` | [provider-process/provider-process-supervisor.ts#L232](../src/main/provider-process/provider-process-supervisor.ts) | POSIX agent 子进程监管生成 |
| `spawnCodexAppServerConnection` | [codex/app-server/codex-app-server-connection.ts#L314](../src/main/codex/app-server/codex-app-server-connection.ts) | codex app-server 连接生成（同构模式代表） |
| `claudeManagedPlatform` | [claude/managed-runtime/claude-managed-runtime.ts#L37](../src/main/claude/managed-runtime/claude-managed-runtime.ts) | claude 二进制发布渠道管理 |
| `Store` | [persistence/loading-store/store.ts#L77](../src/main/persistence/loading-store/store.ts) | 持久化状态中枢与写调度 |
| `loadDatabaseSync` | [sqlite/sync-database-runtime.ts#L37](../src/main/sqlite/sync-database-runtime.ts) | node:sqlite 同步库加载 |
| `SshConnectionManager` | [ssh/connection/ssh-connection-manager.ts#L20](../src/main/ssh/connection/ssh-connection-manager.ts) | SSH 连接管理 |
| `AutomationService` | [automations/automation-service.ts#L50](../src/main/automations/automation-service.ts) | 自动化调度服务 |
| `PluginService` | [plugins/plugin-service.ts#L54](../src/main/plugins/plugin-service.ts) | 插件生命周期服务 |
| `startOrcad` | [orcad/host-runtime/orcad-entry.ts#L13](../src/main/orcad/host-runtime/orcad-entry.ts) | orcad 服务器进程入口 |
| `scanAiVaultSessions` | [ai-vault/session-scanner.ts#L56](../src/main/ai-vault/session-scanner.ts) | agent 会话历史扫描 |
| `openMainWindow` | [startup/main-window/main-window-controller.ts#L68](../src/main/startup/main-window/main-window-controller.ts) | 主窗口打开 |

## 10. 依赖方向

- 主进程大量以相对路径引入 `../../shared/...`（协议/类型/纯逻辑）；shared 不反向依赖 main。
- 进程抽象统一走 `@orca/process-host`（[src/packages/process-host](../src/packages/process-host)，见 [06-shared.md](06-shared.md)）。
- `native/*` 以**独立二进制经子进程/路径解析调用**（不是直接 N-API）：terminal-host、sidecar、CoW clone、provider-exec、computer-use-*。
- 渲染器经 preload `window.api` 走 IPC；远程/serve 客户端经 `OrcaRuntimeRpcServer` 的 WS 通道复用同一 runtime 方法面。
