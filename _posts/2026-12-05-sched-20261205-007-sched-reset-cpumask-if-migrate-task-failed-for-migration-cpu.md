---
id: sched-20261205-007
date: '2026-12-05'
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
  review_outcome: Karl 发现 WARN_DOUBLE_CLOCK；Peter 改写 diff 被证明递归锁；今日 Karl 给出 clock
    loop-update 修正 diff 通过 TLA+ 与 QEMU
upstream_commit: null
fixes_commit: null
merged_branch: null
merge_assessment:
  likelihood: medium
  blocking_issues:
  - push stopper 的 __select_fallback_rq() 需放进 clock loop-update 区间并移入状态检查后，尚未被维护者采纳合入
  - 与已合入 tip/sched/urgent 的 migration_cpu_stop/stopper 版本一致性待明确
  - push stopper 是否仍需 is_cpu_allowed() 与缺 HP lock warning 处置未回应
  next_action: Peter 审核 Karl 的 Cfg13 diff 并合入 sched/urgent；在列表确认与已合入 commit 的差异及旧
    v3 状态
contribution_opportunities:
- kind: testing
  description: 在真实 hotplug + affinity 循环下（RT/!RT、x86/arm64）复测 clock loop-update diff，确认无
    WARN_DOUBLE_CLOCK/recursive locking
- kind: review
  description: 核对 rq_clock_start/stop_loop_update 包住 __select_fallback_rq() 的 clock
    假设与三处路径同已合入版本的一致性
- kind: discussion
  description: 推动澄清 push stopper is_cpu_allowed 检查、缺 HP lock warning 及 TLA+ 模型合入流程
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
title: 'sched: Reset cpumask if __migrate_task() failed for migration_cpu_stop()'
layout: article
---

## TL;DR

本文为增量更新，完整脉络见下。

- <a class="article-ref" href="/lkm/2026/11/21/sched-20261121-002-sched-reset-cpumask-if-migrate-task-failed-for-migration-cpu.html">sched-20261121-002</a>：Sebastian Andrzej Siewior 发 v3 修 syzbot 报的竞态：IRQ 亲和性变更与 CPU hotplug 并发时，`affine_move_task()` 里 `__migrate_task()` 因目标 CPU 下线而失败，任务停在当前 rq 但 `cpus_mask` 仍指向旧 mask，后续 `migrate_enable()` 因 `migration_pending` 为 NULL 触发出错。补丁在 `__migrate_task()` 失败时用 `do_set_cpus_allowed()` 把任务 mask 重置为当前所在 rq。Karl Mehltretter 复测确认 syzbot 警告消失，但发现该路径二次更新 rq clock 触发 `WARN_DOUBLE_CLOCK`。
- <a class="article-ref" href="/lkm/2026/11/26/sched-20261126-019-sched-reset-cpumask-if-migrate-task-failed-for-migration-cpu.html">sched-20261126-019</a>：Peter Zijlstra 与 Sebastian 深入分析交错与 `__set_cpus_allowed_ptr_locked()` 行为之后，Peter 提出替代 diff：删掉 `__migrate_task()`，让 `migration_cpu_stop()`、`__balance_push_cpu_stop()`、`sched_non_preferred_cpu_push_stop()` 等统一走 `select_fallback_rq()`，并建议 `___migrate_enable()` 对静默失败 WARN。
- <a class="article-ref" href="/lkm/2026/11/29/sched-20261129-002-sched-reset-cpumask-if-migrate-task-failed-for-migration-cpu.html">sched-20261129-002</a>：Karl 复测 Peter 的改写 diff，报告在 `migration_cpu_stop()` 持 `rq->lock` 时调用 `select_fallback_rq()` 会进入 `set_cpus_allowed_force()` 二次取 `rq->lock`，触发 `possible recursive locking detected` 死锁（arm64 KVM，RT 与非 RT 均复现）；给出释放/重取 `rq->lock` + 重查 `task_rq(p) == rq && task_on_rq_queued(p)` 的可通过方案，并质疑两处 push stopper 是否仍需 `is_cpu_allowed()`。
- <a class="article-ref" href="/lkm/2026/12/02/sched-20261202-009-sched-reset-cpumask-if-migrate-task-failed-for-migration-cpu.html">sched-20261202-009</a>：**Sebastian 确认也注意到该死锁并贴出完整 lockdep 报告**（7.4.0-rc5+ PREEMPT_RT，`___task_rq_lock` ← `set_cpus_allowed_force` ← `select_fallback_rq` ← `migration_cpu_stop`），同时提到他加了「缺 HP lock」的 warning，第一个触发者是 `kthread_affine_node()`（并说明为何该处可忽略）；**Peter Zijlstra 回复**「Durr. Dropping rq lock here makes my head hurt. Perhaps I'll try and make `__select_fallback_rq()` or somesuch. I'll have a poke.」，并说明这些路径都持 `p->pi_lock`（因此 IRQ 与抢占已禁用、affinity mask 已锁、hotplug 因 `deactivate_cpu` 等会等 RCU grace period）。尚无新版本补丁。
- <a class="article-ref" href="/lkm/2026/12/05/sched-20261205-007-sched-reset-cpumask-if-migrate-task-failed-for-migration-cpu.html">sched-20261205-007</a>（今天）：**Karl 分享 TLA+ 锁模型仓库与 QEMU 结果**——证明在 `rq_lock` 后、现有检查内调用 `__select_fallback_rq()` 时，`do_set_cpus_allowed()` 可能对仍挂在别的 rq 上的任务操作（持 A 的 rq lock 改挂在 B 上的任务触发 WARN），且 fallback 后 `update_rq_clock()` 会触发 `WARN_DOUBLE_CLOCK`；给出在 `rq_clock_start_loop_update()`/`rq_clock_stop_loop_update()` 之间调 `__select_fallback_rq()` 的 diff（同步用于 `__balance_push_cpu_stop()` 与 `sched_non_preferred_cpu_push_stop()`），称通过模型与两个 QEMU 测试。

