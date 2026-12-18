---
id: sched-20261202-009
date: '2026-12-02'
subject: 'sched: Reset cpumask if __migrate_task() failed for migration_cpu_stop()'
subsystem: sched
type: fix
status: under_review
severity: high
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
  review_outcome: Karl 发现 WARN_DOUBLE_CLOCK；Peter 改写 diff 被 Karl 证明递归锁死锁；今日 Peter
    拟改 __select_fallback_rq()
upstream_commit: null
fixes_commit: null
merged_branch: null
merge_assessment:
  likelihood: medium
  blocking_issues:
  - 尚无新版本补丁：__select_fallback_rq() 或在持锁上下文安全调用方案未实现
  - WARN_DOUBLE_CLOCK 未修
  - push stopper 侧 is_cpu_allowed() 是否冗余未回应
  - 缺 HP lock warning 合入策略未定
  next_action: Peter 或作者基于 __select_fallback_rq() 思路发 v4，并回应 Karl 测试与 push stopper
    问题
contribution_opportunities:
- kind: testing
  description: 在 hotplug + IRQ affinity/sched_setaffinity 循环下复测新方案（RT/!RT、arm64/x86）
- kind: review
  description: 分析持 pi_lock+rq lock 调 __select_fallback_rq() 的假设与 hotplug RCU 保证
- kind: discussion
  description: 推动澄清 push stopper is_cpu_allowed 检查与 warning 合入策略
generated_at: '2026-12-02T23:59:00+08:00'
source_email_count: 3
related_articles:
- sched-20261121-002
- sched-20261126-019
- sched-20261129-002
tags:
- affinity
- preempt
- syzbot
- hang
title: 'sched: Reset cpumask if __migrate_task() failed for migration_cpu_stop()'
layout: article
---

## TL;DR

本文为增量更新，完整脉络见下。

- <a class="article-ref" href="/lkm/2026/11/21/sched-20261121-002-sched-reset-cpumask-if-migrate-task-failed-for-migration-cpu.html">sched-20261121-002</a>：Sebastian Andrzej Siewior 发 v3 修 syzbot 报的竞态：IRQ 亲和性变更与 CPU hotplug 并发时，`affine_move_task()` 里 `__migrate_task()` 因目标 CPU 下线而失败，任务停在当前 rq 但 `cpus_mask` 仍指向旧 mask，后续 `migrate_enable()` 因 `migration_pending` 为 NULL 触发出错。补丁在 `__migrate_task()` 失败时用 `do_set_cpus_allowed()` 把任务 mask 重置为当前所在 rq。Karl Mehltretter 复测确认 syzbot 警告消失，但发现该路径二次更新 rq clock 触发 `WARN_DOUBLE_CLOCK`。
- <a class="article-ref" href="/lkm/2026/11/26/sched-20261126-019-sched-reset-cpumask-if-migrate-task-failed-for-migration-cpu.html">sched-20261126-019</a>：Peter Zijlstra 与 Sebastian 深入分析交错与 `__set_cpus_allowed_ptr_locked()` 行为之后，Peter 提出替代 diff：删掉 `__migrate_task()`，让 `migration_cpu_stop()`、`__balance_push_cpu_stop()`、`sched_non_preferred_cpu_push_stop()` 等统一走 `select_fallback_rq()`，并建议 `___migrate_enable()` 对静默失败 WARN。
- <a class="article-ref" href="/lkm/2026/11/29/sched-20261129-002-sched-reset-cpumask-if-migrate-task-failed-for-migration-cpu.html">sched-20261129-002</a>：Karl 复测 Peter 的改写 diff，报告在 `migration_cpu_stop()` 持 `rq->lock` 时调用 `select_fallback_rq()` 会进入 `set_cpus_allowed_force()` 二次取 `rq->lock`，触发 `possible recursive locking detected` 死锁（arm64 KVM，RT 与非 RT 均复现）；给出释放/重取 `rq->lock` + 重查 `task_rq(p) == rq && task_on_rq_queued(p)` 的可通过方案，并质疑两处 push stopper 是否仍需 `is_cpu_allowed()`。
- sched-20261202（今天）：**Sebastian 确认也注意到该死锁并贴出完整 lockdep 报告**（7.4.0-rc5+ PREEMPT_RT，`___task_rq_lock` ← `set_cpus_allowed_force` ← `select_fallback_rq` ← `migration_cpu_stop`），同时提到他加了「缺 HP lock」的 warning，第一个触发者是 `kthread_affine_node()`（并说明为何该处可忽略）；**Peter Zijlstra 回复**「Durr. Dropping rq lock here makes my head hurt. Perhaps I'll try and make `__select_fallback_rq()` or somesuch. I'll have a poke.」，并说明这些路径都持 `p->pi_lock`（因此 IRQ 与抢占已禁用、affinity mask 已锁、hotplug 因 `deactivate_cpu` 等会等 RCU grace period）。尚无新版本补丁。

