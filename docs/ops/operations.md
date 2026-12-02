# 运维手册（Operations）

> 配置参考、健康检查、升级、备份与故障排查。部署步骤见 [`deployment.md`](deployment.md)。

---

## 1. Control Plane 配置参考（环境变量）

CP **仅从环境变量**读取配置，启动时校验并一次性报出所有缺失项。

### 必填

| 变量 | 说明 / 示例 |
|------|-------------|
| `DATABASE_URL` | `postgres://user:pass@host:5432/fileagent?sslmode=disable` |
| `REDIS_URL` | `redis://[:pass@]host:6379/0`（`rediss://` 走 TLS） |
| `JWT_SECRET` | JWT 签名密钥（HMAC-SHA256），强随机 ≥32 字节 |
| `MINIO_ENDPOINT` | 内网端点，CP 自身调用（STS AssumeRole + 建桶）用；`host:port`（无 scheme，由 `MINIO_USE_SSL` 决定）。**变量名两种后端通用**：SeaweedFS 后端填其 S3 API 端口（dev 默认 `127.0.0.1:38333`） |
| `MINIO_ACCESS_KEY` / `MINIO_SECRET_KEY` | CP 的 S3 身份凭据（用于 STS AssumeRole、预签名 GET 与建桶）。MinIO 后端由 `init-minio.sh` 创建，**不得使用 root 的 service account**；SeaweedFS 后端是渲染进 `s3.json` 的 `SW_CP_*` |
| `NATS_URL` | `nats://host:4222`（JetStream 需开启） |

### 可选（含默认值）

| 变量 | 默认 | 说明 |
|------|------|------|
| `HTTP_PORT` | `8080` | REST + Web UI 端口 |
| `GRPC_PORT` | `9090` | Agent gRPC 端口 |
| `LOG_LEVEL` | `info` | `debug`/`info`/`warn`/`error` |
| `MINIO_USE_SSL` | `false` | 内网 S3 客户端 TLS（两种后端通用） |
| `MINIO_PUBLIC_ENDPOINT` | =`MINIO_ENDPOINT` | 面向客户端的端点：写入 STS payload 交给 agent、并作为 presign URL 的 host；须对浏览器/agent 可达（D-024） |
| `MINIO_PUBLIC_USE_SSL` | =`MINIO_USE_SSL` | public 端点 TLS |
| `MINIO_ROLE_ARN` | `arn:aws:iam:::role/agent-role` | STS AssumeRole。**SeaweedFS 的账号段是 12 个零**（`arn:aws:iam::000000000000:role/agent-role`），两者不可混用 |
| `MINIO_STARTUP_CHECK_TIMEOUT` | `120s` | CP 启动存储自检的总重试窗口；窗口耗尽即拒绝启动（IC-BUG-40） |
| `MINIO_STARTUP_CHECK_BUCKET` | `data-sensor` | 启动自检探测的桶，**必须真实存在** |
| `STORAGE_EVENT_SOURCE` | `minio_webhook` | 存储事件源：`minio_webhook`（默认，MinIO 过渡期）或 `seaweedfs_filer`（D-037 目标）。未知值启动即失败，不回退 |
| `SEAWEEDFS_FILER_GRPC_ADDR` | `""` | filer gRPC 地址（`host:port`）；`STORAGE_EVENT_SOURCE=seaweedfs_filer` 时必填 |
| `SEAWEEDFS_FILER_INSECURE` | `false` | **必须显式 `true`** 才允许明文 filer gRPC；未设置则拒绝启动（mTLS 归 B7） |
| `SEAWEEDFS_RESUME_MARGIN` | `60s` | 每次重连续订从「声明游标 − 余量」开始，覆盖 filer 时钟回拨（须为正） |
| `SEAWEEDFS_CLIENT_NAME` / `SEAWEEDFS_CLIENT_ID` | `fileagent-controlplane` / `1` | 订阅身份；多个 CP 实例对同一 filer 时必须区分 |
| `SEAWEEDFS_APPLY_MAX_RETRIES` / `SEAWEEDFS_APPLY_RETRY_BACKOFF` | `8` / `1s` | 单事件应用失败的重试上限与退避；超上限断流重订 |
| `SEAWEEDFS_SOURCE_ID` | `seaweedfs:<SEAWEEDFS_FILER_GRPC_ADDR>` | 覆盖 `storage_event_cursors` / `storage_event_marks` 的 `source_id`；同一 filer 多 CP 实例时用它区分 |
| `JWT_ACCESS_TOKEN_TTL` | `2h` | 用户 access token |
| `JWT_REFRESH_TOKEN_TTL` | `720h` | 用户 refresh token |
| `AGENT_TOKEN_TTL` | `720h` | Agent 长效 token |
| `API_RATE_LIMIT_PER_MINUTE` | `600` | 每用户限流；≤0 关闭 |
| `INTERNAL_WEBHOOK_SECRET` | `""` | MinIO→CP webhook 共享密钥；**空则拒绝所有 webhook**，生产必设 |
| `BOOTSTRAP_ADMIN_USERNAME` | `admin` | 首个管理员用户名 |
| `BOOTSTRAP_ADMIN_PASSWORD` | `""` | 空则随机生成并写入凭据文件 |
| `BOOTSTRAP_ADMIN_FORCE_RESET` | `false` | 每次启动重置管理员口令（救援用；需同时设 PASSWORD） |
| `BOOTSTRAP_ADMIN_CREDENTIALS_FILE` | `bootstrap_admin_credentials.txt` | 生成凭据的落盘路径（0600） |

