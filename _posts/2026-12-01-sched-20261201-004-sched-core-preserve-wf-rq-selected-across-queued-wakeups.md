---
id: sched-20261201-004
date: '2026-12-01'
subject: 'sched/core: Preserve WF_RQ_SELECTED across queued wakeups'
subsystem: sched
type: fix
status: under_review
severity: medium
thread_root_msgid: <20261130130447.2225810-1-jpiecuch@google.com>
lore_url: https://lore.kernel.org/all/20261130130447.2225810-1-jpiecuch@google.com/
authors:
- Kuba Piecuch
maintainers_involved:
- Tejun Heo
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
  review_outcome: 等 Peter Zijlstra 回复路由问题
upstream_commit: null
fixes_commit: 3539c6411a7c
merged_branch: null
merge_assessment:
  likelihood: high
  blocking_issues:
  - 等 Peter Zijlstra 确认路由（经 sched_ext 收取）
  - v3 补丁正文与相对 v2 的改动未在缓存中获取到
  - stable 适用性评估尚无明确结论
  next_action: Peter 确认后由 Tejun 经 sched_ext 树收取，并附 stable 适用性评估
contribution_opportunities:
- kind: testing
  description: ≥4 CPU lockdep/KCSAN 上跑 enq_cpu_selected selftest，验证无 ALLOW_QUEUED_WAKEUP
    时行为不变及 v3 与 v2 一致
- kind: review
  description: 核对 sched_rq_selected 可见性注释与 sched_ttwu_pending 重建 wake_flags 的正确性
- kind: testing
  description: 在 6.12+ stable 候选内核验证该修复的回合适用性
generated_at: '2026-12-01T23:59:00+08:00'
source_email_count: 1
related_articles:
- sched-20261124-006
tags:
- sched_ext
title: 'sched/core: Preserve WF_RQ_SELECTED across queued wakeups'
layout: article
---

## TL;DR
本文为增量更新，完整脉络见下。

- <a class="article-ref" href="/lkm/2026/11/24/sched-20261124-006-sched-fix-scx-enq-cpu-selected-for-queued-wakeups.html">sched-20261124-006</a>：Kuba Piecuch 的 2 补丁系列（RESEND v2）修 `SCX_ENQ_CPU_SELECTED` 经 wakelist 投递的唤醒丢失的问题：`sched_ttwu_pending()` 只跨 wakelist 保留 `WF_MIGRATED`，丢掉了 `WF_RQ_SELECTED`，导致设置了 `SCX_OPS_ALLOW_QUEUED_WAKEUP` 的 BPF 调度器在 `ops.enqueue()` 中被错误告知 `ops.select_cpu()` 未运行，同时 `SCX_EV_SELECT_CPU_FALLBACK` 被少计。patch 1 在 `task_struct` 新增 `sched_rq_selected` 位把 `WF_RQ_SELECTED` 跨 wakelist 传递（include/linux/sched.h、kernel/sched/core.c，+13/-3，`Fixes: 3539c6411a7c`，Tejun Acked-by、Andrea Reviewed-by），patch 2 加 selftest。已按 tip/sched/urgent 基线（f4eb2ace3efd）重发；Tejun 再次表示愿经 sched_ext 收取并请 Peter 确认。
- sched-20261201（今天）：系列已推进到 **v3**（补丁邮件 `20261130130447.2225810-1/2` 于 2026-11-30 发出，正文未在当日缓存中获取到）；**Tejun Heo 在 v3 patch 1/2 上再次向 Peter Zijlstra 请求经 sched_ext 收取**：「Peter, would it be okay to route this through sched_ext?」。Peter 当日尚未回复，v3 无新代码说明。

## 背景与问题
（承接 <a class="article-ref" href="/lkm/2026/11/24/sched-20261124-006-sched-fix-scx-enq-cpu-selected-for-queued-wakeups.html">sched-20261124-006</a>）`ENQUEUE_RQ_SELECTED` 告诉调度类 `->select_task_rq()` 已为该次唤醒运行过，sched_ext 把它暴露为 `SCX_ENQ_CPU_SELECTED`。当 BPF 调度器设置 `SCX_OPS_ALLOW_QUEUED_WAKEUP` 时，唤醒可以经 ttwu wakelist 以两种方式投递：

