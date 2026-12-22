# 02 · 整体架构

[← 返回导航](README.md) · 上一篇：[01-overview.md](01-overview.md) · 下一篇：[03-electron-main.md](03-electron-main.md)

## 1. 组件总览

```mermaid
flowchart TB
    subgraph Desktop["桌面形态（Electron App）"]
        R["渲染进程<br/>React 19 + chunked Zustand store"] 
        P["Preload<br/>contextBridge → window.api"]
        M["主进程 src/main<br/>OrcaRuntimeService + IPC + Store"]
    end

    subgraph Runtimes["常驻/服务形态"]
        D["Daemon（常驻进程）<br/>持有 PTY 与 Agent 会话"]
        OD["orcad（无头服务端）<br/>SSH 主机 / orca serve"]
    end

    subgraph Agents["Agent 子进程"]
        A1["claude / codex / gemini / ...<br/>30+ CLI Provider"]
        PR["ProviderRelay（寄养在 daemon）"]
    end

    subgraph Clients["客户端形态"]
        CLI["orca CLI<br/>457 命令"]
        MOB["移动 App<br/>Expo/RN"]
        SLK["Slack/Linear/GitHub<br/>（Bot 触发）"]
    end

    subgraph Cloud["云端 cloud/"]
        RELAY["relay（director/cell/edge DO）"]
        PUSH["push 网关（APNs/FCM）"]
        WAKE["connector-wake"]
    end

    N["native/* 原生二进制<br/>terminal-host · sidecar · CoW clone · computer-use"]

    R <-->|IPC invoke/subscribe| P <-->|ipcMain.handle| M
    M --> D
    D --> PR --> A1
    M --> N
    OD --> N
    CLI -->|"NDJSON JSONL-RPC<br/>unix socket / WS"| M
    CLI -->|"拉起/连接"| OD
    MOB <-->|"E2EE WebSocket"| RELAY <-->|"E2EE"| M
    M -->|"token 注册+发送"| PUSH
    SLK --> WAKE -->|"唤醒"| M
```

## 2. 五种运行形态

同一套 `src/` 源码编译为多种入口（见 [config/build-plugins/main-build-entry-points.ts](../config/build-plugins/main-build-entry-points.ts)）：

| 形态 | 入口 | 说明 |
|---|---|---|
| **桌面 App** | `src/main/index.ts` → `out/main/index.js` | 完整 Electron 体验：窗口、聊天、终端、diff |
| **Daemon** | `daemon-entry` | 常驻后台进程，持有 PTY/Agent 会话；App 重启后终端还活着；Agent 进程可"寄养"（provider-relay） |
| **orcad** | `orcad/host-runtime/orcad-entry.ts#L13` | 可独立分发到 SSH 主机的无头服务端；`orca serve` 在本机也可拉起（Bun AOT 形态） |
| **CLI** | `src/cli/index.ts#L10` → `out/cli/index.js` | `orca` 可执行；本地经 unix socket/named pipe 连 runtime，远程经 WebSocket |
| **插件宿主 / 工具进程** | `plugin-host-entry`、`backend-entry`、`computer-sidecar` 等 worker 入口 | 隔离执行不受信任代码（插件、computer use） |

## 3. 核心数据流

### 3.1 渲染进程 ⇄ 主进程（本地桌面）

```mermaid
sequenceDiagram
    participant V as React 组件
    participant B as preload bridge
    participant I as ipcMain.handle
    participant S as 主进程服务

    V->>B: window.api.nativeChat.readSession(...)
    B->>I: ipcRenderer.invoke('nativeChat:readSession', args)
    I->>S: 读取会话（ai-vault / transcripts）
    S-->>I: 会话快照
    I-->>B: Promise resolve
    B-->>V: 结果
    Note over S,V: 流式：subscribe → subscriptionId<br/>主进程 sender.send('nativeChat:appended') 推帧
```

- 命令式调用走 `ipcRenderer.invoke`；流式数据走 subscription 模式（`subscriptionId` 路由回推帧）。
- 渲染层永远不直接接触 Node API —— 唯一边界是 [src/preload/index.ts](../src/preload/index.ts) 暴露的 `window.api`。

