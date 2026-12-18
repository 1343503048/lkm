---
id: sched-20261126-007
date: '2026-11-26'
subject: 'sched_ext: Fix ops_state and ops.dequeue() locking in dispatch'
subsystem: sched
type: fix
status: merged_tip
severity: high
thread_root_msgid: <20261125112553.1539758-1-jpiecuch@google.com>
lore_url: https://lore.kernel.org/all/456251eff6ba27382294d6478969b856@kernel.org/
authors:
- Kuba Piecuch
maintainers_involved:
- Tejun Heo
current_version: v2
patch_series:
- version: v1
  msgid: null
  date: '2026-11-24'
  summary: 3 补丁：ops_state 迟到写入、远程派发无锁 RMW、ops.dequeue() 错误 locked rq
  review_outcome: Tejun 要求拆 prep patch 并让 destroyed user DSQ 交给 bypass 恢复
- version: v2
  msgid: <20261125112553.1539758-1-jpiecuch@google.com>
  date: '2026-11-25'
  summary: 4 补丁：抽 release_dispatching_and_lock_task_rq() prep、目标 DSQ 持锁时清 ops_state、删除
    scx_wait_dispatching()、扩展 selftest
  review_outcome: Tejun 11-26 Applied 1-4 to sched_ext/for-7.4-fixes
upstream_commit: null
fixes_commit: ebf1ccff79c4, cb86607ada73
merged_branch: sched_ext/for-7.4-fixes
merge_assessment:
  likelihood: merged
  blocking_issues: []
  next_action: 等待 Tejun 汇总发出 sched_ext 修复 pull request
contribution_opportunities:
- kind: testing
  description: 补充跨 CPU 派发到 global DSQ 的高竞争压测，验证 release_dispatching_and_lock_task_rq()
    交接
generated_at: '2026-11-26T23:55:00+08:00'
source_email_count: 1
related_articles:
- sched-20261124-005
- sched-20261125-011
tags:
- sched_ext
- hang
- crash
title: 'sched_ext: Fix ops_state and ops.dequeue() locking in dispatch'
layout: article
---

## TL;DR

本文为增量更新，完整脉络见下。

- <a class="article-ref" href="/lkm/2026/11/24/sched-20261124-005-sched-ext-fix-ops-state-and-ops-dequeue-locking-in-dispatch.html">sched-20261124-005</a>：Kuba Piecuch 的 v1（3 补丁，sched_ext/for-7.4-fixes）修 `finish_dispatch()` 把已 claim（`SCX_OPSS_DISPATCHING`）的任务插入目标 DSQ 后才清 ops_state 导致的三类问题：①任务在 DSQ 上可见时仍处 DISPATCHING，被其它 CPU 取走重入队后状态被迟到的 `NONE` 覆盖而永久卡住，现有 `scx_wait_dispatching()` 忙等以持 rq lock + 关 IRQ 为代价且 lockdep 看不见；②远程任务派往 `SCX_DSQ_GLOBAL`/被销毁用户 DSQ 时 `task_leave_custody()` 无任务 rq lock 做 flags RMW，会丢并发更新的 `SCX_TASK_SUB_INIT`；③同一路径 `ops.dequeue()` 的 `scx_locked_rq()` 指向错误 rq，触发 `Invalid target CPU` 等 BPF 回调错误。当日无 review。
- <a class="article-ref" href="/lkm/2026/11/25/sched-20261125-011-sched-ext-fix-ops-state-and-ops-dequeue-locking-in-dis.html">sched-20261125-011</a>：**v2 发出（4 补丁）**——按 Tejun Heo 评审要求把 `release_dispatching_and_lock_task_rq()` 抽成单独 prep patch（1/4）；2/4 在目标 DSQ 持锁时、`ops.dequeue()` 之前用 `atomic_long_set_release()` 清零 ops_state，远程任务走任务 rq 锁插入 global DSQ，destroyed user DSQ 改为清 ops_state 后直接返回、交给 `scx_bypass()` 恢复（去掉 v1 的 bool 返回值与 retry）；3/4 删除不再需要的 `scx_wait_dispatching()`；4/4 扩展 selftest 校验 `ops.dequeue()` 总在任务 rq 锁下运行。Tejun 表示会进一步处理。
- sched-20261126（今天）：**Tejun Heo 回复「Applied 1-4 to sched_ext/for-7.4-fixes. Thanks.」**——v2 的四枚补丁全部被采纳进 7.4 修复分支。

