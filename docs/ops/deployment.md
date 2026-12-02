# 部署指南（Deployment）

> FileAgent 生产部署 runbook。两条路径任选其一：
> **A) 容器 all-in-one**（单机，最省事）；**B) 主机 systemd**（更贴近生产分层）。
> 二者都基于 D-022/D-023 的**单二进制**：一个 CP 二进制内嵌 Web UI 与数据库迁移，
> 无需随行 `migrations/` 目录，也无需单独部署前端静态站点。

---

## 存储后端选择（先读）

对象存储有两个后端：**MinIO 是过渡默认**（D-036 自持镜像），**SeaweedFS CE 是目标**（D-037）。
同一环境只跑一家；本文其余章节默认描述 MinIO 后端，凡是 MinIO 专属的步骤都已标注。
`FA_STORAGE` 只用于脚本（冒烟），部署时由存储端点与 CP 的 `STORAGE_EVENT_SOURCE` 决定用哪家。

| 维度 | MinIO（过渡默认） | SeaweedFS CE（D-037 目标） |
|---|---|---|
| 部署拓扑 | `deploy/docker-compose.dev.yml` / `docker-compose.prod.yml` 里的 `minio` 服务 | `deploy/docker-compose.seaweedfs.yml`（master / volume / filer + 内嵌 S3） |
| 镜像来源 | 自持私有 GHCR，按 digest 钉定，需 `docker login ghcr.io`（§0.1） | Docker Hub `chrislusf/seaweedfs`，compose 按 digest 钉定，无需登录 |
| 初始化 | `deploy/scripts/init-minio.sh`（`mc`；命令式 IAM + webhook） | `render-seaweedfs-configs.sh` 渲染 + `init-seaweedfs.sh`（声明式 IAM，配置在 `deploy/seaweedfs/`） |
| 事件源 | MinIO `notify_webhook` → CP `/internal/minio-event`（默认 `STORAGE_EVENT_SOURCE=minio_webhook`） | CP 进程内订阅 filer 元数据（`SubscribeLocalMetadata`）+ S3 `HEAD` 回读；**存储侧没有事件配置** |
| 冒烟/开关 | `bash deploy/scripts/smoke.sh` | `FA_STORAGE=seaweedfs bash deploy/scripts/smoke.sh` |

SeaweedFS 后端需要覆盖的环境变量（CP 侧；**变量名沿用 `MINIO_*`**，改名不在本次范围）：

| 变量 | 值 / 说明 |
|------|-----------|
| `STORAGE_EVENT_SOURCE` | `seaweedfs_filer`（默认 `minio_webhook`）；未知值启动即失败，不回退 |
| `SEAWEEDFS_FILER_GRPC_ADDR` | filer gRPC 地址 `host:port`，该事件源必填 |
| `SEAWEEDFS_FILER_INSECURE` | 必须**显式** `true`：当前只支持明文，未设置则 CP 拒绝启动（fail-closed） |
| `MINIO_ENDPOINT` / `MINIO_PUBLIC_ENDPOINT` | SeaweedFS 的 S3 API 地址（内部 / 对客户端可达），`host:port` 无 scheme |
| `MINIO_ACCESS_KEY` / `MINIO_SECRET_KEY` | 渲染进 `s3.json` 的 CP 身份（`SW_CP_ACCESS_KEY` / `SW_CP_SECRET_KEY`，见 `deploy/seaweedfs/env-defaults.sh`） |
| `MINIO_ROLE_ARN` | MinIO 默认 `arn:aws:iam:::role/agent-role`；SeaweedFS 渲染的是 **12 个零账号段** `arn:aws:iam::000000000000:role/agent-role`，两者不可混用 |

另有两个常用可调项：`SEAWEEDFS_RESUME_MARGIN`（默认 60s，重连续订的回退余量）与
`SEAWEEDFS_CLIENT_ID` / `SEAWEEDFS_CLIENT_NAME`（多 CP 实例对同一 filer 时的订阅身份）。

**当前限制（截至本次文档）**：

- filer gRPC **只有 mTLS、没有令牌鉴权**，且是全权限端口；mTLS 归 B7。mTLS 就位前，明文是
  **每次部署显式 opt-in**（`SEAWEEDFS_FILER_INSECURE=true`），该端口必须留在内网、不要照原样发布。
- `docker-compose.prod.yml` 目前仍是 MinIO 形态（CP 端点写死 `minio:9000`，无 `STORAGE_EVENT_SOURCE`）；
  SeaweedFS 拓扑目前经 dev compose + `docker-compose.seaweedfs.yml` 组合验证（`smoke.sh` 即此形态），
  prod compose 接入不在本次文档范围。
- SeaweedFS 4.48 的元数据日志默认永久保留；`fs.log.purge` 以**整天**为粒度，清到游标之前会让订阅
  **静默跳过**该段。CP 启动时自检游标是否早于最早日志，越界告警并落 `storage_event_marks`，运维细节见
  [`operations.md`](operations.md)「SeaweedFS 运维」。

---

## 0. 前置依赖

Control Plane 启动时会**快速失败**（fail-fast）——任一依赖不可达即退出（无重试循环），
交由编排层（systemd / Docker restart policy）拉起。部署前确保以下服务就绪：

| 依赖 | 版本 | 用途 |
|------|------|------|
| PostgreSQL | 15+ | 持久化（迁移在 CP 启动时自动应用） |
| Redis | 7+ | 在线状态 TTL / 锁 / 限流 |
| NATS | 2.x（**JetStream 开启**，`-js`） | 事件总线 |
| 对象存储 | MinIO（默认）或 SeaweedFS CE（D-037 目标） | 浏览器/agent 直传直下，需可达；二选一，见上一节 |

> **网络可达性**：文件上传/下载走**浏览器/agent ↔ 对象存储直连**（CP 只签发 presigned URL），
> 因此对象存储的对外地址必须对客户端可达，而不仅仅对 CP 可达。

