# sched_ext: Fix this_rq() assumptions in dispatch kfuncs

## TL;DR

Kuba Piecuch 向 6.18.y 与 6.12.y 两个 stable 分支分别提交同一 backport（原 patch 作者 Tejun Heo，上游 commit `3dd52416e44a70bc993adb96d2e0d71b9ea21359`）：core scheduling 下 `ops.dispatch()` 可能为 SMT sibling rq 执行、运行 CPU 与实际被 dispatch 的 rq 不同，而多个 kfunc 路径假定二者一致，导致 `scx_dsq_move()` 错走 unlocked 分支并在已持 dispatched rq lock 上再取 src rq lock（可死锁）、`scx_bpf_sub_dispatch()` 用 NULL 的 `sub_dispatch_prev`、`finish_dispatch()`/`scx_bpf_dsq_reenq()`/`scx_bpf_dsq_nr_queued()` 把 `SCX_DSQ_LOCAL` 解析到 `this_rq()` 而非被 dispatch 的 rq。修复用 `scx_locked_rq()` 跟踪被 dispatch 的 rq。提交当日 Kuba 在两个线程分别给出 v6.18.66 与 v6.12.120 的测试结果（自写 SMT-2 reproducer + runner 全过），但随后**自行回复「Do not apply this patch」**——Sashiko 发现必须先回移两个其它前置 commit 才能应用此补丁。

## 背景与问题

原 patch（Tejun Heo）问题描述：core scheduling 下 dispatch 发生在 core-wide pick 内、可瞄准 sibling rq，因此 `ops.dispatch()` 可能在与被 dispatch rq 不同的 CPU 上执行。多处 kfunc 假定二者总是一致：

- `scx_dsq_move()` 通过 `this_rq()` 的 rq flags 判断是否持 rq lock 并据此 lock dance；为 sibling dispatch 时会走 unlocked 分支，在已持 dispatched rq lock 之上再获取 source rq lock，可能死锁。
- `scx_bpf_sub_dispatch()` 用其 stashed `sub_dispatch_prev` dispatch `this_rq()`，而为 sibling dispatch 时该值为 NULL。
- `finish_dispatch()`、`scx_bpf_dsq_reenq()`、`scx_bpf_dsq_nr_queued()` 把 `SCX_DSQ_LOCAL` 解析到 `this_rq()` 的 local DSQ 而非被 dispatch rq 的；后两者也可从其它 rq-locked op 调用，此时 `SCX_DSQ_LOCAL` 应解析到该 op 的 rq——这也会改变无 core scheduling 时的行为（如 `ops.enqueue()` 在唤醒 CPU 上处理远程唤醒），且是有意为之：哪个 CPU 执行 op 是偶然的，op 所在 rq 才是其操作对象，解析应与插入侧一致（`SCX_DSQ_LOCAL` dispatch 落在 task 的 rq）。
- `Fixes: 4c95380701f5 ("sched/ext: Fold balance_scx() into pick_task_scx()")`；`Cc: stable@vger.kernel.org # v6.19+`。

6.18.y/6.12.y 需要 backport 的原因（Kuba 的 changelog 说明）：虽然上游 `Fixes` 标 v6.19+，但该 bug 影响 6.18.y（以及 6.12.y），因为自 commit `7b0888b7cc19 ("sched_ext: Implement core-sched support")` 起 `balance_scx()` 在 core scheduling 下会对 SMT sibling rqs 跑 `balance_one()`。

## 技术方案

修复用 `scx_locked_rq()` 跟踪 dispatched rq（ops 调用前后置为该 rq、unlocked 上下文为 NULL）。两个 backport 的适配差异：

