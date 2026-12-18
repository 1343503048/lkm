---
id: sched-20261204-002
date: '2026-12-04'
subject: 'sched: Reset cpumask if __migrate_task() failed for migration_cpu_stop()'
subsystem: sched
type: fix
status: merged_tip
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
  review_outcome: Karl 发现 WARN_DOUBLE_CLOCK；Peter 改写 diff 被 Karl 证明递归锁死锁；Peter 另起
    __select_fallback_rq() 提交系列并合入 tip/sched/urgent
upstream_commit: 6b4390894767a016dc9187b83de280e9b7021630
fixes_commit: af449901b84c
merged_branch: tip/sched/urgent
merge_assessment:
  likelihood: merged
  blocking_issues: []
  next_action: 确认合入版 6b4390894767（__select_fallback_rq() 置于 rq_lock() 下）是否覆盖 Karl
    的 TLA+ 交错场景，若是则关闭本线程
contribution_opportunities:
- kind: testing
  description: 按 Karl 的 TLA+ 交错（4 CPU、balance pass + active balance + stopper 延迟 +
    hotplug 并发）在 x86/arm64、RT/!RT 独立复跑合入版
- kind: review
  description: 核对两处 push stopper 移入 rq_lock() 后调用 __select_fallback_rq() 是否满足其内部对
    do_set_cpus_allowed() 的 rq 锁假设
- kind: discussion
  description: 确认 TLA+ 模型是否提交到 brauner/linux-formal，并补充 ___migrate_enable() 路径的触发分析
generated_at: '2026-12-04T23:59:00+08:00'
source_email_count: 4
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
- <a class="article-ref" href="/lkm/2026/12/02/sched-20261202-009-sched-reset-cpumask-if-migrate-task-failed-for-migration-cpu.html">sched-20261202-009</a>：Sebastian 确认也注意到该死锁并贴出完整 lockdep 报告（7.4.0-rc5+ PREEMPT_RT，`___task_rq_lock` ← `set_cpus_allowed_force` ← `select_fallback_rq` ← `migration_cpu_stop`），同时提到他加了「缺 HP lock」的 warning，第一个触发者是 `kthread_affine_node()`（并说明为何该处可忽略）；Peter Zijlstra 回复「Durr. Dropping rq lock here makes my head hurt. Perhaps I'll try and make `__select_fallback_rq()` or somesuch. I'll have a poke.」，并说明这些路径都持 `p->pi_lock`（因此 IRQ 与抢占已禁用、affinity mask 已锁、hotplug 因 `deactivate_cpu` 等会等 RCU grace period）。
- sched-20261204（今天）：**Peter Zijlstra 给出并合入了解法**——新增 `__select_fallback_rq()`/`__set_cpus_allowed_force()` 等提交已由 tip-bot2 合入 `tip/sched/urgent`（`sched/core: Fix race between set_cpus_allowed_ptr() and CPU hot-plug`，6b4390894767）；本线程内 Peter 把 `__select_fallback_rq()` 也补到 `__balance_push_cpu_stop()` 与 `sched_non_preferred_cpu_push_stop()` 两处并采纳 Sebastian 的注释折叠建议（「Done, thanks!」）；Karl Mehltretter 贴出新造 TLA+ 模型找到的一个更隐蔽的交错（4 CPU、!PREEMPT_RT），并在 QEMU 上复现出「Dying CPU not properly vacated!」，验证「在 `rq_lock()` 下调用 `__select_fallback_rq()`」可修复，Peter 对其 TLA+ 模型表现出兴趣并建议提交到 `brauner/linux-formal`。

## 背景与问题

（承接 <a class="article-ref" href="/lkm/2026/11/21/sched-20261121-002-sched-reset-cpumask-if-migrate-task-failed-for-migration-cpu.html">sched-20261121-002</a> / <a class="article-ref" href="/lkm/2026/11/26/sched-20261126-019-sched-reset-cpumask-if-migrate-task-failed-for-migration-cpu.html">sched-20261126-019</a> / <a class="article-ref" href="/lkm/2026/11/29/sched-20261129-002-sched-reset-cpumask-if-migrate-task-failed-for-migration-cpu.html">sched-20261129-002</a> / <a class="article-ref" href="/lkm/2026/12/02/sched-20261202-009-sched-reset-cpumask-if-migrate-task-failed-for-migration-cpu.html">sched-20261202-009</a>）IRQ 亲和性被改后，IRQ core 置 `IRQTF_AFFINITY` 并唤醒中断线程去 `set_cpus_allowed_ptr()` 更新 mask。CPU 已验证 online，但没保证它在 `affine_move_task()` 迁移期间保持 online——迁移走 stopper/`migration_cpu_stop()`，任务暂停时若 CPU 下线，`is_cpu_allowed()` 拒绝导致 `__migrate_task()` 返回当前 rq（与 `cpus_mask` 不匹配）。此后 `migrate_disable()`→`schedule()` 改 `cpus_ptr`，`migrate_enable()` 期望 `migration_pending` 非 NULL 却为 NULL。根因来源：syzbot 报告的 `WARN_ON_ONCE(!pending)`，`Fixes: af449901b84c ("sched: Add migrate_disable()")`。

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

