---
id: sched-20261207-014
date: '2026-12-07'
subject: 'sched: Reset cpumask if __migrate_task() failed for migration_cpu_stop()'
subsystem: sched
type: fix
status: superseded
severity: high
thread_root_msgid: <20261120171658.Cf9qIU-Y@linutronix.de>
lore_url: https://lore.kernel.org/all/20261120171658.Cf9qIU-Y@linutronix.de/
authors:
- Sebastian Andrzej Siewior
- Peter Zijlstra
- Zhen Wang
maintainers_involved:
- Peter Zijlstra
current_version: v3
patch_series:
- version: v3
  msgid: <20261120171658.Cf9qIU-Y@linutronix.de>
  date: '2026-11-20'
  summary: 在 __migrate_task() 失败时用 do_set_cpus_allowed() 重置 mask 到当前 rq；后续由 Peter
    的 __select_fallback_rq() 提交系列取代（已合入 tip/sched/urgent）
  review_outcome: Karl 发现 WARN_DOUBLE_CLOCK 与递归锁、12-05 又指出锁后选择的 fallback WARN/WARN_DOUBLE_CLOCK；Peter
    另起 __select_fallback_rq() 系列并合入 tip/sched/urgent；12-07 Zhen Wang 宣布 drop 其 RFC
    补丁
upstream_commit: 6b4390894767a016dc9187b83de280e9b7021630
fixes_commit: af449901b84c
merged_branch: tip/sched/urgent
merge_assessment:
  likelihood: rejected
  blocking_issues: []
  next_action: 关闭本线程；原补丁与 RFC 均已 drop，问题由已合入的 Peter Zijlstra 提交系列解决，剩余仅关注 TLA+ 场景回归与
    ___migrate_enable() 路径
contribution_opportunities:
- kind: testing
  description: 在 hotplug + IRQ affinity/sched_setaffinity 循环下复测 6b4390894767/c1fd8d50，覆盖
    RT/!RT、x86/arm64 与 offline-only mask 路径
- kind: review
  description: 核对 __select_fallback_rq 在两处 push stopper 中移入 rq_lock 后的锁假设及 kthread.c
    锁契约
- kind: testing
  description: 按 dm-verity rescue worker 与 BPF trace_sched_switch migrate_enable 场景构造测试验证无
    stale cpus_ptr/递归锁
generated_at: '2026-12-07T23:59:00+08:00'
source_email_count: 1
related_articles:
- sched-20261121-002
- sched-20261126-019
- sched-20261129-002
- sched-20261202-009
- sched-20261203-003
- sched-20261204-002
- sched-20261205-007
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

