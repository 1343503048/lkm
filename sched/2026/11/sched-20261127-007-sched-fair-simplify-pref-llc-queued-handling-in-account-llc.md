# sched/fair: Simplify pref_llc_queued handling in account_llc_enqueue()

## TL;DR

Li kunyu 的小清理补丁把 `account_llc_enqueue()` 里只使用一次的局部 `pref_llc_queued` 去掉，改为在原采样点直接赋值 `p->pref_llc_queued = (pref_llc == task_llc(p));` 并顺带把 `rq->nr_llc_running++` 移到该采样点。v1 因错误引用 Kayra Cizmeci 的 `Suggested-by` 被其要求移除，作者随即发 v2 去掉该 tag 与 Link，diff 不变。当日仅剩标签争议，无维护者评审。

## 背景与问题

`account_llc_enqueue()`（preferred LLC / cache aware scheduling 记账）原先声明了两个局部变量 `pref_llc, pref_llc_queued`：

- 在函数开头采样 `pref_llc_queued = (pref_llc == task_llc(p));` 并 `rq->nr_llc_running++;`；
- 在中间注释块之后才把 `pref_llc_queued` 写入 `p->pref_llc_queued`。

`pref_llc_queued` 只在最终赋值处使用一次，属于可简化的临时变量；另外把 `nr_llc_running++` 提前到函数开头、与最终采样点分离，也与注释中「在此采样以便与 `account_llc_dequeue()` 配对」的意图不符。作者 Li kunyu 称是在看到 Kayra Cizmeci 关于清理补丁易被淹没的评论后有了想法。

## 技术方案

补丁（`kernel/sched/fair.c`，+3/-5，v1 与 v2 diff 相同）：

```diff
 static void account_llc_enqueue(struct rq *rq, struct task_struct *p)
 {
-	int pref_llc, pref_llc_queued;
+	int pref_llc;
 	struct sched_domain *sd;
 
 	pref_llc = p->preferred_llc;
 	if (pref_llc < 0)
 		return;
 
-	pref_llc_queued = (pref_llc == task_llc(p));
-	rq->nr_llc_running++;
-
 	/*
 	 * Record whether p is enqueued on its preferred
 	 * LLC, in order to pair with account_llc_dequeue()
 	 ...
 	 */
-	p->pref_llc_queued = pref_llc_queued;
+	p->pref_llc_queued = (pref_llc == task_llc(p));
+	rq->nr_llc_running++;
 
 	/* Skipped while delayed; clear_delayed() adds it back on wake. */
 	pref_llc_running_inc(rq, p);
```

功能等价，仅去掉局部变量并把采样/递增集中到写入点。

## 版本演进与当前进展

*current_version: v2（2026-11-27，`<20261127110006.4507-1-likunyu@open-hieco.net>`）*。

- v1（2026-11-27，`<20261127091146.3504-1-likunyu@open-hieco.net>`）：带 `Suggested-by: Kayra Cizmeci` 与指向其 review 邮件的 Link。
- Kayra Cizmeci 回复表示自己没有提出任何建议，要求移除其 tag；作者解释是把 Kayra 在另一线程的评论当作建议、若无意愿发 v2 去掉。
- v2（同日）：移除 `Suggested-by` 及 Link，其余内容不变；Kayra 再次确认「I want my tag removed」，作者随后发出 v2。

## Maintainer 意见与讨论焦点

- **Kayra Cizmeci（reviewer）**：认为 v1 的 `Suggested-by` 属于误植，两次明确要求移除自己的 tag；对改动本身未给出技术反对意见（只说「Maybe below code is correct but I didn't suggest it」）。
- 当日缓存无维护者回帖；无 NAK。
- 讨论焦点仅在于补丁标签的准确性，而非技术方案。

## 合入评估

*likelihood=medium*。改动极小、逻辑等价，v2 已按 reviewer 要求清理标签；但尚未有 sched/fair 维护者评审/收取。*blocking_issues*：等待维护者确认该清理是否值得收取（`preferred_llc` 相关代码仍较新）。*next_action*：等待维护者 review；若无异议可按 trivial cleanup 合入。

## 效果评估

无性能数据；纯代码清理，不改变运行时行为。

## 我可以参与的点

- **review**：确认删除局部变量后 `p->pref_llc_queued` 与 `rq->nr_llc_running++` 在函数提前 return/注释块逻辑下与原实现完全等价（特别是 `preferred_llc < 0` 早退路径与 delayed 任务路径）。
- **testing**：在设置 preferred LLC / cache-aware scheduling 的负载下回归 `account_llc_enqueue()` 与 `account_llc_dequeue()` 的配对计数（`nr_llc_running`、`pref_llc_queued`）。

## 参考链接

- v1 补丁: https://lore.kernel.org/all/20261127091146.3504-1-likunyu@open-hieco.net/
- v2 补丁: https://lore.kernel.org/all/20261127110006.4507-1-likunyu@open-hieco.net/
- Kayra 要求移除 tag: https://lore.kernel.org/all/awlMqTZK8_0gmSMC@scheduler.schedules/
- Kayra 再次确认: https://lore.kernel.org/all/awlZNYtxplGytTtP@scheduler.schedules/

---
id: sched-20261127-007
date: '2026-11-27'
subject: "sched/fair: Simplify pref_llc_queued handling in account_llc_enqueue()"
subsystem: sched
type: discussion
status: under_review
severity: none
thread_root_msgid: "<20261127091146.3504-1-likunyu@open-hieco.net>"
lore_url: "https://lore.kernel.org/all/20261127110006.4507-1-likunyu@open-hieco.net/"
authors: [Li kunyu]
maintainers_involved: []
current_version: v2
patch_series:
  - version: v1
    msgid: "<20261127091146.3504-1-likunyu@open-hieco.net>"
    date: '2026-11-27'
    summary: "去掉只使用一次的 pref_llc_queued 局部变量，采样与 nr_llc_running++ 合并到写入点"
    review_outcome: "Kayra 指出 Suggested-by 误植，要求移除 tag"
  - version: v2
    msgid: "<20261127110006.4507-1-likunyu@open-hieco.net>"
    date: '2026-11-27'
    summary: "移除 Suggested-by 与 Link，diff 不变"
    review_outcome: "当日无维护者评审"
upstream_commit: null
fixes_commit: null
merged_branch: null
merge_assessment:
  likelihood: medium
  blocking_issues: ["尚未有 sched/fair 维护者评审/收取"]
  next_action: "等待维护者 review，trivial cleanup 可按正常流程收取"
contribution_opportunities:
  - kind: review
    description: "确认去掉局部变量后 pref_llc_queued 与 nr_llc_running 记账在所有路径等价"
  - kind: testing
    description: "在 preferred LLC/cache-aware 调度负载下回归 enqueue/dequeue 配对计数"
generated_at: "2026-11-27T09:00:00+08:00"
source_email_count: 6
related_articles: []
tags: [cfs, topology]
---
