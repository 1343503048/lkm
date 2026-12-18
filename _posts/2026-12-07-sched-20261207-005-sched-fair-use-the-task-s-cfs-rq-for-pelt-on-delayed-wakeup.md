---
id: sched-20261207-005
date: '2026-12-07'
subject: 'sched/fair: Use the task''s cfs_rq for PELT on delayed wakeup'
subsystem: sched
type: fix
status: merged_tip
severity: medium
thread_root_msgid: <20261204122046.2745532-1-zhouchuyi@bytedance.com>
lore_url: https://lore.kernel.org/all/20261204122046.2745532-1-zhouchuyi@bytedance.com/
authors:
- Chuyi Zhou
maintainers_involved:
- Peter Zijlstra
current_version: v1
patch_series:
- version: v1
  msgid: <20261204122046.2745532-1-zhouchuyi@bytedance.com>
  date: '2026-12-04'
  summary: delayed wakeup 时把 update_load_avg 的 cfs_rq 改为任务自己的 cfs_rq_of(se)，避免 throttled
    group 的 PELT clock 负 delta；Peter 重命名 requeue_delayed_entity()
  review_outcome: 12-05 Kayra Cizmeci Reviewed-by；Peter Zijlstra 确认正确并称应用时顺手改名；12-07
    tip-bot 合入 tip/sched/urgent（0cc4c16b6375）
upstream_commit: 0cc4c16b6375e4194f70d15f2395b2a12f466537
fixes_commit: 85570f10a4c6
merged_branch: tip/sched/urgent
merge_assessment:
  likelihood: merged
  blocking_issues: []
  next_action: 关注该 sched/urgent 修复进入主线 pull 的进展并跟踪 Fixes 85570f10a4c6 的 stable 回合
contribution_opportunities:
- kind: testing
  description: 在 CFS bandwidth + EEVDF delayed dequeue 下复现 group throttle 后 delayed
    wakeup，验证 PELT 无负 delta 重置
- kind: review
  description: 核对 requeue_delayed_task 各调用点 cfs_rq_of(se) 与传入 cfs_rq 的差异及迁移边界
- kind: discussion
  description: 跟踪 Fixes 85570f10a4c6 的 stable 回合与 EEVDF/PELT 回归测试补充
generated_at: '2026-12-07T23:59:00+08:00'
source_email_count: 1
related_articles:
- sched-20261204-011
- sched-20261205-010
tags:
- cfs
- eevdf
- cgroup
title: 'sched/fair: Use the task''s cfs_rq for PELT on delayed wakeup'
layout: article
---

## TL;DR

本文为增量更新，完整脉络见下。

- <a class="article-ref" href="/lkm/2026/12/04/sched-20261204-011-sched-fair-use-the-task-s-cfs-rq-for-pelt-on-delayed-wakeup.html">sched-20261204-011</a>：Chuyi Zhou（ByteDance）发 1 行修复：`requeue_delayed_entity()` 对 delayed-dequeued 任务唤醒时把 **root cfs_rq** 传给 `update_load_avg()`，在 CFS bandwidth 控制的组曾被节流时，root PELT 时钟可能把任务的 `last_update_time` 推到组时钟之前，使下次组时钟更新出现负 delta 并直接重置时间戳而不累计负载；改为传任务自己的 `cfs_rq_of(se)`。带 `Fixes: 85570f10a4c6 ("sched/eevdf: Move to a single runqueue")`，刚发出，暂无 review。
- <a class="article-ref" href="/lkm/2026/12/05/sched-20261205-010-sched-fair-use-the-task-s-cfs-rq-for-pelt-on-delayed-wakeup.html">sched-20261205-010</a>：Chuyi Zhou 的单行补丁获 Kayra Cizmeci `Reviewed-by`（「Makes sense」）；**Peter Zijlstra 确认方案正确**（「So yes; this seems right」），说明 `update_load_avg()` 通常由 `_entity` 函数沿 hierarchy 完成是常态，并提出函数应更名为 `requeue_delayed_task()`（root cfs_rq 与 task se 是传入参数），表示会在应用时顺手把重命名合入（「I'll apply the patch and munge in the rename while there.」）。
- sched-20261207（今天）：**补丁已由 tip-bot2 合入 `tip/sched/urgent`**——commit `0cc4c16b6375e4194f70d15f2395b2a12f466537`（Author Chuyi Zhou，AuthorDate 2026-12-04 20:20:46 +08:00，Committer Peter Zijlstra，CommitterDate 2026-12-07 11:00:40 +01:00），commit message 包含 `[peterz: rename requeue_delayed_entity()]`、`Fixes: 85570f10a4c6 ("sched/eevdf: Move to a single runqueue")`、`Reviewed-by: Kayra Cizmeci`，diff 为 `kernel/sched/fair.c` +4/−4（函数重命名 + `update_load_avg(cfs_rq_of(se), se, 0)`）。

