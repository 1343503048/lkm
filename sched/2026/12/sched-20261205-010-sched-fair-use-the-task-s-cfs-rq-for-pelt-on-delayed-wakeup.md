# sched/fair: Use the task's cfs_rq for PELT on delayed wakeup

## TL;DR
Chuyi Zhou 的单行补丁修 `requeue_delayed_entity()` 在延迟出队任务唤醒时把 root cfs_rq 传给 `update_load_avg()` 的问题：开启 CFS bandwidth control 时该 root 的 PELT clock 不扣除被 throttle 的时间，会把任务的 `last_update_time` 推到 group cfs_rq 的 clock 之前，下一次 group 更新看到负 delta 便重置时间戳而漏记负载；改为传 `cfs_rq_of(se)`。Kayra Cizmeci 给 `Reviewed-by`，**Peter Zijlstra 确认方案正确并表示将应用补丁（同时把函数重命名为 `requeue_delayed_task()`）**。

## 背景与问题
按补丁说明：任务的 PELT 平均值追踪在其所属 group 的 cfs_rq 上；启用 CFS bandwidth control 时，该 runqueue 的 PELT clock 不包含被 throttled 的时间（`cfs_rq_clock` 与 root clock 可以不一致）。当带 delayed dequeue 标记的任务唤醒时，`requeue_delayed_entity()` 用 root cfs_rq 做 EEVDF placement，并把这个 root cfs_rq 一并传给 `update_load_avg()`。若该 group 之前被 throttle 过，root clock 可能把任务的 `last_update_time` 推进到 group clock 之后；下一次在 group clock 上更新时就会看到负 delta，于是重置时间戳而不累积 load，导致 PELT `load_avg` 与负载状态失真。

## 技术方案
单行修改 `kernel/sched/fair.c` 的 `requeue_delayed_entity()`：

```
@@ -8142,7 +8142,7 @@ requeue_delayed_entity(struct cfs_rq *cfs_rq, struct sched_entity *se)
 		cfs_rq->h_nr_queued++;
 	}

-	update_load_avg(cfs_rq, se, 0);
+	update_load_avg(cfs_rq_of(se), se, 0);
 	clear_delayed(se);
 }
```

函数仍按 `cfs_rq`（root runqueue）完成前方的 h_nr_queued 记账与 EEVDF placement，但 PELT 更新改传任务 se 所属的 cfs_rq。补丁带 `Fixes: 85570f10a4c6 ("sched/eevdf: Move to a single runqueue")` 与 `Signed-off-by: Chuyi Zhou`。

Peter Zijlstra 在评审中补充语义背景：`update_load_avg()` 通常由 `_entity` 函数沿 hierarchy 完成（因为 load 在 hierarchy 上追踪），并指出该函数现在应改名为 `requeue_delayed_task()`（root cfs_rq 与 task se 是传入参数），他会在应用时顺手把重命名合入（「I'll apply the patch and munge in the rename while there.」）。

## 版本演进与当前进展
*current_version: v1（2026-12-04，`<20261204122046.2745532-1-zhouchuyi@bytedance.com>`，单补丁）*。

- 2026-12-04：Chuyi Zhou 发出补丁（1 文件 1 行修改）。
- 2026-12-05：Kayra Cizmeci 回复 `Reviewed-by: Kayra Cizmeci <kayracizmeci@gmail.com>`（「Makes sense」）；Peter Zijlstra 回复确认正确、指出应重命名为 `requeue_delayed_task()`，并表示会应用补丁并顺手改名。尚无新版本或已应用 commit hash。

## Maintainer 意见与讨论焦点
- **Peter Zijlstra（sched 维护者）**：认可修复（「So yes; this seems right」），说明 `update_load_avg()` 由 `_entity` 函数沿 hierarchy 完成是常态；提出函数应更名为 `requeue_delayed_task()` 并在应用时一并改名。
- **Kayra Cizmeci（reviewer）**：给出 `Reviewed-by`。
- 无争议、无 NAK。唯一附带的改动是函数重命名（伴随 `requeue_delayed_entity()` 调用点/符号名调整）。