- **6.18.y**（`kernel/sched/ext.c`，+27/-20）：路径改用 `kernel/sched/ext.c`，`switch_rq_lock()` 换成 `raw_spin_rq_unlock()`/`raw_spin_rq_lock()`，保留 `scx_breather()`，删除 6.18.y 不存在的 `scx_bpf_sub_dispatch()` 与 `scx_bpf_dsq_reenq()` hunks；`finish_dispatch()` 传 `rq` 而非 `this_rq()`；`scx_dsq_move()` 用 `locked_rq = scx_locked_rq()` 决定 lock dance，目标 DSQ 用 `find_dsq_for_dispatch(sch, locked_rq ?: this_rq(), ...)`；`scx_bpf_dsq_nr_queued(SCX_DSQ_LOCAL)` 用 `(scx_locked_rq() ?: this_rq())->scx.local_dsq.nr` 并更新 kfunc 文档说明 `SCX_DSQ_LOCAL` 解析到 op 锁定 rq 或调用 CPU rq。
- **6.12.y**（`kernel/sched/ext.c`，+30/-20）：路径改用 `kernel/sched/ext.c` 与 `scx_dispatch_from_dsq()`，同样替换锁函数、删除不存在 hunks；6.12.y 缺 `scx_locked_rq()`，故当 `SCX_KF_DISPATCH` 置位时从 `scx_dsp_ctx->rq` 解析 dispatched rq（`balance_one()` 是其唯一调用者且总是初始化 `dspc->rq`）；非 dispatch 的 rq-locked ops（如远程唤醒 `ops.enqueue()`）在 `scx_bpf_dsq_nr_queued(SCX_DSQ_LOCAL)` 仍用 `this_rq()`。

两个 backport 均由 Kuba 署名提交（`Signed-off-by: Kuba Piecuch`），注明在 AI 编码助手协助下准备并人工复核/验证。

## 版本演进与当前进展

*current_version: 6.18.y / 6.12.y（2026-12-02，`<20261201173537.1103264-1-jpiecuch@google.com>` 与 `<20261201173846.2308513-1-jpiecuch@google.com>`）*。

- 上游主线补丁：commit `3dd52416e44a70bc993adb96d2e0d71b9ea21359`（Tejun Heo；`Fixes: 4c95380701f5`，`Cc: stable # v6.19+`）。
- 2026-12-02（今天）：Kuba 分别发 6.18.y 与 6.12.y backport 并测试；随后（约 02:46）在 6.18.y 线程回复：**Do not apply this patch**，并链接 Sashiko 报告 `sashiko-outbox-243916@kernel.org`，指出 Sashiko 发现合法问题，需要先回移两个其它前置 commit 才能应用此补丁。6.12.y 线程未单独收到撤回消息，但同一问题应适用。

## Maintainer 意见与讨论焦点

- **Kuba Piecuch（backport 提交者）**：给出两个版本详细测试结果；主动撤回并说明缺少两个 prerequisite commits 的 backport（未在缓存中列出具体是哪两个）。
- **Tejun Heo（sched_ext 维护者、原补丁作者）**：本日缓存未见对 backport 的直接回复；patch 由其署名，问题与修法出自其上游补丁。
- **Sashiko（AI review bot）**：指出该 backport 缺少前置依赖的问题（原始报告链接见参考链接）；未在本日缓存正文中展开具体两个 commit。
- 无维护者 NAK；backport 当前处于「不要应用」状态。

## 合入评估

*likelihood=low*。上游修法明确、原 commit 已在主线（`3dd52416e44a70`），但两个 stable backport 目前被作者明确要求不要应用，需先回移两个前置 commit 并重新验证；因此 stable 分支当前不会合入。*blocking_issues*：① 需确认并回移两个前置 commit（Sashiko 报告的依赖，具体 commit 未获取到）；② 回移后需重新适配与测试 6.18.y/6.12.y；③ 6.12.y 线程需同步撤回/更新。*next_action*：Kuba 或 stable 维护者补齐前置依赖 backport 后重发；stable 维护者暂不应用现有补丁。

## 效果评估

Kuba 给出的 backport 测试（均带 `CONFIG_SCHED_CORE=y`、`CONFIG_PROVE_LOCKING=y`、SMT-2 4-CPU VM）：

- **6.18.66**（另 `CONFIG_DEBUG_ATOMIC_SLEEP=y`）：自写 SMT-2 `PR_SCHED_CORE` BPF reproducer 调用 sibling `ops.dispatch()`：`scx_bpf_dsq_insert(SCX_DSQ_LOCAL)` 未打补丁 5/5 失败（wrong CPU）、打后 5/5 通过（0 wrong CPU）；`scx_bpf_dsq_nr_queued(SCX_DSQ_LOCAL)` 未打 5/5 mismatch、打后 5/5 通过；`scx_bpf_dsq_move(..., SCX_DSQ_LOCAL)` 未打 3/3 出现 lockdep possible recursive locking + deadlock、打后 5/5 通过（0 wrong CPU、0 lockdep）。sched_ext runner 23/23 通过（需本地绕过与之无关的 `select_cpu_vtime.bpf.c` 在 v6.18.66 的构建问题），无 kernel warning/lockdep splat。
- **6.12.120**（另 `CONFIG_SCHED_DEBUG=y`、`CONFIG_DEBUG_ATOMIC_SLEEP=y`）：同类 reproducer：`scx_bpf_dispatch(SCX_DSQ_LOCAL)` 未打 5/5 wrong CPU、打后 5/5 通过；`scx_bpf_dsq_nr_queued` 未打 5/5 mismatch、打后 5/5 通过；`scx_bpf_dispatch_from_dsq(..., SCX_DSQ_LOCAL)` 未打 3/3 lockdep recursive locking + deadlock、打后 5/5 通过；sched_ext runner 21/21 通过，无 warning/lockdep。
- 以上测试在撤回前完成；前置依赖缺失问题由 Sashiko 静态发现，未在缓存中给出复现。

