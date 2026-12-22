# 10 · 构建、测试与代码质量

[← 返回导航](README.md) · 上一篇：[09-cloud.md](09-cloud.md) · 下一篇：[11-extensions.md](11-extensions.md)

## 1. 构建体系

### 1.1 electron-vite（[electron.vite.config.ts#L183](../electron.vite.config.ts) `electronViteConfig`）

| 入口 | 要点 |
|---|---|
| **main** | 多入口 `MAIN_BUILD_ENTRY_POINTS`（index、daemon-entry、daemon-relay-entry、computer-sidecar、backend-entry、plugin-host-entry 等）；输出 CJS + `charset:'ascii'`（V8 单字节脚本）；自定义插件链：`mainChunkGrouping` 分包、体积预算守卫、沙箱脚本 bundle、locale 子集、Sucrase 冗余转换裁剪；`define` 注入 `ORCA_BUILD_IDENTITY`/PostHog key（编译期遥测门控） |
| **preload** | 不外置依赖、单字节不压缩输出 |
| **renderer** | 4 个 HTML 入口（index/popout/space/web）；React Compiler、Tailwind v4、KaTeX/WASM 内联、pdfjs 资源；独立 `cacheDir` 防 worktree 串缓存 |

### 1.2 electron-builder（[config/electron-builder.config.cjs#L357](../config/electron-builder.config.cjs)）

- 目标：mac dmg+zip（x64/arm64）、linux AppImage/deb/rpm、win NSIS；`appId com.stablyai.orca`，`orca://` 协议。
- **extraResources**：ripgrep、Bun AOT 运行时、orcad 模板、`resources/skills`、插件 launch、agent-browser、relay；`asarUnpack` 放行 CLI/daemon/worker 入口。
- **beforePack**：按平台构建 Rust 助手（journal-file-lock、orca-sidecar、orca-terminal-host、worktree-cow-clone）。
- **afterPack**（L626）：mac 助手逐一签名、node_modules 剪枝+压缩、glibc 下限校验、daemon/skills-CLI 启动冒烟、Node 编译缓存。发布到 GitHub draft release。

### 1.3 脚本矩阵（[package.json](../package.json)）