## 合入评估
*likelihood=high*。补丁为明确的一行正确性修复、有 `Fixes:` 标签，获 Kayra 的 `Reviewed-by`，且维护者 Peter Zijlstra 明确表示会应用并顺手完成重命名；当前仅未见已应用/合入 commit 或 tip-bot 通知。*blocking_issues*：无实质阻塞；待 Peter 完成应用（含 `requeue_delayed_task()` 重命名）并入树。*next_action*：等待 Peter 提交/合入并关注 stable 回合（`Fixes: 85570f10a4c6`）。

## 效果评估
本日邮件未提供性能或测试数据；属正确性修复。按补丁说明，修复可避免 CFS bandwidth throttled group 中延迟出队任务唤醒后 `last_update_time` 越过 group clock 导致 `update_load_avg()` 负 delta 重置时间戳、漏累积 load 的 PELT 记账错误。无量化 benchmark。

## 我可以参与的点
- **testing**：在启用 CFS bandwidth control 的 cgroup 中构造 throttle → 任务 delayed dequeue → wakeup 场景，检查修复前后 `se->avg.load_avg`/`last_update_time` 是否仍出现负 delta 重置，并回归 `requeue_delayed_task()` 重命名后的 EEVDF placement 行为。
- **review**：核对 `cfs_rq_of(se)` 与函数参数 `cfs_rq` 在层级 task group（`se->cfs_rq` 可能非 root）场景下的一致性，以及 Peter 重命名 `requeue_delayed_entity()` → `requeue_delayed_task()` 的调用点是否完整。
- **discussion**：在列表确认该修复是否需回退到 stable（带 `Fixes: 85570f10a4c6`），并补充 CFS bandwidth + EEVDF 组合下的测试用例建议。

## 参考链接
- 补丁原文（v1）: https://lore.kernel.org/all/20261204122046.2745532-1-zhouchuyi@bytedance.com/
- Kayra Cizmeci Reviewed-by: https://lore.kernel.org/all/axK7kZVYLh2o7mrL@scheduler.schedules/
- Peter Zijlstra 确认并拟应用/重命名: https://lore.kernel.org/all/20261204233313.GP2883950@noisy.programming.kicks-ass.net/
- tip-bot commit: 未获取到
- stable backport: 未获取到

---
id: sched-20261205-010
date: '2026-12-05'
subject: "sched/fair: Use the task's cfs_rq for PELT on delayed wakeup"
subsystem: sched
type: fix
status: under_review
severity: medium
thread_root_msgid: "<20261204122046.2745532-1-zhouchuyi@bytedance.com>"
lore_url: "https://lore.kernel.org/all/20261204122046.2745532-1-zhouchuyi@bytedance.com/"
authors: [Chuyi Zhou]
maintainers_involved: [Peter Zijlstra]
current_version: v1
patch_series:
  - version: v1
    msgid: "<20261204122046.2745532-1-zhouchuyi@bytedance.com>"
    date: '2026-12-04'
    summary: "requeue_delayed_entity() 中 update_load_avg() 改传 cfs_rq_of(se)，避免 throttled group 的 root clock 推进 last_update_time 造成负 delta"
    review_outcome: "Kayra Cizmeci Reviewed-by；Peter Zijlstra 认可并将应用，同时重命名为 requeue_delayed_task()"
upstream_commit: null
fixes_commit: "85570f10a4c6"
merged_branch: null
merge_assessment:
  likelihood: high
  blocking_issues: []
  next_action: "等待 Peter Zijlstra 应用补丁（含 requeue_delayed_task() 重命名）并入树，关注 Fixes 85570f10a4c6 的 stable 回合"
contribution_opportunities:
  - kind: testing
    description: "在 CFS bandwidth control 下构造 throttle→delayed dequeue→wakeup 场景，检查 load_avg/last_update_time 是否不再负 delta 重置"
  - kind: review
    description: "核对 cfs_rq_of(se) 与层级 task group 场景一致性及重命名调用点完整性"
  - kind: discussion
    description: "确认是否需回退 stable 并补充 CFS bandwidth + EEVDF 测试用例"
generated_at: "2026-12-05T23:59:00+08:00"
source_email_count: 2
related_articles: []
tags: [cfs, eevdf, cgroup]
---
