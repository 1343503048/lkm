---
id: sched-20261126-021
date: '2026-11-26'
subject: 'sched, livepatch: Fix transition stall for CPU-bound tasks'
subsystem: sched
type: fix
status: under_review
severity: high
thread_root_msgid: <20261117045254.1048298-1-dylanbhatch@google.com>
lore_url: https://lore.kernel.org/all/20261126144151.GC83911@noisy.programming.kicks-ass.net/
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
  review_outcome: Peter 质疑 freezer 交互、批评 TIF 位不代表抢占状态，并给出 klp_try_to_freeze() 接入 freezer
    的示意 diff
upstream_commit: null
fixes_commit: 676e8cf70cb0
merged_branch: null
merge_assessment:
  likelihood: low
  blocking_issues:
  - 未回应 Peter 的 freezer 核心质疑
  - 未回应『TIF 位不代表抢占状态』的批评
  - 需评估是否按 klp_try_to_freeze() 方案改写
  next_action: 作者回复 freezer 场景分析并决定是否采用 try_to_freeze()/kthread_freezable_should_stop()
    接入方案
contribution_opportunities:
- kind: discussion
  description: 分析 CPU 密集循环在 suspend/hibernate 下的 freeze 行为并回答 Peter 的问题
- kind: testing
  description: 对比 v2 与 Peter 示意 diff 的 livepatch 转换 + freezer 压测
- kind: review
  description: 审阅 klp_try_to_freeze() 中 PF_NOFREEZE 豁免与 guard(preempt)() 的正确性
generated_at: '2026-11-26T23:55:00+08:00'
source_email_count: 3
related_articles:
- sched-20261122-003
- sched-20261125-013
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
- sched-20261126（今天）：**Peter Zijlstra 连续追问并把问题指向 freezer**——① 否定用 TIF 位判断抢占状态的思路（「That's broken. Preempt state is more than just the TIF bit.」）；② 在 v2 线程继续坚持前一天的疑问：没收到 v1 comment 的回复——「how isn't any of this a problem for the freezer?」，指出这类 CPU 密集循环同样会推迟冻结，而 livepatch 转换失效与 freezer 失效本质是同一类问题、应一起修；③ 提出应先让 `try_to_freeze()` / `kthread_freezable_should_stop()` 也做 livepatch 切换，再把这些调用加到缺少它们的循环里，并贴出示意 diff（在 `freezer.h` 的 `try_to_freeze()` 与 `kthread.c` 的 `kthread_freezable_should_stop()` 中调用新增的 `klp_try_to_freeze()`）。作者当日未回复，v3 未发出。

## 背景与问题

（承接 <a class="article-ref" href="/lkm/2026/11/22/sched-20261122-003-sched-livepatch-fix-transition-stall-for-cpu-bound-tasks.html">sched-20261122-003</a> → <a class="article-ref" href="/lkm/2026/11/25/sched-20261125-013-sched-livepatch-fix-transition-stall-for-cpu-bound-tasks.html">sched-20261125-013</a>）commit `676e8cf70cb0`（"sched,livepatch: Untangle cond_resched() and live-patching"）把 `klp_sched_try_switch()` 从 `cond_resched()` 移入 `__schedule()` 并以 `READ_ONCE(curr->__state) & TASK_FREEZABLE` 门控。这使 CPU 密集 kthread 或 `PF_USER_WORKER` 线程（如 `vhost-<pid>`）在内核循环中带 `cond_resched()` 打转时 livepatch 转换卡死：① CPU 上唯一可运行任务不会在 `sched_tick()` 被置 `TIF_NEED_RESCHED`，`klp_send_signals()` 的 `wake_up_state(TASK_INTERRUPTIBLE)` 对 TASK_RUNNING kthread 是 no-op，`_cond_resched()` 在 CONFIG_PREEMPTION=y 下也是 no-op；② 即便进入 `__schedule()`，`curr->__state` 无 `TASK_FREEZABLE` 也会被跳过。

v2 之后，Peter 今天的增量是把视角转向 **freezer**：kernel 里的 CPU 密集循环之所以能被「打断」，依赖的是 `cond_resched()`（PREEMPTION=y 下对它也是 no-op）或 `try_to_freeze()`/`kthread_freezable_should_stop()`；冻结与 livepatch 切换面临同样的「循环里没有检查点」问题。Peter 认为应当把两者统一处理：让 freezer 的检查点（`try_to_freeze()`/`kthread_freezable_should_stop()`）也执行 livepatch 切换。

## 技术方案

（承接 20261125-013 的 v2，2 补丁）v2：

- **1/2 `sched, livepatch: Fix transition stall for CPU-bound tasks`**（`Fixes: 676e8cf70cb0`，`Suggested-by: Josh Poimboeuf`）：`klp_sched_try_switch()` 去掉 `TASK_FREEZABLE` 门控，改内联检查 `TIF_PATCH_PENDING`；导出 `resched_cpu()` 声明；`klp_send_signals()` 中 `wake_up_state(task, TASK_INTERRUPTIBLE)` 若成功唤醒则 `continue`，否则对仍在运行的任务调 `resched_cpu()` 强制其经过 `__schedule()`。
- **2/2** 配套（selftest `test-cond-resched.sh` 等）验证 kthread 与用户任务两条路径。

