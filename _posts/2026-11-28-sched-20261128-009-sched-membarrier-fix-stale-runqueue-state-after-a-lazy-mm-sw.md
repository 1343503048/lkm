---
id: sched-20261128-009
date: '2026-11-28'
subject: 'sched/membarrier: Fix stale runqueue state after a lazy mm switch'
subsystem: sched
type: bug
status: under_review
severity: critical
thread_root_msgid: <20261127185822.158216-1-mathieu.desnoyers@efficios.com>
lore_url: https://lore.kernel.org/all/20261127185822.158216-1-mathieu.desnoyers@efficios.com/
authors:
- Mathieu Desnoyers
maintainers_involved: []
current_version: v2
patch_series:
- version: v1
  msgid: <20261113131903.157186-2-mathieu.desnoyers@efficios.com>
  date: '2026-11-13'
  summary: membarrier_switch_mm() 改传 prev->mm 以强制刷新 lazy TLB / exit 场景的 rq->membarrier_state
  review_outcome: RFC 刚发出，暂无回复
- version: v2
  msgid: <20261127185822.158216-2-mathieu.desnoyers@efficios.com>
  date: '2026-11-28'
  summary: 正式 PATCH v2 重发，补 Fixes/Cc stable 并扩充 sched.h 注释说明借用 mm 场景不可跳过
  review_outcome: 当日无维护者回复
upstream_commit: null
fixes_commit: 227a4aadc75b
merged_branch: null
merge_assessment:
  likelihood: medium
  blocking_issues:
  - 尚无维护者 review/Ack
  - 16 补丁系列其余补丁需一并评审（本日缓存仅见 01/16、02/16）
  next_action: 等待 membarrier/调度维护者评审 v2 系列并确认 prev->mm 改动无副作用
contribution_opportunities:
- kind: testing
  description: 复跑 lazy TLB 借用与 thread 退出两条触发链，验证修复后 IPI 恢复送达
- kind: review
  description: 核查 prev->mm 与 prev->active_mm 在 lazy TLB/exit_mm/kthread_unuse_mm 路径的语义差异
generated_at: '2026-11-29T09:00:00+08:00'
source_email_count: 2
related_articles:
- sched-20261113-003
tags:
- preempt
- crash
title: 'sched/membarrier: Fix stale runqueue state after a lazy mm switch'
layout: article
---

## TL;DR

本文为增量更新，完整脉络见下。

- <a class="article-ref" href="/lkm/2026/11/13/sched-20261113-003-sched-membarrier-fix-stale-runqueue-state-after-a-lazy-mm-sw.html">sched-20261113-003</a>：Mathieu Desnoyers（membarrier 机制作者）发 RFC 系列（16 补丁）的修复之一：`MEMBARRIER_CMD_GLOBAL_EXPEDITED` 依赖 `rq->membarrier_state` 定位要发 IPI 的 CPU，但 `membarrier_switch_mm()` 用 `prev->active_mm` 与 `next->mm` 比较，导致 lazy TLB 借用与 thread 退出的两处场景下 runqueue 状态过期，注册进程在需要屏障时漏收 IPI——用户态看到的是内存排序失败，可能 free 掉注册进程仍在使用的内存（UAF）。修复改为传 `prev->mm`。已在 v7.4-rc2 上复现（1000 次命令对注册进程 0 次 IPI）。
- <a class="article-ref" href="/lkm/2026/11/28/sched-20261128-009-sched-membarrier-fix-stale-runqueue-state-after-a-lazy-mm-sw.html">sched-20261128-009</a>（今天）：**该修复以正式 PATCH v2 系列（16 补丁）重发**——`[PATCH v2 01/16]` 加入 `Fixes: 227a4aadc75b ("sched/membarrier: Fix p->mm->membarrier_state racy load")` 与 `Cc: stable@vger.kernel.org`，核心逻辑仍为 `membarrier_switch_mm()` 改传 `prev->mm`（并在 `kernel/sched/sched.h` 扩充注释说明为何不能跳过借用 mm 的场景）；当日缓存未见维护者回复。