## 背景与问题

（承接 <a class="article-ref" href="/lkm/2026/11/21/sched-20261121-002-sched-reset-cpumask-if-migrate-task-failed-for-migration-cpu.html">sched-20261121-002</a> / <a class="article-ref" href="/lkm/2026/11/26/sched-20261126-019-sched-reset-cpumask-if-migrate-task-failed-for-migration-cpu.html">sched-20261126-019</a> / <a class="article-ref" href="/lkm/2026/11/29/sched-20261129-002-sched-reset-cpumask-if-migrate-task-failed-for-migration-cpu.html">sched-20261129-002</a>）IRQ 亲和性被改后，IRQ core 置 `IRQTF_AFFINITY` 并唤醒中断线程去 `set_cpus_allowed_ptr()` 更新 mask。CPU 已验证 online，但没保证它在 `affine_move_task()` 迁移期间保持 online——迁移走 stopper/`migration_cpu_stop()`，任务暂停时若 CPU 下线，`is_cpu_allowed()` 拒绝导致 `__migrate_task()` 返回当前 rq（与 `cpus_mask` 不匹配）。此后 `migrate_disable()`→`schedule()` 改 `cpus_ptr`，`migrate_enable()` 期望 `migration_pending` 非 NULL 却为 NULL。

v3 方案在 `__migrate_task()` 失败时用 `do_set_cpus_allowed()` 重置 mask，但复测发现 `WARN_DOUBLE_CLOCK`。Peter 11-26 提出改用 `is_cpu_allowed()` + `select_fallback_rq()` + `move_queued_task()` 的 diff；11-29 Karl 证明 `select_fallback_rq()` 在持 `rq->lock` 时进入 `set_cpus_allowed_force()` 再次取同一 `rq->lock`，形成递归死锁：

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

本日 Sebastian 贴出其在 7.4.0-rc5+ PREEMPT_RT 上的同类报告（`migration_cpu_stop+0x72` 持锁，`select_fallback_rq+0x128` → `set_cpus_allowed_force+0x45` → `___task_rq_lock+0x4d`），确认 Karl 的发现；他同时提到自己加了一个「缺 HP lock」的 warning，首个遇到 warning 的是 `kthread_affine_node()`（并说明该处为何安全）。Peter 则认同「dropping rq lock here makes my head hurt」，准备尝试做一个 `__select_fallback_rq()` 之类的变体。

## 技术方案

（承接 <a class="article-ref" href="/lkm/2026/11/21/sched-20261121-002-sched-reset-cpumask-if-migrate-task-failed-for-migration-cpu.html">sched-20261121-002</a> / <a class="article-ref" href="/lkm/2026/11/26/sched-20261126-019-sched-reset-cpumask-if-migrate-task-failed-for-migration-cpu.html">sched-20261126-019</a> / <a class="article-ref" href="/lkm/2026/11/29/sched-20261129-002-sched-reset-cpumask-if-migrate-task-failed-for-migration-cpu.html">sched-20261129-002</a>）

