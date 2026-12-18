# sched_ext: Fix ops_state and ops.dequeue() locking in dispatch

## TL;DR

Kuba Piecuch 的 v2 系列（4 补丁，sched_ext/for-7.4-fixes）修 sched_ext dispatch 的三类并发/锁上下文问题：任务在 `SCX_OPSS_DISPATCHING` 期间已可见于 DSQ，导致另一 CPU 消费并重新入队后其 QUEUED 状态被 dispatcher 的迟到 store 覆盖、任务永久卡住；remote 任务插入 `SCX_DSQ_GLOBAL` 时 `p->scx.flags` 的 RMW 未持任务 rq 锁，可能丢失 `SCX_TASK_SUB_INIT`；`ops.dequeue()` 在错误的 `scx_locked_rq()` 下运行（如 `scx_bpf_cpuperf_set()` 操作错误 CPU 而报 "Invalid target CPU" 并中止子调度器）。v1 评审中 Tejun Heo 要求拆分 prep patch 并在 destroyed user DSQ 上直接交给 bypass 恢复，作者已在 v2 落实，等待维护者进一步处理。

## 背景与问题

`finish_dispatch()` 把处于 `SCX_OPSS_DISPATCHING` 的任务交给 `scx_dispatch_enqueue()`：任务先插入目标 DSQ，之后（在释放 DSQ 锁后，且对 `SCX_DSQ_GLOBAL` 还要先调 `ops.dequeue()`）才把 `ops_state` 置为 `SCX_OPSS_NONE`。当任务是 remote 时，`finish_dispatch()` 持有的只是 dispatching CPU 的 rq 锁，而非任务所在 rq 的锁。这带来三个问题：

1. **状态覆盖导致任务 stall**：任务在仍为 DISPATCHING 时已可见于 DSQ；另一 CPU 可消费并重新入队（置 `ops_state = QUEUED(qseq')`），随后原 dispatcher 的最终 store `ops_state = NONE` 覆盖新状态，之后该任务的 `finish_dispatch()` 看到 NONE 而丢下它，任务永久停滞。现有 workaround（commit `7de9a6fb44ea` 与 `2935062be771`）用 `scx_wait_dispatching()` 在每次从 DSQ 取任务处忙等，持任务 rq 锁且关 IRQ 等待 dispatching CPU 从 `ops.dequeue()` 返回，lockdep 看不出这一依赖。
2. **无锁 RMW 丢标志**：remote 任务派发到 `SCX_DSQ_GLOBAL`（或已销毁 user DSQ 回退 global）时，`task_leave_custody()` 在未持任务 rq 锁下对 `p->scx.flags` 做 RMW，可与持任务 rq 锁的路径（如 `scx_sub_enable_workfn()` 置 `SCX_TASK_SUB_INIT`）竞速并把后者覆盖丢失。
3. **`ops.dequeue()` 锁上下文错误**：此场景下 `scx_locked_rq()` 指向 dispatching CPU 的 rq，而 `SCX_CALL_OP_TASK()` 承诺锁住的是任务自己的 rq；kfunc 操作 locked rq 会作用于错误 CPU，例如跨 CPU 插入 global DSQ 后 `ops.dequeue()` 调 `scx_bpf_cpuperf_set(task_cpu(p), ...)` 会触发 `scx_error("Invalid target CPU 1")` 中止子调度器。

## 技术方案

v2 共 4 补丁：