| 命令 | 作用 |
|---|---|
| `build:packages` | 编译 workspace 包（`@orca/process-host`） |
| `build:cli` | tsrs/Bun 编译 CLI（[build-cli.mjs#L19](../config/scripts/cli-build/build-cli.mjs) `buildCli`） |
| `build:electron-vite` | 主构建 |
| `build:desktop:assets` | wsl-guest + cli + electron-vite + web + mobile-web |
| `build` | desktop + native |
| `build:release` | 全链路（wsl-guest、native、computer-native、cli、electron-vite、skills 校验、web manifest、mobile-web） |
| `build:orcad` / `build:orcad-template` | orcad 服务端包 / 每个 SSH 主机拿到的服务器模板（含 pinned Node） |

## 2. 测试体系

| 层 | 配置/位置 | 说明 |
|---|---|---|
| 单元测试 | [config/vitest.config.ts#L229](../config/vitest.config.ts) | 多 project（node forks pool / node-runtime Bun 自管 pool / *-shared 共享 worker 模块缓存）；包含/排除来自 `ci-unit-files.mjs` 依赖图；强制 `ORCA_BACKGROUND_LAUNCH=1` |
| 性能契约 | `vitest.performance.config.ts` | 仅 `*.performance.test.*` |
| Bot 评测 | `vitest.bot-*-eval.config.ts` | bot-automation / bot-orchestration |
| E2E | [tests/e2e](../tests/e2e) | Playwright，electron-headless/headful 双 project；**golden-journeys/** 15 个黄金旅程覆盖 worktree 创建切换、源控提交、agent TUI 等关键用户流 |
| 组件截图 | `pnpm fixtures:shot <id>` | `*.fixture.tsx` + `defineFixture`，无 Electron 纯 Chromium 截图（~100ms/张），附 MCP server |
| 移动 RPC 契约 | [mobile/rpc-foundation](../mobile/rpc-foundation) | 100+ golden JSON，`rpc:record`/`rpc:diff` |

**测试哲学**（[AGENTS.md](../AGENTS.md)）：测试是例外而非常态 —— 用运行证明改动（CDP 截图/CLI/脚本）；只为静默回归代价高的逻辑写测试（解析器/编解码、安全边界、持久化/迁移、并发不变量）。关键用户流放 golden E2E，不写 UI 单测。

## 3. 类型检查

`pnpm tc:node | tc:web | tc:cli` = build:packages + [run-typecheck-projects-in-parallel.mjs#L21](../config/scripts/typecheck/project-execution/run-typecheck-projects-in-parallel.mjs)（`TYPECHECK_PROJECTS`）：

- 按实测堆峰值调度（node ~7GiB / web ~10GiB / cli ~2GiB），跑增量 `bun check`（pinned Bun 1.5.0），共享快照缓存 `orca-cache/bun-typecheck-v1`；CLI 项目在 Apple Silicon 用 tsrs。
- **禁止裸 `tsc`**（仓库规则）。

## 4. 代码质量工具链

| 工具 | 用途 |
|---|---|
| **oxlint** | 多套配置：性能审计、type-aware、react-doctor、design-system、dead-classes、js-plugins |
| **oxfmt** | 格式化 + lint-staged |
| **ast-grep** | 结构化扫描（`config/sgconfig.yml`）+ `lint:ast-grep-gates` |
| **knip** | 死代码审计（`audit:dead-code`） |
| **react-doctor** | React 反模式审计 |
| **check:reliability-gates** | 可靠性策略检查 |

### 棘轮机制（Ratchet）

约 30 个 `check:*-ratchet` 脚本（7 类目录：renderer-state / runtime-lifecycle / source-budget / test-quality / react-compiler / process-boundaries / native-chat），由 [run-ratchets.mjs#L25](../config/scripts/static-analysis/ratchet-runner/run-ratchets.mjs) `listRatchetScripts` 自动发现并执行。

原理：每个棘轮冻结一份基线（如 `config/max-lines-baseline.txt`）—— 现存违例被"祖父豁免"，**基线只能收缩**；新增违例即 CI 失败。渐进式收紧技术债，防止 renderer 全量订阅、阻塞调用、超长文件等问题回潮。

## 5. CI（[.github/workflows](../.github/workflows)）

主干 `pr.yml`（路径路由 39 组）的 job 群：`preflight`（lint/安全）→ `typecheck` → `test` → `cross-version-wire` → `package`（打包冒烟）→ `e2e` → `verify`（汇总门禁）。

其余 60+ 工作流：`main-push-lint`、`e2e`（build/e2e/changed-e2e）、`release-cut` / `release-javascript` / `release-mac-build`、`dev-channel-{win,linux}-{build,publish}` / `hourly-mac-build`（dev 通道）、`mobile` + mobile-{android,ios}-release、`computer-e2e`、`dependency-security`、`performance-contracts`、`rust-native`（每 crate clippy `-D warnings` + cargo test）、`ci-cache-warmup*`、`docs` 等。

## 6. 本地检查纪律（贡献者契约）

- 迭代中只跑你改过的部分：`pnpm test <file> --maxWorkers=2`、`pnpm tc:node|tc:web|tc:cli`、`oxlint/oxfmt` 你的文件；**从不跑全量**（CI 的职责）。
- 推送前跑一次 `pnpm check:changed`；**永不 `--no-verify`**。
- 检查失败：先修根因再重跑；连败两次即停下上报。
- 测试与 agent 启动的 App 一律 `ORCA_BACKGROUND_LAUNCH=1` 后台运行，绝不抢占桌面焦点（详见 [13-runbook.md](13-runbook.md#开发纪律)）。
