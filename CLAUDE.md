# CLAUDE.md — FileAgent 项目全局说明

> 所有 AI Agent 在开始任何任务之前，必须先完整阅读本文件。

---

## 项目概述

**文件采集同步存储分发系统（FileAgent）**

一套完全私有化部署的文件采集、同步、存储与分发平台。边缘设备上的 Agent
采集文件后直传对象存储（MinIO 过渡默认 / SeaweedFS 目标，D-037），Control Plane 负责管理调度，
Web UI 提供管理界面，SDK 供内部系统集成。

详细设计见：`docs/design/system-design.md`

---

## 架构总览

- 系统明确分为**控制平面**和**数据平面**（`system-design.md` §§1.4, 2.2）。
- 控制平面：`Agent <-> Control Plane` 走 **gRPC/TLS**；`Web UI / SDK -> Control Plane` 走 **HTTPS REST**。
- 数据平面：`Agent -> 对象存储`（MinIO 过渡默认 / SeaweedFS 目标，D-037）走 **S3 API/TLS**，使用短期 **STS 凭据**，文件内容**不经过** Control Plane。
- 固定基础设施：**PostgreSQL**（持久化）、**Redis**（TTL/锁/在线状态）、**NATS JetStream**（事件总线）、**对象存储**（MinIO 过渡默认；目标后端 SeaweedFS CE，D-037）。

---

## 仓库结构

```
fileagent/                        # Monorepo 根目录
├── CLAUDE.md                     # 本文件（所有 Agent 必读）
├── TASK_LIST.md                  # 任务入口索引（轻量导航，不承载状态）
├── DECISIONS.md                  # 技术决策记录（修改前必读）
├── Makefile                      # 统一构建入口（make build → bin/）
│
├── bin/                          # ⚠️ 编译产物（.gitignore 忽略，不提交）
│
├── docs/
│   ├── design/                   # 当前有效的设计文档（系统设计、写入准入、契约、元数据、UI 重做等）
│   ├── ops/                      # 部署与运维文档（deployment.md、operations.md）
│   ├── reports/                  # 审计与调研报告；当前权威报告保留在本目录
│   │   └── archive/              # 一次性历史报告归档
│   └── tasks/                    # 任务管理（导航见 TASK_LIST.md）
│       ├── SCHEMA.md             # 字段定义与状态枚举
│       ├── active.md             # ⭐ 当前执行入口（唯一权威状态）
│       ├── consistency-ingest.md # IC track 技术内容（排期以 active.md 为准）
│       ├── backlog.md            # 待规划任务
│       ├── phases/               # 阶段主线记录（phase-3.md 保留为历史）
│       ├── archive/              # 已收官 track / 阶段归档
│       └── bugs/
│           ├── open.md           # 缺陷账本（计数与卡片状态的唯一事实来源）
│           └── closed.md         # 已关闭 Bug 归档
│
├── proto/                        # ⚠️ 契约文件，修改须知会所有模块
│   └── v1/
│       └── agent.proto
│
├── controlplane/                 # Control Plane 服务（Go）
├── agent/                        # Edge Agent（Go）
├── webui/                        # Web 管理后台（React）
├── sdk/
│   ├── python/                   # Python SDK
│   └── java/                     # Java SDK
│
├── deploy/
│   ├── docker-compose.dev.yml    # 本地开发环境
│   ├── docker-compose.test.yml   # 集成测试环境
│   └── scripts/
│       └── init-minio.sh
│
├── test/
│   └── fault-injection/          # B3 故障注入测试（filer 订阅链路四场景，见其 README.md；计划入 CI）
│
├── research/
│   └── storage-layer-eval/       # 存储层替代调研的测试工具与原始结果（研究工具，不进 CI；报告见 docs/reports/）
│
└── .github/
    └── workflows/                # CI 配置
```

---

## 模块边界（已落地）

- `agent/`：Go 单二进制，包含 watcher / scheduler / executor / uploader / SQLite 队列 / credential manager（`system-design.md` §§4.1, 4.9）。
- `controlplane/`：Go 服务，包含 gRPC 服务端、REST API、agent manager、indexer、STS manager、后台 worker（`system-design.md` §§5.1, 5.12）。
- `webui/`：Vite + React + Ant Design Pro，按 `pages/`、`services/`、`store/` 组织（`system-design.md` §7.5）。
- `sdk/python/`：Python SDK，核心是 `auth.py`、`http.py`、各资源模块（`system-design.md` §8.2）。