12-02 Sebastian 在 7.4.0-rc5+ PREEMPT_RT 贴出同类报告（`migration/0`，`migration_cpu_stop+0x72` → `select_fallback_rq+0x128` → `set_cpus_allowed_force+0x45` → `___task_rq_lock+0x4d`），Peter 认同该 deadlock 并准备做 `__select_fallback_rq()` 变体。

本日又补充了两类背景证据：

- **syzbot 场景本身已被上游解法覆盖**：tip-bot2 在 12-04 合入的 `sched/core: Fix race between set_cpus_allowed_ptr() and CPU hot-plug` 明确写「Sebastian decoded a syzbot report that can reliably trigger affine_move_task()'s WARN_ON_ONCE(!pending)」，并给出 `irq_thread()` → `set_cpus_allowed_ptr(B)` → `affine_move_task()` → `stop_one_cpu_nowait(..., migration_cpu_stop)` 与 hot-unplug 交错的时序图；修复方式正是让 `migration_cpu_stop()` 在 `!is_cpu_allowed()` 时调 `__select_fallback_rq()` 并删掉 `__migrate_task()`。
- **Karl 的 TLA+ 模型新场景**：四 CPU（A non-preferred、B 即将 offline、C 与 D 处在 A 仍 preferred 时启动的 softirq balance pass，A 上有 active balance work 在 C），!PREEMPT_RT。`p->pi_lock` 不覆盖 `migrate_disable()/migrate_enable()` 快路径，也不覆盖负载均衡；grace period 等到了 C/D 两个 pass 但没有等 A（A 已为它报告过 quiescent state）。最终 A 的 stopper 在 `rq_lock()` 下把已移回 A 且 migration enabled 的 p 用 `move_queued_task(rq, &rf, p, B)` 搬到正在 dying 的 B，触发 `sched_cpu_dying()` 的 "Dying CPU not properly vacated!"；rc5 的 `__migrate_task()` 会拒绝 B，而 commit 22bdf9cf90ec（"sched: Plug hole in set_cpus_allowed_ptr()"）删掉了这个 recheck。

## 技术方案

（承接 <a class="article-ref" href="/lkm/2026/11/21/sched-20261121-002-sched-reset-cpumask-if-migrate-task-failed-for-migration-cpu.html">sched-20261121-002</a> / <a class="article-ref" href="/lkm/2026/11/26/sched-20261126-019-sched-reset-cpumask-if-migrate-task-failed-for-migration-cpu.html">sched-20261126-019</a> / <a class="article-ref" href="/lkm/2026/11/29/sched-20261129-002-sched-reset-cpumask-if-migrate-task-failed-for-migration-cpu.html">sched-20261129-002</a> / <a class="article-ref" href="/lkm/2026/12/02/sched-20261202-009-sched-reset-cpumask-if-migrate-task-failed-for-migration-cpu.html">sched-20261202-009</a>）

