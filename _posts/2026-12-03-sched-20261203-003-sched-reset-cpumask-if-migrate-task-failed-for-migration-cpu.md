---
id: sched-20261203-003
date: '2026-12-03'
subject: 'sched: Reset cpumask if __migrate_task() failed for migration_cpu_stop()'
subsystem: sched
type: fix
status: under_review
severity: high
thread_root_msgid: <20261120171658.Cf9qIU-Y@linutronix.de>
lore_url: https://lore.kernel.org/all/20261203130519.GC677025@noisy.programming.kicks-ass.net/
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
  summary: 在 __migrate_task() 失败时用 do_set_cpus_allowed() 重置 mask 到当前 rq
  review_outcome: Karl 发现 WARN_DOUBLE_CLOCK；Peter 改写 diff 被 Karl 证明递归锁死锁；12-03 今日
    Peter 给出 __select_fallback_rq 新 diff 并获 Sebastian 实测通过、进入 peterz queue sched/urgent
upstream_commit: null
fixes_commit: af449901b84c9
merged_branch: null
merge_assessment:
  likelihood: high
  blocking_issues:
  - Peter 的新 diff 尚未拆成正式补丁系列发出（仅在 peterz/queue.git sched/urgent）
  - Karl 提出的 push stopper 在 migrate_disable() 下的竞态未获答复
  - Zhen Wang 报告的 offline-only mask 与 cpus_ptr 泄漏修复是否并入未定
  - WARN_DOUBLE_CLOCK 与缺 HP lock warning 在新方案中的处置未明说
  next_action: Peter 拆分并发出正式补丁系列（可纳入 Zhen Wang 的 cpus_ptr 恢复）；Karl/Sebastian 复测；走
    sched/urgent 收取并视情况 Cc stable
contribution_opportunities:
- kind: testing
  description: hotplug + IRQ affinity/sched_setaffinity 循环下复测拆分后的正式系列（RT/!RT、arm64/x86）及
    offline-only mask 的 migrate_enable 路径
- kind: review
  description: 审查 __select_fallback_rq/__set_cpus_allowed_force 锁契约与 kthread/cpuset
    调用者去掉外层锁后的正确性
- kind: discussion
  description: 为 push stopper + migrate_disable 时序给交错图或反例，推动是否仍需额外 is_cpu_allowed
    检查
generated_at: '2026-12-03T23:59:00+08:00'
source_email_count: 7
related_articles:
- sched-20261121-002
- sched-20261126-019
- sched-20261129-002
- sched-20261202-009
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
- <a class="article-ref" href="/lkm/2026/12/02/sched-20261202-009-sched-reset-cpumask-if-migrate-task-failed-for-migration-cpu.html">sched-20261202-009</a>：Sebastian 贴出完整 lockdep 报告确认死锁（7.4.0-rc5+ PREEMPT_RT），并提到加了「缺 HP lock」warning，首例为 `kthread_affine_node()`；**Peter Zijlstra 回复**称「Dropping rq lock here makes my head hurt」，准备尝试 `__select_fallback_rq()` 之类的接口，并说明相关路径都持 `p->pi_lock`（IRQ 与抢占禁用、mask 已锁、hotplug 等 RCU grace period）。
- sched-20261203（今天）：**问题收敛并进入 Peter 的待发队列**。Zhen Wang 报告在测试中命中同一条件：目标 CPU 保持 offline、`cpus_mask` 中无 online CPU，即使有 migration_disabled() 的 `cpu_online_mask` mitigation 仍走 `-EINVAL` 退出；并指出两个额外后果——stale `cpus_ptr` 使每次 `migrate_enable()` 都重入 `__set_cpus_allowed_ptr()`/`task_rq_lock()` 再失败，以及在 `trace_sched_switch` 的 BPF 程序里调 `migrate_enable()` 会在 `__schedule()` 已持 rq lock 时二次取锁死锁；随信贴出 `[RFC PATCH] sched/core: Fix cpus_ptr leak leading to spinlock recursion on CPU hotplug`（`SCA_MIGRATE_ENABLE` 找不到目标 CPU 时恢复 `p->cpus_ptr = ctx->new_mask`，`Fixes: af449901b84c9`）。Karl 追问 push stopper 在 `migrate_disable()` 下的竞态；Sebastian 质疑 stale mask 仍未修。**Peter Zijlstra 贴出改写 diff**：删除 `__migrate_task()`，新增不加锁的 `__select_fallback_rq()`/`__set_cpus_allowed_force()` 并以 `guard(__task_rq_lock)` 包裹对外版本；`migration_cpu_stop()` 先用 `is_cpu_allowed()`，不可迁移则 `__select_fallback_rq()` 再 `move_queued_task()`；并称「The below patch boots without burning the machine down」。**Sebastian 测试确认「It seems to work, I don't see any fallout」**；Peter 回复「\o/ OK, let me go split this into a few patches and commit somewhere」，随后给出分支 `git://git.kernel.org/pub/scm/linux/kernel/git/peterz/queue.git sched/urgent`。