- <a class="article-ref" href="/lkm/2026/11/21/sched-20261121-002-sched-reset-cpumask-if-migrate-task-failed-for-migration-cpu.html">sched-20261121-002</a>：Sebastian Andrzej Siewior 发 v3 修 syzbot 报的竞态：IRQ 亲和性变更与 CPU hotplug 并发时，`affine_move_task()` 里 `__migrate_task()` 因目标 CPU 下线而失败，任务停在当前 rq 但 `cpus_mask` 仍指向旧 mask，后续 `migrate_enable()` 因 `migration_pending` 为 NULL 触发出错。补丁在 `__migrate_task()` 失败时用 `do_set_cpus_allowed()` 把任务 mask 重置为当前所在 rq。Karl Mehltretter 复测确认 syzbot 警告消失，但又发现该路径二次更新 rq clock 触发 `WARN_DOUBLE_CLOCK`。
- <a class="article-ref" href="/lkm/2026/11/26/sched-20261126-019-sched-reset-cpumask-if-migrate-task-failed-for-migration-cpu.html">sched-20261126-019</a>：Peter Zijlstra 与 Sebastian 深入分析交错与 `__set_cpus_allowed_ptr_locked()` 行为之后，Peter 提出替代 diff：删掉 `__migrate_task()`，让 `migration_cpu_stop()`、`__balance_push_cpu_stop()`、`sched_non_preferred_cpu_push_stop()` 等统一走 `select_fallback_rq()`，并建议 `___migrate_enable()` 对静默失败 WARN。
- <a class="article-ref" href="/lkm/2026/11/29/sched-20261129-002-sched-reset-cpumask-if-migrate-task-failed-for-migration-cpu.html">sched-20261129-002</a>：Karl 复测 Peter 的改写 diff，报告在 `migration_cpu_stop()` 持 `rq->lock` 时调用 `select_fallback_rq()` 会进入 `set_cpus_allowed_force()` 二次取 `rq->lock`，触发 `possible recursive locking detected` 死锁（arm64 KVM，RT 与非 RT 均复现）；给出释放/重取 `rq->lock` + 重查 `task_rq(p) == rq && task_on_rq_queued(p)` 的可通过方案，并质疑两处 push stopper 是否仍需 `is_cpu_allowed()`。
- <a class="article-ref" href="/lkm/2026/12/02/sched-20261202-009-sched-reset-cpumask-if-migrate-task-failed-for-migration-cpu.html">sched-20261202-009</a>：Sebastian 贴出完整 lockdep 报告确认死锁（7.4.0-rc5+ PREEMPT_RT）；**Peter Zijlstra 回复**「Dropping rq lock here makes my head hurt. Perhaps I'll try and make `__select_fallback_rq()` or somesuch. I'll have a poke.」，并说明相关路径都持 `p->pi_lock`（IRQ 与抢占已禁用、mask 已锁、hotplug 等 RCU grace period）。
- <a class="article-ref" href="/lkm/2026/12/03/sched-20261203-003-sched-reset-cpumask-if-migrate-task-failed-for-migration-cpu.html">sched-20261203-003</a>：Zhen Wang 报告离线-only mask 场景并贴出 2 行 RFC 补丁（`sched/core: Fix cpus_ptr leak leading to spinlock recursion on CPU hotplug`，`SCA_MIGRATE_ENABLE` 找不到目标 CPU 时恢复 `p->cpus_ptr = ctx->new_mask`）；**Peter 贴出最终改写 diff**（删除 `__migrate_task()`，新增不加锁的 `__select_fallback_rq()`/`__set_cpus_allowed_force()`，`migration_cpu_stop()` 改走 `__select_fallback_rq()` + `move_queued_task()`），Sebastian 实测「It seems to work, I don't see any fallout」，Peter 将 diff 放入 `peterz/queue.git sched/urgent`。
- <a class="article-ref" href="/lkm/2026/12/04/sched-20261204-002-sched-reset-cpumask-if-migrate-task-failed-for-migration-cpu.html">sched-20261204-002</a>：**问题已由 Peter Zijlstra 的系列合入 `tip/sched/urgent`**（5 提交：`__set_cpus_allowed_force()` `e4ab146fb64a`、`__select_fallback_rq()` `2ed334c78bec`、`Absorb pi->lock into set_cpus_allowed_force()` `47578f68a641`、`Fix race between set_cpus_allowed_ptr() and CPU hot-plug` 最终修订版 `6b4390894767`）；Peter 把 `__select_fallback_rq()` 补到两处 push stopper 并采纳 Sebastian 注释折叠；Karl 用 TLA+ 模型找到新交错并在 QEMU 上 5/5 复现 "Dying CPU not properly vacated!"，验证「`rq_lock()` 下调用 `__select_fallback_rq()`」3/3 修复。
- <a class="article-ref" href="/lkm/2026/12/05/sched-20261205-007-sched-reset-cpumask-if-migrate-task-failed-for-migration-cpu.html">sched-20261205-007</a>：**Karl Mehltretter 分享 TLA+ 锁模型仓库与 QEMU 结果**——证明在 `rq_lock` 后、现有检查内调用 `__select_fallback_rq()` 时，`do_set_cpus_allowed()` 可能对仍挂在别的 rq 上的任务操作（持 A 的 rq lock 改挂在 B 上的任务触发 WARN），且 fallback 后 `update_rq_clock()` 会触发 `WARN_DOUBLE_CLOCK`；给出在 `rq_clock_start_loop_update()`/`rq_clock_stop_loop_update()` 之间调 `__select_fallback_rq()` 的 diff（同步用于 `__balance_push_cpu_stop()` 与 `sched_non_preferred_cpu_push_stop()`），称通过模型与两个 QEMU 测试。
- sched-20261207（今天）：**Zhen Wang 确认自己的 RFC 补丁不完整并宣布 drop**——「Agreed. My patch was incomplete; your and Peter's code is better. I will drop the patch.」他贴出完整观察到的调用栈/时序：dm-verity `kverityd` workqueue 的 rescue worker 在 CPU-A 上，`set_cpus_allowed_ptr(B)` 安装 mask 后遭遇 CPU-B hotplug unplug、返回时 mask 已被砍坏；随后 `migrate_disable()`/`schedule()`/`migrate_enable()` 首次恢复 `cpus_ptr` 失败，此后每次 `migrate_enable()` 都因 stale `cpus_ptr` 重入 `__set_cpus_allowed_ptr()` → `task_rq_lock()`；在 `__schedule()` 持 rq lock 调 `trace_sched_switch()` → `bpf_prog_run_array` 里的 `migrate_disable()/migrate_enable()` 包装器时对已持有的 rq lock 二次取锁（死锁）。他并回答 Sebastian：未看到 `select_fallback_rq()` 修正 mask 的 printk；任务（kernel worker）始终留在 CPU-A 的 rq 上——若被抢占仍排队由调度器再选（无 wakeup/`select_task_rq()`），若阻塞后被唤醒则由 `select_task_rq()` 从 `p->cpus_ptr` 选 pinned CPU（migration_disabled 跳过 sched_class pick）且 `is_cpu_allowed()` 通过，故不触发 `select_fallback_rq()`，也从未排到 dying CPU rq 上，`__balance_push_cpu_stop()` 未运行。

