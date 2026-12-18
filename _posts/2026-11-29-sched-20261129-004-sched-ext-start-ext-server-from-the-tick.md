---
id: sched-20261129-004
date: '2026-11-29'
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
- Andrea Righi
current_version: v1
patch_series:
- version: v1
  msgid: <20261125103420.2785659-1-tj@kernel.org>
  date: '2026-11-25'
  summary: 从 tick（及 nohz_full remote tick）启动 ext_server，以 per-node populated rq 计数判断是否有
    SCX runnable 任务
  review_outcome: Peter 认为实现 awful、建议由 DSQ 负责；Tejun 解释 DSQ 方案不可行并 ping；11-29 Andrea
    提出 local DSQ 插入/BPF kick 触发的替代设计
upstream_commit: null
fixes_commit: null
merged_branch: null
merge_assessment:
  likelihood: medium
  blocking_issues:
  - tick+populated 计数、DSQ 责任、kick/local-DSQ 触发三种路线未选定
  - Andrea 新方案依赖 BPF 调度器 kick，shared DSQ/BPF-held 任务覆盖需确认
  - 缺独立测试数据与其他评审
  next_action: Tejun/Peter 评估 Andrea 方案并表态，作者据反馈发 v2 或补测试数据
contribution_opportunities:
- kind: testing
  description: 在 scx_central/scx_simple + SCHED_FIFO hog、shared DSQ/BPF-held 任务、nohz_full
    下对比三种方案延迟与份额
- kind: review
  description: 分析 local DSQ 插入与 kick 路径启动 ext_server 对高优先级类与 idle-kick skip 的覆盖
- kind: discussion
  description: 梳理三方案权衡，推动方向收敛
generated_at: '2026-11-29T23:59:00+08:00'
source_email_count: 1
related_articles:
- sched-20261125-021
- sched-20261126-008
- sched-20261127-016
tags:
- sched_ext
- nohz
title: 'sched_ext: Start ext_server from the tick'
layout: article
---

## TL;DR

本文为增量更新，完整脉络见下。

- <a class="article-ref" href="/lkm/2026/11/25/sched-20261125-021-sched-ext-start-ext-server-from-the-tick.html">sched-20261125-021</a>：Tejun Heo 的 for-7.5 系列（2 补丁）修 `ext_server` 启动时机导致的 SCHED_EXT 任务饥饿：`ext_server` 只在首次入队时启动、pick 无任务就停止，而 BPF scheduler 可在任意 CPU 运行任务，若目标 CPU 的 `ext_server` 已停且无新 enqueue（例如 CPU 被更高调度类任务一直占用），任务只能等到 watchdog 触发（`scx_central` + SCHED_FIFO 自旋可复现 >10s 停滞）。方案是在高优先级类占用 CPU 时从 tick 启动 `ext_server`（本地 DSQ 有任务立即启动；否则若 SCX 有 runnable 任务则至多每 server 周期一次），并基于 per-node populated rq 计数判断而无需每个 tick 扫描；patch 2 在 nohz_full CPU 上从 `sched_tick_remote()` 做同样的事。Peter Zijlstra 认为实现「pretty awful」，但也没更好的现成方案，建议把责任下放给 DSQ（用任务计数与目标 CPU 信息确保对应 CPU 的 ext_server 在运行）。
- <a class="article-ref" href="/lkm/2026/11/26/sched-20261126-008-sched-ext-start-ext-server-from-the-tick.html">sched-20261126-008</a>：Tejun 回复 Peter，解释为何「按 DSQ 计数/目标 CPU 下放」不可行——runnable 任务不一定在任何一个 DSQ 上：BPF scheduler 可以在 `ops.enqueue()` 与 `ops.dispatch()` 之间把任务留在自己的数据结构里（较新的调度器就是这么做的）；而且只有本地 DSQ 有目标 CPU，任何 CPU 的 `ops.dispatch()` 都能从用户 DSQ 消费任务。所以内核只能知道「有东西是 runnable」，而只有 `ops.dispatch()` 知道它是给哪个 CPU 的。
- <a class="article-ref" href="/lkm/2026/11/27/sched-20261127-016-sched-ext-start-ext-server-from-the-tick.html">sched-20261127-016</a>：**Tejun Heo 在列表上 ping 该系列**（「Any thoughts on this?」），回应此前 Peter Zijlstra 的评审意见；当日无新评审或新版本，Peter 尚未回复 ping。
- <a class="article-ref" href="/lkm/2026/11/29/sched-20261129-004-sched-ext-start-ext-server-from-the-tick.html">sched-20261129-004</a>（今天）：Andrea Righi 提出替代设计回应 Tejun 的 ping：在 **local DSQ 插入时**以及 **BPF kick 目标 CPU（含 `SCX_KICK_IDLE`）时**启动 `ext_server`；local DSQ 路径 `rq_owned_post_enq()` 已持目的 rq 锁，shared DSQ/BPF-held 任务由 BPF 发布工作后 kick 消费 CPU（多数 scx 调度器已在 shared-DSQ 插入后请求 `SCX_KICK_IDLE`）；高优先级类运行时把 kick 改为启动 server 而不是丢弃（含 idle-kick skip 路径），由 DL reservation 决定 SCX 何时 dispatch。称可避免全局记账、周期性探测无关 CPU，也不依赖正在运行的 tick，问 Tejun 是否接受这一取舍。

