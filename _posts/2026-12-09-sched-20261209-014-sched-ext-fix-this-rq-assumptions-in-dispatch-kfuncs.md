---
id: sched-20261209-014
date: '2026-12-09'
subject: 'sched_ext: Fix this_rq() assumptions in dispatch kfuncs'
subsystem: sched
type: fix
status: merged_stable
severity: high
thread_root_msgid: <20261201173537.1103264-1-jpiecuch@google.com>
lore_url: https://lore.kernel.org/all/20261201173537.1103264-1-jpiecuch@google.com/
authors:
- Tejun Heo
- Kuba Piecuch
maintainers_involved:
- Sasha Levin
current_version: 6.18.y/6.12.y
patch_series:
- version: 6.18.y
  msgid: <20261201173537.1103264-1-jpiecuch@google.com>
  date: '2026-12-02'
  summary: 6.18.y backport：用 scx_locked_rq() 取代 this_rq()，修 sibling dispatch 锁错误与
    SCX_DSQ_LOCAL 解析
  review_outcome: Kuba 测试 v6.18.66 通过后因缺前置 commit 撤回；12-09 Sasha Levin 回复 Queued the
    series for 6.18
- version: 6.12.y
  msgid: <20261201173846.2308513-1-jpiecuch@google.com>
  date: '2026-12-02'
  summary: 6.12.y backport：用 scx_dsp_ctx->rq 在 dispatch 上下文解析 dispatched rq
  review_outcome: Kuba 测试 v6.12.120 通过；12-09 Sasha Levin 回复 Queued for 6.12
upstream_commit: 3dd52416e44a
fixes_commit: 4c95380701f5
merged_branch: stable-queue (6.12.y / 6.18.y)
merge_assessment:
  likelihood: merged
  blocking_issues: []
  next_action: 等待 6.12.y/6.18.y stable release 发布并核对包含该修复及随行前置 commit
contribution_opportunities:
- kind: testing
  description: 在 6.12.y/6.18.y 新 stable 或 stable queue 上运行 SMT-2 core scheduling +
    sched_ext 复现器验证 SCX_DSQ_LOCAL 与锁路径
- kind: review
  description: 核对 6.12.y scx_dsp_ctx->rq 与 6.18.y scx_locked_rq() 在 enqueue/select_cpu
    等非 dispatch 路径的语义差异
- kind: discussion
  description: 在 stable 线程确认前置 commit 清单与最终 release 版本
generated_at: '2026-12-09T23:59:00+08:00'
source_email_count: 2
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

- <a class="article-ref" href="/lkm/2026/12/02/sched-20261202-017-sched-ext-fix-this-rq-assumptions-in-dispatch-kfuncs.html">sched-20261202-017</a>：Kuba Piecuch 向 6.18.y 与 6.12.y 两个 stable 分支分别提交同一 backport（原 patch 作者 Tejun Heo，上游 commit `3dd52416e44a70bc993adb96d2e0d71b9ea21359`）：core scheduling 下 `ops.dispatch()` 可能为 SMT sibling rq 执行、运行 CPU 与实际被 dispatch 的 rq 不同，而多个 kfunc 路径假定二者一致，导致 `scx_dsq_move()` 错走 unlocked 分支并在已持 dispatched rq lock 上再取 src rq lock（可死锁）、`scx_bpf_sub_dispatch()` 用 NULL 的 `sub_dispatch_prev`、`finish_dispatch()`/`scx_bpf_dsq_reenq()`/`scx_bpf_dsq_nr_queued()` 把 `SCX_DSQ_LOCAL` 解析到 `this_rq()` 而非被 dispatch 的 rq。修复用 `scx_locked_rq()` 跟踪被 dispatch 的 rq。提交当日 Kuba 在两个线程分别给出 v6.18.66 与 v6.12.120 测试结果（自写 SMT-2 reproducer + runner 全过），但随后**自行回复「Do not apply this patch」**——Sashiko 发现必须先回移两个其它前置 commit 才能应用此补丁。
- sched-20261209（今天）：**stable 处理出现转机**——Sasha Levin 分别回复 6.12.y 线程「Queued for 6.12, thanks.」与 6.18.y 线程「Queued the series for 6.18, thanks.」，表明两条 stable backport 已被放入对应 stable queue（6.12.y / 6.18.y）；此前「先回移两个前置 commit」的障碍看来已得到处理（具体前置 commit 处理方式未在今日缓存中说明）。

