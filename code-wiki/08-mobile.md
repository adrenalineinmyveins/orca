# 08 · 移动端（mobile/）

[← 返回导航](README.md) · 上一篇：[07-native.md](07-native.md) · 下一篇：[09-cloud.md](09-cloud.md)

独立 pnpm workspace（自带 [pnpm-workspace.yaml](../mobile/pnpm-workspace.yaml) 与 lockfile），**React Native + Expo** 应用，与桌面配对后可在手机上监控并回复 Agent。

## 1. 技术栈与入口

| 项 | 值 |
|---|---|
| Expo | ~58.1.3（expo-router 文件路由） |
| React Native / React | 0.88.2 / 19.3.1 |
| 数据层 | @tanstack/react-query 5.108.7 |
| 终端 | xterm 6 beta（web 容器） |
| E2EE | react-native-libsodium + tweetnacl |
| 其他 | i18next、zod、react-native-webview/web |

入口 [mobile/index.js](../mobile/index.js)：装复数规则 polyfill、headless 通知后台撤销处理、E2EE 原生绑定、崩溃捕获，最后引 `expo-router/entry`。

路由（[mobile/app](../mobile/app)）：配对（`pair.tsx` / `pair-scan.tsx` / `pair-confirm.tsx`）、sign-in、index（主机列表）、notifications、settings 系列（terminal/voice/appearance/browser）、troubleshoot、new-workspace。

## 2. 核心结构

```mermaid
flowchart TD
    subgraph App层
        APP["mobile/app（expo-router 路由）"]
        SRC["mobile/src（~50 领域目录）<br/>session 聊天视图 · terminal · pairing<br/>host-catalog · host-credentials · notifications"]
    end
    subgraph Transport["mobile/src/transport 分层"]
        CONN["connection/ 连接状态机<br/>endpoint 生命周期·迟滞·直连探针"]
        REL["relay/ RPC 会话·凭证轮换<br/>重连控制器·直连→中继升级·看门狗"]
        RPC["rpc/ 帧封装·请求追踪<br/>流注册·终端二进制帧路由"]
        ENC["encryption/ 配对 E2EE v2<br/>设备密钥认证·原生编解码绑定"]
    end
    FOUND["mobile/rpc-foundation<br/>100+ golden JSON 契约"]
    APP --> SRC --> Transport
    Transport --> FOUND
```

- **会话视图**：`src/session/`（`MobileSessionRouteScreen` / `MobileSessionSurface` + `use-mobile-session-*` 控制器族）。
- **契约共享**：与桌面共享的协议放根仓 [src/shared/remote-runtime/relay](../src/shared/remote-runtime/relay)（如 `client/relay-e2ee-link.ts#L61` `RelayE2eeLink`）。
- **golden JSON 契约测试**：[mobile/rpc-foundation](../mobile/rpc-foundation)（配对竞态、会话创建、通知流、推送注册等 100+ 用例 + `live-probe/`），配 `pnpm rpc:record` / `rpc:diff` 守护移动↔桌面 RPC 契约不回归。
- **局域网直连**：桌面在 **6768 端口**承载移动 WebSocket RPC（`transport/rpc/direct-rpc-connect.ts`）；远程时走 relay，可达性变化时升级/回落（`mobile-relay-direct-upgrade.ts`）。

## 3. 原生模块与插件

| 模块 | 职责 |
|---|---|
| [modules/orca-crash-capture](../mobile/modules) | 崩溃捕获 |
| modules/orca-gzip-utf8-codec | gzip+UTF8 帧编解码 |
| modules/orca-mobile-web-shell | web 容器（终端等） |
| modules/orca-notification-dismissal | 通知撤销（配合 `src/notifications/dismissal/`） |
| modules/orca-play-store-presence | Android 在线状态 |
| modules/orca-reserved-regions | iPhone 折叠/摄像头遮蔽区域 |
| modules/orca-window-controls-inset | 窗口控件边距 |
| [packages/expo-two-way-audio](../mobile/packages) | 双向语音流原生模块（语音输入） |
| [plugins](../mobile/plugins) | 构建期 Expo config plugin（Android 签名/旋转锁、iOS pod 版本等） |

## 4. 推送链路

```
手机（FCM/APNs 原生 token，不用 Expo push 服务）
  │ push-registration.ts#L296 startPushTokenSync
  │ mobile-push-registration-operations.ts#L38 sendRegister（RPC 注册到配对桌面）
  ▼
桌面 App ──X25519 挑战 + 登记──▶ 云端 push 网关 ──▶ APNs / FCM 系统横幅
```

- 原始 token 获取：`src/notifications/push-registration/push-token.ts#L30` `getDevicePushToken`。
- 租约续期：`mobile-push-lease-renewal.ts#L3`。
- Firebase 项目 `onorca-cloud`（[google-services.json](../mobile/google-services.json)）；APNs 环境随 `ORCA_IOS_APS_ENVIRONMENT` 切换（[app.config.js](../mobile/app.config.js)）。
- 通知 socket 仅用于实时撤销与重连对账；横幅只走 APNs/FCM。

## 5. 关键函数速查

| 名称 | 位置 | 职责 |
|---|---|---|
| `connectMobileRelayRpcSession` | [src/transport/relay/mobile-relay-rpc-session.ts#L40](../mobile/src/transport/relay/mobile-relay-rpc-session.ts) | 经 relay 建立移动 RPC 会话（请求追踪、看门狗） |
| `RelayE2eeLink` | [src/shared/remote-runtime/relay/client/relay-e2ee-link.ts#L61](../src/shared/remote-runtime/relay/client/relay-e2ee-link.ts) | 移动/桌面共享的配对 E2EE 链路 |
| `getDevicePushToken` | [src/notifications/push-registration/push-token.ts#L30](../mobile/src/notifications/push-registration/push-token.ts) | 获取原始 APNs/FCM token |
| `startPushTokenSync` | [src/notifications/push-registration.ts#L296](../mobile/src/notifications/push-registration.ts) | token 同步并向各配对桌面注册 |

## 6. 本地开发

- 独立安装：`pnpm -C mobile install --frozen-lockfile`（lockfile 变更后必须重跑）。
- 契约测试：`pnpm rpc:record` / `pnpm rpc:diff`（[mobile/package.json](../mobile/package.json)）。
- 发布：fastlane（[mobile/fastlane](../mobile/fastlane)）+ CI 的 mobile-{android,ios}-release 工作流。
