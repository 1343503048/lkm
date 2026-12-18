---
id: sched-20261216-012
date: '2026-12-16'
subject: 'sched_ext: Don''t lose kicks arriving during dispatch_one()'
subsystem: sched
type: bug
status: under_review
severity: medium
thread_root_msgid: <20261211190756.2674089-1-jpiecuch@google.com>
lore_url: https://lore.kernel.org/all/20261211190756.2674089-1-jpiecuch@google.com/
authors:
- Kuba Piecuch
maintainers_involved:
- Tejun Heo
current_version: v1
patch_series:
- version: v1
  msgid: <20261211190756.2674089-1-jpiecuch@google.com>
  date: '2026-12-12'
  summary: 4 补丁：SCX_RQ_IN_DISPATCH 下放宽 kick_one_cpu 高类过滤；拆出 __dispatch_one；新增 DISPATCH_KICKED/PREEMPTED
    flag 并以 SCX_DSP_RETRY 重跑；dispatch_kick selftest
  review_outcome: 12-16 Tejun Heo 回复建议改为在 kick 处用 scx_resched_curr_deferred() 延迟重调度，并在
    do_pick_task_scx() 中 deferred resched 挂起时跳过 refill，而不是重启 pick/新增重跑 flag；待作者回应
upstream_commit: null
fixes_commit: a9c1fbbd6dad
merged_branch: null
merge_assessment:
  likelihood: medium
  blocking_issues:
  - 作者需回应并可能按 Tejun 的 kick 侧 deferred resched 方案重写补丁
  - patch 1 放宽 kick_one_cpu 高类 donor 检查的语义仍待确认
  - core-sched 路径与 dispatch_kick selftest 需按新方案重跑
  next_action: 作者评估 Tejun 方案，发 v2 简化设计并补测试
contribution_opportunities:
- kind: testing
  description: 按 kick 侧方案在 core-sched 开/关与 keep-last/rescue/ecaps 配置下跑 kick 丢失复现测试
- kind: review
  description: 审 scx_resched_curr_deferred 调用时机与 do_pick_task_scx 跳过 refill 对 slice
    语义影响
- kind: discussion
  description: 比较 kick 侧方案与 pick 重跑方案对 PREEMPT/KICK_WAIT 的语义差异
generated_at: '2026-12-16T23:59:00+08:00'
source_email_count: 1
related_articles:
- sched-20261212-005
tags:
- sched_ext
title: 'sched_ext: Don''t lose kicks arriving during dispatch_one()'
layout: article
---

## TL;DR
Kuba Piecuch 发出 4 补丁系列（目标 `sched_ext/for-7.4-fixes`）修 `dispatch_one()` 在释放 `rq->lock` 期间丢失 kick 的三类故障：`SCX_KICK_IDLE`/普通 kick 让任务永久滞留在非本地 DSQ、`SCX_KICK_PREEMPT[_LAZY]` 被 keep-last/`scx_rescue_keep()` 抵消、`SCX_KICK_WAIT` 让 waiter 等到 @prev slice 耗尽才运行。方案是用 `SCX_RQ_IN_DISPATCH` 放宽 `kick_one_cpu()` 对高优先级 donor 的过滤、把 `dispatch_one()` 拆出 `__dispatch_one()` 以便管理 flag、新增 `SCX_RQ_DISPATCH_KICKED`/`SCX_RQ_DISPATCH_PREEMPTED` 在 kick 到来时以 `SCX_DSP_RETRY` 重跑 pick，并带 `dispatch_kick` 自测（4 个场景，无 patch 3 时 `SCX_KICK_IDLE trial 0: victim stranded (enq=1)` 失败）。补丁 1/3 带 `Fixes:` 与 `Cc: stable`；v1 刚发出，暂无 review。
- <a class="article-ref" href="/lkm/2026/12/16/sched-20261216-012-sched-ext-don-t-lose-kicks-arriving-during-dispatch-one.html">sched-20261216-012</a>（今天）：Tejun Heo 回复作者提出更简单的修法：问题应在 kick 处修正而不是重启 pick。`kick_one_cpu()`/`kick_one_cpu_if_idle()` 已持有目标 rq lock，能判断目标是否处于 dispatch，可在 `SCX_RQ_IN_DISPATCH` 置位时用 `scx_resched_curr_deferred()` 代替 `resched_curr()`，让 irq_work 在当前 pick 完成后触发新的完整调度周期；对于 `SCX_KICK_PREEMPT[_LAZY]`，kicker 已把目标 slice 清零，剩余问题只是进行中的 pick 会重新 refill，可在 `do_pick_task_scx()` 中检测 deferred resched 挂起并跳过 refill。

