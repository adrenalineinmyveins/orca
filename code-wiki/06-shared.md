# 06 · 共享契约层（src/shared · src/packages · src/types · src/wsl-guest）

[← 返回导航](README.md) · 上一篇：[05-cli-runtime-rpc.md](05-cli-runtime-rpc.md) · 下一篇：[07-native.md](07-native.md)

## 1. src/shared —— 三端单一契约源

252 个子目录的类型、zod schema 与纯逻辑模块，**无 Electron/Node 专属副作用**，被三端同源 import：

```mermaid
flowchart TD
    SH["src/shared（252 域）"]
    M["src/main 主进程"]
    R["src/renderer 渲染进程"]
    C["src/cli CLI"]
    MOB["移动端（共享部分源码）"]
    SH --> M
    SH --> R
    SH --> C
    SH -.->|"仅 remote-runtime/relay 等子集<br/>（如 RelayE2eeLink）"| MOB
    style SH fill:#eef,stroke:#88f
```

关键域：

| 域 | 内容 |
|---|---|
| [remote-runtime](../src/shared/remote-runtime) | CLI↔runtime 协议全家桶：`rpc/` 信封、`bootstrap/` 元数据与传输发现、`pairing/` 配对、`session-graph/` 状态投影、`serve-supervisor/`；`relay/` 含移动/桌面共享的 `client/relay-e2ee-link.ts#L61` `RelayE2eeLink` |
| [rpc-contract](../src/shared/rpc-contract) | 每域 RPC 参数 zod 契约 + 生成目录 `rpc-params-catalog.generated.ts` |
| [orchestration](../src/shared/orchestration) | 多智能体编排契约；`orchestration-rpc-contract.ts#L56` `isOrchestrationMutation` 判定可重试突变 |
| [workspace](../src/shared/workspace) | workspace 创建/生命周期/命名/ports/status |
| [agent-session](../src/shared/agent-session) | 会话线格式、attachments、capabilities |
| [native-chat](../src/shared/native-chat) | 聊天 transcript 块模型（`native-chat-types.ts#L58` 角色与块类型） |
| [agent-launch](../src/shared/agent-launch) | Agent 启动契约与 catalog（`tui-agent-config.ts#L351` `TUI_AGENT_CONFIG`——agent 识别与启动命令的总登记表） |
| 其余 | git、github、linear、jira、bitbucket、terminal、skills、mcp、settings、i18n、theme、bots、automations、emulator、computer、browser、secure-storage、worktree、wsl-move、folder-workspaces…… |

**复用方式**：CLI 经相对路径 `../shared/...`，main 直接 import，renderer 经 `../../shared/...` + IPC 到 main 的同一 dispatcher —— 保证三端协议永远一致。类型检查分项目（[config/tsconfig.cli.json](../config/tsconfig.cli.json) 等）。

## 2. src/packages —— @orca/process-host

[process-host](../src/packages/process-host) 是唯一的 workspace JS 包：统一子进程基础设施（spawn/fork、有界输出、取消、Windows 参数转义、进程树终止），**零运行时依赖、Node 18 兼容**（因 relay 需打包到远程主机）。被桌面、无头 server、CLI、SSH relay、daemon 共用。

| 函数 | 位置 | 职责 |
|---|---|---|
| `runProcess` | [src/run-process.ts#L14](../src/packages/process-host/src/run-process.ts) | 运行进程并收集有界输出 |
| `spawnProcess` | [src/spawn-process.ts#L22](../src/packages/process-host/src/spawn-process.ts) | 统一 spawn |
| `signalProcessTree` | [src/process-tree-termination.ts#L28](../src/packages/process-host/src/process-tree-termination.ts) | 进程树终止 |

另有 `src/packages/process-host` 之外无其他通用 JS 包 —— 保持进程边界最小（CI 有 `check:process-host-imports` 守卫 import 边界）。

## 3. src/types —— 全局声明

仅两个文件：[build-constants.d.ts](../src/types/build-constants.d.ts)（CI 注入构建常量：`ORCA_BUILD_IDENTITY`、PostHog key、诊断 URL、`ORCA_BUILD_COMMIT`）与 undici subpath 类型声明。

## 4. src/wsl-guest —— Windows↔WSL 边界

WSL guest 侧中继（Node 18 兼容，`pnpm build:wsl-guest` 编译）：

| 模块 | 职责 |
|---|---|
| [wsl-agent-hook-relay.ts#L29](../src/wsl-guest/wsl-agent-hook-relay.ts) | `main()`：读 `ORCA_AGENT_HOOK_PORT`，把 WSL guest 内 Claude/Codex 等 agent 的 hook 事件经帧化 stdio 转发到 Windows 宿主（agent-hooks/server、结果重试、spool） |
| `wsl-browser-network-relay.ts` | 中继浏览器网络隧道 |
| [commands](../src/wsl-guest/commands) | 文件系统桥与 preflight |
| [plugins](../src/wsl-guest/plugins) | guest 插件安装/覆盖（opencode 配置镜像） |
| [transport](../src/wsl-guest/transport) | 帧协议与 RPC 路由 |

## 5. 设计规则（贡献时必守）

- shared 模块不得 import `src/main` / `src/renderer` / `src/cli`（依赖方向单向）。
- 协议变化必须同步改 zod 契约 + `rpc-contract` 参数目录，三端类型检查（`tc:node|web|cli`）会同时验证。
- 移动端仅复用明确列出的子集（relay/E2EE 相关），避免把 Node 语义泄漏进 RN 环境。