1. 从 `p->on_cpu` 路径、在 `->select_task_rq()` 之前入 wakelist：此时 `WF_RQ_SELECTED` 本就没置位，`SCX_ENQ_CPU_SELECTED` 为 clear 是对的；
2. 从 `ttwu_queue()`、在 `->select_task_rq()` 之后入 wakelist：此时 `wake_flags` 里有 `WF_RQ_SELECTED`，但 `sched_ttwu_pending()` 只传递 `WF_MIGRATED`，该标志被丢弃，`ops.enqueue()` 被错误地告知 `ops.select_cpu()` 被跳过，`SCX_EV_SELECT_CPU_FALLBACK` 事件也因此少计。

## 技术方案
（承接 <a class="article-ref" href="/lkm/2026/11/24/sched-20261124-006-sched-fix-scx-enq-cpu-selected-for-queued-wakeups.html">sched-20261124-006</a>）2 补丁（+319/-3）：

- **patch 1/2 `sched/core: Preserve WF_RQ_SELECTED across queued wakeups`**：在 `task_struct` 新增 `unsigned sched_rq_selected:1`（与 `sched_remote_wakeup` 同位，注释解释 wakelist 队列化后不再由 `p->on_cpu` 串行化、该位依赖 `->sched_remote_wakeup` 的同一套可见性保证）；`__ttwu_queue_wakelist()` 保存 `p->sched_rq_selected = !!(wake_flags & WF_RQ_SELECTED)`；`sched_ttwu_pending()` 重建 `wake_flags`（`WF_MIGRATED` + `WF_RQ_SELECTED`）传给 `ttwu_do_activate()`，使 `activate_task()` 带上 `ENQUEUE_RQ_SELECTED`。case 1 不受影响。带 `Fixes: 3539c6411a7c`、`Acked-by: Tejun Heo`、`Reviewed-by: Andrea Righi`。
- **patch 2/2 `selftests/sched_ext: Test SCX_ENQ_CPU_SELECTED with queued wakeups`**：新增 `enq_cpu_selected` selftest，调度器设 `SCX_OPS_ALLOW_QUEUED_WAKEUP`，`ops.select_cpu()` 在 task storage 记录是否运行及 CPU，`ops.enqueue()` 对照 `SCX_ENQ_CPU_SELECTED` 统计 `nr_missing`/`nr_spurious`；每对 ping-pong 任务各自亲和到自己的两个 CPU 并 dispatch 到 `SCX_DSQ_LOCAL`，保证 waker/wakee 不共享 CPU 且 wakee 的 CPU 无其它任务（满足 `ttwu_queue_cond()` 的 LLC 内排队条件）；少于 4 CPU 或无 queued wakeup 时 skip。

今日缓存中未获取到 v3 补丁正文；从回复引用的 `In-Reply-To` 可见 v3 仍为 2 补丁，patch 1/2 的 commit 内容与代码改动未在缓存中体现。

## 版本演进与当前进展
*current_version: v3（2026-11-30，`<20261130130447.2225810-1-jpiecuch@google.com>`，2 补丁）*。

- v1（2026-10-23，`<20261023144811.2230393-1-jpiecuch@google.com>`）→ v2（2026-10-26，`<20261026114429.209588-1-jpiecuch@google.com>`）：patch 1 按 Andrea 意见重述描述、区分 `->select_task_rq()` 前后的 wakelist 路径并修正 `ttwu_do_activate()` 名称，加入 Tejun Acked-by 与 Andrea Reviewed-by；patch 2 按 Sashiko 意见给每对任务独立两 CPU 并 dispatch 到 `SCX_DSQ_LOCAL`、<4 CPU 时 skip。
- RESEND v2（2026-11-24，`<20261123171637.3859594-1-jpiecuch@google.com>`）：仅 rebase 到 tip/sched/urgent（`f4eb2ace3efd`），无代码或提交信息改动（<a class="article-ref" href="/lkm/2026/11/24/sched-20261124-006-sched-fix-scx-enq-cpu-selected-for-queued-wakeups.html">sched-20261124-006</a>）；Tejun 当日请求经 sched_ext 收取。
- v3（2026-11-30，`<20261130130447.2225810-1-jpiecuch@google.com>`，patch 1/2 `<20261130130447.2225810-2-jpiecuch@google.com>`）：补丁正文未在今日缓存中获取到，从引用的 subject 与 In-Reply-To 可见仍为 2 补丁的 v3。
- 2026-12-01（今天）：Tejun 在 v3 patch 1/2 上再次问 Peter 是否可经 sched_ext 路由收取；作者当日未发言。

