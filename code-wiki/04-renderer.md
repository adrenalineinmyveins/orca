# 04 · 渲染进程与 Preload（src/renderer · src/preload）

[← 返回导航](README.md) · 上一篇：[03-electron-main.md](03-electron-main.md) · 下一篇：[05-cli-runtime-rpc.md](05-cli-runtime-rpc.md)

## 1. 入口与布局

- **入口** [src/renderer/src/main.tsx](../src/renderer/src/main.tsx#L87)：React 挂载前完成副作用安装（commit 诊断钩子、崩溃面包屑、键盘路由 `installAppKeyboardRouter`、WSL 状态转发、主题缓存应用），随后以 `StrictMode > I18nProvider > RendererRoot`（内含 `RecoverableRenderErrorBoundary`）渲染；bot 窗口预热 `NativeChatView` 懒块。
- **App 壳** [App.tsx#L90](../src/renderer/src/App.tsx#L90)：无路由库。全局壳 = 窗口 chrome（`useWindowControlsOverlay`、Linux 平铺、mac 红绿灯 CSS 变量）+ `AppWorkspaceShell` + `AppRootSurfaces` + 全局对话框宿主 + 懒加载后台服务。
- **页面切换靠 store**：`activeView` 驱动 [AppWorkspaceShell.tsx#L115](../src/renderer/src/app-shell/AppWorkspaceShell.tsx)（settings/skills/artifacts/tasks/automations/activity/space/mobile/plugins 均 `lazy()`）；工作区主表面是 `TerminalWorkbenchContainer > Terminal`。
- **布局层级**：`AppRail`（图标栏）+ `AppShellLeftColumn`（Titlebar 控件 + `Sidebar` 工作区列表）+ 内容列 + 保留式 `RightSidebar`（explorer/source-control）+ 浮动终端面板；决策集中在 [chrome/use-app-chrome-layout.ts#L31](../src/renderer/src/app-shell/chrome/use-app-chrome-layout.ts) `useAppChromeLayout`。
- **分栏 pane 体系**：[lib/pane-manager](../src/renderer/src/lib/pane-manager)（树结构、拖拽、生命周期）。

## 2. 状态管理（Zustand + 自研分块订阅）

仓库规则（[src/renderer/src/store/AGENTS.md](../src/renderer/src/store/AGENTS.md)）：读用 `useAppStoreKey/useAppStoreEntry/useAppStoreFields`，写用 `appStoreActions`。

```mermaid
flowchart LR
    subgraph Store["useAppStore（createChunkedStore，60+ slice 洋葱装饰）"]
        S1[store/index.ts#L105]
        S2[create-chunked-store.ts#L13<br/>subscribeKeys 按变更 key 分桶通知]
    end
    subgraph ReadHooks["最小订阅读 hooks（useSyncExternalStore）"]
        H1[useAppStoreKey#L41<br/>单字段]
        H2[useAppStoreFields#L103<br/>字面量元组，FixedFields 防漏订阅]
        H3[useAppStoreEntry#L161<br/>keyed record 行（workspace/tab/pane）]
    end
    A[actions.ts#L81<br/>appStoreActions：Proxy 缓存稳定分发器]
    Store --> ReadHooks
    A -->|写| Store
```

- 所有 hook 尊重 `retained-views` 冻结快照：后台视图不更新，回前台续读。
- 设计意图：最小订阅、selector 返回原语或稳定引用（`useShallow`）、频繁 record 写用 `record-transitions` 标注精确变更 ID；CI 有 wildcard 订阅棘轮防止退化。

## 3. Preload 桥

- **总装配** [src/preload/index.ts#L234](../src/preload/index.ts#L234)：聚合约 110 个域 bridge 为 `api` 对象（`satisfies PreloadApi`），contextIsolation 时 `contextBridge.exposeInMainWorld('api', api)`；类型契约在 [preload/api-types.ts](../src/preload/api-types.ts)。
- **每个 bridge 是薄封装**：如 [api/native-chat/native-chat-bridge.ts#L25](../src/preload/api/native-chat/native-chat-bridge.ts) —— `ipcRenderer.invoke('nativeChat:readSession', …)`；流式用 `subscriptionId → listener` Map + `ipcRenderer.on('nativeChat:appended')`。
- preload 下还有独立 guest 入口：`browser-guest.ts`、`browser-offscreen-page.ts`、`plugin-frame-guest.ts`（浏览器/插件 iframe 的宿主脚本）。
- **远程主机替代通道**：远程环境不经 contextBridge，走 `renderer/src/runtime/rpc/`（`callRuntimeRpc`）——本地 IPC 与远程 RPC 对消费方统一为同一传输接口。

## 4. 核心视图

| 视图 | 入口 | 说明 |
|---|---|---|
| Agent 聊天 | [components/native-chat/NativeChatView.tsx#L13](../src/renderer/src/components/native-chat/NativeChatView.tsx) | structured（`NativeChatStructuredSession` + `BotChatRoom` + workers provider）与 bridge 两种模式；会话读取经 [session/terminal/read/native-chat-session-transport.ts#L253](../src/renderer/src/components/native-chat/session/terminal/read/native-chat-session-transport.ts)（本地 IPC / 远程 RPC 双通道） |
| 终端 | [components/terminal/workbench/Terminal.tsx#L6](../src/renderer/src/components/terminal/workbench/Terminal.tsx) | `TerminalSurface` + `use-terminal-controller`；xterm 实例在 [lib/pane-manager/pane-dom-creation.ts#L34](../src/renderer/src/lib/pane-manager/pane-dom-creation.ts) 创建（Search/Serialize/WebLinks 插件、WebGL 渲染、`StableCellFitAddon`）；PTY 数据经 `terminal-pane/pty-transport/` |
| Diff / 审查 | [components/editor/diff](../src/renderer/src/components/editor/diff) | monaco-view、`review/DiffNotesSendMenu`、sections、large-files、combined-diff；评论状态在 `store/slices/diff-comments`，PR 审查在 `components/github/` |
| 浏览器 | [components/browser-pane](../src/renderer/src/components/browser-pane) | Electron `<webview>` guest 架构，按域分模块（navigate/annotate/devtools-dock/agent-cursor/history…） |
| 文件树 | [components/right-sidebar/file-explorer](../src/renderer/src/components/right-sidebar/file-explorer) | `FileExplorerFilesTreePane` + watch/mutations/navigation |
| 设置 | [components/settings/Settings.tsx](../src/renderer/src/components/settings/Settings.tsx) | 按域分子目录（accounts/agents/appearance/browser/editor/cli…） |

## 5. 组件与样式体系

- [components/ui](../src/renderer/src/components/ui)：shadcn 原语层（~60 个文件：button/dialog/command/context-menu/popover/tabs/virtualized-list…），每个含 `*.fixture.tsx` 供 `pnpm fixtures:shot` 截图（无需 Electron）。
- 业务组件按功能域分约 60 个目录，配合 `error-boundaries/RecoverableRenderErrorBoundary`（每表面独立 boundaryId）与 `lazy-with-retry` 懒加载。
- **设计系统唯一 token 源**：[assets/main.css](../src/renderer/src/assets/main.css)（Tailwind v4 `@theme inline` 映射 CSS 变量到语义色/字号；`dark`、`can-hover`、`reduce-effects` 变体）。规则见 [docs/STYLEGUIDE.md](../docs/STYLEGUIDE.md)：不得发明新的色值/字号/阴影层级。

## 6. i18n

[i18n/i18n.ts](../src/renderer/src/i18n/i18n.ts)：i18next + react-i18next；非英语 catalog 以 `?url` 模块懒加载（de/es/fr/ja/ko/pt/ru/tr/zh/zh-Hant），带请求去重与超时回退；支持插件语言包。[I18nProvider.tsx#L15](../src/renderer/src/i18n/I18nProvider.tsx) 订阅 `settings.uiLanguage`；组件用 `useTranslate`，键形如 `t('auto.App.df1d56bf87', 'Default English')`。

## 7. 一次完整调用的样例（nativeChat 会话读取）

1. **渲染层**：`localNativeChatTransport.readSession = (…) => window.api.nativeChat.readSession(…)`（[native-chat-session-transport.ts#L44](../src/renderer/src/components/native-chat/session/terminal/read/native-chat-session-transport.ts)）。
2. **Preload**：`ipcRenderer.invoke('nativeChat:readSession', {…})`；订阅式 `subscribe` 注册 `subscriptionId → onFrame`，帧经 `ipcRenderer.on('nativeChat:appended')` 分发。
3. **主进程**：[src/main/ipc/native-chat.ts#L283](../src/main/ipc/native-chat.ts) `registerNativeChatHandleChannels` 注册 handler；追加帧 `sender.send('nativeChat:appended', payload)` 推回。
4. **远程主机分支**：`createRuntimeNativeChatTransport` 改用 `window.api.runtimeEnvironments.subscribe({selector, method: 'nativeChat.subscribe', …})` RPC 流，含断线重连与按 id 合并重放。

## 8. 关键文件速查

| 名称 | 位置 | 职责 |
|---|---|---|
| 渲染根挂载 | [src/renderer/src/main.tsx#L87](../src/renderer/src/main.tsx) | 挂载与启动副作用安装 |
| `App` | [App.tsx#L90](../src/renderer/src/App.tsx) | 全局壳：chrome、服务、对话框宿主 |
| `AppWorkspaceShell` | [app-shell/AppWorkspaceShell.tsx#L140](../src/renderer/src/app-shell/AppWorkspaceShell.tsx) | rail/侧栏/工作台/右栏布局组装 |
| `useAppStore` | [store/index.ts#L105](../src/renderer/src/store/index.ts) | store 创建（60+ slice 洋葱装饰） |
| `createChunkedStore` | [store/create-chunked-store.ts#L13](../src/renderer/src/store/create-chunked-store.ts) | key 级订阅的分块 Zustand |
| 三个读 hooks | [store/use-app-store-keys.ts](../src/renderer/src/store/use-app-store-keys.ts)（#L41/#L103/#L161） | 单字段 / 多字段 / keyed record |
| `appStoreActions` | [store/actions.ts#L81](../src/renderer/src/store/actions.ts) | Proxy 命令分发（零订阅稳定分发器） |
| preload 暴露 | [src/preload/index.ts#L234](../src/preload/index.ts#L234) | `window.api` 暴露 |
| `NativeChatView` | [components/native-chat/NativeChatView.tsx#L13](../src/renderer/src/components/native-chat/NativeChatView.tsx) | agent 聊天主视图 |
| `Terminal` | [components/terminal/workbench/Terminal.tsx#L6](../src/renderer/src/components/terminal/workbench/Terminal.tsx) | 终端工作台入口 |
| `createPaneDOM` | [lib/pane-manager/pane-dom-creation.ts#L34](../src/renderer/src/lib/pane-manager/pane-dom-creation.ts) | 创建 pane DOM 与 xterm 实例 |
| `I18nProvider` | [i18n/I18nProvider.tsx#L15](../src/renderer/src/i18n/I18nProvider.tsx) | 语言加载与切换 |