### 0.1 MinIO 镜像从哪来（D-036，仅 MinIO 后端，必读）

> **本节只适用于 MinIO 后端。** SeaweedFS 后端用的是 Docker Hub 上公开的 `chrislusf/seaweedfs`
> （compose 按 digest 钉定），既不需要 `docker login ghcr.io`，也不需要下面的离线导入流程；
> 它的镜像就位步骤见 §A.3.2。

上游已经**没有任何公共通路**能拉到 MinIO 镜像：Docker Hub 的 `minio/minio` / `minio/mc`
与 `dl.min.io` 的 `mc` 下载在 2026 年被移除，`quay.io/minio/minio` 此后也不再公开可读
（匿名 token 能签发，但取 manifest 返回 401），`ghcr.io/minio/minio` 返回 403。
所以三个 compose 现在钉的是**我们自持的私有镜像**，按 **digest** 而非 tag：

```
ghcr.io/byw-dev/minio@sha256:a66e1fd7e5cc10cbbc4d5a24bb4b81ae3a17b4000db6535e450c0efbdc447fee
```

它是一个多架构 manifest list（`linux/amd64` + `linux/arm64`），内容是上游
`RELEASE.2025-04-22T22-12-26Z`（AGPL-3.0），只加了 provenance 标签，**没有新增层、
没有执行任何命令**（「文件系统与上游逐字节相同」的作用域是我们的构建相对于
它 `FROM` 的那个基础镜像；整个镜像是否为官方发布那份的对照缺口见
`DECISIONS.md` D-036「已知缺口」）。镜像的 `org.opencontainers.image.source`
指向 **`github.com/byw-dev/minio`**（源码，见下方 AGPL 说明），而不是本仓库——
本仓库只是它的**消费方**（记在 `io.byw.mirror.consumer`）。

**两条取得路径，按环境选一条：**

**① 能访问 GitHub 的环境** —— 私有 package，先登录：

```bash
docker login ghcr.io -u "<github-user>"         # 换成 GitHub 用户名；需要 read:packages 的 PAT
docker compose -f deploy/docker-compose.prod.yml pull minio
```

**② 离线 / 客户现场** —— 用交付的 tarball 导入，全程不联网。

三个 docker/compose 行为决定了流程形状：
① 同一个 `name@<list-digest>` 引用在本地**只能绑定一个架构**，第二个架构的
`pull --platform` 会报 `cannot overwrite digest` 退出（经典 image store 复现；
containerd snapshotter 下未验证）——**同一条命令序列在一台机器上
产不出两份 tarball**，所以导出必须用**两个子 manifest digest** 各自 pull/save
（不需要 `--platform`，因此也没有 Engine 28+ 的要求）；
② **`docker load` 只恢复镜像内容（Image ID），不恢复 RepoDigest**——load 后
`name@sha256:…` 引用在本地解析不到，compose 会转而访问 GHCR，所以导入后要显式打 tag；
③ **`export` 的变量只活在当前 shell**，新 shell / 宿主重启后 compose 会回落到拉不到的
digest——所以离线引用写进 **`deploy/.env`**（compose 自动加载，与 shell 生命周期无关），
而不是 `export`。

**子 digest 的推导方式**（交付方要能自证，不要只信交付单；命令已实测，输出如下）：

```bash
docker manifest inspect ghcr.io/byw-dev/minio@sha256:a66e1fd7e5cc10cbbc4d5a24bb4b81ae3a17b4000db6535e450c0efbdc447fee \
  | python3 -c 'import json,sys
for m in json.load(sys.stdin)["manifests"]:
    print(m["platform"]["architecture"], m["digest"])'
# amd64 sha256:a2fe4b45cd4dfab1a1e4e55c0ee425b8c96c17e989c523447c71967444f1c36f
# arm64 sha256:4bfdccb8f63715c3f770bbb4dbce51257ff2c48621f015df61072bbca779d1ad
```

**导出**（在有网络的机器上、**仓库根目录**执行，每个架构一份；两个子 digest 各自 pull/save 可在同一台
机器上共存）：

```bash
docker pull ghcr.io/byw-dev/minio@sha256:a2fe4b45cd4dfab1a1e4e55c0ee425b8c96c17e989c523447c71967444f1c36f
docker save ghcr.io/byw-dev/minio@sha256:a2fe4b45cd4dfab1a1e4e55c0ee425b8c96c17e989c523447c71967444f1c36f -o fileagent-minio-amd64.tar
docker pull ghcr.io/byw-dev/minio@sha256:4bfdccb8f63715c3f770bbb4dbce51257ff2c48621f015df61072bbca779d1ad
docker save ghcr.io/byw-dev/minio@sha256:4bfdccb8f63715c3f770bbb4dbce51257ff2c48621f015df61072bbca779d1ad -o fileagent-minio-arm64.tar

# 交付单上记录每个 tarball 的 SHA-256（目标机要比对）：
shasum -a 256 fileagent-minio-amd64.tar fileagent-minio-arm64.tar
# 交付单上还要记录两个子 digest 的期望 Image ID（导入块的比较判据）：
docker image inspect ghcr.io/byw-dev/minio@sha256:a2fe4b45cd4dfab1a1e4e55c0ee425b8c96c17e989c523447c71967444f1c36f --format '{{.Id}}'
docker image inspect ghcr.io/byw-dev/minio@sha256:4bfdccb8f63715c3f770bbb4dbce51257ff2c48621f015df61072bbca779d1ad --format '{{.Id}}'
```

