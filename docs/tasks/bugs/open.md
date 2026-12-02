# bugs/open.md — 未解决 BUG

> 本文件结构化描述所有待修复 Bug，Agent 可直接消费。
> 每个 Bug 包含：根因、精确代码位置、修复方案、验收标准。

---

## 总览

**IC-BUG 系列（数据面写入链路，2026-09-08 审计发现；IC-BUG-16…34 为 2026-09-09 起陆续追加：16/17 来自 IC-1 编码期，18/19 是 IC-1 的 live-e2e 中暴露的，20…25 来自 IC-1 的 code review，26…28 来自 IC-SEC-1 的 code review，29 来自 M-1 类扫描，30…32 来自 M-2 类扫描，33/34 来自同日 PR #95 的评审，其中 22/23 随 IC-1 修复、24/25 随 IC-SEC-1 修复、19 随 IC-2c 修复、**2/8/28/29/33 随 IC-2a 修复**；35 是 IC-2c 期间顺带发现的部署脚本缺陷，**36 是 IC-2a 的 live 验收被挡住时挖出来的、37/38 是 IC-2a 的 live 验收过程中暴露的、39…41 来自 PR #97 的 code review**）** —— 关联决策 [`DECISIONS.md`](../../../DECISIONS.md) D-030、
设计 [`docs/design/consistency-and-ingest.md`](../../design/consistency-and-ingest.md)。

> **计数（2026-09-17，PR #108 合并后 + PR #109 评审改判；2026-09-24 IC-4a 关闭 6/9；**IC-BUG-6 的 (d) 只落了 `active=true` 标记位，无消费方，强制解封归 IC-12 的验收与依赖（PR #110 复审 B4）**）**：共 **56** 条 = **已关闭 37** + **已撤销 1**（IC-BUG-49，前提被实测证伪）+ **未关闭 18**（**2 条挡** 7/40 + **13 条可推** + **3 条拆半** 13、46 与 32）。**2026-10-12：IC-BUG-56 随 D-037 文档 PR 立卡（判可推），来自存储层调研。****口径**：拆半计入「未关闭」（与 `active.md`、`consistency-ingest.md` 一致），因为功能缺口仍在。三张拆半卡片（13/46/32）的总览行均已带 ◐ 标记；分诊与判据以 `consistency-ingest.md` 的分诊表为准。42…45 来自 PR #100 的两轮 review，46…49 来自 IC-3 的六轮 review 与随后的 tail 设计讨论，**50 来自 tail 讨论中撞见的隐藏保留字（已随 PR #106 关闭）**，**51 是 IC-3 review 期间发现、当时按产品要求推后立卡的「三次独立读」**，**52 来自 PR #107 的多轮 review，53 来自 PR #108（IC-BUG-44/43）的 codex 复审**。（⚠️ 本段判定口径已被下一段取代，保留为历史。）

> ### 🔄 计数与判定（2026-10-27 里程碑 B 重判；此后 51/40/57 修复时同步更新，最近一次：IC-BUG-57 随 `chore/b7-small-followups` 关闭）——以本段为准
>
> **共 57 条 = 已关闭 40（2026-11-06：IC-BUG-51 随 PR #140、IC-BUG-40 随 PR #142 修复；2026-11-09：IC-BUG-57 修复，分支 `chore/b7-small-followups`）+ 已撤销 1（IC-BUG-49）+ 未关闭 16**（新增 **IC-BUG-57**，随本次重判立卡，见文末）。
> 判据更换：旧口径「挡 / 可推」（2026-09-11 重判为「挡 / 不挡 A」）已让位于**里程碑 B 判据**——
> **这条缺陷在 SeaweedFS 试点部署里还成立吗？成立的话挡不挡试点？**（依据 D-037、`docs/tasks/active.md`「当前里程碑 B」，
> B7 之后即可试点部署。）重判时原有的 18 条未关缺陷逐条重判，判定只针对仍开着的那一半（拆半卡片 13/46/32 先判 ◐ 再判剩余半边）：
>
> | 判定 | 条数 | 明细 |
> |---|---|---|
> | **挡试点** | **1** | 58（2026-11-10 判定：试点存在原地更新、内容增加的文件——旧版本上传后完成会静默覆盖远端新内容；~~48~~ 2026-11-09 随分支 `fix/b7-ic-bug-48-content-identity` 修复关闭——内核元数据预筛 + 哈希确认；~~51~~ 2026-11-06 随 PR #140 修复；~~40~~ 已随 #142 修复：启动自检拒绝启动） |
> | **不挡试点** | **13** | 13、14、15、32、38、42、45、46（剩余半边，返工 3 经产品拍板改判）、52、53、54、55、56（~~57~~ 2026-11-09 已修复关闭，分支 `chore/b7-small-followups`；重判时为 14，2026-11-09 关闭 57 后余 13） |
> | **MinIO 专属** | **2** | 7、41（不关闭——MinIO 过渡期仍是默认后端；MinIO 适配器退役时随之关闭。7 在 SeaweedFS 上无对应物：事件源按 `/buckets/` 前缀订阅，新桶天然覆盖，PR3b 合并后成立；41 的 SeaweedFS 侧同类问题已另立 57） |
> | **已失效 / 撤销** | **0** | 无（无一条满足「必须给出代码证据」的撤销门槛） |
> | **待产品定** | **0** | 无（46 剩余半边原判待产品定，产品 2026-10-27 拍板试点无持续追加大文件，返工 3 改判不挡试点） |
>
> 一行式口径：**共 58 条 = 已关 41 / 撤销 1 / 未关 16；挡试点 1（58）/ 不挡试点 13 / MinIO 专属 2（7、41）/ 已失效 0 / 待判定 0**（2026-11-10：IC-BUG-58 自 48 拆出立卡，同日判定**挡试点**——用户确认试点存在原地更新、内容增加的文件，旧版本上传后完成会静默覆盖远端新内容；此前 2026-11-09：48 随分支 `fix/b7-ic-bug-48-content-identity` 修复关闭，挡试点清零、已关 41 / 未关 15；再前：本 PR `chore/b7-small-followups` 关 57 → 挡 1；#142 关 40；PR #140 关 51；返工 3：46 剩余半边经产品拍板改判不挡试点——2026-10-27 重判时点为挡 3 / 不挡 14，返工 1 前：挡 0 / 不挡 16，历史保留）。
> 逐条判定、理由与文件:行号证据见各卡片的「**B 重判（2026-10-27）**」行；下方总表的未关行标题后带统一格式的判定标记（机械重算见 `bin/recount.sh`）。
> 机械重算脚本 `bin/recount.sh`（不提交）的输出与本段、`consistency-ingest.md`、`active.md`、`CLAUDE.md`、`TASK_LIST.md` 中的数字一致。
>
> **🔄 2026-11-06 更新：IC-BUG-51 已随分支 `fix/b7-ic-bug-51-single-read-hash` 修复（PR #140），卡片已标 ✅ 并移入「已关闭」计数：已关闭 38 + 未关闭 18，挡试点余 2（40、48）。其余判定不变；2026-10-27 重判时点为 已关 37 / 撤销 1 / 未关 19 / 挡试点 3 / 不挡试点 14（历史）。** **2026-11-06：IC-BUG-40 亦已修（PR #142：CP 启动存储自检，窗口耗尽拒绝运行），已关闭 39 + 未关闭 17、挡试点余 1（48）** **2026-11-09：IC-BUG-57 亦已修（分支 `chore/b7-small-followups`：`assume_role` 的 `curl --user` 改 `--config` 私有 0600 文件，密钥不再进任何 argv），已关闭 40 + 未关闭 16、挡试点余 1（48）** **2026-11-09：IC-BUG-48 亦已修（分支 `fix/b7-ic-bug-48-content-identity`：内核元数据预筛 + 哈希确认，挡试点最后一条），已关闭 41 + 未关闭 15、挡试点 0——B7 试点前必修项清零** **2026-11-10：IC-BUG-58 自 48 拆出立卡（codex r3 阻断 3，同路径并发上传无版本序），共 58 条 = 已关 41 / 撤销 1 / 未关 16，挡试点 0 / 不挡试点 13 / MinIO 专属 2 / 待判定 1（58）** **2026-11-10（二）：58 判定**挡试点**（用户确认试点存在原地更新、内容增加的文件）——挡试点 1（58）/ 不挡试点 13 / MinIO 专属 2 / 待判定 0**

> ⚠️ **IC-BUG-1…IC-BUG-4 合起来意味着：Agent 数据面从未端到端跑通过。** 单元测试全部 mock 掉了 STS 与 gRPC，
> 因此这些缺陷长期不可见。当前 `file_entries` 的唯一写入者是 MinIO webhook（`/internal/minio-event`），
> 与 `system-design.md` §4.5 描述的主路径完全相反。

### 缺陷模式（2026-09-10 归纳）

