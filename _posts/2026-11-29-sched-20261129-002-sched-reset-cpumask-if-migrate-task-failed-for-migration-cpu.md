---
id: sched-20261129-002
date: '2026-11-29'
subject: 'sched: Reset cpumask if __migrate_task() failed for migration_cpu_stop()'
subsystem: sched
type: fix
status: under_review
severity: medium
thread_root_msgid: <20261120171658.Cf9qIU-Y@linutronix.de>
lore_url: https://lore.kernel.org/all/20261120171658.Cf9qIU-Y@linutronix.de/
authors:
- Sebastian Andrzej Siewior
maintainers_involved:
- Peter Zijlstra
current_version: v3
patch_series:
- version: v3
  msgid: <20261120171658.Cf9qIU-Y@linutronix.de>
  date: '2026-11-20'
  summary: 在 __migrate_task() 失败时用 do_set_cpus_allowed() 重置 mask 到当前 rq
  review_outcome: Karl 复测 syzbot 警告消失但发现 WARN_DOUBLE_CLOCK；11-26 Peter 给出 select_fallback_rq
    改写 diff；11-29 Karl 报告该 diff 递归锁死锁
upstream_commit: null
fixes_commit: null
merged_branch: null
merge_assessment:
  likelihood: low
  blocking_issues:
  - select_fallback_rq() 在持 rq->lock 时被调用，进入 set_cpus_allowed_force() 二次取锁导致递归死锁
  - push stopper 侧 is_cpu_allowed() 检查是否冗余未回应
  - 尚无新版本补丁
  next_action: 按 Karl 建议释放 rq->lock 后再调 select_fallback_rq()、重查后更新 clock，并回应 push
    stopper 问题后发 v4
contribution_opportunities:
- kind: testing
  description: 在 CPU hotplug + IRQ affinity 变更（含 sched_setaffinity 循环）下复测 drop/reacquire
    方案
- kind: review
  description: 核对释放 rq->lock 窗口与重查条件，分析 push stopper 的 is_cpu_allowed 检查必要性
- kind: discussion
  description: 推动作者/Peter 回应 Karl 的修正方案与 push stopper 问题
generated_at: '2026-11-29T23:59:00+08:00'
source_email_count: 1
related_articles:
- sched-20261121-002
tags:
- affinity
- preempt
- syzbot
title: 'sched: Reset cpumask if __migrate_task() failed for migration_cpu_stop()'
layout: article
---

## TL;DR

本文为增量更新，完整脉络见下。

- <a class="article-ref" href="/lkm/2026/11/21/sched-20261121-002-sched-reset-cpumask-if-migrate-task-failed-for-migration-cpu.html">sched-20261121-002</a>：Sebastian Andrzej Siewior 发 v3 修 syzbot 报的竞态：IRQ 亲和性变更与 CPU hotplug 并发时，`affine_move_task()` 里 `__migrate_task()` 因目标 CPU 下线而失败，任务停在当前 rq 但 `cpus_mask` 仍指向旧 mask，后续 `migrate_enable()` 因 `migration_pending` 为 NULL 触发出错。补丁在 `__migrate_task()` 失败时用 `do_set_cpus_allowed()` 把任务 mask 重置为当前所在 rq。Karl Mehltretter 复测确认 syzbot 警告消失，但又发现该路径二次更新 rq clock 触发 `WARN_DOUBLE_CLOCK`，说明 v3 仍需改进。
- <a class="article-ref" href="/lkm/2026/11/29/sched-20261129-002-sched-reset-cpumask-if-migrate-task-failed-for-migration-cpu.html">sched-20261129-002</a>（今天）：Karl Mehltretter 复测 Peter Zijlstra 在 tip/sched/core 上给出的改写 diff（迁移前用 `is_cpu_allowed()` 检查并改走 `select_fallback_rq()` + `move_queued_task()`），报告该 diff 会**死锁**：`select_fallback_rq()` 可进入 `set_cpus_allowed_force()` 再次获取 `rq->lock`，造成 `possible recursive locking detected`（arm64 KVM，RT 与非 RT 均可复现；IRQ/user affinity 变更与 CPU hotplug 竞速）；Karl 给出可行方向（`select_fallback_rq()` 前后释放/重取 `rq->lock` 并重查 `task_rq(p) == rq && task_on_rq_queued(p)`）并质疑两处 push stopper 是否仍需要 `is_cpu_allowed()` 检查。

## 背景与问题