**导入**（在目标机器上、**仓库根目录**执行，整块可粘贴——两个期望 Image ID 已按架构内联；
Image ID 是镜像 config 的 digest、与传输方式无关，由导出机 `docker image inspect <子digest>
--format '{{.Id}}'` 得到并随交付单给出，amd64/a2c4bb0a… 与 arm64/adffe052… 即
2026-09-25 实测值。块内含 `exit`：建议把这一段**存成脚本执行**，直接粘进交互式
SSH 会话的话，比较失败的 `exit 1` 会把会话一起踢掉）：

```bash
case "$(uname -m)" in
  x86_64)        TARBALL=fileagent-minio-amd64.tar; EXPECTED_IMAGE_ID=sha256:a2c4bb0ac69eca344c26b8ceb07f1cf9eb2afdef55157ea5d045b56e150e0f9e ;;
  aarch64|arm64) TARBALL=fileagent-minio-arm64.tar; EXPECTED_IMAGE_ID=sha256:adffe052fa1ad81a757cbb753d2208c9459989808c19539891be95eaaac1e5e4 ;;
  *) echo "unsupported machine: $(uname -m)" >&2; exit 1 ;;
esac

# （冗余保险）tarball SHA-256 与交付单人工核对；权威判据是下面的 Image ID 比较。
shasum -a 256 "$TARBALL"

# 下方 sed 的前提：我们的 tarball 按 digest 保存、**不带 tag**，所以 `docker load -q`
# 的输出形如 `Loaded image ID: sha256:…`。若改按 tag 导出，输出会变成
# `Loaded image: name:tag`，这个 sed 抓不到、下面的比较会失败（fail-closed，安全——
# 但报错文案会让人以为镜像不符，其实是 tarball 形态不对）。
LOADED_ID="$(docker load -q -i "$TARBALL" | sed -E 's/^Loaded image ID: //')"
[ "$LOADED_ID" = "$EXPECTED_IMAGE_ID" ] || { echo "镜像与交付单不符：got $LOADED_ID, want $EXPECTED_IMAGE_ID" >&2; exit 1; }

docker tag "$LOADED_ID" fileagent-minio:RELEASE.2025-04-22T22-12-26Z

# 让 compose 用这份本地镜像：写进 deploy/.env（compose 自动加载，新 shell / 宿主
# 重启后依然生效）。⚠️ 只追加，不要覆盖整个 .env——里面还有 A.1 的其他变量。
grep -q '^FA_MINIO_IMAGE=' deploy/.env 2>/dev/null || printf '\n# 离线镜像引用（离线交付才设；在线环境必须删除本行，见 docs/ops/deployment.md §0.1②）\nFA_MINIO_IMAGE=fileagent-minio:RELEASE.2025-04-22T22-12-26Z\n' >> deploy/.env
```

镜像就位后，按 §A.1 填完 `deploy/.env`，再执行
`docker compose -f deploy/docker-compose.prod.yml up -d minio`。这一条**不能**并进上面的块：
`docker-compose.prod.yml` 的 `${MINIO_PUBLIC_ENDPOINT:?…}` 是**整文件插值**——即使只起 `minio`
一个服务也会被拦，而 §0.1 排在 §A.1（建 `deploy/.env`、填该变量）之前，全新现场照顺序
粘贴到这一行必然报
`error while interpolating …: MINIO_PUBLIC_ENDPOINT: required variable … is missing a value`
（失败响亮、不留错误状态，所以「整块可粘贴」以上面这个块为界，`up` 在 §A.1 之后）。

> ⚠️ **实测范围，逐项记录（2026-09-25，Apple Silicon + Docker Desktop，经典 image
> store / overlay2）**——下列每条都给出实际执行结果与证据，「未覆盖」单列，
> 不做任何总括式的「都实测过」：
>
> - **已执行**：`docker manifest inspect` 推导两个子 digest——上方代码块的注释即真实输出。
> - **已执行**：两个子 digest 的 `docker pull` + `docker save` 在同一台机器上成功共存：
>   amd64 tarball **183788544 B**、arm64 tarball **175389184 B**（旧流程必失败的那一步现在通了）。
> - **已执行**：导入块整块逐字执行（`uname -m`=`arm64`，走 arm64 分支）——
>   `docker load -q | sed` 得 `sha256:adffe052fa1ad81a757cbb753d2208c9459989808c19539891be95eaaac1e5e4`，
>   与内联期望值逐字符相等、比较通过；`docker tag` 成功；逐字执行「追加 `deploy/.env`」那条命令
>   （未覆盖既有变量）；`docker compose config` 解析为
>   `image: fileagent-minio:RELEASE.2025-04-22T22-12-26Z`（不再出现 ghcr 引用）；
>   最后 `up -d minio` 达 **Healthy**，容器实际 `Image Id=sha256:adffe052…`，全程未访问 GHCR。
> - **部分执行**：amd64 分支只核对到 tarball 内 `manifest.json` 的 config
>   （`blobs/sha256/a2c4bb0a…`）——**未 load、未起容器**。
> - **已执行**：不设 `FA_MINIO_IMAGE` 时三份 compose 渲染为钉定 digest（上一轮逐字节
>   比对过与改前等价，本轮收尾以 `docker compose config` 复核渲染结果仍为该 digest）。
> - **未覆盖**：Linux x86_64 宿主上的整块执行；**containerd image store** 下行为①
>   是否仍成立；`shasum` 与交付单的人工核对（流程外动作）。
>
> ⚠️ **在线环境不要设 `FA_MINIO_IMAGE`**（shell 环境与 `deploy/.env` 都算）：
> 不设时 compose 用本节开头的 digest（CI 与 dev 按 digest 钉住）；设了它会整体
> 覆盖 digest 钉定，绕过「按 digest 钉」的意图。`deploy/scripts/smoke.sh` 检测到
> 该变量时会打印告警。