## 背景与问题

（承接 <a class="article-ref" href="/lkm/2026/11/21/sched-20261121-002-sched-reset-cpumask-if-migrate-task-failed-for-migration-cpu.html">sched-20261121-002</a> / <a class="article-ref" href="/lkm/2026/11/26/sched-20261126-019-sched-reset-cpumask-if-migrate-task-failed-for-migration-cpu.html">sched-20261126-019</a> / <a class="article-ref" href="/lkm/2026/11/29/sched-20261129-002-sched-reset-cpumask-if-migrate-task-failed-for-migration-cpu.html">sched-20261129-002</a> / <a class="article-ref" href="/lkm/2026/12/02/sched-20261202-009-sched-reset-cpumask-if-migrate-task-failed-for-migration-cpu.html">sched-20261202-009</a>）IRQ 亲和性被改后，IRQ core 置 `IRQTF_AFFINITY` 并唤醒中断线程去 `set_cpus_allowed_ptr()` 更新 mask。CPU 已验证 online，但没保证它在 `affine_move_task()` 迁移期间保持 online——迁移走 stopper/`migration_cpu_stop()`，任务暂停时若 CPU 下线，`is_cpu_allowed()` 拒绝导致 `__migrate_task()` 返回当前 rq（与 `cpus_mask` 不匹配）。此后 `migrate_disable()`→`schedule()` 改 `cpus_ptr`，`migrate_enable()` 期望 `migration_pending` 非 NULL 却为 NULL。v3 方案在 `__migrate_task()` 失败时用 `do_set_cpus_allowed()` 重置 mask，但复测发现 `WARN_DOUBLE_CLOCK`。Peter 11-26 提出改用 `is_cpu_allowed()` + `select_fallback_rq()` + `move_queued_task()` 的 diff；11-29 Karl 证明 `select_fallback_rq()` 在持 `rq->lock` 时进入 `set_cpus_allowed_force()` 再次取同一 `rq->lock`，形成递归死锁：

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

12-02 Sebastian 贴出 RT 7.4.0-rc5+ 同类报告确认；Peter 认同「Dropping rq lock here makes my head hurt」，准备做 `__select_fallback_rq()` 这类持锁变体。12-03/04 期间 Peter 在 `peterz/queue.git sched/urgent` 分出补丁并做了 `__select_fallback_rq()` 改写（`__balance_push_cpu_stop()`/`sched_non_preferred_cpu_push_stop()` 在 rq lock 后调用它），Karl 12-04 用 TLA+ 模型构造出「A 的 stopper 持 pi_lock、任务被 balance 拉到 D 再回 C/A、B 下线」场景并 QEMU 复现 `Dying CPU not properly vacated!`，称在 rq lock 后、现有检查内调 `__select_fallback_rq()` 可修。