> **`MIGRATIONS_PATH` 已移除**：迁移内嵌二进制，启动自动应用，不再需要外部迁移目录（D-023）。

---

## 2. Agent 配置参考（TOML + 环境变量覆盖）

配置源优先级：`--config` flag → `AGENT_CONFIG` 环境变量 → `./config.toml`。所有字段可被
`AGENT_*` 环境变量覆盖。模板：`agent/config.toml.example`（Linux）、
`agent/config.windows.toml.example`（Windows）。

| 段.字段 | 环境变量 | 默认 | 说明 |
|---------|----------|------|------|
| `server.endpoint` | `AGENT_SERVER_ENDPOINT` | （必填） | CP gRPC 地址 |
| `server.tls_ca_cert` | `AGENT_SERVER_TLS_CA_CERT` | 系统根 CA | 自定义 CA 证书路径 |
| `agent.fingerprint_file` | `AGENT_FINGERPRINT_FILE` | — | 机器指纹缓存路径 |
| `agent.token_file` | `AGENT_TOKEN_FILE` | — | 加密 token 落盘路径（0600） |
| `agent.data_dir` | `AGENT_DATA_DIR` | — | SQLite 队列 / 本地状态目录 |
| `upload.concurrency` | `AGENT_UPLOAD_CONCURRENCY` | `3` | 并发上传 worker |
| `upload.part_size_mb` | `AGENT_UPLOAD_PART_SIZE_MB` | `64` | 分片大小 |
| `upload.queue_max_size` | `AGENT_UPLOAD_QUEUE_MAX_SIZE` | `10000` | SQLite 队列上限 |
| `upload.retry_max` | `AGENT_UPLOAD_RETRY_MAX` | `10` | 每任务最大重试 |
| `metrics.enabled` / `metrics.port` | `AGENT_METRICS_ENABLED` / `_PORT` | `true` / `9100` | Prometheus 端点 |
| `log.level` | `AGENT_LOG_LEVEL` | `info` | 日志级别 |

> `log.output` / `log.max_size_mb` / `log.max_backups` 目前**未接线**：agent 只写 stdout，
> 轮转依赖 journald（Linux）/ NSSM（Windows）捕获。

---

## 3. 健康检查

`GET /healthz` 只做 **liveness**（永远返回 `{"status":"ok"} 200`，**不探依赖**）——适合
K8s livenessProbe / LB 心跳。**Readiness**（依赖是否 OK）通过实际业务探测判断，例如
`POST /api/auth/login` 能否返回 200，或独立监控 PG/Redis/NATS/对象存储（MinIO 或 SeaweedFS）。

---

## 4. 升级

- **迁移随启动自动执行且幂等**：新版二进制 + schema 变更一起发布是安全的（先滚 CP，迁移在启动时应用；
  重复启动对已最新的库是 no-op）。迁移文件**只追加不改**（契约约束）。
