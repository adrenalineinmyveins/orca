# 09 · 云端服务（cloud/）

[← 返回导航](README.md) · 上一篇：[08-mobile.md](08-mobile.md) · 下一篇：[10-build-test-quality.md](10-build-test-quality.md)

独立 pnpm workspace，**只包含运行时代码与共享契约**；生产/预发 Terraform、runbook 与部署工作流在私有仓 `stablyai/orca-cloud`（镜像锁定不可变公共源修订）。

## 1. 组件总览

```mermaid
flowchart TB
    subgraph PublicInternet["公网"]
        ING["relay-ingress<br/>无状态 TLS 终结代理"]
    end
    subgraph Edge["Cloudflare Workers + Durable Objects"]
        HR["HostRelay（每 host 控制插座）"]
        SR["SpliceRelay（池化拼接 DO）"]
        FD["front-door-director"]
        CW["connector-wake<br/>ConnectorHost DO"]
    end
    subgraph CloudRun["Cloud Run"]
        RL["apps/relay<br/>同一镜像：ORCA_RELAY_ROLE<br/>= director | cell"]
        PU["apps/push<br/>推送网关（APNs key/FCM）"]
    end
    subgraph Hosts["桌面 / 移动"]
        DT["桌面 App（host）"]
        PH["手机 App"]
        CN["Slack/Linear/GitHub connector"]
    end
    DB[("PostgreSQL / SQLite<br/>cloud-database")]
    PH -->|E2EE WS| ING --> HR & SR
    PH -.->|E2EE WS 直连 cell| RL
    DT -->|E2EE WS| RL
    RL --- DB
    DT -->|挑战+登记+发送| PU
    CN -->|POST /__admin/wake| CW -->|唤醒| DT
```

## 2. relay 家族

| 应用 | 运行环境 | 职责 |
|---|---|---|
| [apps/relay](../cloud/apps/relay) | Node 24（Hono+ws）on Cloud Run | 同一镜像按 `ORCA_RELAY_ROLE` 跑 **director**（分配 host 到 cell 并协调迁移）或 **cell**（承载用户连接并 splice 帧）；PG/SQLite 双方言库、cell 预订簿、区域 rehome、edge 协调 |
| [apps/relay-edge](../cloud/apps/relay-edge) | Cloudflare Worker + DO | HostRelay（每 host 控制插座，[host-relay.ts#L27](../cloud/apps/relay-edge/src/host-relay.ts)）、SpliceRelay（池化拼接对象承载 phone/host 数据插座，[splice-relay.ts#L42](../cloud/apps/relay-edge/src/splice-relay.ts)）、front-door-director、object store |
| [apps/relay-ingress](../cloud/apps/relay-ingress) | TLS 终结代理 | 加签名 ingress header 后重源到 edge Worker，WS 升级后为裸字节管道（[proxy.ts#L36](../cloud/apps/relay-ingress/src/proxy.ts) `createIngressProxy`） |
| [apps/relay-fence-broker](../cloud/apps/relay-fence-broker) | 私有 IAM-only 服务 | 持有 GCS mutation lease 与 Terraform checkout，执行 FENCE_SOURCE / SUPERSEDE_TARGET 窄 Compute 变更（[mutation-lease.ts#L31](../cloud/apps/relay-fence-broker/src/mutation-lease.ts) `GoogleStorageMutationLease`） |

关系：公网流量走 ingress → edge Worker(DO)；apps/relay 的 director/cell 与 edge 并存互备（evacuation、fence）。

**relay 的安全模型**：只做帧拼接（splice），双端各自与 relay 建 E2EE WebSocket，relay 看不到明文、两端地址互不可见。

## 3. push 与 connector-wake

- **[apps/push](../cloud/apps/push)**（独立 Cloud Run）：移动推送网关。持有 APNs key；FCM 凭据来自运行时 service account。桌面用与 relay 相同的 X25519 密钥应答加密挑战换 24h 会话，为每台配对手机注册原生 token 并请求推送；每事件一条通知、按 host 配额限流、token 报失效即注销。通知 socket 仅用于实时撤销与重连对账。入口 [push-server.ts#L63](../cloud/apps/push/src/push-server.ts) `createPushServer`。
- **[apps/connector-wake](../cloud/apps/connector-wake)**：Cloudflare Worker，每 host 一个 `ConnectorHost` Durable Object（[connector-host.ts#L30](../cloud/apps/connector-wake/src/connector-host.ts)）；connector 发布方 `POST /__admin/wake` 唤醒离线桌面。

## 4. packages

| 包 | 职责 |
|---|---|
| [relay-contract](../cloud/packages/relay-contract) | relay/桌面/移动三方共享线协议：帧、close codes、admission 预算、splice 状态机、ingress header、proof transcript |
| [push-contract](../cloud/packages/push-contract) | push 网关契约：设备注册、host 挑战、发送消息、限额 |
| [connector-contract](../cloud/packages/connector-contract) | Orca↔connector 服务契约：Slack/Linear/GitHub/Discord 消息、webhook envelope、wake |
| [cloud-database](../cloud/packages/cloud-database) | PG/SQLite 双方言抽象 + leader 锁 + LISTEN/NOTIFY |
| [postgres-schema](../cloud/packages/postgres-schema) | 带锁重试与目录预检的 schema 应用（[apply-postgres-schema.ts#L111](../cloud/packages/postgres-schema/src/apply-postgres-schema.ts)） |

## 5. 端到端数据流

1. **配对**：手机扫码与桌面配对（`mobile/app/pair-scan.tsx`、`mobile/src/pairing/`），取得 relay endpoint 与桌面公钥。
2. **消息**：手机和桌面各自向 relay cell（或 ingress→edge Worker）建出站 WebSocket，E2EE 配对后 relay 把两会话拼接转发；LAN 下可直连桌面 6768 并在可达性变化时升级/回落 relay。
3. **推送**：手机 token 经 RPC→桌面→push 网关（挑战+登记+发送）→APNs/FCM 系统横幅；connector 事件经 connector-wake 唤醒桌面。

## 6. 部署与本地开发

- relay 与 push 各有 Dockerfile（node:24-alpine 按摘要锁定、多阶段、非 root 跑 dist）；relay-edge / connector-wake 用 `wrangler.jsonc` 部署 Worker。
- 本地：`pnpm build` / `pnpm test`；PG 测试用 `docker run postgres:16`。
- 安全审查记录：[cloud/docs/relay-security-2026-10-21.md](../cloud/docs)。