## 背景与问题

（承接 <a class="article-ref" href="/lkm/2026/11/21/sched-20261121-002-sched-reset-cpumask-if-migrate-task-failed-for-migration-cpu.html">sched-20261121-002</a> / <a class="article-ref" href="/lkm/2026/11/26/sched-20261126-019-sched-reset-cpumask-if-migrate-task-failed-for-migration-cpu.html">sched-20261126-019</a> / <a class="article-ref" href="/lkm/2026/11/29/sched-20261129-002-sched-reset-cpumask-if-migrate-task-failed-for-migration-cpu.html">sched-20261129-002</a> / <a class="article-ref" href="/lkm/2026/12/02/sched-20261202-009-sched-reset-cpumask-if-migrate-task-failed-for-migration-cpu.html">sched-20261202-009</a>）IRQ 亲和性被改后，IRQ core 置 `IRQTF_AFFINITY` 并唤醒中断线程去 `set_cpus_allowed_ptr()` 更新 mask。CPU 已验证 online，但没保证它在 `affine_move_task()` 迁移期间保持 online——迁移走 stopper/`migration_cpu_stop()`，任务暂停时若 CPU 下线，`is_cpu_allowed()` 拒绝导致 `__migrate_task()` 返回当前 rq（与 `cpus_mask` 不匹配）。此后 `migrate_disable()`→`schedule()` 改 `cpus_ptr`，`migrate_enable()` 期望 `migration_pending` 非 NULL 却为 NULL，触发 syzbot 报的警告。

v3 方案在 `__migrate_task()` 失败时用 `do_set_cpus_allowed()` 重置 mask，但复测发现 `WARN_DOUBLE_CLOCK`。Peter 11-26 提出改用 `is_cpu_allowed()` + `select_fallback_rq()` + `move_queued_task()` 的 diff；11-29 Karl 证明 `select_fallback_rq()` 在持 `rq->lock` 时进入 `set_cpus_allowed_force()` 再次取同一 `rq->lock` 形成递归死锁：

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

12-02 Sebastian 在 7.4.0-rc5+ PREEMPT_RT 上复现同类报告确认 Karl 的发现；Peter 承认「dropping rq lock here makes my head hurt」，准备做 `__select_fallback_rq()` 类接口，并明确约束：所有相关调用者持 `p->pi_lock`，IRQ 与抢占已禁用、affinity mask 已锁，hotplug 侧因 `deactivate_cpu` 会等 RCU grace period。

今天的新信息把问题面扩大了一层：即使目标 CPU 一直 offline、任务 mask 里完全没有 online CPU，migration_disabled() 的 mitigation（切到 `cpu_online_mask` 找目标）也不能避免 `__set_cpus_allowed_ptr_locked()` 走 `-EINVAL` 退出；stale `cpus_ptr` 会让 `migrate_enable()` 每次重入 `__set_cpus_allowed_ptr()` 并再次 `task_rq_lock()`，在 `__schedule()` 已持 rq lock 的上下文（如 `trace_sched_switch` 上的 BPF 程序）调用 `migrate_enable()` 会自旋锁递归死锁。Zhen Wang 的 RFC 补丁据此提出在 `SCA_MIGRATE_ENABLE` 找不到目标 CPU 时也恢复 `p->cpus_ptr`。

## 技术方案

（承接 <a class="article-ref" href="/lkm/2026/11/21/sched-20261121-002-sched-reset-cpumask-if-migrate-task-failed-for-migration-cpu.html">sched-20261121-002</a> / <a class="article-ref" href="/lkm/2026/11/26/sched-20261126-019-sched-reset-cpumask-if-migrate-task-failed-for-migration-cpu.html">sched-20261126-019</a> / <a class="article-ref" href="/lkm/2026/11/29/sched-20261129-002-sched-reset-cpumask-if-migrate-task-failed-for-migration-cpu.html">sched-20261129-002</a> / <a class="article-ref" href="/lkm/2026/12/02/sched-20261202-009-sched-reset-cpumask-if-migrate-task-failed-for-migration-cpu.html">sched-20261202-009</a>）