## 背景与问题
`dispatch_one()` 可能在执行过程中释放 `rq->lock`：例如从远端 runqueue 拉任务，或处理 ecaps sync。若 kick 恰好在这段锁空窗到达，`kick_one_cpu()`/`kick_one_cpu_if_idle()` 只是调用 `resched_curr()`/`scx_resched_curr_lazy()` 给 `rq->curr` 置 need_resched，但可能丢失：

1. **更高优先级 donor 挡住 kick（patch 1）**：在 `__schedule()` 中，`pick_next_task()` 与 `dispatch_one()` 期间 `rq->donor` 仍指向即将切出的 @prev 任务，`__schedule()` 要等 `pick_next_task()` 返回后才调用 `rq_set_donor()`。若 `dispatch_one()` 在切出更高调度类任务或 `ext_server_pick_task()` 期间释放 `rq->lock`，`kick_one_cpu()` 看到 `sched_class_above(rq->donor->sched_class, &ext_sched_class)`，丢弃普通 kick、`SCX_KICK_PREEMPT[_LAZY]` 与 `SCX_KICK_WAIT`；而 `kick_one_cpu_if_idle()` 因 `can_skip_idle_kick()` 检查 `SCX_RQ_IN_DISPATCH` 仍允许 idle kick。`Fixes: a9c1fbbd6dad ("sched_ext: Don't kick CPUs running higher classes")`，`Cc: stable # v6.19+`。
2. **非 core-sched 路径无重跑机制（patch 3）**：`dispatch_pick()` 在 `dispatch_one()` 释放锁后不会重启选择；`pick_next_task()` 返回后 `__schedule()` 清除 @prev 的 need_resched，把 kick 抹掉。后果按类型：`SCX_KICK_IDLE`/plain kick 在 `dispatch_one()` 返回 `SCX_DSP_NONE` 且 CPU 进入 idle 时跳过重跑 `ops.dispatch()`（idle→idle re-pick 不触发 `ops.update_idle(cpu, true)`），非本地 DSQ 上的任务滞留直到 watchdog abort；`SCX_KICK_PREEMPT[_LAZY]` 在 keep-last 路径 refill @prev 归零 slice 或 `scx_rescue_keep()` 恢复 rescuee 剩余 slice 时被抵消；`SCX_KICK_WAIT` 在 `SCX_DSP_PREV` 时 `put_prev_task_scx()` 不运行，`kick_one_cpu()` 快照的已 bump `rq->scx.kick_sync` 使 `kick_sync_wait_bal_cb()` 等到 @prev slice 过期。`Fixes: 81aae789181b ("sched_ext: Implement scx_bpf_kick_cpu() and task preemption support")`，`Cc: stable # v6.12+`。

### 2026-12-16 更新
系列 v1 刚发出无 review；Tejun 认可该问题，但建议把修复重心从「重启 pick/新增重跑 flag」移到 kick 路径本身，以简化实现。

## 技术方案
4 补丁（`kernel/sched/ext/ext.c`、`kernel/sched/sched.h` 及 selftests；+969/−35，基于 `0919f8bea37e7e354b342c2dff52dd8f5b958d6a`）：

