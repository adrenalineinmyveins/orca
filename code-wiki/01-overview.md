# 01 · 项目概览

[← 返回导航](README.md) · 下一篇：[02-architecture.md](02-architecture.md)

## 1. 一句话定位

Orca（`orca`，v1.4.214）是 **Bots inside your agent IDE** —— 一个开源（MIT）的并行 Agent 开发 IDE：

- **Bring your own everything**：不绑定模型厂商，接入你自己的 Claude Code / Codex / 任意 CLI Agent。
- **并行**：每个 git worktree 一个独立环境，多个 Agent 互不干扰地同时工作。
- **延伸**：Agent 不只在你桌面上 —— Bot 从 Slack/Linear/GitHub 接任务；`orca serve` 把无头服务端部署到任意 SSH 主机；移动 App 让你在手机上盯着并回复 Agent。

## 2. 功能全景

| 能力域 | 说明 |
|---|---|
| **Orca Bots** | 从 Slack/Linear/GitHub 触发 Bot 修 bug、开 PR；`SOUL.md`/`MEMORY.md` 是纯 Markdown 的 Bot 人格与记忆 |
| **Chat or Terminal** | 同一 Agent 会话可在 Chat UI 与原始终端之间无损切换（[native-chat](../src/shared/native-chat)） |
| **Orchestrate Agents** | 协调者 Agent 拆分任务、在独立 worktree 启动 worker、汇回结果（[orchestration](../src/shared/orchestration)） |
| **Run Anywhere** | 本地 / Remote Orca Server / SSH 主机 / 每 worktree 一台云 VM（[ephemeral-vm](../src/main/ephemeral-vm)） |
| **Mobile App** | iOS/Android 配对桌面，被 Agent 需要@时收到推送并直接在手机回复（[mobile](../mobile)） |
| **Review AI Output** | Diff 上按行留评注并发回 Agent（[diff-comments](../src/renderer/src/store/slices)） |
| **Git Integration** | 从 Diff 起草 commit/PR，把失败检查与 PR 评注回投给 Agent 修复（[source-control](../src/main/source-control)） |
| **Parallel Worktrees** | CoW 克隆秒级建 worktree（[worktree-cow-clone](../native/worktree-cow-clone)） |
| **内置浏览器** | Design Mode 点选元素复制 HTML/样式/选择器；Agent 可 CDP 驱动浏览器（[browser](../src/main/browser)） |
| **Orca CLI** | 457 个命令，Agent 能做用户能做的一切：建 worktree、起 worker、驱动浏览器/桌面、排自动化 |
| **Computer Use** | 无 CLI/API 时，Agent 用视觉+键鼠直接操作桌面 App 与外部浏览器（[computer](../src/main/computer)） |
| **插件** | 社区主题/编辑器/语言/面板一键安装（[plugins](../src/main/plugins)） |
| **Automations** | 定时/事件驱动的 prompt 任务（夜间依赖升级、每周 triage） |
| **Mobile Emulator** | Agent 旁跑 iOS 模拟器/Android 模拟器，自己 tap/type 验证 |
| **技能（Skills）** | 随应用分发的 SKILL.md 包，装进各 Agent 目录（[skills](../skills)） |