- 原 v3：`__migrate_task()` 失败时 `do_set_cpus_allowed()` 把任务 CPU mask 重置为当前 rq（走各调度类 `set_cpus_allowed` 回调），删原注释；遗留 `WARN_DOUBLE_CLOCK`。
- Peter 11-26 改写 diff：持 `rq->lock` 时用 `is_cpu_allowed(p, cpu)` 判断目标 CPU，不可迁移则 `cpu = select_fallback_rq(rq->cpu, p)`，再用 `move_queued_task()` 挪任务。该 diff 在持锁路径调用 `select_fallback_rq()`，被 Karl 证明会递归取 rq lock。
- Karl 11-29 修正方向：在调用 `select_fallback_rq()` 前 drop `rq->lock`，完成后重查 `task_rq(p) == rq && task_on_rq_queued(p)` 再更新 clock；他在 arm64 KVM、RT 与 !RT 上验证该改法可通过。
- 12-02 Peter 的方向（本日已落地为 tip 提交）：不想在持锁路径 drop `rq->lock`，新增 `__select_fallback_rq()`（要求调用者已持 `p->pi_lock` 与 `rq->lock`）与 `__set_cpus_allowed_force()`（要求已持 `p->pi_lock` 与 `rq->lock`，`do_set_cpus_allowed()` 加两条 `lockdep_assert_*`），并把原 `select_fallback_rq()` 变为 `guard(__task_rq_lock)(p); return __select_fallback_rq(cpu, p);`；`migration_cpu_stop()` 在 `!is_cpu_allowed(p, cpu)` 时改 `cpu = __select_fallback_rq(rq->cpu, p)`，随后直接 `move_queued_task()`，删除 `__migrate_task()`。`set_cpus_allowed_force()` 改为 `guard(task_rq_lock)(p)`，并吸收调用方原有的 `p->pi_lock`（`kernel/kthread.c` 两处 `scoped_guard` 被移除）。
- **本日（12-04）Peter 的补充 diff**（回复 Sebastian 与 Karl，覆盖两处 push stopper）：
  - `__balance_push_cpu_stop()`：把 `select_fallback_rq()` 移到 `rq_lock(rq, &rf)` 之后并改为 `__select_fallback_rq()`；
  - `sched_non_preferred_cpu_push_stop()`：同样把 `cpu = select_fallback_rq(rq->cpu, p)` 移到 `rq_lock(rq, &rf)` 之后改为 `__select_fallback_rq()`。
  - 该 diff 同时落在最终合并的 `sched/core: Fix race between set_cpus_allowed_ptr() and CPU hot-plug`（6b4390894767）里，并更新了 `force_compatible_cpus_allowed_ptr()` 的注释（Sebastian 的折叠建议，Peter 回「Done, thanks!」）。
- 相关合入提交（tip-bot2，2026-12-04）：`e4ab146fb64a` `sched/core: Introduce __set_cpus_allowed_force()`、`2ed334c78bec` `sched/core: Introduce __select_fallback_rq()`、`47578f68a641` `sched/core: Absorb pi->lock into set_cpus_allowed_force()`，以及先合入后被更正的 95266806273d / 修订版 `6b4390894767` `sched/core: Fix race between set_cpus_allowed_ptr() and CPU hot-plug`（`Fixes: af449901b84c`）。

## 版本演进与当前进展

*current_version: v3（2026-11-20，`<20261120171658.Cf9qIU-Y@linutronix.de>`，单补丁；后续实际合入的是 Peter Zijlstra 在其基础上重写的 `sched/core` 提交系列）*。

- v3（2026-11-20）：Sebastian 原补丁；Karl 复测发现 `WARN_DOUBLE_CLOCK`（<a class="article-ref" href="/lkm/2026/11/21/sched-20261121-002-sched-reset-cpumask-if-migrate-task-failed-for-migration-cpu.html">sched-20261121-002</a>）。
- 2026-11-26：Peter 在 tip/sched/core 贴出 `select_fallback_rq()` 改写 diff；与 Sebastian 讨论交错（<a class="article-ref" href="/lkm/2026/11/26/sched-20261126-019-sched-reset-cpumask-if-migrate-task-failed-for-migration-cpu.html">sched-20261126-019</a>）。
- 2026-11-29：Karl 证明该 diff 递归锁死锁并给修正方案（<a class="article-ref" href="/lkm/2026/11/29/sched-20261129-002-sched-reset-cpumask-if-migrate-task-failed-for-migration-cpu.html">sched-20261129-002</a>）。
- 2026-12-02：Sebastian 贴出完整 lockdep 报告确认；Peter 承认问题并称将尝试 `__select_fallback_rq()`（<a class="article-ref" href="/lkm/2026/12/02/sched-20261202-009-sched-reset-cpumask-if-migrate-task-failed-for-migration-cpu.html">sched-20261202-009</a>）。
- 2026-12-04（今天）：
  - 01:42 Sebastian 回 Karl：「Still works. Mind to fold the snippet at the bottom?」并给出把 `force_compatible_cpus_allowed_ptr()` 注释从「`__migrate_task()` can fail silently…」改为「`migration_cpu_stop()` can silently choose a different CPU…」的 diff；同时说明自己在 `___migrate_enable()` 路径没打到 Karl 说的 corner case，猜测是该测试里 CPU mask 本来就有效，但用户态在 mg-disabled 段改 affinity 可能触发。
  - 09:44 Karl 贴出用 TLA+ 建模找到的新交错（见「背景与问题」），并附 QEMU 复现：`sched/urgent` 上加 busy-wait debug hooks 后 5/5 次命中 "Dying CPU not properly vacated!"，测试任务永不阻塞导致 `_cpu_down()` 不返回；按「在 `rq_lock()` 下调用 `__select_fallback_rq()`」改三次全部通过，p 被搬到 C、离线完成。
  - 16:59–19:11 tip-bot2 把相关系列的 4 个提交合入 `tip/sched/urgent`（先为 95266806273d，19:11 更新为 6b4390894767，差异是新增 `force_compatible_cpus_allowed_ptr()` 注释折叠并去掉 3 行）。
  - 19:04 Peter 回 Sebastian「Done, thanks!」（采纳注释折叠）；20:44 Peter 回复 Karl：确认方向（画出 CPU-A/B/C/D 时序图并贴出把 `select_fallback_rq()` 移入 `rq_lock()` 后改为 `__select_fallback_rq()` 的 diff），就问 TLA+ 模型一事提议提交到 Christian Brauner 的 `https://github.com/brauner/linux-formal`（「Valentin was looking to update his old one. Can you share?」）。