- 原 v3：`__migrate_task()` 失败时 `do_set_cpus_allowed()` 把任务 CPU mask 重置为当前 rq（走各调度类 `set_cpus_allowed` 回调），删原注释；遗留 `WARN_DOUBLE_CLOCK`。
- Peter 11-26 改写 diff：持 `rq->lock` 时用 `is_cpu_allowed(p, cpu)` 判断目标 CPU，不可迁移则 `cpu = select_fallback_rq(rq->cpu, p)`，再用 `move_queued_task()` 挪任务。
- Karl 11-29 修正方向：在调用 `select_fallback_rq()` 前 drop `rq->lock`，完成后重查 `task_rq(p) == rq && task_on_rq_queued(p)` 再更新 clock；他在 arm64 KVM、RT 与 !RT 上验证该改法可通过。并质疑两处 push stopper 在取 `rq->lock` 前已调用过 `select_fallback_rq()`，是否仍需 `is_cpu_allowed()` 检查。
- 本日 Peter 的方向：不想在持锁路径 drop `rq->lock`（「makes my head hurt」），考虑新增 `__select_fallback_rq()` 之类的接口（区分已持锁/未持锁调用者），并明确这些调用者都持 `p->pi_lock`、IRQ 与抢占已禁用、affinity mask 已锁，hotplug 侧因 `deactivate_cpu` 会等 RCU grace period，因此可在该上下文中安全处理；具体 patch 尚未产出。Sebastian 的「缺 HP lock」warning 与 `kthread_affine_node()` 第一例也尚无正式补丁。

## 版本演进与当前进展

*current_version: v3（2026-11-20，`<20261120171658.Cf9qIU-Y@linutronix.de>`，单补丁）*。

- v3（2026-11-20）：Sebastian 原补丁；Karl 复测发现 `WARN_DOUBLE_CLOCK`（<a class="article-ref" href="/lkm/2026/11/21/sched-20261121-002-sched-reset-cpumask-if-migrate-task-failed-for-migration-cpu.html">sched-20261121-002</a>）。
- 2026-11-26：Peter 在 tip/sched/core 贴出 `select_fallback_rq()` 改写 diff；与 Sebastian 讨论交错（<a class="article-ref" href="/lkm/2026/11/26/sched-20261126-019-sched-reset-cpumask-if-migrate-task-failed-for-migration-cpu.html">sched-20261126-019</a>）。
- 2026-11-29：Karl 证明该 diff 递归锁死锁并给修正方案（<a class="article-ref" href="/lkm/2026/11/29/sched-20261129-002-sched-reset-cpumask-if-migrate-task-failed-for-migration-cpu.html">sched-20261129-002</a>）。
- 2026-12-02（今天）：Sebastian 贴出完整 lockdep 报告确认；Peter 承认问题并称将尝试 `__select_fallback_rq()`、会「have a poke」；无新版本发出。

## Maintainer 意见与讨论焦点

- **Peter Zijlstra（sched 维护者）**：承认 deadlock 真实（「Durr. Dropping rq lock here makes my head hurt. Perhaps I'll try and make `__select_fallback_rq()` or somesuch. I'll have a poke.」）；给出关键约束：所有相关调用者都持 `p->pi_lock`，故 IRQ/抢占已禁用、mask 已锁，hotplug 会等 RCU grace period（因 `deactivate_cpu` 等）；倾向于新增内部 helper 而不是在持锁路径释放 `rq->lock`。本日对 Karl 的 push stopper 疑问未直接回复。
- **Sebastian Andrzej Siewior（作者）**：确认也发现 `select_fallback_rq()` 递归取锁（「Ach you noticed this, too. Was a bit late…」）并贴 RT 7.4.0-rc5+ 报告；提到新增缺 HP lock 的 warning，首例为 `kthread_affine_node()`（说明该处安全）；此前曾表示「Use the HP-lock if it is needed.」。
- **Karl Mehltretter（复测者）**：用 arm64 KVM 在 RT/!RT 稳定复现 recursive locking，给出 drop/reacquire 修正方案与 push stopper `is_cpu_allowed()` 必要性疑问；本日无新回复（其方案被 Peter 认为需要 drop lock，倾向另设计）。
- 无明确 NAK；未决点是采用「持锁的 `__select_fallback_rq()` 变体」还是「drop/reacquire `rq->lock`」，以及 push stopper 检查、`WARN_DOUBLE_CLOCK` 与缺 HP lock warning 的处置。

