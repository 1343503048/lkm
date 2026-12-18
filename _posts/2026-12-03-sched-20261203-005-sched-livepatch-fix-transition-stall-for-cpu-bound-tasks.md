---
id: sched-20261203-005
date: '2026-12-03'
subject: 'sched, livepatch: Fix transition stall for CPU-bound tasks'
subsystem: sched
type: fix
status: under_review
severity: high
thread_root_msgid: <20261117045254.1048298-1-dylanbhatch@google.com>
lore_url: https://lore.kernel.org/all/CADBMgpzT3M-i3Gw0HW+qCvGLMJ7x58KMfVegnj7sGhOohR9YDA@mail.gmail.com/
authors:
- Dylan Hatch
maintainers_involved:
- Peter Zijlstra
current_version: v2
patch_series:
- version: v1
  msgid: <20261117045254.1048298-1-dylanbhatch@google.com>
  date: '2026-11-22'
  summary: sched_tick() hook + 内联 TIF_PATCH_PENDING 检查，去掉 TASK_FREEZABLE 门控
  review_outcome: Josh 担忧每 tick 强制抢占/栈回溯开销，建议改用 klp_send_signals() 踢线程
- version: v2
  msgid: <20261125041900.3243569-1-dylanbhatch@google.com>
  date: '2026-11-25'
  summary: 在 klp_send_signals() 对所有运行中任务调 resched_cpu()、唤醒可中断睡眠的 PF_USER_WORKER；新增
    selftest
  review_outcome: Peter 质疑 freezer 交互并给出 klp_try_to_freeze() 示意 diff；作者 12-03 回应 freezer/livepatch
    需求不一致并提议将 Peter 补丁作为补充纳入 v3
upstream_commit: null
fixes_commit: 676e8cf70cb0
merged_branch: null
merge_assessment:
  likelihood: medium
  blocking_issues:
  - Peter 对作者两点反例与『作为补充纳入』提议的回应未获取到
  - v3 未发出，klp_send_signals/resched_cpu 与 klp_try_to_freeze 是否并存待定
  - 作者未直接回应 Peter 对 TIF 位/抢占状态的批评
  - 非 ORC unwind 改善为主观判断，未见测试数据
  next_action: 作者发出 v3（把 klp_try_to_freeze() 作为补充并说明 PF_NOFREEZE selftest 覆盖）；Peter/Josh
    评审并回应 freezer 分工问题
contribution_opportunities:
- kind: discussion
  description: 梳理 PF_NOFREEZE/持锁 kthread/PF_USER_WORKER/用户任务在 freezer 与 livepatch
    路径覆盖矩阵并回帖
- kind: testing
  description: 在 v2、v3 与 Peter freezer 方案下对比 patch 2 selftest（PF_NOFREEZE、持锁 kthread、用户态长循环、suspend/hibernate）
- kind: review
  description: 审阅 klp_try_to_freeze() 的 PF_NOFREEZE 豁免、guard(preempt)、CONFIG_FREEZER=n
    语义及与 resched_cpu 的重复开销
generated_at: '2026-12-03T23:59:00+08:00'
source_email_count: 1
related_articles:
- sched-20261122-003
- sched-20261125-013
- sched-20261126-021
tags:
- preempt
- hang
title: 'sched, livepatch: Fix transition stall for CPU-bound tasks'
layout: article
---

## TL;DR

本文为增量更新，完整脉络见下。

