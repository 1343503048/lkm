---
id: sched-20261208-015
date: '2026-12-08'
subject: 'sched_ext: Fix this_rq() assumptions in dispatch kfuncs'
subsystem: sched
type: fix
status: under_review
severity: high
thread_root_msgid: <20261208120928.224840-1-jpiecuch@google.com>
lore_url: https://lore.kernel.org/all/20261208120928.224840-1-jpiecuch@google.com/
authors:
- Kuba Piecuch
- Tejun Heo
- Andrea Righi
maintainers_involved: []
current_version: 6.18.y v2
patch_series:
- version: 6.18.y
  msgid: <20261201173537.1103264-1-jpiecuch@google.com>
  date: '2026-12-02'
  summary: 6.18.y backport：用 scx_locked_rq() 取代 this_rq()，修 sibling dispatch 锁错误与
    DSQ 解析
  review_outcome: 作者测试 v6.18.66 通过后因 Sashiko 发现缺两个前置 commit 撤回（Do not apply）
- version: 6.18.y v2
  msgid: <20261208120928.224840-1-jpiecuch@google.com>
  date: '2026-12-08'
  summary: 3 补丁：先回移 7fb39e4eb4c3（保存/恢复 scx_locked_rq）与 18d62044cda7（switch_rq_lock），再回移
    3dd52416e44a；附 v6.18.67 完整测试矩阵
  review_outcome: 本日无维护者/stable 回复；runner 23/23 与五组 reproducer 在 v2 全过
- version: 6.12.y
  msgid: <20261201173846.2308513-1-jpiecuch@google.com>
  date: '2026-12-02'
  summary: 6.12.y backport：用 scx_dsp_ctx->rq 在 dispatch 上下文解析 dispatched rq
  review_outcome: 同 v1 受前置依赖缺失影响；今日 v2 未包含 6.12.y 重发
upstream_commit: 3dd52416e44a70bc993adb96d2e0d71b9ea21359
fixes_commit: 4c95380701f5
merged_branch: null
merge_assessment:
  likelihood: medium
  blocking_issues:
  - 等待 Tejun/Andrea 或 stable 维护者对 6.18.y v2 的 review/ack
  - 6.12.y 分支需同步补齐前置回移与测试（今日缓存未见）
  - 需确认 6.18.y 适配（删减 hunks、保留 mask/scx_breather）无遗漏
  next_action: stable/sched_ext 维护者 review 并收取 6.18.y v2；作者视需要补 6.12.y v2 并跟进 select_cpu_vtime
    构建问题
contribution_opportunities:
- kind: testing
  description: 在 6.18.y/6.12.y 复跑五组 SMT-2 SCX_DSQ_LOCAL/core_sched_before 场景与 sched_ext
    runner 补 Tested-by
- kind: review
  description: 核对 SCX_CALL_OP 快照恢复、switch_rq_lock tracked 判断与 6.18.y 删减 hunks 后的 SCX_DSQ_LOCAL
    语义
- kind: new_patch
  description: 补 6.12.y v2 backport，并排查 select_cpu_vtime.bpf.c 在 v6.18.67 的无关构建失败
- kind: discussion
  description: 向 stable 维护者确认 AI 协助说明与 6.18.y 适配范围，确认前置回移清单
generated_at: '2026-12-08T23:59:00+08:00'
source_email_count: 4
related_articles:
- sched-20261202-017
tags:
- sched_ext
- core_sched
- hyperthreading
title: 'sched_ext: Fix this_rq() assumptions in dispatch kfuncs'
layout: article
---

## TL;DR

本文为增量更新，完整脉络见下。

