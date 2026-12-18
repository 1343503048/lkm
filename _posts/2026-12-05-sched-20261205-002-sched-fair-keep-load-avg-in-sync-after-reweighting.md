---
id: sched-20261205-002
date: '2026-12-05'
subject: 'sched/fair: Keep load_avg in sync after reweighting'
subsystem: sched
type: fix
status: under_review
severity: medium
thread_root_msgid: <20260624091648.271891-1-quzicheng@huawei.com>
lore_url: https://lore.kernel.org/all/20260624091648.271891-1-quzicheng@huawei.com/
authors:
- Zicheng Qu
maintainers_involved:
- Peter Zijlstra
current_version: v4
patch_series:
- version: v4
  msgid: <20260624091648.271891-1-quzicheng@huawei.com>
  date: '2026-06-24'
  summary: 2 补丁：switching_to_fair() 重建 load weight 并在 reweight 后重算 PELT load_avg，保持
    se.load 与 load_avg 一致
  review_outcome: 2026-12-05 Peter 找回并 rebase：新增 update_load() helper、统一 update_load_set
    调用点、switching_to_fair() 调 update_load()；尚无 v5
upstream_commit: null
fixes_commit: null
merged_branch: null
merge_assessment:
  likelihood: high
  blocking_issues:
  - 需确认 reweight_eevdf() 中 update_load(se, weight) 对原 se->h_load 调用点的语义等价性
  - 需确认 init_tg_cfs_entry() 改用 update_load() 在 load_sum==0 时为 no-op
  - 尚无正式 v5 或合入 commit
  next_action: Peter 将 rebase diff 整理为正式补丁或直接合入并补 Fixes/stable 信息；Zicheng 确认细节
contribution_opportunities:
- kind: review
  description: 核对 update_load() 在 reweight_eevdf/reweight_entity/switching_to_fair/init_tg_cfs_entry
    四处替换的语义（含 h_load 与 load 区分）
- kind: testing
  description: 在 v7.4-rc5 上测试 SCHED_EXT→fair 切换后 se.load.weight 与 se.avg.load_avg
    的一致性及 tg 初始化回归
- kind: discussion
  description: 确认该方案是否覆盖 sched_setattr() 同时切类改 nice 的路径
generated_at: '2026-12-05T23:59:00+08:00'
source_email_count: 1
related_articles: []
tags:
- cfs
- eevdf
title: 'sched/fair: Keep load_avg in sync after reweighting'
layout: article
---

## TL;DR
Peter Zijlstra 在讨论 Steven Rostedt 的 sched_ext stale weight 补丁时，找回并 rebase 了 Zicheng Qu 今年 6 月的 v4 系列 patch 2/2：新增 `update_load()` helper，把 `update_load_set(&se->load, ...)` 与重算 `se->avg.load_avg` 合并，并在 `switching_to_fair()` 里 `set_load_weight(p, false)` 之后调用 `update_load(&p->se, p->se.load.weight)`，使任务回到 fair 时 load weight 与 PELT `load_avg` 保持一致。Peter 认为其余 `update_load_set()` 调用点（仅剩 `init_tg_cfs_entry()`）可一并换用该 helper 且初始化时是 no-op，但尚未合入。

## 背景与问题
该系列最初于 2026-06-24 以 v4 形式发出（cover `<20260624091648.271891-1-quzicheng@huawei.com>`，patch 2/2 讨论中的 msgid 为 `<20260624091648.271891-3-quzicheng@huawei.com>`），当时未落地。背景延续 12 月 4 日 sched_ext stale weight 讨论：`set_load_weight()` 在调度类有 `->reweight_task` 时把 weight 更新委托给调度类，`reweight_task_scx()` 不更新 `p->se.load`；Andrea Righi 指出真正应在 `switching_to_fair()` 里由 fair 自行重建 load weight，否则任务回到 fair 时 `se.load` 与依赖它的 `se->avg.load_avg` 会不一致。Peter 在回复该讨论时说明「old patch no longer applies」，但 rebase 时发现 `update_load_set()` 只剩 `init_tg_cfs_entry()` 一个其它用户，且那里 `load_sum` 为 0、改成重算 `load_avg` 应为 no-op。

## 技术方案
Peter 在今日邮件中给出的 rebase diff（单文件 `kernel/sched/fair.c`）：

- 新增 helper，把设置 `se->load` 与按 PELT divider 重算 `load_avg` 绑定在一起：

```
static inline void update_load(struct sched_entity *se, unsigned long load)
{
	u32 divider = get_pelt_divider(&se->avg);
	update_load_set(&se->load, load);
	se->avg.load_avg = div_u64(se_weight(se) * se->avg.load_sum, divider);
}
```

