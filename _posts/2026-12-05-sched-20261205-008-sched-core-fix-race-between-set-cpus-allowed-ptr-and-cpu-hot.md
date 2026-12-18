---
id: sched-20261205-008
date: '2026-12-05'
subject: 'sched/core: Fix race between set_cpus_allowed_ptr() and CPU hot-plug'
subsystem: sched
type: fix
status: merged_tip
severity: high
thread_root_msgid: <179646474218.2286038.8827776550214463134.tip-bot2@tip-bot2>
lore_url: https://lore.kernel.org/all/179646474218.2286038.8827776550214463134.tip-bot2@tip-bot2/
authors:
- Peter Zijlstra
maintainers_involved:
- Peter Zijlstra
- Ingo Molnar
current_version: null
patch_series: []
upstream_commit: c1fd8d5070db39f6c222ca2c06235313fc972c55
fixes_commit: af449901b84c9
merged_branch: tip/sched/urgent
merge_assessment:
  likelihood: merged
  blocking_issues: []
  next_action: 等待进入 mainline/stable；关注同日 Karl 提出的 push stopper 锁后选择 cpuset fallback
    WARN 与 WARN_DOUBLE_CLOCK 细节是否需追加补丁
contribution_opportunities:
- kind: testing
  description: 在 tip/sched/urgent 上复跑 IRQ affinity 变更 + CPU hotplug 竞态并回归 migrate_disable/enable
    路径
- kind: review
  description: 核对 migration_cpu_stop 的 __select_fallback_rq 锁/clock 假设及两处 push stopper
    改 move_queued_task 后的边界
- kind: testing
  description: 评估向 6.12/6.6 等 stable 分支回退的可行性与签名差异
generated_at: '2026-12-05T23:59:00+08:00'
source_email_count: 1
related_articles:
- sched-20261121-002
- sched-20261126-019
- sched-20261129-002
- sched-20261202-009
tags:
- affinity
- preempt
- syzbot
title: 'sched/core: Fix race between set_cpus_allowed_ptr() and CPU hot-plug'
layout: article
---

## TL;DR

本文为增量更新，完整脉络见下。

- <a class="article-ref" href="/lkm/2026/11/21/sched-20261121-002-sched-reset-cpumask-if-migrate-task-failed-for-migration-cpu.html">sched-20261121-002</a>：Sebastian Andrzej Siewior 发 v3 修 syzbot 报的竞态：IRQ 亲和性变更与 CPU hotplug 并发时，`affine_move_task()` 里 `__migrate_task()` 因目标 CPU 下线而失败，任务停在当前 rq 但 `cpus_mask` 仍指向旧 mask，后续 `migrate_enable()` 因 `migration_pending` 为 NULL 触发出错。补丁在 `__migrate_task()` 失败时用 `do_set_cpus_allowed()` 把任务 mask 重置为当前所在 rq。Karl Mehltretter 复测确认 syzbot 警告消失，但发现该路径二次更新 rq clock 触发 `WARN_DOUBLE_CLOCK`。
- <a class="article-ref" href="/lkm/2026/11/26/sched-20261126-019-sched-reset-cpumask-if-migrate-task-failed-for-migration-cpu.html">sched-20261126-019</a>：Peter Zijlstra 与 Sebastian 深入分析交错与 `__set_cpus_allowed_ptr_locked()` 行为之后，Peter 提出替代 diff：删掉 `__migrate_task()`，让 `migration_cpu_stop()`、`__balance_push_cpu_stop()`、`sched_non_preferred_cpu_push_stop()` 等统一走 `select_fallback_rq()`，并建议 `___migrate_enable()` 对静默失败 WARN。
- <a class="article-ref" href="/lkm/2026/11/29/sched-20261129-002-sched-reset-cpumask-if-migrate-task-failed-for-migration-cpu.html">sched-20261129-002</a>：Karl 复测 Peter 的改写 diff，报告在 `migration_cpu_stop()` 持 `rq->lock` 时调用 `select_fallback_rq()` 会进入 `set_cpus_allowed_force()` 二次取 `rq->lock`，触发 `possible recursive locking detected` 死锁（arm64 KVM，RT 与非 RT 均复现）；给出释放/重取 `rq->lock` + 重查 `task_rq(p) == rq && task_on_rq_queued(p)` 的可通过方案，并质疑两处 push stopper 是否仍需 `is_cpu_allowed()`。
- <a class="article-ref" href="/lkm/2026/12/02/sched-20261202-009-sched-reset-cpumask-if-migrate-task-failed-for-migration-cpu.html">sched-20261202-009</a>：**Sebastian 确认也注意到该死锁并贴出完整 lockdep 报告**（7.4.0-rc5+ PREEMPT_RT，`___task_rq_lock` ← `set_cpus_allowed_force` ← `select_fallback_rq` ← `migration_cpu_stop`），同时提到他加了「缺 HP lock」的 warning，第一个触发者是 `kthread_affine_node()`（并说明为何该处可忽略）；**Peter Zijlstra 回复**「Durr. Dropping rq lock here makes my head hurt. Perhaps I'll try and make `__select_fallback_rq()` or somesuch. I'll have a poke.」，并说明这些路径都持 `p->pi_lock`（因此 IRQ 与抢占已禁用、affinity mask 已锁、hotplug 因 `deactivate_cpu` 等会等 RCU grace period）。尚无新版本补丁。
- <a class="article-ref" href="/lkm/2026/12/05/sched-20261205-008-sched-core-fix-race-between-set-cpus-allowed-ptr-and-cpu-hot.html">sched-20261205-008</a>（今天）：**Peter Zijlstra 的修复已合入 tip 的 `sched/urgent` 分支**（commit `c1fd8d5070db39f6c222ca2c06235313fc972c55`，Ingo Molnar 提交）：删掉 `__migrate_task()`，`migration_cpu_stop()` 在 `!is_cpu_allowed()` 时调用 `__select_fallback_rq(rq->cpu, p)` 后直接 `move_queued_task()`，并同步改造 `__balance_push_cpu_stop()` 与 `sched_non_preferred_cpu_push_stop()`，彻底消除任务运行在允许 mask 之外的状态；commit 引用 Sebastian 解码的 syzbot 报告与 `syzbot+6835d5c11145e4f77057`。同日 Karl 另在邮件线程指出 stopper 路径锁后选择仍有 cpuset fallback WARN 与 `WARN_DOUBLE_CLOCK` 细节，已由对应文章单独记录。

