# sched_ext: Don't lose kicks arriving during dispatch_one()

## TL;DR

Kuba Piecuch 发出 4 补丁系列（目标 `sched_ext/for-7.4-fixes`）修 `dispatch_one()` 在释放 `rq->lock` 期间丢失 kick 的三类故障：`SCX_KICK_IDLE`/普通 kick 让任务永久滞留在非本地 DSQ、`SCX_KICK_PREEMPT[_LAZY]` 被 keep-last/`scx_rescue_keep()` 抵消、`SCX_KICK_WAIT` 让 waiter 等到 @prev slice 耗尽才运行。方案是用 `SCX_RQ_IN_DISPATCH` 放宽 `kick_one_cpu()` 对高优先级 donor 的过滤、把 `dispatch_one()` 拆出 `__dispatch_one()` 以便管理 flag、新增 `SCX_RQ_DISPATCH_KICKED`/`SCX_RQ_DISPATCH_PREEMPTED` 在 kick 到来时以 `SCX_DSP_RETRY` 重跑 pick，并带 `dispatch_kick` 自测（4 个场景，无 patch 3 时 `SCX_KICK_IDLE trial 0: victim stranded (enq=1)` 失败）。补丁 1/3 带 `Fixes:` 与 `Cc: stable`；v1 刚发出，暂无 review。

## 背景与问题

`dispatch_one()` 可能在执行过程中释放 `rq->lock`：例如从远端 runqueue 拉任务，或处理 ecaps sync。若 kick 恰好在这段锁空窗到达，`kick_one_cpu()`/`kick_one_cpu_if_idle()` 只是调用 `resched_curr()`/`scx_resched_curr_lazy()` 给 `rq->curr` 置 need_resched，但可能丢失：

1. **更高优先级 donor 挡住 kick（patch 1）**：在 `__schedule()` 中，`pick_next_task()` 与 `dispatch_one()` 期间 `rq->donor` 仍指向即将切出的 @prev 任务，`__schedule()` 要等 `pick_next_task()` 返回后才调用 `rq_set_donor()`。若 `dispatch_one()` 在切出更高调度类任务或 `ext_server_pick_task()` 期间释放 `rq->lock`，`kick_one_cpu()` 看到 `sched_class_above(rq->donor->sched_class, &ext_sched_class)`，丢弃普通 kick、`SCX_KICK_PREEMPT[_LAZY]` 与 `SCX_KICK_WAIT`；而 `kick_one_cpu_if_idle()` 因 `can_skip_idle_kick()` 检查 `SCX_RQ_IN_DISPATCH` 仍允许 idle kick。`Fixes: a9c1fbbd6dad ("sched_ext: Don't kick CPUs running higher classes")`，`Cc: stable # v6.19+`。
2. **非 core-sched 路径无重跑机制（patch 3）**：`dispatch_pick()` 在 `dispatch_one()` 释放锁后不会重启选择；`pick_next_task()` 返回后 `__schedule()` 清除 @prev 的 need_resched，把 kick 抹掉。后果按类型：`SCX_KICK_IDLE`/plain kick 在 `dispatch_one()` 返回 `SCX_DSP_NONE` 且 CPU 进入 idle 时跳过重跑 `ops.dispatch()`（idle→idle re-pick 不触发 `ops.update_idle(cpu, true)`），非本地 DSQ 上的任务滞留直到 watchdog abort；`SCX_KICK_PREEMPT[_LAZY]` 在 keep-last 路径 refill @prev 归零 slice 或 `scx_rescue_keep()` 恢复 rescuee 剩余 slice 时被抵消；`SCX_KICK_WAIT` 在 `SCX_DSP_PREV` 时 `put_prev_task_scx()` 不运行，`kick_one_cpu()` 快照的已 bump `rq->scx.kick_sync` 使 `kick_sync_wait_bal_cb()` 等到 @prev slice 过期。`Fixes: 81aae789181b ("sched_ext: Implement scx_bpf_kick_cpu() and task preemption support")`，`Cc: stable # v6.12+`。