- <a class="article-ref" href="/lkm/2026/11/22/sched-20261122-003-sched-livepatch-fix-transition-stall-for-cpu-bound-tasks.html">sched-20261122-003</a>：Dylan Hatch 的两补丁系列修复 livepatch 转换在 CPU 密集任务上的卡死：commit `676e8cf70cb0` 把 `klp_sched_try_switch()` 从 `cond_resched()` 挪进 `__schedule()` 并加 `TASK_FREEZABLE` 门控后，CPU 密集 kthread / `PF_USER_WORKER` 线程（如 vhost）在内核循环中打转时无法完成 livepatch 转换；livepatch 维护者 Josh Poimboeuf 当日回帖确认问题，担忧「每 tick 强制抢占+栈回溯」的开销，给出改用 `klp_send_signals()` 踢线程的替代方案。
- <a class="article-ref" href="/lkm/2026/11/25/sched-20261125-013-sched-livepatch-fix-transition-stall-for-cpu-bound-tasks.html">sched-20261125-013</a>：**v2 发出（2 补丁）**——完全采纳 Josh 的方向，去掉 `sched_tick()` hook 与 `TASK_FREEZABLE` 门控，改为在 `klp_send_signals()` 里对所有仍在运行的任务调用 `resched_cpu()`（含用户态长时间内核循环），并唤醒可中断睡眠的 `PF_USER_WORKER`；新增 `test-cond-resched.sh` 等 selftest。Peter Zijlstra 评审追问 freezer 如何处理此类任务。
- <a class="article-ref" href="/lkm/2026/11/26/sched-20261126-021-sched-livepatch-fix-transition-stall-for-cpu-bound-tasks.html">sched-20261126-021</a>：**Peter Zijlstra 连续追问并把问题指向 freezer**——否定用 TIF 位判断抢占状态的思路（「That's broken. Preempt state is more than just the TIF bit.」），坚持前一天的疑问「how isn't any of this a problem for the freezer?」，提出应先让 `try_to_freeze()` / `kthread_freezable_should_stop()` 也做 livepatch 切换并贴出示意 diff（新增 `klp_try_to_freeze()` 接入 `try_to_freeze()` 与 `kthread_freezable_should_stop()`）；作者当日未回复，v3 未发出。
- sched-20261203（今天）：**作者 Dylan Hatch 回复 Peter 的 freezer 质疑并为补丁辩护**。他为 v2 准备仓促漏掉 Peter 评论致歉，随后论证 freezer 与 livepatch 的需求/行为并不一致：① `PF_NOFREEZE` kthread 被 freezer 跳过，但仍必须被 livepatch，按 Peter 建议的 freezer-based 补丁其 patch 2 selftest 仍会失败；② 持锁的 kthread 无法被冻结（不能调 `try_to_freeze()`），但仍可被 livepatch，而 livepatch 一致性模型只要求被 patch 的函数不在执行，因此用 freezer 限制它属于不必要约束。他认为 Peter 的 `klp_try_to_freeze()` 补丁可以作为现有 patch 1 的**补充**——因为它能在没有 IRQ pt_regs frame 的情况下切换可冻结 kthread，或可缓解非 ORC 架构上的 unwind 问题——并询问是否应在 v3 中与 `klp_send_signals()` 逻辑一起纳入。本日缓存未见 Peter 回复，v3 未发出。

## 背景与问题

（承接 <a class="article-ref" href="/lkm/2026/11/22/sched-20261122-003-sched-livepatch-fix-transition-stall-for-cpu-bound-tasks.html">sched-20261122-003</a> → <a class="article-ref" href="/lkm/2026/11/25/sched-20261125-013-sched-livepatch-fix-transition-stall-for-cpu-bound-tasks.html">sched-20261125-013</a> → <a class="article-ref" href="/lkm/2026/11/26/sched-20261126-021-sched-livepatch-fix-transition-stall-for-cpu-bound-tasks.html">sched-20261126-021</a>）commit `676e8cf70cb0`（"sched,livepatch: Untangle cond_resched() and live-patching"）把 `klp_sched_try_switch()` 从 `cond_resched()` 移入 `__schedule()` 并以 `READ_ONCE(curr->__state) & TASK_FREEZABLE` 门控。这使 CPU 密集 kthread 或 `PF_USER_WORKER` 线程（如 `vhost-<pid>`）在内核循环中带 `cond_resched()` 打转时 livepatch 转换卡死：① CPU 上唯一可运行任务不会在 `sched_tick()` 被置 `TIF_NEED_RESCHED`，`klp_send_signals()` 的 `wake_up_state(TASK_INTERRUPTIBLE)` 对 TASK_RUNNING kthread 是 no-op，`_cond_resched()` 在 CONFIG_PREEMPTION=y 下也是 no-op；② 即便进入 `__schedule()`，`curr->__state` 无 `TASK_FREEZABLE` 也会被跳过。

Peter 前日把视角转向 **freezer**：kernel 里的 CPU 密集循环之所以能被「打断」，依赖的是 `cond_resched()`（PREEMPTION=y 下对它也是 no-op）或 `try_to_freeze()`/`kthread_freezable_should_stop()`；冻结与 livepatch 切换面临同样的「循环里没有检查点」问题，他主张让 freezer 的检查点也执行 livepatch 切换。今天的增量是作者对「应由 freezer 统一解决」这一质疑的反驳：freezer（suspend/hibernate 用）与 livepatch（一致性模型只保证被替换函数不在执行栈上）是不同需求，两者覆盖的任务集合不同——`PF_NOFREEZE` 与持锁 kthread 不能被冻结却必须被 livepatch。

## 技术方案

（承接 <a class="article-ref" href="/lkm/2026/11/25/sched-20261125-013-sched-livepatch-fix-transition-stall-for-cpu-bound-tasks.html">sched-20261125-013</a> 的 v2，2 补丁）v2：