本日 Karl 进一步指出两个新问题：① 当 `p` 的 mask 中没有允许的 CPU 时，`__select_fallback_rq()` 会走 cpuset fallback（`cpuset_cpus_allowed_fallback()` → `__set_cpus_allowed_force()` → `do_set_cpus_allowed()`），而后者需要 `task_rq(p)` 已锁；在 `task_rq()` 检查之前任务可能已经离开本 rq：

```
CPU-A                           CPU-B           CPU-C

<p -> stopper>
  sched_non_preferred_cpu_push_stop()
                                                set_cpus_allowed_ptr(p, B)
                                                  // p -> B
                                sched_cpu_deactivate()
    lock(p->pi_lock)
    rq_lock()
    __select_fallback_rq()
      cpuset_cpus_allowed_fallback()
        __set_cpus_allowed_force()
          do_set_cpus_allowed()
            // p is on B, we hold A's rq lock
            WARN!!
```

Lockdep 在 QEMU 里让 hooks 延迟 stopper 时报告；② 若 `p` 仍在 rq 上，fallback 会更新 rq clock，其后的 `update_rq_clock()` 触发 `WARN_DOUBLE_CLOCK`。

## 技术方案

（承接 <a class="article-ref" href="/lkm/2026/12/02/sched-20261202-009-sched-reset-cpumask-if-migrate-task-failed-for-migration-cpu.html">sched-20261202-009</a>）历史方案：原 v3 在 `__migrate_task()` 失败时 `do_set_cpus_allowed()` 重置 mask（遗留 `WARN_DOUBLE_CLOCK`）；Peter 11-26 改为 `is_cpu_allowed()` + `select_fallback_rq()` + `move_queued_task()`（被 Karl 证明递归锁死锁）；Karl 11-29 提议 drop/reacquire `rq->lock`；Peter 12-03/04 在 `peterz/queue.git sched/urgent` 实现 `__select_fallback_rq()` 并在 rq lock 后调用，删掉 `__migrate_task()`，`migration_cpu_stop()` 在 `!is_cpu_allowed()` 时用 `__select_fallback_rq()` 选择后再 `move_queued_task()`。

今日 Karl 给出通过 TLA+ 模型与 QEMU 测试的 diff（`kernel/sched/core.c` 11 insertions / 12 deletions），把 `select_fallback_rq()` 从 rq lock 之前移入 `task_rq()`/状态检查之内，并用 rq clock loop-update 区间包住 fallback 选择：

- `__balance_push_cpu_stop()`：删除锁前 `cpu = select_fallback_rq(rq->cpu, p);`；在 `if (task_rq(p) == rq && task_on_rq_queued(p))` 内改为：

```
rq_clock_start_loop_update(rq);
cpu = __select_fallback_rq(rq->cpu, p);
rq_clock_stop_loop_update(rq);
rq = move_queued_task(rq, &rf, p, cpu);
```

- `sched_non_preferred_cpu_push_stop()`：同样删除锁前 `select_fallback_rq()`；在 `task_rq(p) == rq && task_on_rq_queued(p) && !is_migration_disabled(p)` 分支内先 `rq_clock_start_loop_update(rq); cpu = __select_fallback_rq(rq->cpu, p); rq_clock_stop_loop_update(rq);` 再 `dest_rq = move_queued_task(rq, &rf, p, cpu);`。
- 验证：Karl 的 TLA+ 模型（仓库 `github.com/kmehltretter82/linux-locking-formal`）中 `Cfg9_NpcPush_SelectAfterRqLock_UnlockedRqEdit.cfg`（只把选择移到 rq lock 后）仍失败，`Cfg13_NpcPush_SelectInChecksSkipClockSafe.cfg`（把选择放进 checks 且用 clock loop-update 跳过 clock 更新）通过模型与两个 QEMU 测试；`Cfg11`、`Cfg14` 是对 `__balance_push_cpu_stop()` 的对应模型。

## 版本演进与当前进展

