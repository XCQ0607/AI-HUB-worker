# Changelog

All notable changes to **AI-HUB-worker** (`XCQ0607/AI-HUB-worker`) will be documented in this file.

## v1.0.4 (2026-12-20)

### 上游 `db2970f8`（v0.1.35）同步：设备自动绑定回执与 Blob 访问续期

- **同步上游 `WNLUO/dsh-mobile-server` 至 `db2970f8`（relay `v0.1.35`）**：更新 `protocol/upstream.lock.json` 与 `worker/src/protocol.generated.ts`。
- **一码一设备自动绑定握手兼容与回执**：
  - 修复限制模式下 `admitHandshake()` 对未满额新激活码携带 `x-dsh-device` 握手时提前拒连的问题：未绑满时放行握手，由 `0x01 register` 自动落库绑定（同时记录宿主上报的 `name`），满额或已吊销设备在握手与注册两处统一返回清晰拒绝原因；
  - `0x02 registered` 回执在限制模式绑定成功后附带 `licenseDevice` 与 `licenseBoundAt`（ISO 时间串），未绑定时不输出。
- **Blob 按最近访问续期与 `creds-only` 回执**：
  - `0x02 registered` 的 `blobUpload` 新增 `ttlSeconds`（604800）与 `credsAck: true`；
  - `0x1D blobPut` 收到空 `cipher` 的 `creds-only` 续期帧（支持 `id=N` 与 `id=0`）时刷新 `creds` 与 `updated` 并回 `{ ok: true, credsOnly: true, miss: false }`，目标不存在或已过期时回 `{ ok: false, credsOnly: true, miss: true }`；
  - `blobGet` 读命中时同步刷新 `updated` 时间戳，避免静置会话满 7 天被误淘汰。
- **控制台 UX 优化**：优化「激活码」页面限制模式提示与已绑定设备抽屉（展示宿主名、可复制宿主实例 ID 及自动绑定说明）；更新「存储与推送」页 R2 历史密文滑动 TTL 与续期说明。

## v1.0.3 (2026-12-15)

### 上游 v0.1.35 协议与连接治理同步

- **同步上游 `WNLUO/dsh-mobile-server` 至 `388419d5`（relay `v0.1.35`）**：放宽 `scripts/sync-protocol.mjs` 操作码上限至 `0x1F`，同步新增帧类型 `blobOffsetQuery (0x1F)` 至 `protocol/upstream.lock.json` 与 `worker/src/protocol.generated.ts`。
- **分片上传 `0x1F` offset 查询与断点续传**：`Hub` 新增 `0x1F blobOffsetQuery` 处理（复用 `0x1D` 同 id 回 `query: true` 进度）；临时上传由 90 秒片间空闲回收改为创建时刻起算 30 分钟 TTL；非法片只回 `ok: false` 而不销毁已有进度，提交后保留 `done: true` 供查询，`0x1E blobDelete` 命中在途 key 时同步清理。
- **公用中转按设备限流与业务空闲治理（`PUBLIC_RELAY_LIMITS`，默认关闭）**：新增 `TokenBucket` 按实例读写同桶限速（默认 `125000` 字节/秒 ≈ 1 Mbps，控制帧与心跳不占额，重连继承余量，超额仅拒当前流不关隧道）及业务帧空闲断链（默认 `300000` 毫秒 = 5 分钟，`PING`/`PONG` 不刷新）；支持 `env.json`、`scripts/deploy.mjs` 与控制台「系统设置」实时切换与调参。
- **文档更新**：同步更新 `README.md`、`env-template.json` 与 `.github/workflows/upstream-watch.yml`。

## v1.0.2 (2026-12-09)

### 上游 v0.1.33 – v0.1.34 协议与安全同步