- <a class="article-ref" href="/lkm/2026/12/02/sched-20261202-017-sched-ext-fix-this-rq-assumptions-in-dispatch-kfuncs.html">sched-20261202-017</a>：Kuba Piecuch 向 6.18.y 与 6.12.y 两个 stable 分支分别提交同一 backport（原 patch 作者 Tejun Heo，上游 commit `3dd52416e44a70bc993adb96d2e0d71b9ea21359`）：core scheduling 下 `ops.dispatch()` 可能为 SMT sibling rq 执行、运行 CPU 与实际被 dispatch 的 rq 不同，而多个 kfunc 路径假定二者一致，导致 `scx_dsq_move()` 错走 unlocked 分支并在已持 dispatched rq lock 上再取 src rq lock（可死锁）、`scx_bpf_sub_dispatch()` 用 NULL 的 `sub_dispatch_prev`、`finish_dispatch()`/`scx_bpf_dsq_reenq()`/`scx_bpf_dsq_nr_queued()` 把 `SCX_DSQ_LOCAL` 解析到 `this_rq()` 而非被 dispatch 的 rq。修复用 `scx_locked_rq()` 跟踪被 dispatch 的 rq。提交当日 Kuba 给出 v6.18.66 与 v6.12.120 测试结果，但随后自行回复「Do not apply this patch」——Sashiko 发现必须先回移两个其它前置 commit 才能应用此补丁。
- <a class="article-ref" href="/lkm/2026/12/08/sched-20261208-015-sched-ext-fix-this-rq-assumptions-in-dispatch-kfuncs.html">sched-20261208-015</a>（今天）：**Kuba Piecuch 发出 `[PATCH 6.18.y v2 0/3]`（3 补丁，基于 `18432203ad73e7a43af5a25973d8c8f0746a8121`）**，按 Sashiko 意见把两个前置 commit 回移为 patch 1/2、并在 patch 3 改用 `switch_rq_lock()`：① `sched_ext: Save and restore scx_locked_rq across SCX_CALL_OP`（回移 `7fb39e4eb4c3`，Tejun Heo；`Fixes: 4f8b122848db`，`Reported-by: Chris Mason`，`Reviewed-by: Andrea Righi`）：保留 6.18.y 的 mask 参数与 `scx_kf_allow()/disallow()` 检查，避免 `ops.core_sched_before()` 嵌套在 `ops.dispatch()` 内退出时把 `scx_locked_rq_state` 清成 NULL 导致后续 `scx_dsq_move()` 死锁；② `sched_ext: Preserve rq tracking across local DSQ dispatch`（回移 `18d62044cda7`，Andrea Righi；`Fixes: 7fb39e4eb4c3`，Cc stable # 7.1+）：引入 `switch_rq_lock()` 在 `move_remote_task_to_local_dsq()`、`dispatch_to_local_dsq()` 与 `scx_dsq_move()` 的 rq lock 交接中同步 `scx_locked_rq_state`，避免远程 `SCX_DSQ_LOCAL_ON` 迁移退出时 `lockdep_assert_rq_held()` 报错；③ `sched_ext: Fix this_rq() assumptions in dispatch kfuncs`（回移 `3dd52416e44a`，Tejun Heo；`Fixes: 4c95380701f5`，Cc stable # v6.19+）：用 `scx_locked_rq()` 取代 `this_rq()` 假设（保留 `scx_breather()`，删除 6.18.y 不存在的 `scx_bpf_sub_dispatch()`/`scx_bpf_dsq_reenq()` hunks）。Kuba 给出 v6.18.67（`CONFIG_SCHED_CORE=y`、`PROVE_LOCKING=y`、`PROVE_RCU=y`、`DEBUG_ATOMIC_SLEEP=y`、SMT-2 4-CPU VM）测试：sibling `ops.dispatch()` 下 `SCX_DSQ_LOCAL` 的 insert/nr_queued/move 各项从 base 的 5/5 或 3/3 失败变为 v2 全部通过（0 wrong CPU、0 mismatch、0 lockdep）；`core_sched_before()` 嵌套 + 2× `scx_dsq_move` 在 v1 3/3 死锁、v2 5/5 通过；`core_sched_before()` + 远程 `SCX_DSQ_LOCAL_ON` 在仅 patches 1+3 时 3/3 触发 `lockdep_assert_rq_held`、v2 10/10 无 warning；`sched_ext/runner` 23/23 通过（本地绕过与本案无关的 `select_cpu_vtime.bpf.c` 在 v6.18.67 的构建问题）。补丁由 AI 编码助手协助编写，作者已人工 review 并用工具验证测试。本日尚未见维护者/stable 回复；6.12.y 分支未在今日 v2 中重发。

## 背景与问题