## Maintainer 意见与讨论焦点

- **Peter Zijlstra（sched 维护者）**：本日完成设计落地——认可 Karl 的 TLA+ 模型（「Ooh, you created a TLA+ model for this? Valentin was looking to update his old one. Can you share? … we should get this there.」），确认「在 `rq_lock()` 下用 `__select_fallback_rq()`」是正确的修法并给出覆盖两处 push stopper 的 diff（`*groan* quite so. Although I had to draw me a picture while working through this.`）；也接受 Sebastian 的注释折叠（「Done, thanks!」）。此前（12-02）他给的约束仍是本设计的依据：这些路径都持 `p->pi_lock`，故 IRQ/抢占已禁用、affinity mask 已锁，hotplug 因 `deactivate_cpu` 等会等 RCU grace period。
- **Sebastian Andrzej Siewior（v3 作者）**：本日确认 v3 仍可用，请求把注释折叠进补丁；同时报告自己未能从 `___migrate_enable()` 路径触发 Karl 说的 corner case，推测是测试中 CPU mask 本身有效，但用户态在 mg-disabled 段改 affinity 可能触发。
- **Karl Mehltretter（复测者）**：本日用 TLA+ 模型给出一个新交错（4 CPU、softirq balance pass 与 active balance 交错、A 的 stopper 延迟到 grace period 之后），在 QEMU `sched/urgent` 上 5/5 复现 "Dying CPU not properly vacated!"，并验证「`__select_fallback_rq()` 放在 `rq_lock()` 之后」3/3 修复；另外明确指出 rc5 的 `__migrate_task()` 原本会拒绝 B，是 22bdf9cf90ec（"sched: Plug hole in set_cpus_allowed_ptr()"）删掉 recheck 才让该路径暴露。
- 无 NAK；已无实质未决分歧：原先的「持锁 `__select_fallback_rq()` 变体 vs drop/reacquire `rq->lock`」之争已由 Peter 的 `__select_fallback_rq()` 方案收束，并与上游 tip 合入内容一致。剩余问题：Karl 的 TLA+ 模型是否上传到 `brauner/linux-formal`、`___migrate_enable()` 路径是否另有触发条件。

## 合入评估

*likelihood=merged*。底层 bug 已由 Peter Zijlstra 的系列在 2026-12-04 合入 `tip/sched/urgent`：`__set_cpus_allowed_force()`（e4ab146fb64a）→ `__select_fallback_rq()`（2ed334c78bec）→ `Absorb pi->lock into set_cpus_allowed_force()`（47578f68a641）→ `sched/core: Fix race between set_cpus_allowed_ptr() and CPU hot-plug`（最终版本 6b4390894767，`Fixes: af449901b84c`，Reported-by syzbot、Debugged-by Sebastian Andrzej Siewior）。`merged_branch=tip/sched/urgent`，`upstream_commit=6b4390894767a016dc9187b83de280e9b7021630`。*blocking_issues*：无合入阻塞；v3 原补丁本身未被合入（被 Peter 的实现取代），且 Karl 本日的 TLA+ 场景（`sched_cpu_dying()` 警告）针对的是 22bdf9cf90ec 删除 `__migrate_task()` recheck 后暴露的路径，但邮件中显示「在 `rq_lock()` 下调用 `__select_fallback_rq()`」已能覆盖（合入版正是该形态）。*next_action*：确认 6b4390894767 是否已覆盖 Karl 的 TLA+ 场景（其 3/3 通过测试基于 `sched/urgent`），若是则本线程可关闭；否则针对 `__migrate_task()` recheck 被删一事单独评估。