- `reweight_eevdf()`：把 `update_load_set(&se->h_load, weight)` 改为 `update_load(se, weight)`（邮件 diff 原文如此）。
- `reweight_entity()`：删除 `update_load_set(&se->load, weight)` 与后面手动算 `divider` / `load_avg` 的 `do { ... } while (0)`，统一调用 `update_load(se, weight)`。
- `switching_to_fair()`：在 `set_load_weight(p, false)` 之后新增 `update_load(&p->se, p->se.load.weight)`，保证任务切回 fair、入队前重建 weight 并重算 `load_avg`（这正是 v4 系列「rebuilding the weight in switching_to_fair() and recalculating load_avg before attaching the entity back to fair」的两部分）。
- `init_tg_cfs_entry()`：`update_load_set(&se->load, NICE_0_LOAD)` 改为 `update_load(se, NICE_0_LOAD)`。

## 版本演进与当前进展
*current_version: v4（2026-06-24，`<20260624091648.271891-1-quzicheng@huawei.com>`，2 补丁）*。

- 2026-06-24：Zicheng Qu 发出 v4 系列（patch 2/2 即 Keep load_avg in sync after reweighting），之后未推进上游。
- 2026-12-04：Andrea Righi 在 RANT 线程中重新提出该方案（`switching_to_fair()` 重建权重 + 重算 `load_avg`），并询问 Peter/Zicheng 为何未合入；Peter 回复系「新版本作为旧版本回复发送」加邮件太多而遗漏，称去找该系列。
- 2026-12-05（今天）：Peter 在 00:51 贴出 rebase 后的 diff，说明旧补丁已不适用、仅剩 `init_tg_cfs_entry()` 一个 `update_load_set()` 调用点，询问「Does it make sense to do something like so?」；尚无新版本补丁或合入确认。

## Maintainer 意见与讨论焦点
- **Peter Zijlstra（sched 维护者）**：主动 rebase 并给出新 helper `update_load()` 的 diff；认为把它用于 `init_tg_cfs_entry()` 应是 no-op（`load_sum` 初始为 0）；尚未直接宣布合入，语气是征求意见（「Does it make sense to do something like so?」）。
- **Andrea Righi（sched_ext 维护者）**：支持该方向而非在 `reweight_task_scx()` 更新 fair 状态，强调 `se->avg.load_avg` 依赖 load weight，只改 `se.load` 会不一致。
- 作者 Zicheng 当日未见回复。无 NAK，主要争议仅在实现细节（helper 形态、`reweight_eevdf()` 中 `h_load` 到 `update_load(se, weight)` 的替换是否语义等价、`init_tg_cfs_entry()` 改用 helper 的 no-op 假设）。

## 合入评估
*likelihood=high*。维护者 Peter 亲自 rebase 并提供可合入形态的 diff，Andrea 也明确支持以该路线解决 stale fair weight/PELT 不一致问题；当前只差 Peter 确认细节并提交/合入。*blocking_issues*：① 需确认 `reweight_eevdf()` 中 `update_load(se, weight)` 对 `se->h_load` 原调用点的语义等价性；② 需确认 `init_tg_cfs_entry()` 改用 `update_load()` 在 `load_sum==0` 时确实 no-op；③ 尚无正式 v5/commit。*next_action*：Peter 将 rebase diff 整理为正式补丁（或直接合入）并补 `Fixes:`/stable 信息，作者 Zicheng 回复确认。

## 效果评估
本日邮件未提供新的 benchmark 数据；属正确性修复（回归/状态一致性），目标是修复任务从 sched_ext 切回 fair 后 `se.load` 与 PELT `load_avg` 不一致导致的权重/PELT 错误（相关复现数据见 <a class="article-ref" href="/lkm/2026/12/05/sched-20261205-001-sched-ext-fix-stale-fair-load-weight-after-renice-under-scx.html">sched-20261205-001</a> 中的 QEMU 测试，但那是 `se.load` 的 stale 现象，非本补丁实测）。因此无本补丁的独立效果数字。

## 我可以参与的点
- **review**：核对 `update_load()` 在 `reweight_eevdf()`（原 `update_load_set(&se->h_load, weight)`）、`reweight_entity()`、`switching_to_fair()` 与 `init_tg_cfs_entry()` 四处替换的语义，尤其 `h_load` 与 `load` 字段是否在邮件 diff 中被正确区分。
- **testing**：在 v7.4-rc5 上构造 SCHED_EXT→fair 切换（含 `sched_setattr()` 同时切类与改 nice）场景，检查返回 fair 后的 `se.load.weight`、`se.avg.load_avg` 与 PELT 收敛，并回归 `init_tg_cfs_entry()` 的 task group 初始化。
- **discussion**：在列表确认该方案是否同时覆盖 sched_ext stale weight RANT 中另一条 `sched_setattr()` 路径（reweight 发生在任务已 disabled 但仍在 ext 类时）。

## 参考链接
- v4 cover（2026-06-24）: https://lore.kernel.org/all/20260624091648.271891-1-quzicheng@huawei.com/
- v4 patch 2/2: https://lore.kernel.org/all/20260624091648.271891-3-quzicheng@huawei.com/
- Peter Zijlstra rebase diff（今天）: https://lore.kernel.org/all/20261204165115.GV2668804@noisy.programming.kicks-ass.net/
- Andrea Righi 重新提出该方案: https://lore.kernel.org/all/axLe54vTUeRzDJdk@gpd4/
- tip-bot commit: 未获取到
- stable backport: 未获取到
