# sched/fair: Use task_delayed everywhere in __dequeue_task()

## TL;DR

Vincent Guittot 发单行清理补丁，把 `__dequeue_task()` 中直接检查 `flags & DEQUEUE_DELAYED` 改为复用已有 helper `task_delayed`，消除同一语义的两种写法。补丁刚发出即获 Kayra Cizmeci、Li kunyu 的 Reviewed-by（两人都提到 sched 列表清理补丁容易被淹没、愿意主动 review），Peter Zijlstra 表示「I've got this one at least. Thanks!」并顺势感慨收件箱洪流。属纯代码清理，无行为变化，维护者已明确承接。

## 背景与问题

`__dequeue_task()` 在更新 EEVDF lag 后需要判断本次 dequeue 是否为 delayed dequeue：原代码用 `if (flags & DEQUEUE_DELAYED)` 检查 flag bit，而内核中已有语义相同的 `task_delayed` 表达式/helper。Vincent 的补丁把两者统一，避免同一条件在代码中有两种写法（后续维护容易遗漏其一）。邮件正文只有一行 changelog：「Reuse task_delayed instead of checking flags bit」。

## 技术方案

单行改写（`kernel/sched/fair.c`，+1/-1）：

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

无行为变化，仅是复用 `task_delayed` 语义。

## 版本演进与当前进展

*current_version: v1（2026-11-27，`<20261126164036.1938852-1-vincent.guittot@linaro.org>`，单补丁）*。当日发出即获 Kayra Cizmeci、Li kunyu 两位 Reviewer 的 `Reviewed-by`，Peter Zijlstra 表示已收下（"I've got this one at least. Thanks!"）；无 v2。

## Maintainer 意见与讨论焦点

- **Kayra Cizmeci（reviewer）**：给 `Reviewed-by`，理由是想主动 review 清理类补丁，「cleanups attend to get lost in sched's traffic. I don't like that.」
- **Li kunyu（reviewer）**：给 `Reviewed-by`，称也在读最新代码、可能会跟进问题或补丁。
- **Peter Zijlstra（sched 维护者）**：回复 Kayra 的担心，解释自己常把清理塞进大系列里，但承认过去一年收件箱「gone absolutely nuclear」，很难跟踪所有邮件；明确表示「I've got this one at least. Thanks!」，即已收下该补丁。
- 无 NAK、无分歧。

## 合入评估

*likelihood=high*。单行纯清理、Reviewer 一致认可、维护者已表态收下，几乎无阻塞。*blocking_issues*：无。*next_action*：等待维护者按正常流程合入。

## 效果评估

无性能数据；纯代码清理，不改变运行时行为。

## 我可以参与的点

- **review**：类似地检查 sched/fair 中是否还有其它直接检查 `DEQUEUE_DELAYED`/`sched_delayed` 而可复用 `task_delayed` 的位置，作为后续小清理（注意不要引入语义差异）。
- **testing**：在 EEVDF delayed dequeue 场景（任务睡眠后 delayed、SCHED_IDLE 等）回归 `__dequeue_task()` 的 `WARN_ON_ONCE(!se->sched_delayed)` 与延迟记账行为，确认清理无副作用。

## 参考链接

- 补丁: https://lore.kernel.org/all/20261126164036.1938852-1-vincent.guittot@linaro.org/
- Kayra Cizmeci Reviewed-by: https://lore.kernel.org/all/awhlwJTOLPeNqFW8@scheduler.schedules/
- Li kunyu Reviewed-by: https://lore.kernel.org/all/a3bffa08-0754-7bee-f566-d4bb2018689a@open-hieco.net/
- Peter Zijlstra 回复: https://lore.kernel.org/all/20261127094627.GQ49833@noisy.programming.kicks-ass.net/

---
id: sched-20261127-004
date: '2026-11-27'
subject: "sched/fair: Use task_delayed everywhere in __dequeue_task()"
subsystem: sched
type: discussion
status: under_review
severity: none
thread_root_msgid: "<20261126164036.1938852-1-vincent.guittot@linaro.org>"
lore_url: "https://lore.kernel.org/all/20261126164036.1938852-1-vincent.guittot@linaro.org/"
authors: [Vincent Guittot]
maintainers_involved: [Peter Zijlstra]
current_version: v1
patch_series:
  - version: v1
    msgid: "<20261126164036.1938852-1-vincent.guittot@linaro.org>"
    date: '2026-11-27'
    summary: "__dequeue_task() 中 flags & DEQUEUE_DELAYED 改为复用 task_delayed"
    review_outcome: "Kayra Cizmeci、Li kunyu 给 Reviewed-by；Peter 表示已收下"
upstream_commit: null
fixes_commit: null
merged_branch: null
merge_assessment:
  likelihood: high
  blocking_issues: []
  next_action: "维护者按正常流程合入"
contribution_opportunities:
  - kind: review
    description: "排查 sched 中其它可复用 task_delayed 的 DEQUEUE_DELAYED/sched_delayed 检查"
  - kind: testing
    description: "回归 EEVDF delayed dequeue 路径的 WARN 与记账行为"
generated_at: "2026-11-27T09:00:00+08:00"
source_email_count: 4
related_articles: []
tags: [cfs, eevdf]
---