## 背景与问题

（承接 <a class="article-ref" href="/lkm/2026/11/24/sched-20261124-005-sched-ext-fix-ops-state-and-ops-dequeue-locking-in-dispatch.html">sched-20261124-005</a> → <a class="article-ref" href="/lkm/2026/11/25/sched-20261125-011-sched-ext-fix-ops-state-and-ops-dequeue-locking-in-dis.html">sched-20261125-011</a>）`finish_dispatch()` 把处于 `SCX_OPSS_DISPATCHING` 的任务交给 `scx_dispatch_enqueue()`：任务先插入目标 DSQ，之后（释放 DSQ 锁后；对 `SCX_DSQ_GLOBAL` 还要先调 `ops.dequeue()`）才把 `ops_state` 置为 `SCX_OPSS_NONE`。远程任务时 `finish_dispatch()` 持的是派发 CPU 的 rq 锁，而非任务所在 rq 的锁。由此产生三类问题：

1. **状态覆盖导致任务 stall**：任务在仍为 DISPATCHING 时已可见于 DSQ；另一 CPU 可消费并重新入队（置 `ops_state = QUEUED(qseq')`），随后原 dispatcher 的最终 store `ops_state = NONE` 覆盖新状态，之后该任务的 `finish_dispatch()` 看到 NONE 而丢下它，任务永久停滞。现有 workaround（`7de9a6fb44ea`、`2935062be771`）用 `scx_wait_dispatching()` 在取任务处持任务 rq 锁且关 IRQ 忙等，lockdep 看不出该依赖。
2. **无锁 RMW 丢标志**：远程任务派发到 `SCX_DSQ_GLOBAL`（或已销毁 user DSQ 回退 global）时，`task_leave_custody()` 未持任务 rq 锁就对 `p->scx.flags` 做 RMW，可与持任务 rq 锁的路径（如 `scx_sub_enable_workfn()` 置 `SCX_TASK_SUB_INIT`）竞速并丢失更新。
3. **`ops.dequeue()` 锁上下文错误**：此场景下 `scx_locked_rq()` 指向派发 CPU 的 rq，而 `SCX_CALL_OP_TASK()` 承诺锁住的是任务自己的 rq；kfunc 操作 locked rq 会作用于错误 CPU，例如 `scx_bpf_cpuperf_set(task_cpu(p), ...)` 触发 `scx_error("Invalid target CPU 1")`。

## 技术方案

（承接 20261125-011，v2 共 4 补丁，相对 v1 的变化）：

- **1/4 `Factor out release_dispatching_and_lock_task_rq()`**：把 `dispatch_to_local_dsq()` 里 `holding_cpu` + `SCX_OPSS_NONE` + `switch_rq_lock()` 的交接逻辑抽成 `release_dispatching_and_lock_task_rq(p, locked_rq, src_rq)`，无功能变化，供其它 remote dispatch 路径复用（`Cc: stable # v7.1+`）。
- **2/4 `Fix ops_state and ops.dequeue() locking races in dispatch`**（`Fixes: ebf1ccff79c4`、`Fixes: cb86607ada73`，`Cc: stable # v7.1+`）：
  - 在目标 DSQ（或 rq）仍持锁时、调 `ops.dequeue()` 之前用 `atomic_long_set_release()` 清零 `ops_state`，使 DSQ 上可见的任务永远不再处于 DISPATCHING；
  - 通过 `dispatch_remote_task_to_global_dsq()` 使用 `release_dispatching_and_lock_task_rq()` 在任务 rq 锁下把远程任务插入 global DSQ；
  - destroyed user DSQ 时调度器已在 eject 中：清 `ops_state` 后直接返回，不回退到 global DSQ，让 `scx_bypass()` 恢复任务（按 Tejun 意见去掉了 v1 的 bool 返回值与 `finish_dispatch()` retry）；
  - 仅在持任务 rq 锁时设置 `SCX_TASK_IN_CUSTODY`，在更新 `p->scx.flags` 与调用 `ops.dequeue()` 处加 `lockdep_assert_rq_held(task_rq(p))`，删除已不可能的 `QUEUED && !IN_CUSTODY` 重试分支与过时注释。