## 技术方案

4 补丁（`kernel/sched/ext/ext.c`、`kernel/sched/sched.h` 及 selftests；+969/−35，基于 `0919f8bea37e7e354b342c2dff52dd8f5b958d6a`）：

1. **`sched_ext: Allow kick_one_cpu() during dispatch_one() regardless of donor class`**：把 `kick_one_cpu()` 中 `kickable` 的类判断从 `!sched_class_above(cur_class, &ext_sched_class)` 放宽为 `!sched_class_above(...) || (rq->scx.flags & SCX_RQ_IN_DISPATCH)`，并更新注释解释：`SCX_RQ_IN_DISPATCH` 置位时 `rq->donor` 仍指向即将切出的高类任务，而 SCX 正在为下一次 pick 主动 dispatch；`cur_class == &ext_sched_class` 的 slice 清零与 `kick_sync` 等待仍保持原门槛，不会误动即将离开的高类 donor。
2. **`sched_ext: Factor out __dispatch_one() from dispatch_one()`**：把 `dispatch_one()` 拆成 `__dispatch_one()`（计算并直接返回 `scx_dsp_verdict`）与 `dispatch_one()` 包装（负责置/清 `SCX_RQ_IN_DISPATCH`、post-dispatch IMMED reenqueue 检查），去掉 `has_tasks` label 与重复的 flag 清理退出路径；无功能变化，便于 patch 3 加 flag。
3. **`sched_ext: Don't lose kicks arriving during dispatch_one()`**：在 `enum scx_rq_flags` 新增 `SCX_RQ_DISPATCH_KICKED`、`SCX_RQ_DISPATCH_PREEMPTED`；`dispatch_one()` 入口与出口清两个 flag；`kick_one_cpu()`/`kick_one_cpu_if_idle()` 在 `SCX_RQ_IN_DISPATCH` 置位时设 `SCX_RQ_DISPATCH_KICKED`，`kick_one_cpu()` 在 `SCX_KICK_PREEMPT[_LAZY]` 成功清零 `rq->donor->scx.slice` 后再设 `SCX_RQ_DISPATCH_PREEMPTED`；`__dispatch_one()` 若 `scx_dispatch_sched()` 返回 `SCX_DSP_NONE` 且 `SCX_RQ_DISPATCH_KICKED` 置位，则在 keep-last/`scx_rescue_keep()` 之前返回 `SCX_DSP_RETRY`；`dispatch_one()` 若 `verdict != SCX_DSP_LOCAL && verdict != SCX_DSP_RETRY` 且 `SCX_RQ_DISPATCH_KICKED` 置位，则把 verdict 覆盖为 `SCX_DSP_RETRY`（若原为 `SCX_DSP_PREV` 且 `SCX_RQ_DISPATCH_PREEMPTED` 置位，先 `scx_set_task_slice(prev, 0)` 清掉 keep-last 的陈旧 refill；未置位时保留 @prev slice 以不损伤非抢占/被拒的 kick）。`SCX_DSP_RETRY` 会跳过 keep-last 与 `scx_rescue_keep()`，并让 `do_pick_task_scx()` 在 slice refill 前返回 `RETRY_TASK`，与 `rq_modified_above()`/`dispatch_core_pick()` 锁释放后重跑的行为一致。
4. **`selftests/sched_ext: Add dispatch_kick test for kicks during dispatch_one()`**：新增 `dispatch_kick.bpf.c`（295 行）与 `dispatch_kick.c`（601 行），用 `SCX_KICK_IDLE`（idle target 返回 `SCX_DSP_NONE` 时要让 victim 运行而不是滞留）、`SCX_KICK_PREEMPT` keep-last（不 refill spinner slice）、`SCX_KICK_PREEMPT` refill（`ops.dispatch()` 在远端 pull 失败后 `scx_bpf_task_set_slice()` refill spinner，验证 `dispatch_one()` 清掉 stale refill）、`SCX_KICK_WAIT`（spinner slice 500 ms、非抢占 `SCX_KICK_WAIT` 在锁空窗到达，验证 waiter 及时解除阻塞且 spinner slice 不变）四个场景；用 `ops.dequeue()` 持有远端 rq lock 构造确定性锁空窗，SEC("syscall") 程序触发 `ops.dispatch()` 拉远端任务。作者声明补丁在 AI coding assistant 帮助下编写、已人工 review 并验证测试运行结果。