> ⚠️ **AGPL-3.0 的分发义务**：本系统是私有化交付，交付物里包含 MinIO，因此
> 随交付**应当提供 AGPL-3.0 许可副本与对应源码的获取途径**。如何满足 AGPLv3 §6
> 取决于 conveyance 方式（该条列了 6(a)–(e) 多种路径，且「Corresponding Source」
> 的定义还包含控制生成、安装、运行所需的脚本）——**这不是技术证据能单方下结论的事，
> 本节描述的是本项目选择的合规方案，是否充分待法务确认**。
>
> **本项目选择的方案**：`github.com/byw-dev/minio`（MinIO 官方源码的 fork，
> 已同步全部 tag）的 tag **`RELEASE.2025-04-22T22-12-26Z`**——与上面这个镜像一一对应。
> 该仓库是**公开**的（fork 只能与上游保持一致的可见性）。**二进制私有、源码公开**，
> 是本项目当前选择的拆分。
>
> **实际随交付提供的物项（待法务逐项确认的清单，不是已达标的结论）**：
> ① AGPL-3.0 许可副本；② 源码获取途径（上述公开 tag，及归档快照）；③
> 交付 tarball 的构建方式说明；④ 源码的可获得期限。任一项若法务认定不充分，
> 需另行补足（例如随交付附源码归档包）。
>
> 上游 MinIO 仓库已归档，所以**长期保有那份源码的责任在我们这边**——不要指望上游还在。
> 详见 `DECISIONS.md` D-036。

---

## 路径 A — 容器 all-in-one（`docker-compose.prod.yml`）

一条命令拉起 PG / Redis / NATS / MinIO / Control Plane（含 Web UI）/ Caddy 网关。

> **该 compose 目前是 MinIO 形态**（CP 的 S3 端点写死 `minio:9000`，也没有 `STORAGE_EVENT_SOURCE`）。
> SeaweedFS 目标后端目前用 `docker-compose.seaweedfs.yml` 单独起拓扑，接入步骤见 §A.3.2。

> ⚠️ **这是 dev / PoC 形态**，用于快速跑通与本地演示，**不是加固的生产拓扑**：默认口令、且 MinIO 为便利
> **直接发布到宿主机**。CP↔MinIO（内网 `MINIO_ENDPOINT`）与客户端（公网 `MINIO_PUBLIC_ENDPOINT`）
> 两个 endpoint **已拆分**（D-024），CP 流量留在内网、不再 hairpin。**生产**还应经 TLS 网关暴露对象存储
> 并把 `MINIO_PUBLIC_ENDPOINT` 指向网关地址（网关无关，Caddy/nginx 皆可）而非直接发布到宿主机。

### A.1 配置（MinIO 后端）

在 `deploy/` 下建一个 `.env`（与 compose 同级）覆盖默认口令/密钥（默认值仅供 PoC，**生产必须改**）：

```dotenv
POSTGRES_PASSWORD=<强随机>
# 以下 MINIO_ROOT_* / CP_ADMIN_* / INTERNAL_WEBHOOK_SECRET 均为 MinIO 后端专属；
# SeaweedFS 的 CP 身份由 deploy/seaweedfs/s3.json.tpl + SW_* 渲染而来（§A.3.2）。
MINIO_ROOT_USER=<改我>
MINIO_ROOT_PASSWORD=<强随机>
# Control Plane 的真实 IAM 用户凭据；须与 A.3 初始化命令一致。
# 脚本按 3–20 / 8–40 字符校验：MinIO 对 IAM 用户只强制下界（access key ≥3、secret ≥8），
# 上界 20 / 40 是 service account 的限制，脚本主动收敛到该窗口以便两种账号形态互换。
CP_ADMIN_ACCESS_KEY=<3–20 字符>
CP_ADMIN_SECRET_KEY=<8–40 字符>
JWT_SECRET=<强随机，≥32 字节>
INTERNAL_WEBHOOK_SECRET=<强随机>
# 必填：MinIO 对外（客户端）可达地址（host:port）。CP 用它构造交给浏览器/agent 的
# presigned/STS URL，故须对浏览器、agent 可达——单机填宿主 LAN IP（MinIO 已发布在 :9000），
# 不能用内网名 minio:9000。不设则 `docker compose up` 直接报错。CP 自身走内网
# MINIO_ENDPOINT=minio:9000（已在 compose 固定），两端点已拆分（D-024），不再 hairpin。
MINIO_PUBLIC_ENDPOINT=192.168.1.10:9000
# 可选：固定首个管理员口令（留空则 CP 随机生成并写入凭据文件）
BOOTSTRAP_ADMIN_PASSWORD=<留空或指定>
# 可选：仅**离线交付**环境设置（§0.1② 的 docker load 导入流程会写入这一行）。
# ⚠️ 在线环境**不要设**（设了会整体覆盖 D-036 按 digest 钉定的镜像引用）；
# 离线升级 / 重启后靠它让 compose 找到本地镜像，而不是回落到拉不到的 GHCR digest。
# FA_MINIO_IMAGE=fileagent-minio:RELEASE.2025-04-22T22-12-26Z
```

### A.2 启动

```bash
docker compose -f deploy/docker-compose.prod.yml up -d --build
```

> 离线交付环境：`up -d --build` / 宿主重启后 compose 仍会读取 `deploy/.env`——确认
> 里面的 `FA_MINIO_IMAGE` 指向导入的本地 tag（§0.1②），否则会回落到气隙环境拉不到的
> GHCR digest（症状是误导性的 `manifest unknown`）。

CP 依赖各服务 healthcheck，会等其就绪后再启动；启动时自动应用内嵌迁移
（日志出现 `db migrate: migrations applied successfully`）。

### A.3 初始化对象存储

#### A.3.1 MinIO 后端（prod compose 当前形态）

建桶（`data-sensor`、`tmp-uploads`）+ 生命周期 + webhook + Control Plane 最小权限 IAM 用户，并用该
用户自检 CP 运行时真正会用到的三件事：STS AssumeRole、建桶（`POST /api/v1/buckets`）、预签名下载。
脚本可幂等重跑：