## 合入评估

*likelihood=medium*。维护者已确认问题并主动接手设计内部接口（`__select_fallback_rq()`），方向上比原 v3 与 Peter 的改写 diff 更可控；但目前仍无修正后的补丁版本，且 `WARN_DOUBLE_CLOCK`、push stopper 检查与 warning 策略未收敛。*blocking_issues*：① 尚无新版本补丁，`__select_fallback_rq()` 或在持锁上下文安全调用 `select_fallback_rq()` 的具体方案未实现；② `WARN_DOUBLE_CLOCK` 未修；③ push stopper 侧 `is_cpu_allowed()` 是否冗余未回应；④ 缺 HP lock warning 的合入策略未定。*next_action*：Peter 或作者基于 `__select_fallback_rq()` 思路发 v4，并回应 Karl 的测试与 push stopper 问题。

## 效果评估

复测数据（均来自邮件）：Karl 在 arm64 KVM、RT 与非 RT 上跑 IRQ/user affinity 变更与 CPU hotplug 竞速，用 Peter 的 diff 稳定触发 `WARNING: possible recursive locking detected`（调用栈见上）；按其 drop `rq->lock` + 重查方案在 RT 与 !RT 上均通过。Sebastian 在 7.4.0-rc5+ PREEMPT_RT 上贴出相同 recursive locking 报告（`migration/0`，`set_cpus_allowed_force` ← `select_fallback_rq` ← `migration_cpu_stop`）。属正确性修复，无性能数据。

## 我可以参与的点

- **testing**：在真实 CPU hotplug + IRQ affinity / `sched_setaffinity()` 循环下复测 Peter 的新 `__select_fallback_rq()` 方案（RT 与 !RT、arm64/x86），确认既无 recursive locking 也无 `WARN_DOUBLE_CLOCK`。
- **review**：分析在 `p->pi_lock` 保护下持 `rq->lock` 调用 `__select_fallback_rq()` 是否满足其内部对 `set_cpus_allowed_force()`/rq lock 的全部假设，以及 hotplug 等 RCU grace period 能否覆盖所有调用者（含 push stopper）。
- **discussion**：推动明确两处 push stopper 是否仍需 `is_cpu_allowed()` 检查，以及缺 HP lock warning 是否随本系列合入。

## 参考链接

- v3 补丁: https://lore.kernel.org/all/20261120171658.Cf9qIU-Y@linutronix.de/
- Peter Zijlstra 改写 diff（被回复消息）: https://lore.kernel.org/all/20261126104049.GC49833@noisy.programming.kicks-ass.net/
- Karl 死锁报告（前日）: https://lore.kernel.org/all/20261128172430.69629-1-kmehltretter@gmail.com/
- Sebastian 今日确认与 lockdep 报告: https://lore.kernel.org/all/20261202141255.mZhPlX_h@linutronix.de/
- Sebastian 补充回复: https://lore.kernel.org/all/20261202142631.s-mB0_rg@linutronix.de/
- Peter Zijlstra 今日回复: https://lore.kernel.org/all/20261202144240.GG2668564@noisy.programming.kicks-ass.net/