- 原 v3：`__migrate_task()` 失败时 `do_set_cpus_allowed()` 把任务 CPU mask 重置为当前 rq（走各调度类 `set_cpus_allowed` 回调），删原注释；遗留 `WARN_DOUBLE_CLOCK`。
- Peter 11-26 改写 diff：持 `rq->lock` 时用 `is_cpu_allowed(p, cpu)` 判断目标 CPU，不可迁移则 `cpu = select_fallback_rq(rq->cpu, p)`，再用 `move_queued_task()` 挪任务。
- Karl 11-29 修正方向：在调用 `select_fallback_rq()` 前 drop `rq->lock`，完成后重查 `task_rq(p) == rq && task_on_rq_queued(p)` 再更新 clock；质疑两处 push stopper 在取 `rq->lock` 前已调用过 `select_fallback_rq()`，是否仍需 `is_cpu_allowed()` 检查。

**今日 Peter Zijlstra 的最终改写 diff（v4 方向）**：

- 删除 `__migrate_task()`；新增前置声明 `static int __select_fallback_rq(int cpu, struct task_struct *p);`。
- 把原 `select_fallback_rq()` 改名为 `__select_fallback_rq()`（内部调用 `__set_cpus_allowed_force()`，不再取 rq lock）；对外保留 `select_fallback_rq()` 包装为 `guard(__task_rq_lock)(p); return __select_fallback_rq(cpu, p);`。
- 把 `set_cpus_allowed_force()` 拆成不加锁的 `__set_cpus_allowed_force()`（持 `p->pi_lock` 下直接 `do_set_cpus_allowed()`）与带 `guard(task_rq_lock)(p)` 的 `set_cpus_allowed_force()`；`cpuset_cpus_allowed_fallback()` 改调 `__set_cpus_allowed_force()`，`kthread.c` 两处调用者去掉外层的 `scoped_guard(raw_spinlock_irqsave, &p->pi_lock)` 改由外层契约保证。
- `migration_cpu_stop()` 中：`if (!is_cpu_allowed(p, cpu)) cpu = __select_fallback_rq(rq->cpu, p); update_rq_clock(rq); rq = move_queued_task(rq, &rf, p, cpu);`，删除「`__migrate_task()` can fail…」的 XXX 注释。
- 两处 push stopper 的 `__migrate_task()` 改为 `move_queued_task()`（据 Sebastian 今天指出的 rc5 树状态，`sched_non_preferred_cpu_push_stop()` 处已有 `!is_migration_disabled(p)` 条件）。

**今日 Zhen Wang 的 RFC 补丁（`sched/core: Fix cpus_ptr leak leading to spinlock recursion on CPU hotplug`，2 行）**：

```c
 		dest_cpu = cpumask_any_and_distribute(cpu_valid_mask, ctx->new_mask);
 		if (dest_cpu >= nr_cpu_ids) {
+			if (ctx->flags & SCA_MIGRATE_ENABLE)
+				p->cpus_ptr = ctx->new_mask;
 			ret = -EINVAL;
 			goto out;
 		}
```

他的动机链：任务 affinity 改到将下线 CPU 后 `__set_cpus_allowed_ptr()` 成功更新 `p->cpus_mask`，但 `affine_move_task()`/`migration_cpu_stop()` 未迁移任务；任务随后 `migrate_disable()` 使 `migrate_disable_switch()` 把 `p->cpus_ptr` 指向当前 CPU 的 per-CPU cpumask；`migrate_enable()` 调 `__set_cpus_allowed_ptr()` 时 `cpumask_any_and_distribute()` 因目标 CPU offline 返回空，`__set_cpus_allowed_ptr_locked()` 直接 bail out 而不恢复 `p->cpus_ptr`，留下 stale `cpus_ptr`。他引用该函数已有注释警告 migration_disabled 任务不能失败，认为现有 mitigation（用 `cpu_online_mask`）在 cpumask 只含 offline CPU 时不足；补丁在 rq->lock 与 p->pi_lock 下恢复 `p->cpus_ptr = ctx->new_mask`，`Fixes: af449901b84c9`。

## 版本演进与当前进展

*current_version: v3（2026-11-20，`<20261120171658.Cf9qIU-Y@linutronix.de>`，单补丁；Peter 今日改写 diff 尚未作为编号系列重发，已进入其 queue 分支）*。