- **Control Plane**：无状态，可滚动重启（第一版单实例；停机窗口内替换二进制并 `systemctl restart`）。
- **Agent**：走 gRPC 下发新二进制 URL，agent 自下载→校验 SHA256→自替换→重启（system-design §10.7）。
  离线期间 agent 继续写本地 SQLite 队列，重连后补传。
- **对象存储**：升级 CP 不涉及存储。⚠️ 换存储实现 / 换元数据后端**不是**升级动作：SeaweedFS 换
  `filer.toml` 的后端会让旧数据从 S3「消失」（新库为空，D-037 部署实测），必须走 `fs.meta.save` /
  `fs.meta.load` 迁移。

---

## 5. 备份

| 对象 | 内容 | 方式 |
|------|------|------|
| PostgreSQL | 全部业务数据（用户/agent/规则/文件索引/事件投递） | `pg_dump` / 卷快照 |
| MinIO（MinIO 后端） | 对象数据本体 | MinIO 侧复制 / 卷快照 |
| SeaweedFS 数据（SeaweedFS 后端） | volume 卷（对象 chunk） | 卷快照；停写或按卷快照做一致性备份 |
| SeaweedFS 元数据（SeaweedFS 后端） | filer 的 leveldb3 元数据库（`seaweed_filer_data` 卷） | 卷快照；迁移/搬库用 `fs.meta.save` / `fs.meta.load`。**它和 volume 卷必须同一时间点配套**，否则 S3 视图与 chunk 不一致 |
| Bootstrap 凭据文件 | 首个管理员口令 | 首次记录后妥善保管；丢失可用 `BOOTSTRAP_ADMIN_FORCE_RESET` 救援 |

> Redis / NATS 为易失状态（TTL / 事件流），无需备份。
> SeaweedFS 后端的 CP 事件游标（`storage_event_cursors`）与待核对标记（`storage_event_marks`）在 PG 里，
> 随 PG 备份；恢复旧备份后游标会回退，重放由按路径回读的幂等写入吃掉。

---

## 6. SeaweedFS 运维（D-037 目标后端）

> 本节只覆盖 SeaweedFS 后端；MinIO 后端的 webhook / `mc` / IAM 轮换仍见 §7 与 `deploy/scripts/init-minio.sh`。
> 事实基线：**事件只是低延迟提示，L2 对账才是事实来源**。CP 收到 filer 事件后按 (bucket, key) 走
> S3 `HEAD` 回读再落账（`source='storage_readback'`），所以事件丢失不会立刻让索引出错，但会在对账前
> 留下窗口。

### 6.1 filer gRPC 与 mTLS

- CP 的存储事件源（`STORAGE_EVENT_SOURCE=seaweedfs_filer`）连 filer gRPC（容器内 18888，dev 宿主 38889）。
- filer gRPC **没有令牌鉴权，只有 mTLS，且是全权限端口**——能读改全部元数据，等同于存储管理面。
- mTLS 归 B7；在那之前只支持明文，且必须显式 `SEAWEEDFS_FILER_INSECURE=true`（fail-closed：漏设会拒绝
  启动，而不是悄悄明文裸连）。
- 运维要求：该端口只在内网 / 容器网络可达，**不要**像 dev compose 那样直接发布到对外网卡；对外只暴露 S3。
- 多 CP 实例连同一个 filer 时，给每个实例不同的 `SEAWEEDFS_CLIENT_ID` 与 `SEAWEEDFS_SOURCE_ID`：游标按
  `source_id` 单行存储，共用一行会被多个实例共同推进，实例重启后可能从别人的水位继续、跳过自己没处理的事件。

### 6.2 元数据日志保留与 purge

- SeaweedFS 的元数据日志（`/topics/.system/log/`）**默认永久保留**，这是事件源能重放的前提。
- `fs.log.purge` 以**整天**为粒度，只能清理「已确认消费完」的整天；清到游标之前 = 那段事件永远不会被
  投递（订阅**静默跳过**，不会报错），只能靠 L2 全量对账补。
- 需要控盘时：先确认 CP 游标已推进到安全水位（CP 空闲时会写心跳声明值），再 purge 更早的整天，并保留
  远大于计划停机时长的余量。`SEAWEEDFS_RESUME_MARGIN`（默认 60s）只覆盖 filer 时钟回拨，**不覆盖停机**。