- **3/4 `Remove scx_wait_dispatching()`**：`ops_state` 现在在任务对任何 DSQ 可见前清零、remote 路径在锁任务 rq 前释放 DISPATCHING，wait 不可能再触发，删除该函数及全部调用者（`ops_dequeue()` 保留自己的对 DISPATCHING 的等待，因为 dequeue 仍可能与尚未插入任务的 dispatcher 竞争）。
- **4/4 `selftests/sched_ext: Test that ops.dequeue() runs with the task's rq locked`**：在 `dequeue_remote` 的 `ops.dequeue()` 中断言 `scx_bpf_locked_rq()` 是任务 rq，并新增从 `ops.dispatch()`（多为非任务所在 CPU）向 `SCX_DSQ_GLOBAL` 插入任务的场景；无 patch 2 时该测试失败。

## 版本演进与当前进展

*current_version: v2（2026-11-25，`<20261125112553.1539758-1-jpiecuch@google.com>`，4 补丁）*。

- v1（3 补丁）→ v2（4 补丁）：按 Tejun 评审意见抽 prep patch、destroyed DSQ 路径改为交给 bypass 恢复、扩展 selftest。
- 11-26（今天）：Tejun Heo 将 1-4 全部 apply 到 `sched_ext/for-7.4-fixes` 分支。

## Maintainer 意见与讨论焦点

- **Tejun Heo（sched_ext 维护者）**：此前评审要求拆分 prep patch 并在 destroyed user DSQ 上直接交给 bypass 恢复，作者在 v2 落实；今天正式回复「Applied 1-4 to sched_ext/for-7.4-fixes. Thanks.」——系列已被接受并入 7.4 修复分支。
- 无反对意见、无未决分歧；剩余工作只是随 pull request 进主线。

## 合入评估

*likelihood=merged*。四枚补丁已进入维护者的 `sched_ext/for-7.4-fixes` 分支，待 Tejun 汇总后以 pull request 形式提交 Linus；无需作者再发版本。

*merged_branch=tip/sched/urgent 并不适用*——实际分支为 `sched_ext/for-7.4-fixes`（pull 前的维护者分支）。*blocking_issues*：无。*next_action*：等待 Tejun 发出 v7.4-rc 的 sched_ext 修复 pull（与 `[GIT PULL] sched_ext: Fixes for v7.4-rc4` 同批或下一批）。

## 效果评估

- 无性能数据；正确性修复。selftest（4/4）在缺少 patch 2 时会失败，作者以此验证修复有效性；用户可见效果是 `ops.dequeue()` 不再因错误 locked rq 触发 `Invalid target CPU` 而中止子调度器、任务不再 stall。

## 我可以参与的点

- 当前阶段暂无明显参与空间，可持续观察后续 pull request 是否顺利进主线（以及是否被标记 stable 回合）。若想参与，可在 `sched_ext` 测试里补充跨 CPU 派发到 global DSQ 的压力用例，验证 `release_dispatching_and_lock_task_rq()` 的交接在高竞争下仍无状态覆盖。

## 参考链接

- Tejun 今日 Applied 回复: https://lore.kernel.org/all/456251eff6ba27382294d6478969b856@kernel.org/
- v2 cover: https://lore.kernel.org/all/20261125112553.1539758-1-jpiecuch@google.com/
- 前两日文章: <a class="article-ref" href="/lkm/2026/11/24/sched-20261124-005-sched-ext-fix-ops-state-and-ops-dequeue-locking-in-dispatch.html">sched-20261124-005</a>、<a class="article-ref" href="/lkm/2026/11/25/sched-20261125-011-sched-ext-fix-ops-state-and-ops-dequeue-locking-in-dis.html">sched-20261125-011</a>