- **1/4 `Factor out release_dispatching_and_lock_task_rq()`**：把 `dispatch_to_local_dsq()` 里 `holding_cpu` + `SCX_OPSS_NONE` + `switch_rq_lock()` 的交接逻辑抽成 `release_dispatching_and_lock_task_rq(p, locked_rq, src_rq)`，无功能变化，供其他 remote dispatch 路径复用（`Cc: stable # v7.1+`）。
- **2/4 `Fix ops_state and ops.dequeue() locking races in dispatch`**（Fixes: `ebf1ccff79c4` "sched_ext: Fix ops.dequeue() semantics"；`cb86607ada73` "sched_ext: Don't run ops.dequeue() with a DSQ lock held"；`Cc: stable # v7.1+`）：
  - 在目标 DSQ（或 rq）仍持锁时、调 `ops.dequeue()` 之前清零 `ops_state`，使 DSQ 上可见的任务永远不再处于 DISPATCHING；
  - 通过 `dispatch_remote_task_to_global_dsq()` 使用 `release_dispatching_and_lock_task_rq()` 在任务 rq 锁下把 remote 任务插入 global DSQ；
  - destroyed user DSQ 时调度器已在 eject 中：清 `ops_state` 后直接返回，不回退到 global DSQ，让 `scx_bypass()` 恢复任务（移除 v1 的 bool 返回值与 `finish_dispatch()` retry）；
  - 仅在持任务 rq 锁时设置 `SCX_TASK_IN_CUSTODY`，在更新 `p->scx.flags` 与调用 `ops.dequeue()` 处加 lockdep 断言，删除已不可能的 `QUEUED && !IN_CUSTODY` 重试分支与过时注释。
- **3/4 `Remove scx_wait_dispatching()`**：`ops_state` 现在在任务对任何 DSQ 可见前清零、remote 路径在锁任务 rq 前释放 DISPATCHING，wait 不可能再触发，删除该函数及其全部调用者（`ops_dequeue()` 保留自己的对 DISPATCHING 的等待，因为 dequeue 仍可能与尚未插入任务的 dispatcher 竞争）。
- **4/4 `selftests/sched_ext: Test that ops.dequeue() runs with the task's rq locked`**：在 `dequeue_remote` 的 `ops.dequeue()` 中断言 `scx_bpf_locked_rq()` 是任务 rq，并新增从 `ops.dispatch()`（多为非任务所在 CPU）向 `SCX_DSQ_GLOBAL` 插入任务的场景；无 patch 2 时该测试失败。

v2 相对 v1：按 Tejun 要求把 `release_dispatching_and_lock_task_rq()` 抽成单独 prep patch；patch 2 在 destroyed user DSQ 上改为清 ops_state 后返回、交给 `scx_bypass()` 恢复，去掉 bool 返回与 `finish_dispatch()` retry。作者注明补丁在 AI 编码助手协助下完成。

## 版本演进与当前进展

*current_version: v2（2026-11-25，`<20261125112553.1539758-1-jpiecuch@google.com>`）*。

- v1（2026-11-23，`<20261123170846.3165648-1-jpiecuch@google.com>`，3 补丁）：提出修复与 `scx_wait_dispatching()` 删除；Tejun 评审要求不要送回 global DSQ/直接让 bypass 恢复、并把 `release_dispatching_and_lock_task_rq()` 抽成 prep patch；作者回复同意修改。
- v2（今天，4 补丁）：落实上述两点，新增 4/4 selftest 场景，等待 Tejun 再次评审。

## Maintainer 意见与讨论焦点

- **Tejun Heo（sched_ext 维护者）**：v1 评审认为「任务不需要送到 global DSQ——此时调度器已被 eject，bypass 会轮转所有 runnable 任务，只需放手让 abort 路径恢复，对 local/remote 都适用；BPF 调度器在 `scx_error()` 后看到什么不重要，只要能被 eject 且任务都被回收」，并要求删掉 bool return 与 `finish_dispatch()` retry；另要求把 `release_dispatching_and_lock_task_rq()` 单独拆成 prep patch。总体评价「approach looks good to me otherwise」。
- Kuba 回应确认所有可能传 user DSQ 的调用者（`direct_dispatch()`、`finish_dispatch()`、`move_task_between_dsqs()`）的 `@p` 都在其 rq 的 runnable_list 上、不会被已走过 bypass 的 rq 影响，清 ops_state 后由 bypass 回收可行；同意拆 prep patch。
- v2 发出后当日暂无新回复；无 NAK。

## 合入评估

*likelihood=high*。v2 已按维护者全部意见重构（prep 拆分 + bypass 恢复 + 去 bool retry），问题描述、Fixes/Cc stable 标签与 selftest 齐备，维护者对方向明确认可；但仍待 Tejun 最终 Applied。*blocking_issues*：等待 Tejun 对 v2 的确认/应用；`Cc: stable # v7.1+` 回合需确认 stable 分支适配。*next_action*：Tejun 评审 v2 并收取到 sched_ext/for-7.4-fixes。

