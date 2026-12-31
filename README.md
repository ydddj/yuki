<p align="center">
  <img src="assets/logo.svg" alt="Yuki Logo" width="84" height="84" />
</p>

# Yuki

纯本地音乐库管理中枢与 MV 管理工具（单二进制服务端 + 内置 WebUI + 进程外零密钥插件宿主）。

> 当前发行版本：**`v0.14.25`**  
> 容器镜像：`ghcr.io/ydddj/yuki:0.14.25`（支持 `linux/amd64` 与 `linux/arm64`，非 root `10001:10001`）
>
> 更新日志：[CHANGELOG.md](./CHANGELOG.md)

---

## 核心定位与能力

- **纯本地音乐库管理工具**：面向用户合法持有的本地曲库，提供增量扫描、四层稳定身份模型（`recording` / `release` / `file_asset` / `variant`）、原子整理落盘、原位换轨/洗版（保留稳定曲目身份、旧文件自动归档回收站）、重复曲目防误杀扫描与音质优先归并、曲库健康与飞牛兼容体检、简繁标签规范化、队列播放与本地歌词联动及本地 MV 归档播放。
- **多用户隔离与 OpenSubsonic 协议**：支持管理员创建只读普通用户（收藏/评分/播放记录/个人与公共歌单严格按 `(user_id, recording_id)` 隔离），并在 `/rest/*` 提供 OpenSubsonic / Subsonic 协议接入（兼容音流 / Symfonium / Feishin / Amperfy），每用户使用独立 AEAD 加密存储的专用应用密码，绝不降级主登录 Argon2id 哈希。
- **外部 AI 分权接入与声明式门铃**：支持在安全设置页按需启用外部 Bot 最小权限角色令牌（`read_only` / `controlled_write`，默认关闭、明文仅一次展示）、白名单元数据 `PATCH` 护栏（手工锁 + 乐观锁 + 幂等键）与 HMAC-SHA256 签名的低频门铃 Webhook；详细配置与接入示例见 [《Yuki 新用户配置与外部 AI 联动指南》](YUKI_AI_GUIDE.md)。
- **多端与飞牛音乐兼容**：支持在独立暂存区写入标签后原子替换落盘，严格遵循飞牛 `trim.music` 标签、封面体积、多艺术家分隔符、外置 `.lrc` 与收藏/歌单防断链兼容规范（`FN-01 ~ FN-05`）。
- **进程外零密钥插件宿主**：插件以独立子进程运行，受最小权限 Scope 与出站网络防 SSRF 边界约束；核心整理引擎独占曲库物理文件写权限，插件仅提交候选与意图。

---

## 快速开始（零环境变量极简 Docker Compose）

镜像采用最小特权入口机制：启动时自动安全修复 `/data` 属主及 `0700` 权限（严格校验路径与符号链接、通过 `/proc/self/mountinfo` 跳过嵌套挂载点；仅在未挂载外部卷时对容器内置 `/inbox` 执行非递归单目录属主对齐，**绝不触碰任何显式挂载的宿主机 `/inbox`、`/music` 与 `/mv` 卷**），随后通过 `setpriv` 永久降权至 `10001:10001` 零 Capabilities（`--inh-caps=-all --ambient-caps=-all --no-new-privs`）运行。内置默认路径配置（数据库 `/data/yuki.db`、暂存区 `/data/staging`、回收站 `/data/trash`、曲库 `/music`、待洗版目录 `/inbox`、独立 MV `/mv`），**挂载空目录即可开箱即用，无需手工 `chown`，亦无需手写冗长 `environment`**。

### 1. 通用部署

下载本仓库根目录的 `docker-compose.yml`，建好数据目录并按需解除 `/music`、`/mv` 挂载注释后直接启动：

```bash
mkdir -p ./data
docker compose up -d
```

服务默认监听 `7986` 端口，启动后在浏览器访问 `http://<宿主机IP>:7986/`，通过内置一次性「创建管理员账号」向导设置首个管理员用户名与密码后自动进入工作台（亦可提前注入 `YUKI_ADMIN_PASSWORD` 静默初始化；老版本 `secrets.json` 升级启动时会自动无损迁入 SQLite 并清除旧明文文件）。管理员凭据与系统密钥统一存于 `0600` 保护的 `/data/yuki.db`；如遗忘密码可执行 `docker exec yuki yuki-server reset-password`（自动降权且免重启秒级生效），宿主机排障查看 API Token 可执行 `docker exec yuki yuki-server show-token`。

### 2. 飞牛 fnOS / NAS 部署

使用 `docker-compose.fnos.yml`，仅需准备 1 个独立数据目录即可直接启动，无需手工执行 `chown`（`staging` 与 `trash` 默认自动创建在 `/data/staging` 与 `/data/trash` 内，天然与 `/music` 隔离；旧版显式挂载 `/staging` 或 `/trash` 仍 100% 向后兼容）：