今日 Peter 的建议（示意 diff）：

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

即把 livepatch 切换点嵌进 freezer 的检查函数（并对 `PF_NOFREEZE` 豁免、用 `guard(preempt)` 保护），然后「把这两个加到缺少它们的循环里」——以统一解决「patch 卡死」与「冻结延迟」这两个同源问题。Peter 还指出 `try_to_freezer()` / `kthread_freezable_should_stop()` 此前被忽略了，应该由它们来做 patch 切换。

## 版本演进与当前进展

*current_version: v2（2026-11-25，`<20261125041900.3243569-1-dylanbhatch@google.com>`，2 补丁）*。

- v1（11-22，`sched-20261122-003`）：`sched_tick()` hook + 内联 `TIF_PATCH_PENDING` 检查；Josh 建议改用 `klp_send_signals()`。
- v2（11-25）：按 Josh 方案重做；Peter 追问 freezer。
- 11-26（今天）：Peter 再次追问「这和 freezer 有什么关系/为什么不是 freezer 问题」，并给出把 `klp_try_to_freeze()` 接入 `try_to_freeze()` 与 `kthread_freezable_should_stop()` 的示意 diff；作者未回复，v3 未发出。

## Maintainer 意见与讨论焦点

- **Peter Zijlstra（sched 维护者）**：
  - 否定用 TIF 位代表抢占状态的做法（「That's broken. Preempt state is more than just the TIF bit.」）；
  - 核心质问：**未收到 v1 评论的回复——「how isn't any of this a problem for the freezer?」** 这类 CPU 密集循环同样会推迟冻结；「The intent was to make sure that a patch problem is a freezer problem and we fix both together.」；
  - 指出此前被忽略的 `try_to_freezer()` / `kthread_freezable_should_stop()` 也应承担 livepatch 切换，并给出示意 diff（见技术方案）。
- **Josh Poimboeuf（livepatch 维护者，前一日发言）**：此前提出用 `klp_send_signals()` 踢线程的方向（v2 已采纳）；今日未在缓存中回帖。
- **作者 Dylan Hatch**：今日未回复；v2 的「`resched_cpu()` 踢运行中任务」方案与 freezer 的关系尚未说清。
- 分歧：Peter 认为应从 freezer 侧统一解决（在两个冻结检查函数里做切换），v2 只解决了 patch 卡死而未处理冻结延迟；v2 的有效性/可接受性因此悬置。

## 合入评估

*likelihood=low*。v2 尚未回答 Peter 的核心质疑（freezer 交互），维护者明确表示要等答复且给出了不同方向的示意 diff；若作者不按 freezer 思路重构，很难继续推进。

*blocking_issues*：① 未回应 Peter 关于 freezer 的核心问题（CPU 密集循环是否也推迟冻结）；② 未回应「TIF 位不代表抢占状态」的批评；③ 需评估是否按 Peter 的 `klp_try_to_freeze()` 方案改写。

*next_action*：作者回复 Peter——分析 freezer 场景、说明 v3 是否采用 `try_to_freeze()`/`kthread_freezable_should_stop()` 接入方案。

## 效果评估

- v2 作者自述：新增 `test-cond-resched.sh` 等 livepatch kselftest 验证 kthread 与用户任务两条路径（测试结果细节未在缓存中获取到）；无性能数据。

## 我可以参与的点

- **discussion**：分析 CPU 密集循环在 freeze（system suspend/hibernate）下的真实行为，回答 Peter 的问题（`try_to_freeze()`/`kthread_freezable_should_stop()` 是否足以构成检查点）。
- **testing**：在 v2 与 Peter 示意 diff 两种方案下跑 livepatch 转换 + freezer 压力测试（kthread 自旋、`PF_USER_WORKER`、用户态长内核循环），回帖结果。
- **review**：审阅 `klp_try_to_freeze()` 中 `PF_NOFREEZE` 豁免与 `guard(preempt)()` 的正确性，以及 `try_to_freeze()` 在所有调用点的开销。

## 参考链接

- Peter 回复（TIF 批评）: https://lore.kernel.org/all/20261126140558.GF49833@noisy.programming.kicks-ass.net/
- Peter 关于 freezer 的追问: https://lore.kernel.org/all/20261126142919.GG49833@noisy.programming.kicks-ass.net/
- Peter 的示意 diff: https://lore.kernel.org/all/20261126144151.GC83911@noisy.programming.kicks-ass.net/
- v2 cover: https://lore.kernel.org/all/20261125041900.3243569-1-dylanbhatch@google.com/
- 前两日文章: <a class="article-ref" href="/lkm/2026/11/22/sched-20261122-003-sched-livepatch-fix-transition-stall-for-cpu-bound-tasks.html">sched-20261122-003</a>、<a class="article-ref" href="/lkm/2026/11/25/sched-20261125-013-sched-livepatch-fix-transition-stall-for-cpu-bound-tasks.html">sched-20261125-013</a>