---

## 技术栈约定

### 通用
- 所有配置项必须通过环境变量或配置文件注入，**禁止 hardcode**
- 日志统一输出结构化 JSON 格式
- 时间统一使用 UTC，数据库字段使用 TIMESTAMPTZ

### Go（controlplane / agent）
- Go 版本：**1.22+**
- 错误处理：显式返回 error，禁止 panic（除非程序无法继续运行）
- 日志库：**zap**（uber-go/zap）
- HTTP 框架：**Gin**（仅 controlplane）
- 数据库查询：**sqlc** 生成代码，禁止手写裸 SQL 字符串拼接。生成器版本由 **`tools/` 子模块**钉定
  （`tools/go.mod` 的 `tool` 指令），统一经 **`make generate`** 运行——**禁止手改 `*.sql.go` 等生成文件**；
  改查询请编辑 `controlplane/internal/db/queries/*.sql` 后 `make generate`。CI（`ci-cp.yml`）会跑
  `make generate` + `git status --porcelain` 拦截漂移（含新增文件）。
  > 注：sqlc 的依赖要求 **Go 1.26+**（`tools/go.mod` 声明 `go 1.26.0`）。服务代码本身仍是 Go 1.22+，
  > 但 `make generate` 需要 Go 1.26+；`GOTOOLCHAIN=auto`（默认）会按需自动下载对应 toolchain。
- gRPC 契约：**buf** 生成 `api/v1/*.pb.go`（buf 自带编译器，不需要系统 protoc）。生成器版本由
  **`tools/` 子模块**钉定（`tools/go.mod` 的 `tool` 指令），统一经 **`make generate`** 运行——
  **禁止手改 `api/v1/*.pb.go`**；改契约请编辑 `proto/v1/agent.proto` 后 `make generate`。
  CI（`ci-proto.yml`）会跑 `make generate-proto` + `git status --porcelain` 拦截漂移（含新增文件），
  并用 **`buf breaking`**（对 master 比对）机器强制「只增字段、不改字段编号、不删字段」。
  `buf.gen.yaml` 的插件必须是 `local:`（版本来自 `tools/`），**严禁 `remote:`**——远程插件版本随
  buf 注册中心漂移。见 DECISIONS.md D-032。
- 测试框架：**testify**（assert + require + mock）
- 单元测试覆盖率要求：**≥ 80%**（核心业务逻辑 ≥ 90%）
- 每个导出函数必须有 godoc 注释

### React（webui）
- Node 版本：**24**（`>=24.0.0 <25.0.0`）
- 包管理器：**pnpm 11**（`pnpm@11.0.4`，`>=11.0.0 <12.0.0`）
- UI 组件：**Ant Design 5 + ProComponents**
- 状态管理：**Zustand**
- HTTP：**Axios + SWR**
- 构建：**Vite**
- 测试：**Vitest + React Testing Library**

### Python SDK（sdk/python）
- Python 版本：**3.10+**
- 包管理：**Poetry**
- HTTP 客户端：**httpx**
- 测试：**pytest + respx**（mock HTTP）

### Java SDK（sdk/java）
- Java 版本：**11+**
- 构建：**Gradle**
- HTTP 客户端：**OkHttp3**
- 序列化：**Jackson**
- 测试：**JUnit 5 + MockWebServer**

---

## 契约文件（修改前必须在 DECISIONS.md 记录）

以下文件是多模块共享的接口契约，**任何修改都可能影响其他模块**：

| 文件 | 影响范围 | 修改规则 |
|------|----------|----------|
| `proto/v1/agent.proto` | controlplane + agent | 只增字段，不改字段编号；不删除字段。由 `buf breaking`（对 master 比对，`ci-proto.yml`）机器强制 |
| `deploy/docker-compose.test.yml` 中的端口定义 | 所有集成测试 | 端口固定：PostgreSQL `5432`、Redis `6379`、MinIO `9000/9001`、NATS `4222/8222`；修改前通知所有模块 |
| `controlplane/migrations/` 迁移文件 | controlplane + 所有依赖 DB 的测试 | 只追加，不修改已有迁移文件 |
| REST 接口路径 | controlplane + 所有客户端 | 资源类接口统一在 `/api/v1/...`；认证接口统一在 `/api/auth/*`，不得混写 |
| 文件查询分页 | controlplane + SDK | cursor-based pagination，不得改为 offset-based |