## 背景与问题

（承接 <a class="article-ref" href="/lkm/2026/11/21/sched-20261121-002-sched-reset-cpumask-if-migrate-task-failed-for-migration-cpu.html">sched-20261121-002</a> / <a class="article-ref" href="/lkm/2026/11/26/sched-20261126-019-sched-reset-cpumask-if-migrate-task-failed-for-migration-cpu.html">sched-20261126-019</a> / <a class="article-ref" href="/lkm/2026/11/29/sched-20261129-002-sched-reset-cpumask-if-migrate-task-failed-for-migration-cpu.html">sched-20261129-002</a> / <a class="article-ref" href="/lkm/2026/12/02/sched-20261202-009-sched-reset-cpumask-if-migrate-task-failed-for-migration-cpu.html">sched-20261202-009</a>）IRQ 亲和性被改后，IRQ core 置 `IRQTF_AFFINITY` 并唤醒中断线程去 `set_cpus_allowed_ptr()` 更新 mask。CPU 已验证 online，但没保证它在 `affine_move_task()` 迁移期间保持 online。commit message 引用 Sebastian 解码的 syzbot 报告：线程按新 mask 选定的 CPU 在 `affine_move_task()` 迁移该任务时下线（或已不在 `cpu_online_mask`），`__migrate_task()` 因 `is_cpu_allowed()` 拒绝而返回任务当前运行的 rq（与 `p->cpus_mask` 不匹配）；之后 IRQ 线程在 `migrate_disable()`→`schedule()` 中改 `cpus_ptr`，`migrate_enable()` 时期望 `task_struct::migration_pending` 非 NULL 却为 NULL，触发 `affine_move_task()` 的 `WARN_ON_ONCE(!pending)`：

