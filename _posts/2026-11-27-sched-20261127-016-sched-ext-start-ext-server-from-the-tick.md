---
id: sched-20261127-016
date: '2026-11-27'
subject: 'sched_ext: Start ext_server from the tick'
subsystem: sched
type: fix
status: under_review
severity: high
thread_root_msgid: <20261125103420.2785659-1-tj@kernel.org>
lore_url: https://lore.kernel.org/all/20261125103420.2785659-1-tj@kernel.org/
authors:
- Tejun Heo
maintainers_involved:
- Tejun Heo
- Peter Zijlstra
current_version: v1
patch_series:
- version: v1
  msgid: <20261125103420.2785659-1-tj@kernel.org>
  date: '2026-11-25'
  summary: 从 tick（及 nohz_full remote tick）启动 ext_server，以 per-node populated rq 计数判断是否有
    SCX runnable 任务
  review_outcome: Peter 认为实现 awful 建议 DSQ 方案；Tejun 今日 ping 后暂无回复
upstream_commit: null
fixes_commit: null
merged_branch: null
merge_assessment:
  likelihood: medium
  blocking_issues:
  - Peter 的 DSQ 方案与 per-node 计数/定时器方案取舍未定
  - tick 热路径与 nohz_full 每两秒 dispatch 行为需确认
  - 缺独立测试数据与其他评审
  next_action: 等待 Peter 回复 Tejun 的 ping，作者回应 DSQ 方案或补 v2/测试
contribution_opportunities:
- kind: testing
  description: scx_central/scx_simple + SCHED_FIFO hog 测延迟与份额，覆盖 nohz_full 与 runtime=0
    关闭
- kind: review
  description: 评估 DSQ 责任方案与 per-node 计数定时器及 POPULATED 惰性减计数一致性
- kind: discussion
  description: 回应 Tejun ping，给出 DSQ 与 tick 方案复杂度/正确性对比
generated_at: '2026-11-27T09:00:00+08:00'
source_email_count: 1
related_articles:
- sched-20261125-021
tags:
- sched_ext
- nohz
title: 'sched_ext: Start ext_server from the tick'
layout: article
---

## TL;DR

本文为增量更新，完整脉络见下。

- <a class="article-ref" href="/lkm/2026/11/25/sched-20261125-021-sched-ext-start-ext-server-from-the-tick.html">sched-20261125-021</a>：Tejun Heo 的 for-7.5 系列（2 补丁）修 `ext_server` 启动时机导致的 SCHED_EXT 任务饥饿：`ext_server` 只在首次入队时启动、pick 无任务就停止，而 BPF scheduler 可在任意 CPU 运行任务，若目标 CPU 的 `ext_server` 已停且无新 enqueue（例如 CPU 被更高调度类任务一直占用），任务只能等到 watchdog 触发（`scx_central` + SCHED_FIFO 自旋可复现 >10s 停滞）。方案是在高优先级类占用 CPU 时从 tick 启动 `ext_server`（本地 DSQ 有任务立即启动；否则若 SCX 有 runnable 任务则至多每 server 周期一次），并基于 per-node populated rq 计数判断而无需每个 tick 扫描；patch 2 在 nohz_full CPU 上从 `sched_tick_remote()` 做同样的事。Peter Zijlstra 认为实现「pretty awful」，但也没更好的现成方案，建议把责任下放给 DSQ（用任务计数与目标 CPU 信息确保对应 CPU 的 ext_server 在运行）。
- <a class="article-ref" href="/lkm/2026/11/27/sched-20261127-016-sched-ext-start-ext-server-from-the-tick.html">sched-20261127-016</a>（今天）：**Tejun Heo 在列表上 ping 该系列**（「Any thoughts on this?」），回应此前 Peter Zijlstra 的评审意见；当日无新评审或新版本，Peter 尚未回复 ping。

## 背景与问题

（承接 <a class="article-ref" href="/lkm/2026/11/25/sched-20261125-021-sched-ext-start-ext-server-from-the-tick.html">sched-20261125-021</a>）`ext_server` 在首个任务入队到某 CPU 的 rq 时启动、在其 pick 找不到任务时停止。由于 BPF scheduler 可以把任务运行在任意 CPU（与入队 rq 无关），任务可能等待一个 `ext_server` 已停止且没有新 enqueue 来重启它的 CPU；若一个更高调度类的任务持续占用该 CPU，这些 SCX 任务就被饿住直到 watchdog 触发。`scx_central` + 一个 SCHED_FIFO 任务自旋即可复现（Tejun 给出 >10 秒停滞）。Peter 在 ext_server 引入时就指出过此问题（lore `20260202195035.GG1282955@noisy.programming.kicks-ass.net`）；Hang Zhengyang 的 `Start ext_server on every enqueue` 补丁（同日被 Tejun 否决）覆盖不到上述场景。`ext_server` 的日常驱动方式通常来自 dl server 机制，本方案是一个 departure。

## 技术方案

（承接 <a class="article-ref" href="/lkm/2026/11/25/sched-20261125-021-sched-ext-start-ext-server-from-the-tick.html">sched-20261125-021</a>）系列基于 `sched_ext/for-7.5`（`cb31a095aab1`），分支 `ext-server-tick`，共 5 文件 +182/-4：