**支持的 Agent CLI**：Claude Code、Codex、Grok、Cursor、Copilot、Muse、DeepSeek Harness、ZCode、OpenCode、MiMo、Amp、OpenClaude、Antigravity、Pi、oh-my-pi、Hermes、Devin、Goose、Auggie、Autohand、Charm、Cline、CodeBuddy、Codebuff、Command Code、Continue、Droid、Kilo、Kimi、Kiro、Mistral Vibe、Qwen Code、Rovo Dev 等 —— 原则是 *"if it runs in a terminal, it runs in Orca"*。主进程里每个 Agent 一个同构适配目录（见 [03-electron-main.md](03-electron-main.md#provider-适配的同构模式)），接入机制详解见 [14-agent-terminal-integration.md](14-agent-terminal-integration.md)。

## 3. 技术栈

| 层 | 技术 |
|---|---|
| 桌面壳 | Electron 45.6.1（CJS main、contextIsolation preload、React 渲染） |
| 构建 | electron-vite 6（Rollup）+ electron-builder（dmg/AppImage/NSIS/deb/rpm） |
| 前端 | React 19.3、Zustand 5（自研 chunked store）、Tailwind v4、shadcn 原语、Monaco 0.55（diff/编辑器）、xterm 6 beta（终端）、TipTap（富文本聊天） |
| 服务端/主进程 | Node 24、`node:sqlite`、zod 4、WebSocket RPC |
| CLI | 同仓构建为单可执行 `orca`（tsrs/Bun 编译，Node 18 兼容启动器） |
| 原生 | Rust（terminal-host / sidecar / windows-launcher / agent-hook）、C（CoW clone / provider-exec / wayland-clipboard）、Swift（macOS 助手）、N-API addon（Windows/macOS） |
| 移动端 | Expo 58、React Native 0.88、expo-router、react-query 5、libsodium/tweetnacl（E2EE）、xterm web |
| 云端 | Node 24 (Hono+ws) on Cloud Run、Cloudflare Workers + Durable Objects、PostgreSQL |
| 测试 | vitest（多 project）、Playwright E2E（golden journeys）、golden JSON RPC 契约测试 |
| 质量 | oxlint（多配置）、oxfmt、ast-grep、knip、react-doctor、30+ 棘轮脚本 |

## 4. 仓库布局

```
/workspace
├── src/                  # TypeScript 主源码（~37k 文件）
│   ├── main/             # Electron 主进程（178 个领域子目录）
│   ├── renderer/         # React 渲染进程
│   ├── preload/          # contextBridge 桥（~110 个域 bridge）
│   ├── cli/              # `orca` CLI（457 命令）
│   ├── shared/           # 三端共享契约层（252 个子目录）
│   ├── packages/         # workspace 包（@orca/process-host）
│   ├── types/            # 全局类型声明（构建常量等）
│   └── wsl-guest/        # WSL guest 侧中继
├── native/               # 24 个原生模块（Rust/C/Swift/N-API/脚本）
├── mobile/               # 移动端（独立 pnpm workspace）
├── cloud/                # 云端 relay/push（独立 pnpm workspace）
├── config/               # 全部构建/测试/静态分析脚本与配置
├── skills/               # 随应用分发的内置技能源
├── resources/            # 打包资源（skills/plugins/bin/图标）
├── examples/             # 插件示例（不参与打包）
├── tests/                # E2E（Playwright golden journeys）、fixtures、工具
├── docs/                 # 人类文档（STYLEGUIDE、development、agents-md-refs）
├── electron.vite.config.ts # 主构建配置（main/preload/renderer 三入口）
├── pnpm-workspace.yaml   # 根 workspace（native Windows 包 + src/packages/*）
└── package.json          # 脚本矩阵（dev/build/test/check 体系）
```

要点：

- **mobile 与 cloud 是独立 pnpm workspace**（各自 lockfile），与根仓通过共享契约源码（`src/shared/remote-runtime/relay/` 等）对齐，而不是包依赖。
- **config/ 不是普通配置目录**：它是几百个 `.mjs` 脚本组成的构建/检查基础设施（构建、类型检查、棘轮、审计、CI 编排都在这里实现）。
- **`pnpm-workspace.yaml` 只收 4 个 Windows 原生 addon 包 + `src/packages/*`**：避免递归发现 mobile 导致 patch 冲突。

## 5. 规模数据（生成时快照）

| 维度 | 数量 |
|---|---|
| `src/` 下 TypeScript 文件 | ~37,066 |
| `src/main` 领域子目录 | 178 |
| `src/shared` 领域子目录 | 252 |
| `src/preload` 域 bridge | ~110（聚合进 `window.api`） |
| CLI 叶子命令 | 457（72 个 spec 文件） |
| Runtime RPC 方法组 | ~60+（194 个方法文件） |
| native 模块 | 24 |
| `.github/workflows` | 60+（主干：pr.yml 的 8 个 job 群） |
| 根 package.json 脚本 | 250+ |
