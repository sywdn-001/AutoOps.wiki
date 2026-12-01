> **中文** · [English](#english)

<a id="chinese"></a>

# 用 Docker 部署（Linux 容器）

仓库自带「一个 Dockerfile 搞定一切」的 Linux 镜像：镜像里用 Node 22 编译前端、用 Python 3.13 跑后端，**宿主机不需要装 Python、Node 或任何依赖**，只要有 Docker。适合随手试用、内网小规模上线、群晖/飞牛等 NAS，以及不想在目标机上装 Python 的场景。

> Windows 上跑 Docker Desktop 必须先切到 **Linux 容器模式**（`docker info --format '{{.OSType}}'` 应为 `linux`）。需要 WinRM / ComputerUse / RDP 网关时改用本文的 **Windows 容器**方案（仓库自带 `Dockerfile.windows`）。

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

# 用 Docker 部署（Windows 容器）

Linux 镜像跑不了 WinRM 资产、ComputerUse 主机代理和 RDP 网关；需要这三样时用本页的 Windows 容器方案（仓库自带 `Dockerfile.windows` + `docker-compose.windows.yml`），Windows 专属能力全部保留。

## 前提

- 宿主是 Windows 10/11 或 Windows Server，已启用 `Containers` 功能（Windows 11 客户端还要 `Microsoft-Hyper-V`），改完重启。
- Docker Desktop 切到 **Windows 容器**：`docker info --format '{{.OSType}}'` 应输出 `windows`。
- Windows 11 客户端宿主**必须用 process 隔离**，默认 Hyper-V 隔离会报 `hcs::CreateComputeSystem ... Invalid Signature`。
- 首次只拉一个约 **5.6GB** 的 `windows/servercore:ltsc2025` 基础镜像；Node 与 Python 在构建期分别从 nodejs.org 和 python.org 下载，构建不访问 Docker Hub。构建完成后镜像约 **6GB**。

## 构建

```powershell
docker build --isolation=process --build-arg BASE_REGISTRY=mcr.m.daocloud.io `
  -f Dockerfile.windows -t autoops-bastion:windows .
```

`mcr.microsoft.com` 慢或不通时用上面的镜像源参数；宿主 build 与基础镜像不匹配时加 `--build-arg BASE_TAG=ltsc2022` 重新构建。

已在 Windows 11 25H2 + Docker Desktop 4.99（process 隔离）上实测：容器 25 秒进入 `Up (healthy)`，`/api/health` 返回 200、admin 登录正常、SSH 网关 2222 正常、扩展模块可从仓库根的包安装、RDP 网关模块启动后 4489 可从宿主连入、Web UI 正常。

## 运行

```powershell
docker run -d --name autoops-win --isolation=process `
  -p 5000:5000 -p 2222:2222 -p 4489:4489 `
  -v autoops-data:C:\data `
  autoops-bastion:windows
```

或者 `docker compose -f docker-compose.windows.yml up -d --build`（`isolation: process` 已写进 compose）。

镜像约 6GB，首次启动 20-30 秒；数据都在卷 `autoops-data`（容器内 `C:\data\instance`）。备份卷即可，删容器不丢数据。

## 和 Linux 镜像的差别

| 能力 | Linux 镜像 | Windows 镜像 |
| --- | --- | --- |
| Web UI、审计、命令/文件策略、SSH 资产 | ✅ | ✅ |
| SSH 网关 2222 | ✅ | ✅ |
| WinRM 资产 | ❌ | ✅ |
| ComputerUse 主机代理 | ❌ | ✅ |
| RDP 网关模块（`bastion-rdp-gateway.exe`） | ❌ | ✅ |

## 排查

| 现象 | 处理 |
| --- | --- |
| `hcs::CreateComputeSystem ... Invalid Signature` | 构建和运行都要带 `--isolation=process` |
| 拉 `windows/servercore` 卡住 | 加 `--build-arg BASE_REGISTRY=mcr.m.daocloud.io` |
| 容器起不来、日志报版本不匹配 | 基础镜像比宿主新，加 `--build-arg BASE_TAG=ltsc2022` 重构建 |
| 命名卷上装模块报 500（日志有 `WinError 3`） | 旧镜像 `os.replace` 在命名卷上失败，新镜像已退化为复制（`store.replace_tree` / `_write_json_atomic`），重建镜像即可 |
| 5000 端口被占用 | 换映射 `-p 5001:5000` |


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
# Deploy with Docker (Windows containers)

The Linux image cannot run WinRM assets, the ComputerUse host agent or the RDP gateway. Use the Windows container variant (`Dockerfile.windows` + `docker-compose.windows.yml`) when you need those Windows-only capabilities.

## Prerequisites

- A Windows 10/11 or Windows Server host with the `Containers` feature enabled (Windows 11 client hosts also need `Microsoft-Hyper-V`), then reboot.
- Docker Desktop switched to **Windows containers**: `docker info --format '{{.OSType}}'` must print `windows`.
- Windows 11 client hosts **must use process isolation**; the default Hyper-V isolation fails with `hcs::CreateComputeSystem ... Invalid Signature`.
- The first build pulls a single ~**5.6 GB** `windows/servercore:ltsc2025` base image. Node and Python are downloaded from nodejs.org and python.org during the build, so Docker Hub is never touched. The finished image is about **6 GB**.

## Build

```powershell
docker build --isolation=process --build-arg BASE_REGISTRY=mcr.m.daocloud.io `
  -f Dockerfile.windows -t autoops-bastion:windows .
```

Use the registry argument above when `mcr.microsoft.com` is slow or blocked; rebuild with `--build-arg BASE_TAG=ltsc2022` when the base image does not match the host build.

Verified on Windows 11 25H2 with Docker Desktop 4.99 under process isolation: the container reaches `Up (healthy)` in 25 seconds, `/api/health` returns 200, the admin login works, the SSH gateway listens on 2222, extension modules install from the repo-root packages, once the RDP gateway module is started port 4489 is reachable from the host, and the web UI renders normally.

## Run

```powershell
docker run -d --name autoops-win --isolation=process `
  -p 5000:5000 -p 2222:2222 -p 4489:4489 `
  -v autoops-data:C:\data `
  autoops-bastion:windows
```

Or `docker compose -f docker-compose.windows.yml up -d --build`; `isolation: process` is already set there.

The image is about 6 GB and the first start takes 20-30 seconds. All state lives in the `autoops-data` volume (inside the container: `C:\data\instance`), so back up that volume; removing the container does not lose data.

## Differences from the Linux image

| Capability | Linux image | Windows image |
| --- | --- | --- |
| Web UI, audit, command/file policies, SSH assets | ✅ | ✅ |
| SSH gateway on 2222 | ✅ | ✅ |
| WinRM assets | ❌ | ✅ |
| ComputerUse host agent | ❌ | ✅ |
| RDP gateway module (`bastion-rdp-gateway.exe`) | ❌ | ✅ |

## Troubleshooting

| Symptom | Fix |
| --- | --- |
| `hcs::CreateComputeSystem ... Invalid Signature` | pass `--isolation=process` to both build and run |
| `windows/servercore` pull stalls | add `--build-arg BASE_REGISTRY=mcr.m.daocloud.io` |
| Container exits, logs complain about version mismatch | base image is newer than the host; rebuild with `--build-arg BASE_TAG=ltsc2022` |
| Module install returns 500 with `WinError 3` on a named volume | old images fail at `os.replace` there; the current image falls back to copy (`store.replace_tree` / `_write_json_atomic`), so just rebuild |
| Port 5000 busy | map another port, e.g. `-p 5001:5000` |