- **1/2 `sched, livepatch: Fix transition stall for CPU-bound tasks`**（`Fixes: 676e8cf70cb0`，`Suggested-by: Josh Poimboeuf`）：`klp_sched_try_switch()` 去掉 `TASK_FREEZABLE` 门控，改内联检查 `TIF_PATCH_PENDING`；导出 `resched_cpu()` 声明；`klp_send_signals()` 中 `wake_up_state(task, TASK_INTERRUPTIBLE)` 若成功唤醒则 `continue`，否则对仍在运行的任务调 `resched_cpu()` 强制其经过 `__schedule()`。
- **2/2** 配套 selftest（`test-cond-resched.sh` 等）验证 kthread 与用户任务两条路径。

Peter 前日的建议（示意 diff，作者今天仍认可其可作为补充）：

```c
/* include/linux/freezer.h */
static inline bool try_to_freeze(void)
{
	might_sleep();
	klp_try_to_freeze();
	...
}
static inline bool try_to_freeze(void)   /* !CONFIG_FREEZER */
{
	klp_try_to_freeze();
	return false;
}

/* include/linux/livepatch_sched.h */
static __always_inline void klp_try_to_freeze(void)
{
	if (static_branch_unlikely(&klp_sched_try_switch_key) &&
	    !(current->flags & PF_NOFREEZE)) {
		guard(preempt)();
		__klp_sched_try_switch();
	}
}

/* kernel/kthread.c: kthread_freezable_should_stop() */
might_sleep();
klp_try_to_freeze();
```

**作者今天的回应要点（技术论证）**：

1. **`PF_NOFREEZE` kthread**：freezer 会跳过它们，但它们仍然必须被 livepatch；若采用 Peter 的 freezer-based 补丁，patch 2 的 selftest 仍然失败（作者以「the selftest in patch 2 still fails」说明）。
2. **持锁 kthread**：无法被冻结（不能调用 `try_to_freeze()`），但依然可以被 livepatch；livepatch 一致性模型只强制「被替换的函数不在执行」，把 livepatch 绑定到 freezer 能力上是不必要限制。
3. **互补性**：作者认为 `klp_try_to_freeze()` 可以作为现有 patch 1 的补充，因为它能 **在没有 IRQ pt_regs frame 的情况下切换可冻结 kthread**，可能缓解非 ORC 架构上的 unwind 问题；询问是否应在 v3 中与 `klp_send_signals()` 逻辑一起纳入（「Would it make sense to incorporate this (in addition to the klp_send_signals() logic) in a v3?」）。

## 版本演进与当前进展

*current_version: v2（2026-11-25，`<20261125041900.3243569-1-dylanbhatch@google.com>`，2 补丁）*。

- v1（11-22，<a class="article-ref" href="/lkm/2026/11/22/sched-20261122-003-sched-livepatch-fix-transition-stall-for-cpu-bound-tasks.html">sched-20261122-003</a>）：`sched_tick()` hook + 内联 `TIF_PATCH_PENDING` 检查；Josh 建议改用 `klp_send_signals()`。
- v2（11-25）：按 Josh 方案重做；Peter 追问 freezer。
- 11-26：Peter 再次追问 freezer、批评 TIF 位不代表抢占状态并给出 `klp_try_to_freeze()` 示意 diff；作者未回复（<a class="article-ref" href="/lkm/2026/11/26/sched-20261126-021-sched-livepatch-fix-transition-stall-for-cpu-bound-tasks.html">sched-20261126-021</a>）。
- **2026-12-03（今天）**：作者回复 Peter 的 freezer 质疑，指出 freezer 与 livepatch 在 `PF_NOFREEZE` 与持锁 kthread 上需求不一致、Peter 方案会让 patch 2 selftest 失败，并提议把 `klp_try_to_freeze()` 作为 patch 1 的补充纳入 v3（与 `klp_send_signals()` 逻辑并存）。v3 尚未发出，Peter 未回复。

## Maintainer 意见与讨论焦点

- **Peter Zijlstra（sched 维护者）**：
  - 前日否定用 TIF 位代表抢占状态（「That's broken. Preempt state is more than just the TIF bit.」）；
  - 核心质问「how isn't any of this a problem for the freezer?」，认为 patch 问题与 freezer 问题是同源、应一起修，并给出 `klp_try_to_freeze()` 接入 `try_to_freeze()`/`kthread_freezable_should_stop()` 的示意 diff；
  - 今日缓存未见其对作者辩解的回复。
- **Josh Poimboeuf（livepatch 维护者，前日发言）**：此前提出用 `klp_send_signals()` 踢线程的方向（v2 已采纳）；今日未在缓存中回帖。
- **作者 Dylan Hatch**：今日实质回应——承认准备 v2 时漏掉 Peter 评论而致歉，但坚持 freezer 与 livepatch 需求不一致（`PF_NOFREEZE` 与持锁 kthread 两个反例），提出把 Peter 的 `klp_try_to_freeze()` 作为补充而非替代纳入 v3，理由是对非 ORC 架构的 unwind 有益。
- 分歧仍在：Peter 要求以 freezer 检查点统一解决，作者认为应保留 `klp_send_signals()`/`resched_cpu()` 主逻辑并把 `klp_try_to_freeze()` 作为补充；作者尚未逐条回应「TIF 位不代表抢占状态」的批评（v2 已改为内联 `TIF_PATCH_PENDING` 检查，与抢占状态无直接关系，但未明确答复）。无 NAK。