- v3（2026-11-20）：Sebastian 原补丁；Karl 复测发现 `WARN_DOUBLE_CLOCK`（<a class="article-ref" href="/lkm/2026/11/21/sched-20261121-002-sched-reset-cpumask-if-migrate-task-failed-for-migration-cpu.html">sched-20261121-002</a>）。
- 2026-11-26：Peter 在 tip/sched/core 贴出 `select_fallback_rq()` 改写 diff；与 Sebastian 讨论交错（<a class="article-ref" href="/lkm/2026/11/26/sched-20261126-019-sched-reset-cpumask-if-migrate-task-failed-for-migration-cpu.html">sched-20261126-019</a>）。
- 2026-11-29：Karl 证明该 diff 递归锁死锁并给修正方案（<a class="article-ref" href="/lkm/2026/11/29/sched-20261129-002-sched-reset-cpumask-if-migrate-task-failed-for-migration-cpu.html">sched-20261129-002</a>）。
- 2026-12-02：Sebastian 贴出完整 lockdep 报告确认；Peter 称将尝试 `__select_fallback_rq()`（<a class="article-ref" href="/lkm/2026/12/02/sched-20261202-009-sched-reset-cpumask-if-migrate-task-failed-for-migration-cpu.html">sched-20261202-009</a>）。
- **2026-12-03（今天）**：Karl 追问 `migrate_disable()` 下 push stopper 的竞态；Zhen Wang 报告测试命中 offline CPU 场景并贴出避免 `cpus_ptr` 泄漏的 2 行 RFC 补丁；Sebastian 质疑 stale mask 问题仍存在；Peter 贴出新改写 diff（`__select_fallback_rq`/`__set_cpus_allowed_force` + `move_queued_task`），Sebastian 实测无 fallout；Peter 宣布将拆成若干补丁并提交，随后给出 `git://git.kernel.org/pub/scm/linux/kernel/git/peterz/queue.git sched/urgent`。

## Maintainer 意见与讨论焦点

- **Peter Zijlstra（sched 维护者）**：主导最终方案——不接受在持锁路径 drop/重取 `rq->lock`，而是拆分出不加锁的 `__select_fallback_rq()`/`__set_cpus_allowed_force()` 与加锁包装，让 `migration_cpu_stop()` 在持锁下安全调用 fallback；对 Karl 的 `migrate_disable()` 反问「everything is serialized by p->pi_lock, no?」并要求画出时序；确认 Sebastian 对 rc5 已有 `!is_migration_disabled(p)`；表示将把 diff 拆成几个补丁提交，分支为 `peterz/queue.git sched/urgent`。
- **Sebastian Andrzej Siewior（原作者）**：测试 Peter 的新 diff 后确认「It seems to work, I don't see any fallout」，并补充 rc5 树上 `sched_non_preferred_cpu_push_stop()` 已有 `!is_migration_disabled(p)`；对 Zhen Wang 的报告回应称可用 `migrate_enable()` 重试只是一次「避免问题而非修对」（mask 仍不对应任务运行 CPU），并追问是否见过 `select_fallback_rq()` 修正 mask 的 printk。
- **Karl Mehltretter（复测者）**：认同 Peter 关于 affinity 与 hotplug 都在 `p->pi_lock` 下序列化的解释，但仍担心 `migrate_disable()` 场景：push stopper 在取 `rq->lock` 前调用 `select_fallback_rq()`，此时若任务在另一 CPU 上 running 且 migration disabled，`is_cpu_allowed()` 只查 `cpu_online()`，任务可能在 `sched_non_preferred_cpu_push_stop()` 的 `rq_lock()` 前重新 enable migration 并移回 rq；本日 Peter 尚未给出时序答复。
- **Zhen Wang（测试者/提案作者）**：报告测试命中无 online target CPU 的场景，指出 stale `cpus_ptr` 导致每次 `migrate_enable()` 重入取锁、以及 BPF `trace_sched_switch` 中 `migrate_enable()` 死锁两个后果，并提出 2 行 RFC 修复。
- 无 NAK；主要未决：Peter 是否在拆分补丁中纳入 Zhen Wang 的 `cpus_ptr` 恢复（`SCA_MIGRATE_ENABLE` 失败路径）、Karl 的 push stopper + `migrate_disable()` 时序疑问、以及拆分后的正式补丁版本号与 review。

## 合入评估

*likelihood=high*。维护者 Peter Zijlstra 已亲自给出改写成品的 diff，Sebastian 实测确认无 fallout（修复了 recursive locking，同时删掉 `__migrate_task()` 的 WARN 隐患），并明确表示要拆成若干补丁提交到 `peterz/queue.git` 的 `sched/urgent` 分支，问题本身是 syzbot 报出的真实 hotplug 竞态且触发过 `WARN_ON` 与递归锁死锁；方向与实现都已收敛。