```
CPU-A                               CPU-B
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

此前讨论的背景与三类方案取舍见 <a class="article-ref" href="/lkm/2026/11/21/sched-20261121-002-sched-reset-cpumask-if-migrate-task-failed-for-migration-cpu.html">sched-20261121-002</a> 至 <a class="article-ref" href="/lkm/2026/12/02/sched-20261202-009-sched-reset-cpumask-if-migrate-task-failed-for-migration-cpu.html">sched-20261202-009</a>（原 v3 的 `do_set_cpus_allowed()` 重置 mask 有 `WARN_DOUBLE_CLOCK`；Peter 的 `select_fallback_rq()` 改写被 Karl 证明持锁递归；Karl 提出 drop/reacquire `rq->lock`；Peter 决定做 `__select_fallback_rq()` 持锁变体）。

## 技术方案

**今日合入的正式修复**（`kernel/sched/core.c`，+13/−36，commit `c1fd8d5070db39f6c222ca2c06235313fc972c55`）：

- 删除 `__migrate_task()` 及其 `if (!is_cpu_allowed(p, dest_cpu)) return rq;` 检查（避免迁移静默失败后任务留在不允许的 CPU 上）；改为前置声明 `static int __select_fallback_rq(int cpu, struct task_struct *p);`。
- `migration_cpu_stop()`：当任务仍在队列上时，若 `!is_cpu_allowed(p, arg->dest_cpu)`，则 `cpu = __select_fallback_rq(rq->cpu, p)` 强制选一个允许的 CPU，然后 `update_rq_clock(rq)` 并直接 `rq = move_queued_task(rq, &rf, p, cpu)`；否则 `p->wake_cpu = arg->dest_cpu`。commit 说明：`select_fallback_rq()` 的返回值按构造即满足 `is_cpu_allowed()`，无需再查。
- `__balance_push_cpu_stop()` 与 `sched_non_preferred_cpu_push_stop()`：把 `__migrate_task(rq, &rf, p, cpu)` 改为直接 `move_queued_task(rq, &rf, p, cpu)`。
- 删除 `migration_cpu_stop()` 中「`__migrate_task()` 可能失败，任务可能留在 dodgy CPU，CPU hotplug 时会被推走」的 `XXX` 注释；更新 `force_compatible_cpus_allowed_ptr()` 的注释为「`migration_cpu_stop()` 在目标 CPU 并发下线时可静默选择不同 CPU」。

**历史方案（供对照）**：原 v3 在 `__migrate_task()` 失败时用 `do_set_cpus_allowed()` 重置 mask（遗留 `WARN_DOUBLE_CLOCK`）；Peter 11-26 的改写统一走 `select_fallback_rq()`（在 `migration_cpu_stop()` 持 `rq->lock` 时递归取锁死锁，<a class="article-ref" href="/lkm/2026/11/29/sched-20261129-002-sched-reset-cpumask-if-migrate-task-failed-for-migration-cpu.html">sched-20261129-002</a>）；Karl 11-29 的 drop/reacquire `rq->lock` 方案（<a class="article-ref" href="/lkm/2026/12/02/sched-20261202-009-sched-reset-cpumask-if-migrate-task-failed-for-migration-cpu.html">sched-20261202-009</a>）；如今合入版本通过持锁安全的 `__select_fallback_rq()` 在 `migration_cpu_stop()` 内完成 fallback 选择。

## 版本演进与当前进展

*current_version: null（tip-bot 合入通知；源补丁为 Peter Zijlstra 的新版本，无版本编号）*。

- 2026-11-20：Sebastian 发 v3（`<20261120171658.Cf9qIU-Y@linutronix.de>`）；Karl 发现 `WARN_DOUBLE_CLOCK`（<a class="article-ref" href="/lkm/2026/11/21/sched-20261121-002-sched-reset-cpumask-if-migrate-task-failed-for-migration-cpu.html">sched-20261121-002</a>）。
- 2026-11-26：Peter 提出 `select_fallback_rq()` 改写 diff（<a class="article-ref" href="/lkm/2026/11/26/sched-20261126-019-sched-reset-cpumask-if-migrate-task-failed-for-migration-cpu.html">sched-20261126-019</a>）；11-29 Karl 证明递归锁死锁（<a class="article-ref" href="/lkm/2026/11/29/sched-20261129-002-sched-reset-cpumask-if-migrate-task-failed-for-migration-cpu.html">sched-20261129-002</a>）。
- 2026-12-02：Sebastian 贴出 RT lockdep 报告，Peter 承诺尝试 `__select_fallback_rq()`（<a class="article-ref" href="/lkm/2026/12/02/sched-20261202-009-sched-reset-cpumask-if-migrate-task-failed-for-migration-cpu.html">sched-20261202-009</a>）。
- 2026-12-03：Peter 在 `peterz/queue.git sched/urgent` 分出补丁（AuthorDate 2026-12-03 15:46:08 +01:00）。
- **2026-12-05**：tip-bot2 通知该提交以 `c1fd8d5070db39f6c222ca2c06235313fc972c55` 合入 `sched/urgent`（CommitterDate 2026-12-05 10:56:32 +01:00，Ingo Molnar 提交）；同日邮件线程中 Karl 继续报告 push stopper 锁后选择的两个新细节。

## Maintainer 意见与讨论焦点
- **Peter Zijlstra（sched 维护者，作者）**：最终选择新增/使用持锁安全的 `__select_fallback_rq()`，在 `migration_cpu_stop()` 中做 fallback 后直接 `move_queued_task()`，并删掉 `__migrate_task()`；commit 中明确「Since the return value of select_fallback_rq() must, per construction, be is_cpu_allowed(), there is no point in checking that again」。
- **Ingo Molnar（sched 维护者，提交者）**：将补丁提交到 tip `sched/urgent`（`CommitterDate Sat, 05 Dec 2026 10:56:32 +01:00`）。
- **Sebastian Andrzej Siewior**：解码 syzbot 报告（`Debugged-by`），并为此前讨论确认递归锁问题。
- **syzbot**：原始报告 `syzbot+6835d5c11145e4f77057@syzkaller.appspotmail.com`，`Closes: https://lore.kernel.org/all/6a9919ac.94649fcc.25487e.0005.GAE@google.com/`。
- 未决争议（来自同日邮件线程，非本 commit 内容）：Karl 指出 push stopper 路径在 rq lock 后调用 `__select_fallback_rq()` 可能触发 cpuset fallback 对已离 rq 任务 `do_set_cpus_allowed()` 的 WARN 以及 `WARN_DOUBLE_CLOCK`，需用 `rq_clock_start/stop_loop_update()` 包住；该点尚未反映在本 commit 中，维护者未在邮件中回复。