41 条里**有 30 条归得进三类成因**（M-1/M-2/M-3）。**⚠️ 这段归纳的时点是 2026-09-10、样本是当时的 41 条**——此后新增的 42…52 尚未归类，M-3 也仍未扫；**下一轮归纳需连同新增 10 条一起重做**，并正式收编「参数收了不用」（已有 IC-BUG-5/11/38 三个实例——⚠️ **IC-BUG-52 曾被误归入此类，经 PR #107 三轮 review 读码证伪，不要再把它算作第 4 例**）。M-1 与 M-2 的类扫描均已完成（结论见下方两小节），
M-3 待扫。**剩下 11 条不属于任何一类**——IC-BUG-39/40 是**「配置/契约在两处各写一份，没有任何机制让它们对齐」**
（脚本硬编码的 session policy vs `storage/policy.go`；CP 的 MinIO 凭据配置 vs MinIO 里的实际账号），
这一类值得盯，因为它的症状永远出现在离根因很远的地方；IC-BUG-33/34 是「持久化状态缺少终态处理」；IC-BUG-5/11/**38** 是
**「参数收了不用」——这一类 2026-09-11 起有了第三个实例（`log.output`/`max_size_mb`/`max_backups` 三个字段
解析了、校验了、写进文档了，就是没人读），够立类了，下一轮归纳应正式收编**；IC-BUG-35/36 是部署脚本与 MinIO
约束不符（两条同源，且都属于「脚本从未在干净环境跑过」）；IC-BUG-37 是「同一功能的两条实现路径行为不一致」，
暂无第二个实例。
**逐条等评审撞见是最贵的发现方式**——两次扫描各自挖出了评审没撞见的实例，
且都直接改变了下一刀的边界，这正是「先扫完再发刀」的收益：

| # | 模式 | 已知实例 | 未扫描的面 |
|---|---|---|---|
| **M-1** | **客户端指定资源 ID，无人校验归属**——「这个资源是它的吗」这个问题反复没被问 | IC-BUG-24（dry-run，已修）、IC-BUG-26（`DeleteCollectionRule`）、IC-BUG-27（目录列举）、IC-BUG-29（`UploadResult.rule_id`）；IC-1 修掉的 `rule_id` 越权同源 | ✅ **2026-09-10 已完成类扫描**，见下方「M-1 扫描结论」。REST 与 gRPC 两侧均已过一遍，无其余实例 |
| **M-2** | **协作式机制被当成强制手段**——发个命令就认为对方会照做 | IC-BUG-25（吊销靠 agent 自觉删 token）、**IC-BUG-30**（cancel 无补偿通道）、**IC-BUG-31**（`SendCh` 满即静默丢弃）、**IC-BUG-32**（Revoke 的 Send/Disconnect 竞态）；IC-SEC-1 评审中的 MF-2 / MF-4（以为 cancel 能中断 `Recv`、以为等 `sendErr` 会返回） | ✅ **2026-09-10 已完成类扫描**，见下方「M-2 扫描结论」。`registry.Send` 的 8 个调用点已逐个过完 |
| **M-3** | **鉴权检查不在使用点**——签发时验过，使用时不验 | IC-BUG-22（`PollApproval` 不验指纹）、IC-BUG-23（吊销后 token 仍可用） | 长生命周期凭据的每个消费点；STS 会话本身仍是 ≤1h 不可撤销（已接受） |

> **「新缺陷」与「老缺陷」不是有用的分类。** IC-BUG-22/23 在代码里存在数月，但 IC-1 之前
> agent token 拿到也没用（STS 链路不通），是 IC-1 让它们从死代码里的瑕疵变成「零凭据换
> 整桶写权限」。正确的问法是：**这次改动让原本无害的东西变得可利用了吗**。
> 这也是 `.claude/agents/code-reviewer.md` 要求「越过 diff 边界看」的由来。

#### M-1 扫描结论（2026-09-10）

方法：比对 `db/queries/*.sql` 里同表查询的 `WHERE` 收窄差异（仓库自己暴露了意图——
兄弟查询带 `org_id`/`agent_id` 而某一条只按主键），再逐个回溯调用方是否用了客户端提供的 ID；
gRPC 侧逐个检查 `handleAgentMessage` 的四个分支。

**结论：M-1 在 REST 层只有 1 个实例，比预期少得多；但 gRPC 侧挖出一个新的。**

| 检查面 | 结果 |
|---|---|
| 嵌套路由 `/agents/:id/rules/:rid` | ✅ **已随 PR #109 修复**（扫描当时：`DELETE` 未校验父子关系，**IC-BUG-26**）。现 `DELETE` 谓词带 URL agent + org，0 行→404；同刀还补掉了「只改状态」那条旁路（扫描当时误以为同路由 `PUT` 整体安全——完整更新确实带 `AND agent_id AND org_id`，但 status-only 分支当时未作用域化）|
| 嵌套路由 `/tag-keys/:key/values/:vid` | ✅ 安全，`DeleteTagValue` 带 `AND tag_key_id = $2` |
| gRPC `DryRunResult` | ✅ 已修（IC-SEC-1，收件人绑在 store 上） |
| gRPC `DirectoryListing` | ✅ **已随 PR #109 修复**（扫描当时：拿到 agentID 只打日志，**IC-BUG-27**）。现 `Deliver` 校验收件人，不匹配即丢弃并告警 |
| gRPC `UploadResult` | ✅ **已随 IC-2a / PR #98 修复**（扫描当时新发现，**IC-BUG-29**：`rule_id` 无归属校验）|
| gRPC `Heartbeat` | ✅ 不含资源 ID |

**一个不是缺陷、但该记的架构事实**：单条按 ID 的 `Get`/`Update`/`Delete` **普遍不带 `org_id`**
（`GetEventRuleByID`、`UpdateFileType`、`GetFileTypeByID`、`DeleteBucket`、`DeleteUser` …），
而 `List*` 一律带。所以这不是「DELETE 漏了」，是**单条访问统一不做 org 隔离**。
第一版单组织 + 管理员鉴权下不可利用（`org_id` 本就是预留字段，见 `DECISIONS.md` 多租户条），
但多租户落地时会全线失效。**这是一条架构待办，不是缺陷**——建议在多租户开工前做一次统一收窄，
而不是逐条登记成 bug。

#### M-2 扫描结论（2026-09-10）

方法：以 `registry.Send` 的 8 个调用点为入口（`grep -rn "registry.Send" controlplane/`），对每条
「CP 下发命令」问两个问题——**命令丢了有没有补偿通道**、**命令到了对方会不会照做**；
再逐个回溯 agent 侧是否真有对应的状态变更。

**结论：M-2 有 3 个新实例，其中 2 个直接改变 IC-2a 的边界。**

| 检查面 | 结果 |
|---|---|
| `PushRule`（`DispatchRule`，规则新建/启用） | ✅ **有补偿**——离线时跳过，重连由 `SyncRulesOnConnect` 补推 |
| `CancelRule`（`DispatchRuleCancel`，停用/删除） | ✅ **已随 IC-2b / PR #103 修复（改快照形态）**（扫描当时：**IC-BUG-30** 无补偿通道——离线即放弃，而 `SyncRulesOnConnect` 只推 active 规则，从不推 cancel）|
| `SyncRulesOnConnect` / `pushCredentials` 的投递容量 | ✅ **已随 IC-2a / PR #98（ack 半边）+ IC-2b / PR #103（结构半边）修复，两半齐全**（扫描当时：**IC-BUG-31** 静默丢弃——`SendCh` cap 32，且这两处都在发送 goroutine 启动**之前**入队）|
| `Revoke` 的 `Send` → `Disconnect` | ◐ **拆半：空闲路径已随 IC-SEC-2 / PR #109 关闭，积压下送达保证未排期**（扫描当时：**IC-BUG-32** 竞态，原埋在 IC-BUG-25 的「备注（本刀未处理）」里，本次升格为独立卡片）|
| `TestRule`（dry-run `PushRule`） | ✅ 请求-响应型：30s 超时 + store 记收件人（`dryrun/store.go:40` `Register(reqID, agentID)`），`Send` 失败立即 409 |
| `ListDirectory` | ✅ **M-1 的洞已随 PR #109 补上**（M-2 视角当时即安全：30s 超时 + `Send` 失败立即 409，不存在「以为送到了」）。扫描当时 `dirstore/store.go` 是 `Register(requestID)` 不记收件人，即 IC-BUG-27；现为 `Register(reqID, agentID)` + `Deliver` 比对收件人。⚠️ 初版曾把这格写成「store 记收件人」，被评审证伪——**那是当时的错误，不是现在的状态** |
| `Ping` | ⚠️ **幻影检查面**：8 个 `Send` 调用点里根本没有 Ping。`proto/v1/agent.proto:118,128` 声明了 `PingCommand`，但 **CP 无任何 `ServerMessage_Ping` 构造点**，agent 侧的 `case *agentv1.ServerMessage_Ping` 是死分支。两侧皆死，不构成 M-2 检查面 |
| agent 侧 `rules` 表 | ⚠️ **不是 M-2，但该记**：有 `UpsertRule`（`queue.go:419`）与 `GetRule`（`:436`），但 `GetRule` **只有测试调用**（`queue_test.go:230/245/252`），生产代码无人读——**一张只写不读的死表**。它同时决定了 IC-BUG-30 的爆炸半径止于 agent 进程重启（规则只从 `SyncRulesOnConnect` 来） |

**两条改变 IC-2a 边界的结论**——这正是「先扫完再发刀」的收益，与 M-1 挖出 IC-BUG-29 同理：

1. **IC-BUG-30 让 IC-BUG-29 的「规则不存在」分支变得无界。** `HandleUploadResult` 面对的不是
   「属于我 / 属于别人」两种情况，而是三种：**规则不存在 / 规则属于别的 agent / 规则合法**。
   ⚠️ **归因要点**：这一支**不是 IC-BUG-30 造成的**——它的根在「队列与规则生命周期解耦」这个
   结构事实上（`stopRule` 不碰 `upload_tasks`、`DequeuePending` 无 rule 过滤），因此**即使
   IC-2b 修好 IC-BUG-30，这一支依然存在**。IC-BUG-30 的贡献是把它从「一次排空」放大成
   「持续产生、直到进程重启」。**六条**路径与定案见 IC-BUG-29 卡片。
2. **IC-BUG-31 决定 ack 的可靠性模型。** IC-2a 新增的 `Acknowledgement` 走的是同一个
   best-effort `registry.Send`——丢一个 ack 就有一个任务永久停在 `reported`、outbox 永不清空。
   **修法不是把 `Send` 改成可靠投递**，那恰恰是 M-2 的错误方向；而是让 agent 侧带**重报超时**：
   `reported` 超时回退重发，幂等由 `task_id` + `(bucket_id, storage_path)` + `observed_at` 保证。
   **这一条当前不在 IC-2 的 ③ 里，必须补进 IC-2a。**

---

| ID | 标题 | 严重程度 | 涉及模块 |
|----|------|---------|---------|
| IC-BUG-1 | Agent 永远拿不到 STS 凭据，所有上传直接失败  ✅ 随 IC-1 修复 | 🔴 P0 | controlplane + agent |
| IC-BUG-2 | Agent 从不上报 `UploadResult`，索引主路径是死代码 ✅ 随 IC-2a 修复 | 🔴 P0 | agent |
| IC-BUG-3 | STS session policy 前缀与实际对象键不匹配  ✅ 随 IC-1 修复 | 🔴 P0 | controlplane |
| IC-BUG-4 | STS session policy 缺 multipart 权限、多授 DeleteObject  ✅ 随 IC-1 修复 | 🔴 P0 | controlplane |
| IC-BUG-5 | 断点续传状态从未落盘，重试永远从头重传 + 孤儿分片累积 ✅ 随 IC-3 修复 | 🟠 P1 | agent |
| IC-BUG-6 | minio-event 索引失败仍返回 200，MinIO 丢弃事件 ✅ 随 IC-4a 修复 | 🟠 P1 | controlplane |
| IC-BUG-7 | 通过 API 新建的 bucket 不注册事件通知，文件永不入索引 〔B:MinIO 专属〕 | 🟠 P1 | controlplane + deploy |
| IC-BUG-8 | `UpsertFileEntry` 无排序键，webhook 会把 agent 富字段覆盖为 NULL ✅ 随 IC-2a 修复 | 🟠 P1 | controlplane |
| IC-BUG-9 | webhook `queue_dir` 位于 `/tmp`，MinIO 重启即丢未投递事件 ✅ 随 IC-4a 修复 | 🟠 P1 | deploy |
| IC-BUG-10 | `IsProcessed` 忽略 mtime/size，文件修改后永不重传 ✅ 随 IC-5 修复 | 🟡 P2 | agent |
| IC-BUG-11 | tail 模式 `file_offset` / `append_mode` 是死参数 ✅ 随 IC-5 修复 | 🟡 P2 | agent |
| IC-BUG-12 | 上传无超时；重试耗尽后不通知 Control Plane ✅ 两半均已修复（上报半边随 IC-2a，超时半边随 IC-5）| 🟡 P2 | agent |
| IC-BUG-13 | `content_type` 两条索引路径都不赋值，且会被 upsert 清空 ◐ **拆半**：防清空半边 ✅ 随 IC-2a 已关，填值半边仍开 〔B:不挡试点〕 | 🟡 P2 | controlplane |
| IC-BUG-14 | Dashboard `COUNT(*)` / `SUM` 全表扫描（规模隐患） 〔B:不挡试点〕 | 🟡 P2 | controlplane |
| IC-BUG-15 | 预签名下载 URL TTL 硬编码 15 分钟，大文件不够用 〔B:不挡试点〕 | 🟡 P2 | controlplane |
| IC-BUG-16 | 模板前导 `/` 使 MT-3 的 path_var 打标对多数规则静默失效  ✅ 随 IC-1 修复 | 🟠 P1 | agent + controlplane |
| IC-BUG-17 | 缓存 token 重启后 `AgentID`/`AgentName` 恒为空，`dest_path_template` 整体失效  ✅ 随 IC-1 修复 | 🔴 P0 | agent |
| IC-BUG-18 | Agent 只能以 TLS 拨号，而 CP gRPC 是明文，本地永远连不上  ✅ 随 IC-1 修复 | 🔴 P0 | agent |
| IC-BUG-19 | minio-event 索引 URL 编码后的对象键（`%2F`），与真实键不符 ✅ 随 IC-2c 修复 | 🟠 P1 | controlplane |
| IC-BUG-20 | bucket 集合变化后凭据不补发，新规则最长约 50 分钟持续 403 ✅ 随 IC-2b 修复 | 🟠 P1 | controlplane + agent |
| IC-BUG-21 | 模板解析失败时猜一个对象键写进去，污染对账分片 ✅ 随 IC-2b 修复 | 🟡 P2 | agent |
| IC-BUG-22 | `PollApproval` 不校验 fingerprint，凭 agent UUID 即可换取 30 天 token  ✅ 随 IC-1 修复 | 🔴 P0 | controlplane |
| IC-BUG-23 | 吊销不生效：被吊销 agent 的 token 仍可用，且重连会把状态刷回 online  ✅ 随 IC-1 修复 | 🔴 P0 | controlplane |
| IC-BUG-24 | `handleDryRunResult` 无归属校验，可对他人 rule 投递伪造试运行结果  ✅ 随 IC-SEC-1 修复 | 🟡 P2 | controlplane |
| IC-BUG-25 | 吊销切不断已建立的流：被吊销 agent 仍可心跳/上报，UI 显示在线且踢不掉  ✅ 随 IC-SEC-1 修复 | 🟠 P1 | controlplane |
| IC-BUG-26 | `DeleteCollectionRule` 无归属约束，可删掉别的 agent 的规则 ✅ 随 IC-SEC-2 修复（PR #109；同刀补掉 `UpdateCollectionRuleStatus` 的同类旁路）| 🟠 P1 | controlplane |
| IC-BUG-27 | `handleDirectoryListing` 拿到 agentID 却只用于打日志，不校验归属 ✅ 随 IC-SEC-2 修复（PR #109）| 🟡 P2 | controlplane |
| IC-BUG-28 | `registry.Register` 覆盖 map，重连时陈旧流的 defer 会关掉新连接的 SendCh ✅ 随 IC-2a 修复 | 🟠 P1 | controlplane |
| IC-BUG-29 | `UploadResult.rule_id` 无归属校验，agent 可把上传记到别人的规则上并借其元数据打标 ✅ 随 IC-2a 修复 | 🟠 P1 | controlplane |
| IC-BUG-30 | 规则 cancel 无补偿通道：断连期间删除的规则，agent 重连后继续采集上传 ✅ 随 IC-2b 修复（快照形态）| 🟠 P1 | controlplane + agent |
| IC-BUG-31 | `registry.Send` 队列满即静默丢弃，且 Connect 在消费者启动前入队 ✅ 两半均已修复（ack 半边随 IC-2a，结构半边随 IC-2b）| 🟠 P1 | controlplane |
| IC-BUG-32 | `Revoke` 的 `Send` 与 `Disconnect` 存在竞态窗口，命令可能在切流前被丢弃 ◐ **拆半**：有界等待 + teardown 二态 ✅ 随 IC-SEC-2（空闲路径送达确定性成立）；积压下送达保证未关（服务端无 flush 等待 API，关闭路径=应用层 ACK，未排期） 〔B:不挡试点〕 | 🟡 P2 | controlplane |
| IC-BUG-33 | 失败的上报仍写 `file_entries` 行，制造「DB 有、对象无」的反向幽灵 ✅ 随 IC-2a 修复 | 🟠 P1 | controlplane |
| IC-BUG-34 | agent 重启后 `running` 态任务无复位，永久孤儿：不重传也不上报 ✅ 随 IC-5 修复 | 🟠 P1 | agent |
| IC-BUG-35 | `init-minio.sh` 默认 CP 服务账号 access key 超出 MinIO 20 字符上限，脚本第 4 步必失败 ✅ 已修（PR #97） | 🟠 P1 | deploy |
| IC-BUG-36 | CP 凭据被 `init-minio.sh` 建成 **service account**，而 MinIO 的 service account 不能调 AssumeRole → 全新环境 STS 必然 `Access Denied` ✅ 已修（PR #97） | 🔴 P0 | deploy |
| IC-BUG-37 | watcher 的 fsnotify 分支没有初始扫描，规则指向的**既有文件永不被采集**；而 polling 回退分支却会扫——同一条规则的行为取决于 fsnotify 是否可用 ✅ 随 IC-5 修复 | 🟠 P1 | agent |
| IC-BUG-38 | agent 的 `log.output` / `log.max_size_mb` / `log.max_backups` 解析了、校验了、写进文档了，就是没人读——日志只落 stdout，无文件、无轮转 〔B:不挡试点〕 | 🟡 P2 | agent |
| IC-BUG-39 | `init-minio.sh` 硬编码的 STS session policy 与 `storage/policy.go` 的 Action 列表**无任何联动**，改一边不改另一边会在交集处被静默削权 ✅ 随 IC-3 修复（新增 `policy_script_test.go` 交叉校验）| 🟡 P2 | deploy + controlplane |
| IC-BUG-40 | CP 启动**不校验 MinIO 凭据**（只 `miniogo.New`，不发请求），凭据错了照常起，故障延后到 agent 连接时才在别的进程里冒出来 ✅ 已修（#142：启动自检拒绝启动）| 🟠 P1 | controlplane |
| IC-BUG-41 | `init-minio.sh` 把 secret 放进命令行 argv（`mc admin user add` / `mc alias set` / `curl --user`），执行期间同机任意用户 `ps -ef` 可见 〔B:MinIO 专属〕 | 🟡 P2 | deploy |
| IC-BUG-42 | `EnqueueIfNoActive` 不拦 `failed`：任务在退避重试期间被重新提交会产生两个任务、两次真实 PUT 〔B:不挡试点〕 | 🟡 P2 | agent |
| IC-BUG-43 | close_wait 初始扫描跳过「仍在写」的文件，但 fsnotify 分支只扫一次、也没有后续事件兜底——写完即停的文件会被永久跳过 ✅ 随 IC-BUG-44 同刀修复（PR #108：一次性 debounce recheck）| 🟡 P2 | agent |
| IC-BUG-44 | 阻塞发送期间内核 watch 队列可能溢出——两个生产平台都会把溢出报上 `fw.Errors`（Linux `IN_Q_OVERFLOW` / Windows `ErrEventOverflow`），但代码只打一条 Warn 就扔了，缺一次安全网重扫闭环 ✅ 已修（PR #108：溢出触发安全网重扫）| 🟠 P1 | agent |
| IC-BUG-45 | tail 偏移在**事件发出时**推进而非**上传确认后**，一次彻底失败的 tail 上传会静默丢掉一段字节区间且无任何信号 〔B:不挡试点〕 | 🟡 P2 | agent |
| IC-BUG-46 | **`append_mode=tail` 静默丢数据**：`singlePartUpload` 在 `offset>0` 时把**只含增量**的内容 `PutObject` 到同一键，对象被整体替换，此前已采集的内容从对象中消失 ◐ **拆半**：挡掉半边 ✅ 随 IC-3（CP 422 + agent 闸门 + UI 禁用）；**正确实现归 IC-15** 〔B:不挡试点〕 | 🔴 P0 | agent |
| IC-BUG-47 | 实时 fsnotify 事件路径仍用非阻塞 `emit`（满即丢弃），大量小文件并发写入时被丢弃的文件**永不被采集**——IC-5 的 F1 只修了初始扫描那一半 ✅ 随 IC-3 修复（4 处实时发送点全改 `emitBlocking`） | 🟠 P1 | agent |
| IC-BUG-48 | 内容身份靠 `mtime+size` **推断**而非 ETag **验证**：同秒同尺寸改写、以及保留 mtime 的原地重建，都会被判为「已采集」而永不重采 ✅ 已修（分支 `fix/b7-ic-bug-48-content-identity`：内核元数据预筛 + 哈希确认，见卡片「修复记录」）〔B:挡试点 → 2026-11-09 修复，挡试点清零〕 | 🟡 P2 | agent |
| IC-BUG-49 | ~~`dest_path_template` 带不带 `{time}` 隐式决定「追加后产生新版本对象 vs 覆盖同一对象」，产品语义从未定义~~ **❌ 已撤销（2026-09-13，前提被实测证伪）**，其中成立的产品问题拆出为 [backlog](../backlog.md)「同一文件重复采集的覆盖语义」条目 | 🟡 P2 | 产品 + agent |
| IC-BUG-50 | `time` 是**未声明的保留字**（三端契约只有 agent 知道）、**优先级与同体系系统变量相反**（无条件覆盖解析结果）、且**名字误导**（实为「文件被提交上传的时刻」）✅ 随 D-034 修复（PR #106：改名 `{submit_time}` + 解析结果优先 + 旧名 deprecated 兼容） | 🟡 P2 | agent + controlplane + webui |
| IC-BUG-51 | 上报的 `sha256` / `size_bytes` / 实际上传字节**来自三次独立的文件读**，三者可以描述文件的不同版本；且 `PutObject` 返回的 ETag 虽已拿到却无人用来复核 ✅ 已修（分支 `fix/b7-ic-bug-51-single-read-hash`，PR #140：哈希/计数/上传共用同一次读 + 分片 ETag 验证） | 🟠 P1 | agent |
| IC-BUG-52 | `dry_run_limit` 的**有效上限恒为 10**：CP 只在响应端按它裁剪（1–10 生效），**从不下发给 agent**，而 agent 硬编码上限 10——请求 11–50 被静默压成 10，且无截断标记 〔B:不挡试点〕 | 🟡 P2 | controlplane + agent + proto |
| IC-BUG-53 | watcher 的 `seen` 语义是「**已交付**」而非「**已持久入队**」：下游 `submitFile` 提交/判重失败**只 Warn 不重试**，文件此后不再变化时**永不被采集**（初扫路径自 PR #100 F1 起即受影响，实时路径因 IC-BUG-44/43 的 P1 裁决而**保留重试机会**） 〔B:不挡试点〕 | 🟡 P2 | agent |
| IC-BUG-54 | **已关闭条目内部仍用无限定的现在时描述旧实现**——卡片正文、任务行「内容」列、设计/入口文档里大量「当前 / 从不 / 仍 / 尚未 / 未排期」写的是发现时的状态，却读起来像现状，与同文件的已关闭标记直接冲突 〔B:不挡试点〕 | 🟡 P2 | docs |
| IC-BUG-55 | **失败上报把 `upload_logs.bytes_transferred` 记成整文件大小**——失败时 `result==nil`，`SizeBytes` 保留入队值，日志行照写，于是一字节未传的失败在 Web UI 上显示为「已传输 <整个文件> / <整个文件>」，**把 D-027「展示部分进度」的意图完全反转** 〔B:不挡试点〕 | 🟠 P1 | agent + CP |
| IC-BUG-56 | **过期凭据返回 `InvalidAccessKeyId`，agent 的「刷新后立即重试」只认 `AccessDenied`**——不会卡住（后台每分钟检查一次，唤醒后约 1 分钟内恢复），但期间开始的上传各失败一次、推迟一个退避档并白耗一次重试 〔B:不挡试点〕 | 🟡 P2 | agent |
| IC-BUG-57 | （立卡时）`init-seaweedfs.sh` 把 secret 放进命令行 argv（`mc alias set` ×2 / `curl --user`），同机任意用户 `ps -ef` 可见〔B:不挡试点〕；**B7（#138）后 `mc alias set` 两处已随 S3 客户端换成 AWS CLI 而消除（凭据走私有 config 文件，不再进 argv）** ✅ 已修（#143：残留的 `curl --user` 改 `--config` 私有 0600 文件，密钥不再进任何 argv；2026-11-09，分支 `chore/b7-small-followups`，见详情卡「修复记录」） | 🟡 P2 | deploy |
| IC-BUG-58 | 同路径并发上传无版本序：旧版本可覆盖远端新对象且无后续事件不收敛（2026-11-10 自 IC-BUG-48 拆出；master 上不同 mtime 版本即可触发，IC-BUG-42 子情形） 〔B:挡试点〕 | 🟠 P1 | agent + queue + watcher |

---

## IC-BUG-1 — Agent 永远拿不到 STS 凭据，所有上传直接失败 🔴 P0 ✅ 已修（IC-1，PR #93）

| 字段 | 内容 |
|------|------|
| **根因** | 双重断链。(1) **CP 从不推送凭据**：全 controlplane 仅 7 处构造 `agentv1.ServerMessage`（PushRule×3 / CancelRule / Revoke / ListDirectory×2），**没有一处是 `ServerMessage_Credentials`**，与 `system-design.md` §6.6「STS AssumeRole … Agent 连接时」不符。(2) **刷新 RPC 从不发起、发起也会被拒**：Agent 后台 goroutine 的前置判断是 `if sts == nil \|\| 剩余 > 10min { continue }`，而 `sts` 恒为 nil，故 RPC 永不触发；即便触发，Agent 只发送 `AgentId`，而 CP 强制要求 `rule_id` 并对空串做 `uuid.Parse` → `InvalidArgument` |
| **精确位置** | `controlplane/internal/agent/dispatch.go:88,106,142`、`controlplane/internal/api/handler/agents.go:395,460,483,591`（7 处构造点，无 Credentials）；`agent/cmd/agent/main.go:329-331`（nil 短路）、`:223`（唯一接收点）；`agent/internal/grpcclient/client.go:153-155`（只传 AgentId）；`controlplane/internal/grpcserver/handler.go:134-140`（要求 rule_id） |
| **后果** | `currentUploaderCfg` 恒为 nil → `uploadFn` 直接返回 `"agent: no upload credentials available yet"`（`main.go:135-137`）→ **任何文件都不会被上传**。这是 IC-BUG-2 之外、`file_entries` 只由 webhook 写入的第二个根因 |
| **修复** | (1) CP 在 `Connect` 建流成功后（与 `SyncRulesOnConnect` 同一时机）推送一次 `ServerMessage_Credentials`；(2) 对齐 `RefreshCredentialsRequest` 契约——要么 Agent 补传 `rule_id`，要么 CP 允许省略 `rule_id` 并按 Agent 已下发规则的 bucket 集合签发（推荐后者，见 IC-BUG-3）；(3) Agent 首次连接后主动请求一次，不再依赖 `sts != nil` 前置 |
| **验收** | 真实 dev 环境（`deploy/docker-compose.dev.yml`）起 CP + agent，落一个文件到规则的 `base_path`，MinIO 中出现对象且 `file_entries` 有对应行。**不接受仅单测通过** |

## IC-BUG-2 — Agent 从不上报 `UploadResult`，索引主路径是死代码 🔴 P0 ✅ 已修（IC-2a）

| 字段 | 内容 |
|------|------|
| **根因** | `uploadFn` 丢弃 `UploadFile` 的返回值；`UploadFunc` 的签名 `func(ctx, *queue.UploadTask) error` 本身就没有回传结果的通道；全 `agent/` 无一处构造 `AgentMessage_UploadResult` |
| **精确位置** | `agent/cmd/agent/main.go:142`（`_, err = u.UploadFile(...)`）、`agent/internal/executor/executor.go:20`（UploadFunc 签名） |
| **后果** | CP 侧 `grpcserver/handler.go:247` 与 `indexer.HandleUploadResult`（`indexer.go:147`）是死代码，仅测试可达。连锁：`file_entries` 的 `agent_id` / `rule_id` / `sha256` / `original_path` / `file_mtime` **恒为 NULL**；`upload_logs` 恒空；`events.file.uploaded` **从未发布**，所有 `file_uploaded` 事件规则是死配置；D-025 规则声明的 `static_tags` / `path_tag_map` 在真实链路上不触发（只能靠 retag worker 事后补） |
| **修复** | `UploadFunc` 改为返回 `(*uploader.UploadResult, error)`；executor 成功后经回调上报；配合 D-030 的 outbox 语义（见 IC-BUG-12 与设计文档 §4 止血阶段） |
| **验收** | 上传一个文件后，`file_entries` 的 `agent_id`/`rule_id`/`sha256` 非空，`upload_logs` 有对应行，NATS 上能收到 `events.file.uploaded` |
| **✅ 已修（IC-2a ①②③，2026-09-11）** | `UploadFunc` 签名改为 `(*uploader.UploadResult, error)`，executor 成功后经回调上报；proto 的 `UploadResult` 增 `task_id`（只增字段）；CP 处理完回发 `Acknowledgement`（消息本就存在，只是从来没人发），agent 队列增 `reported` 态、**收到 ack 才置 `completed`**。**live 实证（dev，真 gRPC/STS/MinIO/PG/NATS）**：落一个文件后 `file_entries` 的 `agent_id`/`rule_id`/`sha256` 非空、`upload_logs` 有行、NATS 收到 `events.file.uploaded`；协调者独立复跑一遍同样全绿（36.19s）

## IC-BUG-3 — STS session policy 前缀与实际对象键不匹配 🔴 P0 ✅ 已修（IC-1，PR #93）

| 字段 | 内容 |
|------|------|
| **根因** | CP 签发的 policy 资源固定为 `arn:aws:s3:::{bucket}/agents/{agent_id}/*`，而实际 `storage_path` **完全由规则的 `dest_path_template` 决定**，没有任何机制保证它落在该前缀下（测试夹具里就是 `/{year}/{filename}`、`out/{filename}`） |
| **精确位置** | `controlplane/internal/grpcserver/handler.go:153`；`agent/cmd/agent/main.go:509`（`buildStoragePath`，纯模板展开） |
| **文档冲突** | `system-design.md` §6.2 约定对象键为 `/{prefix}/{yyyy}/{mm}/{dd}/{filename}`，§6.3 的 policy 示例是 `data-sensor/var/2025/*`——**代码自造了一个文档里不存在的 `agents/{id}/` 前缀** |
| **后果** | 即使修好 IC-BUG-1，上传仍会 403 |
| **修复** | **已定（D-030 第八条，2026-09-09）**：policy 资源改为整桶 `arn:aws:s3:::{bucket}/*`，`dest_path_template` 不受任何约束。此前考虑的两个方案（强制模板前缀 / 按静态前缀动态生成）均已否决，理由见 D-030 备选方案 |
| **验收** | 用签发的 STS 凭据直接 `PutObject` 到规则实际生成的 `storage_path`，返回 200（任意模板形状均成立，包括以 `/` 开头与首段为 `{filename}` 的） |

## IC-BUG-4 — STS session policy 缺 multipart 权限、多授 DeleteObject 🔴 P0 ✅ 已修（IC-1，PR #93）

| 字段 | 内容 |
|------|------|
| **根因** | 两个同源问题：① Action 列表为 `PutObject / GetObject / DeleteObject / ListBucket`，缺 `s3:AbortMultipartUpload` 与 `s3:ListMultipartUploadParts`；② **Action 层级与 Resource ARN 层级不匹配**——所有 Resource 都构造成对象级 ARN（`arn:aws:s3:::{bucket}/{prefix}/*`），却把桶级 action `s3:ListBucket` 塞进同一个 statement，该条授权从来就是空转的 |
| **精确位置** | `controlplane/internal/storage/policy.go:30-39`（Resource 全为对象级 ARN）、`:51-55`（Action 列表） |
| **文档冲突** | `system-design.md` §6.3 的 policy 明确要求包含 multipart 两个 Action，且**不包含** `s3:DeleteObject` |
| **后果** | >64MB 文件走 multipart：`verifyRemoteParts` 的 ListParts 会 403（续传路径不可用，与 IC-BUG-5 叠加）；失败后无法 Abort，孤儿分片无法清理。IC-BUG-5 验收要用的 `mc ls --incomplete` 需要 `s3:ListBucketMultipartUploads`，同为桶级 action，当前既没列出、列出了也会因 ARN 层级不匹配而空转。另外多授的 `DeleteObject` 让被入侵的 Agent 可删除已归档数据，与最小权限原则不符 |
| **修复** | 拆成两个 statement（前缀部分随 D-030 第八条改为整桶）：**桶级** `s3:ListBucketMultipartUploads` → `arn:aws:s3:::{bucket}`（不带 `/*`）；**对象级** `s3:PutObject` / `s3:AbortMultipartUpload` / `s3:ListMultipartUploadParts` → `arn:aws:s3:::{bucket}/*`。**移除 `DeleteObject`、`GetObject`、`ListBucket`**——agent 全仓库从不调用 `GetObject` / `StatObject` / `ListObjects`（已 grep 确认），产品批准的是「写整桶」，读与列举不在其内，按最小权限一并砍掉 |
| **验收** | 上传一个 >64MB 文件成功；中断后重试能走续传；`mc ls --incomplete` 可执行（不 403）且无残留；用签发的 STS 做 `GetObject` 与 `ListObjects` 均须 403（确认未超授） |

## IC-BUG-5 — 断点续传状态从未落盘，重试永远从头重传 🟠 P1 ✅ 已修（IC-3，PR #105）

| 字段 | 内容 |
|------|------|
| **根因** | `multipart.go` 只把 `uploadID` 和已完成分片写进**内存中的** `*queue.UploadTask`；`upload_tasks` 表上仅有 3 条 UPDATE 语句，全部只更新 `status` / `retry_count` / `last_error`，**没有任何语句持久化 `upload_id` 与 `completed_parts`** |
| **精确位置** | `agent/internal/uploader/multipart.go:45,86`（只写内存）；`agent/internal/queue/queue.go:316,330,347`（3 条 UPDATE，均不含这两列） |
| **后果** | 重试时 `DequeuePending` 从 SQLite 重新 scan 出空值 → `multipart.go:28` 的续传分支永不命中 → **每次从 part 1 重传**；旧 uploadID 成为孤儿分片，既无 `AbortMultipartUpload` 调用（全仓库 0 处），MinIO 侧也无 `AbortIncompleteMultipartUpload` 的 ILM 规则（`deploy/scripts/init-minio.sh:70-94` 只对 tmp-uploads 配了 Expiration）→ **空间无限泄漏** |
| **文档冲突** | `system-design.md` §4.5 详细描述了续传流程，CLAUDE.md「关键实现模式」也写着「断点续传状态保存在 SQLite」——设计正确，实现缺失 |
| **修复** | (1) 新增 `Queue.SaveMultipartProgress(id, uploadID, partsJSON)`，每片完成后落盘；(2) 任务终态（completed / 放弃）时调用 `AbortMultipartUpload`；(3) 给数据桶加 `AbortIncompleteMultipartUpload` ILM 规则兜底 |
| **验收** | 上传 >64MB 文件，中途 kill agent，重启后从断点续传（日志可见跳过的分片数）；放弃的任务在 MinIO 侧无残留分片 |
| **✅ 已修（IC-3，PR #105，2026-09-12）** | (1) `Queue.SaveMultipartProgress`（`queue.go`）在 initiate 与每片完成时落盘 `upload_id`/`completed_parts`；(2) 终态清理走 executor 的 `AbandonFunc` hook（`ConfigureAbandon` + `uploader.AbandonUpload`）：**放弃（重试耗尽）/ 终态失败（`ErrTerminalUpload`）/ 任务被逐出（capacity 逐出、退避中发现行已删）** 时 Abort，**`completed` 不 Abort**（`CompleteMultipartUpload` 已消费 uploadID，再 Abort 必然报错）；(3) `verifyRemoteParts` 对账保留为续传正确性的权威（本地记录仅是输入），验证失败（可能只是瞬时网络）**不** abort，宁可留给下一次对账。**IC-5 协同**：`ResetRunningToPending` 不清这两列 → 复位任务天然续传，**「大文件复位后全量重传」的已知限制由本刀关闭**。**⚠️ ILM 兜底一条在当前 MinIO 上不可实现**：实测（RELEASE.2025-09-07T16-13-09Z，直连 S3 XML PUT 复现）当前 MinIO 的 lifecycle schema 根本没有实现 `AbortIncompleteMultipartUpload`（`internal/bucket/lifecycle/rule.go` 自 2021 重构起该字段被注释成 FIXME，直到归档前的最终版 2025-10-15 仍在）——abort-only 规则 400 被拒、与其他动作共存则被**静默剥离**。`init-minio.sh` 仍写入该规则（面向将来实现了该 action 的构建），并读回生效值、不生效时响亮告警 |
| **验收（live，已执行）** | ① 320MB 文件（part 5MiB——S3 非末片下限）传输中途 `SIGKILL` agent，重启后日志出现 `resuming multipart upload … skipped_parts=1` 且 upload_id 与 kill 前一致（非 part 1 重传），对象完整落桶、`file_entries` 一行；② `retry_max=0` agent 传中途删源文件 → 放弃 → 日志出现 `aborted multipart upload of abandoned task`，`ListMultipartUploads` 与 `mc ls --incomplete` 均无该 upload 的分片、无对象。live 用例 `ic3_live_integration_test.go`（开关 `IC3_LIVE=1`），两次运行均 PASS |

## IC-BUG-6 — minio-event 索引失败仍返回 200，MinIO 丢弃事件 🟠 P1 ✅ 已修（IC-4a）

| 字段 | 内容 |
|------|------|
| **根因** | `IndexUpload` / `IndexDeletion` 出错只 `logger.Warn`，处理器最终无条件 `c.Status(http.StatusOK)`；JSON 解析失败同样返回 200 |
| **精确位置** | `controlplane/internal/api/handler/events.go:803-812`、`:818`、`:779-784`（修复前的行号） |
| **后果** | MinIO 看到 200 即从 `queue_dir` 删除该事件、永不重投。一次瞬时 DB 抖动 = 永久丢失文件记录，且无任何机制能发现（当前无对账） |
| **✅ 已修（IC-4a，2026-09）** | **唯一一条失败路径，不按 4xx/5xx 分流**（dev 实测 MinIO 对 400/500 一视同仁）：处理失败 → 按事件身份（`bucket+key+sequencer`，webhook 请求头无事件 ID）在 **PG 权威单调计数器**（三轮返工定型：**PostgreSQL `webhook_fail_counters` 表是唯一权威**（迁移 000009），每次失败原子 upsert +1、重启存活、无容量驱逐；PG 不可用即 propagate error → 5xx（B2 fail-closed）。**Redis 键 `webhook:fail:<sha256>`（7 天滑动 TTL）仅作 best-effort 缓存**：写失败不影响正确性，读 miss 回落 PG。进程内计数被明令禁止（B-OLD-1/B-NEW-1）；二轮曾用的 `max(redis, pg)` 合并**已废除**——三轮复审证明它会吞失败次数且非原子）上计数 → 未超上限（`WEBHOOK_FAIL_LIMIT`，默认 600 是声明式政策值 ≈ 30 分钟容忍窗口，硬性要求为 `limit > 预期故障秒数 ÷ 3`，低于安全下限 60 启动即 FATAL）返回 5xx 让 MinIO 重投 → 超限落 **`webhook_dead_letters` 表**（迁移 000007；000008 加 raw_payload、000009 加计数表与 raw_truncated）并返回 200 放行队头阻塞单队列；**死信持久化失败时保留计数、返回 5xx**（二轮 B2 收紧：绝不以 200 静默丢事件）。**谁 redrive**：运维（人工/脚本重放），规程见 `consistency-and-ingest.md` §3.6；死信表含完整重放载荷与 `last_error`。**(d) 只落了标记位，未完成**（PR #110 复审 B4 裁决）：ObjectRemoved 死信行落 `active=true`，但全仓无任何消费方（无 List 查询、无解封运行时代码）——「对 ObjectRemoved 死信强制解封对应分片」是 **IC-12 的验收项与依赖**，IC-4a 不得以 (d) 完成收官；丢失的 delete 属「PG 有 / MinIO 无」，删除不推进 `object_keys.last_modified`，若死信重放前不解封，已封存分片将永不解封。**(c-2)** IC-2c 的解码失败「索引原值 + Warn」兜底改判为死信 + 5xx（进索引会写入无人匹配的 `storage_path`）。配置项 `WEBHOOK_FAIL_LIMIT`（默认 600，非 hardcode）；变异矩阵 16 项护栏各自被杀（`BUILD_OK` 验证）；live 证据：断 PG → 5xx + Redis 计数爬升 → 恢复 PG → 重投入索引、计数清零；毒丸 3 次失败后落表且 200，后续正常事件不被队头阻塞 |
| **验收** | 断开 PG 后触发一次 ObjectCreated，端点返回 5xx；恢复 PG 后 MinIO 重投，`file_entries` 出现该行 ✅ live 已执行（CP 日志 `indexing failed` + `requesting redelivery`、MinIO 日志 `500 Internal Server Error`、PG 恢复后重投、`file_entries` 补齐） |
| **🔴 刻意留下（IC-4a 未做，勿当成已闭环）** | ① **IC-4b**：`MakeBucket` 后 `SetBucketNotification` + 启动时幂等 ensure / ARN 可配置 / IC-BUG-7——本刀未动 ②。② **自动 redrive** 不存在：`webhook_dead_letters` 的重放是运维动作，无告警接线（`fail_count`/行数建议接监控）。③ **死信的 (d) 强制置分片 active 目前只是标记**（`active=true` 列）——IC-12 落地前无 `shard_state` 表可置位，redrive 流程须等 IC-12 后才能真正执行解封。④ **解码失败走同一失败状态机**（PR #110 复审 B3 返工）：未超上限 5xx 重投、超限且死信持久化成功后 200 —— 终态持久可达，不会无限队头阻塞（首次实现恒 5xx 绕过计数器，已返工修复并有「先红」用例钉住） |

> 📌 本条是**止血修法**。结构性修法是 **D-031**——改用 `notify_nats` + JetStream 后，
> 「是否重投」由 ack 语义决定，而不再依赖「CP 返回什么 HTTP 状态码」这一易错约定。排期在对账阶段（IC-11）。

## IC-BUG-7 — 通过 API 新建的 bucket 不注册事件通知 🟠 P1

| 字段 | 内容 |
|------|------|
| **根因** | `mc event add` 只在初始化脚本里对 `${BUCKET_DATA}` 执行了一次；`BucketsHandler.Create` 只调 `MakeBucket`，不注册通知规则 |
| **精确位置** | `deploy/scripts/init-minio.sh:433`（`mc event add`）；`controlplane/internal/api/handler/events.go:155`（Create → `minioBucketMaker.MakeBucket`，`controlplane/cmd/server/main.go:60-62`）（2026-10-27 更正行号） |
| **后果** | 在当前架构下（webhook 是唯一写入路径），**通过 Web UI 创建的任何 bucket，其文件都永远不会进入索引** |
| **修复** | `MakeBucket` 后调用 `SetBucketNotification` 注册与初始化脚本相同的 ARN 与事件类型；对已存在的 bucket 提供一次性补注册（启动时对 `buckets` 表逐个 ensure，幂等） |
| **验收** | 通过 API 建一个新 bucket，直接 `mc cp` 一个对象进去，`file_entries` 出现该行 |
| **B 重判（2026-10-27）** | **MinIO 专属** — 根因（建桶不注册通知）只在 MinIO webhook 架构上成立：SeaweedFS 事件源按 `/buckets/` 前缀订阅 filer 元数据流，新桶的对象事件天然进入订阅，无需逐桶注册（D-037 §五.4「只认 `/buckets/<桶>/` 下的条目」；实测 `bin/b3-evidence/events.jsonl`：`/buckets` 下新桶目录的创建事件（newEntry），随后是该桶下的对象事件——支持跨桶订阅设计，非 PR3b 已合并或全链路验收）。该订阅在 PR3b（未合并）里落地——本条在 SeaweedFS 上「不存在对应物」以 **PR3b 合并后** 为准（归 PR3b）。MinIO 过渡期建桶仍坏，**不关闭**；MinIO 适配器退役时随之关闭。证据：`events.go:155`（MakeBucket 无通知注册） |

## IC-BUG-8 — `UpsertFileEntry` 无排序键，webhook 覆盖 agent 富字段 🟠 P1 ✅ 已修（IC-2a）

| 字段 | 内容 |
|------|------|
| **根因** | `ON CONFLICT ... DO UPDATE` 无条件用 `EXCLUDED` 覆盖 `file_type_id / agent_id / rule_id / sha256 / file_mtime / content_type / status`，而 webhook 路径这些值全是 NULL |
| **精确位置** | `controlplane/internal/indexer/queries.go:48-60`（DO UPDATE 子句）；`controlplane/internal/indexer/indexer.go:538-548`（IndexUpload 只填 5 个字段） |
| **后果** | 今天不可见（因 IC-BUG-2，agent 路径是死的）。**一旦修好 IC-BUG-2 就会立刻变成数据损坏**：同一对象的 webhook 事件晚于 agent 上报到达时，会把 agent 写入的 `agent_id` / `rule_id` / `sha256` / `file_mtime` 全部清成 NULL |
| **修复** | 按 D-030：`file_entries` 增加 `observed_at`（排序键）与 `source`；`DO UPDATE` 加守卫（**形态是 `>` OR（`=` AND event_seq 决胜）**，完整 SQL 与 NULL 语义见 `consistency-and-ingest.md` §3.4，**不是单个 `>=`**），富字段一律 `COALESCE(EXCLUDED.x, file_entries.x)`。软删除同样加守卫**并推进 `observed_at`/`event_seq`** |
| **`observed_at` 取值来源（2026-09-10 两次修订后定稿）** | 判据是「**这个值客户端能不能左右**」：`minio_event` ← 载荷的 `eventTime`（**MinIO 生成**）；`agent`/`api` ← **PostgreSQL 的 `now()`**（§3.5 坑 3 的硬约束，不是 CP 进程时钟）；`audit` ← **列举那一刻**（不是写入事务的 `now()`——否则陈旧列举会覆盖更新数据并污染封存判据，见 §3.4 实测）。**⚠️ 绝不采信 `UploadResult.uploaded_at`**（agent 提供，报 `2099` 即可永久冻结该行，此后连 IC-13 对账都写不进去）。**⚠️ 也不要因此把 `minio_event` 一并改成 CP 受理时刻**——中间版本曾如此定案，评审用真 PG 证伪：四源统一取受理时刻会让 `>=` 谓词**恒真**、闸门变摆设，而 `IndexUpload` 写的 `size_bytes`/`status`/`uploaded_at`/`etag` 都是非空值、`COALESCE` 一列都保护不到，等于本条根本没修。**完整 SQL 守卫与 NULL 语义见 `consistency-and-ingest.md` §3.4** |
| **⚠️ 软删除是独立 UPDATE，必须单独补守卫** | `MarkFileEntryDeleted`（`indexer/queries.go:209-216`）是 `UPDATE … WHERE bucket_id AND storage_path AND status != 'deleted'`，**无任何时间围栏**，且不是 upsert——只改 `ON CONFLICT` 子句碰不到它。不补则「删除事件滞留重试 → agent 重传同 key → 删除事件重投」会把刚建的活对象标成 `deleted`，而 L3 幽灵清理管的是反方向（PG 有 / MinIO 无），**检不出来** |
| **IC-11 只改善不解决** | 换 JetStream 让重复投递变多（至少一次 + 可重放），排序键因此**更必要**；SQL 侧一行都不能省。**不要用 stream sequence 充当 `observed_at`**（`uint64` vs `TIMESTAMPTZ`，且只对一路单调）——它只喂 `shard_state.last_event_seq` |
| **⚠️ 验收必须能证伪** | 「富字段不被清空」这条**测不出守卫**——富字段由 `COALESCE` 独立保证，实测把守卫整条删掉（= 今天的 master）该用例照样通过。**替代验收见 `consistency-ingest.md` 的 IC-2a 栏（A1/A2/A3′/P2/A4b 五条，已由变异矩阵实测验证）——不要自拟**：我此前在这里自拟过四条并断言「每条都应能在对应变异下失败」，实测发现其中三条杀不掉它们自己声称防的变异 |
| **⚠️ 守卫以代码为准** | 本条的 SQL 守卫已连续三轮「新写 → 一执行就碎」。IC-2a ⓪ 要求先落 PoC（真迁移 + 真 upsert + 表驱动测试 + 变异开关），此后 **`consistency-and-ingest.md` §3.4 只表达意图与不变式，SQL 文本以代码为准** |
| **✅ 已修（IC-2a ⑤，2026-09-11）** | 迁移 `000006_index_observation` 加 `observed_at` / `source` / `event_seq` / `meta_incomplete`；upsert 加守卫（`>` OR（`=` AND `event_seq` 决胜），任一侧 NULL 放行）、富字段一律 `COALESCE`；软删除走新增的 `MarkObservedFileDeleted` 包装，**同样带守卫并推进 `observed_at`/`event_seq`**，且区分「守卫压制」与「行不存在」——两者都不当 error 上抛（否则 IC-4 ① 会重投，队头阻塞索引 feed）。**证伪能力由真 PostgreSQL 的变异矩阵钉着**：`db/ingest_integration_test.go` 的 `TestObservationMutationMatrix`，A1/A2/A3′/P2/A4b/LPAD 六项基线全绿，七种变异各自被它声称防的那条用例杀掉。**live 实证**：webhook 晚到的那一行 `source` 已变成 `minio_event`，而 `agent_id`/`rule_id`/`sha256` **全部保留未被清空**

## IC-BUG-9 — webhook `queue_dir` 位于 `/tmp` 🟠 P1 ✅ 已修（IC-4a）

| 字段 | 内容 |
|------|------|
| **根因** | `queue_dir=/tmp/minio-webhook-queue` 在容器内是易失路径 |
| **精确位置** | `deploy/scripts/init-minio.sh:125`；`docs/design/system-design.md:1799`（同样的示例配置） |
| **后果** | MinIO 容器重启/重建 → 未投递事件全部丢失，无任何补偿。叠加 IC-BUG-6 后，事件丢失有两条独立通道 |
| **⚠️ 实测：脚本值与生效值不符（2026-09-10）** | dev 环境 `mc admin config get myminio notify_webhook:primary` 显示 `queue_dir=`（**空**），与 `init-minio.sh:125` 写的 `/tmp/minio-webhook-queue` 不符。`queue_dir` 为空时 MinIO 走 `sendSync`——**投递失败直接丢弃，连队列都没有**（容器日志可见 `Error: not connected to target server/service`）。因此 IC-4 ③ 的验收必须查**生效值**（`mc admin config get`）而非脚本文本 |
| **✅ 已修（IC-4a ③，2026-09）** | ① `init-minio.sh` 的 `queue_dir` 改为 `WEBHOOK_QUEUE_DIR`（默认 `/data/minio-webhook-queue`，落在 `minio_data` 持久卷上，`docker-compose.dev.yml` 已挂载），并**新增生效值校验**：`mc admin config get` 读回后，`queue_dir` 为空或 `/tmp` 前缀直接报错退出——IC-BUG-9 正是以「脚本与生效值不符」的方式被发现的，脚本现在自己防这个。`docker-compose.test.yml` 注明测试环境 `/data` 为 tmpfs、须用 env 覆盖指向易失路径属预期。② `system-design.md` §6.5 示例配置同步更新并写明红线（空值 = `sendSync` 直接丢弃）。**live 证据**：生效值 `queue_dir=/data/minio-webhook-queue`（非空、持久卷路径）；停 CP → 写入两个对象 → `docker restart` MinIO 容器 → 重启后事件从持久队列投递、`file_entries` 补齐 |
| **验收 ✅ live 已执行** | 停 CP → 写入若干对象 → 重启 MinIO 容器 → 启 CP，事件仍被投递、`file_entries` 补齐（队列文件在容器重启后仍在 `/data/minio-webhook-queue`，CP 启动后 2 条全部投递并索引） |

## IC-BUG-10 — `IsProcessed` 忽略 mtime/size，文件修改后永不重传 🟡 P2 ✅ 已修（IC-5，PR #100）

| 字段 | 内容 |
|------|------|
| **根因** | 判重查询只有 `WHERE rule_id=? AND local_path=?`，尽管 `processed_files` 存了 `file_size` / `file_mtime` / `sha256` 且 upsert 已是 `ON CONFLICT DO UPDATE`。`executor.go:196` 的注释写着 "same path+mtime+size"，与实现不符 |
| **精确位置** | `agent/internal/queue/queue.go:404-414`；调用点 `agent/cmd/agent/main.go:479`、`agent/internal/executor/executor.go:197` |
| **后果** | 一个路径首次上传后，内容再修改也不会重新采集（watch 与 cron 两种模式都受影响） |
| **修复** | `IsProcessed` 改为比较 `(rule_id, local_path, file_mtime, file_size)`；同步修正注释 |
| **验收** | 上传一个文件后修改其内容并触发再次采集，MinIO 中对象被更新、`file_entries.size_bytes` 随之变化 |

## IC-BUG-11 — tail 模式 `file_offset` / `append_mode` 是死参数 🟡 P2 ✅ 已修（IC-5，PR #100）

| 字段 | 内容 |
|------|------|
| **根因** | `submitFile` 接收 `fileOffset int64, appendMode string` 并由 watcher 传入真实值，但构造 `queue.UploadTask` 时**两个字段都未赋值**；另外 `watcher.tailOffsets` 只存在于内存，从不写入 `upload_tasks.file_offset` |
| **精确位置** | `agent/cmd/agent/main.go:477-495`（参数进、字段不出）、`:440`（调用点）；`agent/internal/watcher/watcher.go:262-264,313-315`（内存 map） |
| **后果** | `uploader.UploadFile` 的 tail 分支（`uploader.go:165-177`）永不触发，追加写入文件每次全量重传；重启后偏移量归零 |
| **修复** | 在 `UploadTask` 字面量中补 `FileOffset` / `AppendMode`；tail 偏移随任务落盘 |
| **验收** | 配一条 `append_mode=tail` 的规则，向文件追加两次，第二次只上传增量 |

## IC-BUG-12 — 上传无超时；重试耗尽后不通知 Control Plane 🟡 P2 ✅ 两半均已修（上报半边 IC-2a / PR #98，超时半边 IC-5 / PR #100）

| 字段 | 内容 |
|------|------|
| **根因** | `uploadFn` 收到的是 executor worker 的 ctx（Agent 根 ctx），**没有 per-upload timeout**；`handleFailure` 超过 `maxRetries=10` 后只打日志，任务永久停在 `failed` 且不上报 |
| **精确位置** | `agent/cmd/agent/main.go:131-143`；`agent/internal/executor/executor.go:32,241-247` |
| **文档冲突** | `system-design.md` §4.6「超过重试上限的任务标记为 failed，**上报 Control Plane**」——未实现 |
| **后果** | 卡死的连接会永久占用一个 worker（默认只有 3 个）；管理员在 Web UI 上看不到任何失败信号 |
| **修复** | 按文件大小推导 per-upload timeout（可配置下限）；重试耗尽时通过 `UploadResult{success=false, error_message}` 上报（依赖 IC-BUG-2） |
| **⚠️ 拆分（2026-09-10）——归档时不得整条关闭** | **上报半边**（重试耗尽以 `UploadResult{success=false}` 上报）随 **IC-2a ⑥** 关闭，它依赖 IC-BUG-2 的上报通道；**超时半边**（per-upload timeout）留在 **IC-5 ③**，与上报链路无关，属资源保护。**两半都完成前本卡片保持 open** |
| **验收** | 制造一个不可达的 MinIO，任务重试耗尽后 Web UI 的上传日志出现 failed 记录（上报半边）；worker 在超时后释放而非永久占用（超时半边） |
| **上报半边已随 IC-2a ⑥ 关闭（2026-09-11）** | 重试耗尽以 `UploadResult{success=false, error_message}` 上报，CP 侧只写 `upload_logs`。**超时半边（per-upload timeout）仍开着，留在 IC-5 ③**，本卡片保持 open

## IC-BUG-13 — `content_type` 两条索引路径都不赋值，且会被清空 🟡 P2 ◐ 拆半（防清空 ✅ IC-2a / 填值 → 未排期）

| 字段 | 内容 |
|------|------|
| **根因** | `UpsertFileEntryParams` 有 `ContentType` 字段，但 `HandleUploadResult` 与 `IndexUpload` 都不填充；而 `DO UPDATE` 又无条件写 `content_type = EXCLUDED.content_type` |
| **精确位置** | `controlplane/internal/indexer/indexer.go`（全文无 `ContentType`，2026-10-27 复核）；upsert SQL 已随 sqlc 收敛至 `controlplane/internal/db/queries/ingest.sql:24`（COALESCE 守卫；原记 `indexer/queries.go:56` 已失效）（2026-10-27 更正行号） |
| **后果** | 该列恒为 NULL；将来任何补齐它的路径都会被另一条路径清空（与 IC-BUG-8 同源） |
| **修复** | 随 IC-BUG-8 的 `COALESCE` 一并修；MinIO 事件载荷含 `contentType` 时填入，agent 侧由 `UploadResult` 带上（需 proto 增字段，只增不改编号） |
| **载荷里本来就有（2026-09-10 实测）** | webhook 与 NATS 载荷均含 `"contentType":"text/plain"`，是 CP 侧 `IndexUpload` 没读它——**填值半边的 webhook 那一路今天就能做，无需任何前置**。与传输无关，IC-11 不改变这一点 |
| **⚠️ 拆分（2026-09-10）——归档时不得整条关闭** | **防清空半边**（`DO UPDATE` 的 `COALESCE`）随 **IC-2a ⑤** 免费带上——它就是 IC-BUG-8 的同一条 SQL；**填值半边**（agent 侧经 `UploadResult` 带 `content_type`、webhook 侧从事件载荷取）**仍开着**，需 proto 增字段，可推到准入阶段之后。**两半都完成前本卡片保持 open** |
| **验收** | 上传一个 `.csv`，`file_entries.content_type` 为 `text/csv`（填值半边），随后到达的 webhook 事件不会清空它（防清空半边） |
| **防清空半边已随 IC-2a ⑤ 关闭（2026-09-11）** | `DO UPDATE` 的 `COALESCE` 已落地，后到的 webhook 不会再清空已有值。**填值半边仍开着**（agent 侧经 `UploadResult` 带 `content_type` 需 proto 增字段；webhook 侧从事件载荷取 `contentType` 今天就能做），本卡片保持 open
| **B 重判（2026-10-27）** | **不挡试点** — 填值半边只影响 `content_type` 元数据列（下载/预览的 Content-Type 展示），对象内容与索引正确性无恙；预签名下载由客户端推断类型。兜底 = 展示层缺元数据但不影响数据安全。证据：`controlplane/internal/db/queries/ingest.sql:24`（防清空守卫在位）、`indexer.go` 全文无 ContentType（2026-10-27 复核） |

## IC-BUG-14 — Dashboard `COUNT(*)` / `SUM` 全表扫描 🟡 P2

| 字段 | 内容 |
|------|------|
| **根因** | 统计端点对 `file_entries` 做 `COUNT(*)` 与 `SUM(size_bytes)`——三条查询均带 `WHERE org_id = $1`，但第一版单组织下该条件不筛掉任何行，**实际等同全表扫描**（多租户落地后仍需索引/物化，不是加个 `org_id` 条件就修好了）；文件列表按 D-007 还要每次返回 `total` |
| **精确位置** | `controlplane/internal/db/read_queries.go:465,469,473`（2026-10-27 更正行号，原记 :514,517,522 已漂移） |
| **后果** | （历史假设，未测量）百万行尚可，按 §6.7 推算的量级（高频小文件 50 台 ≈ 2600 万对象/年，3–5 年上亿）会成为主要的 DB 负载来源 |
| **修复** | 见 D-030 地基阶段（IC-7）：增量维护的计数表，或 `pg_class.reltuples` 估算 + 明确标注为估算值。改动 `total` 契约需新开决策记录（D-007 关联） |
| **验收** | 造 1000 万行后 Dashboard 首屏 P95 < 500ms |
| **B 重判（2026-10-27）** | **不挡试点** — 仅 Dashboard 统计变慢，不影响数据正确性与采集链路；试点规模边界未定（原「远低于百万行/扫描无感」无出处，已删），B5/B6 落地后复判。证据：`read_queries.go:465,469,473`（三处聚合查询，2026-10-27 复核） |

## IC-BUG-15 — 预签名下载 URL TTL 硬编码 15 分钟 🟡 P2

| 字段 | 内容 |
|------|------|
| **根因** | `const presignTTL = 15 * time.Minute` 写死在 handler 内 |
| **精确位置** | `controlplane/internal/api/handler/files.go:344`（`DownloadURL`）、`:402`（`BatchDownloadURLs`）（2026-10-27 更正行号） |
| **后果** | 违反「禁止 hardcode 配置项」；ETL 拉取 GB 级文件时 15 分钟不足，下载中途 403 |
| **修复** | 提为配置项（默认保持 15min），并在响应的 `expires_in` 中如实返回 |
| **验收** | 改配置后 `expires_in` 随之变化 |
| **B 重判（2026-10-27）** | **不挡试点** — CP 本地签名，与存储后端无关；过期重签一次 URL 即可（幂等，不丢数据；不给「15 分钟够用」的无据保证）；ETL 大文件场景未启用。证据：`files.go:344,402` |

## IC-BUG-16 — 模板前导 `/` 使 path_var 打标对多数规则静默失效 🟠 P1 ✅ 已修（IC-1，PR #93）

| 字段 | 内容 |
|------|------|
| **根因** | Agent 侧 `buildStoragePath` 最后一行 `strings.TrimPrefix(storagePath, "/")` 剥掉了前导斜杠，而 CP 侧 `applyPathVarTags` 用**未经归一化的原始模板**去反解 `storage_path`。模板以 `/` 开头时，字面量 `/` 无法与已剥离的路径匹配 |
| **精确位置** | `agent/cmd/agent/main.go:545`（TrimPrefix）；`controlplane/internal/indexer/indexer.go:409-417`（`trollsift.New(destTemplate)` + `parser.Parse(storagePath)`） |
| **实测** | `tmpl="/{year}/{filename}" path="2026/x.csv"` → `does not match pattern`；去掉模板前导 `/` 或给路径加回 `/` 均可匹配 |
| **后果** | **凡是模板以 `/` 开头的规则，MT-3 的 path_var 打标从未生效过**——`applyPathVarTags` 只 `logger.Warn("storage path does not match template")` 后 return，索引照常成功，缺陷完全静默。两条可验证的事实说明影响面：① **webui 新建规则的默认模板就带前导 `/`**（`webui/src/pages/Agents/RuleForm.tsx:104` = `/{agent_name}/{time:yyyy/MM/dd}/{filename}`），经 UI 创建的规则**全部命中**；② CP 侧 path_var 的 7 个单测夹具（`indexer_test.go`）**无一带前导 `/`**——这正是缺陷从未被测出的原因 |
| **同源** | 与 IC-BUG-3 是同一类病：同一个模板在 agent 与 CP 两端各自解释，没有任何机制保证一致 |
| **修复** | 抽一个模板归一化函数（去前导 `/`，其余规则集中），**agent 拼路径 / CP 反解 / webui 预览三端共用**；放在 `pkg/trollsift` 或其相邻位置，使各端不可能再分叉。**方向必须是「CP 与 webui 剥模板的前导 `/`」，不是「agent 停止剥路径」**——后者会改写所有对象键、需全量重铺。约定写入 [`contracts.md`](../../design/contracts.md) V-3 |
| **验收** | 建一条 `path_tag_map` 非空、模板以 `/` 开头的规则，上传文件后 `file_tags` 中出现 `source='path_var'` 的行；单测覆盖「模板带/不带前导 `/`」两种写法均能反解；webui 预览与实际对象键一致（都不带前导 `/`） |

## IC-BUG-17 — 缓存 token 重启后 `AgentID`/`AgentName` 恒为空，`dest_path_template` 整体失效 🔴 P0 ✅ 已修（IC-1，PR #93）

| 字段 | 内容 |
|------|------|
| **根因** | `Lifecycle.Start` 的「已有有效 token」分支直接 `return nil`，**从不给 `l.AgentID` / `l.AgentName` 赋值**——赋值只发生在注册分支。于是 `main.go:271-272` 把两个空串写进 `agentCtx` |
| **精确位置** | `agent/internal/grpcclient/registration.go:122-126`（提前 return）vs `:135-136` / `:145`（唯一赋值处）；消费方 `agent/cmd/agent/main.go:271-272`、`:288`（`SetAgentID`）、`:299`（`Heartbeat.AgentId`） |
| **实测** | `InjectContext` 对空值跳过注入（`pkg/trollsift/context.go:14,19`），于是 `{agent_name}` 缺失 → `Compose(fields, false)` 返回 `missing field "agent_name"` → `buildStoragePath` 走 `main.go:536-541` 的兜底 `return filepath.Base(localPath)` |
| **后果** | **Agent 每次正常重启后，所有文件平铺到桶根、对象键退化为裸 basename，`dest_path_template` 被完全忽略，且全程静默**（Compose 失败不打日志）。跨 Agent 还会互相撞 key。webui 新建规则的默认模板 `/{agent_name}/{time:yyyy/MM/dd}/{filename}`（`webui/src/pages/Agents/RuleForm.tsx:104`）必然命中。gRPC 流本身不受影响——CP 从 JWT claims 取 agent_id（`grpcserver/handler.go:52`），所以故障不会以连接失败的形式暴露 |
| **与 D-030 的关系** | 整桶 policy 让这类「对象键完全跑偏」的写入**不再被 403 挡住**，缺陷会从「上传失败」退化成「静默写错位置」。因此必须与 IC-1 同刀修 |
| **修复** | 缓存 token 分支补齐身份：从 JWT claims 还原 `agent_id` / `agent_name`（token 里已有，CP 侧就是这么取的），或把两者与 token 一起持久化。另外给 `buildStoragePath` 的 Compose 失败路径加 `logger.Warn`——它现在完全静默 |
| **验收** | Agent 首次注册后**重启**，落一个文件：对象键仍符合 `dest_path_template`（不是裸 basename）；心跳的 `agent_id` 非空；日志中无 `missing field` |

## IC-BUG-18 — Agent 只能以 TLS 拨号，而 CP gRPC 是明文，本地永远连不上 🔴 P0 ✅ 已修（IC-1，PR #93）

| 字段 | 内容 |
|------|------|
| **根因** | `buildDialOpts` 无条件使用 TLS：`TLSCACert` 为空时退回系统根证书池，仍是 TLS。而 CP 的 `grpc.NewServer` 不配 `Creds`，监听明文。`InsecureDialOpts` 存在但注释写明「intended for testing only」，没有任何配置项能启用它 |
| **精确位置** | `agent/internal/grpcclient/client.go:378-403`（`buildDialOpts`）；`controlplane/internal/grpcserver/server.go:180,202`（`grpc.NewServer` 无 `Creds`） |
| **实测** | 按 `agent/config.toml.example` 原样配置连本地 CP：`transport: authentication handshake failed: tls: first record does not look like a TLS handshake`。**该示例配置文件本身就是不可用的** |
| **后果** | **本地开发环境下 Agent 与 CP 之间不存在任何可用的连接方式**——这正是「Agent 数据面从未端到端跑通过」的直接原因之一：没人跑得起来。所有 Agent 侧缺陷（IC-BUG-1…5、10…12、16、17）因此长期不可见 |
| **修复** | ✅ **已随 IC-1 修**：新增 `server.tls_insecure`（env `AGENT_SERVER_TLS_INSECURE`）。置 `true` 时走 `InsecureDialOpts` 并打印醒目 Warn（bearer token 明文传输）。**刻意用否定式命名**：零值必须是安全的那个，否则在代码里直接构造 `config.Config{}`（不走 `Load`）会静默失去 TLS——初版写成 `tls_enabled bool` 时正是这个 fail-open 缺陷，被既有单测 `TestClient_BuildDialOpts_MissingCACert` 当场逮住 |
| **验收** | ✅ 已验证：`tls_insecure = true` 时 agent 成功连上本地明文 CP 并完成注册→审批→建流；缺省配置仍走 TLS |

## IC-BUG-19 — minio-event 索引 URL 编码后的对象键（`%2F`）🟠 P1 ✅ 已修（IC-2c，PR #96）

| 字段 | 内容 |
|------|------|
| **根因** | S3 事件通知里的 `s3.object.key` 是 **URL 编码**的（`a/b/c.csv` → `a%2Fb%2Fc.csv`），而 CP 直接把它当作 `storage_path` 落库。全 `controlplane/internal/` 无一处 `url.QueryUnescape` / `PathUnescape`（已 grep 确认） |
| **精确位置** | `controlplane/internal/api/handler/events.go:764`（`Key` 字段）、`:800`（`bucket, key := rec.S3.Bucket.Name, rec.S3.Object.Key`）→ 传入 `IndexUpload` |
| **实测** | live-e2e 中 agent 上传 `Miru/tokyo/tokyo_001.csv`，`file_entries.storage_path` 落为 `Miru%2Ftokyo%2Ftokyo_001.csv`；直接 `mc cp` 到 `nested/dir/probe.txt` 同样落为 `nested%2Fdir%2Fprobe.txt` |
| **后果** | 凡是带层级的对象键（正常情况）索引值都与真实键不符。①预签名下载用 `storage_path` 作 key，必然 404；②`fileNameFromPath(objectKey)`（`indexer.go:547`）把整个编码键当文件名（dev 实证：`file_name = 'Miru%2Fkobe%2Fkobe_006.csv'`）；③`Classifier.Classify` 的 `filepath.Match` / `filepath.Base` 看不到分隔符（`classifier.go:36-45`），文件类型判定失效；④`IndexDeletion` 的精确匹配软删**永不命中**，删掉的对象留下永久幽灵行；⑤IC-6 之后 `object_keys` 的幂等键与对账会把这些行全判成幽灵。**当前 `file_entries` 的唯一写入者就是这条路径**，所以影响是全量的。**⚠️ 2026-09-10 PR #96 评审更正**：初版把「path_var 反解拿不到分隔符，打标失效」列为后果——**在 webhook 路径上不成立**，`applyPathVarTags` 只在 `indexer.go:221`（`HandleUploadResult`，agent 路径）被调用，而 agent 侧的 storage path 从来没被编码过。打标要到 IC-2a 之后才进这张清单 |
| **修复** | ✅ **已随 IC-2c 修（PR #96）**：在 `MinioEventHandler.Handle` 解析后对 key 做一次 `url.QueryUnescape`（S3 事件用的是 `+`-as-space 的 query 编码，不是 path 编码），失败时退回原值并告警——**丢事件比索引一个怪键更糟**（丢的 create 会让 MinIO 里躺着一个索引永远不知道的对象）。单测 10 例（8 个表驱动子用例：带层级 / `+`-空格 / `%20`-空格 / 中文 / 字面加号 / 模板形状键 / **字面 `%2F` 文本双重转义** + 删除路径 + 非法编码退回；`%2F` 那例是 PR #96 评审补的，专门拦「未来好心多解一次码」）。**变异矩阵验证过能证伪**（数字是实跑出来的，不是估的）：不解码 → **8** 例失败（7 个子用例 **+ 删除路径**；`flat_key` 不失败是对的，扁平键本来就无需解码）；换 `PathUnescape` → **3** 例失败（`+`-空格、中文 **+ 删除路径**）；解码失败不退回原值 → 非法编码用例失败。**两次变异里删除路径都是更要紧的那一击**——它是静默 no-op，不像 `storage_path` 长得怪那样一眼可见 |
| **归属（2026-09-10 两次改期：IC-4 → IC-2a ⑥ → 独立的 IC-2c）** | **必须早于 IC-BUG-2 的那一刀**，因为二者会**互相制造重复行**。拆成独立一刀的理由是**顺序约束不等于打包约束**——它只需在上报开启之前到位，且能独立 live 验证（`mc cp` 一个带层级的键即可，不依赖 agent）。证据：`migrations/000001_init_schema.up.sql:165` 的 `UNIQUE (bucket_id, storage_path)`、`controlplane/internal/indexer/queries.go:48` 的 `ON CONFLICT (bucket_id, storage_path)`。IC-2 之后 agent 上报写 `a/b/c.csv`、webhook 仍写 `a%2Fb%2Fc.csv`——**两个不同的 `storage_path`，进不了同一个 conflict target**，于是同一个对象变成两行，IC-2a ⑤ 新加的 `observed_at` 排序键**永远不会被触发**。两个写入方在 IC-11（D-031 换传输）之前一直并存 |
| **下游传染** | 更严重的是往下游走：IC-6 的 `object_keys` 窄表用**同一个键形状**，重复会被带进对账的输入——L2 分片扫描会把其中一行判成幽灵、另一行判成真的。**等 IC-6 之后再修就要连带清洗历史行** |
| **⚠️ IC-11（NATS）不解决它——2026-09-10 双向实测** | 曾被问「D-031 换成 NATS JetStream 后是不是就没这问题了」。**不是。** dev 环境对同一个键（`ic19/nested dir/中 文.csv`）同时挂 `notify_nats` 与 `notify_webhook` 两个 target 各抓一次载荷，**两者字节级同构**：<br>顶层字段均为 `['EventName','Key','Records']`；<br>`Records[].s3.object.key`（**CP 实际读的那个**）两边都是 `ic19%2Fnested+dir%2F%E4%B8%AD+%E6%96%87.csv`。<br>编码发生在 MinIO **构造事件对象**时，不在传输层——`%2F` 位于 JSON 字符串字段**内部**，HTTP 与 NATS 都不会改写 JSON 字符串的内容。**因此本条与 IC-11 完全正交，不能等 IC-11 一起解决** |
| **⚠️ 别用顶层 `Key` 字段绕过** | 同次实测发现 MinIO 的事件信封有个**未编码**的顶层 `"Key":"data-sensor/ic19/nested dir/中 文.csv"`，**webhook 与 NATS 都有**（不是 NATS 独有——CP 当前的 `minioEventRecord` 只解析 `Records[]`，所以从没注意到它）。**仍然不要用它**：它是 `bucket/key` 拼接、且属 MinIO 私有信封字段，不在 S3 事件通知规范内。正解是对 `s3.object.key` 做 `QueryUnescape` |
| **✅ 历史脏行不清洗（2026-09-10 定案）** | 现存行已是编码键（live PG 里有 `probe%2Fsts.txt`）。**不写迁移**——系统未发布，等 dev 库重建时自然消失。若将来改变前提（保留 dev 数据作 e2e 基线），需另行清洗，届时再开决策 |
| **⚠️ 归属理由不得省略** | 本条当初被推到 IC-4，正是因为卡片上看不出上面这层交互。**「一行 `url.QueryUnescape` 的事」是它被反复推走的原因，不是它可以被推走的理由**——放错刀就是每个对象两行脏数据 |
| **验收** | ✅ **已 live 验证（2026-09-10，dev）**：`mc cp` → `storage_path` = `ic2c/a/b/中 文.csv`（未编码）；预签名下载 `200` + 内容正确；`mc rm` 一个带层级的键 → 对应行 `status=deleted`（修复前对带层级键是静默 no-op）。**字面加号往返实证**：`ic2c/plus+dir/re+port.csv` 落库仍是 `+` 而非空格，证实 MinIO 把真正的加号编成 `%2B`，query-form 解码不误伤。历史编码行按定案保留未清洗。**剩余一条验收归 IC-2a**：「同一对象经 agent 上报与 webhook 两条路径各写一次后 `file_entries` 只有一行」——agent 尚不上报 `UploadResult`，本刀无法执行，拆刀不等于免验 |

## IC-BUG-20 — bucket 集合变化后凭据不补发，新规则最长约 50 分钟持续 403 🟠 P1 ✅ 已修（IC-2b，PR #103）

| 字段 | 内容 |
|------|------|
| **根因** | 凭据只在 `Connect` 建流时按当时的 active 规则推一次（`pushCredentials`）。`DispatchRule` 推送新规则时**不带凭据**；agent 侧刷新只看过期时间（`agent/cmd/agent/main.go`：tick 1min，剩余 >10min 即 `continue`）；上传失败路径**没有任何 AccessDenied 触发刷新**的逻辑 |
| **精确位置** | `controlplane/internal/grpcserver/handler.go`（`pushCredentials` 仅 Connect 调用）；`controlplane/internal/agent/dispatch.go`（`DispatchRule` 不推凭据）；`agent/cmd/agent/main.go` 刷新 goroutine；`agent/internal/uploader/`（无 403 分支） |
| **后果** | agent 已连接、持有覆盖 bucket A 的 1h 会话 → 管理员新建一条指向 **bucket B** 的规则 → 规则立即下发、agent 立即开始 PutObject 到 B → **403**，直到会话剩余 10 分钟才刷新，**最坏约 50 分钟**。期间重试耗尽的任务直接失败，不会自愈。IC-1 任务卡 ② 写的是「按该 Agent **已下发规则**涉及的 bucket 集合签发」——该集合是动态的，当前实现只在建流时快照了一次 |
| **修复** | 两条都做：① CP 在规则下发/启用导致 bucket 集合变化时重推凭据（`DispatchRule` 成功后调 `pushCredentials`）；② agent 侧上传遇 `AccessDenied` 时作废当前凭据、立即刷新一次并重试**一次**——第二次仍 403 则以独特错误落终态，不做无限重试（否则会把 policy 前缀错配那类缺陷变成静默循环）。②同时是设计文档 §3.2 要求的通用兜底 |
| **验收** | agent 运行中新建一条指向新 bucket 的规则，首个文件即上传成功（不出现 403）；断开 policy 授权后上传失败两次即落终态并告警 |
| **✅ 已修（IC-2b ①）** | CP：`Dispatcher.SetCredentialPusher` 接线到 `Server.PushCredentials`——`DispatchRule` 成功后若新规则的 bucket 未被该 agent 其他 active 规则覆盖（集合变化）即重推（移除 bucket 是超集无害，只对新增触发）。agent：`uploadWithAccessDeniedRetry`——首次 403 作废 STS + `RefreshCredentials` + 重试一次；二次 403 以 `executor.ErrTerminalUpload` 落终态（不进 backoff，立即 success=false 上报）；刷新本身失败原样上抛（transient 走既有 backoff）。live：运行中新建指向新 bucket 的规则，首个文件即成功、日志零 AccessDenied（`TestIC2BLive` act 2） |

## IC-BUG-21 — 模板解析失败时猜一个对象键写进去，污染对账分片 🟡 P2 ✅ 已修（IC-2b，PR #103）

| 字段 | 内容 |
|------|------|
| **根因** | `buildStoragePath` 在模板无效 / `Compose` 失败 / 结果为空时一律 `return filepath.Base(localPath)`，即把文件平铺到桶根。IC-1 给这三条路径加了 `logger.Warn`，但**行为本身没变** |
| **精确位置** | `agent/cmd/agent/main.go` `buildStoragePath` 的三条兜底 return |
| **后果** | ①写入一个**错误的**对象键比让任务失败更糟：IC-6 之后 `object_keys` 按前缀分片对账，桶根平铺的对象会污染分片树，且这些对象的 path_var 永远反解不出来；②Warn 是 per-file 的——规则模板配错时一次投 5000 个文件就是 5000 条 Warn + 5000 个根目录对象，运维会把它当噪音关掉，等于退回静默 |
| **修复** | 兜底改为**任务失败**（可重试 / 可告警）而不是猜键；Warn 按 `rule_id` 去重（首次记录）或采样。归 **IC-2b**（agent 侧鲁棒性一刀，与 IC-BUG-20 同刀）——它改的是任务终态语义，与上报通道本身无关 |
| **验收** | 模板解析不出来时任务进入失败态并可在 UI 看到原因；同一规则连续 N 个文件失败只产生一条 Warn |
| **✅ 已修（IC-2b ②）** | `buildStoragePath` 三条兜底（模板无效 / Compose 失败 / 结果为空，含空模板——REST create 本就 `binding:"required"`）全部改为返回错误；`submitFile` 拿不到键即拒绝入队，不得再猜对象键。**刻意取舍**：不走「入队空路径→上传期失败」——一条配错模板的 busy 规则会泛洪队列、容量淘汰甩掉健康积压（让无害变有害）；代价是失败不落 `upload_logs`（UI 看不到行），可见性 = 按 `rule_id` 去重的恰一条 Warn（首条全量细节），文件在模板修复后由 cron walk / 下次写事件自然重采。UI 行可见性欠账记在报告，如需可在后续刀补（属于 webui/queue 范围） |

## IC-BUG-22 — `PollApproval` 不校验 fingerprint，凭 agent UUID 即可换取 30 天 token 🔴 P0 ✅ 已修（IC-1，PR #93）

| 字段 | 内容 |
|------|------|
| **根因** | `PollApprovalRequest` 有 `fingerprint` 字段（`proto/v1/agent.proto:204`），但 `Manager.PollApproval` **从头到尾没读过它**——只 parse agent_id、查库、若 `status == approved` 就签发新 token。而 `PollApproval` 在 `jwtExemptMethods` 里（`interceptor.go:32`），**不需要任何认证** |
| **精确位置** | `controlplane/internal/agent/manager.go` `PollApproval`；`controlplane/internal/grpcserver/interceptor.go:31-36` |
| **实测** | dev 环境 grpcurl 用 `"fingerprint":"totally-wrong-fingerprint"` 直接换到 `authToken`，再用它调 `RefreshCredentials` 拿到 `data-sensor` 整桶写的 STS 会话。**攻击者除一个 agent UUID 外什么都不需要** |
| **后果** | agent UUID 不是秘密——它出现在对象键、日志、NATS 事件、webui 响应里；`Register`（同样免认证）对已存在 fingerprint 还会回吐 agent_id。触发条件是 agent 状态恰为 `approved`（已审批、尚未首次连接），这是每个新 agent 的必经状态，窗口长度由现场决定。**IC-1 之前拿到 agent JWT 基本没用（STS 链路不通），之后它直接等于数据湖整桶写** |
| **修复** | ✅ **已随 IC-1 修**：`PollApproval` 比对 `agent.Fingerprint`，空或不匹配返回 `PermissionDenied`。校验放在状态检查**之前**，避免向未认证调用方泄露 agent 状态 |
| **验收** | ✅ 单测覆盖（错误指纹 / 空指纹均拒绝，正确指纹签发）；变异测试确认去掉校验后用例失败 |
| **⚠️ 爆炸半径已扩大（2026-09-11）** | 本条在 IC-1 之前是「拿到 token 也没用」（STS 链路不通），IC-1 之后是「dev 独有」（只有 dev 那台手工建的 IAM 用户能签出 STS）。**PR #97 修好 IC-BUG-36 之后，任何按脚本 bootstrap 出来的环境都能签出 STS**，本条随之从「dev 独有」升级为「所有新环境可利用」。严重度不变，但排期理由变强了——正确的问法一直是「这次改动让原本无害的东西变得可利用了吗」 |

## IC-BUG-23 — 吊销不生效：token 仍可用，且重连会把状态刷回 online 🔴 P0 ✅ 已修（IC-1，PR #93）

| 字段 | 内容 |
|------|------|
| **根因** | 三处叠加：① `RevokeAgent` 只置 DB 状态 + 删 Redis 键 + 发事件，**从不调 `jwtSvc.RevokeToken`**；② `Connect` / `RefreshCredentials` / `pushCredentials` **都不查 agent 的 DB 状态**，拦截器只验签 + 黑名单；③ `Connect` 用**无条件**的 `UpdateAgentStatus(online)`，而 `MarkAgentOnlineIfOffline` 的 SQL 注释明写「must never resurrect terminal states such as 'revoked'」——`Connect` 恰恰在做这件事 |
| **精确位置** | `controlplane/internal/agent/manager.go` `RevokeAgent`；`controlplane/internal/grpcserver/handler.go` `Connect` / `RefreshCredentials`；`controlplane/internal/db/queries/agents.sql:60-70`（那条被绕过的约束） |
| **实测** | 把已连接 agent 在库里置为 `revoked` 后调 `RefreshCredentials{}`，**照常返回 STS 凭据**；重连后状态被刷回 `online`，UI 上看不出曾被吊销 |
| **后果** | `AGENT_TOKEN_TTL` 默认 **720h = 30 天**，吊销一个**被入侵的** agent 完全依赖它自愿执行 `handleRevokeCommand` 删本地 token——而被入侵的 agent 正是不会照做的那个。D-030 第八条「授权宽度是管理权限问题」所依赖的管理手段本身失效 |
| **修复** | ✅ **已随 IC-1 修**：新增 `Server.assertAgentUsable`，`Connect` 与 `RefreshCredentials` 入口查一次 `agents.status`，仅 `approved/online/offline` 放行；查不到 agent 行一律拒绝（fail-closed）。并把 `Connect` 的 online 写入换成条件 SQL `MarkAgentOnlineIfUsable`（`WHERE status IN ('approved','offline','online')`）——**不变式钉在 SQL 里而不是靠「同一函数里更早的一行」**，否则吊销恰好落在闸门与写入之间就会被这条无条件 UPDATE 撤销、此后闸门永久放行。**未做**按 jti 吊销 JWT——CP 只存 token 的 sha256、无法还原 jti，真要做需引入「按 agent 维度的令牌版本号」，成本远高于状态闸门 |
| **验收** | ✅ 单测覆盖（revoked 拒绝 + 三种可用状态放行 + 查库失败拒绝）；变异测试确认去掉闸门后用例失败 |
| **⚠️ 爆炸半径已扩大（2026-09-11）** | 本条在 IC-1 之前是「拿到 token 也没用」（STS 链路不通），IC-1 之后是「dev 独有」（只有 dev 那台手工建的 IAM 用户能签出 STS）。**PR #97 修好 IC-BUG-36 之后，任何按脚本 bootstrap 出来的环境都能签出 STS**，本条随之从「dev 独有」升级为「所有新环境可利用」。严重度不变，但排期理由变强了——正确的问法一直是「这次改动让原本无害的东西变得可利用了吗」 |

## IC-BUG-24 — `handleDryRunResult` 无归属校验 🟡 P2 ✅ 已修（IC-SEC-1，PR #94）

| 字段 | 内容 |
|------|------|
| **根因** | `handleAgentMessage` 里 `DryRunResult` 是**唯一不传 agentID** 的分支，按 body 里的 `rule_id` 投递进共享的 `dryRunStore` |
| **精确位置** | `controlplane/internal/grpcserver/handler.go` `handleAgentMessage` 的 `AgentMessage_DryRunResult` 分支 |
| **后果** | 任一已连接 agent 可对**别人的 `rule_id`** 投递伪造的试运行结果，管理员在 UI 上看到的预览是伪造的。只读、影响面小，但与 IC-BUG-22/23 是同一个模式：**凡是客户端指定资源 ID 的接口，都要问一句「这个资源是它的吗」** |
| **根因修正** | 初版把 `rule_id` 当成 `collection_rules` 的主键去查库——**错了**。它是 CP 为单次试运行 `uuid.New()` 生成的**临时关联 ID**（`agents.go:599`），从不入库，agent 只是原样回显。按 rule 查会让**每一次合法试运行都 fail-closed 被丢弃**，REST 30s 后返回 504，等于打死「试运行」功能 |
| **威胁模型修正** | 该 ID 是 CP 生成的不可猜随机值（能力型），攻击者需在 30s 窗口内猜中一个 UUIDv4，并非「任一 agent 都能对别人的 rule_id 投递」。真正的不变量是**「这个关联 ID 是不是发给你的」** |
| **修复** | ✅ **已修（IC-SEC-1，PR #94）**：归属绑在 store 上——`dryrun.Store.Register(reqID, agentID)` 记录收件人，`Deliver(reqID, agentID, result)` 比对后才投递并返回是否接受。零 DB 查询，且校验的是真正的不变量 |
| **验收** | ✅ agent A 对发给 B 的关联 ID 投递被丢弃并告警；**合法试运行仍能送达**（这条是初版缺的关键回归）；经 `handleAgentMessage` 的用例断言闸门拿到的是流上的 agentID |

## IC-BUG-25 — 吊销切不断已建立的流 🟠 P1 ✅ 已修（IC-SEC-1，PR #94）

| 字段 | 内容 |
|------|------|
| **根因** | `assertAgentUsable` 只在**建流时**跑一次（IC-1 加的闸门）。已建立的流不受任何约束：`AgentConn.CancelFunc` **全仓库无人调用**（唯一的 `Unregister` 是 `Connect` 自己的 defer），REST 的 `Revoke` 只发一条**协作式**命令；`handleAgentMessage` 的四个分支都没有闸门 |
| **精确位置** | `controlplane/internal/grpcserver/registry.go`（`CancelFunc` 无调用点）；`controlplane/internal/grpcserver/handler.go` `handleAgentMessage`；`controlplane/internal/agent/manager.go` `RevokeAgent` |
| **后果** | 被入侵的 agent 已连接 → 管理员吊销 → 它忽略 `Revoke` 命令、不断开。于是：①继续心跳刷新 `agent:online:<id>` 与 `last_seen_at`，**UI 上这个已吊销的 agent 一直显示在线，管理员没有任何手段把它踢下线**；②继续上报 `UploadResult`（IC-2a 之后就是攻击者可控地直接写 `file_entries`/`upload_logs`）；③继续响应 `ListDirectory` |
| **残留窗口（已接受）** | 手里已签发的 STS 会话在 ≤1h 内仍是整桶写。STS 会话本质上不可撤销（除非轮转 MinIO 父用户或加 deny policy），这一条**接受**，但必须在运维文档里写明「吊销不是即时的，最长一个 STS TTL」 |
| **根因修正** | 初版只加了 `Disconnect`（取消 `stream.Context()` 的子 context）就宣称「切断流」——**不成立**。接收循环阻塞在 `stream.Recv()`，它不观察那个 context；handler 永不返回 → defer `Unregister` 永不执行 → **goroutine 与 registry 条目永久泄漏**，`IsOnline` 恒为 true |
| **修复** | ✅ **已修（IC-SEC-1，PR #94）**：① registry 加 `Disconnect`，只 cancel、**不** `close(SendCh)`（所有权在 Connect 的 defer 上，重复关闭会 panic，变异测试实证）；② **`Connect` 的接收循环重构**——`Recv` 移入 goroutine 喂 channel，主循环 `select` 同时等 `ctx.Done()`，取消时 handler 真正 `return`（只有返回才终止 RPC，随后阻塞中的 Recv 出错退出，不泄漏）。**`ctx.Done()` 分支刻意不等发送 goroutine**：它只在空闲时观察 ctx，一旦停在 `stream.Send` 里就再也不写 `sendErr`，而 `Send` 阻塞与否由客户端读不读决定——等它会让 handler 以完全相同的形态泄漏（复审 MF-4，已用「客户端不读流」的用例钉住）；**`Recv` 出错分支同样不能等**——agent 可以「灌满流控窗口 + 半关闭」把 handler 钉在该分支之外，此后它根本观察不到 `ctx.Done()`，即 **agent 能把自己变成踢不掉的**（该行 master 就有，随本刀一并删掉，并用半关闭场景的用例钉住）；③ `Revoke` 发完协作式命令后无条件切流 |
| **备注（本刀未处理）** | `Revoke` 里先 `Send(RevokeCommand)` 再立刻 `Disconnect`，二者存在竞态：发送 goroutine 的 `select` 在 `ctx.Done()` 与 `SendCh` 同时就绪时随机取分支，协作式命令可能被丢弃，agent 因此不清理本地 token。影响很小（命令本就尽力而为，切流才是硬手段）。**已于 2026-09-10 的 M-2 类扫描升格为独立卡片 IC-BUG-32**，原「随 IC-2 顺手处理」的处置作废——一个已知实例埋在别的卡片注释里而没被当成一类去扫，正是 M-2 长期未被扫描的原因 |
| **验收** | ✅ bufconn 端到端用例：`Disconnect` 后客户端 `Recv` 返回 `PermissionDenied`（非阻塞），registry 条目被清空（证明 handler 已返回、defer 已跑）。变异验证：退回旧的阻塞 `Recv` 结构后该用例在 5s 超时处失败。**残留**：UI 在线状态靠 Redis 90s TTL 过期而非立即，`handleDirectoryListing` 不带 ctx——见下方备注 |

## IC-BUG-26 — `DeleteCollectionRule` 无归属约束 🟠 P1 ✅ 已修（IC-SEC-2，PR #109）

| 字段 | 内容 |
|------|------|
| **根因** | `DELETE FROM collection_rules WHERE id = $1`（`db/queries/rules.sql:58`）——**只按主键**。同一文件的 `UpdateCollectionRule`（`:54`）却是 `WHERE id = $1 AND agent_id = $14 AND org_id = $15`，说明这条约束是有意的，只是 DELETE 漏了 |
| **精确位置** | `controlplane/internal/db/queries/rules.sql:57-58`；调用方 `controlplane/internal/api/handler/agents.go`（`DeleteRule`） |
| **后果** | `DELETE /api/v1/agents/<A>/rules/<属于 B 的 rule_id>` 会删掉 **B 的**规则，然后把 cancel 命令发给 A——B 那边的采集静默停止，且路径里的 agent id 与实际受影响的 agent 不符，事后排查会指向错误的 agent。当前是单组织 + 管理员鉴权，所以是**越权面**而非直接可利用漏洞，但与 IC-BUG-24 是同一模式 |
| **修复** | DELETE 加 `AND agent_id = $2 AND org_id = $3`，`:execrows` 返回 0 时 handler 返回 404，与 Update 对齐；经 `make generate` |
| **归属（2026-09-10）** | 从 IC-2 ⑧ 移到 **IC-SEC-2**（与 IC-BUG-27/32 同刀；IC-BUG-28 已改判移入 IC-2a ⑧）。**不挡数据面可用**：单组织 + 管理员鉴权下是越权面而非可利用漏洞，不该混进 IC-2a 的上报链路 review |
| **验收** | 用 agent A 的路径删 B 的 rule 返回 404 且 B 的规则仍在；删自己的规则仍正常 |

## IC-BUG-27 — `handleDirectoryListing` 不校验归属 🟡 P2 ✅ 已修（IC-SEC-2，PR #109）

| 字段 | 内容 |
|------|------|
| **根因** | 该分支**拿到了** `agentID`，但只用于打日志，投递仍只按 body 里的 `request_id`（`grpcserver/handler.go` `handleDirectoryListing`）。IC-BUG-24 的卡片称 DryRunResult 是「唯一不传 agentID 的分支」——字面成立，但「传了不校验」是同一个洞 |
| **精确位置** | `controlplane/internal/grpcserver/handler.go` `handleDirectoryListing`；`controlplane/internal/dirstore/store.go` |
| **后果** | 任一已连接 agent 可对别人的 `request_id` 投递伪造的目录列表，管理员看到的是伪造内容。与 IC-BUG-24 同为「能力型随机 ID」，需在 30s 窗口内猜中 UUIDv4，实际可利用性低 |
| **修复** | 与 IC-BUG-24 同解：`dirstore.Store.Register(reqID, agentID)` + `Deliver(reqID, agentID, result)` 比对收件人。IC-SEC-1 已经把 `dryrun.Store` 改成这个形状，照抄即可 |
| **归属（2026-09-10）** | 从 IC-2 ⑨ 移到 **IC-SEC-2**（与 IC-BUG-26/32 同刀；IC-BUG-28 已改判移入 IC-2a ⑧）|
| **验收** | agent A 对发给 B 的 request_id 投递被丢弃并告警；合法目录列举仍能送达 |

## IC-BUG-28 — `registry.Register` 覆盖 map，重连时陈旧流会关掉新连接 🟠 P1 ✅ 已修（IC-2a ⑧）

| 字段 | 内容 |
|------|------|
| **根因** | `Register` 无条件 `r.conns[agentID] = conn`（`grpcserver/registry.go`）。同一 agent 重连时新条目覆盖旧条目，而**陈旧流最终返回时它的 defer `Unregister(agentID)` 关的是新连接的 `SendCh`** 并把新连接从 registry 删除 |
| **精确位置** | `controlplane/internal/grpcserver/registry.go` `Register` / `Unregister` |
| **实测（评审）** | `fresh conn SendCh closed by the STALE unregister: closed=true`、`IsOnline=false`，随后再 `Send` → `panic: send on closed channel` |
| **后果** | 网络抖动导致的重连即可触发：新连接被静默踢出 registry 且 `SendCh` 被关闭，此后规则下发/凭据推送全部失败；`Send` 在 RLock 之外发送、与 `Unregister` 的 `close` 并发还有同一崩溃窗口，而 `SyncRulesOnConnect` 路径上的 panic 在 gRPC handler goroutine 里**没有 recover** |
| **⚠️ 归属（2026-09-10 评审后修正：IC-SEC-2 → IC-2a ⑧）** | 初版判它「不挡数据面可用、单独成刀」——**错判**。理由没有回应一个事实：**IC-2a 把 `registry.Send` 从「每条连接几次」变成「每个文件一次」**（② 每处理完一次上报就回发 `Acknowledgement`）。三个已核实的条件叠起来是进程级崩溃：<br>① `Send` 在 **RLock 之外**写 channel（`registry.go:96-108`），`Unregister` 在写锁内 `close`（`:54-61`）——窗口真实存在；<br>② `Register` 按 key 覆盖 map（`:47-49`），陈旧流的 `defer Unregister`（`handler.go:66`）关掉的是**新**连接的 `SendCh`；<br>③ **CP 的 gRPC server 没有任何 recovery interceptor**（已 grep 全仓库确认：REST 侧有 `router.go:68 gin.Recovery()`，gRPC 侧没有）。<br>**失败场景**：网络抖动 → agent 重连 → 陈旧 handler 返回并关掉新连接的 `SendCh` → 新 handler 正为刚上传的文件发 ack（`handleUploadResult` 就在 Connect 的 handler goroutine 里）→ `panic: send on closed channel` → **整个 Control Plane 进程崩溃**。**上传越密集命中概率越高，而 IC-2a 的全部意义就是让上传变密集**——完全符合本 track 的同刀判据「这次改动让原本无害的东西变得有害了吗」，比 IC-BUG-29 更符合 |
| **⚠️ 前置：对着当前 master 验，不要照旧假设写** | IC-BUG-25 **已随 IC-SEC-1 合并**，评审当时说的「两件事宜一起处理」已经过时。当前 master 的事实是：**`Disconnect` 只 cancel、不 `close(SendCh)`**，`SendCh` 的所有权在 `Connect` 的 `defer Unregister` 上（`registry.go` 的 `Disconnect` 注释已写明这一点）。改 `Unregister` 时若顺手在 `Disconnect` 里也 close，就是重复关闭 panic——IC-SEC-1 的变异测试实证过 |
| **修复** | `Unregister` 改为按 conn 身份而非按 key 删除（比对指针/世代号，只在仍是自己那条时才 close + delete）；`Send` 改为在锁内取 conn 后用 `select` + 关闭标志，或改用 per-conn 的关闭同步 |
| **验收** | 同一 agent 快速重连后，旧流返回不影响新连接：`IsOnline` 仍为 true、`SendCh` 未关闭、后续 Send 成功；`-race` 下并发 Send/Unregister 无 panic |
| **✅ 已修（IC-2a ⑧，2026-09-11）** | `Unregister` 改为**按 conn 身份**删除（只在 registry 里仍是自己那条时才 close + delete），陈旧流返回不再动新连接。回归 `TestAgentRegistryReconnectWhileSending`：一个 goroutine 持续 `Send`、主 goroutine 重连 10,000 次，每次旧连接 `Unregister` 必须返回 false 且 `IsOnline` 必须为 true；`-race` 下 `-count=3` 无 panic

## IC-BUG-29 — `UploadResult.rule_id` 无归属校验 🟠 P1 ✅ 已修（IC-2a ⑦）

| 字段 | 内容 |
|------|------|
| **根因** | `HandleUploadResult` 直接 `uuid.Parse(result.GetRuleId())` 就用（`indexer.go:154-160`），**全程不校验该规则是否属于上报的 agent**——该文件里 `AgentID` 只出现在写入参数中（`:197`、`:233`），从未参与校验 |
| **精确位置** | `controlplane/internal/indexer/indexer.go:154-160`（取用）、`:167`（`loadRuleMetadata(ctx, orgID, ruleID)`）、`:198`/`:235`/`:495`（写入 `file_entries.rule_id` / `upload_logs` / `SourceRuleID`） |
| **后果** | 恶意或有缺陷的 agent 可以：①**把自己的上传记到别人的规则名下**，污染 `file_entries.rule_id` 与 `upload_logs` 的归因，事后排查会指向错误的采集器；②更糟的是 `loadRuleMetadata` 按这个 ID 加载 `file_type` / `static_tags` / `path_tag_map`——于是它能**借用任意规则的元数据声明给自己的文件打标**，直接污染 6c 受控标签体系（这些标签会进筛选器、进事件规则、进下游 ETL） |
| **可利用性** | **当前为零**——agent 从不上报 `UploadResult`（IC-BUG-2），这条路径是死代码。**IC-2a 把它变成索引主路径的那一刻起就成立**，与 IC-1 让 IC-BUG-22/23 变得可利用是同一个机制 |
| **修复** | 在 `HandleUploadResult` 里校验归属（`agentID` 已经是流上的可信身份，函数签名里就有）。**分支是三个，不是两个**——见下行 |
| **⚠️ 三分支** | 只写 `rule.AgentID == agentID` 不够。实际要处理 ①**规则不存在** ②**规则属于别的 agent** ③**合法**，且**不能让 `loadRuleMetadata` 查不到就默默走空 metadata**——那等于把 ① 静默当成「无规则来源」，正是这条缺陷的静默版本 |
| **① 的来源：队列与规则生命周期解耦（结构性，非缺陷）** | 三个已确认的事实：`stopRule` 只做 `sched.RemoveRule` + cancel ruleCtx（`agent/cmd/agent/main.go:159-167`），**从不触碰 `upload_tasks`**；`DequeuePending` 只按 `WHERE status = ?` 取（`queue.go:293`），**无 rule 过滤**；全仓库无「按 rule 删任务」语句（唯一的 `DELETE FROM upload_tasks` 是容量淘汰 `queue.go:277`）。**任务一旦入队，规则怎么变都不影响它被上传和上报**。于是有六条路径：<br>1. **队列滞留**——任务已入队、`CancelRule` 正常送达并停掉 watcher/cron，但队列照常排空。窗口 = 排空时间；叠加重试（`maxRetries=10`，退避 1/5/15/60min 封顶）可达数小时，大文件再叠加 IC-BUG-5 更久<br>2. **离线积压**——离线期间持续写本地队列（设计行为），期间规则被删，重连补传整批。窗口 = 断线时长<br>3. **IC-BUG-30**——断连期间删规则，重连后 agent 不知道规则没了，**持续产生新任务**。无界，直到进程重启<br>4. **重启残留**——SQLite 队列跨重启存活，规则却只从 `SyncRulesOnConnect` 来<br>5. **恶意/有缺陷的 agent** 伪造 rule_id（本卡片要防的那条）<br>6. **IC-BUG-26 自己制造的那条（评审补，最难堪的一条）**——`DeleteCollectionRule` 只按 `id` 删（`db/queries/rules.sql:58`），而 `DeleteRule` handler 把 cancel 发给 **URL 里的 agent**（`api/handler/agents.go:1026` 取 `agentID := c.Param("id")`，`:1041` 用它发 cancel）。于是 `DELETE /api/v1/agents/<A>/rules/<属于 B 的 rule>` 会删掉 B 的规则、把 cancel 发给 A——**B 全程在线、连接正常、没有任何断连窗口**，却永远收不到 cancel。这是**唯一一条在全在线稳态下无界产生**的路径<br>**只有第 3 条能被 IC-2b 消掉；第 6 条 IC-SEC-2 的 IC-BUG-26 只能消掉一半**（另一半是收件人错了，需要 `DeleteRule` 先从 DB 读回真实 `agent_id` 再发 cancel）。**1/2/4 是持久化队列 + 可变规则集的必然结果**——换句话说，**「规则不存在」是稳态下的正常情形，不是异常**：管理员每删一次规则，只要名下还有在途任务就会产生一批 |
| **✅ 定案（2026-09-10）：宽松——清空 `rule_id`，文件照常入索引** | **严格（整条拒绝）会让「删除一条规则」变成「静默丢弃若干已在 MinIO 里的文件的索引行」**。对象已经写进去了，拒绝入索引只是制造一批要等 IC-13 对账才发现的幽灵，而 L2 那时只能补回存在性、补不回 tags/sha256。一个日常管理动作不该有这种后果 |
| **⚠️ 告警分级** | ① 与 ② 的告警等级**必须分开**：① 是路径 1/2/4 的正常产物，per-file 告警就是 IC-BUG-21 里「5000 条 Warn 被运维关掉」的翻版，应按 `rule_id` 去重或降为 Info；**② 永远不合法，是唯一值得响的那一支** |
| **⚠️ 宽松的代价，须可见** | 走 ① 分支的文件拿不到 `loadRuleMetadata` 的规则声明——**永久丢失的是「规则声明的 `file_type` 覆盖」+ `static_tags` + `path_var` 标签**，规则已删，retag worker 也没有可回溯的声明。**注意不是「无类型」**：`indexer.go:333` 仍会走 glob `classifier.Classify` 兜底，文件类型按后缀正常判定（评审证伪，初版措辞过重）。这是接受的代价，但要让它可查（在 `source` 之外记一个「元数据缺失」标记），而不是当正常行写完了事 |
| **验收** | agent A 上报携带 B 的 rule_id → `file_entries.rule_id` 不被写成 B 的规则、`file_tags` 里不出现 B 规则声明的标签、日志有告警；A 用自己的 rule_id 上报一切正常 |
| **✅ 已修（IC-2a ⑦，2026-09-11）** | 三分支按定案落地：①**规则不存在**（稳态正常情形）→ 清空 `rule_id`、文件**照常入索引**、置 `meta_incomplete=true`、告警降噪；②**规则属于别的 agent** → 拒绝该 `rule_id`、不借用其标签声明、**这是唯一值得响的一支**；③合法 → 正常打标。单测 `controlplane/internal/indexer/observation_test.go` 的 `TestUploadRuleOwnership`


## IC-BUG-30 — 规则 cancel 无补偿通道，断连期间删掉的规则 agent 继续跑 🟠 P1 ✅ 已修（IC-2b，PR #103，快照形态）

| 字段 | 内容 |
|------|------|
| **根因** | 同步协议**只有增量推送，没有全集语义**。`DispatchRuleCancel` 在 agent 离线时直接 `return nil`（`dispatch.go:101-103`），而重连时的 `SyncRulesOnConnect` **只推 `status == active` 的规则**（`dispatch.go:130`），从不推 cancel。agent 侧 `stopRule` 有两个调用点——`applyRule` 开头（`agent/cmd/agent/main.go:170`）与 `CancelRule` 分支（`:238`），**没有一个来自「同步全集」**，没有「本次同步的全集之外的规则一律停掉」这条语义 |
| **精确位置** | `controlplane/internal/agent/dispatch.go:101-115`（离线即放弃）、`:129-132`（只推 active）；`agent/cmd/agent/main.go:159-167`（`stopRule`）、`:169-209`（`applyRule`） |
| **后果** | agent 断连期间（网络抖动 / CP 重启）管理员停用或删除一条规则 → cancel 命令被丢弃 → agent 重连后**继续按这条已经不存在的规则采集并上传**，且因 D-030 整桶 policy **传得上去**（不会被 403 挡）。DB 与 UI 上该规则已消失，运维没有任何线索。持续到 agent 进程重启为止——`rules` 表只写不读，重启后规则只从 `SyncRulesOnConnect` 来 |
| **与 IC-2a 的关系** | 上报活过来之后，这些上传会带着一个**已删除的 `rule_id`** 到达 `HandleUploadResult`，因此 IC-BUG-29 的归属校验必须处理三分支。**但注意归因**：那一支的根是「队列与规则生命周期解耦」（见 IC-BUG-29 卡片的五条路径），本条只是把它从「一次排空」放大成「无界产生」。**修好本条不会消掉那一支**，IC-2a ⑦ 仍必须独立处理 |
| **修复** | 两半，缺一不可：① **停用**：`SyncRulesOnConnect` 连 inactive 一起推——agent 的 `applyRule` 对 `Enabled == false` 已经会先 `stopRule` 再 return，复用既有分支即可；② **删除**：删掉的行已不在 `ListCollectionRulesByAgent` 的结果里，**推不出来**，必须给同步加全集语义（下发一条「本次同步的 `rule_id` 全集」，agent 停掉集合外的规则）或 CP 侧留 tombstone。推荐全集语义——proto 只增字段，不必引入软删除表 |
| **验收** | agent 与 CP 断连 → 删除一条规则、停用另一条 → 恢复连接 → 两条都不再产生上传，且 **agent 进程不重启**也成立；单测覆盖「全集里缺失的规则被停掉」 |
| **✅ 已修（IC-2b ③，D-033）** | **快照形态**：`ServerMessage` oneof 新增 `rules_sync = 17`（`RulesSyncCommand`），`SyncRulesOnConnect` 一次同步只发一条携带 DB 全部规则（active + inactive，不含已删除——「不含」正是删除半边语义）的快照；agent `applyRulesSnapshot` 原子替换规则集（集合外停掉，`Enabled==false` 走 `applyRule` 既有停用分支）。**为什么不是逐条 push + 全集 ID**：初版行为级验证 5/5 确定性失败——41 条消息经 32 缓冲，burst-vs-drain 结构性丢失 8 条 + 凭据（生产微秒级循环恒快于逐条 `stream.Send`），且与「快照失败即断连」组合对 >32 规则 agent 是无限重连循环。快照失败仍断连重连（单条消息失败罕见，安全），日志区分缓冲满 / 断连；快照超 gRPC 4MB 上限整条响式失败。单条增量 `DispatchRule`/`DispatchRuleCancel` 不变；**经 API 批量改动大量规则时 burst 会重现（本刀未修，待立卡）**。live：断连期间删除/停用规则，恢复后不重启 agent 不再上传（`TestIC2BLive` act 1）；40 条规则重连后 40 条全部生效（act 3） |

## IC-BUG-31 — `registry.Send` 队列满即静默丢弃，且 Connect 在消费者启动前入队 🟠 P1 ✅ 两半均已修（ack 半边 IC-2a / PR #98，结构半边 IC-2b / PR #103）

| 字段 | 内容 |
|------|------|
| **根因** | `AgentRegistry.Send` 是 `select { case conn.SendCh <- msg: ...; default: return false }`——**队满即丢**，`SendCh` cap 32（`registry.go:43`）。8 个调用点对 `false` 的处理清一色是 `logger.Warn` 后继续，无一重试或落 outbox；`DispatchRule` 更是在 `Send` 失败时仍 `return nil`，调用方连判断的机会都没有。叠加一个顺序问题：`Connect` 里 `SyncRulesOnConnect`（`handler.go:105`）与 `pushCredentials`（`:110`）都在**发送 goroutine 启动之前**（`:113`）入队，此时通道**没有任何消费者** |
| **精确位置** | `controlplane/internal/grpcserver/registry.go` `Send` 的 `default:` 分支、`:43`（`make(chan *agentv1.ServerMessage, 32)`）；`controlplane/internal/grpcserver/handler.go:105`（Sync）、`:111`（pushCredentials）、`:115`（发送 goroutine 才启动）；`controlplane/internal/agent/dispatch.go:94-97`（Send 失败仍 `return nil`） |
| **实测（静态推导）** | **恰好 32 条** active 规则时：规则全部进队，但紧随其后的 `pushCredentials` **被丢弃**；**≥33 条**时规则本身也开始丢（第 33 条起）|
| **后果** | ① **规则丢失是永久的**——agent 只在建流时拿规则，下次重连会以完全相同的方式再丢一次；② 凭据丢失可自愈，窗口 ≤1 分钟（agent 侧 1min tick 的刷新 goroutine，IC-1 ⑤ 已去掉 `sts == nil` 短路）；③ **IC-2a 引入 `Acknowledgement` 后，丢一个 ack 就有一个任务永久停在 `reported`、outbox 永不清空** |
| **修复** | 分两层：① **结构**——`Connect` 里把发送 goroutine 提到 `SyncRulesOnConnect` / `pushCredentials` **之前**启动（顺序调整，消除「无消费者时入队」）；② **语义**——接受 `Send` 仍是 best-effort，但每个消费方自带补偿：规则靠 IC-BUG-30 的全集同步，ack 靠 IC-2a 的重报超时。**不要试图把 `Send` 改成可靠投递**——那正是 M-2 的错误方向（把协作式机制当成强制手段）；可靠性应当由接收方的重试提供，而不是由发送方的保证提供 |
| **验收** | 给一个 agent 配 40 条 active 规则，重连后 40 条全部生效且凭据到达；单测覆盖「SendCh 满时调用方可观测到失败」（`DispatchRule` 不再吞掉） |
| **ack 半边已随 IC-2a ④ 关闭（2026-09-11）** | ack 仍走 best-effort 的 `registry.Send`（**没有**去把 `Send` 改成可靠——那正是 M-2 的错误方向），改法是 agent 侧 `reported` 超时回退重发；幂等由 `task_id` + `(bucket_id, storage_path)` + `observed_at` 三者保证。live 回归：代理**故意丢掉第一个 ack**，任务仍自愈完成（`upload_logs` 因此有 2 行，首报 + 重报）。**结构半边已随 IC-2b ④ 关闭（2026-09-11）**：`Connect` 的发送 goroutine 提前到 `SyncRulesOnConnect`/`pushCredentials` 之前启动（消除无消费者入队），`DispatchRule` 不再吞 `Send` 失败（返回错误给调用方）。行为级证据：40 条规则 + 凭据在旧形态下 5/5 确定性丢 8 条 + 凭据（恰好送达 32 条）→ 快照形态（IC-BUG-30 的 D-033）下 5/5 全部送达。ack 半边仍按 IC-2a ④ 的超时回退模型（`Send` 保持 best-effort）。**残留**：单次同步 1 条消息无压力，但经 API 批量改动大量规则时增量通道的 burst 会重现（未修，待立卡）；`registry.Send` 仍是 `select/default` 队满即丢，靠各消费方自带补偿

## IC-BUG-32 — `Revoke` 的 `Send` 与 `Disconnect` 存在竞态窗口，命令可能在切流前被丢弃 🟡 P2 ◐ 拆半（有界等待与 teardown 二态 ✅ IC-SEC-2 / 积压下送达保证 → 未排期）

| 字段 | 内容 |
|------|------|
| **根因** | `Revoke` 先 `registry.Send(RevokeCommand)` 入队，紧接着调 `registry.Disconnect` cancel 掉 context，二者之间没有任何同步 |
| **⚠️ 量级修正（2026-09-10 评审实测）** | 初版写「约半数丢失」——**证伪**。复刻 `handler.go:115-132` 的 select 结构 + `agents.go:401/410` 的调用序实测：发送 goroutine **已 park 在 select 上**（`SendCh` 空）时，channel 直接交接，`SendCh` 分支在 `Send` 返回前就已提交，随后的 `cancel()` 追不上——**20000 次 100% 送达**；只有 goroutine **不在 select** 时（正卡在前一条消息的 `stream.Send` 里，或尚未启动）两分支才同时就绪，此时 49.6%。**稳态下的空闲连接正是前者**，所以「约半数」不成立 |
| **真正的主窗口** | 不是 select 的随机选择，而是：`ctx.Done()` 让 `Connect` 的主循环 `return`、RPC 就此结束，**后续的 `stream.Send` 必然失败**。即命令是否送出取决于「发送 goroutine 有没有抢在 handler 返回之前把它写进流」——这是个时间赛跑，不是 50/50 的掷硬币 |
| **精确位置** | `controlplane/internal/api/handler/agents.go:439-460`（`Revoke` → `RevokeConn`）；`controlplane/internal/grpcserver/registry.go:401`（`SendSync`）、`:254`（`Stop`）（2026-10-27 更正：IC-SEC-2 后调用形态已变） |
| **后果** | 有限。切流是硬手段且已经生效（IC-SEC-1），协作式命令本就尽力而为。真实损失是**守规矩的 agent 收不到 `Revoke` 就不执行 `handleRevokeCommand`**，本地 token 留在磁盘上直到 30 天 TTL 到期。安全上不构成新暴露面——状态闸门（IC-BUG-23 修复）拦住重连，**且 PR #109 评审补上了中途竞态的另一半**（此前这句话说重了）：过首检但被吊销事务抢先的连接原先只被记一条 warning、会全功能存活到 STS 过期，现于 `MarkAgentOnlineIfUsable`=0 时立即 PermissionDenied（`TestServer_Connect_RevokedMidSetup_IsCutNotPersisted`） |
| **来源** | 原埋在 IC-BUG-25 的「备注（本刀未处理）」里，处置写的是「随 IC-2 顺手处理」。2026-09-10 的 M-2 类扫描把它升格为独立卡片 |
| **修复** | 让切流等一个**有界**的短窗：`Send` 之后不立刻 cancel，等发送 goroutine 确认写出（或固定等 ≤1s）再 `Disconnect`，超时则直接切。**上限必须是硬的**——绝不能无限等一个不读流的 agent，那会重蹈 IC-BUG-25 复审里 MF-4 的覆辙 |
| **验收** | bufconn 用例：正常 agent 被吊销时先收到 `RevokeCommand`、流随后才断；**不读流的 agent 在上限时间内仍被切断**（不因等待而挂住 handler） |
| **◐ 已关半边（IC-SEC-2，2026-09-14）** | `Send`→`Disconnect` 之间加 **1s 硬上限的有界等待**（`registry.SendSync`：入队即分配 FIFO 序号、发送 goroutine 写出确认才放行；等待零锁、队满即拒绝；等待者由 writerDone 关闭释放，writer 退出与「writer 尚未启动即注销」两条路径都覆盖（sync.Once，PR #109 复审 P2-4 补齐后一路径））；teardown 二态：确认→`registry.Stop` 正常收尾（不 cancel、不 RST 在途写）、超时→`Disconnect` 强制切。「切流 regardless」语义保持。**空闲路径**（writer park 在 select、无积压——稳态常态）命令先于断流送达，确定性成立并有契约测试（`TestRevoke_IdlePath_DeliversCommandBeforeStreamEnd`，-count=50）；不读流的 agent 在上限内被切断（`TestRevoke_NonReadingAgent_StillCutWithinCap`，-count=50）、等待者在 writer 退出或 writer 未启动即注销两条路径上都被及时释放（`TestSendSync_WaiterReleasedWhenWriterStops` / `TestSendSync_WaiterReleasedWhenWriterNeverStarted`，各 -count=50）；handler 级分支守卫（确认→Stop / 超时→Disconnect、上限恒 1s）变异可红 |
| **◐ 未关半边（拆半，未排期）** | **积压下服务端无法保证「命令先于断流送达」**。根因（2026-09-14 复核实证）：`stream.Send` 返回=帧**入队**而非上 wire，服务端没有等待 flush 的 API，流收尾也不等对端开窗——未 flush 的排队帧（含命令）在收尾时被丢弃。同一钉住 harness 实测：Send+立即 Disconnect ~50%、graceful 收尾 ~45%，无实质改善；双向字节捕获证明服务端 wire 顺序正确、客户端 transport 收齐全部字节、应用只见 1/4 条（bufconn 上「未读积压 + trailers」另有客户端 transport 丢弃缓冲帧的角点）。**关闭路径=agent 对 RevokeCommand 的应用层 ACK + CP 有界等待、超时回退强制切断，跨 proto/agent/CP 三端，不属于 IC-SEC-2（`agent/` 另有归属），未排期**。空闲路径契约与积压路径诚实口径分别由 `TestRevoke_IdlePath_*` 与 `TestRevoke_Backlog_HardCapAndCut`（送达仅记日志、明示尽力而为、不断言）钉住 |
| **B 重判（2026-10-27）** | **不挡试点** — 只影响协作式 RevokeCommand 在积压下的送达：切流（Disconnect）硬手段已生效、状态闸门拦重连（IC-BUG-23 修复），漏投的只是本地 token 清理（最多留到 30 天 TTL），安全边界不破；空闲路径（稳态常态）确定性送达有契约测试钉住。证据：`registry.go:186,401`、`agents.go:439-460` |

## IC-BUG-33 — 失败的上报仍写 `file_entries` 行，制造反向幽灵 🟠 P1 ✅ 已修（IC-2a ⑥）

| 字段 | 内容 |
|------|------|
| **根因** | `HandleUploadResult` **无论 `success` 与否都调 `UpsertFileEntry`**（`indexer.go:194-210`），只把 `status` 置为 `failed`；只有 NATS 事件被 `:251` 的 `result.GetSuccess()` 抑制。于是「上传失败」与「上传成功」在 `file_entries` 里的差别仅是一个 `status` 列 |
| **精确位置** | `controlplane/internal/indexer/indexer.go:194-210`（无条件 upsert）、`:251`（事件才判 success） |
| **可利用性 / 触发条件** | **当前为零**——agent 从不上报（IC-BUG-2），这条路径是死代码。**IC-2a ⑥ 让「重试耗尽以 `success=false` 上报」成为常规行为的那一刻起就成立**，与 IC-BUG-29 同一个机制 |
| **后果** | MinIO 里没有对象，`file_entries` 里却有行。这是 IC-6 `object_keys` 与 IC-13 L2 分片对账的**反向幽灵**（DB 有、对象无）——L3 幽灵清理找的是「DB 有而对象无」，这些行会被当成真幽灵反复核实、浪费对账预算；若清理逻辑真删了它们，又会把「上传失败」这个运维信号一并抹掉 |
| **✅ 定案（2026-09-10）：`success=false` 时不写 `file_entries`，只写 `upload_logs`** | 归 **IC-2a ⑥**。定案理由**不是「更简洁」，而是另一个选项有损坏真实数据的分支**——见下行 |
| **为什么不选「照写 + 对账排除 `status='failed'`」** | ① upsert 的 `DO UPDATE` **无条件覆盖 `status`**（IC-BUG-8 的同一条 SQL）。于是「某路径已成功上传（行是 `completed`、MinIO 里对象好好的）→ 后来同路径重传失败」会把**那行活着的对象标成 `failed`**——这比反向幽灵更糟，是把真实存在的对象标成失败。**且不止 `status`**：失败上报里 `sha256` / `etag` / `content_type` 都是空串，经 `Valid: x != ""`（`indexer.go:203-206`）落成 NULL，会把这行活对象的校验和一并抹掉（评审复核时补强）；② 那个过滤条件要被记住的地方不止两处：IC-6 `object_keys` 回填、IC-13 L2 分片扫描、L3 幽灵清理，**以及 IC-7 的 Dashboard 统计**（`COUNT(*)`/`SUM(size_bytes)` 会把失败上传算进「总文件数」与「总存储量」）。把不变式换成一个必须被记住的隐性契约，代价太高 |
| **实现细节** | `CreateUploadLog` 现传 `FileEntryID: {fileEntry.ID, Valid: true}`（`indexer.go:234`），跳过 upsert 后没有该 ID——置 `Valid: false` 即可，`upload_logs.file_entry_id` 可空（`REFERENCES file_entries(id)`，无 NOT NULL）|
| **连带改动** | 摘掉 Files 页的「失败」筛选项（`webui/src/pages/Files/index.tsx:37`）——它将永远返回空；`file_status` 枚举里的 `failed` 成为死值（**不删枚举**，迁移只追加）。失败信号统一走已有的 Logs 页 / `upload_logs`，那张表才有 `error_message` / `retry_count` / `started_at` / `finished_at`，本就是为此建的 |
| **保住的不变式** | **`file_entries` 一行 = MinIO 里一个对象**。IC-6 的 `object_keys` 回填与 IC-13 的 L2/L3 全都白捡这个前提，不必记任何过滤条件 |
| **验收** | 制造一个不可达的 MinIO，任务重试耗尽后：`upload_logs` 有失败行；`file_entries` 或无该行、或该行被对账显式排除（按选定方案二选一断言） |
| **✅ 已修（IC-2a ⑥，2026-09-11）** | 失败上报**只写 `upload_logs`**（`FileEntryID` 置 `Valid:false`），不再 upsert `file_entries`——原实现的 `DO UPDATE` 会无条件覆盖 `status`，把「已成功上传、后来重传失败」的**活对象标成 `failed`**。连带摘掉 Files 页的「失败」筛选项，失败信号统一走 Logs 页 / `upload_logs`（那张表才有 `error_message`/`retry_count`）。单测断言「失败上报时 `UpsertFileEntry` 调用数为 0」

## IC-BUG-34 — agent 重启后 `running` 态任务永久孤儿 🟠 P1 ✅ 已修（IC-5，PR #100）

| 字段 | 内容 |
|------|------|
| **根因** | `DequeuePending` 把任务从 `pending` 置为 `running`（`queue.go:292-319`），但**启动时没有任何 `running → pending` 的复位**，且 `DequeuePending` 只取 `pending`（`:300`）。`upload_tasks` 是持久化的，进程重启后这些行原样留在 `running` |
| **精确位置** | `agent/internal/queue/queue.go:292-319`（置 running）、`:300`（只取 pending）；全文件无复位语句 |
| **后果** | agent 崩溃 / 被 kill / 正常重启时正在上传的任务**永久卡死**：不会被重新 dequeue（状态不是 pending），也不会被上报（IC-2a 之后同样够不着）。文件既没进 MinIO 也没进索引，且**没有任何信号**——`CountActive` 会把它算进队列深度，心跳里的 `queue_depth` 只会显示一个不下降的数字 |
| **与 IC-2a 的关系** | IC-2a 引入 `reported` 后会**多一个同类终态**：ack 丢失 + 进程重启 = 卡在 `reported` 的孤儿。IC-2a ④ 的重报超时若只在内存里计时，重启后同样失效——**复位必须落在启动路径上，不能只靠运行时定时器** |
| **修复** | agent 启动时（`Queue` 初始化后、executor 启动前）把 `running` 复位为 `pending`；IC-2a 落地后 `reported` 同样需要复位或纳入重报超时的持久化判据。注意与 IC-3 的续传落盘协同——复位后应保留 `upload_id` / `completed_parts` 以便续传而非重传 |
| **验收** | 上传中途 kill agent，重启后该任务被重新 dequeue 并完成（日志可见）；`queue_depth` 能回落到 0 |

---

## IC-BUG-35 — `init-minio.sh` 的 CP 服务账号 access key 超长，全新环境 bootstrap 必失败 🟠 P1 ✅ 已修（PR #97）

| 字段 | 内容 |
|------|------|
| **根因** | `CP_ADMIN_ACCESS_KEY` 默认值 `cpAdmin00000000000000` 是 **21 字符**，而 MinIO 的 access key 上限是 **20 字符**。`mc admin user svcacct add` 因此直接失败，而脚本的错误分支只放行 `already exists`，其余一律 `exit 1` |
| **精确位置** | `deploy/scripts/init-minio.sh:33`（默认值）、`:101-113`（第 4 步创建服务账号 + 错误分支） |
| **实测（2026-09-10，dev）** | `mc admin user svcacct add --access-key cpAdmin00000000000000 …` → `The access key is invalid. (access key length should be between 3 and 20).`。dev 环境里实际存在的是手工建的 `cpadmin000000000000`（19 字符），与脚本默认值不一致；`docker-compose.dev.yml` 用的是 `minio/minio:latest`（当前 `RELEASE.2025-09-07T16-13-09Z`） |
| **后果** | **按文档做全新 bootstrap 会在第 4 步中止**——CP 拿不到能用的 MinIO 凭据，所有预签名下载返回 500（`The Access Key Id you provided does not exist in our records`）。dev 环境长期靠手工建的账号绕过，所以没人撞见 |
| **发现路径** | IC-2c 的 live 验收（预签名下载）在 dev 上 500，追下去发现本地 `deploy/config/controlplane.env`（未跟踪，`.gitignore:167` 忽略整个 `deploy/config/`）里的 key 也是这个 21 字符的值，MinIO 侧根本不可能存在。**该本地文件已于同日改为 19 字符的 `cpAdmin000000000000` 好让验收跑起来**，所以现在照着它复现不出来了——仓库里仍然错的是 `init-minio.sh:33` |
| **修复** | 把默认值改成 ≤20 字符（如 `cpAdmin000000000000`），并在脚本里对长度做前置校验 + 明确报错；同步更新脚本头部注释与部署文档里的示例值（**⚠️ 原文写的 `init-minio.sh:17` / `:33` 两处行号在 PR #97 之后已失效，现在分别是 `:24` 与 `:43`**）。**不存在 `deploy/config/controlplane.env.example`**（`deploy/config/` 整个被 gitignore），仓库里仅 `init-minio.sh:17` 与 `:33` 两处出现该值。**注意这会改变已部署环境的凭据**，需在变更说明里写清 |
| **验收** | 干净的 MinIO 容器上从头跑一遍 `init-minio.sh` 全程 exit 0；CP 用脚本产出的凭据能成功签发预签名下载 URL 并取回对象 |
| **归属** | 未排期。与 IC 主线正交（不影响写入准入/一致性），但**挡着任何人复现 live 验收**，宜与 IC-4（同样要动 `init-minio.sh`）合并处理 |
| **✅ 已修（PR #97，2026-09-11）** | 与 IC-BUG-36 同刀修掉：默认值改为 19 字符，并加了 access(3–20)/secret(8–40) 的**前置**长度校验（在任何集群变更之前退出） |
| **⚠️ 关闭时必须带上的限定** | **「20 字符上限」只对 service account 成立。** 2026-09-11 实测（同镜像）：`mc admin user add` 收下 21 字符 access key 并能正常 `AssumeRole` + 预签名 GET；`mc admin user svcacct add` 才报 `access key length should be between 3 and 20`。**改用真实 IAM 用户之后，本条的根因描述已不再适用**——脚本保留 3–20 校验是**主动收敛到两种账号形态的公共窗口**（便于互换），不是 MinIO 的要求。若将来有人拿「MinIO 限制 20 字符」当依据做别的决定，那是从这张卡片误读出去的 |

---

## IC-BUG-36 — CP 凭据是 service account，MinIO 不允许其 AssumeRole，全新环境 STS 必然失败 🔴 P0 ✅ 已修（PR #97）

| 字段 | 内容 |
|------|------|
| **根因** | `init-minio.sh` 第 4 步用 `mc admin user svcacct add … "${MINIO_ROOT_USER}"` 把 Control Plane 的凭据建成 **root 的 service account**。而 MinIO 的 STS `AssumeRole` **只接受真实 IAM 用户的 access key**，service account（派生凭据）调用一律 `Access Denied`。于是 CP 用这套凭据永远签不出 STS 凭据 |
| **精确位置** | `deploy/scripts/init-minio.sh:102-104`（`svcacct add`）；消费方 `controlplane/internal/storage/sts.go:92-107`（`credentials.STSAssumeRole`） |
| **实测（2026-09-10，dev，四路探针）** | 直接对 `http://localhost:9000` 打 `STSAssumeRole`：`svcacct + roleARN` → **Access Denied**；`svcacct + 空 roleARN` → **Access Denied**；`root + 空 roleARN` → **OK**；`root + roleARN` → **OK**。即失败与 `MINIO_ROLE_ARN` 无关，**只取决于调用方是不是 service account** |
| **后果** | **任何人从头 bootstrap 出来的环境，Agent 数据面都跑不通**：`Connect` 时 `pushCredentials` 报 `sts: get credentials: Access Denied.`（`grpcserver/handler.go:382`），agent 拿不到凭据 → 不上传 → 不上报。IC-2a 的 live 验收第一条（`agent_id`/`rule_id`/`sha256` 非空）**对所有人都执行不了** |
| **与 IC-1 的关系** | **IC-1（PR #93）声称「STS 链路接通、live-e2e 通过」与本条冲突**，二者不可能同时为真。尚未查实是「当时用的是真实 IAM 用户、后来被换成 svcacct」还是「当时的验收没真正走到 AssumeRole」。**恢复 IC-2a 前必须先查实**——若是前者，说明 dev 环境凭据在 2026-09-10 为修预签名下载（见 IC-BUG-35）时被改坏 |
| **修复** | CP 凭据改为 `mc admin user add` 建的**真实 IAM 用户**并 attach 一个既能签预签名 URL、又能 AssumeRole 的 policy；`init-minio.sh` 相应改写并在脚本里断言「该 key 能成功 AssumeRole」。**与 IC-BUG-35 同一处代码，应合并修复** |
| **验收** | 干净 MinIO 上跑完 `init-minio.sh`，用脚本产出的凭据成功 `AssumeRole` 拿到临时凭据；CP 启动后 agent `Connect` 能收到 `Credentials`，且预签名下载仍然可用（两个能力不能顾此失彼） |
| **归属** | 未排期，但**挡着 IC-2a 的 live 验收**，是恢复 IC-2a 的第一件事 |
| **✅ 已修（PR #97，2026-09-11）** | CP 凭据改为 `mc admin user add` 建的**真实 IAM 用户** + 具名最小权限 policy `fileagent-controlplane`（只含 `CreateBucket` / `GetObject` 与可委派给 STS session 的四个写入 Action，每条都指得到一处调用点；**不用 `readwrite`/`consoleAdmin`**）。脚本另加 access(3–20)/secret(8–40) 前置长度校验（顺带修掉 IC-BUG-35）、凭据轮换 WARNING、以及**用刚产出的凭据实跑一次 `AssumeRole` + 预签名 GET 的自断言**——「脚本跑完 ≠ 环境可用」这个坑从此会当场报错。干净容器上两次 bootstrap 均 exit 0；负向对照（老的 svcacct 形状）仍 `Access Denied`，证明修的是真因 |
| **与 IC-1 的冲突已查实** | 二者都为真，只是不在同一时刻：dev MinIO 上存在一个**手工建的真实 IAM 用户 `cpagentuser`**（policy=`readwrite`），IC-1 的 live-e2e 当时用的是它；2026-09-10 为修预签名下载（IC-BUG-35）把 dev 的 CP 凭据换成 svcacct，STS 于是被换坏。**即「IC-1 当时为真，后来被换坏」，不是验收造假**。`init-minio.sh` 自 PR #4 起从未被改过（`git log` 只有一条），所以「全新环境跑不通」这一条从第一天就成立 |
| **顺带修好的三处 bootstrap 断点** | 验收「干净 MinIO 上从零跑完 exit 0」一跑就撞出三处历史腐烂，不修则脚本根本跑不完：① lifecycle 仍用旧 XML 格式，当前 `mc ilm import` 只吃 JSON；② `mc event add --event "s3:ObjectCreated:*,s3:ObjectRemoved:*"` 被当前 mc 直接拒（`Invalid arguments`），改用 `put,delete`——**等价性实测过**，`mc event list --json` 回读为 `["s3:ObjectCreated:*","s3:ObjectRemoved:*"]`，且 `--ignore-existing` 重复执行不产生第二条规则；③ `mc admin service restart --quiet` 会起 TTY UI，改 `--json` |

---

## IC-BUG-37 — watcher 的 fsnotify 分支没有初始扫描，规则指向的既有文件永不被采集 🟠 P1 ✅ 已修（IC-5，PR #100）

| 字段 | 内容 |
|------|------|
| **根因** | `Watcher.Start` 的 fsnotify 分支（`agent/internal/watcher/watcher.go:82-99`）只做 `addWatchPaths` 然后进事件循环，**全程没有一次初始扫描**；而 polling 回退分支 `runPolling`（`:220-280`）进循环之前明明白白做了一次 `Initial scan`（`:227`） |
| **精确位置** | `agent/internal/watcher/watcher.go:82-99`（fsnotify 分支，无初始扫描）、`:227`（polling 分支的初始扫描） |
| **后果** | **同一条 watch 规则在两台机器上行为不同**：fsnotify 可用时不采集 `base_path` 里的既有文件，fsnotify 不可用而回退轮询时却会采集。真实场景就是「管理员把规则指向一个已经装满文件的目录，然后什么都没发生」，且没有任何日志说明为什么 |
| **发现路径** | IC-2a 的 live 验收（2026-09-11）：用例在启动 agent **之前**写入刺激文件，任务从未入队（`queue.db` 的 `upload_tasks` 计数为 0），agent 日志只有 `watcher: fsnotify started` 之后的心跳。本刀按协调者要求**只改测试**（改为等 `fsnotify started` 出现后再写文件，并在用例里注明原因指向本卡片），**不动 watcher** |
| **修复** | fsnotify 分支在 `addWatchPaths` 之后、进事件循环之前补一次与 `runPolling` 等价的初始扫描（复用同一段 walk 逻辑，避免两条路径再次漂移）。**注意与 IC-BUG-10 的耦合**：初始扫描依赖 `IsProcessed` 判重，而 `IsProcessed` 当前忽略 mtime/size——两条一起修才不会「第一次扫完之后文件改了也再不采集」 |
| **验收** | 规则的 `base_path` 里**先放**若干文件再启动 agent（或先启动 agent 再下发规则），这些既有文件必须被采集上传；同一场景在强制走 polling 回退时结果一致 |
| **归属** | 未排期。归 **IC-5（采集正确性）**，与 IC-BUG-10 同族且应同刀 |

## IC-BUG-38 — agent 的 `log.output` / `max_size_mb` / `max_backups` 收了不用 🟡 P2

| 字段 | 内容 |
|------|------|
| **根因** | `agent/cmd/agent/main.go:69` 只把 `cfg.Log.Level` 传给 `buildLogger`，`cfg.Log.Output` / `MaxSizeMB` / `MaxBackups` 三个字段**解析了、有默认值、有校验、写进了文档，就是没有任何消费方** |
| **精确位置** | `agent/internal/config/config.go:85-90`（三字段定义）；`agent/cmd/agent/main.go:71`（唯一消费点，只用了 Level）（2026-10-27 更正行号） |
| **后果** | agent 日志永远只落 stdout/stderr：配了 `output = "/var/log/fileagent/agent.log"` 也不会有那个文件，更没有轮转。**部署形态下等于没有日志留存**——出事之后回溯全靠 systemd/docker 的 stdout 捕获，而 `max_size_mb`/`max_backups` 这两个「配了会安心」的旋钮完全是摆设 |
| **发现路径** | IC-2a 的 live 验收（2026-09-11）：用例给 agent 配了 `[log] output=…/agent.json.log`，跑完发现该文件根本不存在，日志全在进程 stdout 重定向的文件里 |
| **修复** | 用 `lumberjack` 之类的轮转 writer 接上三个字段（`output` 为空或为 `stdout` 时保持现状）；或者**反过来删掉这三个字段**并同步文档——**但不要保持现状**，「配了不生效」比「没有这个功能」更坏 |
| **验收** | 配 `output` 指向一个文件后重启 agent，日志写进该文件；写满 `max_size_mb` 后发生轮转且保留 `max_backups` 份 |
| **归属** | 未排期。属「参数收了不用」类（与 IC-BUG-5/11 同类，本条是第三个实例——见上方「缺陷模式」一节） |
| **B 重判（2026-10-27）** | **不挡试点** — agent 侧运维便利性问题，与后端无关；stdout 由容器/systemd 捕获，试点运维文档写明日志收集路径即可兜底（B7 文档项顺带覆盖）。证据：`main.go:71`、`config.go:85-90` |


## IC-BUG-39 — 脚本硬编码的 session policy 与 `storage/policy.go` 无联动 🟡 P2 ✅ 已修（IC-3，PR #105）

| 字段 | 内容 |
|------|------|
| **根因** | `deploy/scripts/init-minio.sh` 的自断言里硬编码了一份 STS session policy（`STS_SESSION_POLICY`），用来验证 CP 的父 policy 够宽、能委派 agent 需要的写入权限。但这份 JSON 与真正签发时用的 `controlplane/internal/storage/policy.go`（`bucketActions` / `objectActions`）**是两份各写各的文本，没有任何机制保证一致** |
| **精确位置** | `deploy/scripts/init-minio.sh` 的 `STS_SESSION_POLICY`；`controlplane/internal/storage/policy.go:43-45,54-57` |
| **现状** | **当前两者逐字一致**（PR #97 的 code review 比对过），所以今天没有症状 |
| **后果** | 将来 `policy.go` 加一个 Action（IC-3 / IC-8 都可能要加），父 policy 不同步就会在**交集处被静默削掉**——脚本的自断言用的是旧的 session policy，照样全绿，而真实 agent 拿到的会话缺那条权限。症状是 agent 侧莫名 Access Denied，离根因隔着一个仓库目录 |
| **修复** | 加交叉引用注释是最低限度；更好的做法是写一个 Go 测试，把脚本里那段 JSON 解出来与 `BuildSessionPolicy` 的输出比对，不一致即红 |
| **验收** | 故意给 `policy.go` 加一个 Action 而不改脚本 → 必须有东西变红 |
| **归属** | 未排期。宜与 IC-3 或 IC-8（下一次要动 policy 的刀）同刀 |
| **✅ 已修（IC-3，PR #105，2026-09-12）** | 新增 `controlplane/internal/storage/policy_script_test.go`：解出脚本里的 `STS_SESSION_POLICY` JSON 与 `BuildSessionPolicy`（对脚本钉定的同一 bucket `data-sensor`）逐文档比对（`TestSessionPolicyMatchesInitScript` + 逐 statement 的 Action 集合断言 `TestSessionPolicyActionSetsMatch`）。反向变异已自验：给 `objectActions` 加 `s3:GetObject` 而不改脚本 → `go build` 通过且两条用例红；还原后 5/5 稳定绿。本刀未改 `policy.go`（IC-1 已把 `AbortMultipartUpload` 放进 `objectActions`），脚本无需同步 |

## IC-BUG-40 — CP 启动不校验 MinIO 凭据，故障延后到 agent 侧才爆 🟠 P1 ✅ 已修（#142）

| 字段 | 内容 |
|------|------|
| **根因** | `controlplane/cmd/server/main.go:209-222` 构造 MinIO 客户端时只调 `miniogo.New`——那是纯本地构造，**不发任何网络请求**。凭据是错的、账号被删了、secret 被轮换过，CP 都会照常启动并报告健康 |
| **后果** | 故障延后且移位：预签名下载要等有人点下载才 500；STS 要等 agent 连上来才 `Access Denied`；**若 STS 会话已签发，还要再等 ≤1h 会话过期才开始失败**。报错点在 agent 侧，离根因隔了一小时和两个进程。IC-BUG-36 当初难查、以及 PR #97 评审发现的「重跑脚本静默换密」之所以危险，都有这条在放大 |
| **修复** | 启动时做一次轻量探活并 fail-fast（例如对配置的 bucket 调一次 `BucketExists`，或直接签一次 STS）。**注意别把 CP 的启动硬绑在 MinIO 可用性上**——探活失败应该是「响亮地记录 + 健康检查置为降级」还是「拒绝启动」，需要拍一下；倾向后者，理由是凭据错配属于配置错误，不是可恢复的依赖抖动 |
| **验收** | 把 `MINIO_SECRET_KEY` 改错启动 CP → 启动阶段就明确报错，而不是健康启动后在下载/上传时才暴露 |
| **归属** | 未排期。发现于 PR #97 的 code review |
| **B 重判（2026-10-27）** | **挡试点**（返工 1 修订） — init 三项自检验证的是 `SW_CP_*`（`init-seaweedfs.sh:237-323`），CP 运行时读的是独立的 `MINIO_*`（`config.go:154,158,168`），两者仅在 smoke 路径显式桥接（`smoke.sh:207-227`）——凭据/端点/role 配错或轮换遗漏时 CP 照常健康启动，STS/下载在 agent 与用户侧才失败，正是本条要防的「故障延后 + 隔进程排障」。**B7 必修**：CP 启动时用实际生效配置做一次凭据/端点/STS 自检，失败即拒绝启动或显式告警（机制留给实现那一刀，本 PR 不定）。证据：`main.go:209,219`（miniogo.New 纯本地构造）；CP 凭据实际由 `deploy/seaweedfs/s3.json.tpl:12-20` 渲染（原判定误写 iam.json，2026-10-27 更正） |
| **✅ 修复记录（#142，分支 `fix/b7-ic-bug-40-cp-startup-selfcheck`）** | 新包 `controlplane/internal/storage/startupcheck`（`main.go` 只调用）：**自检内容** = ① 用 CP 的 S3 身份对 `data-sensor` 桶做一次 `ListBucketMultipartUploads`（两后端 CP policy 交集里唯一无副作用的读操作，验证 endpoint 连通 + 凭据有效；桶不存在仍算身份有效——返工 1 已实测两后端均**先鉴权后查桶**：错 secret + 不存在的桶返回 `SignatureDoesNotMatch` 而非 `NoSuchBucket`，凭据错误不会被误判为通过；桶名是探测目标而非业务断言，`data-sensor` 由 bootstrap 保证存在，故不设配置项）；② 用 `MINIO_ROLE_ARN` 真实签一次 STS `AssumeRole`，凭据直接丢弃不缓存不打日志。**失败语义**（产品 2026-11-06 拍板 + 实现细化）：自检在 CP 开始监听后的后台 goroutine 里跑（`init-minio.sh` 初始化时要拨 CP webhook，阻塞式会死锁全新部署）；任何失败（含鉴权类）在 `MINIO_STARTUP_CHECK_TIMEOUT`（新 env，默认 120s，已进 `.env.example`，`config.Validate` 拒绝非正值）内退避重试，窗口耗尽打出完整诊断（检查项 / endpoint / access key id（仅 id）/ 原始错误 / 修复提示；绝不打 secret）后走正常关停路径非零退出（返工 1 修正：goroutine 只投递失败，编排函数 select 后非阻塞 tie-break，失败与 SIGTERM 同时就绪时**确定性**走失败分支——裸 select 随机选分支曾可能以 0 退出吞掉失败；退出用 `run() int` + Error 日志而非 `zap.Fatal`——Fatal 会 `os.Exit` 跳过关停与 defer；守护测试 `DeterministicUnderRace` 循环 200 轮，去 tie-break 变异 round 1 即红）；`/healthz` 窗口内保持 200。**不探 `MINIO_PUBLIC_ENDPOINT`**（D-024 拆分端点下 CP 网络可能本就不可达）。**已知盲区**：MinIO 的 STS 不校验 RoleArn（任意 ARN 都签发成功，live 实测），“role 配错”只能在 SeaweedFS 上检出（报 `AccessDenied`）；STS 时长取 minio-go 库默认 3600（两后端最小 900，但库会把 ≤3600 改写为 3600）。错误分类：S3 非 5xx 响应 = 鉴权/配置类，5xx 与传输错误 = 网络类（窗口内重试）。单元测试 94.9%（mock，含鉴权失败重试调用计数 / 窗口耗尽 / context 取消 / 日志不含 secret），接线守护 AST 测试防「不调用自检」回归；变异 a/b/c 均红。Live 验证：两后端错误 secret/错误 role 均窗口耗尽非零退出带诊断日志；存储晚于 CP 启动时窗口内自检通过；两后端 smoke 十二环全绿 |

## IC-BUG-41 — `init-minio.sh` 把 secret 放进命令行 argv 🟡 P2

| 字段 | 内容 |
|------|------|
| **根因** | `mc admin user add ALIAS AK SK`、`mc alias set … SK`、`curl --user "AK:SK"` 三处都把 secret 作为 argv 传递，执行期间同机任意用户 `ps -ef` 可见 |
| **精确位置** | `deploy/scripts/init-minio.sh` 的 IAM 用户创建、临时 alias 创建、AssumeRole 自检三处 |
| **后果** | 仅在脚本执行的几秒窗口内可见，且通常在运维自己的机器/跳板机上执行，实际风险低。但这是**部署脚本里唯一一处凭据以明文出现在进程表**的地方 |
| **修复** | `mc` 支持从环境变量读凭据（`MC_HOST_<alias>`），curl 支持 `--netrc-file`；两者都能把 secret 移出 argv。改动不大但要小心别把 secret 写进会残留的文件 |
| **同类卫生问题** | `mc share download` 每跑一次会在 `~/.mc/share/downloads.json` 留一条 `.init-check` 的预签名记录，脚本的 `cleanup()` 不清理。不含 secret、5 分钟过期，属同一类卫生问题，宜一并处理 |
| **归属** | 未排期。发现于 PR #97 的 code review |
| **B 重判（2026-10-27）** | **MinIO 专属** — 三处 argv 明文都在 `init-minio.sh`；SeaweedFS 渲染器经环境变量注密（`render-seaweedfs-configs.sh:120-148`，python3 读 env，secret 不进 argv），无对应物——但 `init-seaweedfs.sh` 有同类新问题，已另立 **IC-BUG-57**（不偷换本卡含义）。**不关闭**（MinIO 过渡期仍是默认后端）；MinIO 适配器退役时随之关闭。证据：`init-minio.sh` 的 IAM 用户创建 / 临时 alias / AssumeRole 自检三处（见卡片「精确位置」，不逐行引用——脚本行号会漂移） |


## IC-BUG-42 — `EnqueueIfNoActive` 不拦 `failed`，退避重试期间重复提交会双传 🟡 P2

| 字段 | 内容 |
|------|------|
| **根因** | `EnqueueIfNoActive`（`agent/internal/queue/queue.go`）的 active 集合是 `pending` + `running` + `reported`，**不含 `failed`**。而 `handleFailure` 把任务置为 `failed` 后会起一个退避 goroutine，稍后再把它翻回 `pending`——在这段退避窗口里，该四元组在库里是 `failed`，守卫不拦 |
| **精确位置** | `agent/internal/queue/queue.go` `EnqueueIfNoActive` 的 `status IN (...)`；退避路径见 `agent/internal/executor/executor.go` 的 `handleFailure` |
| **后果** | MinIO 抖动导致任务 A 失败进入退避 → 同一文件被 cron 规则重跑或重复的 fsnotify 事件再次提交 → 任务 B 入队 → 退避结束后 A 翻回 `pending` → **两个任务各传一次**，且因 `{time}` 键各自落到不同对象上。与 IC-5 修掉的「④+⑤ 组合双 PUT」是同一类问题，只是经由 `failed` 这条状态路径 |
| **发现路径** | PR #100（IC-5）的 code review，2026-09-11。**当时刻意未修**：把 `failed` 直接算进 active 会让一次失败在重试真正被调度之前持续屏蔽该文件，而「终态不拦截后续重采」是该守卫的设计意图之一（一次失败不得永久静默一个文件）。正确修法需要区分「失败且已安排重试」与「失败且已放弃」，属独立一刀 |
| **修复** | 二选一：(a) 给 `upload_tasks` 增加「下次重试时刻」列，守卫把「`failed` 且重试仍已安排」视为 active；(b) 退避改为不落 `failed`，而用一个显式的 `retry_wait` 状态并计入 active。(b) 更干净但要动状态机，需评估与 IC-2a 上报路径的交互 |
| **验收** | 任务失败进入退避期间重复提交同一四元组 → 只产生一个任务；退避结束后正常重试；而一个**已放弃**（重试耗尽）的任务不得阻止该文件日后被重新采集 |
| **归属** | 未排期。宜与 IC-3（续传落盘，同样要动 `upload_tasks` 的状态与列）同刀 |
| **B 重判（2026-10-27）** | **不挡试点** — 每次重复提交各多一次 PUT、多一行 upload_logs（键含 `{submit_time}` 时多一个对象；重复次数取决于重复提交次数，非全生命周期上限），无数据丢失；模板失败已不猜键（IC-BUG-21 修复）。证据：`queue.go:287`（active 集合 pending/running/reported 不含 failed，2026-10-27 复核） |

## IC-BUG-43 — close_wait 初始扫描跳过的文件没有兜底路径 🟡 P2 ✅ 已修（PR #108）

| 字段 | 内容 |
|------|------|
| **根因** | IC-5（PR #100）的 review F2 修复让 `pollScan` 在 close_wait 模式下跳过 `time.Since(mtime) < closeWaitDebounce` 的文件（避免上传写了一半的文件）。注释称它会被「close_wait 流程或后续扫描」拾取，但**fsnotify 分支只在 `Start` 里调一次 `pollScan`**，而 `runCloseWait` 只对**后续到达的** fsnotify 事件生效 |
| **精确位置** | `agent/internal/watcher/watcher.go` `pollScan` 的 close_wait 跳过分支；`Start` 中 `pollScan` 的唯一调用点 |
| **后果** | logrotate 写完并关闭 `/data/app.log` 后 100ms agent 启动 → 扫描认为它还在去抖窗口内、跳过且不标 `seen` → 写入方已退出、永不再有 Write/Create 事件 → **该文件永不被采集**。窗口很窄（≤ 去抖时长），但症状与 IC-BUG-37 完全相同 |
| **修复** | 二选一：(a) 给跳过的路径挂一个一次性定时器，去抖窗口过后单独重查这些路径；(b) 在 fsnotify 分支加一次有界的延迟重扫（只针对上一轮跳过的集合，不是全量重扫）。(a) 更省，且不引入周期性全量扫描的成本 |
| **验收** | 写完并关闭一个文件后立即启动 agent（落在去抖窗口内），该文件最终必须被采集；且仍不得上传处于写入中的文件（不能把 F2 修复退回去）|
| **归属** | ✅ **已随 PR #108 修复**（与 IC-BUG-44 同刀，如卡片原先建议）。修法：按路径挂一次性 recheck 定时器，F2「绝不上传写入中的文件」不变式保留 |

## IC-BUG-44 — 阻塞发送期间内核 watch 队列溢出：溢出信号已送到手边，代码只 Warn 不补救 🟠 P1 ✅ 已修（PR #108）

| 字段 | 内容 |
|------|------|
| **根因** | IC-BUG-47（IC-3 修复）把实时事件改成阻塞发送后，**发送阻塞期间 `fw.Events` 无人消费**，fsnotify 后端停止读取内核 watch 队列；持续突发可把队列冲爆（Linux `max_queued_events` 默认 16384）。**关键平台事实（codex 第六轮复核查证 fsnotify v1.8.0）**：溢出在**两个生产平台都是可见的**——Linux（生产）inotify 报 `IN_Q_OVERFLOW`、Windows（生产）ReadDirectoryChangesW 后端报 `fsnotify.ErrEventOverflow`，两者都会出现在 `fw.Errors` 上。**但当前 `fw.Errors` 分支只有一条 `w.logger.Warn`，没有任何恢复动作**——信号已经送到手边，代码接住了又扔掉 |
| **精确位置（发现时）** | ⚠️ 以下为**发现时**的状态，PR #108 已修复：`agent/internal/watcher/watcher.go` 两处 `fw.Errors` 分支（`runCloseWait` 与 `runFsnotify`，约 :214-218 / :263-268），当时均只 `logger.Warn("watcher: fsnotify error", …)` |
| **后果** | 溢出期间排队的 create/write 事件丢失，对应文件不被采集。**性质与初判不同**：这不是「难以察觉的静默丢数据」——溢出信号两个生产平台都会明确报告，只差一步补救动作即可闭环。**因此从 P2 上调为 P1**：从「隐蔽隐患」变成「差一步闭环的缺口」，修复成本低、收益直接 |
| **平台角色（重要，勿再搞反）** | Linux（**生产**）`IN_Q_OVERFLOW` **可见**；Windows（**生产**）`ErrEventOverflow` **可见**（fsnotify v1.8.0 查证）；macOS kqueue（**仅开发机**）不保证溢出可见，可能静默——**它只影响开发机上能不能复现这个分支，不影响生产的数据安全边界**。⚠️ 这是本 track 第 10 次「注释声称的性质不成立」，此前 watcher.go 注释曾声称 Windows 该层丢失可能静默，系错误 |
| **修复** | **不需要发明任何检测手段**：在 `fw.Errors` 分支收到溢出错误（`IN_Q_OVERFLOW` / `fsnotify.ErrEventOverflow`）时触发一次**安全网重扫**（复用现有 `pollScan`），把溢出期间漏掉的文件找回来。可选地同时保留 Warn 日志并带上溢出标记。不动 emitBlocking 的背压语义——那是 IC-BUG-47 已验证的正确行为 |
| **验收** | CI（ubuntu + windows）下制造队列溢出（小队列限制 + 持续突发），断言溢出后触发重扫、溢出窗口内创建的文件最终被采集 |
| **⚠️ 流程事实（与直觉相反，值得后人知道）** | 对 fsnotify 这一类机制，**CI（ubuntu + windows）才是权威验证环境，本机 macOS 不是**——macOS kqueue 不报溢出，本地跑再多次也走不到 `fw.Errors` 的溢出分支，0 失败只代表「没测到」，不代表「没问题」。IC-BUG-44 的验收**必须在 CI 上看，不要被本机绿灯误导** |
| **归属** | ✅ **已随 PR #108 修复**（与 IC-BUG-43 同刀）。修法：`handleWatchError` 命中 `fsnotify.ErrEventOverflow` 即触发复用 `pollScan` 的安全网重扫；CI 把关——⚠️ 限定：**真实内核溢出测试仅 Linux 覆盖**（`ci-agent.yml` 该步骤带 `if: runner.os == 'Linux'`，测试文件 build tag 为 `linux && overflow`），**Windows 侧是注入 `fsnotify.ErrEventOverflow` 的分支级覆盖**，并未制造真实 `ReadDirectoryChangesW` 缓冲溢出；卡片「验收」行写的 ubuntu+windows 真实溢出**只兑现了一半**，余下半边仍是低优先级测试缺口 |

## IC-BUG-45 — tail 偏移在发出事件时推进，而非上传确认后 🟡 P2

| 字段 | 内容 |
|------|------|
| **根因** | `pollScan` 与 `buildEvent` 在**事件发出成功时**就把 `w.tailOffsets[path]` 推进到 `info.Size()`，而不是等上传被确认。与之相对，IC-5 新增的 `TailOffsets` / `SeedTailOffsets` 恢复路径读的是**已 ack 的** `processed_files.file_size`——两者口径不一致 |
| **精确位置** | `agent/internal/watcher/watcher.go` `pollScan` 与 `buildEvent` 中对 `tailOffsets` 的赋值 |
| **后果** | 扫描发出 `offset=1000, size=1500` 并把内存偏移推到 1500 → 该上传耗尽 `retry_max`（MinIO 不可达）→ 日志继续涨到 2000 → 下一个事件以 `offset=1500` 发出 → **字节 1000–1500 永远不会被上传，且没有任何信号**。进程内乐观推进、跨重启却按 ack 恢复，这个不一致本身也是后续踩坑的来源 |
| **修复** | 让偏移推进与上传确认对齐：要么在 `CompleteReported` 之后回写偏移，要么让 watcher 不再持有权威偏移、每次都从 `processed_files` 读。后者更简单且与恢复路径天然一致 |
| **验收** | tail 规则下让一次上传彻底失败，随后文件继续增长——下一次上传必须覆盖失败的那段字节，不得出现空洞 |
| **归属** | 未排期。与 **IC-BUG-42** 同源（都是「任务失败后的状态推进」），宜同刀 |
| **B 重判（2026-10-27）** | **不挡试点** — 只影响 tail 模式，而 tail 已被 IC-3 fail-closed（API 创建/更新 422：`agents.go:871-875`，调用 `:1003`/`:1202`；上传侧显式失败：`executor.go:340-350`），缺陷路径当前不可达；IC-15 正确实现时一并修。证据：同前引；`watcher.go:926,1225-1226`（偏移仍按事件发出推进，根因未变） |

## IC-BUG-46 — `append_mode=tail` 静默丢数据 🔴 P0 ◐ 拆半（挡掉 ✅ IC-3 / 正确实现 → IC-15）

| 字段 | 内容 |
|------|------|
| **根因** | tail 模式下 `uploadSize = fileSize - offset`；当增量 ≤ 阈值（64MB，即**增量上传的常态**）时走 `singlePartUpload(ctx, task, offset, uploadSize)`，它 `Seek(offset)` 后 `PutObject(bucket, task.StoragePath, f, size)`——而 **`PutObject` 是整体替换对象**。 |
| **精确位置** | `agent/internal/uploader/uploader.go` 的 `singlePartUpload`（`offset>0` 分支）；分流点在 `UploadFile` 的 `uploadSize <= threshold` |
| **后果** | 第 1 次采集 offset=0 上传完整文件（如 1GB）→ 第 2 次 offset=1GB、增量 10MB → **对象被替换成只含那 10MB**，前 1GB 从对象中消失。若模板带 `{time}` 则变成一堆各含一段增量的散碎对象，同样不是设计文档所述的「以追加分片存储」的单一对象。**两种情况都错，第一种是数据丢失。** |
| **为什么一直没暴露** | 设计文档 §4.4.3 给 tail 的适用场景是「大文件持续追加（> 200MB）、带宽敏感」。IC-BUG-11 当初只把死参数 `FileOffset`/`AppendMode` 接上（值传进去了），**从未实现 tail 需要的存储语义**——接上参数反而激活了这条丢数据的路径 |
| **与 multipart 的概念冲突** | tail 的「分片」是**时间上的增量段**（第一次 0–1GB、第二次 1GB–1.2GB）；multipart 的「分片」是**空间上的固定切片**（part 1 = 0–64MB…）。两套概念被塞进同一条代码路径，所以 `multipartUpload` 会忽略 `offset`、整文件重传。而 >200MB 的目标文件**必然**超过 multipart 阈值，所以这不是边缘情况，是 tail 的主场景 |
| **修复** | **本刀（IC-3）先 fail-closed 挡掉**：规则创建/更新时 `append_mode=tail` 返回 422 并说明原因；已存在的 tail 规则在上传路径上**显式失败并告警**，不得静默写坏对象。**正确实现见 IC-15**。⚠️ 挡掉的理由**不是「当前无消费方」**——一个已在 `system-design.md` / 规则 schema / proto 中对外提供的模式，会静默丢数据就必须先停；可见的失败优于静默的错误结果，与消费方多少无关 |
| **验收** | 创建 `append_mode=tail` 的规则返回 422；已存在的 tail 规则触发上传时任务显式失败并留下可检索的告警，MinIO 侧**不产生**任何被替换的对象 |
| **归属** | **挡掉随 IC-3；正确实现见 IC-15** |
| **B 重判（2026-10-27）** | **不挡试点**（产品 2026-10-27 拍板：试点无持续追加大文件；原判「待产品定」，历史保留） — 剩余半边 = tail 的正确实现（IC-15），试点暂无消费方；挡掉半边（API 422：`agents.go:871-875`，调用 `:1003`/`:1202`；上传显式失败：`executor.go:340-350`）仍在位，不会静默丢数据。实现方向供 IC-15 参考（只写方向，不立决策）：业界主流为「滚动分段（增量写成不可变的新对象）+ 控制面清单，文件完结后可选服务端合并」；SeaweedFS S3 网关未暴露 append（代码检索结论，待实测）。证据：同前引（挡掉半边在位） |

## IC-BUG-47 — 实时 fsnotify 路径仍会静默丢弃事件 🟠 P1 ✅ 已修（IC-3，PR #105）

| 字段 | 内容 |
|------|------|
| **根因** | IC-5 的 review F1 把**初始扫描**改成了阻塞发送（`emitBlocking`，背压取代丢弃），但**实时 fsnotify 事件循环仍在用非阻塞的 `emit`**——满即丢弃 |
| **精确位置** | `agent/internal/watcher/watcher.go`：`emit` 的调用点在 `runFsnotify` / `runCloseWait`（约 :154 / :176 / :221 / :226）；`emitBlocking` 只用在 `pollScan`（约 :303）。消费端 channel 缓冲 64（`agent/cmd/agent/main.go` 约 :791） |
| **后果** | 大量小文件并发写入 → 64 缓冲打满 → 事件被丢弃（仅一条 Warn）→ **那些文件永不被采集**，因为它们的 mtime/size 不会再变、也不会再有事件触发。其背压语义会让 fsnotify 停读内核 watch 队列，溢出风险见 **IC-BUG-44**（P1：溢出可见、缺安全网重扫——**已随 PR #108 补上安全网重扫**） |
| **与 F1 的关系** | **同一个缺陷的另一半**。F1 修复时双方都以为覆盖了整条路径，实际只修了初始扫描 |
| **修复** | 实时事件路径同样改用 `emitBlocking`（4 处调用点），与 F1 同一模式 |
| **验收** | 并发写入远超 channel 缓冲的小文件（如 500 个），断言**全部**被采集，一个不丢；变异（改回 `emit`）必须稳定红 |
| **归属** | **随 IC-3 修复**（F1 的另一半，不修等于 F1 只做了一半） |

## IC-BUG-48 — 内容身份靠推断而非验证，两类改写永不重采 🟡 P2 ✅ 已修（分支 `fix/b7-ic-bug-48-content-identity`）

> **定级与判定（历史快照）**：🟡 P2；B 重判 **挡试点**（返工 1 修订，2026-10-27）——2026-11-09 修复关闭后挡试点清零。以下「根因/后果」等列为发现时快照，修复形态见末行「修复记录」。

| 字段 | 内容 |
|------|------|
| **根因** | 判重与续传的内容身份都用 `mtime + size` **推断**。而 `verifyRemoteParts` 其实已经从 MinIO 拉回了**每个分片的 ETag**（即每片 MD5，一个真正的内容指纹），却**只是记下来、从不与本地字节比对** |
| **精确位置** | `agent/internal/queue/queue.go` 的 `IsProcessed`（四元组判重）；`agent/internal/uploader/multipart.go` 的 `verifyRemoteParts`（拿到 ETag 未使用）；`canResumeParts` 的版本快照比对 |
| **后果** | 两个盲区同源：① **同秒内同尺寸改写**的文件永不重采（IC-BUG-10 遗留）；② 已采集文件被删除后**原地重建且保留 mtime**（`cp -p`、备份恢复）→ 四元组命中 → 永不重采，而 MinIO 里是旧内容。**mtime 还是可被写入方任意设置的**（`touch`、`rsync -t`） |
| **⚠️ 盲区（PR #108 codex 评审补充）** | 写入方**倒拨 mtime**（`touch -t` / `os.Chtimes`）可绕过 close_wait 的静默判据——`time.Since(mtime)` 只看墙钟，被倒拨的「写入中」文件会被当作「已静默」而**上传截断版本**（F2「绝不上传写入中的文件」从 PR #100 起就完全依赖 mtime 判据，这是既有性质，非 IC-BUG-44/43 引入）。归属本卡片的 mtime 边界，与 ①② 同根：判据依赖可被写入方操纵的元数据。来源：PR #108（IC-BUG-44/43）的 codex 评审 |
| **修复** | 把身份从推断升级为**验证**：已记录分片的 ETag 与**重新读取本地对应区间算出的 MD5** 比对；`mtime+size` 降级为廉价预筛。代价是本地重读已上传前缀（**纯本地 I/O，不走网络**；10GB 文件重读 10GB 本地，远比重传 10GB 便宜）。这是 S3 续传上传器的标准做法 |
| **验收** | 同秒同尺寸改写后必须重采；保留 mtime 的原地重建（内容不同）必须重采；内容确实相同的重建仍可跳过（账本语义正确，无新内容可传） |
| **归属** | **宜与 IC-15 同刀**——IC-15 本来就要定内容身份判据，一次解决续传版本判定 + 本条两个盲区 |
| **B 重判（2026-10-27）** | **挡试点**（返工 1 修订，时点快照，2026-11-09 修复后失效） — 同秒同尺寸改写、保留 mtime 的内容替换被**永久**判为已采集：`processed_files` 持久化、重启不恢复，新内容静默漏采且无任何信号（A 基线只证明正常样本正确，不能证明错误分支安全，原「盲区窄」理由已删）。评审以真实 `Queue.UpsertProcessedFile`/`IsProcessed` 实测复现（生产函数 + 本地探针 `bin/review-r1-probe.log` TestReviewR1SameVersion，非 live）。**B7 必修**：内容身份升级为 ETag 验证（或等效可验收的输入约束），与 IC-15 同刀落地。证据：`queue.go:721-726`（四元组推断判重，无哈希校验）；`main.go:867-872`（`if done { return }`，无验证） |
| **✅ 修复记录（2026-11-09，分支 `fix/b7-ic-bug-48-content-identity`，基于 master `e756300`）** | **方案**（PoC 关口两次评审后拍板，`bin/ic48/design.md`）：**「内核元数据预筛 + 哈希确认」**，不再是 ETag 验证方向——判重的预筛字段换成写入方无法伪造的内核元数据：**纳秒 mtime + ctime（状态变更时间）+ 文件身份（dev+inode）**；任一字段不同 → `changed`（证明状态变了，不证明内容变了）→ 与不可判定（旧行缺列/字段缺失/racy）一起**读全文哈希确认**：相同 → 不上传、账本刷新（RefreshAndSkip），不同 → 正常上传；预筛全同且文件戳远早于快照锚点 → 不读文件跳过。**新包 `agent/internal/fileid`**（build tag 分平台）：unix 用 `syscall.Stat_t`（darwin/linux/BSD 三套 ctime 字段名）；windows 用 `x/sys/windows` 的 `GetFileInformationByHandle`（VolumeSerialNumber+FileIndexHigh/Low）+ `GetFileInformationByHandleEx(FileBasicInfo)` 的 **ChangeTime**（不是 CreationTime；x/sys 只有类常量，struct 自带定义）。**racy 窗口（git racily-clean，单边）**：`任一 stamp ≥ snapshotAt − 2s` → 不可判定；锚点是 **uploader 读文件前对同一 fd `f.Stat()` 的快照时刻**（不是 ack 时刻——ack 可滞后数小时，协调者批复反例：stat(0s)→读(1s)→同 tick 改写(1.5s)→60s 后 ack，锚在 ack 上会静默漏采）；收敛靠刷新（RefreshAndSkip 用本次快照+时刻覆盖账本，过 G 后自然放行）。**读后复核**：上传完对同一 fd 再 Fstat，与读前不一致 → `IdentityComplete=false` → 账本写零身份（下一轮必哈希确认），哈希/size 仍如实上报（#140 语义不变）。**账本**：`processed_files` 加 5 列（file_mtime_ns/ctime_ns/dev/ino/uploaded_at_ns，`ALTER TABLE` 迁移不删表），写入走 `CompleteReportedIdentity`（executor 经内存 inFlight 表把上传时身份投影给 ack 处理器；重放报告/无身份 → 零身份 → fail-closed）。**两个判重调用点**（`main.go` submitFile、`executor.processTask`）都改走 `DecideProcessed`，AST 守卫测试钉住不被绕回；**两处出错时均显式按 Recollect 处理**（返工 1 阻断项：`CandidateDecision` 零值原为 `Skip`，submitFile 出错时会静默丢文件——fail-open 回归；现 `CandidateVerdict` 零值改为 `VerdictUnset`，switch 的 default 臂入队，出错分支显式 `Recollect`——fail-closed 方向 = 宁可重传，最坏是多传不是丢文件）。**续传**：内容面已由 #140 覆盖（逐片 ETag↔本地 MD5），本刀只把版本快照（`FileVersion`）扩为全身份，`canResumeParts` 复用同一比较函数；快照缺任一字段 → 不续传（沿用 fail-closed）。

### 返工 2（codex 评审 r1）——「同 fd + CAS」总原则落地

总原则：**身份（stat）与内容（读/哈希）必须来自同一个打开的 fd；账本更新必须以「读到的那一行」为条件（CAS）。任何经路径的第二次 open 都视为可能指向另一个文件**（路径可以是符号链接，只换指向而目标文件的 ctime/inode 都不变——协调者 PoC 批复时「按路径重开安全」的推理因此作废）。

- **阻断 1（上传单 fd）**：`UploadFile` 打开一次 `*os.File` 并传入 `singlePartUpload` / `multipartUpload`；每个分片与续传 ETag 校验、`hashResumePartChecked` 全部改为同一 fd 的 `io.NewSectionReader`（ReadAt，不移动 offset）。测试：`TestReviewMultipartHandleSwap_Ported`（符号链接在 initiate/complete 之间切换）、`TestReviewSinglePartHandleSwap`。
- **阻断 2（判重哈希回调自持 fd）**：`HashResult` 扩为 `{sha256, size, identity, identityComplete}`——回调自己打开文件，同一 fd 上取读前身份、哈希、读后复核。`DecideProcessed` 的 `cur`（按路径 stat）只用于预筛（Same 免读跳过）；一旦进入哈希确认，账本只写回调返回的身份；`complete=false` 不得 RefreshAndSkip → Recollect。生产回调 `hashCandidateSHA256`（submitFile）与 `hashFileSHA256`（executor）同步升级。测试：`TestReviewPathSwap_Ported`。
- **阻断 3（刷新 CAS）**：`refreshProcessedIdentityCAS` 的 WHERE 带判重时读到的完整旧值（sha256 + 全身份 + 锚点）；0 行受影响 = 依据已被并发 ack/重放改写 → 不得 RefreshAndSkip → **Recollect**（选直接 Recollect 而非重读再判：依据丢失意味着并发状态不可知，重读可能立刻再次失效；宁多传不丢文件）。测试：`TestReviewConcurrentAck_Ported`。**ack 之间乱序的可达性（返工 4 修正，评审者实测推翻返工 2 论证）**：`UNIQUE(rule_id, local_path)` 只约束 `processed_files` 不约束 `upload_tasks`；入队守卫只排除 mtime/size 均相同的活动任务，多 worker 可并发执行；reporter 单 goroutine 只保证串行**发送**，远端 ack 不保证按发送顺序成功到达。逆序 ack（B 先、旧 A 后）**可以让账本回退到旧版本**（评审者 `TestReviewR2ReverseAcks` 真实 queue 复现）。**判定面的结论（带前提）**：账本回退到旧版本后，**若发生对当前文件的下一次检查**（新事件/重扫触发），身份不一致 → 哈希确认 → 不同 → 重采（`TestReviewR2ReverseAcks_NeverFreeReadSkip` 钉住「该检查绝不免读跳过」）；代价是多一次哈希/重传。**前提本身不保证**：watcher 已记录 B、fsnotify 无周期重扫、之后文件不再变化时没有下一次检查——旧上传 A 已覆盖远端对象、账本停在 A、本地 B 不再上传；这就是 **IC-BUG-58**（同路径并发上传无版本序：远端覆盖 + 无后续事件不收敛），远端覆盖顺序问题归 58 与 IC-BUG-42 / backlog，本卡不处理。
- **阻断 4（Windows 同句柄）**：Windows 的 `StatHandle` 用 `windows.Handle(f.Fd())` 调 `GetFileInformationByHandle` + `GetFileInformationByHandleEx(FileBasicInfo)`，ChangeTime/卷序列号/文件索引与 `f.Stat` 的 size/mtime 全部来自同一句柄；`Stat(path)` 也打开一次后对句柄查询。测试 `handle_windows_test.go` 在 CI windows-latest 真跑。
- **应修 5（锚点与回拨）**：`Stat`/`StatHandle` 在 stat **之前**取 `time.Now()` 作锚点（保守：锚点与 stat 间的停顿只会让改写保持 racy；锚点若在 stat 之后，长停顿会让窗口错过改写）。`PrefilterVerdict` 新增守卫：账本锚点晚于当前时钟（回拨）→ Undecidable → 哈希；刷新会用当前时钟重锚自愈。**已知边界**（接受）：时钟回拨到某个旧 stamp 的同一粒度内并在该粒度内同尺寸改写、且锚点仍早于当前时间——预筛无法区分，直接判相同（该次改写漏采；返工 5 更正：此情形哈希确认不一定执行，预筛会直接跳过）；运维建议 NTP 只做 slew 不做 step。
- **应修 6（ok 强制）**：`CompleteReportedIdentity` 入口 `if !ok { ident = FileIdentity{} }`——防御层在账本 API 自身，不再依赖调用方自律。**平台注意**（批复补充）：ReFS 64 位 FileIndex 不保证唯一 → 误报 changed → 哈希兜底；FAT 无 ChangeTime → undecidable；dev 号跨重启可变（overlay/NFS/btrfs）→ changed → 哈希，均安全向。

### 返工 4（codex 评审 r2）——watcher 层身份去重 + Windows 路径 Stat + ack 顺序更正

- **阻断 1（watcher 前置抑制，端到端修复不完整）**：watcher 的 `seen`/`inflight`/claim 从 `map[string]time.Time` 改为 `map[string]fileid.Identity`（`fileid.Stat` 一次打开取全字段）；`scanFile`、`claimDelivery`、`completeDelivery`、debounce flush claim、poll 扫描、overflow 重扫、初扫全部按内核身份（mtime-ns+ctime+dev+ino+size，零字段永不相等→交付）比较——保留 mtime 的改写 / `cp -p` 重建在 watcher 层不再被吞，会交付给下游 `DecideProcessed` 哈希确认。`completeDelivery` 的 seen 写入加**活性守卫**（文件当前身份仍等于交付身份才写入）：迟到的旧版本交付不会覆盖新版本（身份无序，活性即单调）。`EnqueueIfNoActive` 同步修复：`upload_tasks` 加 `file_ctime_ns/file_dev/file_ino/file_mtime_ns` 列，候选带完整身份时活动任务守卫按身份比较——v1 上传未完成期间的保留 mtime 改写**会**入队第二个任务（协调者问题「会不会被吞」答案：返工前会，已修）。测试：`TestReviewR2PreservedMtimeMiss_Ported`、`TestReviewR2_PollScan_DeliversPreservedMtimeRewrite`、`TestReviewR2_DebounceFlushClaim_DeliversPreservedMtimeRewrite`、**`TestReviewR2_EndToEnd_WatcherToDecide_NoRestart`（真实 watcher+真实 queue 不重启，端到端 Recollect）**、`TestEnqueueIfNoActive_PreservedMtimeRewriteNotSuppressed`。
- **阻断 2（Windows 路径 Stat 混合身份）**：`fileid.Stat(path)` 全平台统一为**打开一次 → StatHandle(f) → close**；Windows `FromInfo` 路径改为故意零填充（按路径在 Windows 上取不到可信身份，意外调用只产生零字段→哈希确认，绝不产生混合身份）。测试：`TestReviewR2HybridWindowsPrefilter_Ported`（queue 层记录恒等身份→免读 Skip 契约）+ CI windows-latest 的 `handle_windows_test.go`。
- **应修 4（ack 顺序论证更正）**：见上方返工 2 阻断 3 的修正段；新增 `TestReviewR2ReverseAcks_NeverFreeReadSkip` 钉住「**若发生下一次检查**，逆序 ack 回退后该检查绝不免读跳过（判定面不漏采；检查是否发生见 IC-BUG-58 的前提问题）」；远端对象覆盖顺序指向 IC-BUG-58 / IC-BUG-42 / backlog。
- **应修 5（§1.3 过时文字）**：`bin/ic48/design.md` §1.3「changed 直接重采」改为与实现一致（changed → 哈希确认）。
- **变异自验**：返工 4 段——watcher 改回按 mtime、单片按路径重开、CAS 去 sha 条件、去回拨守卫、去 ok 均红（`bin/ic48/evidence/mutation-results.txt`）。live 复现（返工 2 后重跑）三场景**均不重启 agent**（返工 2 那轮的场景 B/C 曾借重启触发初扫，本轮起 watcher 层已修，持续运行即可触发）。
- **阻断 3（时钟回拨后又追上旧锚点）——用户拍板接受为已知边界（2026-11-10，不改代码）**：需要系统时钟被 step 回拨到某个旧文件时间戳的同一粒度内、在该粒度内同尺寸改写、且之后时钟走过旧锚点——预筛无法区分，会判相同。**为何接受**：需要人为回拨时钟且精确命中粒度；与 git/rsync 等同类工具的通行取舍一致。**运维建议**：NTP 只做 slew 不做 step（chrony `makestep` 仅限启动时），已写入 `docs/ops/deployment.md` B.3。已有的「账本锚点在未来 → Undecidable」守卫保留——它覆盖的是「回拨尚未追上旧锚点」的情形。live 复现证据（本轮）：`bin/ic48/evidence/rework4-live-manual.txt`，agent PID 全程 93756 未变，三场景持续运行中全过。**验收**：先红 6/8（master shim 重放四元组行为，`bin/ic48/evidence/red.txt`）；三条验收场景 + racy + 延迟 ack 反例 + 两轮收敛 + 旧行缺列 + 不可判定 + chmod-only + inode-only + 未来戳各有测试全绿；**变异自验 9/10 红**（去 ctime / 去 inode / 去 racy / 对称窗口 / 锚点改 ack / 去哈希确认 / changed 直采 / 刷新不前移锚点 / 读后复核失效；Windows ChangeTime→CreationTime 编译通过、行为面本机无法真跑，如实注明——`bin/ic48/evidence/mutation-results.txt`）；`go vet` + `go test` 全绿、`GOOS=windows vet/test -c` 编译通过；agent 总覆盖率 77.6%（= master 基线）。未动 proto/CP/webui（身份走内存通道不走 gRPC）。**残余**：IC-15 做 tail 时须把内容身份判据带入滚动分块路径（本刀判据是其地基） |

### 返工 6（协调者复核返工 5）——调试输出清除 + 入队守卫接统一判定（2026-11-10）

协调者复核返工 5 发现两处「声称已修不属实」，返工 6 重做并逐条附可复核证据：

- **阻断 1（生产代码残留调试输出）**：5fd080a 在 `watcher.go` 留下 4 处 `fmt.Printf("DBG …")`（scanFile 两块 974–983 整块只为打印、completeDelivery settle 两处 1154/1156）——每次扫描往 stdout 打日志，违反 CLAUDE.md「禁止在业务代码中直接使用 fmt.Println」。**修复**：全部删除（scanFile 两块整体删；settle 两处的抑制原因改为 `zap.Debug`）。**守卫防再犯**：`TestNoDirectPrintInProductionCode`（`watcher/dbg_guard_test.go`）用 `go/parser` 扫描 agent 模块全部非 `_test.go` 文件，断言无 `fmt.Print/Printf/Println` 与内置 `print/println` 调用。**选 go/parser 而非 grep 的理由**：AST 只匹配真实调用表达式，不会误伤注释/字符串字面量里的词（守卫测试自己的文档注释就含这些词），规则精确且无豁免清单要维护；`fmt.Sprintf` 等返回字符串的格式化不是输出调用，不在禁令内。变异：守卫移走 + 加回 `fmt.Printf` → 全绿；守卫放回 → 红并指出 `watcher.go:974: fmt.Printf`（`bin/ic48/evidence/mutation-results-r6.txt` M3）。
- **阻断 2（入队守卫没有用统一判定——r3 阻断 1 的入队半边未修，移植测试被改成钉住错误行为）**：返工 5 的 `EnqueueIfNoActive` 仍是 SQL 里「全身份字段相等 → 不入队」，**没有 racy 窗口**：粗粒度文件系统同 tick 内同尺寸改写时，新版本与在途任务身份完全相同，会被挡掉。且 `TestReviewR3CoarseActive_Ported` 被改成 `require.False(y)`（钉住 bug），注释谎称「racy 变体由 watcher 测试覆盖」——入队守卫是独立的一道门。**修复**：① `upload_tasks` 新列 `file_snap_at_ns`（入队时身份的快照时刻 = racy 锚点；ALTER 容错迁移，零 = 旧行未知锚点 → 不可判定 → 入队）；`submitFile` 携带 `ident.SnapAtNs`。② `EnqueueIfNoActive` 重写：**BEGIN IMMEDIATE 事务**内读同 rule/path 的活动任务，逐个用 `queue.SameVersionProvable(active.ident, cand.ident, active.snapAtNs)` 判定——**只有可证明相同才拒绝**；racy 窗口内（stamp ≥ 锚点−2s）身份相同的新候选必须入队（下游 `DecideProcessed` 哈希确认，相同内容不会重传）。删掉纯 SQL 相等写法与 `taskHasIdentity` 三字段判断——字段完整性由判定的 `identityFullyKnown` 统一承担（mtime_ns/ctime_ns/dev/ino 任一为零 → 永不可证明相同 → 入队；r3 指出的「mtime_ns=0 其余非零被当完整身份」一并消除）。③ **并发安全选型 = BEGIN IMMEDIATE**（事务一开始以对 `schema_migrations_r6_lock` 零行表的 no-op UPDATE 升级写锁；go-sqlite3 默认把写锁推迟到第一条写语句，不升级则 SELECT 判定→INSERT 窗口对并发写者开放）：判定读与 INSERT 串行化，两个 goroutine 同版本并发入队只插一行（`TestEnqueueIfNoActive_ConcurrentSameVersion_SingleInsert`，8 goroutine）；不选保留 `INSERT…WHERE NOT EXISTS`——其 NOT EXISTS 只能表达裸列相等，无法表达锚点 racy 判定。④ 测试恢复原意 + 新增五个判定面用例（`enqueue_guard_r6_test.go`）：RacyWindow 必须入队（锚点−G+1 精确落窗内）/ ProvablySame 拒绝（锚点远晚于 stamp）/ FutureAnchor 必须入队（时钟回拨，镜像账本守卫）/ ZeroMtimeNs 必须入队 / ActiveWithoutAnchor 必须入队；`TestReviewR3CoarseActive_Ported` 恢复 `rewritten_candidate MUST enqueue` 断言。**先红**：旧守卫上 RacyWindow/ActiveWithoutAnchor 红（`bin/ic48/evidence/rework6-red.txt`、`rework6-red2.txt`；ZeroMtimeNs 在旧代码上假绿——旧守卫对候选身份不全一律 enqueueDirect，恰是其未测出四字段缺失的原因，如实记录）。**变异**（`mutation-results-r6.txt`）：M1 守卫回裸相等 → RacyWindow + CoarseActive 红；M2 `identityFullyKnown` 去 mtime_ns → 账本预筛面对零 mtime 身份可出 Same，定点检测器红（入队面不红——守卫只被 Same 抑制，Changed 仍入队，如实归因）；M3 见阻断 1。**tail 不依赖本守卫**：`executor.go:409` 的 terminal 闸（`AppendMode==AppendModeTail → ErrTerminalUpload`，executor 是 uploader 唯一调用方、闸在 uploader 之前的唯一咽喉）在执行层拦掉 tail 任务，与本守卫无关。
- **返工 5 其余声称复核（返工 6 实测，非采信）**：`seenEqual` 调 `SameVersionProvable`（`watcher.go:58`）、claim token 按 token 身份释放（`:1066` claimDelivery / `:1128` completeDelivery，未知身份不泄漏——`TestReviewR3UnknownClaimLeak_Ported` 在场且绿）；`TestReviewSinglePartHandleSwap` 真实执行替换（`swapCount==1` + 换后路径指向 b 断言），变异「单片按 `task.LocalPath` 懒重开」→ 红（上传了 b 的字节 `2f858775…` 而非 a 的 `c34ab6ab…`，`mutation-results-r6.txt` M4）；IC-BUG-58 计数核对：总表 58 行 = 已关 41 / 撤销 1 / 未关 16 ✓。

### 返工 8（codex 评审 r5）——claim 守卫顺序（在途先于 seen）+ 真链路测试重写（2026-11-10）

- **修复 1（seen 先于在途检查，返回旧版本的候选不标 dirty）**：claimDelivery 原「seen 命中 → return false」在「有在途 token → dirty=true」之前——A 已交付且 seen 过 racy 窗口、路径切到 B（B 在途）、再切回仍在的 A：A 的候选命中旧 seen 直接返回，B 的 token 保持 clean，settle 不重查。改为**先查在途**（有在途 → dirty → false），seen 抑制只对无在途候选生效。测试：`TestReviewR5RealSymlinkReturn`（真实文件 + symlink，先红 `A_return_admitted=false B_dirty=false` → 绿）。**⚠️ 返工 9 更正：本条当时只修了 claimDelivery 内部的顺序，未覆盖 scanFile 里更早的 seen 提前返回（pollScan/debounce recheck 的入口）——「覆盖全部入口」说法过强，返工 9 已删掉 scanFile 的提前抑制并把守卫集中到 claimDelivery，见下节。**
- **修复 2（返工 7 的 real-chain 测试假绿）**：原测试无 Start、无 recheckCtx（dirty settle 必然早退）、无屏障保证第二次 claim 落在 A 在途时（评审者 dirty=false 变异 10 次全绿）。重写：真实 Start 生命周期（安装 recheck 三元组）、无缓冲通道 + 同步屏障（断言 dirty=true 后才放行 A 的发送）、`dirtyRecheckFired` 钩子断言重查定时器真实触发；新增 DoubleDirty（两次候选一次重查，不叠加）与 CancelAfterDirty（取消后重查被闸、claim 回滚、无僵尸定时器，计数钩子代替 goleak）。
- **变异验收**（`bin/ic48/evidence/mutation-results-r8.txt`，均 `-count=10` 红）：`cur.dirty=true→false` 红（R5 symlink + real-chain 双测试抓）；删 `recheckAfterDirtySettle(path)` 红（recheck 未触发 + 交付缺失）。
- **边界（不扩大本卡）**：评审者指出即便守卫顺序修正，下游判重在 B 落账前仍可能看到 A 的旧账本，远端最终状态取决于上传/ack 时序——这属于 **IC-BUG-58** 的范围，本卡不处理。

### 返工 9（codex 评审 r6）——scanFile 提前抑制删除 + 单一 seen 表（2026-11-10）

- **阻断 1（scanFile 在 claimDelivery 之前用旧 seen 提前返回）**：`scanFile`（pollScan、debounce recheck 的共同入口）里 `if known && seenEqual(prevEntry, ident) { return nil }` 绕过了返工 8 放进 claimDelivery 的守卫——返工 8 只修了 claimDelivery 内部顺序，实际入口根本到不了那里。修法：**删掉 scanFile 的提前抑制**，在途 + seen 判定只在 claimDelivery（同一把锁）里做；`known` 仅用于 op 标注（create/write）。全文件 grep `seen[` 清单：`watcher.go:1019`（scanFile 读 seen 判 op——不再据此返回 ✓）、`:1078`（markSeen，交付后写入 ✓）、`:1276`（completeDelivery settle 写入 ✓）——rework-9 后无任何「claimDelivery 之前抑制」的读取点。测试：`TestReviewR6SeenBypass`（真实 `scanFile`，先红 B_dirty=false → 绿 B_dirty=true）。
- **阻断 2（dirty 重查与正常链路两张 seen 表）**：Start 给 recheckSeen 建一张表、fsnotify 路径与 polling 路径又各建一张——重查写入的版本对正常路径不可见，正常路径会把旧版本继续当已交付（返回 A 丢失）。修法：**每次 Start 只建一张 lifecycle seen**（recheckMu 下发布），初始扫描、fsnotify、polling、dirty 重查全部用它；顺序重启随生命周期重建，旧表不泄漏。守卫：`TestReviewR6_SingleSeenMapInProduction` 源级断言 `make(map[string]seenEntry)` 在生产代码中只出现一次（Start；runPolling 的 nil 回退为「绕过 Start 的包内测试专用」，注释标注并被守卫豁免）。测试：`TestReviewR6SplitSeen` 重写为真 Start 生命周期回归（⚠️ 返工 11 更正：当时版本断言「正常链路确实交付 A」依赖 `lifecycleSeen()` 直取 `w.recheckSeen`，与 recheck 同源比较恒真——评审 r8 证实 `w.recheckSeen = map[string]seenEntry{}` 字面量变异 3/3 绿绕过；返工 11 已用 use-site 钩子修正，见返工 11 节）。
- **建议 3（表述）**：`TestReviewR4RealChain_*` 升级为断言第二次交付的版本（当前 inode = B）并以钩子记录重查触发时的交付序号（区分重查自身交付 vs 重查发现 seen==B 跳过——两者都是统一判定的裁决）；`completeDelivery` 的「just-written seen」矛盾注释改正（dirty 分支根本不写 seen）；48 卡返工 8 一节的「覆盖全部入口」改为准确描述（见上）；`active.md:25` 范围 1…57 → 1…58。
- **验收**：两条移植测试先红（`rework9-red.txt`）；变异 4 条 `-count=10` 全红（`mutation-results-r9.txt`）：恢复 scanFile 提前 seen 返回、recheck 改用独立新 seen 表、返工 8 的 dirty=false 与删重查调用复跑；`go vet` 两平台全过、`go test` 全绿、覆盖率 ≥77.6%、`-count=10 -run 'RealChain|RealSymlink|SeenBypass|SplitSeen'` 全绿、grep 双空、status 干净；两后端 smoke + live 三场景（不重启 agent）重跑。

### 返工 11（codex 评审 r8）——loop seen use-site 钩子 + 覆盖陈述更正（2026-11-10）

- **应修（独立 seen 表回归可绕过两层测试）**：返工 10 的 `TestReviewR6SplitSeen` 的 `normalMap` 取自 `lifecycleSeen()`（直返 `w.recheckSeen`），与 `recheckMap` 的「指针比较」比较的是同一来源——评审 r8 把 `w.recheckSeen = lifecycleSeen` 改成 `w.recheckSeen = map[string]seenEntry{}`（字面量），行为测试与源守卫 3/3 全绿（源守卫只数 `make(` 字符串，字面量绕过它）。修法：新增**无语义变化**的观测钩子 `loopSeenObserved func(map[string]seenEntry)`（生产恒 nil，与 `dirtyRecheckFired` 同模式），在 fsnotify/polling/初扫**实际开始使用 seen 的那一点**调用（Start 的 `seen := lifecycleSeen` 之后与 `runPolling` 的 map 确定之后）；测试在 `Start` 前安装钩子，拿 loop 实际用的 map，与 dirty recheck 实际用的 map 做**指针相等**断言（`reflect.ValueOf(m).Pointer()`）——该断言成为两种 split 变异（`make(...)` 与字面量）的共同失败点。源守卫保留为补充（只约束源形式），测试头注释写明。
- **变异验收**（`bin/ic48/evidence/mutation-results-r11.txt`，各 `-count=10` 全红，失败点均为指针断言）：`w.recheckSeen = make(map[string]seenEntry)` 10 红；字面量 `map[string]seenEntry{}` 10 红（返工 10 时 3/3 绿的绕过已封）；polling 路径改用局部新表 10 红（新增 `TestReviewR11_PollingLoopSeenIsLifecycleSeen` 驱动 runPolling 的轮询生命周期，钩子在轮询使用点触发）。
- **建议（一并做）**：`TestReviewR4RealChain_*` 的 `require.NotEqual(idA.CtimeNs, idB.CtimeNs)` 删除——粗粒度/同 tick 下 ctime 可能不前进导致误报失败；改为在两个消费同步点分别读文件内容（A、B 内容不同），断言第一次交付 = A 内容、第二次交付 = B 内容；ctime 改为仅信息性日志。A/B 内容改为不同长度（"A-content-by-rework11" / "B"）。
- **文档**：48 卡返工 9 阻断 2 的 SplitSeen 覆盖陈述更正（如上）；本节补记。历史先红证据（rework9-red.txt 等）对应返工 9 时期的旧测试版本，其测试体已在返工 10/11 重写。
- **验收**：`go vet` 两平台全过、`go test -count=1 ./...` 全绿、`go test -race -count=3 ./internal/watcher/` 无 DATA RACE；覆盖率 ≥77.6%；`git diff 1703571..HEAD -- ':!*_test.go'` 仅含 `loopSeenObserved` 字段声明与两处 nil 判断调用；grep 双空、status 干净。不需要 docker（测试+文档轮）。

## IC-BUG-49 — 追加写入后「新版本对象 vs 覆盖」语义未定义 🟡 P2 ❌ 已撤销（2026-09-13）

> **撤销说明**：协调者误判，**已实测证伪**，编号按仓库惯例保留不改不删。

| 字段 | 内容 |
|------|------|
| **原命题（错误）** | 「`dest_path_template` 带不带 `{time}` 隐式决定追加后产生新版本对象 vs 覆盖同一对象」——即认为模板里是否有 `{time}` 会让同一文件的两次采集落到不同对象键 |
| **证伪依据（2026-09-13 实测）** | `{time}`（现 `{submit_time}`）的值是**该文件被提交上传那一刻**（`submitFile` 时刻），不是「每次上传的当下」。对**同一个文件**（mtime/size 未变）重复采集时，提交时刻只在**首次提交**变化——解析出的时间字段（来自 `path_pattern` 的数据日期）对同一文件更是**固定值**。因此目标对象键是**稳定的**：同一文件再次采集要么复用同一键（覆盖同一对象），要么进入追加/续传逻辑，**不存在「带 `{time}` 就每次新键」的机制** |
| **仍然成立的那半（拆出，待产品拍板）** | 「同一文件再次采集会**覆盖之前那份对象**（键稳定时 PUT 同键），这是否符合产品预期」是一个**与模板无关**的产品问题——已单独记为 [`backlog.md`](../backlog.md) 的「同一文件重复采集的覆盖语义」条目，不再挂在本缺陷下 |
| **处置** | 撤销本条；缺陷编号保留于历史。`{time}` 保留字本身的真实缺陷另立 **IC-BUG-50**（下方），随 D-034 修复 |

## IC-BUG-50 — 隐藏保留字 `time`：未声明、优先级相反、名字误导 🟡 P2 ✅ 已修（D-034）

| 字段 | 内容 |
|------|------|
| **根因（三条）** | ① **未声明的保留字**：`buildStoragePath` 硬编码 `strings.Contains(template, "{time")` 命中即注入 `fields["time"]`，但 `contracts.md` V-3 系统变量表与 webui `SYSTEM_TEMPLATE_VARIABLES` 都没有它——三端契约只有 agent 一端知道它存在；② **优先级与同体系变量相反**：`InjectContext` 对 `agent_name`/`agent_id` 是**解析结果优先、不覆盖**（`TestInjectContext_NoOverwrite` 钉住），而 `time` 是**无条件覆盖**——管理员把解析字段命名为 `time` 想按**数据日期**归档时，静默拿到**采集时刻**，归档到错误日期且无任何提示（D-030 整桶 policy 下连 403 都没有）；③ **名字误导**：它不是「当前时刻」，而是「该文件被提交上传的那一刻」，叫 `time` 让人以为是通用时间变量 |
| **影响面** | webui 新建规则的**默认模板**是 `/{agent_name}/{time:yyyy/MM/dd}/{filename}`（`RuleForm.tsx:104`），**经 UI 创建的规则全部带 `{time}`**；且 `strings.Contains("{time")` 是字面前缀匹配，对 `{time_zone}` 这类前缀相同的字段名会误触发注入 |
| **修复（D-034）** | 改名 **`{submit_time}`**（语义 = 文件被提交上传的时刻，UTC，与 `agent_name`/`filename` 命名一致）；优先级改为**解析结果优先**（与 `agent_name`/`agent_id` 同规则，权威注入点收敛为 `pkg/trollsift.InjectSubmitTime`，inject-if-absent 不再做模板子串匹配，`{time_zone}` 前缀误伤从结构上消除）；**旧名 `{time}` 保留为 deprecated 别名**、渲染语义完全等价（存量 UI 规则不破坏），CP 创建/更新时返回 `warnings` 可读提示；webui 默认模板与 `SYSTEM_TEMPLATE_VARIABLES`、`contracts.md` V-3 三端同步。**PR #106 一轮 review 修正（D-034 补记 1）**：① 别名互为镜像（单侧解析镜像给缺失别名，双侧解析各用各的）——否则照 deprecation 提示迁移反而落错位置；② **裸形式禁令**：`{submit_time}`/`{time}` 不带 LDML 无法合成（实测 `expects a string value`），webui 校验拦截 + UI 清单改带格式展示 + CP warnings 提示，弃用提示不进对象键；③ `filename`/`ext` 统一解析优先（契约此前声称与实现不符，本 track 第 11 次）；④ webui 预览 dynamicFields 优先于当前时间渲染。**二轮 review 修正（D-034 补记 2）**：⑤ **裸/非时间类型保留字 agent 侧无条件拒绝**（`ValidateReservedTimeUse` 双向检测，`reservedTimeMisuse` gate 覆盖 buildStoragePath 与 handleDryRun；IC-BUG-21 语义不猜键）——首轮禁令只覆盖「裸字段+注入 Time」，path_pattern 解析出 string 时照样合成（实测 `HELLO/a.csv`），三端口径矛盾；⑥ webui 预览补齐**别名镜像**（首轮只做了 dynamicFields 优先，跨别名场景预览与合成不一致），镜像规则升格为 V-3 三端共享约定。**三轮 review 修正**：⑦ webui 校验与 Go **kind 判定等价**（首轮只拦裸形式，typed `{submit_time:s}` 放行、agent 却拒），V-3 落 spec→kind 逐条对照表；⑧ CP warnings 覆盖 **path_pattern**（首轮只查 dest——「CP 放行、agent 必拒」的规则要到上传时才失败），文案以字段名开头与 agent refusePathField 平行；⑨ D-034 补记 2 的存量代价修正为完整组合清单（裸/string 解析 + dest 裸/typed 引用**原先能合成**的组合如实列入，不再淡化）。**四轮 review 修正**：⑩ **时区有效性不做 TS 镜像、权威校验收归 Go 端**——实测 `{tz=Nope/Bad}`、尾空格、重复 `|tz=` 三形态 TS 放行而 Go `New()` 全拒；CP 创建/更新时用 Go `New()` 对两字段完整校验并进 `warnings`（错误在保存时可见），TS 等价声明收窄为「kind + 基础语法」（`ValidateReservedTimeUse` 保持只管 kind，未改）；⑪ dest 的 deprecated 提示动词修正（dest 只合成不解析，"parses" 硬套误导），两字段文案分别成立；⑫ D-034 代价矩阵穷尽并显式区分「能跑→失败」（2 行，真实行为变更）与「失败→失败」（3 行，仅错误更可读） |
| **验收** | `TestBuildStoragePath_SubmitTimeInjectedFromUploadInstant` / `SubmitTimeParsedFieldWins` / `LegacyTimeAliasStillWorks` / `LegacyTimeParsedFieldWins` / `TimeZoneFieldNotClobbered` / `MigratedLegacyTime_KeepsDataDate` / `ParsedSubmitTimeReferencedAsLegacyTime` / `BothParsed_EachKeepsOwnValue` / `ParsedFilenameAndExtWin` / `FilenameExtInjectedWhenNotParsed`（agent）；`InjectSubmitTime` 全套 + **交叉别名矩阵 4 格** + `UsesBareReservedTimeField` / `BareReservedTimeField_CannotCompose`（pkg/trollsift）；CP 创建/更新 deprecation + 裸形式提示；webui `pathTemplate.test.ts`（变量清单 LDML 形式、裸形式原样保留且校验拦截、parsed-first 预览新旧名各一） |
| **归属** | ✅ 随本刀修复（分支 `fix/ic-bug-50-rename-time-reserved-word`，决策 D-034） |

## IC-BUG-54 — 已关闭条目内部仍用无限定现在时描述旧实现 🟡 P2

| 字段 | 内容 |
|------|------|
| **根因** | 本账本把同一条事实在**七处**各写一遍：总览表、卡片、M-1/M-2 扫描表、分诊表、任务表、track 文件、必读入口。关闭一条缺陷时，人只会去改自己想得起来的那几处，**卡片正文与任务行「内容」列几乎从不更新**——它们本是「发现时的描述」，却用无限定的现在时（「当前」「从不」「仍」「尚未」「未排期」）写成，读起来像现状 |
| **发现路径** | PR #109 的 codex 复核（第 6 轮）。⚠️ **同一类错误在该 PR 中连续出现五次**：只扫改过的三个文件 → 漏标 26/27 → 漏标 43/44 → 漏改 `active.md` 的平行叙述 → 漏改 M-1/M-2 扫描表。每次修完都以为收口了，下一轮又从新位置冒出来——这本身就是「冗余度高到任何单点修改都不可能自洽」的证据 |
| **具体实例（PR #109 评审逐条列出，未在本刀修复者）** | **卡片正文**：`open.md:499`（IC-BUG-29「当前为零——agent 从不上报」）、`:555`（IC-BUG-33 同）、`:589`（IC-BUG-35 归属仍「未排期」）、`:603/:606`（IC-BUG-36「尚未查实」「恢复 IC-2a 前必须查实」「未排期」——**答案其实就写在 :608**）、`:621/:623`（IC-BUG-37「`IsProcessed` 当前忽略」「未排期」，已随 IC-5 关闭）、`:648`（IC-BUG-39「未排期」，已随 IC-3 关闭）。**任务行「内容」列**：`consistency-ingest.md:256`（IC-2b ✅ 却仍说当前同步在无消费者时入队）、`:259`（IC-5 ✅ 却仍说当前没有启动复位）。**设计与入口文档**：`docs/design/consistency-and-ingest.md` 与 `docs/tasks/active.md:16-19` 仍写「Agent 数据面**从未跑通**、当前只有 webhook 写索引」——该前提已被 IC-1/IC-2a/IC-3 推翻并有 live 证据 |
| **后果** | 读者进入单张卡片而不读到末尾的关闭补记，会把已完成项继续当成当前缺陷；新实现者按设计文档与 `active.md` 判断现状，会**重复安排已经完成的 IC-1/IC-2a/IC-3 工作**。这与总览行、卡片标题的 ✅ 直接冲突，且冲突方向是「让人多做已做过的事」 |
| **修复（评审建议的系统性修法，本刀只做了一半）** | ① **任务表**：在表前统一声明「内容列是开工前基线快照」——**已随 PR #109 落地**；② **卡片**：把正文里的「当前/从不/仍」统一改成「**发现时／修复前**」，并在「归属」字段写明实际关闭归属；③ **设计与入口文档**：把已被推翻的前提就地更正，而不是留着让人误读。②③ 未做 |
| **验收** | 对每一条已标 ✅ 的缺陷，其卡片正文与任务行不得出现无限定的现在时状态断言；机械检查：取总览表的已关闭 ID 集，扫其卡片正文中的「当前/从不/仍/尚未/未排期」，命中即需带「发现时/修复前」限定 |
| **⚠️ 范围争议（如实记录）** | PR #109 评审把本条判为**阻塞该 PR**；协调者提出异议——评审自己在上一轮对「分诊表仅收录 31 条」等问题的裁决是「**未被本提交扩大**的存量问题…不阻塞本 PR」，而本条绝大多数实例由 IC-2a/IC-2b/IC-3/IC-5/PR #97 等更早的刀留下，本刀既未扩大也未触碰。最终按后一标准处理：**本刀只修自己造成的自相矛盾**（IC-BUG-44 卡片、IC-SEC-2 任务行 `:255/:285`）+ 加基线声明，其余立本卡。留此记录是为了让下一个人知道这里判过一次、依据是什么 |
| **归属** | 未排期。纯文档整理，无代码风险；建议与「分诊表仅收录 31 条（42…53 未收录）」「`open.md:203/:300` 标题与总览行标记不一致」两条存量一并做 |
| **B 重判（2026-10-27）** | **不挡试点** — 账本自身的卫生问题（已关卡片残留现在时表述），无任何运行时影响；「内容列是基线快照」声明已随 PR #109 落地（`consistency-ingest.md` 任务清单表前）。证据：`consistency-ingest.md:257-259`（基线声明；原引 :246-248 为旧分诊理由，2026-10-27 更正） |

---

## 关联入口

- 决策记录：[`DECISIONS.md`](../../../DECISIONS.md) **D-030**（写入准入与一致性模型）
- 设计文档：[`docs/design/consistency-and-ingest.md`](../../design/consistency-and-ingest.md)
## IC-BUG-51 — sha256 / size / 上传字节来自三次独立读，可描述不同版本 🟠 P1 ✅ 已修（分支 `fix/b7-ic-bug-51-single-read-hash`，PR #140）

> **定级**：立卡时定 🟡 P2，**经 PR #107 review 上调为 🟠 P1**——静默的索引↔对象失配正是本 track 要消灭的那一类，且它是 IC-11…13 对账的硬前置；触发条件的稀有性不折抵后果的性质。以下「根因/后果」等列为发现时快照，修复形态见末行「修复记录」。

| 字段 | 内容 |
|------|------|
| **根因** | `UploadFile` 对同一个文件做了**三次互不相干的读**，每次都重新打开/重新 stat：① `os.Stat`（`uploader.go:168`）得出 `fileSize`/`uploadSize`，并在 `:206` 快照出 `current` 版本；② `fileSHA256(task.LocalPath)`（`:190`）**另开一次文件**，从头哈希全文；③ `singlePartUpload` 的 `os.Open`+`PutObject`（`:285,:297`）**再开一次**，把字节流交给 MinIO。三次之间没有任何锁、租约或版本复核，文件在此期间被改写时，`result.SHA256 = sha`（来自②）、`result.SizeBytes = uploadSize`（来自①）与对象里真正的字节（来自③）**会分别属于不同版本** |
| **精确位置** | `agent/internal/uploader/uploader.go:168`（stat）、`:190`（`fileSHA256`）、`:206`（版本快照）、`:238-239`（`result.SHA256` / `result.SizeBytes` 赋值）、`:285-297`（第三次读 + PutObject）；multipart 路径共用②的 `sha`，同样成立 |
| **后果** | CP 的 `file_entries.sha256` / `size_bytes` 可能**与 MinIO 里的对象不符，而两端都认为上传成功**。这不是「某次上传失败」，而是**索引与对象静默失配**——正是本 track 要消灭的那一类。另：`PutObject` 返回的 `info.ETag` 已经被取到并填进 `UploadResult.ETag`，它**精确描述了实际上传的字节**，却没有任何地方拿它与本地重算值比对——手边就有的校验信号被浪费了。声明给 MinIO 的 `size` 也来自①，而 **minio-go 会把 `*os.File` 包成 `io.NewSectionReader(f, offset, size)`**（`api-put-object-streaming.go:649` 的 `putObject`，因 `*os.File` 同时是 `io.ReaderAt` 与 `io.Seeker`）——**上传的字节区间被钉死在 `[offset, offset+size)`**。由此两半性质不同，**只有一半是静默的**：**文件增长 → 多出来的尾部根本不在区间内，静默丢失**（对象看起来正常、上传报成功）；**文件缩短 → 可读字节少于声明的 Content-Length，请求失败**（响亮，不会静默成功）。⚠️ **这条结论的适用范围很窄，不要当成完整分类**——它只覆盖「**文件始终是同一个 inode、且只考察相对首次 stat 的尺寸单调变化**」。在该范围内：仅**增长**静默（尾部丢失、上传仍报成功），**缩短**响亮失败。**范围之外至少还有三种同样静默的情形**（PR #107 三轮 review 补充）：①**同尺寸原地改写**——长度不变、内容变，既不越界也不短读；②**truncate 后又在读取期间涨回原尺寸**——可能读到跨版本的混合字节且上传成功；③**路径被同尺寸的新 inode 原子替换**（写临时文件再 rename，日志轮转的常见做法）——不属于「原地改写」，但三次读会打开不同的文件。另有 ④ `offset>0` 的 tail 路径本身就是「哈希全文、只传后缀」，**当前被 executor fail-closed 挡着**（IC-BUG-46），不是现在可达的生产场景，但 IC-15 做 tail 时必须一并解决。（①③ 也正是 **IC-BUG-48** 的盲区，两条同源。）⚠️ minio-go 那段是**读 v7.0.91 源码得出的推断，未实测**；立卡时只核实了本仓库三次读的事实 |
| **与 `close_wait` 的关系** | `close_wait` 只是 **500ms 空闲去抖**（代码注释自承 "approximates"），**不保证写入方已关闭文件**，所以「上传期间文件仍在变」不是臆想的边界，而是 tail / 日志类写入方的常态。IC-BUG-45/48 是同一块地的邻居：45 是偏移推进时机，48 是身份靠推断，**51 是同一次上传内部的自相矛盾** |
| **修复** | 让**哈希与上传共享同一次读**：`io.TeeReader(f, sha256.New())` 包住交给 `PutObject` 的 reader，上传完成后取 hash——此时 `sha256` 按定义精确描述「实际送上去的字节」，不可能失配；`size_bytes` 同样改为取自该次读的计数（`io.Counter` 或 PutObject 返回的 `info.Size`）而非①的 stat。multipart 路径同理，逐片 Tee 后汇总。**可选加固**：上传后用 `info.ETag` 与本地重算的 MD5（单片）或分片 ETag 列表（多片）复核，把「手边的校验信号」真正用起来（与 IC-BUG-48 的 ETag 验证同一套基建，宜同刀） |
| **验收** | 构造「上传进行中文件被追加/截断」的用例（慢 reader 或在 PutObject 期间写源文件）：上报的 `sha256` 必须等于对象实际内容的 sha256（用 `mc cat \| shasum` 核），`size_bytes` 必须等于对象的 `size`；变异——退回两次独立读，该用例必须变红 |
| **归属** | 未排期。**是 IC-11…13（分片对账）的硬前置**：对账的全部前提就是「DB 记的 sha256/size 可信」，本条不修则对账会把好对象判成不一致、也会把坏对象判成一致。宜与 **IC-BUG-48**（ETag 验证）同刀，两者共用同一套校验基建 |
| **B 重判（2026-10-27）** | **挡试点**（返工 1 修订） — 三次独立读之间文件被改写时，**成功上报**的 sha256/size 可与对象实际字节不符，且判重会跳过补传——尺寸/mtime 判重只是候选过滤，不校验已传字节，不构成兜底（原「尺寸一变即自愈」理由删除）。评审以生产 `UploadFile` + mock ObjectStore 实测复现：先哈希 AAAA、读取前原地改 BBBB，返回成功、上报旧哈希、`IsProcessed=true`（`bin/review-r1-probe.log` TestReviewR1HashMismatch——生产函数 + mock，非 live）。**B7 必修**：哈希与上传共享同一次读（TeeReader），宜与 48 同刀。证据：`uploader.go:168,190,238-239,284`（三次独立读，2026-10-27 复核仍在）；`executor/reports.go:35-41`（该哈希直接进入上报） |
| **✅ 修复记录（2026-11-06，PR #140；同日返工 1 修非连续分片阻断）** | 分支 `fix/b7-ic-bug-51-single-read-hash`（基于 master `e14ed72`）。**改法**：① 单片路径删独立 `fileSHA256` 预读，`PutObject` 的 reader 改为 `countingTeeReader`（TeeReader+计数，内层 `io.LimitReader(f, size)` 钉住声明前缀——返工 2：真实 SDK 下文件增长时不加 LimitReader 会响亮失败，加了则确定地上传前缀，已用 httptest+真实 minio-go 钉住）同时喂全文 sha256 与 md5，`SizeBytes` 取该次读计数，读完后核对计数＝声明 size，不等响亮失败（`errByteCountMismatch`）；另用返回的 `info.ETag` 与送达字节 md5 交叉核对（ETag 不可比时跳过，不依赖它）。② 分片路径：同一全文 sha256 **按片号在 1..N 循环内逐位喂入**——返工 1 阻断修复：远端已有非连续片（如 {1,3} 缺 2）时，旧实现先把全部已传片喂哈希（1+3+2）再传缺片，与对象拼装顺序（1+2+3）不符且各片等长、大小闸拦不住；现改为先把全部远端片 ETag 核对一遍（尽早发现尽早丢弃），哈希喂入移入片号循环、每个片在它自己的位置上（已传片重读本地区间、缺片边传边 Tee），且 `CompleteMultipartUpload` 收到的列表按片号升序重建（minio-go v7.0.91 不排序）。核对不一致/ETag 不可比/短读→`errStaleRemoteParts`→沿用现有 `discardStaleUpload`（先落盘 abort 意图再 abort）从头传。③ tail（offset>0）uploader 侧显式报错——executor 的 terminal 闸是唯一权威（错误不会在那里被重试），这里只是第二道防线，防止未来新调用方绕过 executor。④ `processed_files` 结论（返工 3 收窄）：写入的是入队时四元组；**当存在下一次候选检查且入队四元组发生变化（秒级 mtime 或 size）时可重采**；不保证检查一定被触发（fsnotify 路径靠 seen 去重、无周期重扫），也不覆盖同秒同尺寸改写（明确留给 IC-BUG-48）；无需改表，已补测试钉住。**ETag 实测结论**（`bin/b7-ic-bug-51/poc.md`）：MinIO（自持镜像 RELEASE.2025-04-22）与 SeaweedFS CE 4.48 的分片 ETag **均为该片字节的 md5 十六进制**（3 片×5MiB 逐一比对全中，单 PUT ETag 同样＝md5），两后端均可安全续传，无需降级。**验收**：两个红测试（单片原地改写、续传陈旧分片）变绿；另补非连续片（{1,3} 缺 2，fake 按片号拼装）/远端列表与 SQLite 不一致/截短响亮失败/真实 SDK 增长前缀/续传 ETag 一致不重传（mock 计数）/ETag 不一致丢弃从头传/ETag 不可比丢弃/短读不 panic；变异测试 4 个全红（a 恢复预读、b size 取 stat+拆计数闸、c 跳过 ETag 核对、r1 恢复先喂已传片；b 需同时拆计数闸才可活，如实记录）；`go vet` + `go test -race` + `gofmt`（本 PR 文件）全绿；integration（真 MinIO）全绿（含修复两个 master 上就坏的存量集成测试）；两后端 smoke 全绿。未动 proto/CP/webui/表结构。**残余**：IC-BUG-48 的判重面（同秒同尺寸改写永不重采）不在本刀，卡片仍开着 |

## IC-BUG-52 — `dry_run_limit` 收了不用：请求 50 静默只得 10 🟡 P2

| 字段 | 内容 |
|------|------|
| **根因** | `dry_run_limit` 走的是**一条半截的链路**：CP 接收并校验（`<=0` 补 10、`>50` 夹到 50），**在响应端按它裁剪**（`for i, f := range result.GetFiles() { if i >= req.DryRunLimit { break } }`），但构造 `ServerMessage_PushRule` 时**不把它带给 agent**——`PushRuleCommand` / `CollectionRule` 里不存在这个字段。agent 侧是**硬编码常量** `defaultDryRunLimit = 10`，与请求无关，达限即 `filepath.SkipAll`。**于是 1–10 的请求值真实生效（CP 裁剪），11–50 被 agent 的固定上限压成 10** |
| **精确位置** | `controlplane/internal/api/handler/agents.go` 的 **`TestRule`** 函数内：校验与夹取、构造 PushRule（未携带）、响应端按 limit 裁剪（**正是这一处让 1–10 生效**）。⚠️ 不要与 `grpcserver` 的 `handleDryRunResult` 混淆——那是 agent 回传结果的投递路径，不是本条所述的下发路径。⚠️ **行号刻意不写**——PR #109 给该文件加了 126 行，原记的 `:616-621`/`:643-656`/`:672-673` 已全部打偏；按函数名定位，不要按行号；`agent/cmd/agent/main.go:1096`（`const defaultDryRunLimit = 10`）、`:1136-1137`（达限 `filepath.SkipAll`，无截断日志）；`proto/v1/agent.proto` 的 `PushRuleCommand` / `CollectionRule` 无 limit 字段，`DryRunResult` 只有 `rule_id`/`files`/`error`，**无截断或总数字段** |
| **后果** | **匹配数超过 10 时**，调用方（Web UI / SDK）请求 50 条预览**最多仍只拿到 10 条，且没有任何提示**——没有截断标记、没有警告、没有错误（`DryRunResult` 里压根没有这类字段）。API 契约上这个参数看起来完全生效（它被认真校验并夹取到 50），实际**有效上限恒为 10**。规则模板改错时，预览只看 10 条会让人误以为「匹配面就这么大」 |
| **发现经过** | **PR #107 二轮 review 中被顺带撞见**——起因是核对 `docs/tasks/archive/phase-3-rft.md` 的「已落地」措辞是否过强，该文『`config.toml` 新增』一节要求 `config.toml` 新增 `[collection].dry_run_limit`（注释写明「上限 50」），核实后发现 agent 既无该配置项、也不接收下发值。⚠️ **立卡时把性质写成了「参数收了不用」，三轮 review 读码证伪**（漏看了 CP 响应端的裁剪）——本条本身就是「只验证支持自己结论的那一半代码」的实例 |
| **所属模式** | ⚠️ **不是**「参数收了不用」的第 4 个实例——立卡时如此归类，**经 PR #107 三轮 review 证伪**：该参数在 CP 响应裁剪端**确实生效**（1–10），并非收了不用。它属于另一种形态：**同一个参数由两端各自设限，而其中一端从不知道另一端的值**，于是对外承诺的上限（50）与实际能力（10）长期不一致且无人发现。暂不立类（仅此一例） |
| **修复** | 三选一，**建议 (a)**：(a) proto 增字段（只增不改，符合 `buf breaking` 约束——**三轮 review 已确认相容**，且在 `DryRunResult` 增 `truncated`/`total` 同样相容）→ CP 下发 → agent 用下发值、无值时回落 10，并在结果里带「是否被截断」标记；(b) 若判定该参数不该存在，则 CP 侧直接删掉接收与夹取，避免契约撒谎；(c) 最小止血：CP 在 `dry_run_limit != 10` 时返回 warning 说明「该参数当前不生效」。**不接受维持现状**——一个被认真校验却永不生效的参数，比没有这个参数更糟 |
| **验收** | 请求 `dry_run_limit=50` 且 base_path 下有 >10 个匹配文件 → 预览返回 50 条（或返回 10 条但带明确的截断标记）；变异：agent 端改回硬编码 10，该用例必须变红 |
| **归属** | 未排期。**不阻塞任何在途刀**；宜与归档的 `docs/tasks/archive/phase-3-rft.md` 遗留项一并清理 |
| **B 重判（2026-10-27）** | **不挡试点** — dry-run 是预览辅助，1–10 条真实生效，缺截断标记属 API 易用性缺口，无数据风险。证据：`agent/cmd/agent/main.go:1096,1136`、`agents.go:654-658,711`（2026-10-27 复核） |

- 已关闭 Bug：[`closed.md`](closed.md)
- 当前活跃任务：[`../active.md`](../active.md)

## IC-BUG-53 — watcher 的 seen 语义是「已交付」而非「已持久入队」，下游提交失败只 Warn、重试机会因此丧失 🟡 P2

| 字段 | 内容 |
|------|------|
| **根因** | watcher 侧把事件送进内存 channel（`emitBlocking` 返回 true）就算「处理完毕」并记入 `seen`——但 `emitBlocking=true` **只证明事件进了 channel，不证明下游已持久入队**。消费端 `runWatcher` 收到事件后调 `submitFile`，其中 `exec.Submit` 失败（SQLite busy timeout、磁盘 I/O 等）**只打一条 Warn**。此后该文件若不再变化（日志轮转后的旧文件、一次性落地的文件），就再没有任何事件触发，**当前 watcher 生命周期内永不被采集——没有持久重试状态，只有日志**。安全网重扫（IC-BUG-44）对它**帮不上忙**：重扫复用的是同一个 `seen`，初扫交付后 Submit 失败的文件已被标记，**重扫会一直跳过，只有重启/重建 watcher（新 seen map）才能恢复**。`IsProcessed` 出错后代码仍会继续调 `Submit`，它不是本卡所述漏采的直接原因，主要风险是**重复提交**（与 IC-BUG-42 同向） |
| **精确位置** | `agent/cmd/agent/main.go` 的 `submitFile`：`exec.Submit` 失败分支与 `IsProcessed` 出错分支，两处均只有 `logger.Warn` 后继续；watcher 侧的 seen 语义见 `agent/internal/watcher/watcher.go` 的 `scanFile` / `markSeen`（「交付成功即记 seen」） |
| **范围（两条路径受影响程度不同）** | ① **初扫路径（pollScan→scanFile）自 PR #100 F1 起即受影响**——F1 的注释只承诺「发送层失败可重试」（emitBlocking 返回 false 时不标 seen），从未承诺「下游持久化失败可重试」，这是既有行为，非 IC-BUG-44/43 引入；② **实时 fsnotify 路径**在 PR #108 的 F1 修复中曾把 markSeen 加到实时交付后，**codex 复审 P1 证实那会挡掉溢出重扫对实时交付文件唯一的一次重试机会**（无界静默漏采 vs 有界重发放大），已按裁决撤回——**实时路径现在保留了重试机会**，见 `loopFsnotify` 注释里的交换论证。③ close_wait 路径（flush/recheck/rescan）保留「交付即记 seen」：F3 的恰一次仲裁依赖它，且其行为与 ① 同源、非本刀新增退化 |
| **后果** | 下游一次瞬时提交失败 → 该文件永久漏采（当前 watcher 生命周期内）。与 IC-BUG-37/47/44 同一族——「文件静默不被采集」正是数据面最忌讳的失败类别，区别只在于丢失发生在交付之后、入队之前这一段 |
| **修复** | 长期形态是**交付→持久化闭环**：下游持久入队后向 watcher 回传确认（FileEvent 携带 ack 回调或独立的 ack channel），确认到达才记 seen；需处理 ack 丢失/顺序/泄漏，并与 executor 的重试退避层对齐（「任务入队失败」与「任务执行失败」是两层，ack 语义要定清楚）——跨 watcher 与 main 的边界，**独立一刀**。在闭环落地前，初扫/close_wait 路径的文件没有运行期兜底（安全网重扫被同一 seen 挡住），唯一恢复手段是重启/重建 watcher；也可考虑先修 submitFile 的静默失败本身（失败可见化/重试/阻塞消费），但同样动下游语义，宜单独评估 |
| **验收** | 构造 Submit 失败（mock executor 返回错误）→ 文件在重启后的初扫中必须被重新提交；ack 闭环落地后：Submit 失败的文件在确认缺失时必须被重新交付，且恰一次仲裁（PR #108 F3）不因 ack 机制破坏 |
| **定级理由** | 🟡 P2 而非 P1：触发条件是「下游 `exec.Submit` 失败 + 文件此后不再变化」两个条件的交集——而 Submit 失败本身通常伴随基础设施异常（SQLite busy timeout、磁盘 I/O），这类异常同时会被其它链路暴露并留下可检索的 Warn 日志，且丢失范围限于当前 watcher 生命周期（重启/重建 watcher 用全新 seen map 的初扫即全量兜底）。⚠️ 降级理由**不是**「安全网重扫会兜住」——重扫复用同一个 seen，对本条覆盖的文件它恰恰一直跳过。后果仍属「静默漏采」族（仅剩日志、无持久重试状态），高于一般正确性缺陷，不宜 P3 |
| **发现路径** | PR #108（IC-BUG-44/43 + 评审 F1/F2/F3/P1/P2）的 codex 复审：P1 指出 F1 的 markSeen 挡掉了溢出重扫的重试机会，协调者复核后裁决按 (b) 撤回实时路径 markSeen（保留有界重发放大），并把「seen ≠ 已持久」这个全局洞立卡为本条 |
| **归属** | 未排期。修复归属就是上面 (a) 那条闭环的刀；与 IC-BUG-42（重复提交同源：都是交付/入队边界的状态语义）关联紧密。⚠️ IC-BUG-44 的安全网重扫对本条覆盖的文件**没有**兜底作用（同一 seen），唯一的运行期恢复手段是重启/重建 watcher |
| **B 重判（2026-10-27）** | **不挡试点**（返工 1 修订：删无据低频假设，兜底改写为可执行规程、列入 B7 运维文档清单） — 规程：**监测 agent 日志 `agent: submit task failed` → 基础设施恢复后重启 agent → 核对补采**。重启可恢复有代码依据：`processed_files` 仅在成功 ack 时写入（`queue/reports.go:96-99`，`if uploaded` 分支），此次 Submit 失败不会新增**当前候选版本**（rule_id + local_path + mtime + size）的 processed 记录——可能仍存在旧版本的成功记录（processed_files / completed 任务行），不影响恢复：当前版本 `IsProcessed`=false（`queue.go:721-726` 按四元组比较），基础设施恢复、源文件与规则仍在且匹配时，重启后初扫以全新 seen 重新交付（`watcher.go:486`）并尝试入队（评审 r2 探针实测：旧版本记录在场、新版本 INSERT 被拒后重开队列 + 初扫 → pending=1，`bin/review-r2-recovery.log`——真实 queue/submitFile/watcher，非 live）；实时路径保留重试机会但不自动重试。证据：`agent/cmd/agent/main.go:897-899`（Submit 失败只 Warn，2026-10-27 复核） |

---

## IC-BUG-55 — 失败上报把 `bytes_transferred` 记成整文件大小 🟠 P1

| 字段 | 内容 |
|------|------|
| **⚠️ 立卡时的原始断言已被证伪（PR #121 评审，2026-09-25）** | 原卡称「`SizeBytes` 上报的是入队旧值，成功路径也不符」。**不成立**：`agent/internal/executor/reports.go:35` 确实先填 `task.FileSize`，但**紧接着 36-41 行**在 `result != nil` 时用 `result.SizeBytes` 覆盖，而 `uploader.go:238-239` 把上传时重新 `os.Stat` 得到的 `uploadSize` 写进该字段。**成功路径上报的就是实际上传的字节数**，`file_entries.size_bytes` 没有问题。立卡时只读了 `:35` 就下结论，漏读了下面 6 行。 |
| **真正残留的根因** | 只有**失败路径**。`uploadErr != nil` 时 `result == nil`，覆盖不发生，`SizeBytes` 保留 `task.FileSize`；而 `controlplane/internal/indexer/indexer.go:266-280` 的 `CreateUploadLog` 在 `if result.GetSuccess()` 块**之外**，把该值同时写进 `upload_logs.size_bytes` 与 `upload_logs.bytes_transferred`，`status='failed'`。⚠️ 「在 success 块之外」**不等于「无条件」**：bucket 查询或规则元数据查询硬错误时函数会在写日志前 return（探针实测 `err=indexer: get bucket "deleted-bucket": bucket gone` → `uploadLogCalls=0`），此时 agent 收不到 ack 会持续重报。**不要把 `upload_logs` 当作完整的失败审计。** |
| **后果（⚠️ 立卡时低估了）** | 一次**一字节都没传成**的失败，在 `upload_logs` 里记作「已传输 <整个文件大小> 字节」。**该列今天就有消费方**：`GET /api/v1/upload-logs` 投影它（`events.go:545-549`），Web UI 的**失败行**展开渲染「已传输 X / Y」（`pages/Logs/index.tsx:105-115`，`rowExpandable` 只对 `status === 'FAILED'` 生效）。而 D-027 设计该字段的目的正是「失败行内嵌错误 + 重试轨迹」要**展示部分进度**——本缺陷让每次失败都显示「已传输整个文件」，**把该功能的意图完全反转**，操作员今天就在看错误数字。将来做「实际传输量」统计或对账时，该列还会系统性偏高。（立卡时写「今天没有消费方」是错的，由 PR #121 第 2 轮复审证伪。） |
| **不影响的面（已核实）** | `file_entries.size_bytes` 只在成功时写入（`indexer.go:214-236` 在 `if result.GetSuccess()` 块内），值来自 uploader 的当前 `uploadSize`，**正确**。webhook 路径（`source='minio_event'`，`events.go:899-1007` → `indexer.go:564-587`）写的是事件里的对象真实大小，**也正确**。⚠️ Dashboard 的 `storage_bytes` 会对 `file_entries.size_bytes` 做 `SUM`（`read_queries.go:464-470`）——**它消费的是成功路径那一列，不受本条影响**（立卡时写的「read/list API 只是回显」不准确，一并订正）。 |
| **建议处理** | 🟠 P1，但**不挡目标 A**（采上去/查得到/下得来不受影响），故仍可推到第 3 步。⚠️ **推后的理由不再是「没有消费方」（那是错的），而是「不挡 A」。** **修法只有一条实际可行**：(a) 失败时把 `BytesTransferred` 置为 uploader 实际传输量（拿不到就置 0）——这才符合 D-027 的原意。
⚠️ **「不填该列、由 UI 显示未知」行不通**：该列契约是 `BIGINT NOT NULL DEFAULT 0`（迁移 000001:181）、Go `int64` 非指针（`models.go:539`）、JSON 无 `omitempty` 恒返回（`events.go:548-549`）——不赋值得到的是 `0`，UI 会显示「0 B / X」而不是未知；而 D-027 **明写「`bytes_transferred` 为 0 也是有效值、语义明确」**，把失败态的 0 一律解释成「未知」会抹掉「真实零进度」这个语义。若确实需要表达「未知」，那是**契约变更**（列可空 + `*int64` + `omitempty`，或加一个 presence 标志），得单独拍板，不是本卡的备选项。
**随第 3 步「IC 账本按 A 的标尺重判」时定级。** |
| **发现与订正** | 2026-09-25 排查 PR #118 独立评审 P1 时立卡，**同日经 PR #121 的 codex 独立评审证伪核心断言并收窄至当前形态**。保留本卡而非撤销，是因为失败路径的语义问题真实存在（与 IC-BUG-49「前提被完全证伪」不同）。 |
| **B 重判（2026-10-27）** | **不挡试点** — 仅失败行的进度展示数字错误（显示「已传输整个文件」），无数据风险；Logs 页错误信息本身可见；成功路径无问题（PR #121 复审定案）。证据：`agent/internal/executor/reports.go:35,39`、`indexer.go:266-280`（2026-10-27 复核） |

## IC-BUG-56 — 过期凭据返回 `InvalidAccessKeyId`，agent 的「刷新后立即重试」不触发 🟡 P2

| 字段 | 内容 |
|------|------|
| **现象** | STS 凭据真正过期后，存储返回 `InvalidAccessKeyId`（HTTP 403），而 agent 的「作废凭据 → 刷新一次 → 立即重试」兜底只认 `AccessDenied`（`agent/cmd/agent/main.go:617` `isAccessDenied`）。过期凭据的上传因此走普通失败路径：进入退避（`agent/internal/executor/executor.go` `defaultRetryDelays`，首档 1 分钟），每次耗掉一次重试次数。 |
| **来源** | 存储层调研（PR #124）报告 §4 末尾「附」：三家（含 MinIO）对过期 STS 凭据都返回 `InvalidAccessKeyId`。⚠️ 该结论是**现场记录**——`research/storage-layer-eval/results/probe*/` 里「expired STS creds denied」一项均为 `SKIP`（`EXPIRY_TEST!=1`，需等 15 分钟），原始输出未留存；可用 `EXPIRY_TEST=1` 重跑探针复核。已留存的同类证据：篡改 session token、缺 session token 两种情形，SeaweedFS 返回的也是 `InvalidAccessKeyId`（`results/probe-neg/seaweedfs-loose-run.jsonl` G1.8 / G1.9）。 |
| **后果（立卡时核实，比报告措辞轻）** | 报告写「这条兜底路径不会触发」，属实；但**不会卡住**：主路径是后台每分钟一次的检查（`main.go:405` 起的 ticker），凭据剩余不足 10 分钟（含已过期）即刷新。所以机器休眠唤醒后，最多约 1 分钟内凭据会恢复。真实代价：①唤醒后这一分钟内开始的上传各失败一次，推迟至少一个退避档；②每个这样的任务白耗一次重试次数；③CP 长时间不可达时，无论错误码是什么都刷新不了——这种情形与本卡无关，属于重试预算问题。 |
| **建议处理** | `isAccessDenied` 同时识别 `InvalidAccessKeyId`（以及可能的 `ExpiredToken`），走同一条「刷新一次 → 重试」路径；第二次仍失败照旧终止（`ErrTerminalUpload`）。注意不要把「凭据从未有效」（配置错误）误判成可无限刷新的情形——现有路径只刷新一次，已经有界。 |
| **定级** | 🟡 P2，不挡目标 A，可推；随第 3 步账本重判时复核。 |
| **附带事实** | minio-go v7.0.91 会把 `AssumeRole` 的 `DurationSeconds < 3600` 钳成 3600（`pkg/credentials/assume_role.go`），CP 想缩短凭据有效期时须绕开它。 |
| **发现** | 2026-10-03 存储层调研时撞见，2026-10-12 随 D-037 文档 PR 立卡（此前只记在会话笔记里）。 |
| **B 重判（2026-10-27）** | **不挡试点** — SeaweedFS 上同类错误码已有实测：篡改 / 缺失 session token 均返回 `InvalidAccessKeyId`（`research/storage-layer-eval/results/probe-neg/seaweedfs-loose-run.jsonl` G1.8/G1.9）；**过期场景本身待实测**（探针当时 SKIP，需 `EXPIRY_TEST=1` 重跑）。影响有界：后台每分钟刷新，唤醒后约 1 分钟内恢复，代价 = 几个任务各失败一次 + 一档退避。证据：`agent/cmd/agent/main.go:617-624`（`isAccessDenied` 只认 `AccessDenied`，2026-10-27 复核） |

## IC-BUG-57 — `init-seaweedfs.sh` 把 secret 放进命令行 argv 🟡 P2 ✅ 已修（2026-11-09，分支 `chore/b7-small-followups`，#143）

> 2026-10-27 里程碑 B 重判（B3-PR4）新立：IC-BUG-41 的 SeaweedFS 侧同类问题，
> 按「另立新卡、不偷换旧卡含义」处理（`bin/pr4.md` 新判据）。

| 字段 | 内容 |
|------|------|
| **根因** | （立卡时）`mc alias set ALIAS ENDPOINT AK SK`（admin 与 CP 两个 alias）、`curl --user "AK:SK"`（AssumeRole 自检）三处把 secret 作为 argv 传递，执行期间同机任意用户 `ps -ef` 可见——与 IC-BUG-41 在 `init-minio.sh` 的形态相同。**B7（#138）后 `mc alias set` 两处已消除，当时尚余 `curl --user`（2026-11-09 已随本 PR 修复，见下方「修复记录」）**（详见「B7 进展」） |
| **精确位置** | （立卡时）`deploy/scripts/init-seaweedfs.sh:179-180`（admin alias）、`:254-255`（CP alias）、`:142-153`（`assume_role` 的 `--user "$1:$2"`）——行号为历史值，B7 后两处 alias 已不存在，见下行 |
| **后果** | 仅在脚本执行的几秒窗口内可见，且通常在运维自己的机器/跳板机上执行，实际风险低（与 IC-BUG-41 同判）。渲染器**无**此问题：`render-seaweedfs-configs.sh:120-148` 经环境变量向 python3 注密，secret 不进 argv |
| **修复** | `mc` 支持从环境变量读凭据（`MC_HOST_<alias>`）；curl 的 `--user` 可改 `--netrc-file` / `--config -`。与 IC-BUG-41 同修法，两脚本宜同刀 |
| **验收** | 脚本运行期间 `ps -ef` 输出不含任何 `SW_*_SECRET_KEY` 值；AssumeRole / CreateBucket / 预签名 GET 三项自检仍全过 |
| **归属** | 未排期。宜与 IC-BUG-41（`init-minio.sh` 同类问题）同刀 |
| **B 重判（2026-10-27）** | **不挡试点** — 执行窗口秒级、通常在运维自己的机器上，实际风险低；bootstrap 三项自检本就要求操作者在场。证据：`init-seaweedfs.sh:179-180,254-255,142-153`（历史行号，同上） |
| **B7 进展（#138，2026-10-31）** | `mc alias set` 两处已随 S3 客户端改为 AWS CLI（B7）而消除；凭据改为写入**私有 0700 目录、0600 权限**的 config/credentials 文件（`mktemp -d` + trap 清理，不进 argv 也不进全局 `~/.aws`）。**截至 2026-10-31 #138 合并时，argv 暴露尚余 `curl --user`**（`assume_role` 函数里的 `curl --user "$1:$2"`，即 AssumeRole 自检；不写行号以免漂移；已于 2026-11-09 随本 PR 修复，见下方「修复记录」）；另注：预签名 URL 进入 curl argv（预签名 GET 自检里的 `curl "${PRESIGNED_URL}"`）是**旧版就有的**短期凭据（5 分钟过期），非新增暴露。当时 IC-BUG-57 尚未关闭（curl --user 残留），计数不变 |
| **修复记录（2026-11-09，分支 `chore/b7-small-followups`，#143）** | `assume_role` 的 `curl --user "$1:$2"` 改为 `curl --config <file>`：`user = "AK:SK"` 一行由 **bash 内建 printf + 重定向**（无外部命令，密钥不进任何 argv）写入**私有 `OWN_AWS_DIR`（0700）内的 `mktemp` 临时文件（umask 077 → 0600）**，用完即删、EXIT trap 兜底删除。**先红后绿探针**（PATH 前置 curl 包装器记录 `"$@"`，等价于 `ps -ef` 可见的 argv）：master 版 argv 含 `--user AK:SK`（红），修复版 argv 只有 `--config <file>`（绿）——证据 `bin/followups/ic57/probe-red-green.txt`。**live 验收**：`FA_STORAGE=seaweedfs bash deploy/scripts/smoke.sh` = `SMOKE PASSED`（含 init-seaweedfs.sh 的 AssumeRole/建桶/预签名 GET 三项自检）。修复只涉 `assume_role` 一处；预签名 URL 进 argv 的旧有短期凭据暴露（5 分钟过期）**不在本卡范围、未改**。卡片关闭，计数 → 已关 40 / 未关 16 |

## IC-BUG-58 — 同路径并发上传无版本序：旧版本可覆盖远端新对象且不收敛 🟠 P1

> 2026-11-10 立卡（codex 评审 r3 阻断 3，用户拍板从 IC-BUG-48 拆出，不挡 48 关闭）。

| 字段 | 内容 |
|------|------|
| **根因** | 同一 rule/path 的上传没有版本序：入队守卫（返工 4 后）允许不同身份的版本并发入队；多 worker 并发执行；reporter 串行发送但远端 ack 不按发送顺序到达；watcher 交付后没有周期重扫。组合效果：旧版本 A 后完成 → PutObject 覆盖远端的新对象 B → A 的 ack 把账本回退成 A → 文件不再变化时无后续候选检查，B 长期不被采集 |
| **精确位置** | `agent/internal/queue/queue.go` 的 `EnqueueIfNoActive`（按版本守卫，允许多版本并存）；`agent/internal/queue/reports.go` 的 `CompleteReportedIdentity`（upsert 无版本序）；`agent/internal/executor/executor.go`（多 worker 并发）；`agent/internal/watcher/watcher.go`（交付后无重扫） |
| **后果** | 远端对象与账本最终停留在旧版本 A；当前文件 B 的内容已交付过（watcher seen 已记录），之后文件不变则永不重试。**注**：这不是返工 4 引入的新问题——master 上不同 mtime 的版本同样会触发（IC-BUG-42 一类）；48 的修复只是让保留 mtime 的版本也进入了这条路径 |
| **复现** | 账本回退实测：`bin/review-r3/` 的 `TestReviewR2ReverseAcks_NeverFreeReadSkip`（真实 queue，逆序 ack 后 `ledger_sha=sha-A`）。远端覆盖 + 无后续事件的组合为代码路径推演，未端到端复现（需真实对象与长时间静置） |
| **与 IC-BUG-42 的关系** | IC-BUG-42（`EnqueueIfNoActive` 不拦 `failed`）是本条的子情形：master 上不同 mtime 的版本即可并发；48 修复让保留 mtime 版本也进入该路径，故拆卡独立追踪 |
| **修复方向** | ① 同一 rule/path 的上传串行化（同一时间只允许一个活动任务，新版本等待或取消旧任务）；或 ② 持久化版本序（单调版本号/快照锚点比较），ack 只接受不早于账本当前版本的写入；③ 最终收敛：账本回退后安排一次重检查（持久化重检查队列），保证 B 最终被重采 |
| **B 判定（2026-11-10）** | **挡试点** — 用户 2026-11-10 确认试点存在**原地更新的文件**（文件名不变、内容增加、mtime 变化）。文件持续更新时，下一次更新会经哈希确认重采而收敛；但**最后一次更新**若碰上旧版本上传后完成（典型：旧任务失败退避重试后才完成），远端会静默停在旧内容、账本回退，直到下一次改动或 agent 重启——试点数据在窗口期内以旧内容对外可见。「agent 重启可自愈」是读码推演（重启后初扫重发现该文件并走判重链路），**未实测**。 |