## 背景与问题

（承接 <a class="article-ref" href="/lkm/2026/11/25/sched-20261125-021-sched-ext-start-ext-server-from-the-tick.html">sched-20261125-021</a> / <a class="article-ref" href="/lkm/2026/11/26/sched-20261126-008-sched-ext-start-ext-server-from-the-tick.html">sched-20261126-008</a> / <a class="article-ref" href="/lkm/2026/11/27/sched-20261127-016-sched-ext-start-ext-server-from-the-tick.html">sched-20261127-016</a>）`ext_server` 在首个任务入队到某 CPU 的 rq 时启动、在其 pick 找不到任务时停止。由于 BPF scheduler 可以把任务运行在任意 CPU（与入队 rq 无关），任务可能等待一个 `ext_server` 已停止且没有新 enqueue 来重启它的 CPU；若一个更高调度类的任务持续占用该 CPU，这些 SCX 任务就被饿住直到 watchdog 触发。`scx_central` + 一个 SCHED_FIFO 任务自旋即可复现。Peter 在 ext_server 引入时就指出过此问题（lore `20260202195035.GG1282955@noisy.programming.kicks-ass.net`）；Hang Zhengyang 的 `Start ext_server on every enqueue` 补丁（同日被 Tejun 否决）有帮助但覆盖不到上述场景。`ext_server` 的日常驱动方式通常来自 dl server 机制，本方案是一个 departure，Tejun 自述「there may be better ways to go about it，但确能正确解决问题且开销不大」。

<a class="article-ref" href="/lkm/2026/11/26/sched-20261126-008-sched-ext-start-ext-server-from-the-tick.html">sched-20261126-008</a> 补充了 Peter 的 DSQ 责任建议为何难以直接落地：runnable 任务可能不在任何 DSQ 上——BPF scheduler 可在 `ops.enqueue()` 与 `ops.dispatch()` 之间把任务留在自己的数据结构中（新版调度器会这么做）；而且只有 local DSQ 有目标 CPU，任何 CPU 的 `ops.dispatch()` 都可以消费 user DSQ；因此内核只能知道「有东西 runnable」，只有 `ops.dispatch()` 知道它是给哪个 CPU 的。<a class="article-ref" href="/lkm/2026/11/27/sched-20261127-016-sched-ext-start-ext-server-from-the-tick.html">sched-20261127-016</a> 记录 Tejun 以此解释继续在列表上 ping 该系列。

## 技术方案

（承接 <a class="article-ref" href="/lkm/2026/11/25/sched-20261125-021-sched-ext-start-ext-server-from-the-tick.html">sched-20261125-021</a>）原 v1 方案基于 `sched_ext/for-7.5`（`cb31a095aab1`），分支 `ext-server-tick`，共 5 文件 +182/-4：