### 6.3 游标越界自检

- CP 启动时（已有持久游标）会列最早的元数据日志文件并与游标比较；游标早于它即：Error 日志 +
  写一条 `storage_event_marks`（`reason='cursor_before_earliest_log'`）+ 继续启动（不阻塞）。
- 这些 marks **只写不消费**，消费方是 L2 对账（IC-13，尚未落地）——在那之前必须人工看：

```sql
SELECT reason, source_id, bucket, from_ts_ns, to_ts_ns, created_at
  FROM storage_event_marks
 WHERE resolved_at IS NULL
 ORDER BY created_at;
```

- 三种 reason：`gap`（每次断流重连后的缺口窗口）、`cursor_before_earliest_log`（日志已 purge 到游标之后）、
  `bucket_removed`（桶目录被删而账本仍有行——事故信号）。
- 缺口窗口**只记窗口、不扫描对象**（当前实现）；逐对象核对归 L2 对账。

### 6.4 删桶语义

- **非空桶**：S3 `DeleteBucket` 返回 **409**，且**不产生任何事件**。这依赖 filer 启动参数
  `-s3.allowDeleteBucketNotEmpty=false`（**默认是 true，即递归删除**，必须显式关掉）。
- **空桶**：只有一条「桶目录删除」事件，**没有逐对象删除事件**（leveldb3 删桶是整库删除）。CP 收到后不调
  索引 Sink：打 Error 日志 + 写 `storage_event_marks`（`bucket_removed`，带该桶 `status<>'deleted'` 行数），
  账本不动。
- **CP 侧删桶流程尚未实现**：D-037 第四条描述的流程（冻结桶、CP 侧判空、等旧 STS 凭据过期、存储原子
  判空、删 `buckets` 行）是**设计，不是现状**——`controlplane/internal/api/router.go` 的 `/buckets` 只有
  `GET`（List）与 `POST`（Create），没有 `DELETE`，也没有对应的 handler。在那之前不要按「CP 删桶流程」
  操作，也不要在文档/工单里引导别人走它。