（承接 <a class="article-ref" href="/lkm/2026/12/02/sched-20261202-017-sched-ext-fix-this-rq-assumptions-in-dispatch-kfuncs.html">sched-20261202-017</a>）原 patch（Tejun Heo）问题描述：core scheduling 下 dispatch 发生在 core-wide pick 内、可瞄准 sibling rq，因此 `ops.dispatch()` 可能在与被 dispatch rq 不同的 CPU 上执行。具体在 6.18.y 上：`balance_scx()` 对每个 SMT sibling rq 执行 `balance_one(srq, sprev)`（在 `balance_one(this_rq(), prev)` 清掉 `this_rq()` 的 `SCX_RQ_IN_BALANCE` 之后），于是：

- `scx_dsq_move()` 测试 `this_rq()->scx.flags & SCX_RQ_IN_BALANCE`，在 sibling dispatch 上看到 false，走 unlocked 分支，在已持 core rq lock 时再 `raw_spin_rq_lock(src_rq)`（同一 core 自死锁或嵌套 double-rq-lock），同时把 `this_rq` 传给 `find_dsq_for_dispatch()`；
- `finish_dispatch()` 把 `this_rq()` 而非 `rq` 传给 `find_dsq_for_dispatch()`，使 `SCX_DSQ_LOCAL` dispatch 落到调用 CPU 而非被 dispatch 的 sibling；
- `scx_bpf_dsq_nr_queued(SCX_DSQ_LOCAL)` 读 `this_rq()->scx.local_dsq.nr` 而非被锁定 rq 的计数。

上游已在 `3dd52416e44a` 修复（进 v7.3，回移 7.2.y 为 `6d1890d3c613`），但漏了 6.18.y，因为其标签为 `Fixes: 4c95380701f5` 与 `Cc: stable # v6.19+`；而 sibling balancing 自 commit `7b0888b7cc19 ("sched_ext: Implement core-sched support")` 起在 v6.12 就已存在。v1 backport 被作者自行撤回，因为 Sashiko 指出在 6.18.y 上直接把 `scx_dsq_move()` 切到 `scx_locked_rq()` 必须先回移两个前置 commit：`ops.core_sched_before()` 可在 `ops.dispatch()` 内嵌套执行（迁移 core-scheduled 任务到远程 local DSQ 的路径：`balance_one(rq) → SCX_CALL_OP(..., dispatch, rq, ...) → ops.dispatch() → scx_dsq_move() → move_task_between_dsqs() → move_remote_task_to_local_dsq() → activate_task() → sched_core_enqueue() → scx_prio_less() → SCX_CALL_OP_2TASKS_RET(..., core_sched_before, ...)`）：

- 没有 patch 1，`SCX_CALL_OP_RET()` 退出 `ops.core_sched_before()` 时把 `scx_locked_rq_state` 清成 NULL，同一 `ops.dispatch()` 中其后的 `scx_dsq_move()` 走 unlocked 分支并在 `&rq->__lock` 上死锁；
- 没有 patch 2，远程 `SCX_DSQ_LOCAL_ON` 迁移后恢复外层 rq 时因 `scx_locked_rq_state` 没跟随 rq lock 切换而触发 `lockdep_assert_rq_held()`。

今天 v2 即针对上述依赖补齐两个前置回移并在其上重做修复。

## 技术方案

（承接 <a class="article-ref" href="/lkm/2026/12/02/sched-20261202-017-sched-ext-fix-this-rq-assumptions-in-dispatch-kfuncs.html">sched-20261202-017</a>）v2 三个 6.18.y 补丁（`kernel/sched/ext.c`，合计 +70/−47，基于 `18432203ad73e7a43af5a25973d8c8f0746a8121`）：