*current_version: v3（2026-11-20，`<20261120171658.Cf9qIU-Y@linutronix.de>`，单补丁）*。

- v3（2026-11-20）：Sebastian 原补丁；Karl 复测发现 `WARN_DOUBLE_CLOCK`（<a class="article-ref" href="/lkm/2026/11/21/sched-20261121-002-sched-reset-cpumask-if-migrate-task-failed-for-migration-cpu.html">sched-20261121-002</a>）。
- 2026-11-26：Peter 在 tip/sched/core 贴出 `select_fallback_rq()` 改写 diff（<a class="article-ref" href="/lkm/2026/11/26/sched-20261126-019-sched-reset-cpumask-if-migrate-task-failed-for-migration-cpu.html">sched-20261126-019</a>）。
- 2026-11-29：Karl 证明该 diff 递归锁死锁并给 drop/reacquire 方案（<a class="article-ref" href="/lkm/2026/11/29/sched-20261129-002-sched-reset-cpumask-if-migrate-task-failed-for-migration-cpu.html">sched-20261129-002</a>）。
- 2026-12-02：Sebastian 贴出完整 lockdep 报告确认；Peter 称将尝试 `__select_fallback_rq()`（<a class="article-ref" href="/lkm/2026/12/02/sched-20261202-009-sched-reset-cpumask-if-migrate-task-failed-for-migration-cpu.html">sched-20261202-009</a>）。
- 2026-12-03/04：Peter 在 `peterz/queue.git sched/urgent` 得分补丁并向列表贴出 diff（`__balance_push_cpu_stop()`/`sched_non_preferred_cpu_push_stop()` 在 `rq_lock()` 后调 `__select_fallback_rq()`）；Karl 给出 A/B/C/D 场景 QEMU 复现 `Dying CPU not properly vacated!`，Peter 回复「Done, thanks!」并贴图；Karl 分享 TLA+ 模型。
- **2026-12-05（今天）**：Karl 指出锁后选择仍不完整（cpuset fallback 可能对已离 rq 的任务 `do_set_cpus_allowed()` WARN；fallback 更新 clock 后 `update_rq_clock()` 触发 `WARN_DOUBLE_CLOCK`），给出 clock loop-update 包住 `__select_fallback_rq()` 的两处 stopper diff，称 TLA+ 模型与两个 QEMU 测试通过。旧 v3 未重发；同日另有 tip-bot 通知 Peter 的 `sched/core: Fix race between set_cpus_allowed_ptr() and CPU hot-plug` 已合入 tip/sched/urgent（见参考链接），本线程讨论的 stopper 侧细节与该合入版本的关系未在邮件中明确说明。

## Maintainer 意见与讨论焦点

- **Peter Zijlstra（sched 维护者）**：此前承认死锁真实并接手 `__select_fallback_rq()` 方案；12-03 质疑「everything is serialized by p->pi_lock, no? Draw me a picture?」后接受 Karl 的 A/B/C/D 模型（12-04 回「Done, thanks!」并对 TLA+ 模型表示赞赏，建议放到 Christian Brauner 的 `linux-formal` 仓库）；今日尚未在缓存中回复 Karl 的新 diff。
- **Sebastian Andrzej Siewior（原 v3 作者）**：12-02 确认 recursive locking 并贴 RT 报告；12-03 为 Peter 的 `__select_fallback_rq()` 版本作测试/反馈（指出 rc5 已有 `!is_migration_disabled(p)` 检查）；今日无新发言。
- **Karl Mehltretter（测试/模型贡献者）**：持续用 lockdep、TLA+ 与 QEMU 验证各版本；指出三处问题（`WARN_DOUBLE_CLOCK`、递归锁、锁后选择的 cpuset fallback 与 double clock），并给出最新通过方案。
- 无明确 NAK；未决点是 stopper 路径的最终写法（clock loop-update 方案 vs 已合入 tip 的版本），以及 push stopper 是否仍需 `is_cpu_allowed()`、缺 HP lock warning 的处置。

## 合入评估

