---
id: sched-20261216-004
date: '2026-12-16'
subject: 'sched/core: Don''t lower rq->next_class in proxy_reset_donor()'
subsystem: sched
type: fix
status: merged_tip
severity: medium
thread_root_msgid: <20261102192907.2177529-1-tj@kernel.org>
lore_url: https://lore.kernel.org/all/20261102192907.2177529-1-tj@kernel.org/
authors:
- Tejun Heo
maintainers_involved:
- Peter Zijlstra
current_version: v1
patch_series:
- version: v1
  msgid: <20261102192907.2177529-1-tj@kernel.org>
  date: '2026-11-03'
  summary: proxy_reset_donor() 只在 curr 类更高时才抬高 next_class，不再无条件压低。
  review_outcome: 11-03 发出后长期无回复；12-16 Tejun ping，Peter 回复 Will queue 并合入 tip/sched/urgent（e604ec6f3c03）
upstream_commit: e604ec6f3c03a222d3d17e2458c05307e9efac91
fixes_commit: c6fe97c34a1a
merged_branch: tip/sched/urgent
merge_assessment:
  likelihood: merged
  blocking_issues: []
  next_action: 跟踪 sched/urgent 进入主线与可能的 stable 回合；无需进一步修改
contribution_opportunities:
- kind: testing
  description: 在 proxy exec + sched_ext 组合负载上记录 RT wakeup 延迟，确认修复在主线/stable 生效
generated_at: '2026-12-16T23:59:00+08:00'
source_email_count: 3
related_articles:
- sched-20261103-007
tags:
- proxy_execution
title: 'sched/core: Don''t lower rq->next_class in proxy_reset_donor()'
layout: article
---

## TL;DR
Tejun Heo 的 proxy execution urgent 修复：`proxy_reset_donor()` 无条件把 `rq->next_class` 设为 `rq->curr` 的类，会在「pick 掉锁后」窗口里把 RT wakeup 抬高过的 `next_class` 压低回 ext，导致 RT 任务要等下一次 schedule 才运行。修复改为只在 `curr->sched_class` 高于 `next_class` 时才抬高。`Fixes: c6fe97c34a1a`。
- <a class="article-ref" href="/lkm/2026/12/16/sched-20261216-004-sched-core-don-t-lower-rq-next-class-in-proxy-reset-donor.html">sched-20261216-004</a>（今天）：Tejun Heo 发 ping 后 Peter Zijlstra 回复此前被邮件淹没、现已拿到并表示 "Will queue"；同日 tip-bot2 宣布 commit `e604ec6f3c03a222d3d17e2458c05307e9efac91` 已合入 tip 的 sched/urgent 分支（Committer: Peter Zijlstra，Date 2026-12-16，kernel/sched/core.c +6/−1）。

## 背景与问题
掉 rq 锁的 pick（`sched_balance_newidle()` 或 `do_pick_task_scx()`）会先把 `rq->next_class` 降到自己的类，重新拿锁后靠 `rq_modified_above()` 检测更高类 wakeup 并 restart。`proxy_reset_donor()` 无条件 `rq->next_class = rq->curr->sched_class`，可能在该窗口压低它。以 sched_ext 任务作 `rq->curr` 时的时序：1) fair 队列空、`sched_balance_newidle()` 掉锁且 `next_class` 停在 ext；2) RT wakeup 把 `next_class` 抬到 rt 并 `resched_curr()`；3) proxy exec 迁移来的 `rq->donor` 唤醒，`proxy_needs_return() → proxy_reset_donor()` 把 `next_class` 设回 ext；4) `rq_modified_above()` 看不到 fair 之上，sched_ext 返回任务、`__schedule()` 清 need_resched，RT 任务要等 CPU 下一次 schedule。需 sched_ext donor 才会触发；fair donor 时队列非空、newidle 不跑。sched_ext 场景自 `c6fe97c34a1a`（"sched: Allow enabling proxy exec with sched_ext"）起成为可能。