1. **`sched_ext: Allow kick_one_cpu() during dispatch_one() regardless of donor class`**：把 `kick_one_cpu()` 中 `kickable` 的类判断从 `!sched_class_above(cur_class, &ext_sched_class)` 放宽为 `!sched_class_above(...) || (rq->scx.flags & SCX_RQ_IN_DISPATCH)`，并更新注释解释：`SCX_RQ_IN_DISPATCH` 置位时 `rq->donor` 仍指向即将切出的高类任务，而 SCX 正在为下一次 pick 主动 dispatch；`cur_class == &ext_sched_class` 的 slice 清零与 `kick_sync` 等待仍保持原门槛，不会误动即将离开的高类 donor。
2. **`sched_ext: Factor out __dispatch_one() from dispatch_one()`**：把 `dispatch_one()` 拆成 `__dispatch_one()`（计算并直接返回 `scx_dsp_verdict`）与 `dispatch_one()` 包装（负责置/清 `SCX_RQ_IN_DISPATCH`、post-dispatch IMMED reenqueue 检查），去掉 `has_tasks` label 与重复的 flag 清理退出路径；无功能变化，便于 patch 3 加 flag。
3. **`sched_ext: Don't lose kicks arriving during dispatch_one()`**：在 `enum scx_rq_flags` 新增 `SCX_RQ_DISPATCH_KICKED`、`SCX_RQ_DISPATCH_PREEMPTED`；`dispatch_one()` 入口与出口清两个 flag；`kick_one_cpu()`/`kick_one_cpu_if_idle()` 在 `SCX_RQ_IN_DISPATCH` 置位时设 `SCX_RQ_DISPATCH_KICKED`，`kick_one_cpu()` 在 `SCX_KICK_PREEMPT[_LAZY]` 成功清零 `rq->donor->scx.slice` 后再设 `SCX_RQ_DISPATCH_PREEMPTED`；`__dispatch_one()` 若 `scx_dispatch_sched()` 返回 `SCX_DSP_NONE` 且 `SCX_RQ_DISPATCH_KICKED` 置位，则在 keep-last/`scx_rescue_keep()` 之前返回 `SCX_DSP_RETRY`；`dispatch_one()` 若 `verdict != SCX_DSP_LOCAL && verdict != SCX_DSP_RETRY` 且 `SCX_RQ_DISPATCH_KICKED` 置位，则把 verdict 覆盖为 `SCX_DSP_RETRY`（若原为 `SCX_DSP_PREV` 且 `SCX_RQ_DISPATCH_PREEMPTED` 置位，先 `scx_set_task_slice(prev, 0)` 清掉 keep-last 的陈旧 refill；未置位时保留 @prev slice 以不损伤非抢占/被拒的 kick）。`SCX_DSP_RETRY` 会跳过 keep-last 与 `scx_rescue_keep()`，并让 `do_pick_task_scx()` 在 slice refill 前返回 `RETRY_TASK`，与 `rq_modified_above()`/`dispatch_core_pick()` 锁释放后重跑的行为一致。
4. **`selftests/sched_ext: Add dispatch_kick test for kicks during dispatch_one()`**：新增 `dispatch_kick.bpf.c`（295 行）与 `dispatch_kick.c`（601 行），用 `SCX_KICK_IDLE`（idle target 返回 `SCX_DSP_NONE` 时要让 victim 运行而不是滞留）、`SCX_KICK_PREEMPT` keep-last（不 refill spinner slice）、`SCX_KICK_PREEMPT` refill（`ops.dispatch()` 在远端 pull 失败后 `scx_bpf_task_set_slice()` refill spinner，验证 `dispatch_one()` 清掉 stale refill）、`SCX_KICK_WAIT`（spinner slice 500 ms、非抢占 `SCX_KICK_WAIT` 在锁空窗到达，验证 waiter 及时解除阻塞且 spinner slice 不变）四个场景；用 `ops.dequeue()` 持有远端 rq lock 构造确定性锁空窗，SEC("syscall") 程序触发 `ops.dispatch()` 拉远端任务。作者声明补丁在 AI coding assistant 帮助下编写、已人工 review 并验证测试运行结果。

