---
id: sched-20261218-004
date: 2026-12-18
subject: A few proxy/deadline offline-migration fixes
subsystem: sched
type: fix
status: rfc
severity: medium
thread_root_msgid: <20261218065616.865477-1-jstultz@google.com>
lore_url: https://lore.kernel.org/all/20261218065616.865477-1-jstultz@google.com/
authors:
- John Stultz
maintainers_involved:
- Peter Zijlstra
- Juri Lelli
current_version: v1
patch_series:
- version: v1
  msgid: <20261218065616.865477-1-jstultz@google.com>
  date: 2026-12-18
  summary: RFC 0/4：push_cpu_stop 队列检查、dl offline 迁移复验、migration-disabled/运行中任务拒绝迁移
  review_outcome: Peter 要求对照 Mathieu 系列去重；Juri 认为不冲突但 3/4、4/4 需 Keisuke cpupri/cpudl
    修复先行；作者一月重发
upstream_commit: null
fixes_commit: null
merged_branch: null
merge_assessment:
  likelihood: unknown
  blocking_issues:
  - 与 Mathieu deadline 系列的重复度未逐补丁核对
  - 3/4、4/4 依赖 Keisuke cpupri/cpudl 修复先行
  - 作者休假至 1 月
  next_action: 一月重发并按 Juri 建议排序依赖、附与 Mathieu 系列的对照
contribution_opportunities:
- kind: testing
  description: 按补丁描述构造四个竞态的 stress 复现（rbtree 双入队、运行中 DL 任务被 offline 迁移）验证修复
- kind: review
  description: 对照 Mathieu v17 RFC 与本系列逐补丁去重并产出 overlap 清单
generated_at: '2026-12-19T15:30:00'
source_email_count: 3
related_articles: []
tags:
- deadline
- proxy_execution
title: A few proxy/deadline offline-migration fixes
layout: article
---

## TL;DR

John Stultz（Google/Android）发 RFC 0/4，修 CPU offline 路径上 proxy/deadline 迁移的四个边界 bug：`push_cpu_stop()` 不检查任务是否仍在队列（可复活 TASK_DEAD 任务触发 `do_task_dead()` BUG）、`dl_task_offline_migration()` 在锁间隙后不复验任务状态（rbtree 损坏）、migration-disabled DL 任务被迁离其 CPU（nr_pinned 损坏 + hotplug 卡死）、运行中或捐赠中的 DL 任务被错误 offline 迁移（两 CPU 同时跑同一任务 → 崩溃）。Peter Zijlstra 要求对照 Mathieu Desnoyers 的补丁去重；Juri Lelli 快速审读后认为与 Mathieu v16 不冲突但 **3/4 与 4/4 会让任务滞留在 offline rq 上，需要 Keisuke 的 cpupri/cpudl 修复先行**。作者声明年底休假、一月重发。

## 背景与问题

作者在 proxy-execution 工作上收到大量 AI review 报告，想整理一个 fixes-only 版本；先分享其中四个 dl offline 迁移边界场景（基于 tip/sched/core）。四个 bug 均为「CPU 下线与任务状态竞态」：

1. `push_cpu_stop()` 从排队到真正运行之间 rq 锁曾释放，被推送任务可能已睡眠/退出。它只检查 `task_rq(p) == rq` 不检查 `task_on_rq_queued(p)`：TASK_DEAD 任务被 `move_queued_task_locked()`+`resched_curr()` 复活会触发 `do_task_dead()` 的 BUG；`.is_blocked` 任务被绕过 `try_to_wake_up()` 入队会在回到 `__schedule()` 时命中 `WARN_ON_ONCE(p->is_blocked)`；deadline 任务对已出队状态传 `DEQUEUE_MIGRATING` 会造成带宽记账错误。
2. `dl_task_offline_migration()` 在 `find_lock_later_rq()` 与 `double_lock_balance()` 两处可能释放 rq 锁；重新拿锁后不复验任务状态。锁间隙中 `proxy_deactivate()` 可把任务移出 runqueue、`proxy_migrate_task()` 可把它迁到别的 rq——`dl_task_timer()` 再往新 rq 入队时任务同时在两个 rq 上，**rbtree 损坏**。
3. throttled 的 DL 任务在 migrate-disabled 区间（实际被 pin）内其 CPU 下线：`dl_task_timer()` 把它迁到 cpus_ptr 之外的 CPU（触发多个警告）；`migrate_enable()` 随后在新 CPU 上递减 nr_pinned 而非旧 CPU——新 CPU nr_pinned 损坏/下溢，旧 CPU 的 `balance_hotplug_wait()` 永久卡死。
4. `dl_task_timer()` 以为 `dl_throttled` 任务不在 rq 上不可能在运行，但 proxy execution 下可能正代表锁等待的 donor 运行一个 throttled 任务；`dl_task_offline_migration()` 可把**正在运行或作为 rq->donor** 的任务迁走——同一任务在两个 CPU 上同时运行，迅速崩溃。

## 技术方案

四补丁（2 文件 +49/−4，基于 tip/sched/core）：