1. **`sched_ext: Save and restore scx_locked_rq across SCX_CALL_OP`**（回移上游 `7fb39e4eb4c3db52e4707a6a1cd45362f7e803f5`，From Tejun Heo）：`SCX_CALL_OP{,_RET}()` 原无条件把 `scx_locked_rq_state` 清为 NULL，遇到嵌套（如 `ops.core_sched_before()` 经上述路径嵌套在 `ops.dispatch()` 内）会 clobber 外层状态；改为进入时快照 `scx_locked_rq()`、退出时恢复。将宏的 rq 参数改名为 `locked_rq` 以便快照局部变量类型为 `struct rq *` 且不与参数 token 冲突；`SCX_CALL_OP_TASK{,_RET}()` 与 `SCX_CALL_OP_2TASKS_RET()` 经两个基础宏继承。6.18.y 适配保留 mask 参数与 `scx_kf_allow()/scx_kf_disallow()`，注释改为引用 `ops.core_sched_before()`。`Fixes: 4f8b122848db`，`Reported-by: Chris Mason`，`Signed-off-by: Tejun Heo`，`Reviewed-by: Andrea Righi`，Kuba 的后移注释与 Signed-off-by。
2. **`sched_ext: Preserve rq tracking across local DSQ dispatch`**（回移上游 `18d62044cda7a2b40f59d910659c0b0d6accad37`，From Andrea Righi）：`dispatch_to_local_dsq()` 可从 `scx_bpf_dsq_move_to_local()` 在 `ops.dispatch()` 已记录当前 rq 时运行，任务移到 local DSQ 可能在同步调用 `ops.dequeue()` 前切到源/目标 rq（`SCX_CALL_OP(dispatch, rq) → ops.dispatch() → scx_bpf_dsq_move_to_local() → scx_flush_dispatch_buf() → finish_dispatch() → dispatch_to_local_dsq() → scx_dispatch_enqueue() → local_dsq_post_enq() → call_task_dequeue() → SCX_CALL_OP_TASK(dequeue, locked_rq, ...)`）；若 rq 跟踪不跟随锁切换，`update_locked_rq()` 在恢复已不再持有的 rq 时会触发 `lockdep_assert_rq_held()`（上游报 `kernel/sched/sched.h:1641 at call_task_dequeue`）。新增 `switch_rq_lock(struct rq *from, struct rq *to)`：若当前跟踪的是 `from` 则先置 NULL，`raw_spin_rq_unlock(from)`、`raw_spin_rq_lock(to)` 后再设 `to`；在 `move_remote_task_to_local_dsq()`、`dispatch_to_local_dsq()` 与 `scx_dsq_move()` 的 in-balance 路径替换手工 unlock/lock。`Fixes: 7fb39e4eb4c3`，`Cc: stable # 7.1+`，`Signed-off-by: Andrea Righi`/`Tejun Heo` 与 Kuba 适配注释。
3. **`sched_ext: Fix this_rq() assumptions in dispatch kfuncs`**（回移上游 `3dd52416e44a70bc993adb96d2e0d71b9ea21359`，From Tejun Heo）：用 `scx_locked_rq()`（ops 调用期间设为被 dispatch 的 rq、unlocked 上下文为 NULL）取代 `this_rq()` 假设：`finish_dispatch()` 改传 `rq` 给 `find_dsq_for_dispatch()`；`scx_dsq_move()` 以 `locked_rq = scx_locked_rq()` 判断是否持锁并做 lock dance，目标 DSQ 用 `find_dsq_for_dispatch(sch, locked_rq ?: this_rq(), dsq_id, p)`，out 路径按 `locked_rq` 与 `p_rq` 决定是否 `switch_rq_lock()` 回到 `this_rq()`；`dispatch_to_local_dsq()`、`move_remote_task_to_local_dsq()` 借助 `switch_rq_lock()` 保持跟踪。6.18.y 适配保留 `scx_breather()`，删除 6.18.y 不存在的 `scx_bpf_sub_dispatch()`/`scx_bpf_dsq_reenq()` hunks，保留 `scx_bpf_dsq_nr_queued(SCX_DSQ_LOCAL)` 相应调整。`Fixes: 4c95380701f5`，`Cc: stable # v6.19+`（Kuba 注明自 `7b0888b7cc19` 起 6.18.y 亦受影响）。

v2 相对 v1 的变化（cover「Changes in v2」）：按 Sashiko 复审把前置 commit `7fb39e4eb4c3` 与 `18d62044cda7` 回移为 patch 1 和 patch 2，并在 patch 3 中使用 `switch_rq_lock()`。

## 版本演进与当前进展