### 3.2 CLI ⇄ Runtime（本地/远程统一）

```
orca <command>                          src/cli
   │ RuntimeClient.call(method, params) src/cli/runtime/client.ts
   ▼
NDJSON 帧（JSONL-RPC 信封，zod 契约）    src/shared/remote-runtime/rpc
   │ 本地: unix socket / named pipe（元数据 orca-runtime.json）
   │ 远程: WebSocket（配对码/environment）
   ▼
OrcaRuntimeRpcServer                     src/main/runtime/rpc/server/runtime-rpc.ts
   → RpcDispatcher.dispatch             src/main/runtime/rpc/dispatcher.ts
   → 方法组（懒加载）                    src/main/runtime/rpc/methods/（194 文件）
```

渲染进程的远程主机访问也走同一 dispatcher：Electron IPC `runtime:call`（[src/main/ipc/runtime.ts](../src/main/ipc/runtime.ts)）进同一个 `RpcDispatcher` —— **一条方法面，三类消费者**（渲染 UI / CLI / 移动端）。

### 3.3 移动端 ⇄ 桌面（云端中继 + E2EE）

```
手机 App ──E2EE WebSocket──▶ relay cell / edge Worker ──E2EE WebSocket──▶ 桌面 App
   │（局域网可达时直连桌面 6768 端口，可达性变化时升级/回落 relay）
推送：手机 FCM/APNs token ──RPC──▶ 桌面 ──X25519 挑战+登记──▶ push 网关 ──▶ 系统横幅
```

relay 只做帧拼接（splice），两端地址互不可见；密钥在配对时交换（`RelayE2eeLink`）。

## 4. 关键设计原则

1. **契约单一来源（`src/shared`）**：协议、zod schema、纯逻辑放共享层，main/renderer/cli/移动端同源 import；不允许反向依赖（shared 不 import main/renderer）。
2. **一层方法面**：`RpcDispatcher` 是所有远程能力的唯一入口（"bundled CLI 的唯一安全边界"——auth-token、元数据发布、传输编排），天然获得鉴权与审计收口。
3. **懒加载与回退无处不在**：
   - IPC 低频域惰性注册（`lazy-*-ipc-handlers.ts`）；CLI handler 组按命令路径懒加载；RPC 方法组懒加载。
   - 原生能力都有 JS 回退：Rust PTY host 失败→node-pty；Rust file-watcher sidecar 失败→`@parcel/watcher` 子进程；CoW clone 失败→纯 git。
4. **进程隔离受信任边界**：插件在独立 `plugin-host` 进程跑；computer use 由独立 sidecar 二进制执行；daemon/orcad 与 App 之间用 token 文件 + peer UID 校验。
5. **Profile/状态可恢复**：`profile-state` 权威化持久化写入（写调度、分歧恢复对话框）；启动失败有分级恢复路径（[src/main/index.ts#L231](../src/main/index.ts)）。
6. **质量棘轮**：约 30 个 `check:*:ratchet` 把技术债基线冻结、只许收缩（见 [10-build-test-quality.md](10-build-test-quality.md#棘轮机制)）。

## 5. 子系统索引（指向详解页）

| 子系统 | 详解 |
|---|---|
| 主进程启动链 / IPC / Provider / 持久化 | [03-electron-main.md](03-electron-main.md) |
| 渲染 store / 视图 / preload | [04-renderer.md](04-renderer.md) |
| CLI 分发 / RPC 协议 / serve | [05-cli-runtime-rpc.md](05-cli-runtime-rpc.md) |
| 共享契约 / process-host / WSL | [06-shared.md](06-shared.md) |
| Rust/C/Swift 原生模块 | [07-native.md](07-native.md) |
| 移动端 transport / E2EE / 推送 | [08-mobile.md](08-mobile.md) |
| 云端 relay / push / 部署 | [09-cloud.md](09-cloud.md) |
| 技能 / MCP / 插件 | [11-extensions.md](11-extensions.md) |
| Agent 接入终端（PTY/hooks/双视图） | [14-agent-terminal-integration.md](14-agent-terminal-integration.md) |