### 2026-12-16 更新
该修复 2026-11-03 发出后一直未获维护者回复；今日 Tejun ping 推动 Peter 处理，问题与方案不变，直接进入 tip/sched/urgent。

## 技术方案
`kernel/sched/core.c` 中 `proxy_reset_donor()` 把 `rq->next_class = rq->curr->sched_class` 改为条件式：`if (sched_class_above(rq->curr->sched_class, rq->next_class)) rq->next_class = rq->curr->sched_class;`。只抬不降——高于 `curr` 的 `next_class` 是任意更高类 wakeup 经 `wakeup_preempt()` 留下的（且 `->wakeup_preempt()` 自 `fa02b2868420` 起忽略他类 donor）；`proxy_reset_donor()` 里的 `resched_curr()` 让下次 pick 重设 `next_class`，保留的抬高让 `rq_modified_above()` 仍能捕获更高类 curr 的重置。

### 2026-12-16 更新
最终合入版本与 v1 相同：`proxy_reset_donor()` 中把无条件 `rq->next_class = rq->curr->sched_class` 改为仅当 `sched_class_above(rq->curr->sched_class, rq->next_class)` 时抬高，避免吞掉更高类 wakeup 留下的 `next_class`；合入 commit 为 `e604ec6f3c03a222d3d17e2458c05307e9efac91`（1 file changed, 6 insertions(+), 1 deletion(-)）。

## 版本演进与当前进展
*current_version: v1（2026-11-03，<20261102192907.2177529-1-tj@kernel.org>）*。

- v1 发出后无 review；2026-12-16 Tejun Heo ping，Peter Zijlstra 回复 "Sorry, drowned in the noise, have it now. Will queue."。
- 同日 tip-bot2 for Tejun Heo 公布已合入 tip/sched/urgent：`Commit-ID: e604ec6f3c03a222d3d17e2458c05307e9efac91`，Committer Peter Zijlstra，CommitterDate Wed Dec 16 09:55:47 2026 +0100，连带 `Fixes: c6fe97c34a1a`。

## Maintainer 意见与讨论焦点
- **Peter Zijlstra（sched 维护者）**：此前邮件被淹没，本日确认已处理并直接合入；以 Committer 身份签署该补丁。
- **Tejun Heo（作者）**：本日 ping 推进，无技术争议。
- 无 NAK；维护者在合入时保留原 patch 说明与 `Fixes` 标签。

## 合入评估
*likelihood=merged*。补丁已进入 `tip/sched/urgent`，提交为 `e604ec6f3c03a222d3d17e2458c05307e9efac91`（+6/−1，kernel/sched/core.c）。*blocking_issues*：无。*next_action*：跟踪 sched/urgent 后续进入主线（及 stable 回合）。

## 效果评估
暂无量化数据；作者说明这是逻辑缺陷导致的调度延迟——RT 任务被推迟到下一次 schedule，修复保持既有 `WARN_ON_ONCE(rq->donor == rq->curr)` 与 `resched_curr()` 假设不变。

## 我可以参与的点
该修复已在 tip/sched/urgent 合入，当前阶段暂无明显参与空间，可持续观察后续进入主线、stable 回合以及 proxy exec/sched_ext 组合下的回归情况；如感兴趣可在 proxy exec + sched_ext 负载上补一条验证记录。

## 参考链接
- tip-bot commit: https://lore.kernel.org/all/179741203779.3929465.5556938446979553140.tip-bot2@tip-bot2/
- 原始 patch: https://lore.kernel.org/all/20261102192907.2177529-1-tj@kernel.org/
- Peter Zijlstra Will queue 回复: https://lore.kernel.org/all/20261215205853.GA2982931@noisy.programming.kicks-ass.net/
- Tejun Heo ping: https://lore.kernel.org/all/aa0f9d9e832efce97acaebc4656e8dfb@kernel.org/