```bash
# `<...>` 换成实际值：root 凭据取自 A.1，CP_ADMIN_* 与 WEBHOOK_AUTH_TOKEN 也取自 A.1
MINIO_ENDPOINT="http://localhost:9000" \
MINIO_ROOT_USER="<同上>" MINIO_ROOT_PASSWORD="<同上>" \
CP_ADMIN_ACCESS_KEY="<同 A.1>" CP_ADMIN_SECRET_KEY="<同 A.1>" \
WEBHOOK_AUTH_TOKEN="<同 INTERNAL_WEBHOOK_SECRET>" \
bash deploy/scripts/init-minio.sh
```

> ⚠️ 重跑时脚本**不会**擅自改写已存在 IAM 用户的 secret：它先用传入的凭据试一次 AssumeRole，
> 通过就原样保留（policy 仍会覆盖更新）。若传入的 secret 与线上不符，脚本**报错退出、不做任何改动**，
> 以免把正在运行的 CP 凭据换掉——那种故障要等 agent 的 STS 会话过期（≤1h）才在 agent 侧爆出来。
> 确实要轮换时显式加 `CP_ADMIN_ROTATE=1`，脚本会在结论里明确告知已轮换；随后同步更新 CP 的
> `MINIO_ACCESS_KEY` / `MINIO_SECRET_KEY` 并重启。
>
> 不得用 root 的 service account 代替：MinIO 不允许 service account 调 `AssumeRole`，
> 脚本的内置自检会直接失败。

> ⚠️ 注意变量同名但格式不同：`init-minio.sh` 的 `MINIO_ENDPOINT` 是 **`mc` 用的完整 URL**（含
> `http://`/`https://` scheme），而 Control Plane 的同名配置 `MINIO_ENDPOINT` 是 **`host:port`**（无 scheme，
> 由 `MINIO_USE_SSL` 决定协议）。别把两者的取值互相照搬。

> 执行环境需同时具备 **`mc`** 与 **`curl`**（≥7.75，自检要用 `--aws-sigv4`）。宿主机没装 `mc` 时，
> 用 compose 已钉 digest 的 **MinIO 镜像**执行——它同时自带 mc 和 curl。
> **不要用 `minio/mc` 镜像：它没有 curl**，脚本会在建任何资源之前就报错退出——
> 何况 `minio/mc` 也已经拉不到了（D-036）。`mc` 现在**只能**从这个服务端镜像里取。
>
> ```bash
> # 把每个 "<...>" 换成实际值（网络名见 `docker network ls`）
> docker run --rm --network "<compose 网络>" \
>   -v "$PWD/deploy/scripts:/s:ro" \
>   -e MINIO_ENDPOINT="http://minio:9000" \
>   -e MINIO_ROOT_USER="<同上>" -e MINIO_ROOT_PASSWORD="<同上>" \
>   -e CP_ADMIN_ACCESS_KEY="<同 A.1>" -e CP_ADMIN_SECRET_KEY="<同 A.1>" \
>   -e WEBHOOK_AUTH_TOKEN="<同 INTERNAL_WEBHOOK_SECRET>" \
>   --entrypoint bash ghcr.io/byw-dev/minio@sha256:a66e1fd7e5cc10cbbc4d5a24bb4b81ae3a17b4000db6535e450c0efbdc447fee /s/init-minio.sh
> ```
>
> 说明：镜像 digest 与 `docker-compose.prod.yml` 里钉的一致（见 §0.1；**没有「换新版」这个选项了**，
> 上游已无供给）；`--entrypoint bash` 是必须的，镜像默认 entrypoint 是 MinIO 自己的启动脚本。容器内用
> compose 网络里的服务名 `minio:9000`，不是宿主的 `localhost:9000`。脚本刻意不依赖 grep/sed/awk，
> 正是为了能在这个只带 mc + curl 的镜像里跑完。

#### A.3.2 SeaweedFS 后端（D-037 目标）

SeaweedFS 后端**不用** `init-minio.sh`：身份与策略是声明式的（`deploy/seaweedfs/{iam,s3}.json.tpl`），
由渲染脚本落成 JSON 后由 filer 在启动时加载；初始化脚本只建桶、配生命周期并做三项自检。

顺序：**生成凭据 → 渲染 → 起拓扑 → 初始化 → 写 CP 的 `EnvironmentFile` → 重启 CP**。凭据必须在渲染前
定好（它们会被写进 `s3.json` / `iam.json`，之后改凭据要重新渲染并重启 filer）。

```bash
# 把 `<...>` 换成实际值；示例用 openssl 现生成，需要固定凭据时把生成的串写死即可。
# 1) 存储侧凭据（覆盖 deploy/seaweedfs/env-defaults.sh 里的 dev 占位值）
export SW_ADMIN_ACCESS_KEY="$(openssl rand -hex 16)"
export SW_ADMIN_SECRET_KEY="$(openssl rand -hex 24)"
export SW_CP_ACCESS_KEY="$(openssl rand -hex 16)"
export SW_CP_SECRET_KEY="$(openssl rand -hex 24)"
export SW_STS_SIGNING_KEY="$(openssl rand -base64 32)"                # 必须 base64 且解码 ≥16 字节
export SW_AGENT_ROLE_ARN="arn:aws:iam::000000000000:role/agent-role"  # 12 个零账号段

# 2) 先渲染，再 up。反了的话 docker 会为不存在的 bind mount 静默建出空目录，
#    filer 随后以一个与真实原因无关的错误启动失败。
bash deploy/scripts/render-seaweedfs-configs.sh

# 3) 起拓扑（master / volume / filer + 内嵌 S3）。宿主端口默认 39333 / 38333 / 38888 / 38889
docker compose -f deploy/docker-compose.seaweedfs.yml up -d --wait

# 4) 初始化：建桶（data-sensor / tmp-uploads）+ 生命周期 + 三项自检（幂等）
SW_S3_ENDPOINT="http://localhost:38333" bash deploy/scripts/init-seaweedfs.sh
```