（承接 <a class="article-ref" href="/lkm/2026/11/21/sched-20261121-002-sched-reset-cpumask-if-migrate-task-failed-for-migration-cpu.html">sched-20261121-002</a>）IRQ 亲和性被改后，IRQ core 置 `IRQTF_AFFINITY` 并唤醒中断线程去 `set_cpus_allowed_ptr()` 更新 mask。该 CPU 已被验证 online，但没保证它在 `affine_move_task()` 迁移期间保持 online——迁移走 stopper/`migration_cpu_stop()`，任务暂停时若 CPU 下线，`is_cpu_allowed()` 拒绝导致 `__migrate_task()` 返回当前 rq（与 `cpus_mask` 不匹配）。此后 `migrate_disable()`→`schedule()` 改 `cpus_ptr`，`migrate_enable()` 期望 `migration_pending` 非 NULL 却实际为 NULL。syzbot 报告触发；Karl 在 PREEMPT_RT + syzbot config 下复现：未打补丁每次 boot 都 WARN，有一次还命中 `kernel BUG at kernel/sched/core.c:3642!`（`select_fallback_rq()`）导致 panic。

本日新增问题来自 Peter Zijlstra 在 tip/sched/core 上的新写法（邮件引用 diff）：

```c
 		if (task_on_rq_queued(p)) {
+			int cpu = arg->dest_cpu;
+
 			update_rq_clock(rq);
-			rq = __migrate_task(rq, &rf, p, arg->dest_cpu);
+			if (!is_cpu_allowed(p, cpu))
+				cpu = select_fallback_rq(rq->cpu, p);
+
+			rq = move_queued_task(rq, &rf, p, cpu);
```

Karl Mehltretter 指出：`select_fallback_rq()` 可能走到 `set_cpus_allowed_force()`，该函数会再次获取同一个 `rq->lock`，于是 `migration_cpu_stop()` 持锁调用时形成递归锁死锁，与 `af13e5e437dc ("sched: Fix the do_set_cpus_allowed() locking fix")` 类似。给出的 lockdep 报告（arm64 KVM，RT 与非 RT 均复现）：

```
WARNING: possible recursive locking detected
migration/0/21 is trying to acquire lock:
ffff00003fd7e620 (&rq->__lock){-...}-{2:2}, at: ___task_rq_lock+0x68/0x140
but task is already holding lock:
ffff00003fd7e620 (&rq->__lock){-...}-{2:2}, at: migration_cpu_stop+0xac/0x370
 ___task_rq_lock+0x68/0x140
 set_cpus_allowed_force+0x54/0x100
 select_fallback_rq+0xf4/0x180
 migration_cpu_stop+0x35c/0x370
```

## 技术方案

（承接 <a class="article-ref" href="/lkm/2026/11/21/sched-20261121-002-sched-reset-cpumask-if-migrate-task-failed-for-migration-cpu.html">sched-20261121-002</a>）原 v3 做法：在 `__migrate_task()` 失败时用 `do_set_cpus_allowed()` 把任务 CPU mask 重置为它当前所在的 runqueue（而非仅改 `cpus_mask` 字段），这样还会走各调度类的 `set_cpus_allowed` 回调；同时删除原先关于 `__migrate_task()` 失败的注释。作者说明 IRQ 线程场景下 CPU 下线后本身还有一次更新，故无需 `cpus_read_lock()` 阻塞 hotplug。

本日讨论的新方案与修正：

- Peter Zijlstra 的改写 diff 不再用 `do_set_cpus_allowed()` 失败回退，而是在持 `rq->lock` 时直接用 `is_cpu_allowed(p, cpu)` 判断目标 CPU，不可迁移则 `cpu = select_fallback_rq(rq->cpu, p)`，再用 `move_queued_task()` 挪动任务（邮件另有 `struct rq *dest_rq = move_queued_task(...)` 形式的两处调用点）。
- Karl 复测证明该 diff 在 `select_fallback_rq()` 内部二次取 `rq->lock` 而在 `migration_cpu_stop()` 路径死锁；他提出的修正方向是：在调用 `select_fallback_rq()` 前 drop `rq->lock`，完成后重新检查 `task_rq(p) == rq && task_on_rq_queued(p)` 再更新 clock——「gets the test through on both RT and !RT」。
- Karl 同时提问：两处 push stopper 在取 `rq->lock` 之前已经调用过 `select_fallback_rq()`，是否仍需要 `is_cpu_allowed()` 检查（“Don't you still need the is_cpu_allowed() check here? Both push stoppers do select_fallback_rq() before taking rq->lock.”）。
- 本日缓存未见针对 Karl 反馈的修订补丁或维护者回复。