## 背景与问题

（承接 <a class="article-ref" href="/lkm/2026/11/21/sched-20261121-002-sched-reset-cpumask-if-migrate-task-failed-for-migration-cpu.html">sched-20261121-002</a> / <a class="article-ref" href="/lkm/2026/11/26/sched-20261126-019-sched-reset-cpumask-if-migrate-task-failed-for-migration-cpu.html">sched-20261126-019</a> / <a class="article-ref" href="/lkm/2026/11/29/sched-20261129-002-sched-reset-cpumask-if-migrate-task-failed-for-migration-cpu.html">sched-20261129-002</a> / <a class="article-ref" href="/lkm/2026/12/02/sched-20261202-009-sched-reset-cpumask-if-migrate-task-failed-for-migration-cpu.html">sched-20261202-009</a> / <a class="article-ref" href="/lkm/2026/12/03/sched-20261203-003-sched-reset-cpumask-if-migrate-task-failed-for-migration-cpu.html">sched-20261203-003</a> / <a class="article-ref" href="/lkm/2026/12/04/sched-20261204-002-sched-reset-cpumask-if-migrate-task-failed-for-migration-cpu.html">sched-20261204-002</a>）IRQ 亲和性被改后，IRQ core 置 `IRQTF_AFFINITY` 并唤醒中断线程去 `set_cpus_allowed_ptr()` 更新 mask。CPU 已验证 online，但没保证它在 `affine_move_task()` 迁移期间保持 online——迁移走 stopper/`migration_cpu_stop()`，任务暂停时若 CPU 下线，`is_cpu_allowed()` 拒绝导致 `__migrate_task()` 返回当前 rq（与 `cpus_mask` 不匹配）。此后 `migrate_disable()`→`schedule()` 改 `cpus_ptr`，`migrate_enable()` 期望 `migration_pending` 非 NULL 却为 NULL，触发 syzbot 报的 `WARN_ON_ONCE(!pending)`。根因来源：`Fixes: af449901b84c ("sched: Add migrate_disable()")`。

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

