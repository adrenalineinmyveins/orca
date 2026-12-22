# 11 · 扩展体系：技能 / MCP / 插件

[← 返回导航](README.md) · 上一篇：[10-build-test-quality.md](10-build-test-quality.md) · 下一篇：[12-dependency-map.md](12-dependency-map.md)

Orca 有三条互相独立的能力扩展通道，均遵循"受信任边界隔离"原则。

## 1. 技能（Skills）

技能 = 打包的 `SKILL.md` 指令集（Agent 可读的操作指南），随应用分发，运行时装进各 Agent 自己的技能目录。

**分发链**：

```mermaid
flowchart LR
    S["仓库根 skills/<br/>（11 个内置技能源）"] --> G["generate-skill-bundle-manifest.mjs<br/>（config/scripts/skills/）<br/>摘要+安装字节 → resources/skills/"]
    G --> EB["electron-builder extraResources<br/>→ 应用 Resources/skills"]
    EB --> BSI["src/main/skills/bundled-skill-install/<br/>运行时按 provider 解析安装根"]
    BSI --> AG["各 Agent 技能目录<br/>（claude/codex/... 的 skills/）"]
```

| 环节 | 说明 |
|---|---|
| [skills/](../skills) | 内置技能源（orca-cli、orca-computer-use、orca-emulator、orca-jira、orchestration 等 11 个） |
| [generate-skill-bundle-manifest.mjs#L14](../config/scripts/skills/bundle-generation/generate-skill-bundle-manifest.mjs) | 生成 current-manifest.json + released-digests.json（add-only 摘要账本，防降级） |
| [bundled-skill-targets.ts#L19](../src/main/skills/bundled-skill-install/bundled-skill-targets.ts) | `BundledSkillTargetRoot`：role 为 shared/agent，按 provider 解析安装根，并校验新鲜度 |
| CLI | `orca skills list/get/install/update/share`（[src/cli/skills](../src/cli/skills)） |
| 主进程 | [src/main/skills](../src/main/skills)：`install/skill-install-transaction.ts#L129` `installLocalSkillPackage` + cloud/sharing/bundle-archive/runtime-transfer |

## 2. MCP（Model Context Protocol）

两个方向：

| 方向 | 实现 | 说明 |
|---|---|---|
| **Orca 作为 MCP server**（把能力暴露给 agent） | [src/cli/mcp/mcp-stdio-bridge](../src/cli/mcp) | `orca mcp stdio-bridge` —— CLI 入口特判的零依赖快路径，免加载全量 specs；agent 以 MCP client 身份调用 Orca 能力 |
| **Orca 作为 MCP client**（聚合外部 server） | [src/main/mcp-servers](../src/main/mcp-servers) | `mcp-host-list.ts#L156` `readMcpHostList`：解析各 agent 配置文件中声明的 MCP server、健康检查、与插件 server 同步 |
| **远端技能 server** | [src/main/mcp-skills](../src/main/mcp-skills) | `mcp-skills-client.ts#L27` `McpSkillsServer` 以 stdio/http 连接外部/远端 MCP 技能服务器，`mcp-skills-listing.ts` 做列表聚合 |

## 3. 插件（Plugins）

社区扩展（主题、编辑器、语言、面板），一键安装，**在独立进程里运行**：

| 层 | 位置 | 职责 |
|---|---|---|
| 服务 | [plugins/plugin-service.ts#L54](../src/main/plugins/plugin-service.ts) | `class PluginService`：贡献点（contribution points）、consent、installation、catalog |
| 隔离宿主 | `workers/plugin-host-entry.ts`（独立构建入口） | 插件代码跑在专用 worker 进程，渲染侧经 iframe guest（`preload/plugin-frame-guest.ts`） |
| UI | `renderer/src` 的 plugins 相关组件 | 插件目录浏览/安装（见 [01-overview.md](01-overview.md) 功能表） |
| 示例 | [examples/](../examples) | hello-orca、hello-components、hello-tsx、hello-worker-panel、orca-gleam-syntax（`orca-plugin.json` + `main.mjs`/`panel.html`；不参与打包） |

## 4. 三通道对比

| 维度 | 技能 | MCP | 插件 |
|---|---|---|---|
| 本质 | 给 Agent 的 Markdown 指令包 | 标准工具协议（双向） | 扩展 Orca 自身 UI/编辑器/主题 |
| 信任模型 | 装入 Agent 目录，Agent 自主读取 | 外部进程/远端 server | 隔离 plugin-host 进程 + consent 门 |
| 作用对象 | Agent 行为 | 工具能力 | 桌面应用功能 |
| 典型入口 | `orca skills install` | `orca mcp stdio-bridge` | 设置页/插件目录一键安装 |
