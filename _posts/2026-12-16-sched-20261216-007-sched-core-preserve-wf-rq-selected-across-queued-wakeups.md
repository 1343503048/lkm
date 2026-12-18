---
id: sched-20261216-007
date: '2026-12-16'
subject: 'sched/core: Preserve WF_RQ_SELECTED across queued wakeups'
subsystem: sched
type: fix
status: merged_tip
severity: medium
thread_root_msgid: <20261130130447.2225810-1-jpiecuch@google.com>
lore_url: https://lore.kernel.org/all/20261130130447.2225810-1-jpiecuch@google.com/
authors:
- Kuba Piecuch
maintainers_involved:
- Tejun Heo
- Peter Zijlstra
current_version: v3
patch_series:
- version: v1
  msgid: <20261023144811.2230393-1-jpiecuch@google.com>
  date: '2026-10-23'
  summary: 跨 wakelist 保留 WF_RQ_SELECTED + selftest
  review_outcome: 回复后扩为 2 补丁并修正描述/测试
- version: v2
  msgid: <20261026114429.209588-1-jpiecuch@google.com>
  date: '2026-10-26'
  summary: patch 1 按 Andrea 意见区分两条 wakelist 路径并加 Acked/Reviewed；patch 2 按 Sashiko
    改测试拓扑
  review_outcome: Tejun Acked-by、Andrea Reviewed-by；Tejun 请求经 sched_ext 路由收取
- version: v2
  msgid: <20261123171637.3859594-1-jpiecuch@google.com>
  date: '2026-11-24'
  summary: RESEND：rebase 到 tip/sched/urgent（f4eb2ace3efd），无代码/提交信息改动
  review_outcome: Tejun 向 Peter 请求确认经 sched_ext 收取
- version: v3
  msgid: <20261130130447.2225810-1-jpiecuch@google.com>
  date: '2026-11-30'
  summary: 2 补丁 v3（正文未在当日缓存中获取到）；Tejun 在 patch 1/2 上再次请求经 sched_ext 路由
  review_outcome: 12-16 Peter Zijlstra 澄清此前误标完成，给 Acked-by 并同意经 sched_ext 树收取；Tejun
    Heo 将 1-2 补丁 Applied 到 sched_ext/for-7.5；Peter 另建议测试 WF_MIGRATED/WF_RQ_SELECTED
    相邻 bit 的 codegen
upstream_commit: null
fixes_commit: 3539c6411a7c
merged_branch: sched_ext/for-7.5
merge_assessment:
  likelihood: merged
  blocking_issues: []
  next_action: 跟踪 sched_ext/for-7.5 进入主线；可选测试 WF_MIGRATED/WF_RQ_SELECTED 相邻 bit 的
    codegen 建议
contribution_opportunities:
- kind: testing
  description: 运行 enq_cpu_selected selftest，并反汇编对比相邻 bit 布局的 codegen
- kind: review
  description: 核对合入版本中 wake_flags 重建与 sched_rq_selected 注释
generated_at: '2026-12-16T23:59:00+08:00'
source_email_count: 4
related_articles:
- sched-20261124-006
- sched-20261201-004
tags:
- sched_ext
title: 'sched/core: Preserve WF_RQ_SELECTED across queued wakeups'
layout: article
---

## TL;DR
本文为增量更新，完整脉络见下。