12-05 Karl 又指出两个新问题（<a class="article-ref" href="/lkm/2026/12/05/sched-20261205-007-sched-reset-cpumask-if-migrate-task-failed-for-migration-cpu.html">sched-20261205-007</a>）：① 当 `p` 的 mask 中没有允许的 CPU 时，`__select_fallback_rq()` 会走 cpuset fallback（`cpuset_cpus_allowed_fallback()` → `__set_cpus_allowed_force()` → `do_set_cpus_allowed()`），而后者需要 `task_rq(p)` 已锁；在 `task_rq()` 检查之前任务可能已离开本 rq（示例：CPU-A 的 stopper 持 A 的 rq lock 调 `__select_fallback_rq()`，任务已被 `set_cpus_allowed_ptr(p, B)` 移到 CPU-B，`do_set_cpus_allowed()` 对挂在 B 上的任务操作触发 WARN）；② 若 `p` 仍在 rq 上，fallback 会更新 rq clock，其后的 `update_rq_clock()` 触发 `WARN_DOUBLE_CLOCK`。Karl 给出用 `rq_clock_start_loop_update()`/`rq_clock_stop_loop_update()` 包住 `__select_fallback_rq()` 的两处 stopper diff（`kernel/sched/core.c` 11 insertions / 12 deletions），称 TLA+ 模型（仓库 `github.com/kmehltretter82/linux-locking-formal`）与两个 QEMU 测试通过。

12-02 Sebastian 在 7.4.0-rc5+ PREEMPT_RT 上贴出同类报告确认；12-03 Zhen Wang 进一步验证：即使目标 CPU 始终 offline、任务 mask 中完全没有 online CPU，migration_disabled() 的 mitigation（切到 `cpu_online_mask` 找目标）也不能避免 `__set_cpus_allowed_ptr_locked()` 走 `-EINVAL` 退出，stale `cpus_ptr` 会让 `migrate_enable()` 每次重入 `__set_cpus_allowed_ptr()` 并再次 `task_rq_lock()`，在 `__schedule()` 已持 rq lock 的上下文（如 `trace_sched_switch` 上的 BPF 程序）调用 `migrate_enable()` 会形成递归死锁。本日 Zhen 给出了该场景的完整调用栈与触发前提，并据此撤回自己的 2 行补丁。

## 技术方案

（承接此前版本，本日无新代码）

- 原 v3：`__migrate_task()` 失败时 `do_set_cpus_allowed()` 把任务 mask 重置为当前 rq（走各调度类 `set_cpus_allowed` 回调）；遗留 `WARN_DOUBLE_CLOCK`。
- Peter 11-26 改写 diff：持 `rq->lock` 时用 `is_cpu_allowed(p, cpu)` 判断目标 CPU，不可迁移则 `cpu = select_fallback_rq(rq->cpu, p)`，再用 `move_queued_task()` 挪任务；被 Karl 证明持锁路径递归取锁。
- Karl 11-29 修正方向：调用 `select_fallback_rq()` 前 drop `rq->lock`，完成后重查 `task_rq(p) == rq && task_on_rq_queued(p)` 再更新 clock；在 arm64 KVM、RT 与 !RT 上通过。
- Peter 最终方案（已合入 `tip/sched/urgent`）：保留 `rq->lock` 不释放，新增不加锁的 `__select_fallback_rq()` 与 `__set_cpus_allowed_force()`（要求调用者已持 `p->pi_lock` 与 `rq->lock`，`do_set_cpus_allowed()` 加 lockdep 断言），`select_fallback_rq()` 变为 `guard(__task_rq_lock)(p); return __select_fallback_rq(cpu, p);`；`migration_cpu_stop()` 在 `!is_cpu_allowed(p, cpu)` 时 `cpu = __select_fallback_rq(rq->cpu, p)`，随后 `update_rq_clock(rq)` 并 `move_queued_task()`，删除 `__migrate_task()`；`__balance_push_cpu_stop()` 与 `sched_non_preferred_cpu_push_stop()` 同样在 `rq_lock()` 之后调用 `__select_fallback_rq()`；`set_cpus_allowed_force()` 改为 `guard(task_rq_lock)(p)` 并吸收调用方 `p->pi_lock`（`kernel/kthread.c` 两处 scoped_guard 移除）。
- Karl 12-05 的 stopper 侧修正（<a class="article-ref" href="/lkm/2026/12/05/sched-20261205-007-sched-reset-cpumask-if-migrate-task-failed-for-migration-cpu.html">sched-20261205-007</a>）：`__balance_push_cpu_stop()` 删除锁前 `cpu = select_fallback_rq(rq->cpu, p);`，在 `if (task_rq(p) == rq && task_on_rq_queued(p))` 内改为 `rq_clock_start_loop_update(rq); cpu = __select_fallback_rq(rq->cpu, p); rq_clock_stop_loop_update(rq); rq = move_queued_task(rq, &rf, p, cpu);`；`sched_non_preferred_cpu_push_stop()` 同样删除锁前 `select_fallback_rq()`，在 `task_rq(p) == rq && task_on_rq_queued(p) && !is_migration_disabled(p)` 分支内以 clock loop-update 包住 `__select_fallback_rq()` 后再 `move_queued_task()`。TLA+ 配置 `Cfg9_NpcPush_SelectAfterRqLock_UnlockedRqEdit.cfg`（只把选择移到 rq lock 后）仍失败，`Cfg13_NpcPush_SelectInChecksSkipClockSafe.cfg` 通过模型与两个 QEMU 测试；`Cfg11`/`Cfg14` 为 `__balance_push_cpu_stop()` 的对应模型。旧 v3 未重发；该 diff 与已合入 tip 的版本关系未在邮件中明确说明。
- Zhen Wang 的 RFC 2 行补丁（本日已由作者 drop）：在 `__set_cpus_allowed_ptr_locked()` 的 `SCA_MIGRATE_ENABLE` 失败路径恢复 `p->cpus_ptr = ctx->new_mask`：