## 版本演进与当前进展

*current_version: v3（2026-11-20，`<20261120171658.Cf9qIU-Y@linutronix.de>`，单补丁）*。

- v3（2026-11-20）：Sebastian 的原补丁；Karl 复测 syzbot 警告消失但发现 `WARN_DOUBLE_CLOCK`（复测数据与讨论已在上文 TL;DR/背景列出）。
- 2026-11-26：Peter Zijlstra 在 tip/sched/core 上贴出改写 diff（邮件引用，消息 id `<20261126104049.GC49833@noisy.programming.kicks-ass.net>`）。
- 2026-11-29（今天）：Karl 报告该 diff 的 recursive locking 死锁与复现路径，并给出释放/重取 `rq->lock` 的修正方向及 push stopper 检查疑问；尚无新版本。

## Maintainer 意见与讨论焦点

- **Peter Zijlstra（sched 维护者）**：提出改用 `is_cpu_allowed()` + `select_fallback_rq()` + `move_queued_task()` 的diff（替代 `__migrate_task()` 失败后 `do_set_cpus_allowed()` 的 v3 方案）。本日缓存中未见他对 Karl 死锁报告的直接回复。
- **Karl Mehltretter（复测者）**：用 arm64 KVM 在 RT 与非 RT 下复现 IRQ/user affinity 变更 racing CPU hotplug 的 hang，命中 recursive locking；确认死锁来自 `select_fallback_rq()`→`set_cpus_allowed_force()` 再次取 `rq->lock`，并给出 drop/reacquire `rq->lock` + 重查 `task_rq(p) == rq && task_on_rq_queued(p)` 的可通过方案；另质疑 push stopper 的 `is_cpu_allowed()` 检查必要性。
- 无明确 NAK，但新 diff 被证明有硬缺陷；未决点是采用 Karl 的锁释放方案还是重新设计 `migration_cpu_stop()` 的迁移路径。

## 合入评估

*likelihood=low*。原 v3 方案有 `WARN_DOUBLE_CLOCK`，Peter 的新 diff 又引入递归取 `rq->lock` 的死锁（RT/!RT 均复现），当前无已确认正确的补丁版本；虽然 Karl 给出了可通过测试的修正方向，但尚无作者/维护者采纳并发出新版本。*blocking_issues*：① `select_fallback_rq()` 在持 `rq->lock` 时调用导致递归锁死锁；② push stopper 侧 `is_cpu_allowed()` 检查是否冗余未回应；③ 缺少新版本补丁与维护者确认。*next_action*：作者/维护者按 Karl 建议改为释放 `rq->lock` 后调用 `select_fallback_rq()`、重查后更新 clock，并回应该 push stopper 问题后发 v4。

## 效果评估

复测数据（均来自邮件）：Karl 在 arm64 KVM、RT 与非 RT 上使用 Peter 的 diff 跑 IRQ/user affinity 变更与 CPU hotplug 竞速，稳定触发 `WARNING: possible recursive locking detected`（调用栈见上）；按其「drop `rq->lock` around `select_fallback_rq()` + 重查 `task_rq(p) == rq && task_on_rq_queued(p)`」改法后测试在 RT 与 !RT 上均通过。属正确性修复，无性能数据。

## 我可以参与的点

- **testing**：在真实 CPU hotplug + IRQ affinity 变更（含 `sched_setaffinity()` 循环）场景复测 Karl 的 drop/reacquire 方案，确认无 recursive locking 与 `WARN_DOUBLE_CLOCK`。
- **review**：核对 `migration_cpu_stop()` 中释放 `rq->lock` 后任务可能被唤醒/迁移的窗口，以及 `task_rq(p) == rq && task_on_rq_queued(p)` 重查是否足够；分析 push stopper 路径 `is_cpu_allowed()` 是否确实冗余。
- **discussion**：在列表上推动作者/Peter 回应 Karl 的修正方案与 push stopper 问题。

## 参考链接

- v3 补丁: https://lore.kernel.org/all/20261120171658.Cf9qIU-Y@linutronix.de/
- Peter Zijlstra 改写 diff（被回复邮件）: https://lore.kernel.org/all/20261126104049.GC49833@noisy.programming.kicks-ass.net/
- Karl Mehltretter 死锁报告（今天）: https://lore.kernel.org/all/20261128172430.69629-1-kmehltretter@gmail.com/
- Karl 前次复测（WARN_DOUBLE_CLOCK）: https://lore.kernel.org/all/20261121132023.41237-1-kmehltretter@gmail.com/
