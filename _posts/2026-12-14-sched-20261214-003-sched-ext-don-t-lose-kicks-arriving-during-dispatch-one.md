---
id: sched-20261214-003
date: '2026-12-14'
subject: 'sched_ext: Don''t lose kicks arriving during dispatch_one()'
subsystem: sched
type: bug
status: under_review
severity: medium
thread_root_msgid: <20261211190756.2674089-1-jpiecuch@google.com>
lore_url: https://lore.kernel.org/all/20261211190756.2674089-1-jpiecuch@google.com/
authors:
- Kuba Piecuch
maintainers_involved: []
current_version: v1
patch_series:
- version: v1
  msgid: <20261211190756.2674089-1-jpiecuch@google.com>
  date: '2026-12-11'
  summary: 4 补丁：放宽 IN_DISPATCH 期间 kick_one_cpu donor 类过滤、拆出 __dispatch_one()、以 DISPATCH_KICKED/PREEMPTED
    让 dispatch 重跑 pick、新增 dispatch_kick 自测
  review_outcome: 12-12 无 review；12-14 zhidao su 追问 RETRY_TASK 上界与 SCHED_CORE A→B→A
    误清 slice，作者未回复
upstream_commit: null
fixes_commit: 81aae789181b
merged_branch: null
merge_assessment:
  likelihood: medium
  blocking_issues:
  - RETRY_TASK 重试是否会被远程 kick 无界重新 arm 需澄清或加约束
  - SCHED_CORE A→B→A 下 per-rq SCX_RQ_DISPATCH_PREEMPTED 与 prev_stale() 交互需澄清
  - 缺 sched_ext 维护者 review
  next_action: Kuba 回复 zhidao 的两问（必要时为 RETRY_TASK 加保护、按 task 区分 preempted），并推动 Tejun
    等评审系列
contribution_opportunities:
- kind: review
  description: 核对 RETRY_TASK 路径是否受 SCX_DSP_MAX_LOOPS/need_resched 约束，远程 kick 连续置位是否可致关中断下长循环
- kind: testing
  description: 在 SCHED_CORE+SMT 环境构造 A→B→A 换手验证是否误清 A slice 并回帖最小 trace
- kind: testing
  description: 为 dispatch_kick 增加高频远程 kick 压力场景，观察重试次数与最大关中断时间
- kind: discussion
  description: 请作者说明 DISPATCH_PREEMPTED 是否应改为 per-task 或记录 donor task
generated_at: '2026-12-14T23:59:00+08:00'
source_email_count: 2
related_articles:
- sched-20261212-005
tags:
- sched_ext
title: 'sched_ext: Don''t lose kicks arriving during dispatch_one()'
layout: article
---

## TL;DR

本文为增量更新，完整脉络见下。

- <a class="article-ref" href="/lkm/2026/12/12/sched-20261212-005-sched-ext-don-t-lose-kicks-arriving-during-dispatch-one.html">sched-20261212-005</a>：Kuba Piecuch 发出 4 补丁系列（目标 `sched_ext/for-7.4-fixes`）修 `dispatch_one()` 在释放 `rq->lock` 期间丢失 kick 的三类故障：`SCX_KICK_IDLE`/普通 kick 让任务永久滞留在非本地 DSQ、`SCX_KICK_PREEMPT[_LAZY]` 被 keep-last/`scx_rescue_keep()` 抵消、`SCX_KICK_WAIT` 让 waiter 等到 @prev slice 耗尽才运行。方案是用 `SCX_RQ_IN_DISPATCH` 放宽 `kick_one_cpu()` 对高优先级 donor 的过滤、把 `dispatch_one()` 拆出 `__dispatch_one()` 以便管理 flag、新增 `SCX_RQ_DISPATCH_KICKED`/`SCX_RQ_DISPATCH_PREEMPTED` 在 kick 到来时以 `SCX_DSP_RETRY` 重跑 pick，并带 `dispatch_kick` 自测（4 个场景，无 patch 3 时 `SCX_KICK_IDLE trial 0: victim stranded (enq=1)` 失败）。补丁 1/3 带 `Fixes:` 与 `Cc: stable`；v1 刚发出，暂无 review。
- sched-20261214（今天）：**zhidao su（Xiaomi）对 patch 3/4 发出两封追问**——① `RETRY_TASK` 在关中断下重启 `__pick_next_task()`，每轮重置 `SCX_DSP_MAX_LOOPS` 的循环上限只覆盖 dispatch 循环；他质疑远程 kick 每次重新 arm 是否会让 `RETRY_TASK` 无法结束（是否「by construction」有界？）；② 在 `SCHED_CORE` 下 `dispatch_core_pick()` 在 `IN_DISPATCH` 置位时提前退出，另一 CPU 可在首个 dispatch 释放锁期间经 A→B→A 拿到同一 rq，B 上的 kick 设置 per-rq 的 `PREEMPTED`，首个 dispatch 恢复时 `prev_stale()` 只看到 A == donor 并把 A 的 slice 清零——他未能构造出 A 在该时点 queued 的场景，请作者说明是否遗漏了什么。本日无 Kuba 回复。