## 版本演进与当前进展

*current_version: v1（2026-12-12，`<20261211190756.2674089-1-jpiecuch@google.com>`，4 补丁 + selftest）*。

- 2026-12-12（今天）：v1 全套发出（cover + 4 个补丁邮件均在今日缓存），基于 `0919f8bea37e`；本日无 review 回复、无 v2。

## Maintainer 意见与讨论焦点

本日缓存暂无任何维护者或社区 review 意见，讨论焦点尚未形成。补丁正文主动披露两点供评审关注：① 方案针对 `sched_ext/for-7.4-fixes`（patch 1/3 带 `Fixes:` 与 `Cc: stable`，分别指向 `a9c1fbbd6dad` 与 `81aae789181b`），因此需确认退回 stable 的适用范围与副作用；② `SCX_KICK_WAIT` 的非抢占语义与 `SCX_RQ_DISPATCH_PREEMPTED` 的判定（保留 @prev slice 只有在确实抢占成功时才清零）是 patch 3 的微妙点，作者用专门的 refill 场景自测覆盖。另作者声明 AI coding assistant 参与编写。

## 合入评估

*likelihood=unknown*。问题根因与三个可观测故障（任务滞留/抢占被抵消/waiter 停顿）在 cover 中拆分清楚，4 个补丁层次分明，带确定性自测与 `Fixes:`/`Cc: stable`；但系列刚发出、尚无任何 review，且将 kick 语义扩展到 `SCX_RQ_IN_DISPATCH` 下的高类 donor 与 stable 回退需要 sched_ext 维护者（Tejun Heo/Andrea Righi 等）确认。*blocking_issues*：① 尚无任何 review 意见；② 需确认 patch 1 放宽 `kick_one_cpu()` 对高类 donor 的检查是否影响 `cur_class` 判定与 `kick_sync` 语义（作者已限制 slice 清零与等待门槛，但需审阅）；③ patch 3 的 `SCX_RQ_DISPATCH_*` flag 生命周期与 core-sched dispatch 路径的交互未在 cover 展开；④ 自测目前由作者方运行，未见维护者复跑。*next_action*：等待 sched_ext 维护者评审 v1；审阅通过后按 `Fixes:` 决定 for-7.4-fixes 与 stable 回退范围。

## 效果评估

本日无性能 benchmark；效果以确定性 selftest 验证。作者给出失败现象：**去掉 patch 3 后 `dispatch_kick` 自测在 `dispatch_kick.c:445` 报 `SCX_KICK_IDLE trial 0: victim stranded (enq=1)`**；带上系列后四个场景全部通过（idle 不滞留、PREEMPT keep-last 与 refill 均抢占、WAIT 不 stalls 且 spinner slice 保持 500 ms）。mail 中未给出其它量化数据。

## 我可以参与的点

- **testing**：在 `sched_ext/for-7.4-fixes` 基座上跑 `dispatch_kick` selftest，并分别启用/禁用 core-sched、不同 `SCX_OPS_*`（keep-last、rescue、ecaps sync）配置复测；用 QEMU 多 vCPU 循环复现三处故障（尤其 `SCX_KICK_WAIT` 的 `kick_sync_wait_bal_cb()` 等待时间）并回帖结果。
- **review**：审阅 patch 3 中 `SCX_RQ_DISPATCH_KICKED`/`SCX_RQ_DISPATCH_PREEMPTED` 的置位/清除时机（含 `kick_one_cpu_if_idle()` 与 `kick_one_cpu()` 两条路径）以及 `SCX_DSP_RETRY` 与 `do_pick_task_scx()` 的 slice refill/`RETRY_TASK` 交互，确认不会在 `dispatch_local`/local DSQ 有任务时错过 kick。
- **review**：核对 patch 1 对高类 donor 放宽 kick 后 `kick_one_cpu()` 的 `kickable && !scx_missing_caps()` 分支是否仍保护 `cur_class != ext` 的 slice/同步操作，以及 `a9c1fbbd6dad` 的 stable（v6.19+）与系列目标分支的语义一致性。
- **discussion**：在列表确认 `SCX_KICK_IDLE`/plain/`PREEMPT`/`WAIT` 在 `dispatch_one()` 锁空窗的期望语义，以及是否应把 core-sched 的 `dispatch_core_pick()` 路径纳入同一重试机制。