## 合入评估
*likelihood=merged*。修复已由 Ingo Molnar 提交并进入 tip `sched/urgent` 分支（commit `c1fd8d5070db39f6c222ca2c06235313fc972c55`），带 `Reported-by: syzbot`、`Debugged-by: Sebastian Andrzej Siewior`、`Fixes: af449901b84c9 ("sched: Add migrate_disable()")`、`Signed-off-by: Peter Zijlstra (Intel)` 与 `Signed-off-by: Ingo Molnar`。*merged_branch=tip/sched/urgent*。*blocking_issues*：无（就该 commit 而言）；待观察的是同日 Karl 在邮件线程提出的 push stopper 路径 clock/cpuset fallback 细节是否触发后续修正补丁。*next_action*：等待进入 mainline 及 stable 回合（`Fixes:` 指向 `af449901b84c9`，Cc linux-kernel）；若 Karl 的两个 stopper 问题获确认，可能需追加补丁。

## 效果评估
正确性修复，无性能数据。依据 syzbot 报告该竞态可稳定触发 `affine_move_task()` 的 `WARN_ON_ONCE(!pending)`；修复后任务不再可能运行在 `cpus_mask` 之外的 CPU 上（由 `__select_fallback_rq()` 保证返回值必满足 `is_cpu_allowed()`）。本 commit 邮件本身无 benchmark 或复现次数数据；相关 QEMU/模型测试数据见同日 <a class="article-ref" href="/lkm/2026/12/05/sched-20261205-007-sched-reset-cpumask-if-migrate-task-failed-for-migration-cpu.html">sched-20261205-007</a> 的线程记录（属 stopper 路径验证，非本 commit 专属）。

## 我可以参与的点
- **testing**：在 v7.4-rc / tip/sched/urgent 上复跑 syzbot 的 IRQ 线程亲和性变更 + CPU hotplug 竞态场景，并回归 `migrate_disable()`/`migrate_enable()` 与 `force_compatible_cpus_allowed_ptr()` 路径，确认 `WARN_ON_ONCE(!pending)` 不再出现。
- **review**：核对 `migration_cpu_stop()` 中 `__select_fallback_rq()` 的锁/clock 假设，以及 `__balance_push_cpu_stop()`、`sched_non_preferred_cpu_push_stop()` 改为 `move_queued_task()` 后是否仍需处理 Karl 提出的 cpuset fallback 与 `WARN_DOUBLE_CLOCK` 场景。
- **testing**：检查该 commit 在 6.12/6.6 等企业/stable 分支回退的可行性（`Fixes: af449901b84c9` 自 migrate_disable 引入，需核对与 `__select_fallback_rq()` 签名在各版本的差异）。

## 参考链接
- tip-bot2 合入通知（commit `c1fd8d5070db`）: https://lore.kernel.org/all/179646474218.2286038.8827776550214463134.tip-bot2@tip-bot2/
- syzbot 报告 Closes 链接: https://lore.kernel.org/all/6a9919ac.94649fcc.25487e.0005.GAE@google.com/
- v3 补丁（历史方案）: https://lore.kernel.org/all/20261120171658.Cf9qIU-Y@linutronix.de/
- Sebastian 确认递归锁（RT lockdep 报告）: https://lore.kernel.org/all/20261202141255.mZhPlX_h@linutronix.de/
- Peter Zijlstra 回复（拟做 __select_fallback_rq）: https://lore.kernel.org/all/20261202144240.GG2668564@noisy.programming.kicks-ass.net/
- stable backport: 未获取到