```bash
mkdir -p /vol1/1000/docker/yuki/data
docker compose -f docker-compose.fnos.yml up -d
```

> **何时需要手动预赋权**：仅当你显式以非 root 启动容器（如 `user: "<uid>:<gid>"` / Kubernetes `runAsNonRoot: true`）或显式设置 `YUKI_AUTO_CHOWN=false` 关闭自动修复时，才需提前在宿主机执行 `chown -R 10001:10001 <data_dir> && chmod 0700 <data_dir>`（若已通过 `PUID`/`PGID` 或 `user:` 指定自定义 UID/GID，请改为对应的 `chown -R <PUID>:<PGID> <data_dir> && chmod 0700 <data_dir>`）。若采用 `user: "<非10001 UID>:<GID>"` 非 root 启动且未显式挂载 `/inbox` 卷，请按需挂载归属该 UID 的宿主机 `/inbox` 目录或设置 `YUKI_INBOX_DIR=/data/inbox`。
>
> **音乐库权限提示（可选 `PUID` / `PGID`）**：容器默认以非 root `10001:10001` 运行；若宿主机音乐库、`/inbox` 或 `/mv` 目录仅允许宿主机主账号（例如飞牛 NAS 常见 `1000:1001` 的 `0700` 目录）读写，可按需在容器环境变量中显式设置 `PUID=1000` 与 `PGID=1001`（入口严格 fail-closed 校验正整数，硬拒绝 `0` / `65535` / 超限值，自动以 `setpriv --clear-groups --no-new-privs` 永久降权运行；`YUKI_AUTO_CHOWN` 仅调整 `/data` 并在未挂载外部卷时对容器内置 `/inbox` 执行非递归单目录属主对齐，**绝不触碰任何显式挂载的宿主机 `/inbox`、`/music` 或 `/mv` 卷**；未设置时保持默认 `10001:10001`）。只读试跑阶段可先挂载 `:ro`。如通过 HTTPS 反向代理访问，可按需添加环境变量 `YUKI_COOKIE_SECURE=true`。

---

## 飞牛音乐（`trim.music`）兼容规范（`FN-01 ~ FN-05`）

Yuki 所有标签写回、健康批修、重复归并、整理落盘与原位换轨均严格执行以下 5 条飞牛兼容契约：

- **FN-01 临时文件后缀陷阱**：所有下载、打标与重封装中间文件严格位于曲库外的暂存区（默认 `/data/staging`），同盘原子替换中间名严禁以音频扩展名结尾（统一使用 `.part` 后缀），最终 `rename` 原子生效；旧文件与重复归并归档文件统一移入库外回收站（默认 `/data/trash/<job_id>/` 或 `/data/trash/dedupe-<id>/`），避免被飞牛音乐误扫半成品。
- **FN-02 MP3 ID3v2 硬上限**：内嵌单张封面强制 `<= 2 MiB`、ID3v2 总标签大小 `<= 8 MiB`（远低于飞牛 `16 MB` 跳过红线）；针对历史超限 MP3，「曲库维护 → 健康体检」支持一键将超限内嵌封面安全导出为同目录外置 `cover.jpg`/`cover.png`（绝不覆写已有外置图）并原位重封装剥离超限内嵌图。
- **FN-03 本地专辑归组四元组**：整张专辑统一 `ALBUM`、`ALBUMARTIST` 与 `DATE`/`YEAR`；合辑/OST 统一写 `ALBUMARTIST = Various Artists`，防止因字段缺失或不一致导致单张专辑在飞牛音乐中碎裂。
- **FN-04 收藏/歌单断链风险防护**：正式曲库已入库曲目默认同路径原位更新（保持稳定 `recording_id` 与物理路径零变动，100% 保护飞牛音乐收藏与歌单关联）；**跨路径移动文件或跨后缀洗版会导致飞牛音乐收藏与歌单断链**，默认关闭须由管理员显式确认。
- **FN-05 多歌手分隔与逗号防误拆**：FLAC/Vorbis 写入多值同名 ARTIST 框（完整保留艺名内部逗号，如 `Tyler, the Creator`）；MP3/M4A 优先使用 `"; "` 分隔并自动清洗异常 `"|"` 字符。
- **独立 MV 目录与空目录清理**：MV 建议挂载至独立 `/mv` 目录避免与 `/music` 混放；整理或重复归并开启可选「清理空目录（`prune_empty`）」时，仅在全部物理文件移出后逐级清理曲库内真正为空的父目录，契合飞牛防幽灵行约定。

---

## 官方合规插件目录

本发行版附带的 `catalog.json` 仅收录合规、开放或纯本地插件：