*likelihood=medium*。方向已被维护者接受且已有 `__select_fallback_rq()` 实现进入 tip（见同日 tip-bot 邮件），但 Karl 今日证明「锁后选择」仍存在 cpuset fallback 对离 rq 任务操作与 `WARN_DOUBLE_CLOCK` 两个问题，需要用 clock loop-update 方案修正两处 push stopper；尚无针对该修正的新版本补丁或维护者确认。*blocking_issues*：① push stopper 路径的 `__select_fallback_rq()` 调用需放在 clock loop-update 区间内并移入状态检查之后，尚未见维护者采纳/合入；② 已合入 tip 的 `migration_cpu_stop()` 路径与 stopper 路径的 `__balance_push_cpu_stop()`/`sched_non_preferred_cpu_push_stop()` 改动是否一致、是否需要同步修正未明确；③ 缺 HP lock warning 与 push stopper `is_cpu_allowed()` 疑问未回应。*next_action*：Peter 审核 Karl 的 diff（Cfg13）并合并到 `sched/urgent`，同时决定旧 v3 是否标记 superseded；Karl/Peter 在列表确认与已合入 commit 的差异。

## 效果评估
复测数据（均来自邮件）：此前 Karl 在 arm64 KVM、RT 与 !RT 上让 IRQ/user affinity 变更与 CPU hotplug 竞速，Peter 早期 diff 稳定触发 `possible recursive locking detected`；drop `rq->lock`+重查方案在 RT/!RT 通过。12-04 Karl 的 QEMU 模型（A non-preferred、B offline、C/D balance pass、A 的 stopper 延迟等）5 次全部命中 `Dying CPU not properly vacated!` 且任务留在 offline B；改用 rq lock 后 `__select_fallback_rq()` 3 次运行任务均迁到 C、offline 正常完成。今日 Karl 报告：`Cfg9` 模型仍失败；`Cfg13`（clock loop-update 版本）通过模型与两个 QEMU 测试，另指出 cpuset fallback 可触发 WARN 与 `WARN_DOUBLE_CLOCK`。属正确性修复，无性能数据。

## 我可以参与的点
- **testing**：在真实 CPU hotplug + IRQ affinity/`sched_setaffinity()` 循环下（RT 与 !RT、x86/arm64）复测 Karl 的 clock loop-update diff，确认既无 cpuset fallback WARN、无 recursive locking 也无 `WARN_DOUBLE_CLOCK`，并检查 `__balance_push_cpu_stop()` 路径。
- **review**：核对 `rq_clock_start_loop_update()`/`rq_clock_stop_loop_update()` 包住 `__select_fallback_rq()` 是否满足所有调用者对 rq clock 的假设（包括 cpuset fallback 内部更新 clock 的路径），以及与已合入 tip/sched/urgent 的 Peter 版本在 `migration_cpu_stop()`、`__balance_push_cpu_stop()`、`sched_non_preferred_cpu_push_stop()` 三处的一致性。
- **discussion**：在列表推动明确 push stopper 是否仍需 `is_cpu_allowed()`、缺 HP lock warning 的处置，并请求维护者对 Karl 的 TLA+ 模型与 diff 给出采纳意见。

## 参考链接
- v3 补丁: https://lore.kernel.org/all/20261120171658.Cf9qIU-Y@linutronix.de/
- Peter Zijlstra 改写 diff（被回复消息）: https://lore.kernel.org/all/20261126104049.GC49833@noisy.programming.kicks-ass.net/
- Karl 死锁报告: https://lore.kernel.org/all/20261128172430.69629-1-kmehltretter@gmail.com/
- Sebastian 确认与 lockdep 报告: https://lore.kernel.org/all/20261202141255.mZhPlX_h@linutronix.de/
- Sebastian 补充回复: https://lore.kernel.org/all/20261202142631.s-mB0_rg@linutronix.de/
- Peter Zijlstra 回复（承诺 have a poke）: https://lore.kernel.org/all/20261202144240.GG2668564@noisy.programming.kicks-ass.net/
- Peter 贴出 __select_fallback_rq 改写 diff（前日）: https://lore.kernel.org/all/20261204124434.GT2668804@noisy.programming.kicks-ass.net/
- Karl 今日 TLA+ 模型与 diff: https://lore.kernel.org/all/axOHKopYVUAaHlHk@gmail.com/
- tip-bot commit（同日 `sched/urgent` 合入）: https://lore.kernel.org/all/179646474218.2286038.8827776550214463134.tip-bot2@tip-bot2/
- stable backport: 未获取到