## 背景与问题

（承接 <a class="article-ref" href="/lkm/2026/12/04/sched-20261204-011-sched-fair-use-the-task-s-cfs-rq-for-pelt-on-delayed-wakeup.html">sched-20261204-011</a> / <a class="article-ref" href="/lkm/2026/12/05/sched-20261205-010-sched-fair-use-the-task-s-cfs-rq-for-pelt-on-delayed-wakeup.html">sched-20261205-010</a>）按补丁说明：任务的 PELT 平均值追踪在其所属 group 的 cfs_rq 上；启用 CFS bandwidth control 时，该 runqueue 的 PELT clock 不包含被 throttled 的时间（`cfs_rq_clock` 与 root clock 可以不一致）。

当带 delayed dequeue 标记的任务唤醒时，`requeue_delayed_entity()` 用 root cfs_rq 做 EEVDF placement，并把这个 root cfs_rq 一并传给 `update_load_avg()`。若该 group 之前被 throttle 过，root clock 可能把任务的 `last_update_time` 推进到 group clock 之后；下一次在 group clock 上更新时就会看到负 delta，于是重置时间戳而不累积 load，导致 PELT `load_avg` 与负载状态失真，影响 EEVDF 与负载相关的后续决策。引入该调用方式的提交由 `Fixes: 85570f10a4c6 ("sched/eevdf: Move to a single runqueue")` 指出。

## 技术方案

单补丁（`kernel/sched/fair.c`，+4/−4，8 行变动）：

- 在 delayed wakeup 路径把 `update_load_avg(cfs_rq, se, 0);` 改为 `update_load_avg(cfs_rq_of(se), se, 0);`，即把任务自己的 cfs_rq（其 group 的 cfs_rq）而非传入的 root cfs_rq 用于 PELT 更新；
- `requeue_delayed_entity()` 重命名为 `requeue_delayed_task()`（`[peterz: rename requeue_delayed_entity()]`，仅命名，无行为变化）。

diff 关键 hunk（来自 tip-bot 邮件）：

```diff
 static void
-requeue_delayed_entity(struct cfs_rq *cfs_rq, struct sched_entity *se)
+requeue_delayed_task(struct cfs_rq *cfs_rq, struct sched_entity *se)
 {
 ...
-	update_load_avg(cfs_rq, se, 0);
+	update_load_avg(cfs_rq_of(se), se, 0);
 	clear_delayed(se);
 }
```

设计取舍：只修正 PELT 更新使用的 cfs_rq，不改变 `requeue_delayed_task()` 用 root cfs_rq 做 EEVDF placement 的既有行为（EEVDF placement 与 PELT 时钟归属不同）；对不在 throttled 组、或未开启 bandwidth 控制的场景无行为变化（此时 `cfs_rq_of(se)` 与 root cfs_rq 一致或时钟同步前进）。Peter 在评审中指出 `update_load_avg()` 通常由 `_entity` 函数沿 hierarchy 完成，因此该修复与既有语义一致。

