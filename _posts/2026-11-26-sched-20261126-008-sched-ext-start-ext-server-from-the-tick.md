---
id: sched-20261126-008
date: '2026-11-26'
subject: 'sched_ext: Start ext_server from the tick'
subsystem: sched
type: fix
status: under_review
severity: medium
thread_root_msgid: <20261125103420.2785659-1-tj@kernel.org>
lore_url: https://lore.kernel.org/all/c3516afe34fa11bb42976188b7546233@kernel.org/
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
  summary: 2 补丁：高优先级类占用 CPU 时从 tick 启动 ext_server；nohz_full 经 remote tick 做同样的事
  review_outcome: Peter 质疑实现方式并建议下放到 DSQ；Tejun 今日解释 runnable 任务可不在任何 DSQ、只有 ops.dispatch()
    知道目标 CPU
upstream_commit: null
fixes_commit: null
merged_branch: null
merge_assessment:
  likelihood: medium
  blocking_issues:
  - Peter 对从 tick 启动 ext_server 的实现方式仍有保留（pretty awful）
  - 缺少 tick 路径开销的量化数据
  - 尚未 apply 到 sched_ext/for-7.5
  next_action: Peter 表态接受或给出替代设计；作者补测 per-node 计数与 timer 开销
contribution_opportunities:
- kind: testing
  description: 在 scx_central + SCHED_FIFO 自旋、nohz_full 跑 RT 场景实测效果与 tick 开销
- kind: discussion
  description: 提出更轻量的折中设计（入队/首次发现即启动 vs tick 周期启动）
- kind: review
  description: 审阅 per-node populated rq 计数与惰性减计数 timer 的竞态与精度
generated_at: '2026-11-26T23:55:00+08:00'
source_email_count: 1
related_articles:
- sched-20261125-018
- sched-20261125-021
tags:
- sched_ext
- nohz
title: 'sched_ext: Start ext_server from the tick'
layout: article
---

## TL;DR

本文为增量更新，完整脉络见下。

- <a class="article-ref" href="/lkm/2026/11/25/sched-20261125-018-sched-ext-start-ext-server-on-every-enqueue.html">sched-20261125-018</a>：Hang Zhengyang 的 for-7.4-fixes 系列 2/2 尝试「每次 enqueue 都启动 `ext_server`」缓解 sched_ext 任务被高优先级任务长期饿住的问题；Tejun Heo 明确否决：任务入队所在 rq 不决定它将由哪个 CPU 运行，`scx_central` + 自旋 SCHED_FIFO 场景下即使打了该补丁，绑定同 CPU 的 SCHED_EXT 任务仍停滞超过十秒，Tejun 表示将自行提交新补丁。
- <a class="article-ref" href="/lkm/2026/11/25/sched-20261125-021-sched-ext-start-ext-server-from-the-tick.html">sched-20261125-021</a>：**Tejun Heo 的 for-7.5 系列（2 补丁）发出**——在高优先级类占用 CPU 时从 tick 启动 `ext_server`（本地 DSQ 有任务则立即启动；否则若 SCX 有任何 runnable 任务则至多每 server 周期一次），基于 per-node populated rq 计数判断而无需每 tick 扫描；patch 2 在 nohz_full CPU 上从 `sched_tick_remote()` 做同样的事。Peter Zijlstra 认为实现「pretty awful」，但无更好的现成方案，建议把责任下放给 DSQ（用任务计数与目标 CPU 信息确保对应 CPU 的 ext_server 在运行）。
- sched-20261126（今天）：Tejun 回复 Peter，解释为何「按 DSQ 计数/目标 CPU 下放」不可行——runnable 任务不一定在任何一个 DSQ 上：BPF scheduler 可以在 `ops.enqueue()` 与 `ops.dispatch()` 之间把任务留在自己的数据结构里（较新的调度器就是这么做的）；而且只有本地 DSQ 有目标 CPU，任何 CPU 的 `ops.dispatch()` 都能从用户 DSQ 消费任务。所以内核只能知道「有东西是 runnable」，而只有 `ops.dispatch()` 知道它是给哪个 CPU 的。

## 背景与问题

（承接 <a class="article-ref" href="/lkm/2026/11/25/sched-20261125-018-sched-ext-start-ext-server-on-every-enqueue.html">sched-20261125-018</a> / 20261125-021）`ext_server` 在首个任务入队到某 CPU 的 rq 时启动、在其 pick 找不到任务时停止。由于 BPF scheduler 可以把任务运行在任意 CPU（与入队 rq 无关），任务可能等待一个 `ext_server` 已停止且没有新 enqueue 来重启它的 CPU；若更高调度类的任务持续占用该 CPU，这些 SCX 任务就被饿住直到 watchdog 触发。`scx_central` + 一个 SCHED_FIFO 任务自旋即可复现超过 10 秒的停滞。

Peter Zijlstra 的替代建议是让「DSQ 负责」：用任务计数与目标 CPU 信息确保对应 CPU 的 `ext_server` 在运行。今天的增量就是 Tejun 对这一建议可行性的答复。

## 技术方案

（承接 20261125-021 的两补丁设计）系列基于 `sched_ext/for-7.5`，在 tick（及 nohz_full 的 remote tick）中启动 `ext_server`：