```c
 		dest_cpu = cpumask_any_and_distribute(cpu_valid_mask, ctx->new_mask);
 		if (dest_cpu >= nr_cpu_ids) {
+			if (ctx->flags & SCA_MIGRATE_ENABLE)
+				p->cpus_ptr = ctx->new_mask;
 			ret = -EINVAL;
 			goto out;
 		}
```

作者今天明确该补丁不完整（只避免 `migrate_enable()` 上的问题，stale mask 仍未修正、任务运行 CPU 与 mask 仍不匹配），接受 Sebastian 的判断并撤回。

## 版本演进与当前进展

*current_version: v3（2026-11-20，`<20261120171658.Cf9qIU-Y@linutronix.de>`，单补丁；后续实际合入的是 Peter Zijlstra 在其基础上重写的 `sched/core` 提交系列）*。

- v3（2026-11-20）：Sebastian 原补丁；Karl 复测发现 `WARN_DOUBLE_CLOCK`（<a class="article-ref" href="/lkm/2026/11/21/sched-20261121-002-sched-reset-cpumask-if-migrate-task-failed-for-migration-cpu.html">sched-20261121-002</a>）。
- 2026-11-26：Peter 在 tip/sched/core 贴出 `select_fallback_rq()` 改写 diff（<a class="article-ref" href="/lkm/2026/11/26/sched-20261126-019-sched-reset-cpumask-if-migrate-task-failed-for-migration-cpu.html">sched-20261126-019</a>）。
- 2026-11-29：Karl 证明该 diff 递归锁死锁并给修正方案（<a class="article-ref" href="/lkm/2026/11/29/sched-20261129-002-sched-reset-cpumask-if-migrate-task-failed-for-migration-cpu.html">sched-20261129-002</a>）。
- 2026-12-02：Sebastian 贴出 lockdep 报告确认；Peter 称将尝试 `__select_fallback_rq()`（<a class="article-ref" href="/lkm/2026/12/02/sched-20261202-009-sched-reset-cpumask-if-migrate-task-failed-for-migration-cpu.html">sched-20261202-009</a>）。
- 2026-12-03：Zhen Wang 报告 offline-only mask 并给 2 行 RFC 补丁；Peter 给出最终改写 diff；Sebastian 实测无 fallout；Peter 放入 `peterz/queue.git sched/urgent`（<a class="article-ref" href="/lkm/2026/12/03/sched-20261203-003-sched-reset-cpumask-if-migrate-task-failed-for-migration-cpu.html">sched-20261203-003</a>）。
- 2026-12-04：Peter 的提交系列合入 `tip/sched/urgent`（最终 `6b4390894767`）；Peter 覆盖两处 push stopper；Karl 的 TLA+ 交错 5/5 复现并由 `__select_fallback_rq()` 于 `rq_lock()` 下 3/3 修复（<a class="article-ref" href="/lkm/2026/12/04/sched-20261204-002-sched-reset-cpumask-if-migrate-task-failed-for-migration-cpu.html">sched-20261204-002</a>）。
- 2026-12-05：Karl 指出锁后选择仍不完整（cpuset fallback 可能对已离 rq 的任务 `do_set_cpus_allowed()` WARN；fallback 更新 clock 后 `update_rq_clock()` 触发 `WARN_DOUBLE_CLOCK`），给出 clock loop-update 包住 `__select_fallback_rq()` 的两处 stopper diff 并通过 TLA+ 模型与两个 QEMU 测试；同日另有 tip-bot 通知 Peter 的 `sched/core: Fix race between set_cpus_allowed_ptr() and CPU hot-plug` 已合入 tip/sched/urgent（<a class="article-ref" href="/lkm/2026/12/05/sched-20261205-007-sched-reset-cpumask-if-migrate-task-failed-for-migration-cpu.html">sched-20261205-007</a>）。
- **2026-12-07（今天）**：Zhen Wang 回复 Sebastian 的 12-03 评审（msgid `<20261203120548.B3Sd2Vns@linutronix.de>`），确认 **drop 自己的 RFC 补丁**；给出 dm-verity rescue worker 的完整时序与 BPF `trace_sched_switch` `migrate_enable()` 死锁栈，并回答未看到 `select_fallback_rq()` 的 printk、解释任务为何始终留在 CPU-A rq 且不触发 fallback/balance push stopper。原系列补丁与 RFC 均未合入，但问题已由 Peter 的合入系列解决（且见本日 `[GIT PULL] scheduler fixes`，pull 顶部 `c1fd8d50` 即该修复）。

