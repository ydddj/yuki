# Yuki 新用户配置与外部 AI 联动指南

> 适用版本：**`v0.14.22`**
> 定位说明：本指南面向合法持有本地音频曲库的用户，介绍 Yuki 的基础部署、最小权限外部 Bot 分权接入、白名单元数据写回护栏以及声明式门铃 Webhook 联动规范。Yuki 为纯本地中立曲库管理工具，不包含任何商业流媒体平台逆向、破解或抓取能力。

---

## 一、新用户首次部署与基础配置速查

### 1. 极简容器启动（通用 / 飞牛 fnOS）

1. 下载本仓库根目录的 `docker-compose.yml`（或飞牛 NAS 专用的 `docker-compose.fnos.yml`）。
2. 在宿主机准备数据目录（无需手工执行 `chown`，容器启动时会自动以最小特权方式收紧 `/data` 为 `0700` 并永久降权至 `10001:10001` 运行，绝不修改 `/music` 与 `/mv` 属主）：

```bash
mkdir -p ./data
docker compose up -d
```

3. 挂载目录说明：
   - `/data`（必填，读写）：保存 SQLite 数据库（`0600`）、暂存区 `/data/staging` 与回收站 `/data/trash`。
   - `/music`（按需，只读试跑可用 `:ro`，需要标签修复或整理落盘时使用读写）：你的本地音乐库目录。
   - `/mv`（可选）：独立本地 MV 影库目录，建议与 `/music` 分开挂载。

### 2. 首次创建管理员与基础体检

1. 浏览器访问 `http://<宿主机IP>:7986/`，按「创建管理员账号」向导设置管理员用户名与密码。
2. 若使用需要离线授权的版本，在「账号与安全 → 安装授权」卡片中粘贴离线授权码激活；未激活状态仍永久保留曲库只读浏览与本地播放逃生通道。
3. 在「曲库与歌单」触发首次增量扫描，随后可在「曲库维护 → 健康体检」查看缺失标签、飞牛兼容项（`FN-01 ~ FN-05`）与重复曲目态势。

---

## 二、外部 Bot 分权接入实战

Yuki 内置「外部 Bot 分权接入」机制，便于你把本机 AI 助手、自动化脚本或个人巡检任务安全接入 Yuki，而**无需交出管理员账号密码或全局管理员 API Token**。

### 1. 安全默认原则

- **默认关闭**：全新部署或升级后，外部 Bot 接入总开关默认关闭；关闭期间所有 `ykbot_*` 令牌均被服务端直接拒绝。
- **严禁发放管理员 Token**：请勿将管理员登录 Cookie 或全局管理员 API Token 写入外部 AI 提示词或脚本环境变量，统一通过独立角色令牌按最小权限接入。
- **明文仅展示一次**：签发或轮换令牌时，明文仅在 WebUI 弹窗中展示一次；关闭弹窗、退出登录或会话失效后立即从内存与页面 DOM 中彻底清除，服务端数据库仅保存哈希摘要与脱敏前缀。

### 2. 两种最小权限角色

在 WebUI 进入 **「安全与凭据 → 外部 Bot 分权接入」** 开启总开关后，按场景分别签发令牌：

| 角色 | 令牌前缀 | 适用场景 | 权限边界 |
| --- | --- | --- | --- |
| **只读巡查**（`read_only`） | `ykbot_ro_` | 日常曲库健康巡检、缺失标签统计、任务状态汇总 | 仅可调用曲库/健康/任务只读接口；拒绝一切写操作与管理员接口 |
| **受控写回**（`controlled_write`） | `ykbot_cw_` | AI 辅助补全缺损元数据、统一风格/年份或外置 `.lrc` 歌词整理 | 仅额外开放单曲白名单 `PATCH /api/recordings/{id}/metadata`，受四大硬护栏约束；仍严禁删文件、改目录、管用户或改系统配置 |