## 版本演进与当前进展

*current_version: v1（2026-12-04，`<20261204122046.2745532-1-zhouchuyi@bytedance.com>`，单补丁）*。

- 2026-12-04：Chuyi Zhou 发出补丁（1 文件 1 行修改，附 `Fixes:` 标签）；当日缓存无 review。
- 2026-12-05：Kayra Cizmeci 给 `Reviewed-by`（「Makes sense」）；Peter Zijlstra 确认「So yes; this seems right」，提出重命名为 `requeue_delayed_task()` 并称会应用。
- **2026-12-07（今天）**：tip-bot2 通知提交以 `0cc4c16b6375e4194f70d15f2395b2a12f466537` 合入 `tip/sched/urgent`（AuthorDate 2026-12-04 20:20:46 +08:00，CommitterDate Mon, 07 Dec 2026 11:00:40 +01:00，Committer Peter Zijlstra），包含函数重命名与 `Fixes: 85570f10a4c6`、`Reviewed-by: Kayra Cizmeci`。

## Maintainer 意见与讨论焦点

- **Peter Zijlstra（sched 维护者）**：12-05 确认修复正确（「So yes; this seems right」），说明 `update_load_avg()` 由 `_entity` 函数沿 hierarchy 完成是常态，并主动提出/执行函数重命名 `requeue_delayed_entity()` → `requeue_delayed_task()`；本日以 committer/Signed-off-by 身份将其合入 `tip/sched/urgent`。未见反对或未决分歧。
- **Kayra Cizmeci（reviewer）**：给出 `Reviewed-by`（「Makes sense」）。
- 本日缓存无其他社区讨论、无 NAK。

## 合入评估

*likelihood=merged*。补丁已于 2026-12-07 由 tip-bot2 合入 `tip/sched/urgent`：`upstream_commit=0cc4c16b6375e4194f70d15f2395b2a12f466537`，`merged_branch=tip/sched/urgent`，带 `Fixes: 85570f10a4c6`。*blocking_issues*：无。*next_action*：随 `sched/urgent` 进入主线（本轮 `[GIT PULL] scheduler fixes` 顶部 `c1fd8d50` 的提交列表未列此补丁，需关注后续 pull 或主线合并情况），并跟踪带 Fixes 的 stable 回合。

## 效果评估

正确性修复，无性能基准数据；邮件未给出复现次数或量化指标（此前 12-04/12-05 文章亦仅给出机制推理：负 delta 导致时间戳重置、load 不累计）。修复效果是避免 throttled group 场景下 delayed wakeup 时 PELT `last_update_time` 越过 group clock 导致的负 delta、时间戳重置与 load 不累计。

## 我可以参与的点

- **testing**：在启用 CFS bandwidth control + EEVDF delayed dequeue 的 cgroup 负载下复现「group 被 throttle 后任务 delayed wakeup」路径，比较打补丁前后 `se->avg` 与 `last_update_time` 的更新是否正常、无负 delta 重置（可用 `sched_debug`/`cpu.stat` 统计验证）。
- **review**：核对 `cfs_rq_of(se)` 与传入 `cfs_rq` 在 `requeue_delayed_task()` 所有调用点（含 group hierarchy、task 迁移到新 cfs_rq 的边界）下的差异，确认 placement 与 PELT 时钟分离无副作用。
- **discussion**：跟踪此修复在 stable 分支的回合（`Fixes: 85570f10a4c6`）与相关 EEVDF/PELT 回归测试的补充。

## 参考链接

- tip-bot2 合入通知（sched/urgent）: https://lore.kernel.org/all/179663778762.2286038.2053280868072657103.tip-bot2@tip-bot2/
- 原始补丁: https://lore.kernel.org/all/20261204122046.2745532-1-zhouchuyi@bytedance.com/
- tip Gitweb: https://git.kernel.org/tip/0cc4c16b6375e4194f70d15f2395b2a12f466537
- stable backport: 未获取到