## Maintainer 意见与讨论焦点

- **Peter Zijlstra（sched 维护者）**：11-26 给出 `select_fallback_rq()` 改写、12-02 承认 deadlock 后提出 `__select_fallback_rq()` 方向；12-03 给出最终 diff 并在 12-04 合入 `tip/sched/urgent`、覆盖两处 push stopper；对 Karl 的 TLA+ 模型表示兴趣并建议提交到 `brauner/linux-formal`。无 NAK。
- **Sebastian Andrzej Siewior（v3 作者）**：实测 Peter 新 diff「It seems to work, I don't see any fallout」；12-03 对 Zhen Wang 的 RFC 反馈：`migrate_enable()` 重试只是「避免问题而非修对」，mask 仍不对应任务运行 CPU，并追问是否见过 `select_fallback_rq()` 修正 mask 的 printk；本日 Zhen 回答未见该 printk。
- **Karl Mehltretter（复测者）**：发现递归死锁、给出 drop/reacquire 方案，并用 TLA+ 找到 4 CPU、softirq balance pass 与 active balance 交错的新场景，在 QEMU 上 5/5 复现 "Dying CPU not properly vacated!"，验证 `__select_fallback_rq()` 置于 `rq_lock()` 下 3/3 通过；此前指出是 `22bdf9cf90ec` 删掉 `__migrate_task()` recheck 才暴露该路径。12-05 又以 TLA+ 模型与 QEMU 指出锁后选择的 cpuset fallback WARN 与 `WARN_DOUBLE_CLOCK`，并给出 clock loop-update 修正 diff。
- **Zhen Wang（测试者/RFC 提案作者）**：本日同意自己的补丁不完整并 drop，贴出 dm-verity `kverityd` rescue worker 调用栈（`set_cpus_allowed_ptr(B)` → hotplug unplug → `migrate_enable()` 不恢复 `cpus_ptr` → `__schedule()` 持 rq lock 下 BPF `trace_sched_switch` 程序 `migrate_enable()` 重入 `task_rq_lock()`），并解释任务始终留在 CPU-A rq、不会触发 `select_fallback_rq()` 或 `__balance_push_cpu_stop()`。
- 本日无未决分歧：原补丁/RFC 均 withdrawn，问题由已合入的 Peter 系列解决。