## 背景与问题

`dispatch_one()` 可能在执行过程中释放 `rq->lock`：例如从远端 runqueue 拉任务，或处理 ecaps sync。若 kick 恰好在这段锁空窗到达，`kick_one_cpu()`/`kick_one_cpu_if_idle()` 只是调用 `resched_curr()`/`scx_resched_curr_lazy()` 给 `rq->curr` 置 need_resched，但可能丢失：

1. **更高优先级 donor 挡住 kick（patch 1）**：在 `__schedule()` 中，`pick_next_task()` 与 `dispatch_one()` 期间 `rq->donor` 仍指向即将切出的 @prev 任务，`__schedule()` 要等 `pick_next_task()` 返回后才调用 `rq_set_donor()`。若 `dispatch_one()` 在切出更高调度类任务或 `ext_server_pick_task()` 期间释放 `rq->lock`，`kick_one_cpu()` 看到 `sched_class_above(rq->donor->sched_class, &ext_sched_class)`，丢弃普通 kick、`SCX_KICK_PREEMPT[_LAZY]` 与 `SCX_KICK_WAIT`；而 `kick_one_cpu_if_idle()` 因 `can_skip_idle_kick()` 检查 `SCX_RQ_IN_DISPATCH` 仍允许 idle kick。`Fixes: a9c1fbbd6dad ("sched_ext: Don't kick CPUs running higher classes")`，`Cc: stable # v6.19+`。
2. **非 core-sched 路径无重跑机制（patch 3）**：`dispatch_pick()` 在 `dispatch_one()` 释放锁后不会重启选择；`pick_next_task()` 返回后 `__schedule()` 清除 @prev 的 need_resched，把 kick 抹掉。后果按类型：`SCX_KICK_IDLE`/plain kick 在 `dispatch_one()` 返回 `SCX_DSP_NONE` 且 CPU 进入 idle 时跳过重跑 `ops.dispatch()`（idle→idle re-pick 不触发 `ops.update_idle(cpu, true)`），非本地 DSQ 上的任务滞留直到 watchdog abort；`SCX_KICK_PREEMPT[_LAZY]` 在 keep-last 路径 refill @prev 归零 slice 或 `scx_rescue_keep()` 恢复 rescuee 剩余 slice 时被抵消；`SCX_KICK_WAIT` 在 `SCX_DSP_PREV` 时 `put_prev_task_scx()` 不运行，`kick_one_cpu()` 快照的已 bump `rq->scx.kick_sync` 使 `kick_sync_wait_bal_cb()` 等到 @prev slice 过期。`Fixes: 81aae789181b ("sched_ext: Implement scx_bpf_kick_cpu() and task preemption support")`，`Cc: stable # v6.12+`。

今天 zhidao su 的追加关注点是 patch 3 新增的 `SCX_DSP_RETRY`/`SCX_RQ_DISPATCH_PREEMPTED` 机制在两类极端场景下是否安全：**`RETRY_TASK` 重试循环是否会被远程 kick 无界重新 arm**（`SCX_DSP_MAX_LOOPS` 每次调用 `__pick_next_task()` 都会重置，且只约束 dispatch 循环，中断关闭下持续重试可能造成长延迟），以及 **core scheduling 下 per-rq 的 `IN_DISPATCH`/`DISPATCH_PREEMPTED` 标志与 per-task slice 清零的错配**（A→B→A 换手时可能误清 A 的 slice）。

## 技术方案

4 补丁（`kernel/sched/ext/ext.c`、`kernel/sched/sched.h` 及 selftests；+969/−35，基于 `0919f8bea37e7e354b342c2dff52dd8f5b958d6a`）：