- **同步上游 `WNLUO/dsh-mobile-server` 至 `ac4b02ea`（relay `v0.1.34`）**：更新 `protocol/upstream.lock.json` 与 `worker/src/protocol.generated.ts`。
- **OTA Ed25519 签名存储、回传与发布审计**：`ota_releases` 自动迁移新增可空 `signature` / `key_id` 列；`/publish` 支持可选 `signature` 与 `key_id` 查询参数（覆盖同版本时同步刷新签名）；`/latest` 原样回传 `signature` 与 `keyId`；控制面 Bearer Token 与管理员面板发布均记录 `ota.publish` 审计日志（含 `sha256`、`signature=present|none`、`keyId` 与来源 IP）。
- **隧道注册回执 `tunnelAuth`**：`0x02 registered` 新增 `tunnelAuth`（`"secret"` / `"none"`），让新版宿主面板准确感知中转是否开启注册密钥校验。
- **离线镜像密文信封透传与防冻结吊销**：`0x17 sync` 放行端到端加密信封（base64 字符串或含 `env` 字段的对象）原样存储与回传；当同步帧正文畸形或超限被拒时，仍刷新已有条目的 `creds` 凭据摘要，确保设备吊销立即生效。
- **安全审计加固（对齐上游 `d70a5238`）**：
  - SSE 每设备配额改按请求出示凭据的 SHA-256 摘要计算（不再信任可伪造的 `X-Dsh-Device`，且凭据原文不驻留内存）；
  - 隧道握手准入（`admitHandshake`）支持按 `x-dsh-device` 只读校验设备绑定状态；
  - 注册帧 `instanceId` 超过 128 字节直接拒绝返回 `instance_id_too_long`，新增在线隧道数上限防护（`too_many_tunnels`）；
  - 节点联邦主控地址 `PLATFORM_MASTER_URL` 强制校验为 `https://`（或本地开发回环地址），拒绝明文公网 HTTP 防止中间人篡改 `admissionMode`。
- **管理控制台 UI 升级**：OTA 页面新增签名状态列（含 `keyId` 展示与一键复制签名）及发布弹窗可选签名/密钥标识输入；系统设置与节点联邦页面清晰展示 `tunnelAuth` 状态及非 HTTPS 主控地址安全告警；同步更新 `README.md` 与 `env-template.json`。

## v1.0.1 (2026-11-28)

### 上游协议同步与架构精简

- **同步上游 `WNLUO/dsh-mobile-server` 至 `aa8e96a9`（relay `v0.1.32`）**：更新 `protocol/upstream.lock.json` 与 `worker/src/protocol.generated.ts`，从 `OWNED_PATHS` 移除 `/api/mobile/v1/push-token`，从协议帧表 `T` 移除 `pushRegister (0x1A)` 与 `pushSend (0x1B)`。
- **移除中转侧 APNs 离线推送**：离线推送改由总控（`dsh-directory`）负责。删除 `worker/src/apns.ts`、`/api/mobile/v1/push-token` 路由、`T.pushRegister` / `T.pushSend` 帧处理、管理端 `/push/tokens` 与 `/push/test` 接口、部署脚本与 `env-template.json` 中的 `APNS_*` 配置项，以及控制台的 APNs 状态卡片、令牌管理面板与相关审计筛选。
- **移除中转侧实例迁移台账（`0x1C`）**：对齐上游 `32552241`（`v0.1.31`），设备地址发现改由总控负责。移除 `T.migrate` 帧处理（协议常量 `0x1C` 保留以兼容宿主，中转按未知帧静默忽略）、离线 `x-dsh-migrated-to` 503 重定向分支、管理端 `/migrations` 接口，以及控制台「迁移台账 0x1C」标签页、实例迁移状态徽标与登记弹窗。
- **文档更新**：更新 `README.md` 架构说明与环境变量表，移除 APNs 与迁移台账相关描述。

## v1.0.0 (2026-11-22)

### 协议对齐与隧道核心