## 我可以参与的点

- **testing**：在 6.18.y/6.12.y 上确认 Sashiko 指出的两个前置 commit 依赖，补齐回移后重跑 Kuba 的 SMT-2 `SCX_DSQ_LOCAL` 三组 reproducer 与 sched_ext runner，把结果回帖支持重新提交。
- **review**：核对 6.12.y 用 `scx_dsp_ctx->rq` 解析 dispatched rq 的条件（`SCX_KF_DISPATCH`）是否覆盖所有 sibling dispatch 路径，以及 `SCX_DSQ_LOCAL` 语义变化对不同版本用户态可观察行为的影响。
- **discussion**：在原线程请求列出缺失的两个 prerequisite commits 与具体失败场景，便于 stable 维护者判断是否值得先回移。

## 参考链接

- 6.18.y 补丁: https://lore.kernel.org/all/20261201173537.1103264-1-jpiecuch@google.com/
- 6.12.y 补丁: https://lore.kernel.org/all/20261201173846.2308513-1-jpiecuch@google.com/
- Kuba 撤回回复: https://lore.kernel.org/all/DN9MAIZ8BM6F.CG91AXVHERNO@google.com/
- Sashiko 发现: https://lore.kernel.org/all/sashiko-outbox-243916@kernel.org/

---
id: sched-20261202-017
date: '2026-12-02'
subject: "sched_ext: Fix this_rq() assumptions in dispatch kfuncs"
subsystem: sched
type: fix
status: stalled
severity: high
thread_root_msgid: "<20261201173537.1103264-1-jpiecuch@google.com>"
lore_url: "https://lore.kernel.org/all/20261201173537.1103264-1-jpiecuch@google.com/"
authors: [Tejun Heo, Kuba Piecuch]
maintainers_involved: []
current_version: "6.18.y/6.12.y"
patch_series:
  - version: "6.18.y"
    msgid: "<20261201173537.1103264-1-jpiecuch@google.com>"
    date: '2026-12-02'
    summary: "6.18.y backport：用 scx_locked_rq() 取代 this_rq()，修 sibling dispatch 锁错误与 DSQ 解析"
    review_outcome: "Kuba 测试 v6.18.66 通过后因 Sashiko 发现缺两个前置 commit 撤回（Do not apply）"
  - version: "6.12.y"
    msgid: "<20261201173846.2308513-1-jpiecuch@google.com>"
    date: '2026-12-02'
    summary: "6.12.y backport：用 scx_dsp_ctx->rq 在 dispatch 上下文解析 dispatched rq"
    review_outcome: "Kuba 测试 v6.12.120 通过；同 6.18.y 受前置依赖缺失影响"
upstream_commit: "3dd52416e44a"
fixes_commit: "4c95380701f5"
merged_branch: null
merge_assessment:
  likelihood: low
  blocking_issues:
    - "Sashiko 指出需先回移两个其它前置 commit（具体 commit 未获取到）"
    - "回移后需重新适配与测试 6.18.y/6.12.y"
    - "6.12.y 线程需同步撤回/更新"
  next_action: "Kuba/stable 维护者补齐前置依赖 backport 后重发；暂不应用现有补丁"
contribution_opportunities:
  - kind: testing
    description: "确认两个前置 commit 并补齐回移后重跑 SMT-2 SCX_DSQ_LOCAL reproducer 与 sched_ext runner"
  - kind: review
    description: "核对 6.12.y 的 scx_dsp_ctx->rq 条件与 SCX_DSQ_LOCAL 语义变化"
  - kind: discussion
    description: "请求列出缺失的前置 commit 与失败场景"
generated_at: "2026-12-02T23:59:00+08:00"
source_email_count: 3
related_articles: []
tags: [sched_ext, core_sched, hyperthreading]
---