1. **`sched_ext: Allow kick_one_cpu() during dispatch_one() regardless of donor class`**：把 `kick_one_cpu()` 中 `kickable` 的类判断从 `!sched_class_above(cur_class, &ext_sched_class)` 放宽为 `!sched_class_above(...) || (rq->scx.flags & SCX_RQ_IN_DISPATCH)`，并更新注释解释：`SCX_RQ_IN_DISPATCH` 置位时 `rq->donor` 仍指向即将切出的高类任务，而 SCX 正在为下一次 pick 主动 dispatch；`cur_class == &ext_sched_class` 的 slice 清零与 `kick_sync` 等待仍保持原门槛，不会误动即将离开的高类 donor。
2. **`sched_ext: Factor out __dispatch_one() from dispatch_one()`**：把 `dispatch_one()` 拆成 `__dispatch_one()`（计算并直接返回 `scx_dsp_verdict`）与 `dispatch_one()` 包装（负责置/清 `SCX_RQ_IN_DISPATCH`、post-dispatch IMMED reenqueue 检查），去掉 `has_tasks` label 与重复的 flag 清理退出路径；无功能变化，便于 patch 3 加 flag。
3. **`sched_ext: Don't lose kicks arriving during dispatch_one()`**：在 `enum scx_rq_flags` 新增 `SCX_RQ_DISPATCH_KICKED`、`SCX_RQ_DISPATCH_PREEMPTED`；`dispatch_one()` 入口与出口清两个 flag；`kick_one_cpu()`/`kick_one_cpu_if_idle()` 在 `SCX_RQ_IN_DISPATCH` 置位时设 `SCX_RQ_DISPATCH_KICKED`，`kick_one_cpu()` 在 `SCX_KICK_PREEMPT[_LAZY]` 成功清零 `rq->donor->scx.slice` 后再设 `SCX_RQ_DISPATCH_PREEMPTED`；`__dispatch_one()` 若 `scx_dispatch_sched()` 返回 `SCX_DSP_NONE` 且 `SCX_RQ_DISPATCH_KICKED` 置位，则在 keep-last/`scx_rescue_keep()` 之前返回 `SCX_DSP_RETRY`；`dispatch_one()` 若 `verdict != SCX_DSP_LOCAL && verdict != SCX_DSP_RETRY` 且 `SCX_RQ_DISPATCH_KICKED` 置位，则把 verdict 覆盖为 `SCX_DSP_RETRY`（若原为 `SCX_DSP_PREV` 且 `SCX_RQ_DISPATCH_PREEMPTED` 置位，先 `scx_set_task_slice(prev, 0)` 清掉 keep-last 的陈旧 refill；未置位时保留 @prev slice 以不损伤非抢占/被拒的 kick）。`SCX_DSP_RETRY` 会跳过 keep-last 与 `scx_rescue_keep()`，并让 `do_pick_task_scx()` 在 slice refill 前返回 `RETRY_TASK`，与 `rq_modified_above()`/`dispatch_core_pick()` 锁释放后重跑的行为一致。
4. **`selftests/sched_ext: Add dispatch_kick test for kicks during dispatch_one()`**：新增 `dispatch_kick.bpf.c`（295 行）与 `dispatch_kick.c`（601 行），用 `SCX_KICK_IDLE`（idle target 返回 `SCX_DSP_NONE` 时要让 victim 运行而不是滞留）、`SCX_KICK_PREEMPT` keep-last（不 refill spinner slice）、`SCX_KICK_PREEMPT` refill（`ops.dispatch()` 在远端 pull 失败后 `scx_bpf_task_set_slice()` refill spinner，验证 `dispatch_one()` 清掉 stale refill）、`SCX_KICK_WAIT`（spinner slice 500 ms、非抢占 `SCX_KICK_WAIT` 在锁空窗到达，验证 waiter 及时解除阻塞且 spinner slice 不变）四个场景；用 `ops.dequeue()` 持有远端 rq lock 构造确定性锁空窗，SEC("syscall") 程序触发 `ops.dispatch()` 拉远端任务。作者声明补丁在 AI coding assistant 帮助下编写、已人工 review 并验证测试运行结果。

**今天 zhidao su 对 patch 3 的两点追问（尚无作者答复/改动）**：

- **`RETRY_TASK` 循环是否有界**：`RETRY_TASK` 会以关中断状态重启 `__pick_next_task()`；`SCX_DSP_MAX_LOOPS` 在每次调用时被重置、且只覆盖 dispatch 循环，其 break 才是让循环结束的关键；`prev_stale` 也会在放锁重试时触发，因此按构造看似没问题，但他不确定「每次远程 kick 都重新 arm 它」是否会导致循环无法结束。
- **SCHED_CORE A→B→A 竞态**：`SCX_RQ_DISPATCH_KICKED`/`SCX_RQ_DISPATCH_PREEMPTED` 是 per-rq 的、抢占是 per-task 的；`SCHED_CORE` 下 `dispatch_core_pick()` 在 `IN_DISPATCH` 置位时提前退出，因此首个 dispatch 释放锁期间另一 CPU 可经 CPU B 再回到 A；B 上的 kick 置 `PREEMPTED`，首个 dispatch 恢复时 `prev_stale()` 只看到 A == donor 就把 A 的 slice 清零。zhidao 表示该场景还要求 A 此时 queued，他未能构造出来，请作者确认是否遗漏了什么。

## 版本演进与当前进展

*current_version: v1（2026-12-11，`<20261211190756.2674089-1-jpiecuch@google.com>`，4 补丁）*。