- **当前是手工规程**（CP 侧删桶流程尚未实现，D-037 第四条只是设计）。按下面的**顺序**逐项人工执行：
  1. **冻结桶（唯一可靠的屏障是停 CP）**：从签发路径里「摘掉桶」并不能证明不会再签出新凭据——签发
     handler 可能在删除规则之前就读完了桶集合、甚至已完成 `GetBucketByID`，随后仍会调
     `IssueCredentials`（`controlplane/internal/grpcserver/handler.go` 的 `RefreshCredentials` /
     `bucketsForAgent`）。`stsRequestTimeout`（10s，`controlplane/internal/storage/sts.go`）只约束那一次
     HTTP 调用，约束不了 handler 的剩余工作；`buckets` 表也没有「删除中」列、没有任何持久化状态的
     应用闸门会拒绝签发（迁移里没有该列，`/buckets` 路由也只有 List/Create）。因此唯一可靠的做法：
     a. **停掉 CP 进程并确认它已经退出**：`sudo systemctl stop controlplane` 后用
        `systemctl is-active controlplane`（应为 `inactive`）与进程表确认；容器部署用 `docker stop`
        并确认容器已停；
     b. **保持停机，直到桶删除完成（第 4–6 步）**——期间不要启动 CP；
     c. CP 确认退出之后，才记录冻结时刻：「删除中」状态与冻结时刻记在**运维工单 / 变更单**（外部
        记录）。`buckets` 表当前**没有**生命周期 / 状态列——**不要手工改 `buckets` 行**去塞一个不存在
        的字段；工单记录只是运维凭据，**不是**应用闸门（应用侧没有任何东西会读它）。
     **硬前置**：如果运维不能停 CP，就**不要继续删桶**。删规则 + 等 10s 不足以证明在途 handler 不会再
     签出新凭据，继续删桶可能让旧凭据写进删后同名重建的桶。按第 2 步的窗口估算，删桶期间 CP 至少停机
     1h10s，排维护窗口时要按此预留。
  2. **等所有能写该桶的旧 STS 凭据过期**：CP 停机前已签发的凭据仍然有效（凭据由存储侧校验，CP 停机
     不影响它们），所以必须等它们全部过期。STS session policy 按桶名授权，旧凭据未过期时删存储或删
     `buckets` 行，都会让「删后同名重建」被旧凭据写进来。截止 = **冻结时刻 + STS 最长有效期
     （当前 `time.Hour`，`controlplane/internal/storage/sts.go`）+ 签发请求超时（当前 10s）**，
     即 **≥1h10s**——**不能只按「≥1h」**。若部署改过这两个值，以代码里的实际值相加；无法确认时取
     保守上界（例如 2h）并写明依据。**这一步完成前不得进入第 4 步及之后，也不要启动 CP。**
  3. **CP 侧清理（必须按外键顺序，否则会在外键处被拒）**：
     a. `pending_tag_values.source_rule_id`：先置空或删行（无级联）；
     b. `upload_logs` 的 `rule_id` / `file_entry_id`：置空或删行（均无级联）；
     c. `file_entries`：删除或归档（含 `status='deleted'` 的软删除行；`file_tags` 会级联删除，
        `tag_audit.file_entry_id` 会置空）；
     d. **最后**才删 `collection_rules` 行（此时不应再有任何引用）；
     e. 收尾核对：该桶没有 `status<>'deleted'` 的 `file_entries`、没有采集规则，也没有其它行引用这些
        `file_entries` / 规则。
     外键依据（行号已按当前迁移文件核对）：
     - `000001_init_schema.up.sql:103` — `collection_rules.bucket_id` → `buckets(id)`（无级联）
     - `000001_init_schema.up.sql:151` — `file_entries.rule_id` → `collection_rules(id)`（无级联）
     - `000001_init_schema.up.sql:152` — `file_entries.bucket_id` → `buckets(id)`（无级联）
     - `000001_init_schema.up.sql:176` — `upload_logs.file_entry_id` → `file_entries(id)`（无级联）
     - `000001_init_schema.up.sql:177` — `upload_logs.rule_id` → `collection_rules(id)`（无级联）
     - `000004_metadata_tags.up.sql:36` — `file_tags.file_entry_id` → `file_entries(id)`
       **ON DELETE CASCADE**
     - `000004_metadata_tags.up.sql:52` — `pending_tag_values.source_rule_id` →
       `collection_rules(id)`（无级联）
     - `000004_metadata_tags.up.sql:64` — `tag_audit.file_entry_id` → `file_entries(id)`
       **ON DELETE SET NULL**
     不按这个顺序会在外键处被拒，删到一半停下就是半清理状态。
  4. **存储 `DeleteBucket`**：非空桶必须返回 **409**（这正是 `allowDeleteBucketNotEmpty=false` 的作用）；
     收到 409 就停下排查，绝不换成递归删除或强删。结果不确定（超时 / 断连）时在工单里保持「删除中」，
     按重试确认存储侧真实状态，不要当作成功。
  5. **存储删除成功后**，才在确认备份的前提下**删除** CP 的 `buckets` 行（同样只能手工）。`buckets` 表
     没有状态列，所以**没有「标记」这回事**：要么删行，要么**保留行并在工单里写明原因**（保留行仍会
     出现在桶列表里，用户可见）。这一步失败就保持停机并告警，不回可用状态。
  6. **重启 CP 前先检查启动自检桶**：CP 启动自检用 `MINIO_STARTUP_CHECK_BUCKET`（**默认
     `data-sensor`**），该桶必须物理存在且 CP 身份可访问，否则重试窗口耗尽后 CP 拒绝启动（IC-BUG-40）。
     - 如果待删桶**就是**当前探测桶：先在配置里改成**另一个确实存在且可访问**的桶（没有就先建一个），
       再重启 CP；
     - 探测桶必须物理存在；`init-minio.sh` / `init-seaweedfs.sh` 默认只建 `data-sensor` 与
       `tmp-uploads`，不要假设别的桶已经存在；
     - 重启后确认 `/healthz` 返回 200，且启动日志没有 `storage startup self-check FAILED`。
     **第 4、5、6 步都完成后，才算删桶结束**（在此之前保持 CP 停机）。
- **绕过 CP 直接删非空桶 = 事故**：账本会指向不存在的对象，只能靠对账修；`bucket_removed` 标记只是
  告警，不会替你改账本。
