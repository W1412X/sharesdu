# GitHub Actions

## Web CI (`web-ci.yml`)

### Pull Request

- `npm ci` + lint + 单测 + 构建 + bundle 预算校验

### Push to `main`

1. `verify`：同上全套校验
2. `publish-image`：构建并推送 Docker 镜像到 GHCR
   - `ghcr.io/w1412x/sharesdu-web:latest`
   - `ghcr.io/w1412x/sharesdu-web:sha-<short>`
3. `deploy`：通过 SSH 在服务器上部署
   - 源代码里的 [deploy/docker-compose.yml](../deploy/docker-compose.yml) 同步到 `/root/sharesdu-deploy/`
   - `docker compose pull && docker compose up -d`
   - 通过 `https://127.0.0.1:8443` 做健康检查（主机 nginx 反代 `sharesdu.com`）
   - 幂等停用旧的自轮询服务 `auto_online.service`

也可在 Actions 页面手动触发 `workflow_dispatch` 重跑一次完整构建 + 部署。

### 需要的仓库 Secrets

| Secret | 说明 |
| --- | --- |
| `SERVER_HOST` | 服务器地址（39.101.160.55） |
| `SERVER_USER` | 部署用户（root） |
| `SERVER_SSH_KEY` | 专用部署私钥（ed25519） |
| `SERVER_KNOWN_HOSTS` | 服务器主机公钥（ssh-keyscan 输出） |

Image 包为 Public，部署机拉取无需额外 GHCR 凭据。

## Web Release (`web-release.yml`)

推送 tag `web-v*` 或手动触发时，发布带版本号的镜像与 GitHub Release：

- `ghcr.io/w1412x/sharesdu-web:<version>`
- `ghcr.io/w1412x/sharesdu-web:latest`

该工作流只发布版本化产物，不触发部署；线上部署统一由 `web-ci.yml` 的 `deploy` job 负责。

## 服务器上的部署结构

- 编排文件：`/root/sharesdu-deploy/docker-compose.yml`（每次部署由 CI 覆盖）
- 容器：`sharesdu`（`ghcr.io/w1412x/sharesdu-web:latest`，绑定 `127.0.0.1:8080/8443`）
- 证书：`/etc/letsencrypt/live/sharesdu.com/*` 只读挂载进容器，续期由系统 certbot 定时器负责
- 主机 nginx：`sharesdu.com` -> `https://127.0.0.1:8443`

旧的自轮询上线方案（`auto_online.service`、服务器上的部署脚本与代码副本）已停用并移入 `/root/legacy-deploy-backup/`，仅作备份。