*current_version: 6.18.y v2（2026-12-08，`<20261208120928.224840-1-jpiecuch@google.com>`，3 补丁）*。

- 上游主线：`3dd52416e44a70bc993adb96d2e0d71b9ea21359`（Tejun Heo，`Fixes: 4c95380701f5`，`Cc: stable # v6.19+`，已进 v7.3 并回移 7.2.y `6d1890d3c613`）。
- v1（2026-12-02，`<20261201173537.1103264-1-jpiecuch@google.com>`，6.18.y 与 6.12.y 两个 backport）：完成后测试 v6.18.66/v6.12.120 通过，但 Kuba 随后自行回复「Do not apply this patch」，因 Sashiko 报缺少两个前置 commit；当时 6.12.y 线程亦受影响（<a class="article-ref" href="/lkm/2026/12/02/sched-20261202-017-sched-ext-fix-this-rq-assumptions-in-dispatch-kfuncs.html">sched-20261202-017</a>）。
- **2026-12-08（今天）**：Kuba 发 `[PATCH 6.18.y v2 0/3]`：补齐两个前置回移并重做 patch 3，附完整测试矩阵；6.12.y 今日缓存未见对应 v2；尚无维护者/stable 回复。

## Maintainer 意见与讨论焦点

- **Tejun Heo（sched_ext 维护者、上游修复与 patch 1/3 作者）**：本日缓存未见对 v2 的回复；上游 commit `7fb39e4eb4c3` 与 `3dd52416e44a` 为其署名，patch 1 带 `Reviewed-by: Andrea Righi`（上游评审）。
- **Andrea Righi（sched_ext 维护者、patch 2 作者）**：patch 2 回移其上游 `18d62044cda7`，patch 1 的上游版本有其 `Reviewed-by`；本日无新邮件回复。
- **Sashiko（AI review bot）**：v1 的 Sashiko 报告指出缺少两个前置依赖（`sashiko-outbox-243916@kernel.org`），促成 v2 的三个补丁结构（patch 1/2 回移，patch 3 用 `switch_rq_lock()`）。
- **Kuba Piecuch（backport 提交者）**：说明补丁在 AI 编码助手协助下编写、本人复核并运行工具验证；给出 6.18.67 上的完整复现与回归测试结果；尚未回应任何后续 review（本日缓存无）。
- 未决点：v2 尚待 stable/sched_ext 维护者 review 与收取；6.12.y 分支是否需要对应 v2 未在今日缓存中提及；AI 辅助说明与 6.18.y 适配（保留 mask/kf_allow、去掉不存在 hunks）需维护者确认。

## 合入评估

*likelihood=medium*。v2 直接回应了 Sashiko 指出的依赖缺失：把两个前置 commit（`7fb39e4eb4c3`、`18d62044cda7`）完整回移为 patch 1/2，patch 3 使用 `switch_rq_lock()`，并在 v6.18.67 上给出覆盖 sibling `SCX_DSQ_LOCAL` insert/nr_queued/move、`core_sched_before()` 嵌套死锁与远程 `SCX_DSQ_LOCAL_ON` lockdep warning 的测试矩阵，runner 23/23 通过；但今日尚无 stable/sched_ext 维护者对 v2 的确认，6.12.y 对应版本未在缓存中发出。*blocking_issues*：① 等待 Tejun/Andrea 或 stable 维护者对 6.18.y v2 的 review/ack；② 6.12.y 分支需同步补齐前置回移与测试（今日缓存未见）；③ 需确认 6.18.y 适配（删去 `scx_bpf_sub_dispatch()`/`scx_bpf_dsq_reenq()` hunks、保留 `scx_breather()` 与 mask 参数）对所有 6.18.y 配置无遗漏。*next_action*：stable/sched_ext 维护者 review 并收取 6.18.y v2；作者视需要补 6.12.y v2，并跟进 `select_cpu_vtime.bpf.c` 在 v6.18.67 的无关构建问题。

## 效果评估

Kuba 的 v2 测试（`v6.18.67`，`CONFIG_SCHED_CORE=y`、`CONFIG_PROVE_LOCKING=y`、`CONFIG_PROVE_RCU=y`、`CONFIG_DEBUG_ATOMIC_SLEEP=y`、SMT-2 4-CPU VM）：

