---
id: sched-20261204-003
date: '2026-12-04'
subject: 'sched/core: Fix race between set_cpus_allowed_ptr() and CPU hot-plug'
subsystem: sched
type: fix
status: merged_tip
severity: high
thread_root_msgid: <179637474298.2082270.12599021593852340696.tip-bot2@tip-bot2>
lore_url: https://lore.kernel.org/all/179637474298.2082270.12599021593852340696.tip-bot2@tip-bot2/
authors:
- Peter Zijlstra
maintainers_involved: []
current_version: v1
patch_series:
- version: v1
  msgid: <179638266345.2082270.12299856026120564057.tip-bot2@tip-bot2>
  date: '2026-12-04'
  summary: 5 个提交：抽出 __set_cpus_allowed_force() 与 __select_fallback_rq()，删除 __migrate_task()，migration_cpu_stop()
    与两处 push stopper 改用已持锁的 fallback 选择
  review_outcome: 由 tip-bot2 合入 tip/sched/urgent；同日由 95266806273d 修订为 6b4390894767，无反对意见
upstream_commit: 6b4390894767a016dc9187b83de280e9b7021630
fixes_commit: af449901b84c
merged_branch: tip/sched/urgent
merge_assessment:
  likelihood: merged
  blocking_issues: []
  next_action: 无需再动作；如需确认 Karl 的 TLA+ 场景覆盖与否，在 sched-20261204-002 线程跟进
contribution_opportunities:
- kind: testing
  description: 在 IRQ affinity 变更 + CPU hotplug 循环下复测 WARN_ON_ONCE(!pending) 是否消失
- kind: review
  description: 核对删除 kthread.c 两处 p->pi_lock 后各调用者是否已持 pi_lock（guard(task_rq_lock)
    只取 rq lock）
- kind: discussion
  description: 确认 Karl 的 TLA+ 交错场景是否被 6b4390894767 覆盖
generated_at: '2026-12-04T23:59:00+08:00'
source_email_count: 5
related_articles:
- sched-20261204-002
tags:
- affinity
- syzbot
- preempt
title: 'sched/core: Fix race between set_cpus_allowed_ptr() and CPU hot-plug'
layout: article
---

## TL;DR

Peter Zijlstra 的 5 个 `sched/core` 提交在 2026-12-04 由 tip-bot2 合入 `tip/sched/urgent`，修复 Sebastian Andrzej Siewior 解出的 syzbot 报告：IRQ 线程 `set_cpus_allowed_ptr()` 与 CPU hot-unplug 并发时，`migration_cpu_stop()` 里 `__migrate_task()` 因 `is_cpu_allowed()` 失败而静默返回，任务落在 `cpus_mask` 之外的 CPU 上，随后 `migrate_enable()` 触发 `affine_move_task()` 的 `WARN_ON_ONCE(!pending)`。修法是让 `migration_cpu_stop()` 在 `!is_cpu_allowed()` 时调用新增的 `__select_fallback_rq()` 并把 `set_cpus_allowed_force()` 拆出已持锁的 `__set_cpus_allowed_force()` 变体；此前由 Sebastian 报告的同类问题另见 v3 补丁线程（<a class="article-ref" href="/lkm/2026/12/04/sched-20261204-002-sched-reset-cpumask-if-migrate-task-failed-for-migration-cpu.html">sched-20261204-002</a>）。已合入，无未决分歧。

## 背景与问题

syzbot 报告（`syzbot+6835d5c11145e4f77057@syzkaller.appspotmail.com`）能稳定触发 `affine_move_task()` 的 `WARN_ON_ONCE(!pending)`，Sebastian Andrzej Siewior 解出了完整时序：

