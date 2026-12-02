# active.md — 当前执行入口

> **「当前项目状态」的唯一权威来源**（最后更新：2026-12-03）。其他文档里的状态/排期文字若与本文件冲突，
> 以本文件为准；技术结论仍以各自文件为准。

---

## 当前里程碑 B：换存储 + schema 定型 → 可试点（2026-10-12 产品拍板）

目标 A（一台 agent + CP + Web UI：采得上、查得到、下得回）已于 2026-09-24 审计达成。
下一个产品目标：**在真实环境试点部署之前完成 SeaweedFS 切换（D-037），并让检索与数据时间的 schema 定型**——
两件事都有时间窗口：第一批生产数据落地后，换存储与改 schema 都要迁移存量（锁表或双写）。

**存储现状**：MinIO 是**过渡默认**（CP `STORAGE_EVENT_SOURCE` 默认 `minio_webhook`，smoke/部署脚本
`FA_STORAGE` 默认 `minio`）；**SeaweedFS CE 是目标后端（D-037），尚未完全迁移**。不要读成「已完全迁移」。

| # | 事项 | 状态 |
|---|------|------|
| **B1** | QG 瘦身版：CP 起 PG 真跑 `-tags=integration`，三层防静默跳过，覆盖率只打印；`master` 必过 `codegen-drift + vet + test` | ✅ PR #126 |
| **B2** | 存储事件源调研（结论回填 D-037 第五条） | ✅ 报告 [`storage-event-source.md`](../reports/storage-event-source.md) |
| **B3** | SeaweedFS spike：CP 内「存储事件源」接口 + MinIO/SeaweedFS 两适配器 + 声明式 IAM | ✅ PR #130–#135；`FA_STORAGE=seaweedfs` smoke 十二环全绿；FI 四场景已进 CI（每日 + 手动，非 PR 门禁） |
| **B4** | 容量基线（只测不改） | ✅ PR #128；报告 [`capacity-baseline.md`](../reports/capacity-baseline.md) |
| **B5** | 检索模型决策 | ⬜ **待决策**：草案 [`tag-search-at-scale.md`](../reports/tag-search-at-scale.md)（2026-10-15 评审修订） |
| **B6** | schema 落地 | ⬜ 依赖 B5，只做草案 §3.7 的「B6 必做」栏 |
| **B7** | 试点就绪清单 | 🔄 剩余项见下 |

**B5 要立的决策**：检索模型 + 数据时间一等列（agent 在 `UploadResult` 上报，proto 只增字段）+ IC-6 分区 +
IC-7 计数契约 + UUIDv7（落地时需同步修订 CLAUDE.md 的「统一 UUID v4」）。
**B6 范围**：`data_time` 列、按数据时间分区的检索表 + `tag_ids`、agent 上报 `data_time`、时间字段个数校验；
系统未发布，可借此执行 backlog「合并迁移文件」（需提前通知重建本地库）。

### B7 剩余项

- **唯一挡试点缺陷：IC-BUG-58**（🟠 P1）——同一路径并发上传无版本序，旧版本可覆盖远端新对象且不收敛；
  试点存在原地更新、内容增加的文件，故判定为挡试点。修复方向见 [`bugs/open.md`](bugs/open.md) 卡片。
- **SeaweedFS 部署与运维文档**：元数据备份、日志清理、停机顺序、删桶流程；smoke 与 CI 切到 SeaweedFS。
- **同桶 key 前缀冲突约定**（用户 2026-10-15 拍板）：运维文档写明「同一桶内一个 key 不得是另一个 key 的
  前缀」（建议模板末段为文件名）；CP 只对**能确定冲突**的规则模板给警告、不拒绝。
- **B7 欠账**：
  ① `render-seaweedfs-configs.sh` 的备份 `cp` 先于 `trap` 设置（失败会泄漏 `.bak` 临时文件）；
  ② lifecycle 规则存而不执行（tmp-uploads 过期、abort-incomplete-multipart 需另配 worker）；
  ③ filer gRPC 生产须 mTLS（dev 明文只允许显式 opt-in）；
  ④ 渲染器要求部署宿主有 python3（stdlib 即可，文档写明前置）；
  ⑤ filer 元数据后端只验证了 leveldb3，postgres2 等的评估（删桶代价、备份、容量）推至此处；
  ⑥ 运维文档写明渲染配置权限模型（目录 0700、文件 0644、父目录可信、渲染 uid 一致、从 0600 升级须重渲染）。