- **1/2 `sched_ext: Start ext_server from the tick while a higher class holds the CPU`**：tick 在高优先级类任务运行于 CPU 时也启动 `ext_server`：本地 DSQ 有任务则立即启动；否则若 SCX 有任何 runnable 任务，至多每个 server period 启动一次。判断「SCX 是否有任何 runnable 任务」用 per-node populated rq 计数与全局 populated node 计数；引入 `struct scx_pnode { node; raw_spinlock_t lock; u32 nr_populated_rqs; struct timer_list ext_server_timer; }`、`SCX_RQ_POPULATED` 标志、`atomic_t scx_nr_populated_nodes`；`enqueue_task_scx()` 首次置 POPULATED 并 `timer_reduce(round_jiffies_up(jiffies + SCX_EXT_SERVER_INTV))`；`dequeue_task_scx()` 在 `nr_running == 0` 时记录 `rq->scx.empty_at = jiffies`；`scx_cpu_dying()` 改调 `scx_rq_dying(rq)` 停 server 并清计数。
- **2/2 `sched_ext: Start ext_server from the remote tick on nohz_full CPUs`**：nohz_full CPU 在仅 SCHED_FIFO 任务或单个 SCHED_RR 任务运行时 tick 会停止，`sched_tick_remote()` 每秒替其做 tick 工作；新增 `scx_tick_remote(rq)` 并在 `sched_tick_remote()` 中调用。nohz_full CPU 跑 RT 任务时，只要 SCX 有 runnable 任务，约每两秒被要求 dispatch 一次；将该 CPU 的 `ext_server` runtime 设为 0 可关闭该行为。

**今日进展仅为一封 ping**：Tejun 没有提出新方案或改动，只是询问 Peter/列表对该系列的进一步意见（「Any thoughts on this?」）。

## 版本演进与当前进展

*current_version: v1（2026-11-25，`<20261125103420.2785659-1-tj@kernel.org>`）*。

- 2026-11-25：2 补丁发出并附 git 分支 `ext-server-tick`；Peter Zijlstra 评审认为实现复杂、建议 DSQ 方案（<a class="article-ref" href="/lkm/2026/11/25/sched-20261125-021-sched-ext-start-ext-server-from-the-tick.html">sched-20261125-021</a>）。
- 2026-11-27（今天）：Tejun Heo 在列表上 ping「Any thoughts on this?」，无新版本、无新评审。

## Maintainer 意见与讨论焦点

- **Peter Zijlstra（sched 维护者）**：此前评审认为整个方案「pretty awful」，「at the same time I don't really know if I have a better solution at hand either :(」；建议把责任交给 DSQ——每个 DSQ 既有任务计数、也知道目标 CPU，可让 DSQ 确保其目标 CPU 上有 `nr_tasks` 个在运行 `ext_server`。今日尚未回复 Tejun 的 ping。
- **Tejun Heo（作者，sched_ext 维护者）**：承认方案偏离 dl server 常规驱动方式、可能有更好办法，但认为能正确解决 starvation 且开销不大；今日通过 ping 推动 Peter/社区继续讨论。
- 无明确 NAK，但 Peter 对实现方式有明显保留；未决点仍为是否按 Peter 思路改由 DSQ 驱动。

## 合入评估

*likelihood=medium*。starvation 问题真实且有确定性复现，方案在 `scx_simple`/`scx_central` 下验证有效；但 Peter 明确建议改为 DSQ 层面驱动，双方尚未收敛，且暂无独立测试数据与其他评审。*blocking_issues*：① Peter 的 DSQ 责任方案与现有 per-node 计数/定时器方案的取舍未定；② tick 热路径新增逻辑与 nohz_full 下约每两秒 dispatch 的行为需确认；③ 尚无独立测试数据/其他评审。*next_action*：等待 Peter 回复 Tejun 的 ping，作者回应 DSQ 方案或补 v2/测试数据。

## 效果评估

（承接 <a class="article-ref" href="/lkm/2026/11/25/sched-20261125-021-sched-ext-start-ext-server-from-the-tick.html">sched-20261125-021</a>）作者定性结论：应用系列后，与 SCHED_FIFO hog 共享 CPU 的 SCHED_EXT 任务在 `scx_simple` 与 `scx_central` 下都能拿到 server 的份额；此前 `scx_central` + 自旋 SCHED_FIFO 下 SCHED_EXT 任务可停滞超过 10 秒。nohz_full CPU 上约每两秒 dispatch 一次。今日无新增数据。

## 我可以参与的点

- **testing**：在 `scx_central`/`scx_simple` + SCHED_FIFO hog 场景测量 SCHED_EXT 任务的等待延迟与份额，并覆盖 nohz_full CPU 及 `ext_server` runtime 设 0 的关闭行为。
- **review**：评估 Peter 建议的「由 DSQ 根据任务计数与目标 CPU 保证 ext_server 运行」能否替代 per-node 计数 + 定时器方案，以及 `SCX_RQ_POPULATED`/`empty_at` 惰性减计数是否存在计数泄漏或不一致。
- **discussion**：在列表上回应 Tejun 的 ping，给出 DSQ 方案与 tick 方案在复杂度/正确性上的对比意见。

## 参考链接

- 系列 cover: https://lore.kernel.org/all/20261125103420.2785659-1-tj@kernel.org/
- 1/2 补丁: https://lore.kernel.org/all/20261125103420.2785659-2-tj@kernel.org/
- 2/2 补丁: https://lore.kernel.org/all/20261125103420.2785659-3-tj@kernel.org/
- Peter Zijlstra 评审: https://lore.kernel.org/all/20261125135723.GD2668804@noisy.programming.kicks-ass.net/
- Tejun 今日 ping: https://lore.kernel.org/all/awmlUc3KmK8uSQoz@slm.duckdns.org/
