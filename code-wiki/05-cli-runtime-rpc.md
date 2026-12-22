# 05 · CLI 与 Runtime RPC（src/cli）

[← 返回导航](README.md) · 上一篇：[04-renderer.md](04-renderer.md) · 下一篇：[06-shared.md](06-shared.md)

Orca CLI（`orca`，457 个叶子命令 / 72 个 spec 文件）不直接实现业务逻辑 —— 它是运行时的遥控器：所有命令都翻译成对 `OrcaRuntimeRpcServer` 的 RPC 调用。

## 1. 入口与分发

```mermaid
flowchart TD
    E["src/cli/index.ts#L10 main()"] -->|mcp stdio-bridge 特判| MB["零依赖快路径"]
    E -->|其余| C["cli-main.ts#L50 runCliMain<br/>--version / URL 直开 / 参数解析 / 环境选择"]
    C --> D["dispatch/dispatch.ts#L36 dispatch()"]
    D -->|命令路径查 ROUTES| G["handler-group-manifest.ts#L21 HANDLER_GROUPS<br/>26 内联组 + 10 展开组"]
    G --> H["懒加载 handler 组执行"]
    H --> RC["runtime/client.ts#L52 RuntimeClient.call(method, params)"]
```

- 命令规格集中在 [src/cli/specs](../src/cli/specs)（每条含 summary/usage/allowedFlags/notes/examples），由 `COMMAND_SPECS`（[specs/index.ts](../src/cli/specs/index.ts)）聚合、`specPaths`（[discovery/command-spec.ts#L29](../src/cli/discovery/command-spec.ts)）展开别名。
- `runCliExecutable`（[cli-main.ts#L247](../src/cli/cli-main.ts)）为可执行入口；`--pairing-code` / `--environment` 选择远程环境（`resolveHostFlagEnvironmentId`，cli-main.ts#L175）。

## 2. RuntimeClient 与传输

```
RuntimeClient（src/cli/runtime/client.ts#L52）
 ├─ 本地: unix socket / named pipe
 │   ├─ 元数据 <userData>/orca-runtime.json（runtime/profile/metadata.ts#L12 readMetadata）
 │   ├─ bootstrap: shared/remote-runtime/bootstrap/runtime-bootstrap.ts#L26 findTransport
 │   └─ connection/local-runtime-send.ts#L42（重启等待 / 防串台 pin）
 ├─ 远程: WebSocket（connection/websocket-transport.ts#L40 CLI_CLIENT_CAPABILITIES）
 └─ WSL: 中继路由（client.ts#L81 relayed-wsl-route）
```

- 信封 schema：[src/shared/remote-runtime/rpc/runtime-rpc-envelope.ts#L62](../src/shared/remote-runtime/rpc/runtime-rpc-envelope.ts) `RuntimeRpcEnvelopeSchema`（zod）—— 单行 JSON 请求/响应 + keepalive 帧（NDJSON/JSONL-RPC）。
- 突变恢复：`orchestration/orchestration-rpc-contract.ts#L56` `isOrchestrationMutation` 判定可重试突变，`RuntimeClient.call`（client.ts#L115）带请求 ID 做恢复。
- App 未运行时：`launch.ts#L72` `launchOrcaApp` 可拉起 Electron。

> 注意区分：`src/main/jsonl-rpc/`（[agent-connection.ts#L56](../src/main/jsonl-rpc/agent-connection.ts) `JsonlRpcAgentConnection`）是**另一条** JSONL-RPC，用于主进程 spawn 子进程型 LLM provider（如 claude CLI），与 CLI↔runtime 协议无关。

## 3. 服务端方法面

```
OrcaRuntimeRpcServer（src/main/runtime/rpc/server/runtime-rpc.ts#L20）
  "bundled CLI 的唯一安全边界"：auth-token、元数据发布、传输编排
   → RpcDispatcher.dispatch（src/main/runtime/rpc/dispatcher.ts#L64）
   → methods/（194 文件、~60+ 方法组，rpc-method-registry.ts 注册，懒加载）
```

渲染进程经 Electron IPC `runtime:call`（[src/main/ipc/runtime.ts](../src/main/ipc/runtime.ts)）进同一 dispatcher —— 一条方法面服务渲染 UI / CLI / 移动端三类消费者。

## 4. `orca serve` 与 CLI 内嵌 server

[cli/runtime/launch.ts#L148](../src/cli/runtime/launch.ts) `serveOrcaApp` 选择运行时形态：

- Electron 无头模式（桌面机器上复用完整 App 逻辑）；
- **Bun AOT 的 orcad**（`cli/runtime/serve/startup/serve-orcad-launch.ts`）—— 无头服务端，供远程/手机/配对客户端连接。

配套能力：

| 模块 | 职责 |
|---|---|
| `serve/supervision/` | systemd 单元、停机刹车、重定位 |
| `serve/updates/` | 自更新（候选切换、AppImage/mac 更新） |
| [cli/server/pair.ts](../src/cli/server) | 设备配对（pairing offer / 设备列表 / 吊销） |
| `serve-service.ts` | 系统服务 install/status/uninstall |
| `serve-reset-identity.ts` / `serve-restore.ts` | 身份重置与恢复 |

## 5. 命令域清单（代表性）

| 域 | 命令概览 |
|---|---|
| [workspaces](../src/cli/workspaces) | worktree/workspace 全生命周期：create/activate/ps/rm/cleanup；与 Linear/GitLab 关联 |
| [orchestration](../src/cli/orchestration) | 多智能体编排：runs/tasks/workers/gates/dispatch/inbox/approve 等 30+ 命令；含 recovery/ 与 identity/ |
| [automations](../src/cli/automations) | 自动化规则（事件触发、watch-pr、定时）：create/edit/run/runs |
| [bots](../src/cli/bots) | Bot 管理：Slack/Discord/Telegram/Lark/iMessage 连接器、创建/导入/发帖/共享 |
| [browser](../src/cli/browser) | 控制托管浏览器：open/click/scroll/cookie 导入/tab profile/screencast |
| [computer](../src/cli/computer) | OS 级桌面控制：click/type/hotkey/drag（经 accessibility API） |
| [emulator](../src/cli/emulator) | Android 模拟器：adb tap/swipe/install/logcat |
| [mcp](../src/cli/mcp) | `mcp list/connect/exec/env` + `mcp stdio-bridge`（把 Orca 能力以 MCP 暴露给 agent，入口特判免加载全量 specs） |
| [skills](../src/cli/skills) | 技能注册表：list/get/install/update/share |
| [google/jira/lark/linear/slack/telegram](../src/cli) | 各 SaaS 集成的读取与操作命令 |
| [terminals / windows / artifacts / diagnostics / profiles / plugins …](../src/cli) | 终端驱动、窗口控制、产物、诊断、Profile、插件管理 |

## 6. 关键类与函数速查

| 名称 | 位置 | 职责 |
|---|---|---|
| `main` | [src/cli/index.ts#L10](../src/cli/index.ts) | CLI 可执行入口，stdio-bridge 快路径 |
| `runCliMain` | [cli-main.ts#L50](../src/cli/cli-main.ts) | 参数解析、环境/host 选择、错误报告 |
| `dispatch` | [dispatch/dispatch.ts#L36](../src/cli/dispatch/dispatch.ts) | 命令路径 → handler 组懒加载执行 |
| `HANDLER_GROUPS` | [dispatch/handler-group-manifest.ts#L21](../src/cli/dispatch/handler-group-manifest.ts) | 全部命令 → 处理组注册表 |
| `RuntimeClient` | [runtime/client.ts#L52](../src/cli/runtime/client.ts) | CLI RPC 客户端（本地/远程/WSL 中继） |
| `RuntimeClient.call` | [runtime/client.ts#L115](../src/cli/runtime/client.ts) | 方法调用 + 突变恢复/请求 ID |
| `sendLocalRuntimeRequest` | [connection/local-runtime-send.ts#L42](../src/cli/runtime/connection/local-runtime-send.ts) | 本地发送 + 重启等待/防串台 pin |
| `RuntimeRpcEnvelopeSchema` | [shared/remote-runtime/rpc/runtime-rpc-envelope.ts#L62](../src/shared/remote-runtime/rpc/runtime-rpc-envelope.ts) | 三端共享 RPC 信封 zod 契约 |
| `RpcDispatcher.dispatch` | [src/main/runtime/rpc/dispatcher.ts#L64](../src/main/runtime/rpc/dispatcher.ts) | 服务端方法路由（懒加载组） |
| `OrcaRuntimeRpcServer` | [src/main/runtime/rpc/server/runtime-rpc.ts#L20](../src/main/runtime/rpc/server/runtime-rpc.ts) | socket 服务、鉴权、元数据发布 |
| `serveOrcaApp` | [runtime/launch.ts#L148](../src/cli/runtime/launch.ts) | 启动无头 server（Electron/orcad） |
| `launchOrcaApp` | [runtime/launch.ts#L72](../src/cli/runtime/launch.ts) | 需要时拉起桌面 App |

## 7. 依赖与兼容

- CLI handlers 只做一件事：`ctx.client.call('<method>', params)`；方法名与主进程 `rpc-method-registry` 一一对应，参数类型来自 [src/shared/rpc-contract](../src/shared/rpc-contract)。
- 协议演进靠 capability 协商（`websocket-transport.ts#L40`、`orchestration-runtime-capabilities`）兼容旧客户端。
- CLI 可执行兼容 Node 18（启动器），编译输出走 `out/cli/index.js`（见 [10-build-test-quality.md](10-build-test-quality.md)）。
