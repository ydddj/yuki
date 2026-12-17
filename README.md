<p align="center">
  <img src="assets/logo.svg" alt="Yuki Logo" width="84" height="84" />
</p>

# Yuki

纯本地音乐库管理中枢与 MV 管理工具（单二进制服务端 + 内置 WebUI + 进程外零密钥插件宿主）。

> 当前发行版本：**`v0.1.1`**  
> 容器镜像：`ghcr.io/ydddj/yuki:0.1.1`（非 root `10001:10001`）

---

## 核心定位与能力

- **纯本地音乐库管理工具**：面向用户合法持有的本地曲库，提供增量扫描、四层稳定身份模型（`recording` / `release` / `file_asset` / `variant`）、原子整理落盘、原位换轨/洗版（保留稳定曲目身份、旧文件自动归档回收站）及本地 MV 归档播放。
- **多端与飞牛音乐兼容**：支持在独立暂存区写入标签后原子替换落盘，遵循飞牛 `trim.music` 标签、封面体积、多艺术家分隔符与外置 `.lrc` 兼容规范。
- **进程外零密钥插件宿主**：插件以独立子进程运行，受最小权限 Scope 与出站网络防 SSRF 边界约束；核心整理引擎独占曲库物理文件写权限，插件仅提交候选与意图。

---

## 快速开始（Docker Compose）

### 1. 通用部署

下载本仓库根目录的 `docker-compose.yml`，按需解除 `/music` 与 `/mv` 挂载注释后启动：

```bash
docker compose up -d
```

服务默认监听 `7986` 端口，启动后访问 `http://<宿主机IP>:7986/`。首次初始化时会在容器启动日志中一次性打印随机生成的初始管理员账号与密码，请登录后尽快在「安全与凭据」中修改；如遗忘密码可执行 `docker exec yuki yuki-server reset-password` 应急重置。

### 2. 飞牛 fnOS / NAS 部署

使用 `docker-compose.fnos.yml`（先准备宿主机目录并赋予非 root `10001:10001` 权限，确保 `staging` 与 `trash` 位于音乐库目录之外）：

```bash
mkdir -p /vol1/1000/docker/yuki/data \
         /vol1/1000/docker/yuki/staging \
         /vol1/1000/docker/yuki/trash
chown -R 10001:10001 /vol1/1000/docker/yuki
chmod 0700 /vol1/1000/docker/yuki/data

docker compose -f docker-compose.fnos.yml up -d
```

---

## 官方合规插件目录

本发行版附带的 `catalog.json` 仅收录合规、开放或纯本地插件：

| 插件 ID | 能力类型 | 说明 |
| --- | --- | --- |
| `musicbrainz-metadata` | `metadata` | 对接 MusicBrainz 与 Cover Art Archive 开放接口补全曲目元数据与封面候选 |
| `local-organizer` | `organize` | 纯本地整理方案生成器（零网络请求、零物理文件写权限），生成飞牛兼容目录与标签整理意图 |
| `webhook-notify` | `notify` | 通过标准 Webhook（可选 HMAC-SHA256 签名）推送任务与整理状态通知 |

---

## 供应链验签与制品校验

### 1. 使用 Cosign 验证容器镜像签名（GitHub Actions OIDC 无密钥签名）

推荐结合 `IMAGE_DIGESTS.txt` 中的不可变镜像摘要（`sha256:...`）执行验签：

```bash
cosign verify "ghcr.io/ydddj/yuki:v0.1.1" \
  --certificate-identity-regexp "^https://github\\.com/ydddj/yuki(?:-src)?/\\.github/workflows/release\\.yml@refs/(?:tags/v|heads/main)" \
  --certificate-oidc-issuer "https://token.actions.githubusercontent.com"
```

若已获取 `IMAGE_DIGESTS.txt` 中的不可变摘要 `<sha256:...>`，可直接校验摘要引用：

```bash
cosign verify "ghcr.io/ydddj/yuki@<sha256:...>" \
  --certificate-identity-regexp "^https://github\\.com/ydddj/yuki(?:-src)?/\\.github/workflows/release\\.yml@refs/(?:tags/v|heads/main)" \
  --certificate-oidc-issuer "https://token.actions.githubusercontent.com"
```

### 2. 校验 Release 扁平附件与分发包 SHA-256

GitHub Release 页面发布的扁平附件与 `SHA256SUMS` 保持 1:1 一一对应（包含 `catalog.json`、`docker-compose.yml`、`docker-compose.fnos.yml`、`IMAGE_DIGESTS.txt`、3 个官方插件 `.tar.gz` 以及完整分发归档 `yuki-dist-v0.1.1.tar.gz`）。

将 Release 附件下载到同一目录后运行：

```bash
sha256sum -c SHA256SUMS
```

若仅下载部分附件，可附加 `--ignore-missing` 仅校验已下载文件：

```bash
sha256sum --ignore-missing -c SHA256SUMS
```

若下载并解压了完整分发包 `yuki-dist-v0.1.1.tar.gz`，亦可进入解压后的 `yuki-dist-v0.1.1/` 目录执行 `sha256sum -c SHA256SUMS` 校验目录内全部文件与 `plugins/*.tar.gz`。

---

## 版权合规与第三方插件中立声明

- **纯本地中立定位**：Yuki 仅用于整理、索引与播放用户合法持有的本地音频与 MV 文件，不内置任何商业流媒体平台逆向、解析、下载或绕过能力。
- **官方目录严格边界**：官方仓库、官方容器镜像与官方 `catalog.json` 不托管、不推荐、不预装任何商业流媒体非官方音源插件，亦不收录任何商业平台歌词抓取插件。
- **第三方扩展责任自担**：如用户自行在 WebUI 中配置外部 `catalog_url` 或导入第三方插件包，请独立核验其来源安全性、开源协议与当地版权法规合规性，相关风险与责任由用户自行承担。