- **上游协议 v0.1.30 对齐（`0x01`–`0x1E`）**：保持 `HEADER_LEN = 9` 与全部 30 个二值帧指令，不新增 `0x1F+` 私有指令；`protocol/upstream.lock.json` 锁定基线为 `e729dd85 / v0.1.30`。拦截 `/api/relay/**` 控制面路径，对齐无头 `/api/mobile/v1/pair` 的 `503` JSON 响应。
- **注册帧与拒绝语义**：`0x01 register` 支持 `secret` / `version` / `license` 校验（不再读 `pairingCode`）；`0x0C wsError` 在 `id=0` 时返回 `bad_register_secret` / `plugin_too_old` / `instance_mismatch`；`0x0F wsClose` 解析 2 字节 code 与可选 UTF-8 reason。
- **压缩响应透传**：Durable Object 侧对已带 `content-encoding` 的上游响应启用 `encodeBody: 'manual'`（外层 Worker 保持 `automatic` 以匹配 `DO.fetch()` 跨边界自动解压），修复二次压缩导致首次配对 `HTTP 200` 解析失败。
- **blob 分片上传**：绑定 R2 时 `0x02 registered` 下发 `blobUpload: { maxChunkBytes, maxBlobBytes }`；`0x1D blobPut` 支持非零 `id` 的逐片收片与 ack，校验首片 `offset = 0`、`offset === nextOffset`、非尾片 `offset + 片长 < total`、尾片 `offset + 片长 === total`。未绑定 R2 或宿主不支持时回退 `id=0` 整包语义。
- **R2 multipart 存储**：单条密文上限提升到 64 MiB，按 5 MiB 等长分片通过 R2 multipart 流式写入（`uploadPart` / `complete` / `abort`），不再占用 DO 内存；每实例总量 256 MiB，超限先淘汰该实例最旧条目，7 天 TTL 自动过期。
- **分片上传生命周期**：失败 ack 丢弃临时上传并保留旧完整 blob，宿主以新 id 从零重推；片间空闲 90 秒由 `alarm()` 回收，断线时 `dropTunnel` 一并 `abort` 未完成的 multipart 会话。
- **上游 5xx 镜像回退**：可缓存的列表读请求在上游返回 5xx 时，于写出响应头之前改用旧镜像响应（`200` + `x-dsh-relay-mirror: stale`）并取消上游请求；`fresh`、分页、归档、写操作、无缓存及凭据无效的请求保留原响应。
- **MirrorStore 热缓存**：内存指纹去重，内容变更立即落盘、未变的 `0x17 sync` 跳过 SQLite 写入，支持 1 小时保活续期与断线 / Alarm 强制刷盘，避免 DO 休眠丢失变更。
- **连接护栏与 DO 省唤醒**：单隧道 `MAX_PENDING = 256`、全局 `MAX_SSE_CONNECTIONS = 64`、单设备 `MAX_SSE_PER_DEVICE = 3`（超限顶流淘汰）；心跳间隔可配置（默认 `40s`，范围 10–60s），无隧道且非被控模式时自动取消 Alarm。
- **其他核心修复**：修复手机 WebSocket 帧跨实例校验与 `cancel()` 挂起 Promise；修复 `0x1B pushSend` 读取 `pushKind`、Master 交还 Slave 权限解锁、OTA `/latest` SemVer 排序、R2 Blob 跨实例键隔离与批量删除、`0x1C migrate` 校验。
- **边缘 PoP 识别**：提取 `req.cf?.colo` / `country` 展示边缘节点位置，并剥离外部伪造的 `x-aihub-*` 请求头。

### 准入、分发与运维

