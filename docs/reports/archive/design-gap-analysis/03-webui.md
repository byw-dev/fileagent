<!-- status: archived; archived-on: 2026-12-03; current-entry: docs/tasks/active.md -->

# 03 — Web UI 与设计文档对照

> 对照基准：`docs/design/system-design.md` 第七章
> 标记：✅ 一致 ⚠️ 有出入 ❌ 缺失/错误 📝 设计未覆盖

---

## 1. 技术选型与结构（§7.1 / §7.5）

✅ 全部符合：React 18 + AntD 5/ProComponents + React Router v6 + Zustand + Axios/SWR + Vite。
目录结构与设计一致（pages/services/store/components/utils）。

## 2. 页面清单（§7.2）

✅ 设计列出的 21 条路由**全部存在**（`App.tsx`），包括 /agents/pending、/files/:id、
/events/:id/deliveries、/settings/users 等。

## 3. 仪表盘（§7.3.1）——⚠️ 最大问题点

设计画了 4 张统计卡 + 7 日趋势图 + 在线状态列表 + 最近日志，页面也照做了。
**但 Control Plane 没有任何统计聚合端点（设计 §5.11 也从未定义）**，导致前端全部用近似值拼凑
（`Dashboard/index.tsx:96-130`）：

| 卡片 | 实际数据来源 | 问题 |
|------|-------------|------|
| 在线采集器 | listAgents(limit=100) 前端过滤 | >100 台时不准 |
| 今日上传 | **最近 20 条**上传日志里数今天的 | 上限 20，几乎必然错 |
| 总文件数 | listFiles(limit=1) 取 total | ✅ 勉强可用 |
| 存储用量 | **最近 20 条日志的 size 求和** | 与真实存储用量毫无关系；设计 §6.6 要求 madmin.BucketUsageInfo |
| 7 日趋势图 | 同样从 20 条日志推算 | 数据无意义 |

**定性**：这是"设计粗糙未覆盖实际需求"的典型样本——§7.3.1 只画了 UI 稿，
§5.11 REST 清单里没有对应的 `/api/v1/stats` 类端点，实现者只能硬凑。
需要补设计（Dashboard 统计 API）而不仅是修代码。

## 4. 文件下载（§7.4）

| 项 | 状态 | 说明 |
|----|------|------|
| 单文件预签名下载 | ✅ | |
| 批量下载 StreamSaver + fflate | ✅ | `components/BatchDownload.tsx`，与设计代码一致 |

## 5. 采集规则表单（§7.3.2）

⚠️ 设计写"共 3 步：基本配置/源路径/上传路径"；实际经 T3-5-IMPL-J、T3-6 演进后，
Step 3 为"上传路径 + Dry-Run 测试面板"。功能优于设计，但设计文档未回填。
路径模板语法也已从 `{yyyy}` 自有语法切换为 trollsift（D-009），§7.3.2 相关描述过时。

## 6. 状态枚举转换

`agents.go:130-148`（CP 侧）做 DB 小写枚举 ↔ 前端大写 `RUNNING` 的双向映射
（T3-2-BUG-A 修复产物）。📝 该前后端约定（前端用 RUNNING/大写，DB 用 online/小写）
没有记录在任何契约文档中，属于口头契约，下次改动极易再断。

## 7. 小结

- 页面覆盖度与技术选型 100% 符合设计；历史契约错位（T3-2-FIX A~L）已修。
- **Dashboard 数据真实性是当前最大的"看起来完成了"**：UI 完整、数字全错/近似。
  根因在设计缺失统计 API，需设计+CP+前端三方一起补。
- 状态枚举映射等"隐性契约"无文档记录，是复发性契约 Bug 的温床。
