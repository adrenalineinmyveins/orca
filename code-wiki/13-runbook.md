# 13 · 运行与开发指南

[← 返回导航](README.md) · 上一篇：[12-dependency-map.md](12-dependency-map.md) · 下一篇：[14-agent-terminal-integration.md](14-agent-terminal-integration.md)

## 1. 前置条件

| 项 | 要求 | 来源 |
|---|---|---|
| Node | ≥24.16.0（24.x 线）或 26.1.0+ | [docs/development.md](../docs/development.md) |
| pnpm | 12.18.0（packageManager 固定） | [package.json](../package.json) |
| Bun | 1.5.0（[config/.bun-version](../config/.bun-version)，类型检查用） | docs/development.md |
| C++ 工具链 + Python 3 | node-pty 等原生模块编译 | docs/development.md |

平台依赖：

- **macOS**：Xcode Command Line Tools（`xcode-select --install`）；通用构建需完整 Xcode（`DEVELOPER_DIR=/Applications/Xcode.app/... pnpm build`）。
- **Windows**：Python 3 + VS Build Tools（"Desktop development with C++" 负载）。
- **Linux（Ubuntu 24.04+/Debian 13+）**：

```bash
sudo apt-get update && sudo apt-get install -y build-essential python3 xvfb libgtk-3-0 libnss3 libgbm1 libasound2t64
```

> Corepack 需 ≥0.34.5；Windows 下建议 `npm install -g pnpm@<version>` 代替。
> `node:sqlite` 的历史 bug 要求服务端 Node ≥24.16.0；CLI/兼容启动器仍面向 Node 18。

## 2. 安装与启动

```bash
git clone https://github.com/stablyai/orca && cd orca
pnpm install                                 # 编译原生模块（postinstall 重建）
pnpm -C mobile install --frozen-lockfile     # mobile 独立 lockfile（变更后重跑）
pnpm dev                                     # 开发运行
```

`pnpm dev` = build:packages → ensure-native-runtime(electron) → [run-electron-vite-dev.mjs](../config/scripts/development/launch/run-electron-vite-dev.mjs)。

### Dev Profile 与并行实例

- worktree 中 `pnpm dev` 自动用独立 profile / renderer 端口（15200 起）/ CDP 端口（9333 起），写入 `out/dev-instance.json`；主 checkout 用共享 `orca-dev` profile。
- 常用变体：

| 命令 | 作用 |
|---|---|
| `pnpm dev --shared-profile` / `--worktree-profile` | 显式选择 profile |
| `ORCA_DEV_USER_DATA_PATH=<dir>` | 指定 profile 目录 |
| `REMOTE_DEBUGGING_PORT=<port>` / `ORCA_DEV_RENDERER_PORT=<port>` | 钉端口 |
| `pnpm dev:fresh` | 临时 profile（退出即删） |
| `pnpm dev:seed-profile` | 从已有 profile 播种（保登录态；dev 构建解不开正式安装加密的秘密） |
| `pnpm dev:web` / `pnpm dev:fixtures` | Web 版 / 组件 fixtures 开发服务器 |

### orca-dev 启动器

`pnpm run orca-dev`（bin 定义于 package.json）→ [orca-dev.mjs#L31-72](../config/scripts/development/launch/orca-dev.mjs)：设 `ORCA_USER_DATA_PATH`/`ORCA_DEV_REPO_ROOT` 后 spawn `out/cli/index.js`；`open`/`serve` 命令向会话导出所属 checkout。

## 3. 迭代期检查（只跑你改的）

```bash
pnpm test <file> --maxWorkers=2     # 单测（单文件）
pnpm tc:node | tc:web | tc:cli      # 分项目类型检查（增量 bun check；禁裸 tsc）
pnpm lint                           # 改动文件的 lint（oxlint/oxfmt/ast-grep）
pnpm fixtures:shot <id>             # 组件截图（无 Electron）
```

推送前**一次**：`pnpm check:changed`（绝不 `--no-verify`）。失败修根因；连败两次停下上报。

### 开发纪律（来自 [AGENTS.md](../AGENTS.md)，硬性）

- 测试与 agent 启动的 App 一律 `ORCA_BACKGROUND_LAUNCH=1`：**绝不** show/focus/bringToFront/app.focus 抢桌面焦点；用 CDP 截图验证 UI。
- 渲染 store 读写遵守 [src/renderer/src/store/AGENTS.md](../src/renderer/src/store/AGENTS.md)。
- UI 遵守 [docs/STYLEGUIDE.md](../docs/STYLEGUIDE.md) 与 [main.css](../src/renderer/src/assets/main.css) token。
- 不假设 workspace 是 git worktree；跨平台（mac/linux/windows）行为运行时守卫。

## 4. 构建 / 打包

```bash
pnpm build:unpack                   # 本地打包（--dir）
pnpm build:mac | build:linux | build:win
pnpm build:release                  # 全链路发布构建
pnpm build:orcad                    # orcad 服务端包（远程 SSH 主机形态）
pnpm install:release                # 跨架构打包前（含 x64+arm64 目标）
```

- 跨架构前先 `pnpm install:release`；macOS 通用二进制需完整 Xcode。
- 发布流程：CI `release-cut` 切版本 → release-* 工作流构建 → GitHub draft release（签名：mac 公证、Windows SignPath）。

## 5. 运行时形态速查

| 场景 | 命令 |
|---|---|
| 桌面开发 | `pnpm dev` |
| 无头服务（本机/远程） | `orca serve`（Electron 无头或 Bun AOT orcad） |
| 系统服务化 | `orca serve-service install`（[src/cli/server/serve-service.ts](../src/cli/server)） |
| CLI 连接本地 runtime | `orca status` / 任意命令（自动发现 `orca-runtime.json`，必要时拉起 App） |
| CLI 连接远程 | `orca <cmd> --pairing-code <code>` 或 `--environment <id>` |
| 设备配对 | `orca pair`（配对码/设备列表/吊销） |
| 移动端 | App Store / Google Play 安装后扫码配对（[mobile/README.md](../mobile/README.md)） |
| MCP 暴露给 agent | `orca mcp stdio-bridge` |

## 6. 移动端 / 云端本地开发

```bash
# 移动端（独立 workspace）
pnpm -C mobile install --frozen-lockfile
pnpm -C mobile rpc:record / rpc:diff      # RPC 契约守护
# Android/iOS 运行走 Expo（mobile/app.config.js；fastlane 发布）

# 云端（独立 workspace）
cd cloud && pnpm install && pnpm build && pnpm test
# PG 测试：docker run postgres:16（见 cloud/README.md）
```

## 7. 常用诊断

| 工具 | 用途 |
|---|---|
| `orca status --json` | App/runtime/graph 就绪状态 |
| `pnpm doctor` | react-doctor 体检 |
| `pnpm audit:dead-code` | knip 死代码 |
| `pnpm capture:agent-transcript` | 捕获 agent PTY 转录（诊断） |
| `config/scripts/diagnostics/` | 各类 repro 脚本（remote-agent、terminal-transcripts、remote-freeze） |
| `.mcp.json` | 本仓开发的 MCP 工具接入配置 |