- 1/4 `sched/core`：`push_cpu_stop()` 两处判据加 `|| !task_on_rq_queued(p)`（退出/跳过）。
- 2/4 `sched/deadline`：`dl_task_offline_migration()` 在两处锁释放点之后统一复验（`task_rq(p) != rq || !task_on_rq_queued(p) || !dl_task(p) || !p->dl.dl_throttled` → 返回 NULL）；`dl_task_timer()` 收到 NULL 后释放旧 rq 锁、按任务当前 rq 重锁并 `goto again` 重来。
- 3/4：新增 `dl_task_can_offline_migrate()`（`!is_migration_disabled(p) || !cpumask_test_cpu(cpu_of(rq), p->cpus_ptr)`，同时覆盖 proxy 把任务带出亲和掩码的场景）；`dl_task_timer()` 仅在可迁移时才走 offline 迁移，否则留在原 CPU 等 `migrate_enable()` 后正常 push 走。
- 4/4：`dl_task_can_offline_migrate()` 增加 `task_on_cpu(rq, p) || task_current_donor(rq, p)` 拒绝迁移；把复验条件抽成 `dl_task_offline_stale()`。

方案取向：不做强制迁移，而是「拒绝迁 + 等任务自己收尾后正常 push」——与 3/4 的注释一致（"there is no where to safely move the task"）。

## 版本演进与当前进展

*current_version: v1（RFC，2026-12-18，`<20261218065616.865477-1-jstultz@google.com>`）*

- RFC 首发。作者明确「patchlist has gotten long, a fair number of the changes need more polish and proper changelogs」——只挑了这几个先分享；一月重发（并预告更大的 fixes-only proxy-exec release）。

## Maintainer 意见与讨论焦点

- **Peter Zijlstra**：未逐个 review，要求「Please double check against the patches from Maitheu [Mathieu]; he's been throwing Claude at all this for a while, and has a gazillion patches in flight. Juri has been diligently working through them.」
- **Juri Lelli**：快速对照后结论——这组补丁与 Mathieu 的 v16 基本并列（sit next to, not on top of）、不冲突；**但 3/4 与 4/4 允许任务留在 offline rq 上（等 migrate_enable/收尾），此时需要 Keisuke 的 cpupri/cpudl 离线修复（即 <a class="article-ref" href="/lkm/2026/12/18/sched-20261218-002-sched-deadline-second-bandwidth-accounting-fixes-and-sel.html">sched-20261218-002</a>/009 携带的那枚）先行合入**。Juri 假期临近未细审，期待一月重发版。
- 未解决：与 Mathieu v16/v17 51 补丁 RFC 的重叠关系只做了「cursory look」级别的对照；1/4 的 `push_cpu_stop()` 修复是否已被 Mathieu 的系列覆盖未确认。

## 合入评估

*likelihood=unknown*。RFC 首发无逐补丁 review；两位维护者的意见都是方向性的（去重 + 依赖排序）。*blocking_issues*：与 Mathieu deadline 系列的重复度需逐补丁核对；3/4、4/4 依赖 Keisuke cpupri/cpudl 修复先行；作者休假、一月重发。*next_action*：一月重发时按 Juri 的依赖排序（Keisuke 补丁在前），并做与 Mathieu 系列的对照说明。*status=rfc*。

## 效果评估

补丁正文给出问题机理但无复现数据/数字（四个 bug 均为推演 + AI review 报告驱动；4/4 提到「quickly cause crashes」为定性描述，未见数据）。2/4 的 rbtree 损坏场景无 reproducer。

## 我可以参与的点

- kind: testing — 四个竞态都有明确触发配方（isolcpus + hotplug + SCHED_FIFO spinner + timed futex），按补丁描述构造 stress 测试（尤其 2/4 的 rbtree 双入队、4/4 的「throttled 任务代表 donor 运行中下线其 CPU」）验证修复，是重发版前最有价值的工作。
- kind: review — 对照 Mathieu v17 51 补丁 RFC 与本系列逐条去重（Peter 点名的要求），产出一份 overlap 清单发给两个作者。

## 参考链接

- lore thread: https://lore.kernel.org/all/20261218065616.865477-1-jstultz@google.com/
- Peter 的回复: https://lore.kernel.org/all/20261218100041.GB1480904@noisy.programming.kicks-ass.net/
- Juri 的回复: https://lore.kernel.org/all/ayVKtWNxjGl1bEZV@jlelli-thinkpadt14gen4.remote.csb/
- 依赖的 Keisuke 补丁: https://lore.kernel.org/all/20261218002507.799120-1-keisuke.nishimura@inria.fr/
- 相关文章: <a class="article-ref" href="/lkm/2026/12/18/sched-20261218-002-sched-deadline-second-bandwidth-accounting-fixes-and-sel.html">sched-20261218-002</a>、<a class="article-ref" href="/lkm/2026/12/18/sched-20261218-003-sched-proxy-handle-retained-donors-on-scheduling-class-tran.html">sched-20261218-003</a>、<a class="article-ref" href="/lkm/2026/12/18/sched-20261218-009-sched-deadline-do-not-register-offline-runqueues-in-cpupri-c.html">sched-20261218-009</a>
- tip-bot commit: 未获取到