- <a class="article-ref" href="/lkm/2026/11/24/sched-20261124-006-sched-fix-scx-enq-cpu-selected-for-queued-wakeups.html">sched-20261124-006</a>：Kuba Piecuch 的 2 补丁系列（RESEND v2）修 `SCX_ENQ_CPU_SELECTED` 经 wakelist 投递的唤醒丢失的问题：`sched_ttwu_pending()` 只跨 wakelist 保留 `WF_MIGRATED`，丢掉了 `WF_RQ_SELECTED`，导致设置了 `SCX_OPS_ALLOW_QUEUED_WAKEUP` 的 BPF 调度器在 `ops.enqueue()` 中被错误告知 `ops.select_cpu()` 未运行，同时 `SCX_EV_SELECT_CPU_FALLBACK` 被少计。patch 1 在 `task_struct` 新增 `sched_rq_selected` 位把 `WF_RQ_SELECTED` 跨 wakelist 传递（include/linux/sched.h、kernel/sched/core.c，+13/-3，`Fixes: 3539c6411a7c`，Tejun Acked-by、Andrea Reviewed-by），patch 2 加 selftest。已按 tip/sched/urgent 基线（f4eb2ace3efd）重发；Tejun 再次表示愿经 sched_ext 收取并请 Peter 确认。
- sched-20261201（今天）：系列已推进到 **v3**（补丁邮件 `20261130130447.2225810-1/2` 于 2026-11-30 发出，正文未在当日缓存中获取到）；**Tejun Heo 在 v3 patch 1/2 上再次向 Peter Zijlstra 请求经 sched_ext 收取**：「Peter, would it be okay to route this through sched_ext?」。Peter 当日尚未回复，v3 无新代码说明。
- <a class="article-ref" href="/lkm/2026/12/16/sched-20261216-007-sched-core-preserve-wf-rq-selected-across-queued-wakeups.html">sched-20261216-007</a>（今天）：Tejun Heo ping 后 Peter Zijlstra 澄清此前误把该系列当成旧的 SCX_ENQ_CPU_SELECTED 修复并已标记完成，现给出 Acked-by 并同意走 sched_ext 树；Tejun 随后把 1-2 补丁 Applied 到 sched_ext/for-7.5（patch 1 加上 Peter 的 Acked-by）；之后 Peter 在 patch 讨论中追加一个可选优化问题：能否测试把 WF_MIGRATED 与 WF_RQ_SELECTED 排成相邻 bit，以获得更少 bitops 的 codegen。

## 背景与问题
（承接 <a class="article-ref" href="/lkm/2026/11/24/sched-20261124-006-sched-fix-scx-enq-cpu-selected-for-queued-wakeups.html">sched-20261124-006</a>）`ENQUEUE_RQ_SELECTED` 告诉调度类 `->select_task_rq()` 已为该次唤醒运行过，sched_ext 把它暴露为 `SCX_ENQ_CPU_SELECTED`。当 BPF 调度器设置 `SCX_OPS_ALLOW_QUEUED_WAKEUP` 时，唤醒可以经 ttwu wakelist 以两种方式投递：

1. 从 `p->on_cpu` 路径、在 `->select_task_rq()` 之前入 wakelist：此时 `WF_RQ_SELECTED` 本就没置位，`SCX_ENQ_CPU_SELECTED` 为 clear 是对的；
2. 从 `ttwu_queue()`、在 `->select_task_rq()` 之后入 wakelist：此时 `wake_flags` 里有 `WF_RQ_SELECTED`，但 `sched_ttwu_pending()` 只传递 `WF_MIGRATED`，该标志被丢弃，`ops.enqueue()` 被错误地告知 `ops.select_cpu()` 被跳过，`SCX_EV_SELECT_CPU_FALLBACK` 事件也因此少计。

### 2026-12-16 更新
v3 等待路由确认的问题今日解决：Peter 确认经 sched_ext 收取，Tejun 将 2 补丁系列接收进 sched_ext/for-7.5；同时 Peter 提出一个关于 wake_flags bit 布局的 codegen 测试建议。

## 技术方案
（承接 <a class="article-ref" href="/lkm/2026/11/24/sched-20261124-006-sched-fix-scx-enq-cpu-selected-for-queued-wakeups.html">sched-20261124-006</a>）2 补丁（+319/-3）：

- **patch 1/2 `sched/core: Preserve WF_RQ_SELECTED across queued wakeups`**：在 `task_struct` 新增 `unsigned sched_rq_selected:1`（与 `sched_remote_wakeup` 同位，注释解释 wakelist 队列化后不再由 `p->on_cpu` 串行化、该位依赖 `->sched_remote_wakeup` 的同一套可见性保证）；`__ttwu_queue_wakelist()` 保存 `p->sched_rq_selected = !!(wake_flags & WF_RQ_SELECTED)`；`sched_ttwu_pending()` 重建 `wake_flags`（`WF_MIGRATED` + `WF_RQ_SELECTED`）传给 `ttwu_do_activate()`，使 `activate_task()` 带上 `ENQUEUE_RQ_SELECTED`。case 1 不受影响。带 `Fixes: 3539c6411a7c`、`Acked-by: Tejun Heo`、`Reviewed-by: Andrea Righi`。
- **patch 2/2 `selftests/sched_ext: Test SCX_ENQ_CPU_SELECTED with queued wakeups`**：新增 `enq_cpu_selected` selftest，调度器设 `SCX_OPS_ALLOW_QUEUED_WAKEUP`，`ops.select_cpu()` 在 task storage 记录是否运行及 CPU，`ops.enqueue()` 对照 `SCX_ENQ_CPU_SELECTED` 统计 `nr_missing`/`nr_spurious`；每对 ping-pong 任务各自亲和到自己的两个 CPU 并 dispatch 到 `SCX_DSQ_LOCAL`，保证 waker/wakee 不共享 CPU 且 wakee 的 CPU 无其它任务（满足 `ttwu_queue_cond()` 的 LLC 内排队条件）；少于 4 CPU 或无 queued wakeup 时 skip。