所有外部 Bot 请求统一使用标准 Bearer 认证头：

```bash
curl -sS \
  -H "Authorization: Bearer ykbot_ro_<你的只读令牌>" \
  "http://<宿主机IP>:7986/api/library/recordings?limit=20"
```

> 建议：日常巡查脚本使用 `read_only` 令牌，仅在需要自动补标的工作流中单独签发 `controlled_write` 令牌，并按需随时在安全设置页轮换或一键吊销。

---

## 三、AI 白名单 `PATCH` 写回护栏说明

受控写回接口 `PATCH /api/recordings/{id}/metadata` 由 Yuki Core 单点执行（所有标签写入先在库外 `/data/staging` 完成，再走统一写前日志与原子替换落盘，符合 `FN-01 ~ FN-05` 规范），并强制执行 4 项护栏：

1. **字段白名单**：仅允许修改规范元数据字段（`title`、`artist`、`album`、`album_artist`、`genre`、`year`、`track_number`、`disc_number`、`comment`、`lyrics`）；禁止修改文件路径、删除文件、覆盖封面或改动其他系统字段。
2. **手工值优先锁（`409`）**：凡管理员在 WebUI 手工编辑过的字段（含手工保存/清空的 `.lrc` 歌词），都会自动加手工锁；外部 Bot 尝试覆盖已锁定字段时，服务端整笔拒绝并返回 `409 Conflict`（绝不产生半写入）。
3. **乐观锁并发控制（`expected_version` / `If-Match`）**：请求必须携带曲目当前 `meta_version`（请求体 `expected_version` 或匹配 `If-Match` ETag）；若期间曲目已被其他操作更新，返回 `409` 提醒重新读取后再决策。
4. **幂等键防重放（`Idempotency-Key`）**：建议外部 Bot 为每笔逻辑写回携带唯一 `Idempotency-Key` 请求头。相同键 + 相同曲目 + 相同载荷安全重放历史结果；同一键跨曲目或携带不同载荷会触发 `409 idempotency_conflict` 防止误写。

示例请求（使用占位公版曲目示例）：

```bash
curl -sS -X PATCH \
  -H "Authorization: Bearer ykbot_cw_<你的受控写回令牌>" \
  -H "Content-Type: application/json" \
  -H "Idempotency-Key: backfill-demo-20261219-001" \
  -d '{
    "expected_version": 1,
    "genre": "Classical",
    "year": "1905",
    "comment": "Sample Suite No. 1 (Public Domain)"
  }' \
  "http://<宿主机IP>:7986/api/recordings/rec_example_id/metadata"
```

---

## 四、声明式门铃 Webhook 联动协议

为避免外部 AI 高频轮询消耗 NAS 磁盘与 CPU，Yuki 采用**低频批次事件 + 声明式门铃（Doorbell）**模式：仅在需要人工或 AI 介入的关键节点推送脱敏事件摘要。

### 1. 支持的 4 类低频事件

| 事件名（`X-Yuki-Event`） | 触发时机 | 典型处理动作 |
| --- | --- | --- |
| `job.failed` | 后台任务（扫描/入库/洗版/热备）失败 | 提醒巡检 Bot 查询任务详情并汇总故障原因 |
| `storage.unavailable` | 曲库或 MV 挂载路径不可访问 | 立即告警提醒检查 NAS 挂载状态 |
| `library.gap_digest` | 曲库元数据缺口批次摘要 | 触发低频补标工作流（先读再受控写回） |
| `logs.anomaly` | 鉴权限流触发等异常峰值（带冷却去重） | 提醒核查异常来源 IP 与审计日志 |

### 2. 请求头与 HMAC-SHA256 验签规范

每次门铃投递均为脱敏后的 UTF-8 JSON，并附带以下请求头：