CP 侧的存储配置要**覆盖** base（`controlplane/.env.example` 里 MinIO 的默认值）。顺序固定为
**base 先、override 后**，让后加载的覆盖先加载的：

- **systemd**：在同一个 unit 里按顺序写两个 `EnvironmentFile=`（后出现的文件覆盖前面的同名变量）：

  ```ini
  # /etc/systemd/system/controlplane.service（片段）
  # base：复制自 controlplane/.env.example
  EnvironmentFile=/etc/fileagent/controlplane.env
  # override：必须排在 base 之后（同名变量后者胜出）
  EnvironmentFile=/etc/fileagent/controlplane.seaweedfs.env
  ```

- **shell / 手工启动**：同样先 base、后 override，并且**用 `&&` 串起来**——任一 `source` 失败就不要再启动：
  `set -a && source <base> && source <override> && set +a && ./bin/controlplane`。
  **不要用分号**：`set -a; source <base>; source <override>; set +a; ./bin/controlplane` 在 `source`
  失败后仍会继续，`set +a` 成功会掩盖失败，CP 可能带着不完整的环境启动。
  反过来（先 override、后 base）会让 MinIO 默认值把 SeaweedFS 的设置盖回去。systemd 部署不需要这条
  命令链：按上面的顺序列好两个 `EnvironmentFile=`，然后 `daemon-reload` + `restart`。

override 文件内容（`/etc/fileagent/controlplane.seaweedfs.env`，权限 0600——里面有 CP 密钥）。
注释必须独占一行：systemd 的 `EnvironmentFile` **不识别行尾注释**，会把 `# ...` 一起读进变量值：

```dotenv
# 只放 SeaweedFS 需要覆盖的变量；base 文件里的其余配置保持不变
STORAGE_EVENT_SOURCE=seaweedfs_filer
# filer gRPC：CP 跑在容器里时改成 seaweed-filer:18888
SEAWEEDFS_FILER_GRPC_ADDR=127.0.0.1:38889
SEAWEEDFS_FILER_INSECURE=true
# S3 端点：CP 跑在容器里时改成 seaweed-filer:8333
MINIO_ENDPOINT=127.0.0.1:38333
# 换成对 agent / 浏览器可达的 host:port（含宿主 LAN IP 与 SeaweedFS S3 端口）
MINIO_PUBLIC_ENDPOINT="<宿主 LAN IP>:38333"
MINIO_ACCESS_KEY="<渲染时用的 SW_CP_ACCESS_KEY>"
MINIO_SECRET_KEY="<渲染时用的 SW_CP_SECRET_KEY>"
MINIO_ROLE_ARN=arn:aws:iam::000000000000:role/agent-role
```

> 单文件写法也可以：把上面这些变量**接在 base 文件后面**或直接合并进同一个
> `EnvironmentFile`，保证同名变量在 base 之后出现即可。

> 写好后先 reload 再 restart：`sudo systemctl daemon-reload && sudo systemctl restart controlplane`。
> 改 **unit 文件本身**（例如新增上面那个 `EnvironmentFile=`）必须先 `daemon-reload`；只改
> `EnvironmentFile` **指向的文件内容**时 reload 不是必须，但**仍要 `restart`** 才会重新读取。
> **容器部署**没有这个文件：要直接改
> `docker-compose.prod.yml` 里 CP 的 `environment`（那里这些值是写死的；prod compose 尚未接入
> SeaweedFS，见文首「当前限制」）。

> **lifecycle 规则只存不执行**：`init-seaweedfs.sh` 写入的 `tmp-uploads` 到期规则与 `data-sensor` 的
> abort-incomplete-multipart 规则会被 SeaweedFS 4.48 **存下并回读**，但服务端**不会自己执行**；要真正
> 生效还需要一个额外的 lifecycle worker（当前仍是空缺，脚本结尾会打印该提醒）。MinIO 后端的同类规则由
> MinIO 自己执行，不需要额外组件。

> **改凭据 = 重新 render + 重启 filer**：脚本不能替你重启 filer，`s3.json` / `iam.json` 只在 filer
> 启动时加载。渲染产物落在 `deploy/config/seaweedfs/`（gitignored；目录 0700、文件 0644——filer 容器内
> 以 uid 1000 读取 bind mount，权限过严会让 S3 网关加载配置失败）。
>
> **依赖**：渲染脚本需要 `python3`（只用标准库，不需要 pip）；初始化脚本需要 `aws`（AWS CLI **v2**）
> + `curl` ≥ 7.75（`--aws-sigv4`）。初始化脚本自建私有 AWS 配置目录（`mktemp` + trap 清理），
> 不读也不写 `~/.aws`。
>
> **事件源在 CP 侧，不在存储侧**：SeaweedFS 没有 S3 桶通知（`notification.toml` 已被 D-037 否决），
> 所以没有 webhook 可配；CP 启动后直接订阅 filer 元数据日志，再按 S3 `HEAD` 回读落账。
> 元数据订阅、游标与对账告警的运维见 [`operations.md`](operations.md)「SeaweedFS 运维」。

### A.4 TLS

`deploy/caddy/Caddyfile` 默认 `tls internal`（Caddy 自签 CA，便于 PoC）。生产改为：
- `tls you@example.com` 走 Let's Encrypt（公网域名）；或
- `tls /path/cert.pem /path/key.pem` 提供证书；或
- 对接内网 ACME（step-ca，见 system-design §10.5）。

Agent 侧信任：导出 Caddy 内部 CA（`docker compose exec caddy caddy trust` 或从 `caddy_data` 卷取），
设 agent 的 `server.tls_ca_cert`。