### 2026-12-16 更新
Tejun 提出的替代方案：
- `kick_one_cpu()` 与 `kick_one_cpu_if_idle()` 已持目标 rq lock，在 `SCX_RQ_IN_DISPATCH` 置位时调用 `scx_resched_curr_deferred()`（而非 `resched_curr()`）；
- irq_work 在当前 pick 完成后运行，其触发的 resched 会启动新的调度周期，从而不丢失 dispatch 锁空窗期间到来的 kick；
- 对 `SCX_KICK_PREEMPT[_LAZY]`，kicker 已清零 slice，剩下只要避免进行中的 pick 重新 refill：在 `do_pick_task_scx()` 中当 deferred resched pending 时跳过 refill（CPU 马上会再次 schedule）。
若采用此方向，v1 patch 3 中新增 `SCX_RQ_DISPATCH_KICKED`/`SCX_RQ_DISPATCH_PREEMPTED` 并重跑 pick 的复杂逻辑可能不再需要。

## 版本演进与当前进展
*current_version: v1（2026-12-12，<20261211190756.2674089-1-jpiecuch@google.com>）*。

- v1 4 补丁系列（放宽 dispatch_one 期间 kick_one_cpu 高类过滤、拆出 __dispatch_one、新增 DISPATCH_KICKED/PREEMPTED 重跑、dispatch_kick selftest）发出时无 review。
- 2026-12-16（今天）：Tejun Heo 在 patch 3/4 上回复，提出 kick 侧 `scx_resched_curr_deferred()` + 跳过 refill 的简化架构；尚无 v2。

## Maintainer 意见与讨论焦点
- **Tejun Heo（sched_ext 维护者）**：认可问题存在，但质疑重启 pick 的复杂度，建议在 kick 处利用现有 rq lock 判断 dispatch 状态并用 `scx_resched_curr_deferred()`；补充对 PREEMPT kick 场景应跳过 `do_pick_task_scx()` 的 refill；请作者评估。
- 无其他 review 或 NAK；本日无作者回应。
- 焦点：修复应放在 kick 路径还是 dispatch pick 重跑路径，以及如何简化 flag/refill 逻辑。

## 合入评估
*likelihood=medium*。维护者已参与并给出具体替代方案，但当前 v1 实现路径可能被大幅简化/重写，尚未定稿。*blocking_issues*：① 作者需回应是否采用 kick 侧 deferred resched 方案并重写补丁；② patch 1 放宽 `kick_one_cpu()` 高类 donor 检查的语义仍待确认；③ core-sched dispatch 路径与 selftest 需按新方案重跑。*next_action*：作者评估 Tejun 方案并发 v2（简化设计）与更新 selftest，再请 Tejun review。

## 效果评估
本日无新数据；v1 的 dispatch_kick selftest 复现数据（无 patch 3 时 `SCX_KICK_IDLE trial 0: victim stranded (enq=1)` 失败等）仍为历史证据；Tejun 的新方向属于架构简化，未给性能数字。

## 我可以参与的点
- **testing**：按 Tejun 的 kick 侧方案在 core-sched 开/关、keep-last/rescue/ecaps sync 配置下跑 dispatch_kick 与三种 kick 丢失复现场景。
- **review**：检查 `scx_resched_curr_deferred()` 在 SCX_RQ_IN_DISPATCH 下的调用时机、`do_pick_task_scx()` 跳过 refill 对 slice 语义的影响。
- **discussion**：比较两种方案对 PREEMPT kick 与 KICK_WAIT 的语义差异。

## 参考链接
- 系列 v1 thread: https://lore.kernel.org/all/20261211190756.2674089-1-jpiecuch@google.com/
- patch 3/4: https://lore.kernel.org/all/20261211190756.2674089-4-jpiecuch@google.com/
- Tejun Heo 今日回复: https://lore.kernel.org/all/6d941456a1c8938d5cf88b5ed51f0944@kernel.org/