## 效果评估

- Karl 的 TLA+ 模型结论：`p->pi_lock` 不保护 `migrate_disable()/migrate_enable()` 快路径与负载均衡，grace period 不覆盖已报告 quiescent state 的 A；`!is_migration_disabled(p)` 检查在最后一步为 true（p 已 `migrate_enable()`），故 rc5 的 `__migrate_task()` 会拒绝 B，而 22bdf9cf90ec 删掉该 recheck 后不再拒绝。
- Karl 的 QEMU 复现（sched/urgent + debug hooks busy-wait，其余迁移/锁/RCU/hotplug 代码未改）：未改内核 **5/5** 命中 "Dying CPU not properly vacated!"，p 被留在离线的 B 上运行，测试任务不阻塞导致 `_cpu_down()` 永不返回；加上「在 `rq_lock()` 后调用 `__select_fallback_rq()`」后 **3/3** 通过（p 落到 C，离线完成）。
- Sebastian 的复测：v3 + 注释改动「Still works」；其自己未在 `___migrate_enable()` 路径触发过该 corner case（属未复现，非否证）。
- 无性能数据；属正确性/死锁修复。

## 我可以参与的点

- **testing**：在 x86 与 arm64、RT 与 !RT 上按 Karl 的 TLA+ 交错（4 CPU、softirq balance pass + active balance + stopper 延迟 + CPU hotplug 并发）独立复跑，确认合入版 6b4390894767 无 "Dying CPU not properly vacated!" 警告。
- **review**：确认 `__select_fallback_rq()` 在 `__balance_push_cpu_stop()` 与 `sched_non_preferred_cpu_push_stop()` 移入 `rq_lock()` 之后是否仍满足其内部对 `do_set_cpus_allowed()`（新增 `lockdep_assert_rq_held(task_rq(p))`）的假设——注意此时 `task_rq(p)` 可能已不等于 `rq`。
- **discussion**：回复 Karl，确认是否会把 TLA+ 模型按 Peter 建议提到 `brauner/linux-formal`，并协助核对 `___migrate_enable()` 路径（用户态在 mg-disabled 段改 affinity）是否需要额外测试。

## 参考链接

- v3 补丁: https://lore.kernel.org/all/20261120171658.Cf9qIU-Y@linutronix.de/
- Peter Zijlstra 11-26 改写 diff: https://lore.kernel.org/all/20261126104049.GC49833@noisy.programming.kicks-ass.net/
- Peter Zijlstra 12-02 回复: https://lore.kernel.org/all/20261202144240.GG2668564@noisy.programming.kicks-ass.net/
- Sebastian 本日（注释折叠）: https://lore.kernel.org/all/20261203174246.q5_fUNj8@linutronix.de/
- Karl 本日 TLA+ 场景与 QEMU 复现: https://lore.kernel.org/all/axIZyLafxYayeTnY@gmail.com/
- Peter Zijlstra 本日「Done, thanks!」: https://lore.kernel.org/all/20261204110417.GS2668804@noisy.programming.kicks-ass.net/
- Peter Zijlstra 本日补充 diff 与 TLA+ 询问: https://lore.kernel.org/all/20261204124434.GT2668804@noisy.programming.kicks-ass.net/
- tip-bot2: sched/core: Introduce __set_cpus_allowed_force(): https://lore.kernel.org/all/179637475225.2082270.13890953256572067941.tip-bot2@tip-bot2/
- tip-bot2: sched/core: Introduce __select_fallback_rq(): https://lore.kernel.org/all/179637475076.2082270.5980943521746151519.tip-bot2@tip-bot2/
- tip-bot2: sched/core: Absorb pi->lock into set_cpus_allowed_force(): https://lore.kernel.org/all/179637474931.2082270.3821281806391612401.tip-bot2@tip-bot2/
- tip-bot2: sched/core: Fix race between set_cpus_allowed_ptr() and CPU hot-plug（初版 95266806273d）: https://lore.kernel.org/all/179637474298.2082270.12599021593852340696.tip-bot2@tip-bot2/
- tip-bot2: sched/core: Fix race between set_cpus_allowed_ptr() and CPU hot-plug（修订版 6b4390894767）: https://lore.kernel.org/all/179638266345.2082270.12299856026120564057.tip-bot2@tip-bot2/
