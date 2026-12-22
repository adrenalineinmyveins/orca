# 12 · 依赖关系总览

[← 返回导航](README.md) · 上一篇：[11-extensions.md](11-extensions.md) · 下一篇：[13-runbook.md](13-runbook.md)

## 1. 分层依赖图

```mermaid
flowchart TD
    subgraph Entry["入口层"]
        RENDERER["src/renderer"]
        CLI["src/cli"]
        DAEMON["src/main/daemon"]
        ORCAD["src/main/orcad"]
        WSL["src/wsl-guest"]
    end
    subgraph Core["核心层"]
        MAIN["src/main（主进程领域）"]
        PRELOAD["src/preload"]
    end
    subgraph Contract["契约层（无副作用）"]
        SHARED["src/shared（252 域）"]
        TYPES["src/types（构建常量）"]
        PKG["@orca/process-host<br/>（src/packages，Node 18 兼容）"]
    end
    subgraph Native["原生层（独立二进制为主）"]
        RUST["Rust: terminal-host · sidecar ·<br/>windows-cli-launcher · windows-agent-hook"]
        CBIN["C: worktree-cow-clone · provider-exec ·<br/>journal-file-lock · wayland-clipboard"]
        SWIFT["Swift: macos-* 助手"]
        NAPI["N-API: @orca/windows-* · macos-*"]
        SCRIPT["脚本: computer-use-*（Py/PS）"]
    end
    subgraph Outer["独立 workspace（源码级契约共享）"]
        MOB["mobile/（Expo/RN）"]
        CLOUD["cloud/（relay/push/wake）"]
    end

    RENDERER --> PRELOAD -->|IPC| MAIN
    RENDERER --> SHARED
    CLI --> SHARED
    CLI --> PKG
    MAIN --> SHARED
    MAIN --> PKG
    DAEMON --> MAIN & SHARED
    ORCAD --> MAIN & SHARED
    WSL --> SHARED
    MAIN -.->|子进程/路径调用| Native
    ORCAD -.-> Native
    MOB -.->|仅 shared/remote-runtime/relay 子集| SHARED
    CLOUD -.->|relay-contract/push-contract| MOB & MAIN

    style Contract fill:#eef,stroke:#88f
    style Native fill:#fed,stroke:#f95
```

## 2. 依赖规则（必须遵守）

| 规则 | 原因 |
|---|---|
| `src/shared` 不得 import main/renderer/cli | 契约层必须可被三端+移动端同源复用 |
| 渲染进程只经 `window.api`（preload）访问主进程 | contextIsolation 安全边界 |
| CLI 不实现业务，只 `ctx.client.call(method, params)` | 单一方法面（RpcDispatcher）收口鉴权 |
| 主进程子进程统一走 `@orca/process-host` | 有界输出/取消/进程树终止/Windows 转义；CI 守卫 `check:process-host-imports` |
| native 模块互不依赖（Cargo 无 path 依赖） | 独立编译、独立分发、独立回退 |
| mobile/cloud 不作为根 workspace 包 | 独立 lockfile；与根仓靠源码级共享契约（`src/shared/remote-runtime/relay/`）对齐 |
| 跨平台行为运行时守卫（mac/linux/windows） | First-class citizens 规则（见 [AGENTS.md](../AGENTS.md)） |

## 3. 运行时进程依赖

```
Electron App ─┬─ 渲染进程（Chromium）
              ├─ 主进程 ─┬─ daemon（可选，常驻）─┬─ Rust terminal-host（PTY）
              │         │                      └─ Agent 子进程（claude/codex/...）
              │         ├─ Rust orca-sidecar（文件监视，经 watcher 子进程）
              │         ├─ C worktree-cow-clone / journal-file-lock / provider-exec
              │         ├─ plugin-host worker（隔离插件）
              │         ├─ computer-sidecar（computer use）
              │         └─ sqlite（node:sqlite）+ 平台密钥库
              └─ 内置浏览器 webview / plugin iframe guest

orca CLI ──NDJSON RPC──▶（App 或 orcad 的）OrcaRuntimeRpcServer
orcad（远程主机）──自带──▶ pinned Node + bin/orca-terminal-host + bin/orca-sidecar
移动 App ──E2EE WS──▶ relay（cloud）──E2EE WS──▶ 桌面/orcad
```

## 4. 关键外部依赖

| 依赖 | 版本 | 角色 |
|---|---|---|
| electron | 45.6.1 | 桌面壳 |
| react / react-dom | ~19.3.1 | 渲染（React Compiler 开启） |
| zustand | ^5.1.0 | 状态（自研 chunked 扩展） |
| typescript | ^7.0.2 | 语言（三项目分检） |
| vite / electron-vite | ^8.4.4 / ^6.0.0 | 构建 |
| zod | ~4.6.7 | 全部协议契约 |
| node-pty | ^1.1.0 | PTY 回退路径（首选 Rust host） |
| @anthropic-ai/claude-agent-sdk | 0.3.346 | Claude 接入（不装其 ~95MB 平台 CLI，见 [pnpm-workspace.yaml](../pnpm-workspace.yaml) `ignoredOptionalDependencies`） |
| monaco-editor | ^0.55.1 | diff/编辑器 |
| @xterm/xterm | 6.1.0-beta.340 | 终端（全家桶 addon 均 beta 线并打 patch） |
| ssh2 | ^1.17.0 | SSH（patched） |
| i18next | ^26.7.2 | i18n（11 语言） |
| tailwindcss | ^4.3.5 | 样式 token |
| expo / react-native | ~58.1.3 / 0.88.2 | 移动端 |
| Hono + ws / Workers + DO | — | 云端 relay |
| PostgreSQL | 16 | 云端主库（PG/SQLite 双方言） |

### 补丁与覆盖（节选）

[pnpm-workspace.yaml](../pnpm-workspace.yaml) 维护 **32 个 patchedDependencies**（xterm 全家桶、monaco、vitest、ssh2、electron-updater、app-builder-lib、ws、tiptap 等）与安全 overrides（dompurify/katex/minimatch/tar）。新增依赖受 `minimumReleaseAge: 4320`（3 天发布冷静期）约束，并有 `check:dependencies` 安全审计脚本。

## 5. workspace 拓扑

| workspace | 成员 |
|---|---|
| 根（[pnpm-workspace.yaml](../pnpm-workspace.yaml)） | `native/windows-notifications`、`native/windows-power`、`native/windows-registry`、`native/windows-security`（4 个 N-API 包）+ `src/packages/*` |
| mobile（独立） | mobile/modules、mobile/packages |
| cloud（独立） | cloud/apps/*、cloud/packages/* |

Windows addon 包显式列出而非递归发现：`file:` 依赖的 virtual-store 变更会与 Windows node-gyp 重建竞态。