---

## 路径 B — 主机 systemd

### B.1 构建产物

```bash
make bundle          # 产出 bin/controlplane（内嵌 Web UI + 迁移）与 bin/agent
```

### B.2 安装 Control Plane

```bash
sudo useradd --system --no-create-home --shell /usr/sbin/nologin fileagent
sudo install -D -m 0755 bin/controlplane /opt/fileagent/controlplane
sudo install -D -m 0640 -o fileagent controlplane/.env.example /etc/fileagent/controlplane.env
sudoedit /etc/fileagent/controlplane.env      # 填入真实 DSN / 密钥；无需 MIGRATIONS_PATH
sudo cp deploy/systemd/controlplane.service /etc/systemd/system/
sudo systemctl daemon-reload
sudo systemctl enable --now controlplane
```

> `controlplane.env` 里连接串指向真实 PG/Redis/NATS/对象存储（MinIO 或 SeaweedFS）主机；
> `BOOTSTRAP_ADMIN_CREDENTIALS_FILE`
> 用相对路径（默认 `bootstrap_admin_credentials.txt`）即写入 `StateDirectory`（`/var/lib/fileagent`）。
> SeaweedFS 后端还要加 `STORAGE_EVENT_SOURCE=seaweedfs_filer` + `SEAWEEDFS_FILER_GRPC_ADDR` +
> `SEAWEEDFS_FILER_INSECURE=true`（见文首「存储后端选择」）。

TLS：CP 本身是明文 HTTP(:8080)/gRPC(:9090)，前置 Caddy/nginx 终结 TLS（见 §10.4 / 路径 A Caddyfile）。

### B.3 安装 Edge Agent（每台边缘设备）

```bash
sudo install -D -m 0755 bin/agent /opt/fileagent/agent
sudo install -D -m 0640 agent/config.toml.example /etc/fileagent/agent.toml
sudoedit /etc/fileagent/agent.toml            # 填 server.endpoint、watch 路径等
sudo cp deploy/systemd/fileagent-agent.service /etc/systemd/system/
sudo systemctl daemon-reload
sudo systemctl enable --now fileagent-agent
```

Windows 设备见 [`../../deploy/windows/install-agent.ps1`](../../deploy/windows/install-agent.ps1)
（NSSM 封装）与 `agent/config.windows.toml.example`；`agent.exe` 取自 CI
`build-agent.yml` 产物（`agent-windows-amd64`）或 `make build-agent-windows`（需 mingw）。

#### 时钟同步要求（IC-BUG-48 已知边界）

Agent 的内容判重使用文件时间戳做「racy 窗口」预筛。已知边界：若系统时钟被
**step 回拨**到某个旧文件时间戳的同一粒度内、且在该粒度内发生同尺寸改写、
之后时钟再走过旧锚点——该次改写会被预筛判为「已采集」（漏采；边界由哈希
确认兜底的场合除外）。产品已拍板接受此边界（2026-11-10，与 git/rsync 等
同类工具的通行取舍一致）。

**运维要求**：部署主机的 NTP 客户端只做 **slew（渐变）**，不做 step（跳变）；
chrony 配置 `makestep` 仅限启动阶段（例如 `makestep 1.0 3`），禁止生产期
step。运维监控建议对时钟突变（`chronyc tracking` 的 leap/offset 异常）告警；
时钟 step 后对采集目录做一次人工核对（对照 `file_entries` 的 sha256）可
排除该边界的影响。

---

## Agent enrollment（首次注册审批）

Agent 首次启动是显式状态机（`INIT → PENDING → APPROVED → RUNNING`）：

1. Agent 生成机器指纹（缓存于 `fingerprint_file`），gRPC `Register()` 上报，进入 **PENDING**。
2. 管理员在 Web UI 的 Agent 列表**审批**该 agent。
3. Agent 轮询到审批后取得 token（加密存 `token_file`，0600），进入 **RUNNING` 开始采集。

未审批前 agent 会持续等待（有日志），不采集。

---

## CP 启动自检失败怎么排查（IC-BUG-40）

CP 启动后会用**实际生效的配置**（`MINIO_*` 环境变量，不是 init 脚本的 `SW_CP_*`/`CP_ADMIN_*`）
在后台做一次存储自检：用 CP 的 S3 身份对探测桶（`MINIO_STARTUP_CHECK_BUCKET`，默认
`data-sensor`）做一次 `ListBucketMultipartUploads`（200 响应还必须**点名该桶**才算数），
再用 `MINIO_ROLE_ARN` 真实签一次 STS `AssumeRole`（凭据用完即丢）。**任何失败都会在
`MINIO_STARTUP_CHECK_TIMEOUT`（默认 120s）内退避重试；窗口耗尽仍失败，CP 会拒绝启动**（打
`storage startup self-check FAILED: window expired, shutting down` 的 Error（级别是
Error，不是 Fatal），进程非零退出）。窗口内 `/healthz` 照常 200，这是有意为之：全新环境里
`init-minio.sh` 必须在 CP 起来之后才能跑（它初始化时要拨 CP 的 webhook）。

自检失败的日志**只有白名单字段**，没有任何原始错误文本（防泄漏设计）。终局 Error 长这样
（真实字段示例，非 secret）：

```json
{"level":"error","msg":"storage startup self-check FAILED: window expired, shutting down",
 "item":"s3-identity (ListBucketMultipartUploads)","class":"auth","endpoint":"127.0.0.1:9000",
 "access_key_id":"cpAdminIAM0000000000","s3_code":"SignatureDoesNotMatch","http_status":403,
 "attempts":5,"window":120,"fix_hint":"check MINIO_ENDPOINT / MINIO_ACCESS_KEY / MINIO_SECRET_KEY ..."}
