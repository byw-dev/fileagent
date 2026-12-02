# archive/ — 已归档 track 与一次性报告

> 本目录存放已完成（已收官）的 track 追踪文件与一次性报告。当前执行入口永远是
> [`docs/tasks/active.md`](../active.md)；每个被归档文件顶部有一行
> `<!-- status: archived; …; current-entry: docs/tasks/active.md -->` 注释标明出处。

## 本次归档（2026-12-03，HK-2）

| 归档文件（现位置） | 原位置 | 归档原因 | 归档日期 |
|--------------------|--------|----------|----------|
| [`core-completeness.md`](core-completeness.md) | `docs/tasks/core-completeness.md` | 已收官（冲刺收官 2026-07-05；CC-3 推后未入 backlog，去向与理由见归档的 `core-completeness.md` CC-3 行及文末收官注记） | 2026-12-03 |
| [`metadata-phase1.md`](metadata-phase1.md) | `docs/tasks/metadata-phase1.md` | 已收官（MT-1…MT-6，PR #69–#79） | 2026-12-03 |
| [`quality-gates.md`](quality-gates.md) | `docs/tasks/quality-gates.md` | 已收官（QG track 按里程碑 B 瘦身为 B1 落地完结，余量移交 backlog「QG 瘦身后剩余单元」） | 2026-12-03 |
| [`phase-3-rft.md`](phase-3-rft.md) | `docs/tasks/phases/phase-3-rft.md` | 已收官（历史规格「主体已落地」；遗留项逐条核对归 backlog） | 2026-12-03 |
| [`design-gap-analysis/00-scope-and-plan.md`](../../reports/archive/design-gap-analysis/00-scope-and-plan.md) | `docs/reports/design-gap-analysis/00-scope-and-plan.md` | 一次性报告（止血冲刺差异分析；P0/P1 均已修复合并） | 2026-12-03 |
| [`design-gap-analysis/01-controlplane.md`](../../reports/archive/design-gap-analysis/01-controlplane.md) | `docs/reports/design-gap-analysis/01-controlplane.md` | 同上 | 2026-12-03 |
| [`design-gap-analysis/02-agent.md`](../../reports/archive/design-gap-analysis/02-agent.md) | `docs/reports/design-gap-analysis/02-agent.md` | 同上 | 2026-12-03 |
| [`design-gap-analysis/03-webui.md`](../../reports/archive/design-gap-analysis/03-webui.md) | `docs/reports/design-gap-analysis/03-webui.md` | 同上 | 2026-12-03 |
| [`design-gap-analysis/04-sdk-python.md`](../../reports/archive/design-gap-analysis/04-sdk-python.md) | `docs/reports/design-gap-analysis/04-sdk-python.md` | 同上 | 2026-12-03 |
| [`design-gap-analysis/05-contracts.md`](../../reports/archive/design-gap-analysis/05-contracts.md) | `docs/reports/design-gap-analysis/05-contracts.md` | 同上（V-1…V-4 已成文至 `docs/design/contracts.md`） | 2026-12-03 |
| [`design-gap-analysis/06-e2e-verification.md`](../../reports/archive/design-gap-analysis/06-e2e-verification.md) | `docs/reports/design-gap-analysis/06-e2e-verification.md` | 同上 | 2026-12-03 |
| [`design-gap-analysis/07-summary.md`](../../reports/archive/design-gap-analysis/07-summary.md) | `docs/reports/design-gap-analysis/07-summary.md` | 同上（冲刺回顾） | 2026-12-03 |
| [`phase3-readiness-audit.md`](../../reports/archive/phase3-readiness-audit.md) | `docs/reports/phase3-readiness-audit.md` | 一次性报告（2026-05-06 Phase 3 就绪审计；2026-07-03 抽查的 B-1、B-2、B-5、B-6 当时已修复；B-7 OIDC 回调仍为预留 501，判可接受 ⚪ P3） | 2026-12-03 |
| [`T3-5_audit_checklist.md`](../../reports/archive/T3-5_audit_checklist.md) | `docs/reports/T3-5_audit_checklist.md` | 一次性报告（T3-5 审计执行清单） | 2026-12-03 |
| [`t3-5-audit-2026-05-12.md`](../../reports/archive/t3-5-audit-2026-05-12.md) | `docs/reports/t3-5-audit-2026-05-12.md` | 一次性报告（T3-5 审计结果，2026-05-12） | 2026-12-03 |
| [`ic-2a-poc.md`](../../reports/archive/ic-2a-poc.md) | `docs/reports/ic-2a-poc.md` | 一次性报告（IC-2a PoC 决策闸门记录） | 2026-12-03 |

同一提交删除（未归档，见 git 历史）：

- `docs/design/fileagent_design_complete.docx` — 过时的整体设计导出稿，现行设计以 `docs/design/` 各分册为准。
- `docs/tasks/changelog.md` — 历史记录索引（兼容入口），内容已由 `DECISIONS.md`、`docs/tasks/active.md` 与 git 历史覆盖。

`phase-0.md`、`phase-1.md`、`phase-2.md` 为本次之前已归档的历史完成记录（原位于 `docs/tasks/phases/`）。