- **1/2 `sched_ext: Start ext_server from the tick while a higher class holds the CPU`**：tick 在高优先级类任务运行于 CPU 时也启动 `ext_server`——本地 DSQ 有任务则立即启动；否则若 SCX 有任何 runnable 任务，至多每 server period 启动一次。判断「是否有 runnable 任务」用两层计数：per-node 的 populated rq 计数与全局 populated node 计数，tick 只读全局计数；per-node 定时器在该 rq 一秒没有任务后惰性减计数。引入 `struct scx_pnode`、`SCX_RQ_POPULATED` 标志、`atomic_t scx_nr_populated_nodes` 等。
- **2/2 `sched_ext: Start ext_server from the remote tick on nohz_full CPUs`**：新增 `scx_tick_remote(rq)` 并在 `sched_tick_remote()` 中调用，使 nohz_full CPU 跑 RT 任务时，只要 SCX 有 runnable 任务，约每两秒被要求 dispatch 一次（将该 CPU 的 ext_server runtime 设为 0 可关闭）。
- 今天 Tejun 对「为什么不能改为按 DSQ 计数」的解释（原文）：

> The problem is that runnable tasks may not be on any DSQ. The BPF scheduler can hold tasks in its own data structures between ops.enqueue() and ops.dispatch(), and the newer schedulers do. Also, only local DSQs have target CPUs. Any CPU's ops.dispatch() can consume from a user DSQ. So, all the kernel can tell is that something is runnable, and only ops.dispatch() knows which CPU it is for.

即：内核侧唯一可靠的信号是「存在 runnable 任务」，但具体落到哪颗 CPU 只有 `ops.dispatch()` 知道——因此只能由 tick 周期性「请求」所有可能的 CPU 运行 `ops.dispatch()`（即启动该 CPU 的 ext_server），而不能按 DSQ 的 target CPU 精确推导。

## 版本演进与当前进展

*current_version: v1（2026-11-25，`<20261125103420.2785659-1-tj@kernel.org>`，2 补丁）*。

- v1 同批另有一枚被否决的 for-7.4-fixes 补丁（Hang 的「每次 enqueue 启动 ext_server」）。
- 11-25：系列发出；Peter 质疑实现方式并建议下放到 DSQ。
- 11-26（今天）：Tejun 回复解释为何下放到 DSQ 不可行（runnable 任务可不在任何 DSQ、只有 `ops.dispatch()` 知道目标 CPU）；缓存中未见 Peter 的进一步回复。

## Maintainer 意见与讨论焦点

- **Peter Zijlstra**：先前批评实现「pretty awful」，建议让 DSQ 负责（用任务计数 + 目标 CPU 确保对应 CPU 的 ext_server 在跑）；今日的回复未能说服他采用 DSQ 方案，但也未给出明确 NAK 文本（讨论停在 Tejun 的解释）。
- **Tejun Heo（作者，sched_ext 维护者）**：承认现有驱动方式（通常靠 dl server 机制）之外这是一个 departure，但认为能正确解决问题且开销不大；今日给出 DSQ 方案不可行的技术理由：任务可悬在 BPF scheduler 内部、只有本地 DSQ 有 target CPU、任意 CPU 的 `ops.dispatch()` 可消费用户 DSQ。
- 分歧/未解决点：是否接受「周期性启动所有可能 CPU 的 ext_server」带来的开销；Peter 是否会提出新的替代设计；系列尚未进入 for-7.5 分支。

## 合入评估

*likelihood=medium*。作者是 sched_ext 维护者且系列已按 nohz_full 场景补全，但 Peter Zijlstra 对实现方式持保留态度（「pretty awful」），今天的解释也意味着不再可能走「DSQ 下放」路线——需要 Peter 接受当前方案或提出新的折中，才可能合入。

*blocking_issues*：① Peter 对「从 tick 启动 ext_server」方案的开销与实现方式仍有保留；② 缺少实际性能/开销数据支撑「开销不大」的说法；③ 尚未被 apply 到 sched_ext/for-7.5。

*next_action*：Peter 表态是否接受该方案（或给出替代设计）；作者补测 per-node populated 计数与 timer 的实际开销。

## 效果评估

- 作者说明：打上系列后，与 SCHED_FIFO hog 共享 CPU 的 SCHED_EXT 任务在 `scx_simple` 与 `scx_central` 下都能获得 server 应有的份额（主观/功能验证，未见量化延迟或开销数据）。
- 未提供 tick 路径新增判断的开销基准。

## 我可以参与的点

- **testing**：在 `scx_central` + SCHED_FIFO 自旋、以及 nohz_full CPU 跑 RT 任务的场景下实测该系列的效果与 tick 开销（`perf` 观察 `sched_tick`/`scx_tick_remote`）。
- **discussion**：针对 Peter 担心的实现复杂度，提出是否可在「首次入队到某 CPU 时即启动 ext_server」与「tick 周期启动」之间做更轻量的折中设计。
- **review**：审阅 per-node populated rq 计数与惰性减计数 timer 的竞态/精度（例如 1 秒窗口内任务反复入出队）。

## 参考链接

- Tejun 今日回复: https://lore.kernel.org/all/c3516afe34fa11bb42976188b7546233@kernel.org/
- v1 cover: https://lore.kernel.org/all/20261125103420.2785659-1-tj@kernel.org/
- 前一日文章: <a class="article-ref" href="/lkm/2026/11/25/sched-20261125-018-sched-ext-start-ext-server-on-every-enqueue.html">sched-20261125-018</a>、<a class="article-ref" href="/lkm/2026/11/25/sched-20261125-021-sched-ext-start-ext-server-from-the-tick.html">sched-20261125-021</a>
