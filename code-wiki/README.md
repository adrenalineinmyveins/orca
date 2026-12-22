# Orca Code Wiki

> 本 Wiki 由对仓库源码的系统性探索生成，覆盖架构、模块职责、关键类与函数、依赖关系与运行方式。
> 所有源码引用均为相对仓库根目录的路径（行号为生成时的快照，仅供快速定位参考）。

Orca 是一个**面向并行 Agent 开发的新一代开源 IDE**（"Next-gen IDE for parallel agentic development"）：
把任意 CLI Agent（Claude Code、Codex、Gemini 等 30+）接入聊天 UI 或原始终端，用 git worktree 并行驱动多个 Agent，
通过 Bot、自动化、远程主机、移动端与云端中继把开发流程延伸到 Slack / 手机 / 任意机器。

## 快速事实

| 项 | 值 |
|---|---|
| 项目名 / 版本 | `orca` / 1.4.214（[package.json](../package.json)） |
| 语言与运行时 | TypeScript（~37,000 个 .ts 文件于 `src/`）+ Rust / C / Swift / Python 原生模块 |
| 桌面框架 | Electron 45.6.1（electron-vite 6 构建） |
| 前端 | React 19.3 + Zustand 5（自研分块订阅）+ Tailwind v4 + Monaco + xterm 6 beta + shadcn 原语 |
| CLI | 457 个叶子命令（72 个 spec 文件，[src/cli/specs](../src/cli/specs)） |
| 主进程领域模块 | 178 个子目录（[src/main](../src/main)） |
| 共享契约层 | 252 个子目录（[src/shared](../src/shared)），三端（main/renderer/cli）同源复用 |
| 原生模块 | 24 个（Rust crate 4 + C/ObjC/Swift 二进制 + N-API addon + 脚本运行时） |
| 移动端 | Expo 58 / React Native 0.88（独立 pnpm workspace，[mobile](../mobile)） |
| 云端 | relay（director/cell/edge）/ push 网关 / connector-wake（独立 pnpm workspace，[cloud](../cloud)） |
| 工具链 | pnpm 12.18.0 monorepo、Node ≥24.16、Bun 1.5（类型检查）、oxlint/oxfmt、vitest、electron-builder |
| 协议 | CLI↔运行时 NDJSON JSONL-RPC；移动↔桌面经 relay 的 E2EE WebSocket |

## 文档目录

| 页 | 内容 | 适合谁 |
|---|---|---|
| [01-overview.md](01-overview.md) | 项目定位、功能全景、技术栈、仓库布局 | 所有读者 |
| [02-architecture.md](02-architecture.md) | 整体架构图、五种运行形态、核心数据流、设计原则 | 架构入门必读 |
| [03-electron-main.md](03-electron-main.md) | 主进程：启动链、IPC、Agent Provider 体系、终端/daemon、工作区、持久化 | 后端/桌面开发者 |
| [04-renderer.md](04-renderer.md) | 渲染进程：store 设计、preload 桥、核心视图、主题与 i18n | 前端开发者 |
| [05-cli-runtime-rpc.md](05-cli-runtime-rpc.md) | CLI 入口/分发、RuntimeClient、RPC 协议、`orca serve` | CLI/集成开发者 |
| [06-shared.md](06-shared.md) | 共享契约层、`@orca/process-host`、WSL guest 侧 | 全体 |
| [07-native.md](07-native.md) | 24 个原生模块清单、三大深入案例、编译与分发 | 系统编程开发者 |
| [08-mobile.md](08-mobile.md) | 移动端架构、transport 分层、E2EE 配对、推送链路 | 移动开发者 |
| [09-cloud.md](09-cloud.md) | relay 家族、push 网关、connector-wake、部署 | 后端/运维 |
| [10-build-test-quality.md](10-build-test-quality.md) | 构建体系、打包、测试、类型检查、棘轮机制、CI | 全体贡献者 |
| [11-extensions.md](11-extensions.md) | 技能（Skills）/ MCP / 插件三套扩展体系 | 集成/生态开发者 |
| [12-dependency-map.md](12-dependency-map.md) | 分层依赖图、依赖规则、关键外部依赖 | 架构/维护者 |
| [13-runbook.md](13-runbook.md) | 从零搭建开发环境、常用命令、开发纪律、打包发布 | 新贡献者必读 |
| [14-agent-terminal-integration.md](14-agent-terminal-integration.md) | Agent 接入终端全链路：PTY 管线、身份识别、托管 hooks、聊天/终端双视图、接入清单 | 终端与 Agent 集成开发者 |

## 建议阅读路径

- **10 分钟了解全局**：01 → 02 → 13
- **桌面开发者**：02 → 03 → 04 → 06 → 12
- **CLI / 集成开发者**：02 → 05 → 06 → 11
- **终端 / Agent 接入**：02 → 14 → 03 → 07
- **移动 / 云端开发者**：02 → 08 → 09
- **构建 / 平台开发者**：07 → 10 → 13

## 术语速查

| 术语 | 含义 |
|---|---|
| **Provider** | 一个被接入的 Agent CLI（claude/codex/gemini…）的宿主执行面 |
| **Runtime** | 桌面 App 内的运行时中枢 `OrcaRuntimeService`（终端/会话/编排/Bots） |
| **Daemon** | 常驻后台进程，持有 PTY 与 Agent 会话，让终端在 App 重启后存活 |
| **orcad** | 可独立分发到远程主机的无头 Orca 服务端（SSH 主机 / serve 模式） |
| **Worktree** | git worktree 隔离出的并行工作区，每个可绑定一个 Agent |
| **Relay** | 云端消息中继（director/cell/edge），拼接移动端与桌面的 E2EE 会话 |
| **Bot** | 运行在 Orca 里的自动化 Agent 角色（Slack/Linear/GitHub 触发，产出 PR） |
| **棘轮（Ratchet）** | 代码质量基线机制：现存违例被冻结豁免，基线只许收缩不许增长 |
| **托管 Hooks** | Orca 写进 agent 自身配置（settings.json/config.toml）的事件回调，回投本机端口 |
