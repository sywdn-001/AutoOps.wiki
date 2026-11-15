> **中文** · [English](#english)

<a id="chinese"></a>

# 用 Docker 部署（Linux 容器）

仓库自带「一个 Dockerfile 搞定一切」的 Linux 镜像：镜像里用 Node 22 编译前端、用 Python 3.13 跑后端，**宿主机不需要装 Python、Node 或任何依赖**，只要有 Docker。适合随手试用、内网小规模上线、群晖/飞牛等 NAS，以及不想在目标机上装 Python 的场景。

> Windows 上跑 Docker Desktop 必须先切到 **Linux 容器模式**（`docker info --format '{{.OSType}}'` 应为 `linux`）。本仓库的镜像不是 Windows 容器镜像。

## 一、能干什么、不能干什么

| 能力 | 容器里 | 说明 |
| --- | --- | --- |
| Web UI / REST API | ✅ | 5000 端口，前端已内置，不用另开前端服务 |
| SSH 资产（网页终端、文件管理、会话录像） | ✅ | paramiko 纯协议实现，不依赖系统 `ssh` |
| SSH 网关（2222，`ssh -p 2222` 进堡垒机） | ✅ | 容器内自动开，指纹在启动日志里 |
| 命令策略、文件策略、四类审计、链式哈希、回放 | ✅ | 与裸机部署完全一致 |
| AI 运维助手（DeepSeek） | ✅ | 需要 `DEEPSEEK_API_KEY` |
| 扩展模块（`.mod.ops_ext`） | ✅ | 装到数据卷里，重启不丢 |
| WinRM 资产 | ❌ | 依赖 Windows 侧的 `pywinrm` 环境，Linux 镜像未启用 |
| ComputerUse 主机代理 | ❌ | 只在 Windows 主机上运行 |
| RDP 网关（4489） | ❌ | 网关程序是 Windows 可执行文件，Linux 镜像起不来（端口仍预留） |

一句话：**Linux 主机上能做的运维审计全都保留，Windows 专属的三个能力需要在 Windows 上裸机部署**。

## 二、三步跑起来

```bash
git clone https://github.com/sywdn-001/AutoOps.git
cd AutoOps
docker build -t autoops-bastion:latest .
```

构建大约 3～5 分钟（前端 30+ 页面 + 后端依赖），首次拉到 `node:22-bookworm-slim` / `python:3.13-slim-bookworm` 会多花一点时间。

```bash
docker run -d --name autoops \
  -p 5000:5000 -p 2222:2222 \
  -v autoops-data:/app/data \
  autoops-bastion:latest
```

或者用 compose（推荐，参数都写好了）：

```bash
docker compose up -d --build     # 构建并后台启动
docker compose logs -f           # 看日志
docker compose down              # 停止（数据卷保留）
```

起来之后：

| 入口 | 地址 |
| --- | --- |
| Web UI / API | <http://localhost:5000> |
| 健康检查 | <http://localhost:5000/api/health> |
| SSH 网关 | `ssh -p 2222 <堡垒机账号>@<主机>` |

**默认管理员 `admin / admin123`，首次登录强制改口令**。看到 `docker ps` 里状态是 `Up (healthy)` 就说明健康检查已通过。

## 三、数据都在卷里

容器内 `/app/data` 是唯一需要持久化的目录，挂到命名卷 `autoops-data` 后包含：

```
/app/data/instance/
├── bastion.db              # SQLite：资产、账号、授权、审计、设置
├── secret.key              # Flask 会话密钥（首次启动生成）
├── jwt.key                 # JWT 签名密钥
├── fernet.key              # 资产口令加密密钥
├── gateway_host_rsa.key    # SSH 网关主机密钥（客户端首次连接会记指纹）
├── transcripts/            # 会话录像
├── rdp_recordings/         # RDP 录像（容器内不会产生）
└── modules/                # 已安装的扩展模块
```

- **不挂卷 = 删容器即丢数据**，务必加 `-v`。
- 备份：`docker run --rm -v autoops-data:/data -v "$PWD":/backup alpine tar czf /backup/autoops-data.tgz -C /data .`
- 恢复：把压缩包解回同名卷再启动容器即可。
- 三把密钥跟着卷走，换机器时一并带上，否则已加密的资产口令会因为 `fernet.key` 不一致而解不开。

## 四、常用环境变量

镜像里已经设好一批默认值（`BASTION_INSTANCE_DIR=/app/data/instance`、`BASTION_HOST=0.0.0.0`、`BASTION_PORT=5000`、`BASTION_GATEWAY_ENABLED=1`、`BASTION_GATEWAY_PORT=2222`、`BASTION_SERVE_FRONTEND=1`），需要改的通常是这几个：

| 变量 | 默认 | 作用 |
| --- | --- | --- |
| `AI_ENABLED` / `DEEPSEEK_API_KEY` | 关 / 空 | 开 AI 运维助手 |
| `BASTION_GATEWAY_PORT` | `2222` | 容器内 SSH 网关端口，改了要同步改端口映射 |
| `BASTION_SESSION_IDLE_TIMEOUT` | `1800` | 会话空闲超时（秒） |
| `BASTION_COMMAND_TIMEOUT` | `60` | 单条命令超时（秒） |
| `BASTION_SECRET_KEY` / `BASTION_JWT_SECRET` / `BASTION_FERNET_KEY` | 空 | 留空自动生成并落到卷里；多实例部署时必须显式设成同一组 |
| `TZ` | `Asia/Shanghai` | 容器时区 |

三种传法任选其一：`docker run -e KEY=value`、`--env-file .env`（把仓库根的 `bastion-backend/.env.example` 复制成 `.env` 后填），或者 compose 的 `environment:`。

## 五、扩展模块

系统不预装任何模块。登录后到「系统设置 → 扩展模块 → 安装扩展模块」，上传仓库根目录的三个官方包：

| 模块包 | 容器内是否可用 |
| --- | --- |
| `hello-bastion-1.1.1.mod.ops_ext` | ✅ 示例模块 |
| `js-demo-1.0.1.mod.ops_ext` | ✅ 示例模块 |
| `rdp-gateway-1.2.2.mod.ops_ext` | ⚠️ 页面能打开，但网关程序是 Windows exe，Linux 容器里起不来 |

模块文件、模块的数据和设置都落在 `/app/data/instance/modules/`，随卷持久化。

## 六、升级与重建

```bash
git pull
docker compose build --pull     # 重新拉基础镜像并重建
docker compose up -d            # 用新镜像替换容器，数据卷不动
```

跨大版本升级前先备份卷。镜像里前端是构建产物，**改了前端源码必须重新 build**，改后端源码同理。

## 七、排查

| 现象 | 原因与处理 |
| --- | --- |
| `docker info` 里 `OSType: windows` | Docker Desktop 停在 Windows 容器模式，托盘菜单切回 Linux 容器 |
| 构建卡在 `npm ci` 报 `Missing: lightningcss-* from lock file` | `package-lock.json` 少平台可选依赖，Dockerfile 已自动回退到 `npm install`；也可本地跑 `npm install --package-lock-only` 后重提交 |
| 容器 `Up` 但页面打不开 | `docker logs autoops` 看是否 `已挂载前端构建产物`；没有就是 `dist` 没生成，重建镜像 |
| 5000 被占用 | 改映射：`-p 5001:5000` |
| 重启后数据没了 | 没挂 `-v autoops-data:/app/data`，或用了 `docker compose down -v` |
| 2222 连不上 | 端口没映射，或设置了 `BASTION_CONTAINER_NO_GATEWAY=1` |
| 忘记管理员口令 | `docker exec -it autoops python run.py --reset-admin`（需重建管理员） |
| 健康检查一直 `starting` | 首次启动要建库、生成密钥，`start-period` 是 60 秒，等一会儿再看 |

---

<a id="english"></a>

# Deploy with Docker (Linux containers)

The repository ships a single `Dockerfile` that builds everything: the frontend is compiled inside the image with Node 22, the backend runs on Python 3.13. The host needs **only Docker** — no Python, no Node, no build tools.

> On Windows, switch Docker Desktop to **Linux containers** first (`docker info --format '{{.OSType}}'` must print `linux`). This image is not a Windows container image.

## 1. What works, what does not

| Capability | In the container | Notes |
| --- | --- | --- |
| Web UI / REST API | ✅ | Port 5000, the built frontend is served by Flask |
| SSH assets (web terminal, file manager, recording) | ✅ | Pure paramiko, no system `ssh` needed |
| SSH gateway (2222) | ✅ | Started automatically; fingerprint is printed at boot |
| Command/file policies, four audit logs, hash chain, replay | ✅ | Identical to a bare-metal install |
| AI assistant (DeepSeek) | ✅ | Requires `DEEPSEEK_API_KEY` |
| Extension modules (`.mod.ops_ext`) | ✅ | Stored on the data volume, survive restarts |
| WinRM assets | ❌ | Needs the Windows `pywinrm` environment |
| ComputerUse host agent | ❌ | Windows hosts only |
| RDP gateway (4489) | ❌ | The gateway binary is a Windows executable; the port is reserved but unused |

## 2. Three commands

```bash
git clone https://github.com/sywdn-001/AutoOps.git
cd AutoOps
docker build -t autoops-bastion:latest .
docker run -d --name autoops -p 5000:5000 -p 2222:2222 -v autoops-data:/app/data autoops-bastion:latest
```

Or with compose: `docker compose up -d --build`, then `docker compose logs -f` / `docker compose down`.

| Entry point | Address |
| --- | --- |
| Web UI / API | <http://localhost:5000> |
| Health check | <http://localhost:5000/api/health> |
| SSH gateway | `ssh -p 2222 <bastion-user>@<host>` |

The default administrator is `admin / admin123` and you must change the password on first login.

## 3. Data lives in the volume

Everything stateful is under `/app/data/instance`: `bastion.db`, the three keys (`secret.key`, `jwt.key`, `fernet.key`), `gateway_host_rsa.key`, `transcripts/`, `rdp_recordings/` and `modules/`.

- Always pass `-v autoops-data:/app/data`; without it, removing the container destroys the data.
- Backup: `docker run --rm -v autoops-data:/data -v "$PWD":/backup alpine tar czf /backup/autoops-data.tgz -C /data .`
- Keep the keys with the database; a different `fernet.key` means stored asset passwords cannot be decrypted.

## 4. Environment variables

The image already defaults `BASTION_INSTANCE_DIR=/app/data/instance`, `BASTION_HOST=0.0.0.0`, `BASTION_PORT=5000`, `BASTION_GATEWAY_ENABLED=1`, `BASTION_GATEWAY_PORT=2222` and `BASTION_SERVE_FRONTEND=1`. Most installs only touch `AI_ENABLED` / `DEEPSEEK_API_KEY`, the gateway port, the idle/command timeouts, `TZ`, or the three keys for multi-instance deployments. Pass them with `-e`, `--env-file .env` (copy `bastion-backend/.env.example`) or compose `environment:`.

## 5. Extension modules

Nothing is preinstalled. Upload the packages from the repository root at *System settings → Extension modules → Install extension module*: `hello-bastion-1.1.1`, `js-demo-1.0.1` work inside the container, `rdp-gateway-1.2.2` opens but cannot start its Windows gateway binary.

## 6. Upgrade

```bash
git pull
docker compose build --pull
docker compose up -d
```

The data volume is untouched. Rebuilding is mandatory after frontend or backend changes, because the image contains a built frontend.

## 7. Troubleshooting

| Symptom | Cause and fix |
| --- | --- |
| `docker info` shows `OSType: windows` | Switch Docker Desktop back to Linux containers |
| Build fails at `npm ci` with `Missing: lightningcss-*` | The lock file lacks platform optional dependencies; the Dockerfile falls back to `npm install` automatically |
| Container is up but pages 404 | Check `docker logs` for `已挂载前端构建产物`; if missing, rebuild the image |
| Port 5000 already used | Remap: `-p 5001:5000` |
| Data vanished after restart | The volume was not mounted, or `docker compose down -v` was used |
| Port 2222 refuses connections | Port not published, or `BASTION_CONTAINER_NO_GATEWAY=1` is set |
| Health stays `starting` | First boot creates the database and keys; `start-period` is 60 s |

---

> 相关页面 / Related pages: [Install-and-Deploy](Install-and-Deploy) · [Quick-Start](Quick-Start) · [Upgrade-and-Backup](Upgrade-and-Backup) · [Home](Home)