- **1/2 `sched_ext: Start ext_server from the tick while a higher class holds the CPU`**：tick 在高优先级类任务运行于 CPU 时也启动 `ext_server`：若本地 DSQ 有任务则立即启动；否则若 SCX 有任何 runnable 任务，至多每个 server period 启动一次。判断 runnable 用 per-node 的 populated rq 计数与全局 populated node 计数；引入 `struct scx_pnode`（lock、`nr_populated_rqs`、`ext_server_timer`）、`SCX_RQ_POPULATED` 标志、`atomic_t scx_nr_populated_nodes`；`enqueue_task_scx()` 首次置 POPULATED 并 `timer_reduce(round_jiffies_up(...))`；`dequeue_task_scx()` 在 `nr_running == 0` 时记录 `rq->scx.empty_at`；`scx_cpu_dying()` 调 `scx_rq_dying(rq)`。
- **2/2 `sched_ext: Start ext_server from the remote tick on nohz_full CPUs`**：新增 `scx_tick_remote(rq)` 并在 `sched_tick_remote()` 调用；nohz_full CPU 跑 RT 任务时，只要 SCX 有 runnable 任务约每两秒被要求 dispatch 一次；将 CPU 的 `ext_server` runtime 设 0 可关闭该行为。
- 效果验证（作者说明）：打上系列后，与 SCHED_FIFO hog 共享 CPU 的 SCHED_EXT 任务在 `scx_simple` 与 `scx_central` 下都能获得 server 应有的份额。

<a class="article-ref" href="/lkm/2026/11/26/sched-20261126-008-sched-ext-start-ext-server-from-the-tick.html">sched-20261126-008</a> 中 Tejun 对 DSQ 方案的原文解释：

> The problem is that runnable tasks may not be on any DSQ. The BPF scheduler can hold tasks in its own data structures between ops.enqueue() and ops.dispatch(), and the newer schedulers do. Also, only local DSQs have target CPUs. Any CPU's ops.dispatch() can consume from a user DSQ. So, all the kernel can tell is that something is runnable, and only ops.dispatch() knows which CPU it is for.

**本日 Andrea Righi 提出的替代方案**：

- 在 local DSQ 插入时启动 `ext_server`：`rq_owned_post_enq()` 已持有目标 rq 锁；
- 在 BPF kick 目标 CPU（包括 `SCX_KICK_IDLE`）时启动 `ext_server`：对 shared DSQ 或 BPF-held 任务，BPF 可在发布工作后 kick 消费 CPU；多数 scx 调度器已在 shared-DSQ 插入后请求 `SCX_KICK_IDLE`，因此可被覆盖；
- 当更高优先级类正在运行时，把 kick 用于启动 server 而不是丢弃（包括 idle-kick skip 路径）；由 DL reservation 决定 SCX 实际何时 dispatch；
- 优点（作者陈述）：避免全局记账与周期性探测无关 CPU，且不依赖正在运行的 tick；「Would that be an acceptable tradeoff?」

## 版本演进与当前进展

*current_version: v1（2026-11-25，`<20261125103420.2785659-1-tj@kernel.org>`）*。

- 2026-11-25：2 补丁发出并附 git 分支 `ext-server-tick`；Peter Zijlstra 质疑实现复杂度并建议交给 DSQ 负责（<a class="article-ref" href="/lkm/2026/11/25/sched-20261125-021-sched-ext-start-ext-server-from-the-tick.html">sched-20261125-021</a>）。
- 2026-11-26：Tejun 回复 Peter，解释 runnable 任务可能不在 DSQ、只有 local DSQ 有目标 CPU、只有 ops.dispatch() 知道 CPU（<a class="article-ref" href="/lkm/2026/11/26/sched-20261126-008-sched-ext-start-ext-server-from-the-tick.html">sched-20261126-008</a>）。
- 2026-11-27：Tejun 在列表 ping「Any thoughts on this?」，无新版本/新评审（<a class="article-ref" href="/lkm/2026/11/27/sched-20261127-016-sched-ext-start-ext-server-from-the-tick.html">sched-20261127-016</a>）。
- 2026-11-29（今天）：Andrea Righi 提出「local DSQ 插入 + BPF kick 时启动 ext_server」的替代方案，尚未见 Tejun/Peter 回应，无 v2。

## Maintainer 意见与讨论焦点