- 判空必须在调存储之前完成：外键只守数据库这一侧，先删存储再删行被拒就会留下指向不存在桶的 CP 记录。

### 6.5 卷孤儿核对

- 删桶后卷的回收是**尽力而为**：元数据先删，再向 master 发删除 collection 的请求（15s 超时，失败只记日志）。
  删桶时 volume 或 master 不在线，卷就成为孤儿：S3 看不见，但照样占磁盘。
- 核对与回收走 master HTTP API（dev 默认 `http://localhost:39333`）：`collection.list` 列现存 collection、
  `collection.delete` 回收、`volume.fsck` 找无主 / 损坏卷。先用 `volume.fsck` 只读核对，再考虑删。
- **不要用 `fs.configure` 让多个桶或路径共用 collection**：共用后删桶既不删 collection 也不逐个删 chunk，
  数据全部成为孤儿。

### 6.6 停机顺序与关键开关

| 项 | 要求 |
|---|---|
| 停机顺序 | **filer → volume → master**；反了（先停 volume）会把 filer 的优雅关闭从约 15s 拖到约 90s |
| `stop_grace_period` | ≥ 60s（compose 三个服务均设 60s） |
| `-s3.allowDeleteBucketNotEmpty` | 必须 `false`；默认 `true` 是递归删除 |
| `-s3.autoCreateBucket` | `false`：桶生命周期由 init 脚本 / CP API 显式管理 |
| 集群 telemetry | master 的 `-telemetry` 默认 **true**（向 telemetry.seaweedfs.com 上报匿名统计），必须显式 `false` |
| `-ip`（volume / filer） | 必须是 compose 服务名（S3 网关按 `-ip:<port+10000>` 回连 filer），写宿主 IP 会连不上 |
| 元数据后端 | 只用 `leveldb3`（`deploy/seaweedfs/filer.toml` 挂载覆盖镜像自带的 leveldb2） |
| 反代后的 SigV4 | 代理须保留客户端 Host 并设 `-s3.externalUrl`；大文件要关闭代理的请求 / 响应缓冲 |

### 6.7 对象生命周期（只存不执行）

- `init-seaweedfs.sh` 会写入两条规则：`tmp-uploads` 的对象到期删除、`data-sensor` 的未完成分片上传到期
  中止。SeaweedFS 4.48 会**接受并回读**这两条规则，但**不会自己执行**——没有内置的 lifecycle worker
  （脚本结尾会打印 `stores lifecycle rules but does NOT execute them` 的提醒）。
- 所以在该 worker 落地前，`tmp-uploads` **不会自动过期**、失败的分片上传也**不会自动清理**；这部分空间
  要靠运维手工核对/回收，不要把它当成已生效的兜底容量。
- MinIO 后端的同名规则由 MinIO 自身执行，不需要额外组件。

---

## 7. 故障排查