## 效果评估

无性能数据；属并发正确性修复（消除任务 stall、flags 丢失、错误 rq 锁导致子调度器 abort）。4/4 selftest 在缺少 patch 2 时会失败（`dequeue_remote` 检查 `scx_bpf_locked_rq()` 与 `SCX_DSQ_GLOBAL` 远程插入场景），可作为回归验证。邮件未给出具体压测数字。

## 我可以参与的点

- **testing**：在 SMP 大核数机器上跑 `dequeue_remote` 等 sched_ext selftest 与多 CPU 压力负载，验证 `scx_wait_dispatching()` 删除后无任务 stall、`SCX_TASK_SUB_INIT` 不再丢失、`ops.dequeue()` 始终在任务 rq 锁下。
- **review**：审阅 `release_dispatching_and_lock_task_rq()` 把 `holding_cpu`/ops_state/switch_rq_lock 抽出的语义等价性，以及 destroyed user DSQ 交给 `scx_bypass()` 恢复时 `ops_state` 清零的时机与 lockdep 断言覆盖。
- **testing**：在开启 sub-scheduler 的场景验证 flags RMW 竞态（`SCX_TASK_SUB_INIT`）修复。

## 参考链接

- v1 cover: https://lore.kernel.org/all/20261123170846.3165648-1-jpiecuch@google.com/
- Tejun 对 v1 的评审: https://lore.kernel.org/all/d0843faaef949300df9b51a09e36a696@kernel.org/
- Kuba 回复 Tejun: https://lore.kernel.org/all/20261125110637.211132-1-jpiecuch@google.com/
- v2 cover: https://lore.kernel.org/all/20261125112553.1539758-1-jpiecuch@google.com/
- v2 2/4 补丁: https://lore.kernel.org/all/20261125112553.1539758-3-jpiecuch@google.com/

---
id: sched-20261125-011
date: '2026-11-25'
subject: "sched_ext: Fix ops_state and ops.dequeue() locking in dispatch"
subsystem: sched
type: fix
status: under_review
severity: high
thread_root_msgid: "<20261123170846.3165648-1-jpiecuch@google.com>"
lore_url: "https://lore.kernel.org/all/20261125112553.1539758-1-jpiecuch@google.com/"
authors: [Kuba Piecuch]
maintainers_involved: [Tejun Heo]
current_version: v2
patch_series:
  - version: v1
    msgid: "<20261123170846.3165648-1-jpiecuch@google.com>"
    date: '2026-11-23'
    summary: "3 补丁：修 dispatch 中 ops_state/ops.dequeue 锁竞态并删 scx_wait_dispatching"
    review_outcome: "Tejun 要求不送回 global DSQ 而是让 bypass 恢复，并拆出 prep patch"
  - version: v2
    msgid: "<20261125112553.1539758-1-jpiecuch@google.com>"
    date: '2026-11-25'
    summary: "4 补丁：抽出 release_dispatching_and_lock_task_rq、锁内清 ops_state、destroyed user DSQ 交 bypass、加 selftest"
    review_outcome: "等待 Tejun 再次评审"
upstream_commit: null
fixes_commit: "ebf1ccff79c4"
merged_branch: null
merge_assessment:
  likelihood: high
  blocking_issues:
    - "等待 Tejun 对 v2 的确认与应用"
    - "stable # v7.1+ 回合需适配"
  next_action: "Tejun 评审 v2 并收取到 sched_ext/for-7.4-fixes"
contribution_opportunities:
  - kind: testing
    description: "SMP 大核数跑 dequeue_remote 等 selftest 与压力负载验证无 stall/flags 丢失/错误 rq 锁"
  - kind: review
    description: "审阅 release_dispatching_and_lock_task_rq 等价性与 destroyed user DSQ 交 bypass 的时机"
generated_at: "2026-11-26T00:12:00+08:00"
source_email_count: 8
related_articles: []
tags: [sched_ext]
---