| 插件 ID | 能力类型 | 说明 |
| --- | --- | --- |
| `ai-recommend` | `ui` | 纯基于本地曲库元数据的 AI 推荐与歌单生成插件，支持用户自填 OpenAI 兼容接口（含本机 Ollama）与纯本地确定性规则兜底，严格过滤幻觉曲目 ID |
| `cast-dlna` | `ui` | 局域网 DLNA / UPnP AVTransport 音频投屏插件，借助 Core 短时效无 Cookie 签名流向音箱、电视与功放推送本地无损音频 |
| `podcast` | `schedule`, `ui` | 开放协议 RSS 2.0 / Atom 播客订阅插件，支持 OPML 2.0 导入导出、定时增量刷新与防开放代理同源安全音频/封面试听 |
| `radio` | `schedule`, `ui` | 公共开源网络电台插件，对接社区开放目录 `radio-browser.info`、支持自定义公开台站与分组收藏、定时探活及防开放代理同源流试听 |
| `musicbrainz-metadata` | `metadata` | 对接 MusicBrainz 与 Cover Art Archive 开放接口补全曲目元数据与封面候选 |
| `acoustid-fingerprint` | `metadata` | 纯 Rust 本地只读音频解码与 Chromaprint 声学指纹识别插件，对接 AcoustID 开放接口反查无标签/误标曲目元数据（零外部依赖、零 GPL/AGPL/LGPL） |
| `local-organizer` | `organize` | 纯本地整理方案生成器（零网络请求、零物理文件写权限），生成飞牛兼容目录与标签整理意图 |
| `webhook-notify` | `notify` | 通过标准 Webhook（可选 HMAC-SHA256 签名）推送任务与整理状态通知 |

---

## 供应链验签与制品校验

### 1. 使用 Cosign 验证容器镜像签名（双官方签发通道）

Yuki 镜像支持以下两条官方签发通道（请先从本仓库或 Release 附件下载 `IMAGE_DIGESTS.txt`；本地构建版本同时下载 `cosign.pub`）：

#### 通道 A：本地发布构建（默认）

使用本仓库及 Release 附件随附的官方公钥 `cosign.pub` 校验镜像签名（无需 Rekor 透明日志，仍需联网向 GHCR 读取签名清单）：

```bash
IMAGE_DIGEST="$(awk '/^ghcr\.io\/ydddj\/yuki@sha256:/ {sub(/^[^@]+@/, "", $1); print $1; exit}' IMAGE_DIGESTS.txt)"
test -n "${IMAGE_DIGEST}"
cosign verify --key cosign.pub --insecure-ignore-tlog=true "ghcr.io/ydddj/yuki@${IMAGE_DIGEST}"
```

#### 通道 B：GitHub Actions 手动 `release.yml` 发布 / 历史 CI 发布

若对应 Release 说明标注由 GitHub Actions OIDC 无密钥签发（或验证历史 CI 发布版本），请使用 GitHub OIDC 身份验签：

```bash
IMAGE_DIGEST="$(awk '/^ghcr\.io\/ydddj\/yuki@sha256:/ {sub(/^[^@]+@/, "", $1); print $1; exit}' IMAGE_DIGESTS.txt)"
test -n "${IMAGE_DIGEST}"
cosign verify \
  --certificate-identity-regexp '^https://github\.com/ydddj/yuki-src/\.github/workflows/release\.yml@.*' \
  --certificate-oidc-issuer 'https://token.actions.githubusercontent.com' \
  "ghcr.io/ydddj/yuki@${IMAGE_DIGEST}"
```

### 2. 校验 Release 扁平附件与分发包 SHA-256

GitHub Release 页面发布的扁平附件与 `SHA256SUMS` 保持 1:1 一一对应（包含 `catalog.json`、`cosign.pub`、`docker-compose.yml`、`docker-compose.fnos.yml`、`IMAGE_DIGESTS.txt`、8 个官方插件 `.tar.gz` 以及完整分发归档 `yuki-dist-v0.14.25.tar.gz`）。

将 Release 附件下载到同一目录后运行：

```bash
sha256sum -c SHA256SUMS
```

若仅下载部分附件，可附加 `--ignore-missing` 仅校验已下载文件：

```bash
sha256sum --ignore-missing -c SHA256SUMS
```

若下载并解压了完整分发包 `yuki-dist-v0.14.25.tar.gz`，亦可进入解压后的 `yuki-dist-v0.14.25/` 目录执行 `sha256sum -c SHA256SUMS` 校验目录内全部文件与 `plugins/*.tar.gz`。

---

## 版权合规与第三方插件中立声明

- **纯本地中立定位**：Yuki 仅用于整理、索引与播放用户合法持有的本地音频与 MV 文件，不内置任何商业流媒体平台逆向、解析、下载或绕过能力。
- **官方目录严格边界**：官方仓库、官方容器镜像与官方 `catalog.json` 不托管、不推荐、不预装任何商业流媒体非官方音源插件，亦不收录任何商业平台歌词抓取插件。
- **第三方扩展责任自担**：如用户自行在 WebUI 中配置外部 `catalog_url` 或导入第三方插件包，请独立核验其来源安全性、开源协议与当地版权法规合规性，相关风险与责任由用户自行承担。