- v1（2026-12-11）：4 补丁发出（3 个修复 + `dispatch_kick` 自测），目标 `sched_ext/for-7.4-fixes`；patch 1/3 带 `Fixes:` 与 `Cc: stable`。12-12 无 review。
- **2026-12-14（今天）**：zhidao su 在 patch 3/4 线程连发两封追问（`RETRY_TASK` 重试上界与 SCHED_CORE 下 per-rq flag 误清 A slice 的场景），无作者回复、无新版本。

## Maintainer 意见与讨论焦点

- **zhidao su（Xiaomi，社区 reviewer）**：今天两问——① 关中断的 `RETRY_TASK` 重试是否会因远程 kick 反复重新 arm 而失去上界（`SCX_DSP_MAX_LOOPS` 每轮重置且只约束 dispatch 循环）；② `SCHED_CORE` 下 `dispatch_core_pick()` 提前退出导致 A→B→A 换手、per-rq `PREEMPTED` 标志在首个 dispatch 恢复时让 `prev_stale()` 误把 A 的 slice 清零（需 A queued，未能构造）。两问均为代码/时序论证，未给复现。
- **Kuba Piecuch（作者）**：本日缓存无回复；需说明 `RETRY_TASK` 的有界性（或补上重试上限）并澄清 `DISPATCH_PREEMPTED`/`prev_stale()` 在 core-sched 换手下的语义。
- **sched_ext 维护者（Tejun Heo 等）**：本日缓存无表态。
- 无 NAK；未决焦点集中在 patch 3 的 `SCX_DSP_RETRY` 循环上界与 core-sched 并发正确性，其余 patch 1/2/4 尚无异议。

## 合入评估

*likelihood=medium*。系列针对 `dispatch_one()` 锁空窗丢 kick 的三类真实故障，逐类给出修复并附带确定性自测，patch 1/3 带 `Fixes:` 与 `Cc: stable`，目标是 `sched_ext/for-7.4-fixes`，方向清晰；但 v1 尚无维护者 review，今天新增的两问触及 patch 3 的核心重试机制（`RETRY_TASK` 是否可被远程 kick 无界重启）与 core-sched 并发（per-rq flag 误清 donor slice），在作者解释或调整之前难以判断是否有实质缺陷。*blocking_issues*：① `RETRY_TASK` 重试上界需澄清或加约束；② SCHED_CORE A→B→A 下 `SCX_RQ_DISPATCH_PREEMPTED` 与 `prev_stale()` 的交互需澄清；③ 缺 sched_ext 维护者 review。*next_action*：Kuba 回复 zhidao 的两问（必要时在 patch 3 增加重试保护或按 cpu/task 区分标志），并推动 Tejun 等维护者评审 4 补丁系列。

## 效果评估

本日无新增性能数据。系列自带的验证是 `dispatch_kick` 自测：无 patch 3 时 `SCX_KICK_IDLE trial 0: victim stranded (enq=1)` 失败，打补丁后 4 个场景通过（功能性验证，未给出延迟/吞吐数字）。zhidao 的两问为静态推理，无实测数据。

## 我可以参与的点

- **review**：核对 patch 3 中 `RETRY_TASK` 路径：`__pick_next_task()`→`do_pick_task_scx()` 的重试是否受 `SCX_DSP_MAX_LOOPS` 或 `resched_curr()`/need_resched 约束，远程 kick 连续置 `SCX_RQ_DISPATCH_KICKED` 是否可能让循环在中断关闭下持续。
- **testing**：在 `SCHED_CORE` + SMT 环境构造 A→B→A 换手（两 CPU 共享 core、远端 rq lock 空窗注入），验证 B 上 kick 是否会让首个 dispatch 误清 A 的 slice，并回帖最小 trace。
- **testing**：为 `dispatch_kick` 增加高频率远程 kick（kworker/定时器反复 `scx_bpf_kick_cpu`）压力场景，观察 `RETRY_TASK` 重试次数与最大关中断时长。
- **discussion**：在列表请作者说明 `SCX_RQ_DISPATCH_PREEMPTED` 是否应改为 per-task（或额外记录 preempted task/donor），以在 core-sched 换手时避免误清。

## 参考链接

- zhidao su 对 RETRY_TASK 上界的追问（今天）: https://lore.kernel.org/all/179723120443.522020.10915761772873148377@mi-HP-ProDesk-680-G6-PCI-Microtower-PC/
- zhidao su 对 SCHED_CORE A→B→A 的追问（今天）: https://lore.kernel.org/all/179723147462.531893.14847924743414551470@mi-HP-ProDesk-680-G6-PCI-Microtower-PC/
- v1 cover（4 补丁）: https://lore.kernel.org/all/20261211190756.2674089-1-jpiecuch@google.com/
- v1 patch 3/4（被回复）: https://lore.kernel.org/all/20261211190756.2674089-4-jpiecuch@google.com/
- tip-bot commit / stable backport: 未获取到