## Maintainer 意见与讨论焦点
- **Tejun Heo（sched_ext 维护者）**：此前已给 patch 1 `Acked-by`；在 v2 与今日 v3 上两次向 Peter Zijlstra 请求经 sched_ext 树收取——今日回复（针对 v3 patch 1/2）全文仅「Peter, would it be okay to route this through sched_ext?」。
- **Andrea Righi（sched_ext 共同维护者，前序评审）**：patch 1 已给 `Reviewed-by`，并推动了 v2 对 wakelist 两种路径描述的澄清与测试改造（今日缓存未见其新回复）。
- **Peter Zijlstra**：截至今日缓存无回复，路由问题仍悬置。
- 未决/分歧：无技术 NAK；唯一待决是补丁路由（经由 sched_ext 还是 sched/urgent 树），已等待多日。

## 合入评估
*likelihood=high*。修复小而清晰、带真实数据佐证与 selftest，patch 1 已有 Tejun Acked-by 与 Andrea Reviewed-by，并已 rebase 到 tip/sched/urgent；v3 已发出，Tejun 再次表示愿经 sched_ext 收取。*blocking_issues*：① 等 Peter Zijlstra 确认路由（经 sched_ext 收取）；② v3 补丁正文/基线变更未在缓存中获取到，需确认相对 v2 是否有改动；③ stable 适用性评估尚未见明确结论。*next_action*：Peter 确认路由后由 Tejun 经 sched_ext 树收取（或按 Peter 意见走 sched/urgent），并附 stable 适用性评估。

## 效果评估
（承接 <a class="article-ref" href="/lkm/2026/11/24/sched-20261124-006-sched-fix-scx-enq-cpu-selected-for-queued-wakeups.html">sched-20261124-006</a>）作者在 4-vCPU VM 上给出 A/B：2 秒内约 100k 次 queued wakeup，无 patch 1 时这些唤醒全部出现「`ops.select_cpu()` 被调用但 `SCX_ENQ_CPU_SELECTED` 为 clear」，打 patch 1 后为 0；selftest 可自动检测 `nr_missing`/`nr_spurious` 与 `wrong_rq`。无性能开销数据，今日无新增数据。

## 我可以参与的点
- **testing**：在 ≥4 CPU 的 lockdep/KCSAN 内核上运行 `enq_cpu_selected` selftest，并验证未设 `SCX_OPS_ALLOW_QUEUED_WAKEUP` 的调度器行为不受影响；确认 v3 相对 v2 的行为一致。
- **review**：核对 v3 patch 1/2 的 `sched_rq_selected` 位可见性注释与 `sched_ttwu_pending()` 在 `WARN_ON_ONCE(task_cpu(p) != cpu_of(rq))` 修正路径下标志重建的正确性。
- **testing**：在 stable 候选内核（含 6.12+）上验证该修复与 `Fixes: 3539c6411a7c` 是否适合回合。

## 参考链接
- RESEND v2 cover: https://lore.kernel.org/all/20261123171637.3859594-1-jpiecuch@google.com/
- patch 1/2（v2）: https://lore.kernel.org/all/20261123171637.3859594-2-jpiecuch@google.com/
- patch 2/2（v2）: https://lore.kernel.org/all/20261123171637.3859594-3-jpiecuch@google.com/
- v3 cover: https://lore.kernel.org/all/20261130130447.2225810-1-jpiecuch@google.com/
- v3 patch 1/2: https://lore.kernel.org/all/20261130130447.2225810-2-jpiecuch@google.com/
- Tejun 今日询问路由: https://lore.kernel.org/all/aw2qhkq7hgv6fsP6@slm.duckdns.org/
- Tejun 前次询问经 sched_ext 收取: https://lore.kernel.org/all/63a74522c0ac114cc14846a3880424e3@kernel.org/
- v2: https://lore.kernel.org/all/20261026114429.209588-1-jpiecuch@google.com/
- v1: https://lore.kernel.org/all/20261023144811.2230393-1-jpiecuch@google.com/
