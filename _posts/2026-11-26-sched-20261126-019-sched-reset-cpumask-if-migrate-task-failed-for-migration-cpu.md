---
id: sched-20261126-019
date: '2026-11-26'
subject: 'sched: Reset cpumask if __migrate_task() failed for migration_cpu_stop()'
subsystem: sched
type: fix
status: under_review
severity: medium
thread_root_msgid: <20261120171658.Cf9qIU-Y@linutronix.de>
lore_url: https://lore.kernel.org/all/20261126104049.GC49833@noisy.programming.kicks-ass.net/
authors:
- Sebastian Andrzej Siewior
maintainers_involved:
- Peter Zijlstra
current_version: v3
patch_series:
- version: v3
  msgid: <20261120171658.Cf9qIU-Y@linutronix.de>
  date: '2026-11-20'
  summary: __migrate_task() 失败时用 do_set_cpus_allowed() 将任务 mask 重置为当前 rq
  review_outcome: Karl 复测 syzbot 警告消失但有 WARN_DOUBLE_CLOCK；Peter 11-26 提议删 __migrate_task()
    统一走 select_fallback_rq() 并质疑静默改 mask
upstream_commit: null
fixes_commit: null
merged_branch: null
merge_assessment:
  likelihood: medium
  blocking_issues:
  - 修法方向未定（局部 cpumask 重置 vs 统一 select_fallback_rq()）
  - v3 存在 WARN_DOUBLE_CLOCK 回归
  - ___migrate_enable() 是否应 WARN 未决
  next_action: 作者发 v4 回应 Peter 的统一路由方案并修 double clock；Peter 给出最终意见
contribution_opportunities:
- kind: testing
  description: 在 PREEMPT_RT + syzbot 配置下复跑复现路径，验证 v4 同时消除 syzbot 警告与 WARN_DOUBLE_CLOCK
- kind: review
  description: 审阅统一走 select_fallback_rq() 对 balance_push/non_preferred_cpu_push 路径的
    mask 语义变化
- kind: discussion
  description: 讨论 ___migrate_enable() 是否应 WARN 及 irq_thread_check_affinity() 是否需持
    hotplug 锁
generated_at: '2026-11-26T23:55:00+08:00'
source_email_count: 3
related_articles:
- sched-20261121-002
tags:
- affinity
- topology
- arm64
title: 'sched: Reset cpumask if __migrate_task() failed for migration_cpu_stop()'
layout: article
---

## TL;DR

本文为增量更新，完整脉络见下。

- <a class="article-ref" href="/lkm/2026/11/21/sched-20261121-002-sched-reset-cpumask-if-migrate-task-failed-for-migration-cpu.html">sched-20261121-002</a>：Sebastian Andrzej Siewior 发 v3 修 syzbot 报的竞态——IRQ 亲和性变更与 CPU hotplug 并发时，`affine_move_task()` 里 `__migrate_task()` 因目标 CPU 下线而失败，任务停在当前 rq 但 `cpus_mask` 仍指向旧 mask，后续 `migrate_enable()` 因 `migration_pending` 为 NULL 触发出错。补丁在 `__migrate_task()` 失败时用 `do_set_cpus_allowed()` 把任务 mask 重置为当前所在 rq；Karl Mehltretter 复测确认 syzbot 警告消失，但发现该路径二次更新 rq clock 触发 `WARN_DOUBLE_CLOCK`，说明 v3 仍需改进。
- sched-20261126（今天）：**Peter Zijlstra 与 Sebastian 在原线程继续深入分析**——Peter 追问是哪种交错、并质疑「静默更新 cpumask」是否合适（「People could be surprised the cpumask isn't what they set -- then again, perhaps such people should disable hotplug when changing affinity?」）；Sebastian 还原时序（`irq_thread_check_affinity()` → CPU hotplug unplug → 返回时 mask 已被「砍坏」→ `migrate_disable()`/`schedule()`/`migrate_enable()`），指出 `__set_cpus_allowed_ptr_locked()` 末尾的 `dest_cpu = cpumask_any_and_distribute(cpu_valid_mask, ctx->new_mask)` 因 CPU 已在线而不会返回 `-EINVAL`，「所以 CPU 又回来了」，并认同「不持 CPU hotplug 锁的人都会碰上此问题」、IRQ 线程视角下因为之后还会有一次对齐更新所以无碍，认为该 fixup「像 `select_fallback_rq()` 但没有 printk」。Peter 随后（傍晚）指出若 CPU 下线后又被快速上电，`migrate_enable()` 会静默失败、认为 `___migrate_enable()` 应该 WARN；又指出 `__balance_push_cpu_stop()` 与 `sched_non_preferred_cpu_push_stop()` 同样使用 `__migrate_task()`，并给出一个替代 diff：**删掉 `__migrate_task()`，让这些路径统一走 `select_fallback_rq()`**（代价是 `select_fallback_rq()` 会设「最宽的 mask」而非仅设某颗 CPU）。v4 尚未发出。

