# sched_ext: Fix ops_state and ops.dequeue() locking in dispatch

## TL;DR

Kuba Piecuch 发 3 补丁系列（`sched_ext/for-7.4-fixes`）修 `finish_dispatch()` 把已 claim（`SCX_OPSS_DISPATCHING`）的任务插入目标 DSQ 后才清 ops_state 导致的三类竞态/错误上下文问题：①任务在 DSQ 上可见时仍处 DISPATCHING，被其它 CPU 取走重入队后状态被迟到的 `NONE` 覆盖而永远卡住，现有 `scx_wait_dispatching()` 忙等以 rq lock 持有 + IRQ 关闭为代价且 lockdep 看不见；②远程任务派往 `SCX_DSQ_GLOBAL`/被销毁用户 DSQ 时 `task_leave_custody()` 无任务 rq lock 做 flags RMW，会丢并发更新的 `SCX_TASK_SUB_INIT`；③同一路径 `ops.dequeue()` 的 `scx_locked_rq()` 指向错误的 rq，触发 `Invalid target CPU` 等 BPF 回调错误。patch 1 重构锁与状态转移，patch 2 删 `scx_wait_dispatching()`，patch 3 扩展 selftest 校验 `ops.dequeue()` 总在任务 rq 锁下运行。当日无 review。

## 背景与问题

`finish_dispatch()` 把处于 `SCX_OPSS_DISPATCHING` 的任务交给 `scx_dispatch_enqueue()`，后者插入目标 DSQ 后才（在释放 DSQ lock 之后、对 `SCX_DSQ_GLOBAL` 还是在调用 `ops.dequeue()` 之后）写入 `SCX_OPSS_NONE`；远程任务时 `finish_dispatch()` 持有的是派发 CPU 的 rq lock 而非任务自己的 rq lock。由此产生三个问题（cover 给出了交错时序图）：

1. **ops_state 迟到写入**：任务在 DSQ 上可见时仍是 DISPATCHING；另一 CPU 的 `scx_consume_global_dsq()` 会把任务移到本地 DSQ 并 `ops.enqueue()` 置 `QUEUED(qseq')`，随后派发 CPU 的 `ops_state = NONE` 覆盖它，之后 `finish_dispatch()` 看到 NONE 丢弃该任务，任务卡死。`7de9a6fb44ea`（Wait for SCX_OPSS_DISPATCHING before reenqueueing a task）与 `2935062be771`（… before moving tasks off DSQs）用 `scx_wait_dispatching()` 在各处取任务前忙等来遮掩；从 global DSQ 消费任务时要持任务 rq lock 并关 IRQ 忙等派发 CPU 从 `ops.dequeue()` 返回，且 lockdep 看不到该依赖。
2. **`p->scx.flags` 非原子丢失**：远程任务派往 `SCX_DSQ_GLOBAL`（或已销毁用户 DSQ fallback 到 global DSQ）时，`task_leave_custody()` 在没有任务 rq lock 下对 `p->scx.flags` 做 RMW；其它在任务 rq lock 下、不 dequeue 的路径（如 `scx_sub_enable_workfn()` 置 `SCX_TASK_SUB_INIT`）会与之竞争而丢失更新。
3. **ops.dequeue() 有错误的 locked rq**：同一情形下 `ops.dequeue()` 运行时 `scx_locked_rq()` 指向派发 CPU 的 rq，而 `SCX_CALL_OP_TASK()` 承诺任务 rq 已锁；操作 locked rq 的 kfunc 会作用于错误的 CPU，例如 `scx_bpf_dsq_insert(p, SCX_DSQ_GLOBAL)`（`task_cpu(p)==1`）→ `ops.dequeue()` 中 `scx_bpf_cpuperf_set(1, ...)` 触发 `scx_error("Invalid target CPU 1")`。

## 技术方案

3 补丁（kernel/sched/ext/ext.c、internal.h 与 selftests/sched_ext/dequeue_remote.*，合计 +207/-126）：

- **patch 1/3 `sched_ext: Fix ops_state and ops.dequeue() locking races in dispatch`**（`Fixes: ebf1ccff79c4`、`Fixes: cb86607ada73`，Cc: stable # v7.1+）：在 `scx_dispatch_enqueue()` 里于目标 DSQ（或 rq）仍持锁、且 `ops.dequeue()` 之前用 `atomic_long_set_release(&p->scx.ops_state, SCX_OPSS_NONE)` 清状态，使任务在任何 DSQ 上可见时都不再是 DISPATCHING；`finish_dispatch()` 远程插入 global DSQ 时改为在任务自身 rq lock 下进行，复用 `dispatch_to_local_dsq()` 的 holding_cpu 交接并抽成 `release_dispatching_and_lock_task_rq()`；用户 DSQ 已销毁且调用方未持任务 rq lock 时 `scx_dispatch_enqueue()` 返回 false，让 `finish_dispatch()` 走同一路径；只在持任务 rq lock 时置 `SCX_TASK_IN_CUSTODY`，并在更新 `p->scx.flags` 与调用 `ops.dequeue()` 处加 `lockdep_assert_rq_held(task_rq(p))`；删除 `ops_dequeue()` 里已不可能的 `QUEUED && !IN_CUSTODY` 重试及 `scx_bypass()` 过时注释。
- **patch 2/3 `sched_ext: Remove scx_wait_dispatching()`**：`scx_dispatch_enqueue()` 已在任务可见前清状态、远程路径在锁任务 rq 前释放 DISPATCHING，等待不再可能命中；删除该函数与所有调用点（`ops_dequeue()` 保留自己的 wait，因 dequeue 仍可与尚未插入的 dispatcher 竞争）。
- **patch 3/3 `selftests/sched_ext: Test that ops.dequeue() runs with the task's rq locked`**：在 `dequeue_remote` 的 `ops.dequeue()` 中校验 `scx_bpf_locked_rq()->cpu == scx_bpf_task_cpu(p)`，并新增 `test_use_global` 场景从 `ops.dispatch()` 把任务（多来自其它 CPU）插入 `SCX_DSQ_GLOBAL`；patch 1 缺失时该测试失败。