| 症状 | 可能原因 / 处理 |
|------|-----------------|
| CP 启动即退出 | 某依赖不可达（fail-fast，无重试）；看日志定位 PG/Redis/NATS/对象存储；编排层会重拉 |
| **（MinIO 后端）** webhook 全被拒 / 无 file 事件 | `INTERNAL_WEBHOOK_SECRET` 未设或与 `init-minio.sh` 的 `WEBHOOK_AUTH_TOKEN` 不一致 |
| **（MinIO 后端）** Agent 获取 STS 凭据报 `Access Denied` | 确认 CP 用的是 `init-minio.sh` 创建的真实 IAM 用户，而非 MinIO service account；若刚带 `CP_ADMIN_ROTATE=1` 重跑过脚本，须同步 `MINIO_ACCESS_KEY` / `MINIO_SECRET_KEY` 并重启 CP |
| **（MinIO 后端）** `init-minio.sh` 报「already exists, but the supplied CP_ADMIN_SECRET_KEY does not authenticate」 | 这是保护而非故障：传入的 secret 与线上 IAM 用户不符，脚本拒绝改动集群。用 CP 当前的 `MINIO_SECRET_KEY` 重跑；确实要轮换才加 `CP_ADMIN_ROTATE=1`，之后同步 CP 环境变量并重启 |
| Web UI 打开 404 | 用了纯 API 构建（`make build`）而非 `make bundle`；或反代未指向 CP:8080 |
| 深链硬刷新 404 | 反代未回退 SPA；CP 内嵌 SPA 已处理，确认请求确实到达 CP |
| Agent 一直不采集 | 处于 PENDING，未在 Web UI 审批 |
| 下载文件名变成哈希/UUID | 浏览器对跨域 `a.download` 忽略；presign 需带 `response-content-disposition`（已知项） |
| Agent 显示离线但进程在跑 | 心跳/Redis TTL；CP 有 TTL 驱动的离线兜底扫描（CC-6） |
| **（MinIO 后端）** prod compose 里 MinIO 永不 healthy | healthcheck 用镜像内 `mc ready local`；**新版 `minio/minio` 已不再随镜像带 `mc`**（移到 `minio/mc`）。compose 因此钉了内置 mc 的那个版本（**按 digest**，来自我们自持的私有镜像仓——上游已无公共通路，见 D-036）。⚠️ 「升级镜像」现在**不是一个可选项**：没有新版可拉；真要换实现（SeaweedFS，D-037）时，healthcheck 需同步改成 mc-free 探针（如探 `/minio/health/live`） |
| 浏览器/agent 无法下载或上传 | presign/STS 里的**对象存储 host** 不可达：`MINIO_PUBLIC_ENDPOINT` 须为对客户端可达的地址（非内网 `minio:9000` / `seaweed-filer:8333`）。CP 自身走 `MINIO_ENDPOINT`（内网），两者已拆分（D-024）；生产应经 TLS 网关暴露对象存储并把 `MINIO_PUBLIC_ENDPOINT` 指向网关地址 |
| **（SeaweedFS 后端）** CP 启动即报 `STORAGE_EVENT_SOURCE=seaweedfs_filer requires SEAWEEDFS_FILER_INSECURE=true` | 明文 filer gRPC 必须显式 opt-in（fail-closed 设计）。确认部署在内网后设 `SEAWEEDFS_FILER_INSECURE=true`；mTLS 归 B7 |
| **（SeaweedFS 后端）** CP 启动即报缺 `SEAWEEDFS_FILER_GRPC_ADDR` | 该事件源必填 filer gRPC 地址（容器内 `seaweed-filer:18888`，宿主 `127.0.0.1:38889`） |
| **（SeaweedFS 后端）** SeaweedFS 事件不落账 / 索引滞后 | 先看 `/healthz` 与 CP 日志里的订阅错误、`storage_event_marks` 是否有 `gap`；再确认 S3 回读（`HEAD`）用的 `MINIO_*` 端点/凭据与 filer 的 `s3.json` 一致 |
| **（SeaweedFS 后端）** filer healthcheck 红但 `/healthz` 绿 | compose 的第二个探针会对 `POST /?Action=AssumeRole` 期待非 405；405 说明 S3 网关**没加载 STS**（多为 `SW_STS_SIGNING_KEY` 太短/非 base64，或 iam.json 缺 `sts.signingKey`） |
| **（SeaweedFS 后端）** `init-seaweedfs.sh` 自检 `AccessDenied` | CP 身份或 role 与渲染配置不一致：核对 `SW_CP_ACCESS_KEY`/`SW_CP_SECRET_KEY`/`SW_AGENT_ROLE_ARN`（role 的账号段是 12 个零）是否就是 render 时用的那组；改过凭据要重跑 render **并重启 filer** |
| **（SeaweedFS 后端）** 删桶返回 409 | 这是设计行为：桶非空且 `-s3.allowDeleteBucketNotEmpty=false`。按 §6.4 的手工顺序先搬空并核对账本；不要换成递归删除或强删 |
| **（SeaweedFS 后端）** 磁盘只增不减 | 可能有删桶留下的孤儿卷（删桶时 volume/master 不在线）。按 §6.5 用 `collection.list` / `volume.fsck` 核对 |

---

## 相关

- 部署步骤：[`deployment.md`](deployment.md)
- 架构背景：`docs/design/system-design.md §5`（CP）/`§4`（Agent）/`§10`（部署）
- 存储后端：`deploy/seaweedfs/`（声明式配置）、`deploy/scripts/init-seaweedfs.sh`、决策 `DECISIONS.md` D-037
- 隐性契约（枚举/信封/错误码）：`docs/design/contracts.md`