> **隐性契约速查**：状态枚举大小写映射、列表信封形状、trollsift 模板变量、错误响应格式等
> 跨模块口头约定，已成文于 [`docs/design/contracts.md`](docs/design/contracts.md)（参考索引，权威仍是代码）。

---

## 关键实现模式

- Agent 生命周期是显式状态机：`INIT -> PENDING -> APPROVED -> RUNNING -> OFFLINE/REVOKED`；离线时继续写本地 SQLite 队列，重连后补传（`system-design.md` §4.2）。
- 上传策略按大小分流：`<=64MB` 单次上传，`>64MB` 分片上传；分片大小 `64MB`，断点续传状态保存在 SQLite（`system-design.md` §4.5）。
- 心跳周期是 `30s`，Control Plane 通过 Redis TTL `90s` 判定离线（`system-design.md` §5.2）。
- STS 默认有效期 `1h`，到期前刷新；JWT 身份认证与 STS 上传凭据是两套独立机制（`system-design.md` §§4.7, 5.7）。
- Control Plane 在处理 `UploadResult` 后做文件归类与索引，并发布 `events.file.uploaded` 等 NATS 事件（`system-design.md` §§5.8, 5.9）。
- 第一版已知边界：**单组织**、**Bearer JWT**、**不启用 mTLS**、**Control Plane 单实例**（`system-design.md` 附录 D）。

---

## 编码规范

### 必须遵守

- **每个函数/方法必须有注释**（Go: godoc 格式；Python: docstring；Java: Javadoc）
- **每个公共接口必须有对应单元测试**，覆盖正常路径 + 至少一个错误路径
- **禁止在业务代码中直接使用** `fmt.Println` / `print()` 等，统一使用日志库
- **数据库操作必须支持 context 取消**，传入 `ctx context.Context`
- **所有外部依赖（DB、Redis、MinIO、NATS）必须通过接口抽象**，便于单元测试 Mock

### 临时文件与工作区纪律

跨平台前提：**不要假设 `/tmp` 的存在、位置、是否为内存盘、或是否会被自动清理。**
各平台差异极大（tmpfs 或磁盘；重启清空、按天清理、或永不清理；真目录或符号链接），
任何一条都不能当成默认值——历史上因此在开发机上攒出过数 GB 永不回收的构建缓存与仓库副本。

- **临时文件放在工作树内已被 `.gitignore` 忽略的目录**（如 `bin/`）。
  这样 `git status` 保持干净，且**删除工作树即完成清理**，不需要额外的清理步骤。
- **需要临时目录的工具：设 `TMPDIR` 指向该目录**，不要逐个工具去配。
  `mktemp` 与绝大多数 Unix 工具、Go 工具链都尊重 `$TMPDIR`。
- **禁止覆盖 `GOCACHE`**，使用工具链默认值（共享且常热，跨分支复用还能加速编译）。
  为每个分支/每轮实验各建一个缓存目录是数 GB 级别的浪费。
- **需要整份仓库副本时用 `git worktree add`**，不要 `cp -R` 到临时目录。
- **确实必须写到工作树之外时**，两者缺一不可：
  ```bash
  d=$(mktemp -d "${TMPDIR:-/tmp}/fileagent.XXXXXX")
  trap 'rm -rf "$d"' EXIT INT TERM
  ```
  **只用 `mktemp` 而不配 `trap` 不算数**——随机后缀只防撞名，不会自己消失。

### 测试规范

```
每完成一个函数/模块，立即编写对应测试，不得积压。

测试文件命名：
  Go:     xxx_test.go（与源文件同目录）
  Python: test_xxx.py（tests/ 目录）
  Java:   XxxTest.java（src/test/java/）

测试必须覆盖：
  1. Happy path（正常输入，期望输出）
  2. Error path（无效输入、依赖失败等错误场景）
  3. Edge case（空值、边界值、并发场景）

单元测试中禁止：
  - 访问真实数据库
  - 访问真实 Redis
  - 访问真实 MinIO / NATS
  - 发出真实 HTTP 请求
  以上均须 Mock
```

### 测试覆盖率要求

**覆盖率标准：**

- Go（controlplane / agent）：整体 **≥ 80%**，核心业务逻辑 **≥ 90%**
- Python SDK：整体 **≥ 80%**
- Web UI（Vitest）：核心 store / service 层 **≥ 80%**