## 背景与问题

（承接 <a class="article-ref" href="/lkm/2026/11/13/sched-20261113-003-sched-membarrier-fix-stale-runqueue-state-after-a-lazy-mm-sw.html">sched-20261113-003</a>）`MEMBARRIER_CMD_GLOBAL_EXPEDITED` 会给每个运行注册进程的 CPU 发 IPI，它靠 `rq->membarrier_state`（mm 状态的 per-runqueue 副本）定位这些 CPU。commit `227a4aadc75b`（"sched/membarrier: Fix p->mm->membarrier_state racy load"）引入该副本；调度器在两次 mm 切换之间更新它；注册发生时发 IPI 更新仍在运行该 mm 的 runqueue。

`membarrier_switch_mm()` 比较 `prev->active_mm` 与 `next->mm`，所以当 prev 只是**借用** mm 时也跳过更新——两种情况会使副本过期：

- **Case 1**：进程注册期间，另一 CPU 上有个 lazy TLB 内核线程借用了它的 mm。CPU0 上的状态副本停在 0，注册方（在 CPU1）只更新自己 rq 的状态，CPU0 因 idle 无 IPI——之后 CPU0 恢复运行该进程时旧状态 0 未刷新，后续 GLOBAL_EXPEDITED 不给它发 IPI。
- **Case 2**：一个线程 exit（`exit_mm()` 清掉 runqueue 副本），随后 CPU 又跑同一进程的另一个线程（`prev->mm == next->mm`，跳过更新）——副本仍为 0。

`kthread_unuse_mm()` 与 `exit_mm()` 以相同方式清副本。两种情况下注册进程都「无承诺的内存屏障」运行，直到 CPU 从另一个 mm 切回它。

用户态表现为内存排序失败：注册进程省略快速路径屏障，调用方在需要屏障处发 GLOBAL_EXPEDITED（如共享内存上的 RCU 式同步）。没有 IPI 就会漏掉注册进程的最近 store，调用方可能 free 掉该进程仍在使用的内存。多线程注册进程中一个线程 exit 即可触发 case 2。两种 case 都在 v7.4-rc2 上复现：1000 次命令对注册进程 0 次 IPI。

v2 正文再次给出两条完整时序（CPU0/CPU1 双列图）并明确：`membarrier_switch_mm()` 比较 `prev->active_mm` 与 `next->mm`，对 lazy TLB kernel thread 或已过 `exit_mm()` 的任务同样跳过更新，因而副本可 stale；作者注明两种场景均在 v7.4-rc2 上复现，1000 次命令对注册进程发 0 次 IPI。

## 技术方案

（承接 <a class="article-ref" href="/lkm/2026/11/13/sched-20261113-003-sched-membarrier-fix-stale-runqueue-state-after-a-lazy-mm-sw.html">sched-20261113-003</a>）把 `membarrier_switch_mm()` 传递的参数由 `prev->active_mm` 改为 `prev->mm`——内核线程与已退出任务的 `prev->mm` 为 NULL，从而强制刷新副本；同一 mm 内的正常切回仍跳过（保持性能）。

v2 具体 diff（`kernel/sched/core.c` 与 `kernel/sched/sched.h`，+20/−1 行）：

```c
--- a/kernel/sched/core.c
+++ b/kernel/sched/core.c
@@ -5551,7 +5551,11 @@ context_switch(struct rq *rq, struct task_struct *prev,
 		else
 			prev->active_mm = NULL;
 	} else {					// to user
-		membarrier_switch_mm(rq, prev->active_mm, next->mm);
+		/*
+		 * Pass prev->mm, not prev->active_mm: see
+		 * membarrier_switch_mm().
+		 */
+		membarrier_switch_mm(rq, prev->mm, next->mm);
 		/*
 		 * sys_membarrier() requires an smp_mb() between setting
 		 * rq->curr / membarrier_switch_mm() and returning to userspace.
```