> "After the affinity of an IRQ has been changed, the IRQ-core sets IRQTF_AFFINITY and wakes the relevant interrupt threads which need to adjust their affinity mask. The thread will then invoke set_cpus_allowed_ptr() to update the mask. Based on the new mask a CPU is chosen on which the thread should run.
>
> It is verified that this CPU is online however there is no guarantee that this CPU remains online while affine_move_task() is moving _this_ task. Since the current task requests the migration the stopper/migration_cpu_stop() is involved at which point the task pauses for a while. If the CPU goes offline (or is no longer cpu_online_mask) then __migrate_task() (due to is_cpu_allowed() reject) will return the rq of the CPU on which the task is currently running (which does not match it's task_struct::cpus_mask).
>
> The aftermath: The IRQ-thread's CPU and task's cpus_mask do not match. A migrate_disable()-> schedule() will change task_struct::cpus_ptr ensuring that the following migrate_enable() will update the task to the requested affinity mask. At this point, affine_move_task() expects task_struct::migration_pending set but it is NULL because noone requested an affinity change while the task was in migrate-disable section."

commit message 给出的交错图：

```
  CPU-A					CPU-B
  irq_thread()
    irq_thread_check_affinity()
      set_cpus_allowed_ptr(B)
        __set_cpus_allowed_ptr_locked()
	  affine_move_task()
	    stop_one_cpu_nowait(..., migration_cpu_stop);

					<cpu-hot-unplug> // bye-bye!

  </switch-to: stopper-thread>
    migration_cpu_stop()
      __migrate_task()
        is_cpu_allowed() // false! XXX case
	complete()

 </switch-to: irq_thread>
   // now running with cpus_mask = B, on CPU-A
   migrate_disable()
   schedule()
     migrate_disable_switch()
					<cpu-hot-plug> // we're back!
   migrate_enable()
     __set_cpus_allowed_ptr_locked()
       dest_cpu = cpumask_any_and_distribute(, &p->cpus_mask); // B
       affine_move_task()
         if (cpumask_test_cpu(task_cpu(), &p->cpus_mask)) // false!
	 if (!(flags & SCA_MIGRATE_ENABLE)) // false; this is in fact migrate_enable
	 WARN_ON_ONCE(!pending) // BOOM!
```

引入该路径的提交为 `Fixes: af449901b84c ("sched: Add migrate_disable()")`；IRQ thread 路径下 `set_cpus_allowed_ptr()` 未取 `cpus_read_lock()`，因为 CPU 下线后还会有一次更新，无需阻塞 hotplug。（`force_compatible_cpus_allowed_ptr()` 的注释改动来自 Sebastian Andrzej Siewior，已折叠进修订版提交。）

`sched_non_preferred_cpu_push_stop()` 与 `__balance_push_cpu_stop()` 也用了同一个 `__migrate_task()` 辅助函数，存在同类「目标 CPU 不再允许」问题。

## 技术方案

5 个提交按「先建工具、再改调用点」的顺序叠放（均为 Peter Zijlstra 作者，Ingo Molnar committer，最终 4 个由 Peter Zijlstra committer）：

1. `sched/core: Introduce __set_cpus_allowed_force()`（e4ab146fb64a，AuthorDate 2025-09-09）：把原 `set_cpus_allowed_force()` 的核心抽成 `__set_cpus_allowed_force()`，要求调用者已持 `p->pi_lock` 与 `rq->lock`（`do_set_cpus_allowed()` 加 `lockdep_assert_held(&p->pi_lock)` 与 `lockdep_assert_rq_held(task_rq(p))`），外层 `set_cpus_allowed_force()` 保留 `guard(__task_rq_lock)(p)` 包装；`cpuset_cpus_allowed_fallback()` 改调 `__set_cpus_allowed_force()`；`include/linux/sched.h` 导出新原型。
2. `sched/core: Introduce __select_fallback_rq()`（2ed334c78bec）：把 `select_fallback_rq()` 改名为 `__select_fallback_rq()`（内部改用 `__set_cpus_allowed_force()`），新增 `select_fallback_rq()` 包装 `guard(__task_rq_lock)(p); return __select_fallback_rq(cpu, p);`。
3. `sched/core: Absorb pi->lock into set_cpus_allowed_force()`（47578f68a641）：剩余调用者都已持 `p->pi_lock`，于是把 `guard(__task_rq_lock)` 换成 `guard(task_rq_lock)`，并删掉 `kernel/kthread.c` 中 `__kthread_bind_mask()` 与 `kthread_affine_preferred()` 两处 `scoped_guard(raw_spinlock_irqsave, &p->pi_lock)` 包装。
4. `sched/core: Fix race between set_cpus_allowed_ptr() and CPU hot-plug`（初版 95266806273d，修订版 6b4390894767）：
   - 删除 `__migrate_task()` 辅助函数及其「Affinity changed (again)」recheck；
   - `migration_cpu_stop()` 中当 `task_on_rq_queued(p)` 时：`int cpu = arg->dest_cpu; if (!is_cpu_allowed(p, cpu)) cpu = __select_fallback_rq(rq->cpu, p);` 然后 `update_rq_clock(rq); rq = move_queued_task(rq, &rf, p, cpu);`；删掉原先"`__migrate_task()` can fail … probably not a big deal"的 XXX 注释；
   - `__balance_push_cpu_stop()` 与 `sched_non_preferred_cpu_push_stop()` 改为直接 `move_queued_task()`；修订版（6b4390894767，Peter 自己 committer）进一步把两处的 `select_fallback_rq()` 移到 `rq_lock(rq, &rf)` 之后改为 `__select_fallback_rq()`，并把 `force_compatible_cpus_allowed_ptr()` 的注释从「`__migrate_task()` can fail silently…」改为「`migration_cpu_stop()` can silently choose a different CPU in the face of concurrent offlining of the chosen destination CPU, so take the hotplug lock to ensure that the migration succeeds.」
   - commit message 特别说明：`select_fallback_rq()` 的返回值按构造必满足 `is_cpu_allowed()`，因此无需再检查，故删掉 `__migrate_task()`。
   - 标签：`Reported-by: syzbot+6835d5c11145e4f77057@syzkaller.appspotmail.com`、`Closes: https://lore.kernel.org/all/6a9919ac.94649fcc.25487e.0005.GAE@google.com/`、`Debugged-by: Sebastian Andrzej Siewior <bigeasy@linutronix.de>`、`Fixes: af449901b84c ("sched: Add migrate_disable()")`。

设计取舍：与其在持 `rq->lock` 的 `migration_cpu_stop()` 里 drop 锁再重取（此前 Karl Mehltretter 验证过可行但锁序复杂），不如把 fallback rq 选择拆出已持锁变体 `__select_fallback_rq()`，保持锁不释放；代价是 `__set_cpus_allowed_force()` 的调用者必须满足 `pi_lock` + `rq->lock` 前置条件（用 `lockdep_assert_rq_held(task_rq(p))` 强制）。

## 版本演进与当前进展

*current_version: v1（2026-12-04 合入，`<179637474298.2082270.12599021593852340696.tip-bot2@tip-bot2>`，5 个提交）*。

- 2026-12-04 16:59:02 tip-bot2 合入 `sched/core: Fix race between set_cpus_allowed_ptr() and CPU hot-plug`（95266806273d），同分钟合入 `Introduce __set_cpus_allowed_force()`（e4ab146fb64a）、`Introduce __select_fallback_rq()`（2ed334c78bec）、`Absorb pi->lock into set_cpus_allowed_force()`（47578f68a641）。
- 2026-12-04 19:11:03 tip-bot2 再次发出修订版 `Fix race between set_cpus_allowed_ptr() and CPU hot-plug`（6b4390894767，Peter Zijlstra 作为 committer）：新增 `__balance_push_cpu_stop()` 与 `sched_non_preferred_cpu_push_stop()` 中把 `select_fallback_rq()` 移入 `rq_lock()` 并改用 `__select_fallback_rq()`，并折叠 `force_compatible_cpus_allowed_ptr()` 的注释（该注释改动来自 Sebastian Andrzej Siewior 对本线程 v3 补丁的请求，Peter 在邮件中回「Done, thanks!」）。
- 对应的人工讨论线程（Sebastian 的 v3 补丁与 Karl Mehltretter 的 TLA+ 模型复现）见同日文章 <a class="article-ref" href="/lkm/2026/12/04/sched-20261204-002-sched-reset-cpumask-if-migrate-task-failed-for-migration-cpu.html">sched-20261204-002</a>。

## Maintainer 意见与讨论焦点

- **Peter Zijlstra（sched 维护者/作者）**：本人在 12-04 的邮件线程中确认了该实现路线——把 `select_fallback_rq()` 移到 `rq_lock()` 之后并改用 `__select_fallback_rq()`，覆盖 `migration_cpu_stop()`、`__balance_push_cpu_stop()` 与 `sched_non_preferred_cpu_push_stop()` 三处；对 Sebastian 的注释折叠请求回「Done, thanks!」。
- **Ingo Molnar（sched 维护者/committer）**：前 4 个提交由其作为 committer 合入（CommitterDate Fri, 04 Dec 2026 09:38–09:39 +01:00）。
- **Sebastian Andrzej Siewior**：在 commit message 中被署名 `Debugged-by`，解出了 syzbot 报告的完整交错；其本人 v3 补丁线程的评审意见见 <a class="article-ref" href="/lkm/2026/12/04/sched-20261204-002-sched-reset-cpumask-if-migrate-task-failed-for-migration-cpu.html">sched-20261204-002</a>。
- **Karl Mehltretter**：未在本系列邮件中直接发言，但在同日线程提出 TLA+ 模型找到的另一条交错（`__migrate_task()` recheck 被 22bdf9cf90ec 删除后暴露），并验证「`__select_fallback_rq()` 置于 `rq_lock()` 下」可修复。
- 无 NAK，无未解决分歧。

## 合入评估

*likelihood=merged*。5 个提交已于 2026-12-04 合入 `tip/sched/urgent`（`merged_branch=tip/sched/urgent`，`upstream_commit=6b4390894767a016dc9187b83de280e9b7021630`，`fixes_commit=af449901b84c`）。卡点已解除：syzbot 报告的 `WARN_ON_ONCE(!pending)` 被 `migration_cpu_stop()` 的 fallback 选择直接消除，且不再有持锁路径二次取 `rq->lock` 的递归死锁（`__select_fallback_rq()` 明确要求已持锁）。*blocking_issues*：无。*next_action*：本系列无需再动作；如 Karl 的 TLA+ 场景（`sched_cpu_dying()` 的 "Dying CPU not properly vacated!"）在 6b4390894767 上仍未覆盖，需在 <a class="article-ref" href="/lkm/2026/12/04/sched-20261204-002-sched-reset-cpumask-if-migrate-task-failed-for-migration-cpu.html">sched-20261204-002</a> 线程另行跟进。

## 效果评估

- 由 syzbot 报告与 Sebastian 的时序分析可确认：修复前 `migration_cpu_stop()` 会在 `!is_cpu_allowed()` 时静默保留任务在原 rq，导致任务运行在 `cpus_mask` 之外并触发 `affine_move_task()` 的 `WARN_ON_ONCE(!pending)`；修复后 fallback 选出的 CPU 按构造必满足 `is_cpu_allowed()`，任务被 `move_queued_task()` 搬到允许的 CPU。
- 邮件中未给出 benchmark 或复现次数统计（未见量化数据）；属正确性修复。
- 代价：`__set_cpus_allowed_force()` 的调用者需显式满足 `pi_lock` + `rq_lock`（由 lockdep 断言捕获）。

## 我可以参与的点

- **testing**：在真实 IRQ affinity 变更 + CPU hotplug 循环（`irq_thread_check_affinity()` 路径）下复测 `WARN_ON_ONCE(!pending)` 是否消失，并观察 `__select_fallback_rq()` 在 `rq_lock()` 下被调用时 `task_rq(p)` 与 `rq` 可能不一致的边界（如 `sched_non_preferred_cpu_push_stop()`）。
- **review**：核对 `Absorb pi->lock into set_cpus_allowed_force()` 删除 `kernel/kthread.c` 两处 `p->pi_lock` 后，`kthread_affine_preferred()` 等调用者是否确实都已持 `p->pi_lock`（`guard(task_rq_lock)` 只取 `rq->lock`）。
- **discussion**：在 <a class="article-ref" href="/lkm/2026/12/04/sched-20261204-002-sched-reset-cpumask-if-migrate-task-failed-for-migration-cpu.html">sched-20261204-002</a> 线程确认 Karl 的 TLA+ 场景是否已被 6b4390894767 覆盖。

## 参考链接

- tip-bot2: sched/core: Introduce __set_cpus_allowed_force(): https://lore.kernel.org/all/179637475225.2082270.13890953256572067941.tip-bot2@tip-bot2/
- tip-bot2: sched/core: Introduce __select_fallback_rq(): https://lore.kernel.org/all/179637475076.2082270.5980943521746151519.tip-bot2@tip-bot2/
- tip-bot2: sched/core: Absorb pi->lock into set_cpus_allowed_force(): https://lore.kernel.org/all/179637474931.2082270.3821281806391612401.tip-bot2@tip-bot2/
- tip-bot2: sched/core: Fix race between set_cpus_allowed_ptr() and CPU hot-plug（初版 95266806273d）: https://lore.kernel.org/all/179637474298.2082270.12599021593852340696.tip-bot2@tip-bot2/
- tip-bot2: sched/core: Fix race between set_cpus_allowed_ptr() and CPU hot-plug（修订版 6b4390894767）: https://lore.kernel.org/all/179638266345.2082270.12299856026120564057.tip-bot2@tip-bot2/
- syzbot 原始报告（commit message 中 Closes 链接）: https://lore.kernel.org/all/6a9919ac.94649fcc.25487e.0005.GAE@google.com/
- 相关人工线程（Sebastian v3 补丁）: https://lore.kernel.org/all/20261204124434.GT2668804@noisy.programming.kicks-ass.net/
- stable backport: 未获取到