## 背景与问题

- <a class="article-ref" href="/lkm/2026/12/02/sched-20261202-017-sched-ext-fix-this-rq-assumptions-in-dispatch-kfuncs.html">sched-20261202-017</a>：core scheduling 下 dispatch 发生在 core-wide pick 内、可瞄准 sibling rq，因此 `ops.dispatch()` 可能在与被 dispatch rq 不同的 CPU 上执行；多处 kfunc 假定二者总一致：`scx_dsq_move()` 通过 `this_rq()` 的 rq flags 判断是否持 rq lock，为 sibling dispatch 时会走 unlocked 分支并在已持 dispatched rq lock 上再取 source rq lock（可能死锁）；`scx_bpf_sub_dispatch()` 用 stashed `sub_dispatch_prev` dispatch `this_rq()`，sibling dispatch 时该值为 NULL；`finish_dispatch()`、`scx_bpf_dsq_reenq()`、`scx_bpf_dsq_nr_queued()` 把 `SCX_DSQ_LOCAL` 解析到 `this_rq()` 的 local DSQ 而非被 dispatch rq 的。上游 `Fixes: 4c95380701f5 ("sched/ext: Fold balance_scx() into pick_task_scx()")`，`Cc: stable@vger.kernel.org # v6.19+`；但 6.18.y/6.12.y 也受影响，因为自 `7b0888b7cc19 ("sched_ext: Implement core-sched support")` 起 `balance_scx()` 在 core scheduling 下会对 SMT sibling rqs 跑 `balance_one()`。当时 Kuba 测试通过后因 Sashiko 指出缺两个前置 commit 而自行撤回（Do not apply）。
- sched-20261209（今天）：Sasha Levin 的回复表明 6.12.y 与 6.18.y 两路 backport 已被 stable 接受进入队列；此前阻塞的「缺两个前置 commit」问题已不再阻止排队（细节未获取到）。

## 技术方案

- <a class="article-ref" href="/lkm/2026/12/02/sched-20261202-017-sched-ext-fix-this-rq-assumptions-in-dispatch-kfuncs.html">sched-20261202-017</a>：修复用 `scx_locked_rq()` 跟踪 dispatched rq（ops 调用前后置为该 rq、unlocked 上下文为 NULL）。6.18.y backport（`kernel/sched/ext.c` +27/-20）：`switch_rq_lock()` 换成 `raw_spin_rq_unlock()`/`raw_spin_rq_lock()`，保留 `scx_breather()`，删除 6.18.y 不存在的 `scx_bpf_sub_dispatch()` 与 `scx_bpf_dsq_reenq()` hunks；`finish_dispatch()` 传 `rq` 而非 `this_rq()`；`scx_dsq_move()` 用 `locked_rq = scx_locked_rq()` 决定 lock dance，目标 DSQ 用 `find_dsq_for_dispatch(sch, locked_rq ?: this_rq(), ...)`；`scx_bpf_dsq_nr_queued(SCX_DSQ_LOCAL)` 用 `(scx_locked_rq() ?: this_rq())->scx.local_dsq.nr` 并更新 kfunc 文档。6.12.y backport（+30/-20）：6.12.y 缺 `scx_locked_rq()`，当 `SCX_KF_DISPATCH` 置位时从 `scx_dsp_ctx->rq` 解析 dispatched rq（`balance_one()` 是唯一调用者且总初始化 `dspc->rq`）；非 dispatch 的 rq-locked ops 在 `scx_bpf_dsq_nr_queued(SCX_DSQ_LOCAL)` 仍用 `this_rq()`。两个 backport 均由 Kuba 署名（注明在 AI 编码助手协助下准备并人工复核/验证）。
- sched-20261209（今天）：无新代码变化；Sasha Levin 对 6.12.y 与 6.18.y 的 backport 分别回复排队（queued），即按上述 6.12.y/6.18.y 适配版本进入 stable queue。