## 参考链接

- cover（今天）: https://lore.kernel.org/all/20261211190756.2674089-1-jpiecuch@google.com/
- patch 1/4（Allow kick_one_cpu during dispatch_one）: https://lore.kernel.org/all/20261211190756.2674089-2-jpiecuch@google.com/
- patch 2/4（Factor __dispatch_one）: https://lore.kernel.org/all/20261211190756.2674089-3-jpiecuch@google.com/
- patch 3/4（Don't lose kicks）: https://lore.kernel.org/all/20261211190756.2674089-4-jpiecuch@google.com/
- patch 4/4（dispatch_kick selftest）: https://lore.kernel.org/all/20261211190756.2674089-5-jpiecuch@google.com/
- tip-bot commit: 未获取到
- stable backport: 未获取到

---
id: sched-20261212-005
date: '2026-12-12'
subject: "sched_ext: Don't lose kicks arriving during dispatch_one()"
subsystem: sched
type: bug
status: under_review
severity: medium
thread_root_msgid: "<20261211190756.2674089-1-jpiecuch@google.com>"
lore_url: "https://lore.kernel.org/all/20261211190756.2674089-1-jpiecuch@google.com/"
authors: [Kuba Piecuch]
maintainers_involved: []
current_version: v1
patch_series:
  - version: v1
    msgid: "<20261211190756.2674089-1-jpiecuch@google.com>"
    date: '2026-12-12'
    summary: "4 补丁：SCX_RQ_IN_DISPATCH 下放宽 kick_one_cpu 高类过滤；拆出 __dispatch_one；新增 DISPATCH_KICKED/PREEMPTED flag 并以 SCX_DSP_RETRY 重跑；dispatch_kick selftest"
    review_outcome: "v1 刚发出，暂无 review 意见"
upstream_commit: null
fixes_commit: "a9c1fbbd6dad"
merged_branch: null
merge_assessment:
  likelihood: unknown
  blocking_issues:
    - "尚无任何 review 意见"
    - "patch 1 放宽 kick_one_cpu 高类 donor 检查对 cur_class/kick_sync 的影响待确认"
    - "patch 3 DISPATCH_KICKED/PREEMPTED flag 与 core-sched dispatch 路径交互未展开"
    - "自测仅作者方运行，未见维护者复跑"
  next_action: "等待 sched_ext 维护者评审 v1，确认 for-7.4-fixes 与 stable 回退范围"
contribution_opportunities:
  - kind: testing
    description: "跑 dispatch_kick selftest，覆盖 core-sched 开/关、keep-last/rescue/ecaps sync 配置并复现三类 kick 丢失故障"
  - kind: review
    description: "审 patch 3 的 DISPATCH_KICKED/PREEMPTED 置位清除时机与 SCX_DSP_RETRY/do_pick_task_scx RETRY_TASK 的 slice refill 交互"
  - kind: review
    description: "核对 patch 1 放宽后 kick_one_cpu 对 cur_class slice 清零与 kick_sync 的门槛及 stable v6.19+ 一致性"
  - kind: discussion
    description: "确认四种 kick 在 dispatch_one 锁空窗的语义及 core-sched dispatch_core_pick 是否纳入同一重试机制"
generated_at: "2026-12-12T23:59:00+08:00"
source_email_count: 5
related_articles: []
tags: [sched_ext]
---