## 背景与问题

（承接 <a class="article-ref" href="/lkm/2026/11/21/sched-20261121-002-sched-reset-cpumask-if-migrate-task-failed-for-migration-cpu.html">sched-20261121-002</a>）IRQ 亲和性被改后，IRQ core 置 `IRQTF_AFFINITY` 并唤醒中断线程去 `set_cpus_allowed_ptr()` 更新 mask。CPU 已验证 online，但无保证它在 `affine_move_task()` 迁移期间保持 online——迁移走 stopper/`migration_cpu_stop()`，任务暂停时若 CPU 下线，`is_cpu_allowed()` 拒绝导致 `__migrate_task()` 返回当前 rq（与 `cpus_mask` 不匹配）。此后 `migrate_disable()`→`schedule()` 改 `cpus_ptr`，`migrate_enable()` 期望 `migration_pending` 非 NULL 却实际为 NULL。syzbot 报告触发（`WARN_ON_ONCE(!pending)`），Karl 在 PREEMPT_RT + syzbot config 下复现过 `kernel BUG at kernel/sched/core.c:3642!`（`select_fallback_rq()`）导致的 panic。

今日的演进是：Sebastian 把交错时序说清楚，Peter 提出更彻底的替代修法（统一走 `select_fallback_rq()`）以及对 `___migrate_enable()` 静默失败的担忧。

## 技术方案

（承接 v3 原方案）v3：在 `__migrate_task()` 失败时用 `do_set_cpus_allowed()` 把任务 CPU mask 重置为它当前所在的 runqueue（而非仅改 `cpus_mask` 字段），并删掉原注释；作者说明 IRQ 线程场景下 CPU 下线后本身还有一次更新，故无需 `cpus_read_lock()` 阻塞 hotplug。

今日讨论出的关键事实与替代方案：

- **时序（Sebastian 澄清）**：属于「CPU-A 上 `irq_thread_check_affinity()` 调用 `set_cpus_allowed_ptr(cpu-B)` 的同时 CPU 被热插拔下线」的交错——`irq_thread_check_affinity()` 返回时 mask 已被改坏；随后 `irq_forced_thread_fn()` 里 `migrate_disable(); schedule(); migrate_disable_switch(); ... migrate_enable();`。注意目标 CPU 当时不在 online_mask，已在 `is_cpu_allowed()` 被拒；但 `__set_cpus_allowed_ptr_locked()` 末尾检查 `dest_cpu = cpumask_any_and_distribute(cpu_valid_mask, ctx->new_mask); if (dest_cpu >= nr_cpu_ids) { ret = -EINVAL; goto out; }` 因 CPU 已回来而不会走 `-EINVAL` 出口。
- **Peter 的担忧**：
  - 该路径「静默更新 mask」会让用户惊讶（尽管修改亲和性的人或许本就该禁用热插拔）；
  - 若 CPU 下线后又被快速上电，则 `migrate_enable()` 会静默失败，认为 `___migrate_enable()` 应对此 WARN；
  - `select_fallback_rq()` 的 printk 被 `p->mm` 门控，kthread 通常打不出日志；而且 `select_fallback_rq()` 的 fixup 是设置「最宽的 mask」，与本补丁只设某颗 CPU 不同；
  - `__balance_push_cpu_stop()` 与 `sched_non_preferred_cpu_push_stop()` 也使用 `__migrate_task()`，两者都会把它送进 `select_fallback_rq()`。
- **Peter 的替代 diff（今日提出）**：删掉 `__migrate_task()`，把 `migration_cpu_stop()`、`__balance_push_cpu_stop()`、`sched_non_preferred_cpu_push_stop()` 等路径统一改为走 `select_fallback_rq()`（即「Does something like so make sense? That routes them all through select_fallback_rq()」），这样一处修好所有调用者。

## 版本演进与当前进展

*current_version: v3（2026-11-20 线程，`<20261120171658.Cf9qIU-Y@linutronix.de>` 为 v3 提交，Sebastian Andrzej Siewior）*。