## 版本演进与当前进展

*current_version: 6.12.y / 6.18.y（backport，上游 commit `3dd52416e44a`）*。

- **2026-12-02**：Kuba 向 6.18.y 与 6.12.y 发出 backport，测试 v6.18.66 与 v6.12.120 通过；因 Sashiko 指出缺两个前置 commit 而自行回复「Do not apply this patch」，状态停滞。
- **2026-12-09（今天）**：Sasha Levin 回复「Queued for 6.12, thanks.」（6.12.y 线程）与「Queued the series for 6.18, thanks.」（6.18.y v2 0/3 线程），两路 backport 进入 stable 队列，进入等待 stable 新版本发布阶段。

## Maintainer 意见与讨论焦点

- **Sasha Levin（stable 维护者）**：今日确认 6.12.y backport 已排队、6.18.y 系列已排队；未提出进一步技术问题，也未在今日邮件中说明前置 commit 的具体处理方式。
- 前序（2026-12-02）：Sashiko 指出必须先回移两个其它前置 commit；Kuba 据此撤回并要求不要应用；今日排队说明该阻塞已通过某种方式解决（细节未获取到）。
- 无新 NAK/分歧。

## 合入评估

*likelihood=merged*。两条 backport 已由 stable 维护者 Sasha Levin 明确回复进入 6.12.y 与 6.18.y 的 stable queue（「Queued for 6.12」「Queued the series for 6.18」），上游修复 commit 为 `3dd52416e44a`（`Fixes: 4c95380701f5`）。*blocking_issues*：无（排队阶段）；待确认最终进入哪些 stable 发行版本号及前置 commit 如何随行。*next_action*：等待 6.12.y/6.18.y 对应 stable release 发布并核对包含该修复；*merged_branch*：stable queue（6.12.y / 6.18.y）。

## 效果评估

前序 Kuba 测试（2026-12-02）：在两个线程分别提供 v6.18.66 与 v6.12.120 的测试结果（自写 SMT-2 reproducer + sched_ext runner 全过）；当时未给出量化性能数据。今日无新测试数据。

## 我可以参与的点

- **testing**：在 6.12.y/6.18.y 发布对应 stable 版本后（或从 stable queue 提前取分支）运行 SMT-2 core scheduling + sched_ext 复现器，验证 `scx_dsq_move()` 不再错走 unlocked 分支、`SCX_DSQ_LOCAL` 解析到被 dispatch 的 rq。
- **review**：核对 6.12.y 用 `scx_dsp_ctx->rq` 与 6.18.y 用 `scx_locked_rq()` 的两套解析在 `ops.enqueue()` 远程唤醒、`ops.select_cpu()` 等非 dispatch 路径上的语义差异。
- **discussion**：在 stable 线程确认随行前置 commit 清单与最终 release 版本，便于回归验证。

## 参考链接

- Kuba 6.18.y backport: https://lore.kernel.org/all/20261201173537.1103264-1-jpiecuch@google.com/
- Kuba 6.12.y backport: https://lore.kernel.org/all/20261201173846.2308513-1-jpiecuch@google.com/
- Sasha Levin 回复 6.12.y（Queued）: https://lore.kernel.org/all/2026-12-08-1-daily-reply-0021@kernel.org/
- Sasha Levin 回复 6.18.y（Queued the series）: https://lore.kernel.org/all/2026-12-08-1-daily-reply-0020@kernel.org/
- lore thread: https://lore.kernel.org/all/20261201173537.1103264-1-jpiecuch@google.com/
- tip-bot commit: 未获取到
- stable backport: https://lore.kernel.org/all/2026-12-08-1-daily-reply-0021@kernel.org/