- **Peter Zijlstra（sched 维护者）**：此前认为整套方案「pretty awful」，「at the same time I don't really know if I have a better solution at hand either :(」；建议把责任下放给 DSQ（每个 DSQ 有任务计数与目标 CPU 感觉，可保证其目标 CPU 上有 `nr_tasks` 个 running `ext_server`）。11-27 的 ping 后尚未回复。
- **Tejun Heo（作者、sched_ext 维护者）**：解释 Peter 的 DSQ 方案不可行的原因（runnable 任务可被 BPF 持有在自身结构中、非 DSQ；仅 local DSQ 有目标 CPU；user DSQ 可被任意 CPU 的 `ops.dispatch()` 消费），并 ping 推动讨论；本日未见 Tejun 对 Andrea 方案的回应。
- **Andrea Righi（sched_ext 维护者）**：提出以「local DSQ 插入 + BPF kick（含 SCX_KICK_IDLE）」触发 ext_server，替代全局 populated 计数与 per-node 定时器/remote tick 探测；承认是一个 tradeoff（依赖 BPF 调度器在发布共享 DSQ 工作后 kick 目标 CPU）。
- 未决点：采用 Tejun 的 tick 方案、Peter 的 DSQ 责任思路，还是 Andrea 的 kick/local-DSQ 触发方案；无明确 NAK。

## 合入评估

*likelihood=medium*。starvation 问题真实且有确定性复现，原 v1 已有 `scx_simple`/`scx_central` 效果说明；但维护者对实现方式仍有明显保留，且今日出现了与 per-node 计数/定时器 + tick 完全不同的 Andrea 替代方案，设计尚未收敛。*blocking_issues*：① 三种设计路线（tick+populated 计数、DSQ 责任、kick/local-DSQ 触发）未选定；② 新方案依赖 BPF 调度器 kick 行为、shared DSQ/BPF-held 任务的覆盖需确认；③ 缺独立测试数据与其他评审。*next_action*：Tejun/Peter 评估 Andrea 的方案并表态，作者据反馈发 v2 或补测试数据。

## 效果评估

此前（<a class="article-ref" href="/lkm/2026/11/25/sched-20261125-021-sched-ext-start-ext-server-from-the-tick.html">sched-20261125-021</a>）作者定性结论：应用系列后，与 SCHED_FIFO hog 共享 CPU 的 SCHED_EXT 任务在 `scx_simple` 与 `scx_central` 下都能拿到 server 的份额；此前 `scx_central` + 自旋 SCHED_FIFO 下 SCHED_EXT 任务可停滞超过 10 秒；nohz_full CPU 上约每两秒 dispatch 一次。本日无新增 benchmark 或数字。

## 我可以参与的点

- **testing**：实现/运行 Andrea 提议的 kick 触发原型，在 `scx_central`/`scx_simple` + SCHED_FIFO hog、shared DSQ 与 BPF-held 任务、nohz_full CPU 场景下对比三种方案的等待延迟与 SCHED_EXT 份额。
- **review**：分析在 `rq_owned_post_enq()`（local DSQ）与 kick 路径启动 ext_server 时，高优先级类占用 CPU 与 idle-kick skip 路径的处理是否正确，以及是否覆盖未 kick 的自定义调度器；审阅 per-node populated rq 计数与惰性减计数 timer 的竞态/精度。
- **discussion**：在列表上帮 Tejun/Peter 梳理三方案权衡（全局记账/定时器开销 vs 对 BPF 调度器 kick 约定的依赖），推动方向收敛。

## 参考链接

- 系列 cover: https://lore.kernel.org/all/20261125103420.2785659-1-tj@kernel.org/
- 1/2 补丁: https://lore.kernel.org/all/20261125103420.2785659-2-tj@kernel.org/
- 2/2 补丁: https://lore.kernel.org/all/20261125103420.2785659-3-tj@kernel.org/
- Peter Zijlstra 评审: https://lore.kernel.org/all/20261125135723.GD2668804@noisy.programming.kicks-ass.net/
- Tejun 对 Peter 的解释（11-26）: https://lore.kernel.org/all/c3516afe34fa11bb42976188b7546233@kernel.org/
- Tejun 的 ping（被回复邮件，11-27）: https://lore.kernel.org/all/awmlUc3KmK8uSQoz@slm.duckdns.org/
- Andrea Righi 替代方案（今天）: https://lore.kernel.org/all/awsvcv8karmimVyB@gpd4/
- Peter 早期指出问题的链接（邮件正文引用）: https://lore.kernel.org/all/20260202195035.GG1282955@noisy.programming.kicks-ass.net/