## 合入评估

*likelihood=medium*。作者今天的回复把分歧从「回避」变为有具体技术依据的讨论：freezer 与 livepatch 在 `PF_NOFREEZE`/持锁 kthread 上确实需求不同，且他主动提出在 v3 中纳入 Peter 的 `klp_try_to_freeze()` 作为补充，涉及的是同一批检查点函数，妥协空间存在；但 Peter 的核心目标（把 freezer 与 livepatch 统一处理）尚未被接受，Peter 也未回应该论证，v3 未发出，且非 ORC unwind 的收益只是作者判断（未见数据）。

*blocking_issues*：
- Peter 对作者两点反例（`PF_NOFREEZE`、持锁 kthread）与「作为补充纳入」提议的回应未获取到；
- v3 未发出，是否同时包含 `klp_send_signals()`/`resched_cpu()` 与 `klp_try_to_freeze()` 待定；
- 作者未直接回应 Peter 对 TIF 位/抢占状态的批评；
- 「无 IRQ pt_regs frame 切换改善非 ORC unwind」为主观判断，未见测试数据。

*next_action*：作者按今天的论证发出 v3（建议明确把 `klp_try_to_freeze()` 作为补充并说明 patch 2 selftest 对 `PF_NOFREEZE` 的覆盖）；Peter 与 Josh 评审 v3 并回应 freezer 分工问题。

## 效果评估

- v2 作者自述：新增 `test-cond-resched.sh` 等 livepatch kselftest 验证 kthread 与用户任务两条路径；无性能数据。
- 今天作者提到其 patch 2 selftest 在 Peter 的 freezer-based 方案下「still fails」（用于证明必要性），但未给出 v2 在 v3 草案/补充方案下的新测试结果。
- 「无 IRQ pt_regs frame 切换可缓解非 ORC 架构 unwind 问题」为作者主观判断，未见实测或 unwind 日志。整体仍无量化性能数据。

## 我可以参与的点

- **discussion**：梳理 `PF_NOFREEZE` kthread、持锁 kthread、`PF_USER_WORKER` 与普通用户任务在 freezer 与 livepatch 两条路径下的覆盖矩阵，判断把 `klp_try_to_freeze()` 作为补充（而非替代）能否同时满足 Peter 的 freezer 一致性与作者的 `PF_NOFREEZE` 需求，并把分析回帖。
- **testing**：在 v2、v3 草案及 Peter 的 freezer-based 方案下，分别跑 livepatch 转换 + freezer 压力测试（`PF_NOFREEZE` 自旋 kthread、持锁 kthread、`PF_USER_WORKER`、用户态长内核循环、system suspend/hibernate），对比 patch 2 selftest 结果并给出失败/通过清单。
- **review**：审阅 v3 中 `klp_try_to_freeze()` 的 `PF_NOFREEZE` 豁免、`guard(preempt)()` 与 `try_to_freeze()` 各调用点的开销，以及在 `CONFIG_FREEZER=n` 分支下的语义；确认 `resched_cpu()` 踢线程与 `klp_try_to_freeze()` 是否会有重复开销或状态冲突。

## 参考链接

- 作者今日回复（freezer 论证与 v3 提议）: https://lore.kernel.org/all/CADBMgpzT3M-i3Gw0HW+qCvGLMJ7x58KMfVegnj7sGhOohR9YDA@mail.gmail.com/
- Peter 回复（TIF 批评）: https://lore.kernel.org/all/20261126140558.GF49833@noisy.programming.kicks-ass.net/
- Peter 关于 freezer 的追问: https://lore.kernel.org/all/20261126142919.GG49833@noisy.programming.kicks-ass.net/
- Peter 的示意 diff（今日回复目标）: https://lore.kernel.org/all/20261126144151.GC83911@noisy.programming.kicks-ass.net/
- v2 cover: https://lore.kernel.org/all/20261125041900.3243569-1-dylanbhatch@google.com/
- 前日文章: <a class="article-ref" href="/lkm/2026/11/22/sched-20261122-003-sched-livepatch-fix-transition-stall-for-cpu-bound-tasks.html">sched-20261122-003</a>、<a class="article-ref" href="/lkm/2026/11/25/sched-20261125-013-sched-livepatch-fix-transition-stall-for-cpu-bound-tasks.html">sched-20261125-013</a>、<a class="article-ref" href="/lkm/2026/11/26/sched-20261126-021-sched-livepatch-fix-transition-stall-for-cpu-bound-tasks.html">sched-20261126-021</a>