**运行覆盖率报告：**

```bash
# Go（在 controlplane/ 或 agent/ 目录下）
go test ./... -coverprofile=coverage.out
go tool cover -html=coverage.out -o coverage.html   # 生成 HTML 报告
go tool cover -func=coverage.out | tail -1           # 查看总覆盖率

# Python SDK
cd sdk/python
poetry run pytest --cov=fileagent --cov-report=term-missing --cov-report=html

# Web UI
cd webui
pnpm test --coverage
```

**强制要求：**

- 每完成一个 Phase 2+ 的任务，必须运行覆盖率检查，确保未低于阈值。
- PR 提交前需附上主要模块的覆盖率数据（可在 PR 描述中粘贴 `go tool cover -func` 输出）。
- 禁止为提高覆盖率数字而写无意义的空测试。

### Git 规范

```
提交信息格式：<type>(<scope>): <subject>

type:
  feat     新功能
  fix      Bug 修复
  test     添加或修改测试
  refactor 重构（不影响功能）
  docs     文档变更
  chore    构建/工具链变更

示例：
  feat(agent): implement multipart upload with resume support
  test(controlplane): add unit tests for JWT token revocation
  fix(agent): fix credential refresh timing when TTL < 10min
```

---

## 本地开发环境启动

> **⚡ 一条命令验证整条链路**：`bash deploy/scripts/smoke.sh`
> 它是下面这套步骤的**可执行版本**（CI 的 `ci-smoke.yml` 跑的就是它），
> 默认用独立项目名与高位端口，可与你正在跑的 dev 环境并存、互不影响。
> 手工分步操作见下。
>
> smoke 验证的是正常路径；改 filer 订阅 / 存储事件源相关代码时还需跑
> **故障注入测试** `bash test/fault-injection/run.sh`（断流重连、filer 重启、
> CP 停机写入、filer 硬杀四场景，验故障后的账本一致性；何时必跑见其
> [`README.md`](test/fault-injection/README.md)）。

```bash
# 1) 启动基础服务（PostgreSQL、Redis、MinIO、NATS），--wait 等 healthcheck 通过
docker compose -f deploy/docker-compose.dev.yml up -d --wait

# 2) 构建。⚠️ `make build` 产出的是**纯 API 二进制，不含 Web UI**（GET / 会 404）；
#    要 Web UI 必须用 bundle（或 go build -tags webui）
make bundle

# 3) 启动 Control Plane
#    ⚠️ 不需要 migrate CLI：迁移已内嵌进二进制，启动时自动应用（D-023）
#    ⚠️ CP 是常驻前台进程。下面用 nohup 放后台，好让第 4 步能在同一个终端接着跑；
#       想看实时日志就另开一个终端前台跑 ./bin/controlplane，再在原终端执行第 4 步。
cp controlplane/.env.example deploy/config/controlplane.env   # 首次；deploy/config/ 已 gitignore
set -a && . deploy/config/controlplane.env && set +a
nohup ./bin/controlplane > /tmp/fileagent-cp.log 2>&1 &
until curl -sf -o /dev/null http://127.0.0.1:8080/healthz; do sleep 1; done   # 等它真的起来

# 4) 初始化 MinIO（首次）——⚠️ 必须在 Control Plane 已经在监听之后再跑
#    原因：MinIO 配置 webhook 时会**真的去拨**这个地址，CP 没起来则整个脚本失败退出，
#    连带后面的事件订阅与三项自检都不会执行。
#    ⚠️ 脚本默认的 http://controlplane:8080/... 只在 docker-compose.prod.yml 里成立
#    （那里 CP 是同网络里的容器）；dev 的 CP 跑在宿主上，必须覆盖为 host.docker.internal。
# ⚠️ 同名变量、格式不同（两份文档都踩过）：init-minio.sh 的 MINIO_ENDPOINT 是 mc 用的
#    **完整 URL（含 scheme）**，而 controlplane 的同名配置是 **host:port（无 scheme）**。
#    你若在本终端 source 过 CP 的 env 文件，这里**必须显式覆盖**，否则 mc 报 Invalid URL。
MINIO_ENDPOINT=http://localhost:9000 \
WEBHOOK_ENDPOINT=http://host.docker.internal:8080/internal/minio-event \
WEBHOOK_AUTH_TOKEN="$INTERNAL_WEBHOOK_SECRET" \
  bash deploy/scripts/init-minio.sh
```