- **激活码生命周期**：开放 / 限制两种准入模式，`x-dsh-license` 校验；支持到期时间 `expires_at`、续期、多机配额、吊销与恢复、批量操作及 CSV / TXT 导出。
- **7 平台 Webhook 与告警**：Bark、Telegram Bot（HTML 转义）、飞书（HMAC 签名）、钉钉、企业微信、Discord、自定义 HMAC Webhook；严格 SSRF 防护（HTTPS only，拦截私网 / 回环 / CGNAT / ULA / IPv4-mapped IPv6 / 内网域名 / 带凭据 URL）；支持 `0x1B pushSend` 异步桥接与三类运维告警（宿主断线、旧版本拦截、登录爆破），带冷却去重与投递日志。
- **TOTP 2FA**：纯 WebCrypto RFC 6238 HMAC-SHA1 实现，内置 ISO 18004 QR SVG 生成器，支持 8 个一次性恢复码、90 秒时间步防重放与登录挑战流程。
- **只读 `/status` 监控令牌**：生成 / 撤销 `ahm_*` 令牌，通过 `Authorization: Bearer` 或 `?token=` 供 Uptime Kuma / Prometheus 轮询，令牌仅存 SHA-256 哈希。
- **24 小时流量遥测**：按小时记录请求数、上下行字节、离线镜像命中与高流量实例排行，对照 Cloudflare 每日 100k 免费额度可视化水位。
- **连接诊断与接入向导**：`/healthz` → `/api/mobile/v1/health` → 非污染 `/tunnel?diag=` WSS 握手三步探测；接入向导输出桌面插件与无头 CLI 两种配置方式。
- **迁移台账（`0x1C`）**：宿主换中转前登记目标地址，手机收到 `503 migrated` 与 `x-dsh-migrated-to` 后自动切换；支持控制台手动登记与撤销。
- **节点联邦**：主控端生成认领码集中查看被控节点状态并下发准入模式，被控端按周期上报；支持上报区域标签（`DO_LOCATION`）、在线宿主数与实例摘要、24h 请求与流量、R2 存储、离线镜像及超时告警，支持一键跳转对应节点控制台。
- **审计日志**：记录管理动作、登录与准入变更，支持按类别筛选与 CSV / JSON 导出。

### 控制台

- React 19 控制台：品牌 SVG 图标、明暗主题、无原生 `alert` / `confirm` / `prompt`、语义化 `Badge`、全表排序 / 筛选 / 分页 / 批量操作，`<640px` 卡片化布局。
- 文案与可读性整理：标题统一为名词、实现细节下沉到文档，移除无实际信息量的修饰语。

### 工程与发布

- **部署脚本**：`scripts/deploy.mjs` 支持 JSONC 注释解析、`--env` 多配置文件与 `--profile` / `WRANGLER_PROFILE` 原生多账号隔离、代理穿透、自动识别已绑定的 Cloudflare 自定义域名并优先回填 `env*.json` 与 `deploy-output.json`，首次部署自动生成 `ADMIN_TOKEN` 并初始化管理员。
- **协议同步与代码生成**：采用 Lockfile + Codegen 架构，以 `protocol/upstream.lock.json` 为单一事实来源，通过 `scripts/sync-protocol.mjs`（`npm run protocol:sync` / `npm run protocol:check`）直连 GitHub 同步上游协议并确定性生成 `worker/src/protocol.generated.ts`（由 `worker/src/protocol.ts` 导入并透传导出），移除旧的 `scripts/sync-reference.mjs`、`.github/upstream-baseline.json` 与 `.dev/reference-sync.json`，不再依赖本地 `reference/` 克隆。
- **GitHub Actions**：`ci.yml` 执行依赖安装、脚本语法、`npm run protocol:check` 离线校验、类型检查、前端构建与 `wrangler deploy --dry-run`；`upstream-watch.yml` 每日直连上游巡检并输出中文摘要与上游源码 Compare 对比链接，正常更新时自动校验并创建/更新中文同步 PR（`chore/protocol-sync`），遇到协议约束异常时阻止 PR 并自动创建/更新中文告警 Issue；`release.yml` 支持 Tag 与手动覆盖发布，产出可部署包、源码包及 `SHA256SUMS.txt`。
- **发布包结构**：可部署包仅包含 `scripts/deploy.mjs`，`scripts/sync-protocol.mjs` 与 `protocol/` 锁文件目录随完整源码包分发。
- **模板与卫生**：`env-template.json` 移除个人邮箱并补全可选变量；`.gitignore` 覆盖 `env*.json`、`.env*`、`.dev.vars*`、`*.tsbuildinfo`、`*.p8` / `*.pem` / `*.key`、`Thumbs.db`；修复 `release.yml` 打标发布时的贡献者对比区间。