## 合入评估

*likelihood=rejected*（本线程的 v3 原补丁与 Zhen Wang RFC 补丁均已 withdrawn/未合入；但问题本身已解决）。Peter Zijlstra 的替代提交系列已于 2026-12-04 合入 `tip/sched/urgent`（最终修订版 `6b4390894767a016dc9187b83de280e9b7021630`，`Fixes: af449901b84c`），并在本日 `[GIT PULL] scheduler fixes`（顶部 `c1fd8d50`）中进入主线 pull；`merged_branch=tip/sched/urgent`。*blocking_issues*：无（本线程无需再推进；原系列补丁被替代）。*next_action*：关闭本线程；如需继续，仅关注 Karl 的 TLA+ 场景在合入版上的回归与 `___migrate_enable()` 路径是否另有触发条件。

## 效果评估

- **Zhen Wang 本日给出的观察**：dm-verity `kverityd` workqueue 的 rescue worker 在 CPU-A 上，`set_cpus_allowed_ptr(B)` 安装 mask 后 CPU-B 下线导致 mask 被砍坏；首次 `migrate_enable()` 未恢复 `cpus_ptr`，此后每次 `migrate_enable()` 都重入 `__set_cpus_allowed_ptr()` → `task_rq_lock()`；在 `__schedule()` 持 rq lock 的 `trace_sched_switch` BPF 程序内 `migrate_enable()` 对同一 rq lock 二次取锁死锁。**未看到 `select_fallback_rq()` 修正 mask 的 printk**。属代码路径分析，未给复现次数/性能数据。
- **此前复测数据（沿用）**：Karl 用 Peter 11-26 diff 在 arm64 KVM、RT/!RT 稳定触发 `WARNING: possible recursive locking detected`；TLA+ 新交错在 QEMU 5/5 命中 "Dying CPU not properly vacated!"，加「`rq_lock()` 后调用 `__select_fallback_rq()`」3/3 通过；Sebastian 实测 Peter 新 diff 无 fallout。

## 我可以参与的点

- **testing**：在真实 CPU hotplug + IRQ affinity / `sched_setaffinity()` 循环下复测合入的 `6b4390894767`（及本日 pull 顶部 `c1fd8d50`），覆盖 RT/!RT、x86/arm64 与目标 CPU 始终 offline（`cpus_mask` 无 online CPU）的 `migrate_enable()` 路径，确认无 recursive locking、无 `WARN_DOUBLE_CLOCK`、无 `WARN_ON_ONCE`。
- **review**：核对 Peter 最终提交中 `__select_fallback_rq()` 在 `__balance_push_cpu_stop()`/`sched_non_preferred_cpu_push_stop()` 移入 `rq_lock()` 后是否满足 `do_set_cpus_allowed()` 的锁假设（此时 `task_rq(p)` 可能与 `rq` 不同），以及 `Absorb pi->lock` 后 `kthread.c` 调用者的锁契约。
- **testing**：按 Zhen Wang 的 dm-verity/rescue worker 场景与 BPF `trace_sched_switch` 中 `migrate_enable()` 的调用构建独立测试，验证合入版下不再出现 stale `cpus_ptr` 与自旋锁递归。

## 参考链接

- Zhen Wang 今日回复（drop 补丁与调用栈）: https://lore.kernel.org/all/20261207114335.724522-1-zhen.wang1@unisoc.com/
- 被回复的 Sebastian 12-03 消息: https://lore.kernel.org/all/20261203120548.B3Sd2Vns@linutronix.de/
- v3 补丁: https://lore.kernel.org/all/20261120171658.Cf9qIU-Y@linutronix.de/
- Zhen Wang 12-03 RFC 补丁: https://lore.kernel.org/all/20261203112514.686980-1-zhen.wang1@unisoc.com/
- Peter Zijlstra 12-03 改写 diff: https://lore.kernel.org/all/20261203130519.GC677025@noisy.programming.kicks-ass.net/
- stable backport: 未获取到