**本地服务端口：**

| 服务 | 端口 |
|------|------|
| PostgreSQL | 5432 |
| Redis | 6379 |
| MinIO API | 9000 |
| MinIO Console | 9001 |
| NATS | 4222 |
| NATS Monitor | 8222 |

---

## 集成测试

```bash
# 前置：MinIO 镜像是私有 GHCR package（D-036，按 digest 钉定），首次运行需先登录：
#   docker login ghcr.io -u <github-user>    # PAT 需要 read:packages
# 完全离线的环境走 docs/ops/deployment.md §0.1 的离线导入路径。

# 启动集成测试专用环境
docker compose -f deploy/docker-compose.test.yml up -d

# 运行 Control Plane 集成测试
cd controlplane && go test ./... -tags=integration

# 运行 Agent 集成测试
cd agent && go test ./... -tags=integration

# 关闭测试环境
docker compose -f deploy/docker-compose.test.yml down -v
```

---

## 重要决策快速参考

> 完整记录见 `DECISIONS.md`

| 决策点 | 结论 |
|--------|------|
| Agent ↔ Control Plane 通信 | gRPC 双向流，不用 WebSocket |
| Agent 文件上传 | 直传对象存储（MinIO 过渡默认 / SeaweedFS 目标，D-037），不经过 Control Plane |
| Agent 身份认证 | Bearer JWT Token，第一版不启用 mTLS |
| 数据库主键 | 统一 UUID v4 |
| 分页方式 | Cursor-based pagination，不用 offset |
| Agent 本地持久化 | SQLite，不用其他嵌入式 DB |
| 多租户 | 第一版单组织，org_id 字段已预留 |
| Control Plane HA | 第一版单实例，无状态设计为 HA 预留 |
| 对象存储 | 替换目标 SeaweedFS CE；MinIO 只作过渡（当前代码默认后端，自持镜像，D-036）；运行时只抽象「存储事件源」（见 D-037） |
| 二进制构建与输出 | `make build` → `bin/`（纯 Go）；`make bundle` 产出含 Web UI 的单文件 CP（见 D-022）；禁止提交编译产物（见 D-003） |

---

## 当前阶段

**里程碑 B：换存储 + schema 定型 → 可试点**（2026-10-12 产品拍板）。目标 A（采集 → 索引 → 下载端到端）
已于 2026-09-24 审计确认达成；当前目标是在真实环境试点之前完成 SeaweedFS 切换（D-037）与检索/数据时间 schema 定型。
存储现状：MinIO 是**过渡默认**（`STORAGE_EVENT_SOURCE` 默认 `minio_webhook`，部署脚本 `FA_STORAGE` 默认 `minio`），
**SeaweedFS CE 是目标后端（D-037），尚未完全迁移**。唯一的挡试点缺陷见
[`docs/tasks/active.md`](docs/tasks/active.md)（具体卡号只在 active.md 维护）。
**进度、剩余项与「明确不做」清单只以 [`docs/tasks/active.md`](docs/tasks/active.md) 为准**；
Phase 3 已完成，`docs/tasks/phases/phase-3.md` 保留为历史主线记录。

> **文档权威优先级**（层级从高到低）：
> 1. **代码是最终真相**——`proto/v1/agent.proto`、`controlplane/migrations/`、
>    handler 的 struct/响应体即契约本身；任何冲突以代码为准。
> 2. `DECISIONS.md` 记录**决策与其理由**——解释代码为何如此、否决了什么，
>    用于理解背景，**不覆盖代码实现**。
> 3. `system-design.md` 是**架构背景**，最可能滞后于代码。
>
> 修改行为的决策，收尾应就地更新 `system-design.md` 相关章节，避免文档再次漂移。

**开始任务前必须确认（按顺序）：**
1. 读本文件（`CLAUDE.md`）全文。
2. 读 `docs/tasks/active.md` 确认当前里程碑、剩余项与前置依赖。
3. 若要了解历史主线，读 `docs/tasks/phases/phase-3.md`（历史记录，不承载当前状态）。
4. 若涉及 Bug 修复，读 `docs/tasks/bugs/open.md`。
5. 阅读 `docs/design/system-design.md` 中与本次任务相关的章节。
6. 若要修改共享契约文件，先在 `DECISIONS.md` 中记录决策。