- 自定义 SMT-2 `PR_SCHED_CORE` BPF reproducer：
  - `scx_bpf_dsq_insert(SCX_DSQ_LOCAL)` in sibling `ops.dispatch()`：base 5/5 失败（wrong CPU），v2 5/5 通过（0 wrong CPU）。
  - `scx_bpf_dsq_nr_queued(SCX_DSQ_LOCAL)` in sibling `ops.dispatch()`：base 5/5 mismatch，v2 5/5 通过（0 mismatch）。
  - `scx_bpf_dsq_move(..., SCX_DSQ_LOCAL)` in sibling `ops.dispatch()`：base 3/3 递归锁死锁，v2 5/5 通过（0 wrong CPU、0 lockdep splat）。
  - `ops.core_sched_before()` + 2× `scx_bpf_dsq_move(..., SCX_DSQ_LOCAL)`：v1 3/3 递归锁死锁（`&rq->__lock`，在 v6.18.66 上验证），v2 5/5 通过（0 lockdep splat）。
  - `ops.core_sched_before()` + `scx_bpf_dsq_move(..., SCX_DSQ_LOCAL_ON | remote_core)`：仅 patches 1+3 时 3/3 触发 `lockdep_assert_rq_held()` warning in `scx_prio_less()`（在 v6.18.66 上验证），v2 10/10 通过（0 warning）。
- `tools/testing/selftests/sched_ext/runner`：23/23 通过（需本地绕过与本案无关的 `select_cpu_vtime.bpf.c` 在 v6.18.67 的构建中断），无 kernel warning 或 lockdep splat。

以上为作者自测结果，已在 `kernel/sched/ext.c` 上复现并验证；未有第三方独立复现。v1 当时 6.18.66 与 6.12.120 的测试数据仍可参考（<a class="article-ref" href="/lkm/2026/12/02/sched-20261202-017-sched-ext-fix-this-rq-assumptions-in-dispatch-kfuncs.html">sched-20261202-017</a>）。

## 我可以参与的点

- **testing**：在 6.18.y（最新 6.18.x）与 6.12.y 上按 Kuba 的 SMT-2 `PR_SCHED_CORE` reproducer 复跑五组 `SCX_DSQ_LOCAL`/`core_sched_before()`/远程 `SCX_DSQ_LOCAL_ON` 场景及 `sched_ext/runner`，回帖 `Tested-by` 与结果。
- **review**：核对 patch 1 的 `SCX_CALL_OP*()` 快照/恢复在 6.18.y mask 参数与 `scx_kf_allow()/disallow()` 下的正确性；审 patch 2 `switch_rq_lock()` 的 `tracked` 判断在 `scx_dsq_move()` 中 `locked_rq` 与 `p_rq` 变化时的路径；确认 patch 3 删减 hunks 后 6.18.y 的 `SCX_DSQ_LOCAL` 解析语义与上游一致。
- **new_patch**：若 6.12.y 仍需修复且今日未发 v2，可补一份 6.12.y backport（含前置未回移说明与测试）；并调查 `select_cpu_vtime.bpf.c` 在 v6.18.67 的无关构建失败是否值得单独修复以便 CI 跑通。
- **discussion**：在原线程向 stable 维护者确认是否接受 AI 协助说明与 6.18.y 适配范围，并请求补齐缺失依赖的回移清单（已由 patch 1/2 完成）确认。

## 参考链接

- v2 cover（今天）: https://lore.kernel.org/all/20261208120928.224840-1-jpiecuch@google.com/
- v2 1/3: https://lore.kernel.org/all/20261208120928.224840-2-jpiecuch@google.com/
- v2 2/3: https://lore.kernel.org/all/20261208120928.224840-3-jpiecuch@google.com/
- v2 3/3: https://lore.kernel.org/all/20261208120928.224840-4-jpiecuch@google.com/
- v1 6.18.y 补丁: https://lore.kernel.org/all/20261201173537.1103264-1-jpiecuch@google.com/
- Sashiko 报告（v1 缺少前置依赖）: https://lore.kernel.org/all/sashiko-outbox-243916@kernel.org/
- tip-bot commit / stable backport: 未获取到