```

排查步骤（按终局 Error 的字段定位）：

1. **看 `item` 字段**：`s3-identity` = S3 凭据/端点/桶问题；`sts-assume-role` = role ARN 或 STS 问题。
2. **看 `class` 字段**：`auth` = 后端拒绝了身份（secret 配错 / 身份不存在）；`config` = 请求与部署
   不匹配（桶不存在、role 未授权、端点路由到别的服务）；`network` = 连不上（存储没起、端点配错、
   防火墙，`net_kind` 细分为 `dial_refused`/`timeout`/`dns`/`tls`/`other`）；`unknown` = 无法分类。
3. **看 `s3_code` / `sts_code` / `http_status`**：服务端错误码（只输出预定义机器码，其余显示
   `<non-standard>`）。注意：MinIO 的 STS 会把签名错误包成 `sts_code=AccessDenied`，
   要靠 `class=auth` 与 fix_hint 判断。
4. **对照 `endpoint` 与 `access_key_id`**（日志只打 key id，绝不打 secret）：确认它们与存储侧一致——
   MinIO 后端对照 `init-minio.sh` 的 `CP_ADMIN_ACCESS_KEY`/`CP_ADMIN_SECRET_KEY`；SeaweedFS 后端
   对照 `deploy/seaweedfs/env-defaults.sh` 的 `SW_CP_ACCESS_KEY`/`SW_CP_SECRET_KEY`（渲染进 s3.json）。
5. **按 `fix_hint` 行动**：日志自带的修复提示即下一步。

常见场景：

| 终局字段特征 | 含义 | 处置 |
|------|------|------|
| `s3_code=SignatureDoesNotMatch` | secret 与存储侧不一致（含轮换后漏改） | 对齐 `MINIO_SECRET_KEY` 与存储侧 CP 身份。**MinIO 后端**：要轮换用 `CP_ADMIN_ROTATE=1` 重跑 `init-minio.sh`（该开关只属于 MinIO 脚本）。**SeaweedFS 后端**：没有等价开关——改 `SW_CP_SECRET_KEY` 后重新 `render-seaweedfs-configs.sh`、重启 `seaweed-filer`，再同步 CP 与 `EnvironmentFile` 并重启 CP |
| `s3_code=InvalidAccessKeyId` | CP 身份不存在于存储侧 | 全新环境：先跑 init 脚本再重启 CP；已初始化环境：检查 `MINIO_ACCESS_KEY` 是否被改 |
| `s3_code=NoSuchBucket` | 探测桶不存在 | 全新环境先跑 init；自定义 `MINIO_STARTUP_CHECK_BUCKET` 的桶要事先创建（MinIO 的 init 固定只建 `data-sensor` 与 `tmp-uploads` 两个桶，其他桶不建；SeaweedFS 可用 `SW_BUCKET_DATA`） |
| `http_status=200` 且无 `s3_code` | 200 但不是该桶的 S3 列表响应 | `MINIO_ENDPOINT` 可能指向了别的服务/被网关错误路由，核对 S3 API 地址 |
| `sts_code=AccessDenied` 且 `class=config`（仅 SeaweedFS） | role 未授权 | `MINIO_ROLE_ARN` 与 iam.json 的 role 不一致（SeaweedFS 默认 12 零账号段，MinIO 默认空账号段，不可混用） |
| `net_kind=dial_refused`/`timeout` 等（network） | 存储晚于 CP 或端点配错 | 窗口内会自行恢复；持续失败则检查 `MINIO_ENDPOINT` 与存储是否在跑 |
| 窗口内一直 Warn 后自检通过 | 存储启动慢于 CP | 正常现象，无需处理；嫌慢可调大 `MINIO_STARTUP_CHECK_TIMEOUT` |

> 已知盲区：MinIO 的 STS 不校验 RoleArn（任意 ARN 都签发成功），所以「role 配错」在 MinIO
> 后端不会被自检拦下，只在 SeaweedFS 后端报 `sts_code=AccessDenied`。这是 MinIO 后端行为，不是自检缺陷。

---

## 部署后验证清单

| 检查 | 命令 / 动作 | 期望 |
|------|-------------|------|
| 迁移已应用 | CP 启动日志 | `db migrate: migrations applied successfully`（或 already up to date） |
| Liveness | `curl -k https://<host>/healthz`（经 Caddy）或 `curl http://<cp>:8080/healthz` | `{"status":"ok"}` 200 |
| 首个管理员 | 读取 `BOOTSTRAP_ADMIN_CREDENTIALS_FILE`（容器：`/data/...`；主机：`/var/lib/fileagent/...`） | 用户名 + 口令 |
| 登录（Readiness） | Web UI 或 `POST /api/auth/login` | 200 + JWT |
| Web UI | 浏览器打开 `https://<host>/` | 仪表盘渲染；深链硬刷新经 SPA fallback 正常 |
| Agent gRPC | agent 启动后 Web UI 出现 PENDING agent | 可审批 |

---

## 相关文件

- 运维手册（配置参考 / 升级 / 备份 / 排障）：[`operations.md`](operations.md)
- 部署产物：`controlplane/Dockerfile`、`deploy/docker-compose.prod.yml`、`deploy/caddy/Caddyfile`、
  `deploy/systemd/*.service`、`deploy/windows/install-agent.ps1`
- SeaweedFS 后端：`deploy/docker-compose.seaweedfs.yml`、`deploy/seaweedfs/`（`iam.json.tpl` /
  `s3.json.tpl` / `filer.toml` / `env-defaults.sh`）、`deploy/scripts/render-seaweedfs-configs.sh`、
  `deploy/scripts/init-seaweedfs.sh`
- 架构背景：`docs/design/system-design.md §10`
- 决策：`DECISIONS.md` D-022（Web UI 嵌入）、D-023（迁移嵌入 + 部署形态）、D-036（MinIO 镜像自持，
  过渡）、D-037（SeaweedFS 目标后端 + 事件源与删桶语义）