- **IC-BUG-53 的运维规程**：监测 agent 日志 `agent: submit task failed` → 基础设施恢复后重启 agent →
  核对补采；写入 B7 运维文档。

### 缺陷账本（唯一事实来源：[`docs/tasks/bugs/open.md`](bugs/open.md)）

**统计口径**：按该文件二级标题的卡片计数（2026-12-03 机械统计）。

共 **58** 张 = **已关闭 41** / **已撤销 1**（49）/ **未关闭 16**（其中拆半 3：13、32、46）。
未关闭的判定：**挡试点 1（58）** / **不挡试点 13** / **MinIO 专属 2（7、41）** / **待判定 0**。
逐条判定与证据见 `bugs/open.md` 各卡片的「B 重判（2026-10-27）」或「B 判定（2026-11-10）」行。

### 关键决策指针

- **D-037**：对象存储目标改为 SeaweedFS CE；运行时只抽象「存储事件源」；删桶只允许空桶。
- **D-030**：写入准入与索引一致性模型（总设计）；其第一条「不换存储层」**已被 D-037 取代**。
- **D-031**：事件传输 webhook → NATS JetStream；其中「MinIO `notify_nats` 作生产者」部分经 D-037 修订。
- **D-034**：路径模板保留字 `{time}` 改名 `{submit_time}`（`{time}` 仍可用）；三端对齐见
  [`contracts.md`](../design/contracts.md) V-3。
- **D-036**：MinIO 镜像自持并按 digest 钉定；随 D-037 降为过渡方案。

---

## 下一步 / 明确不做

**下一步顺序**：**B5 检索模型决策 → B6 schema 落地 → B7 收尾（IC-BUG-58 + 运维文档）→ 试点**；
B7 的其他欠账可与 B5/B6 并行。**IC-BUG-58 是唯一挡试点的缺陷**；另有 2 条 MinIO 专属缺陷
（IC-BUG-7、41），其余 13 条判定为不挡试点，均不阻塞试点。

**明确不做（当前阶段）**：

- **IC-15（tail 重做）**——已 fail-closed，无消费方。
- **IC-6/7 地基提前**——风险成立但时钟尚未开始走（未发布、无数据累积），待数据开始累积时重估。
- **对账 IC-11…13**——服务于「扛住故障」，当前瓶颈是「还没人用」。
- **WR（Web UI 重做）**——UI 已实登验证可用。
- **覆盖率补到 80%**——差 0.6 个百分点，为凑数写测试正是 CLAUDE.md 禁止的。

---

## 历史

- Phase 0–2 契约/骨架/核心逻辑 ✅；Phase 3 集成联调（T3-x）✅，见
  [`phases/phase-3.md`](phases/phase-3.md)（历史记录）。
- 止血冲刺 G-1…G-5、core-completeness CC-1…CC-10（CC-3 推后）、元数据 6c Phase 1 MT-1…MT-6 均已收官，
  记录在 [`archive/`](archive/)。
- IC track：2026-09-08 审计发现 Agent 数据面从未端到端跑通过；IC-1…IC-5、IC-2a/2b/2c、IC-3、IC-4a、
  IC-SEC-1/2、D-034 已收官。技术内容与分诊历史见 [`consistency-ingest.md`](consistency-ingest.md)，
  **其中原执行顺序已作废，当前排期以本文件为准**。
- A 基线审计已完成（2026-09-24，PR #114/#115/#116）：目标 A 十二环在 dev 实跑全通，报告在
  [`docs/reports/audit-a-baseline/`](../reports/audit-a-baseline/)；章程
  [`audit-a-baseline.md`](audit-a-baseline.md) 保留为历史。
- 里程碑 B 于 2026-10-12 拍板（D-037）；B3 的拆分与已知缺口见 D-037/D-038 与相关 PR。

> **新会话开工前**：先读 `consistency-ingest.md` 的「🟢 止血阶段已收官」与「⚠️ 这本账的可信度边界」两节
> （归纳性表述需回代码核对；行号、计数可直接用）。

---

## 关联入口

- 缺陷账本：[`bugs/open.md`](bugs/open.md) ｜ 已关闭：[`bugs/closed.md`](bugs/closed.md)
- 端到端冒烟：[`deploy/scripts/smoke.sh`](../../deploy/scripts/smoke.sh) ｜ 故障注入：[`test/fault-injection/`](../../test/fault-injection/)
- 未排期工作：[`backlog.md`](backlog.md) ｜ 历史归档：[`archive/`](archive/)