今日缓存中未获取到 v3 补丁正文；从回复引用的 `In-Reply-To` 可见 v3 仍为 2 补丁，patch 1/2 的 commit 内容与代码改动未在缓存中体现。

### 2026-12-16 更新
合入内容为 v3 的 2 补丁：patch 1 在 task_struct 中保留跨 wakelist 的 WF_RQ_SELECTED（使 sched_ttwu_pending() 向 ops.enqueue() 正确传递 select_cpu 已运行信息），patch 2 为 selftests。Peter 提出的可选优化是把 WF_MIGRATED 与 WF_RQ_SELECTED 设为连续 bit，预期可用更少 bitops 重建 wake_flags，但需要实测 codegen 验证。

## 版本演进与当前进展
*current_version: v3（2026-11-30，<20261130130447.2225810-1-jpiecuch@google.com>）*。

- v1/v2/v2 RESEND 历史上已获 Tejun Acked-by、Andrea Righi Reviewed-by 并多次请求经 sched_ext 路由。
- 2026-12-16（今天）：Tejun ping → Peter 澄清误标记、给 Acked-by 并同意 ext tree → Tejun 把 1-2 Applied 到 sched_ext/for-7.5 → Peter 追加相邻 bit 的 codegen 测试建议。

## Maintainer 意见与讨论焦点
- **Peter Zijlstra（sched 维护者）**："Sorry; I had confused this with that earlier SCX_ENQ_CPU_SELECTED fix and marked it done with. Hmm, yeah, you take it through the ext tree I suppose. Acked-by: Peter Zijlstra (Intel)"；随后建议测试 WF_MIGRATED 与 WF_RQ_SELECTED 相邻 bit 能否改善 codegen（非阻塞）。
- **Tejun Heo（sched_ext 维护者）**：Applied 1-2 to sched_ext/for-7.5，并在 patch 1 附上 Peter Acked-by。
- 无 NAK；唯一开放项是可选 codegen 微优化是否值得再发一版。

## 合入评估
*likelihood=merged*。补丁 1-2 已由 Tejun Heo 接收进 `sched_ext/for-7.5`（patch 1 带 `Acked-by: Peter Zijlstra (Intel)`）。*blocking_issues*：无；Peter 的相邻 bit 建议属可选优化，不阻塞已收版本。*next_action*：跟踪 sched_ext/for-7.5 进入主线；如有人测试可反馈 WF_MIGRATED/WF_RQ_SELECTED 相邻 bit 的 codegen 结果。

## 效果评估
本日无量化数据；Peter 对相邻 bit 布局的预期（更少 bitops）是主观判断，尚需编译/反汇编对比。原修复解决的是 queued wakeups 下 SCX_ENQ_CPU_SELECTED 丢失与 SCX_EV_SELECT_CPU_FALLBACK 少计，selftest 覆盖已随 patch 2 提交。

## 我可以参与的点
- **testing**：在 ≥4 CPU 的 lockdep/KCSAN 内核上运行 enq_cpu_selected selftest；对比 WF_MIGRATED/WF_RQ_SELECTED 连续 bit 与当前布局的编译输出，把 codegen 结果回帖给 Peter。
- **review**：核对 v3 合入版本中 sched_rq_selected 注释与 wake_flags 重建路径（可结合 selftest 结果）。

## 参考链接
- v3 系列 cover: https://lore.kernel.org/all/20261130130447.2225810-1-jpiecuch@google.com/
- Tejun ping: https://lore.kernel.org/all/057f2ae8a186bfff7848ea8e673c3f1f@kernel.org/
- Peter Acked-by: https://lore.kernel.org/all/20261215212049.GC2982931@noisy.programming.kicks-ass.net/
- Tejun Applied: https://lore.kernel.org/all/9eeaf4acce23248536eb04a0b7e33001@kernel.org/
- Peter codegen 建议: https://lore.kernel.org/all/20261216090127.GG2160990@noisy.programming.kicks-ass.net/