- v1/v2 → v3（11-21）：`__migrate_task()` 失败时用 `do_set_cpus_allowed()` 重置 mask；Karl 发现 `WARN_DOUBLE_CLOCK` 需改进。
- 11-26（今天）：Peter 与 Sebastian 澄清交错与 `__set_cpus_allowed_ptr_locked()` 行为；Peter 提出删 `__migrate_task()` 统一走 `select_fallback_rq()` 的方案，并建议 `___migrate_enable()` 加 WARN。作者尚未发 v4。

## Maintainer 意见与讨论焦点

- **Peter Zijlstra（sched 维护者）**：
  - 认可问题存在（路径分析正确），但对「静默更新/裁剪 cpumask」有保留；
  - 指出 `dest_cpu = cpumask_any_and_distribute(...)` 的 `-EINVAL` 出口因 CPU 迅速回来而不会走到；
  - 认为若恰好命中该条件，`migrate_enable()` 会静默失败，`___migrate_enable()` 应 WARN；
  - 指当前 fixup 与 `select_fallback_rq()` 不一致（后者设最宽 mask、且 printk 受 `p->mm` 门控导致 kthread 看不到日志），建议统一把 `__migrate_task()` 的调用者路由到 `select_fallback_rq()`。
- **Sebastian Andrzej Siewior（作者）**：
  - 还原时序：是场景 B、且 CPU-A = CPU-C；`is_cpu_allowed()` 先前拒绝过；`__set_cpus_allowed_ptr_locked()` 末尾会因 CPU 回来而走出该路径；
  - 认同「不持热插拔锁都有此问题」，但认为 IRQ 线程场景下 CPU 下线后还会有一次对齐更新，因此可以接受；直言当前 fixup「像是没有 printk 的 `select_fallback_rq()`」，并说「Use the HP-lock if it is needed.」。
- 未决/分歧：是保留 v3 的局部 `do_set_cpus_allowed()` fixup，还是采纳 Peter 的「统一走 `select_fallback_rq()`」（mask 语义不同）；`___migrate_enable()` 是否加 WARN；`WARN_DOUBLE_CLOCK` 尚未处理。

## 合入评估

*likelihood=medium*。问题确认存在且 v3 方案可修，但维护者 Peter 正在推动更彻底的替代方案（统一 `select_fallback_rq()`）并质疑「静默改 mask」的语义，原 v3 还遗留 `WARN_DOUBLE_CLOCK`；需作者发 v4 回应后再评估。

*blocking_issues*：① 修法方向未定（局部 cpumask 重置 vs 统一 `select_fallback_rq()`）；② v3 存在 `WARN_DOUBLE_CLOCK` 回归；③ `___migrate_enable()` 是否应 WARN 未决。

*next_action*：作者发 v4——按 Peter 的 diff 评估统一路由到 `select_fallback_rq()` 或说明保留原方案的语义差异（并修复 double clock、处理 WARN）；Peter 给出最终意见。

## 效果评估

- Karl Mehltretter（11-21）复测：v3 下 syzbot 告警消失，但命中 `WARN_DOUBLE_CLOCK`（rq clock 二次更新）；未提供新性能数据。今日无新测试数据。

## 我可以参与的点

- **testing**：在 PREEMPT_RT + syzbot 配置下复跑 Karl 的复现路径，验证 v4 是否同时消除 syzbot 警告与 `WARN_DOUBLE_CLOCK`。
- **review**：审阅「删 `__migrate_task()`、统一走 `select_fallback_rq()`」对 `__balance_push_cpu_stop()`、`sched_non_preferred_cpu_push_stop()` 的影响（mask 由「单 CPU」变为「最宽 mask」的语义差异、热插拔期间行为）。
- **discussion**：就 `___migrate_enable()` 是否应 WARN、以及 `irq_thread_check_affinity()` 是否需要持 CPU hotplug 锁给出意见。

## 参考链接

- Peter 首次追问: https://lore.kernel.org/all/20261125172018.GD2668564@noisy.programming.kicks-ass.net/
- Sebastian 的时序澄清: https://lore.kernel.org/all/20261125193735.qrxCdHTx@linutronix.de/
- Peter 的替代 diff: https://lore.kernel.org/all/20261126104049.GC49833@noisy.programming.kicks-ass.net/
- 前一日文章: <a class="article-ref" href="/lkm/2026/11/21/sched-20261121-002-sched-reset-cpumask-if-migrate-task-failed-for-migration-cpu.html">sched-20261121-002</a>