- `X-Yuki-Event`：事件类型（如 `job.failed`）
- `X-Yuki-Delivery-Id`：单次投递唯一 ID（`dlv_...`）
- `X-Yuki-Timestamp`：发送端 Unix 秒级时间戳（整数）
- `X-Yuki-Signature-256`：`sha256=<64位小写十六进制>`

接收端**必须**按以下规则严格校验后再入队消费：

1. 校验 `|now - X-Yuki-Timestamp| <= 300`（防重放攻击，默认 ±5 分钟窗口）。
2. 使用共享签名密钥对拼接字节串 `f"{timestamp}.".encode("ascii") + raw_body` 计算 `HMAC-SHA256`。
3. 使用恒定时间比对（如 Python `hmac.compare_digest`）核验 `sha256=<hex>` 是否完全一致，拒绝任何明文比较或无签名请求。

事件体结构示例（所有敏感凭证与 URL 认证段均已在发端脱敏）：

```json
{
  "event_id": "evt_example123456",
  "event": "job.failed",
  "occurred_at": 1766000000,
  "instance_id": "inst_example",
  "fingerprint": "64位确定性指纹十六进制",
  "summary": {
    "job_id": "job_example",
    "job_type": "library.scan",
    "reason": "redacted error summary"
  }
}
```

### 3. 受控内网白名单 CIDR 配置

出于防 SSRF 安全原则，Yuki 默认拦截所有私网出站请求。若你的门铃接收端部署在家庭局域网内（例如 `192.168.10.20`）：

1. 在 WebUI **「安全与凭据 → 外部 Bot 分权接入」** 的「门铃 Webhook 受控内网白名单 CIDR」中显式填入精确网段，例如 `192.168.10.20/32`。
2. 即使配置了内网白名单，Yuki 仍永久硬阻断环回地址（`127.0.0.0/8`、`::1`）与云元数据地址（`169.254.169.254`），且该白名单仅作用于声明式门铃投递，不会放宽普通插件的出站防 SSRF 限制。

### 4. 轻量门铃接收端参考接入方式

你可以按上述协议自建任意语言的 Webhook 接收端，或部署配套的零依赖单文件 SQLite WAL 接收器（源码版工具路径 `tools/yuki_doorbell_receiver.py`，仅依赖 Python 3 标准库）：

- **双密钥隔离**：通过环境变量或 `0600` 密钥文件分别配置独立的 Webhook 签名密钥（`YUKI_DOORBELL_SIGNING_SECRET`）与消费端拉取令牌（`YUKI_DOORBELL_API_TOKEN`），未配置时拒绝启动。
- **防风暴与防丢失**：SQLite WAL（`BEGIN IMMEDIATE`）持久化，未确认（`open`）状态下按 `fingerprint` 原地累加计数，避免重复告警刷屏；支持超时未确认自动标记 `escalated: true`。
- **拉取与显式确认（ACK）**：外部 AI 巡检任务定期携带独立 Bearer Token 调用 `GET /events?status=open` 拉取待处理事件，完成处置后显式调用 `POST /events/{id}/ack` 关闭条目。

```bash
# 拉取未确认事件（含超时升级标记）
curl -sS \
  -H "Authorization: Bearer <YOUR_RECEIVER_API_TOKEN>" \
  "http://192.168.10.20:8786/events?status=open"

# 处置完成后显式确认
curl -sS -X POST \
  -H "Authorization: Bearer <YOUR_RECEIVER_API_TOKEN>" \
  -H "Content-Type: application/json" \
  -d '{"acked_by":"ops-assistant","note":"已核查并恢复"}' \
  "http://192.168.10.20:8786/events/1/ack"
```

---

## 五、合规与使用边界提醒

- 本指南涉及的所有接口与配置仅面向用户合法持有的本地音频与元数据维护。
- 请勿在外部 Bot 或第三方插件中混入商业流媒体破解、未授权下载或商业歌词批量抓取逻辑；外部插件与自动化脚本的合规责任由使用者自行承担。
