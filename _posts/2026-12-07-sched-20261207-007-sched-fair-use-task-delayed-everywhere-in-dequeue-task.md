---
id: sched-20261207-007
date: '2026-12-07'
subject: 'sched/fair: Use task_delayed everywhere in __dequeue_task()'
subsystem: sched
type: discussion
status: merged_tip
severity: none
thread_root_msgid: <20261126164036.1938852-1-vincent.guittot@linaro.org>
lore_url: https://lore.kernel.org/all/20261126164036.1938852-1-vincent.guittot@linaro.org/
authors:
- Vincent Guittot
maintainers_involved:
- Peter Zijlstra
current_version: v1
patch_series:
- version: v1
  msgid: <20261126164036.1938852-1-vincent.guittot@linaro.org>
  date: '2026-11-27'
  summary: __dequeue_task() 中 flags & DEQUEUE_DELAYED 改为复用 task_delayed
  review_outcome: Kayra Cizmeci、Li kunyu 给 Reviewed-by；Peter 表示已收下并于 12-07 合入 tip/sched/core（81ce3d904f51）
upstream_commit: 81ce3d904f518e858df98c26c3f676596ce1de9f
fixes_commit: null
merged_branch: tip/sched/core
merge_assessment:
  likelihood: merged
  blocking_issues: []
  next_action: 随 sched/core 合并窗口进入主线即可
contribution_opportunities:
- kind: review
  description: 排查 sched 中其它可复用 task_delayed 的 DEQUEUE_DELAYED/sched_delayed 检查
- kind: testing
  description: 回归 EEVDF delayed dequeue 路径的 WARN 与记账行为
generated_at: '2026-12-07T23:59:00+08:00'
source_email_count: 1
related_articles:
- sched-20261127-004
tags:
- cfs
- eevdf
title: 'sched/fair: Use task_delayed everywhere in __dequeue_task()'
layout: article
---

## TL;DR

本文为增量更新，完整脉络见下。

- <a class="article-ref" href="/lkm/2026/11/27/sched-20261127-004-sched-fair-use-task-delayed-everywhere-in-dequeue-task.html">sched-20261127-004</a>：Vincent Guittot 发单行清理补丁，把 `__dequeue_task()` 中直接检查 `flags & DEQUEUE_DELAYED` 改为复用已有 helper `task_delayed`，消除同一语义的两种写法。补丁刚发出即获 Kayra Cizmeci、Li kunyu 的 Reviewed-by（两人都提到 sched 列表清理补丁容易被淹没、愿意主动 review），Peter Zijlstra 表示「I've got this one at least. Thanks!」并顺势感慨收件箱洪流。属纯代码清理，无行为变化，维护者已明确承接。
- sched-20261207（今天）：**补丁已由 tip-bot2 合入 `tip/sched/core`**——commit `81ce3d904f518e858df98c26c3f676596ce1de9f`（Author Vincent Guittot，AuthorDate 2026-11-26 17:40:36 +01:00，Committer Peter Zijlstra，CommitterDate 2026-12-07 11:00:42 +01:00），commit message 仍只有一句「Reuse task_delayed instead of checking flags bit」，带 Vincent/Peter 的 Signed-off-by 与 Kayra Cizmeci、Li kunyu 的 Reviewed-by；diff 为 `kernel/sched/fair.c` 单行 `- if (flags & DEQUEUE_DELAYED)` → `+ if (task_delayed)`。无新讨论。

## 背景与问题

（承接 <a class="article-ref" href="/lkm/2026/11/27/sched-20261127-004-sched-fair-use-task-delayed-everywhere-in-dequeue-task.html">sched-20261127-004</a>）`__dequeue_task()` 在更新 EEVDF lag 后需要判断本次 dequeue 是否为 delayed dequeue：原代码用 `if (flags & DEQUEUE_DELAYED)` 检查 flag bit，而内核中已有语义相同的 `task_delayed` 表达式/helper。Vincent 的补丁把两者统一，避免同一条件在代码中有两种写法（后续维护容易遗漏其一）。邮件正文只有一行 changelog：「Reuse task_delayed instead of checking flags bit」。

## 技术方案

单行改写（`kernel/sched/fair.c`，+1/−1，最终合入版与原始补丁相同）：

```diff
@@ -8354,7 +8354,7 @@ static bool __dequeue_task(struct rq *rq, struct task_struct *p, int flags)
 	update_curr_eevdf(cfs_rq);
 	update_entity_lag(cfs_rq, se);
 
-	if (flags & DEQUEUE_DELAYED) {
+	if (task_delayed) {
 		WARN_ON_ONCE(!se->sched_delayed);
 	} else {
 		bool delay = task_sleep;
```

无行为变化，仅是复用 `task_delayed` 语义；原补丁链接为 `<20261126164036.1938852-1-vincent.guittot@linaro.org>`。

## 版本演进与当前进展

*current_version: v1（2026-11-27，`<20261126164036.1938852-1-vincent.guittot@linaro.org>`，单补丁）*。

- 2026-11-27：补丁发出，当日获 Kayra Cizmeci、Li kunyu 的 `Reviewed-by`，Peter Zijlstra 表示「I've got this one at least. Thanks!」；无 v2。
- **2026-12-07（今天）**：tip-bot2 通知 commit `81ce3d904f518e858df98c26c3f676596ce1de9f` 合入 `tip/sched/core`（CommitterDate 2026-12-07 11:00:42 +01:00，Committer Peter Zijlstra），带 `Reviewed-by: Kayra Cizmeci`、`Reviewed-by: Li kunyu`。

## Maintainer 意见与讨论焦点

- **Peter Zijlstra（sched 维护者）**：此前已明确收下（「I've got this one at least. Thanks!」），并借 Kayra 的担忧感慨过去一年收件箱流量暴涨；今日通过 tip-bot2 以 committer/Signed-off-by 身份完成合入。
- **Kayra Cizmeci（reviewer）**：给出 `Reviewed-by`，理由是主动 review 清理类补丁（「cleanups attend to get lost in sched's traffic. I don't like that.」）。
- **Li kunyu（reviewer）**：给出 `Reviewed-by`，称也在读最新代码、可能跟进问题或补丁。
- 无 NAK、无分歧。

## 合入评估

*likelihood=merged*。补丁已以 commit `81ce3d904f518e858df98c26c3f676596ce1de9f` 合入 `tip/sched/core`（`merged_branch=tip/sched/core`），Reviewer 一致认可、维护者早已表态收下。*blocking_issues*：无。*next_action*：随 `sched/core` 合并窗口进入主线即可，无需额外动作。

## 效果评估

无性能数据；纯代码清理，不改变运行时行为。

## 我可以参与的点

- **review**：类似地检查 sched/fair 中是否还有其它直接检查 `DEQUEUE_DELAYED`/`sched_delayed` 而可复用 `task_delayed` 的位置，作为后续小清理（注意不要引入语义差异）。
- **testing**：在 EEVDF delayed dequeue 场景（任务睡眠后 delayed、SCHED_IDLE 等）回归 `__dequeue_task()` 的 `WARN_ON_ONCE(!se->sched_delayed)` 与延迟记账行为，确认清理无副作用。

## 参考链接

- tip-bot2 合入通知（sched/core）: https://lore.kernel.org/all/179663845838.2286038.10796338925712029110.tip-bot2@tip-bot2/
- 原始补丁: https://lore.kernel.org/all/20261126164036.1938852-1-vincent.guittot@linaro.org/
- tip Gitweb: https://git.kernel.org/tip/81ce3d904f518e858df98c26c3f676596ce1de9f
- stable backport: 未获取到