*blocking_issues*：
- Peter 的 diff 尚未拆成正式补丁系列发出，也尚未进入主线/正式 tip 分支（仅 `peterz/queue.git sched/urgent`）；
- Karl 提出的 push stopper 在 `migrate_disable()` 下的竞态尚未获答复；
- Zhen Wang 报告的 offline-only mask 场景与 `cpus_ptr` 泄漏修复是否并入或以独立补丁处理未定；
- 原 v3 的 `WARN_DOUBLE_CLOCK` 与缺 HP lock warning 随新方案如何处理未明说。

*next_action*：Peter 将 diff 拆成若干补丁并发出正式版本（可把 Zhen Wang 的 `cpus_ptr` 恢复纳入或单列）；Karl/Sebastian 复测新系列并回应 push stopper/serialization 问题；维护者走 `sched/urgent` 收取，视情况 Cc stable。

## 效果评估

复测数据（均来自邮件）：Karl 在 arm64 KVM、RT 与非 RT 上跑 IRQ/user affinity 变更与 CPU hotplug 竞速，用 Peter 11-26 的 diff 稳定触发 `WARNING: possible recursive locking detected`；按其 drop `rq->lock` + 重查方案在 RT 与 !RT 上均通过。Sebastian 在 7.4.0-rc5+ PREEMPT_RT 上贴出相同 recursive locking 报告（`migration/0`，`set_cpus_allowed_force` ← `select_fallback_rq` ← `migration_cpu_stop`）。今日 Sebastian 实测 Peter 新 diff「It seems to work, I don't see any fallout」；Peter 称「boots without burning the machine down」。Zhen Wang 给出的是代码路径分析（stale `cpus_ptr` 导致每次 `migrate_enable()` 取锁、BPF `trace_sched_switch` 调 `migrate_enable()` 死锁），未附量化数据。属正确性修复，无性能数据。

## 我可以参与的点

- **testing**：在真实 CPU hotplug 与 IRQ affinity/`sched_setaffinity()` 循环下复测 Peter 拆分后的正式补丁系列（RT 与 !RT、arm64/x86），确认既无 recursive locking、无 `WARN_DOUBLE_CLOCK`、也无 `WARN_ON_ONCE`；补测目标 CPU 保持 offline（`cpus_mask` 无 online CPU）时的 `migrate_enable()` 路径。
- **review**：分析 `__select_fallback_rq()`/`__set_cpus_allowed_force()` 在 `p->pi_lock` 保护下持 `rq->lock` 调用的全部假设，以及 `cpuset_cpus_allowed_fallback()`、`kthread.c` 去掉外层 `raw_spinlock_irqsave` 后的锁契约是否正确；同时评估是否应采纳 Zhen Wang 在 `SCA_MIGRATE_ENABLE` 失败路径恢复 `p->cpus_ptr` 的 2 行改动。
- **discussion**：为 Karl 的 `sched_non_preferred_cpu_push_stop()` + `migrate_disable()` 时序画出交错图或提供反例，推动结论（是否需在 `move_queued_task()` 前再查 `is_cpu_allowed()` 或保留现有 `!is_migration_disabled(p)` 检查）。

## 参考链接

- v3 补丁: https://lore.kernel.org/all/20261120171658.Cf9qIU-Y@linutronix.de/
- Peter Zijlstra 改写 diff（前日被回复消息）: https://lore.kernel.org/all/20261126104049.GC49833@noisy.programming.kicks-ass.net/
- Sebastian 前日确认与 lockdep 报告: https://lore.kernel.org/all/20261202141255.mZhPlX_h@linutronix.de/
- Peter Zijlstra 前日回复: https://lore.kernel.org/all/20261202144240.GG2668564@noisy.programming.kicks-ass.net/
- Karl 追问 migrate_disable 竞态（今天）: https://lore.kernel.org/all/axDIghJxSZK_eoV2@gmail.com/
- Zhen Wang 测试报告与 RFC 补丁（今天）: https://lore.kernel.org/all/20261203112514.686980-1-zhen.wang1@unisoc.com/
- Sebastian 回应（今天）: https://lore.kernel.org/all/20261203120548.B3Sd2Vns@linutronix.de/
- Peter 新改写 diff（今天）: https://lore.kernel.org/all/20261203130519.GC677025@noisy.programming.kicks-ass.net/
- Sebastian 测试确认（今天）: https://lore.kernel.org/all/20261203141949.JSxiFc7A@linutronix.de/
- Peter 宣布拆分提交（今天）: https://lore.kernel.org/all/20261203143355.GD677025@noisy.programming.kicks-ass.net/
- Peter 给出 queue 分支（今天）: https://lore.kernel.org/all/20261203153738.GF83911@noisy.programming.kicks-ass.net/