同时在 `kernel/sched/sched.h` 的 `membarrier_switch_mm()` 注释中补充：`@prev_mm` 是前一个任务的 mm，kernel thread 与 `exit_mm()` 之后为 NULL；仅当两个用户任务属于同一 mm 时才可跳过更新；若前一个任务只是借用 active_mm（lazy TLB kernel thread），由于 `exit_mm()`/`kthread_unuse_mm()` 会清副本、注册也不会向 lazy TLB CPU 发 IPI，副本可能 stale，因此不能跳过。v2 带 `Fixes: 227a4aadc75b`、`Cc: stable@vger.kernel.org`。

## 版本演进与当前进展

*current_version: v2（2026-11-28，`<20261127185822.158216-2-mathieu.desnoyers@efficios.com>`，16 补丁系列中的 01/16）*。

- **v1/RFC**（2026-11-13，`<20261113131903.157186-2-mathieu.desnoyers@efficios.com>`）：作为 RFC 系列 01/16 发出，改动为 `membarrier_switch_mm()` 改传 `prev->mm`；当时正文尚未包含 Fixes/Cc stable 声明。
- **v2**（2026-11-28，今天）：升为正式 `[PATCH v2 01/16]` 系列重发（系列共 16 补丁，本日缓存仅见 01/16 与 02/16 两封，cover 未在本日缓存）；补上 `Fixes: 227a4aadc75b`、`Cc: stable`，并扩充 `sched.h` 注释；当日无维护者回复。

## Maintainer 意见与讨论焦点

- 当日缓存无针对本补丁的维护者或社区回复，无认可/反对意见、无 NAK。
- 作者 Mathieu Desnoyers 是 membarrier 机制设计者与 `227a4aadc75b` 的关联方，v2 正文给出精确竞态时序图与 v7.4-rc2 复现数据，并说明为何仅在「同一 mm 的两个用户任务间」才可跳过刷新；待 membarrier/调度维护者评审。

## 合入评估

*likelihood=medium*。v2 已从 RFC 转为正式补丁，带 `Fixes:` 与 `Cc: stable`，根因与两条触发链的时序论证完整，且 v7.4-rc2 有可量化复现（1000 次命令 0 次 IPI）；但当日尚无维护者 review/Ack，系列其余补丁（共 16）也未在本日缓存中查看。*blocking_issues*：① 尚无维护者评审；② 需确认系列其余补丁（本日缓存仅见 01/16、02/16）。*next_action*：等待 membarrier/调度维护者评审 v2 系列，重点确认 `prev->mm` 改动对 lazy TLB/exit 路径无副作用。

## 效果评估

复现数据来自 v7.4-rc2：对注册进程执行 1000 次 `MEMBARRIER_CMD_GLOBAL_EXPEDITED`，发送 0 次 IPI（预期应按需发送）；作者未在邮件中给出修复后的对比数字或 benchmark（v2 仍属正确性修复阶段）。

## 我可以参与的点

- **testing**：复跑作者描述的 lazy TLB 借用（Case 1）与 thread 退出（Case 2）两条触发链，在 v7.4-rc2 及 v2 补丁上对比 IPI 送达情况，确认修复后 1000 次命令均能向注册进程发 IPI。
- **review**：核查 `prev->mm` 与 `prev->active_mm` 在 lazy TLB / `kthread_unuse_mm()` / `exit_mm()` 等路径上的全部语义差异，确认同一 mm 用户任务间的跳过优化仍保留且无误跳过。

## 参考链接

- v2 补丁 01/16: https://lore.kernel.org/all/20261127185822.158216-2-mathieu.desnoyers@efficios.com/
- v1/RFC 01/16: https://lore.kernel.org/all/20261113131903.157186-2-mathieu.desnoyers@efficios.com/