作者注明补丁在 AI 编码助手协助下完成。

## 版本演进与当前进展

*current_version: v1（2026-11-24，`<20261123170846.3165648-1-jpiecuch@google.com>`，3 补丁）*。当日发出，尚无社区 review。补丁基于 `2f7928516314`。

## Maintainer 意见与讨论焦点

当日缓存无维护者/社区回帖；涉及 sched_ext 核心 dispatch 锁逻辑（ext.c +145/-92）与 selftest，需 Tejun Heo / Andrea Righi 详细评审。

## 合入评估

*likelihood=medium*。问题定位与交错时序分析详尽，附可复现 selftest（patch 3 缺 patch 1 会失败），带两个 Fixes 与 Cc: stable v7.1+；但改动落在最容易出错的 dispatch 锁/ops_state 状态机，尚无任何 review 表态。*blocking_issues*：无维护者 review；需确认 holding_cpu 交接重构与 `scx_dispatch_enqueue()` 返回 false 路径无遗漏。*next_action*：等 Tejun/Andrea 评审 patch 1（尤其 `release_dispatching_and_lock_task_rq()` 锁序）并跑 selftest。

## 效果评估

无性能数据。正确性收益：消除 DSQ 上可见的 DISPATCHING 窗口（任务卡死）、错误 rq 上的 `ops.dequeue()`（scx_error 中止调度器）、以及 `p->scx.flags` 更新丢失；`scx_wait_dispatching()` 的忙等（持任务 rq lock + 关 IRQ）也随之去掉。selftest 场景在缺少 patch 1 时可检出 `wrong_rq_dequeue_cnt`。

## 我可以参与的点

- **review**：核对 patch 1 中远程插入 global DSQ 的 holding_cpu 交接与 `ops_dequeue()` 保留 wait 的并发边界，以及 `SCX_TASK_IN_CUSTODY`/`p->scx.flags` 的所有更新点是否都在任务 rq lock 下。
- **testing**：在 lockdep 开启下跑 `dequeue_remote` selftest（含新增 `SCX_DSQ_GLOBAL` 场景）并施加跨 CPU dispatch 压力，确认无 lockdep splat 与 `wrong_rq_dequeue_cnt` 归零。

## 参考链接

- PATCHSET cover: https://lore.kernel.org/all/20261123170846.3165648-1-jpiecuch@google.com/
- patch 1/3: https://lore.kernel.org/all/20261123170846.3165648-2-jpiecuch@google.com/
- patch 2/3: https://lore.kernel.org/all/20261123170846.3165648-3-jpiecuch@google.com/
- patch 3/3: https://lore.kernel.org/all/20261123170846.3165648-4-jpiecuch@google.com/

---
id: sched-20261124-005
date: '2026-11-24'
subject: "sched_ext: Fix ops_state and ops.dequeue() locking in dispatch"
subsystem: sched
type: fix
status: under_review
severity: high
thread_root_msgid: "<20261123170846.3165648-1-jpiecuch@google.com>"
lore_url: "https://lore.kernel.org/all/20261123170846.3165648-1-jpiecuch@google.com/"
authors: [Kuba Piecuch]
maintainers_involved: []
current_version: v1
patch_series:
  - version: v1
    msgid: "<20261123170846.3165648-1-jpiecuch@google.com>"
    date: '2026-11-24'
    summary: "3 补丁：在 DSQ/rq 锁下且 ops.dequeue() 前清 ops_state；远程 global DSQ 插入改在任务 rq 锁下；删 scx_wait_dispatching()；selftest 验证 ops.dequeue() 持任务 rq 锁"
    review_outcome: "暂无 review"
upstream_commit: null
fixes_commit: "ebf1ccff79c4"
merged_branch: null
merge_assessment:
  likelihood: medium
  blocking_issues: ["无维护者 review", "需确认 dispatch 锁状态机重构无锁序/路径遗漏"]
  next_action: "等 Tejun Heo / Andrea Righi 评审 patch 1 并跑 dequeue_remote selftest"
contribution_opportunities:
  - kind: review
    description: "核对 holding_cpu 交接、ops_dequeue() wait 与 p->scx.flags 更新点的锁正确性"
  - kind: testing
    description: "lockdep 下跑 dequeue_remote selftest（含 SCX_DSQ_GLOBAL 场景）并做跨 CPU dispatch 压力"
generated_at: "2026-11-25T09:00:00+08:00"
source_email_count: 4
related_articles: []
tags: [sched_ext]
---
