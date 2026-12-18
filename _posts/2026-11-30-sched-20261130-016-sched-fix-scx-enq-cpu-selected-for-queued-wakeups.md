---
id: sched-20261130-016
date: '2026-11-30'
subject: 'sched: Fix SCX_ENQ_CPU_SELECTED for queued wakeups'
subsystem: sched
type: fix
status: under_review
severity: medium
thread_root_msgid: <20261123171637.3859594-1-jpiecuch@google.com>
lore_url: https://lore.kernel.org/all/20261130130447.2225810-1-jpiecuch@google.com/
authors:
- Kuba Piecuch
maintainers_involved:
- Tejun Heo
- Andrea Righi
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
  summary: rebase 到 sched_ext/for-7.4-fixes（d43078a23723）；patch 1 补 Cc stable；patch
    2 补 skeleton/pipe fd 清理
  review_outcome: v3 刚发出，尚无新 review
upstream_commit: null
fixes_commit: 3539c6411a7c
merged_branch: null
merge_assessment:
  likelihood: high
  blocking_issues:
  - v3 尚无 final review/收取
  - 需确认 patch 2 错误路径清理完整无残留
  next_action: Tejun 复核 v3 并收入 sched_ext 树，随后进主线并处理 stable 回合依赖
contribution_opportunities:
- kind: testing
  description: ≥4 CPU lockdep/KCSAN 下运行 enq_cpu_selected selftest，并注入加载失败/pipe 错误路径验证清理
- kind: review
  description: 核对 sched_rq_selected 位布局/可见性与 sched_ttwu_pending 重建 wake_flags 的正确性
- kind: discussion
  description: 确认字段布局对 task_struct 大小/缓存行影响及 SCX_ENQ_CPU_SELECTED 文档语义
generated_at: '2026-11-30T23:59:00+08:00'
source_email_count: 4
related_articles:
- sched-20261124-006
tags:
- sched_ext
title: 'sched: Fix SCX_ENQ_CPU_SELECTED for queued wakeups'
layout: article
---

## TL;DR

本文为增量更新，完整脉络见下。

- <a class="article-ref" href="/lkm/2026/11/24/sched-20261124-006-sched-fix-scx-enq-cpu-selected-for-queued-wakeups.html">sched-20261124-006</a>：Kuba Piecuch 的 2 补丁系列（RESEND v2）修 `SCX_ENQ_CPU_SELECTED` 经 wakelist 投递的唤醒丢失的问题：`sched_ttwu_pending()` 只跨 wakelist 保留 `WF_MIGRATED`，丢掉了 `WF_RQ_SELECTED`，导致设置了 `SCX_OPS_ALLOW_QUEUED_WAKEUP` 的 BPF 调度器在 `ops.enqueue()` 中被错误告知 `ops.select_cpu()` 未运行，同时 `SCX_EV_SELECT_CPU_FALLBACK` 被少计。patch 1 在 `task_struct` 新增 `sched_rq_selected` 位把 `WF_RQ_SELECTED` 跨 wakelist 传递（include/linux/sched.h、kernel/sched/core.c，+13/-3，`Fixes: 3539c6411a7c`，Tejun Acked-by、Andrea Reviewed-by），patch 2 加 selftest。已按 tip/sched/urgent 基线（f4eb2ace3efd）重发；Tejun 再次表示愿经 sched_ext 收取并请 Peter 确认。
- <a class="article-ref" href="/lkm/2026/11/30/sched-20261130-016-sched-fix-scx-enq-cpu-selected-for-queued-wakeups.html">sched-20261130-016</a>（今天）：**v3 发出，rebase 到 `sched_ext/for-7.4-fixes`（d43078a23723）**——按 Tejun 要求改基线（`sched/core.c` 与 `include/linux/sched.h` 改动只被 sched_ext 消费，与 `2f7928516314` 走 sched_ext 树的先例一致）；patch 1 增加 `Cc: stable@vger.kernel.org # v6.15+`；patch 2 按 Sashiko 意见在 setup() 中加载失败时销毁 BPF skeleton，并在 spawn_pair() 错误路径关闭打开的 pipe fd、对 fork 出的 worker 关闭未用 pipe 端。作者同时把旧线程的 RESEND 说明指向新 v3。当前 patch 1 仍带 Tejun 的 `Acked-by` 与 Andrea 的 `Reviewed-by`，无新反对。

## 背景与问题

（承接 <a class="article-ref" href="/lkm/2026/11/24/sched-20261124-006-sched-fix-scx-enq-cpu-selected-for-queued-wakeups.html">sched-20261124-006</a>）`ENQUEUE_RQ_SELECTED` 告诉调度类 `->select_task_rq()` 已为该次唤醒运行过，sched_ext 把它暴露为 `SCX_ENQ_CPU_SELECTED`。当 BPF 调度器设置 `SCX_OPS_ALLOW_QUEUED_WAKEUP` 时，唤醒可以经 ttwu wakelist 以两种方式投递：

1. 从 `p->on_cpu` 路径、在 `->select_task_rq()` 之前入 wakelist：此时 `WF_RQ_SELECTED` 本就没置位，`SCX_ENQ_CPU_SELECTED` 为 clear 是对的；
2. 从 `ttwu_queue()`、在 `->select_task_rq()` 之后入 wakelist：此时 `wake_flags` 里有 `WF_RQ_SELECTED`，但 `sched_ttwu_pending()` 只传递 `WF_MIGRATED`，该标志被丢弃，`ops.enqueue()` 被错误地告知 `ops.select_cpu()` 被跳过，`SCX_EV_SELECT_CPU_FALLBACK` 事件也因此少计。

## 技术方案

2 补丁（+340/-3；v3 中 patch 1 与 v2 代码一致，patch 2 增加资源清理）：

- **patch 1/2 `sched/core: Preserve WF_RQ_SELECTED across queued wakeups`**：在 `task_struct` 新增 `unsigned sched_rq_selected:1`（与 `sched_remote_wakeup` 同位，注释解释 wakelist 队列化后不再由 `p->on_cpu` 串行化、该位依赖 `->sched_remote_wakeup` 的同一套可见性保证）；`__ttwu_queue_wakelist()` 保存 `p->sched_rq_selected = !!(wake_flags & WF_RQ_SELECTED)`；`sched_ttwu_pending()` 重建 `wake_flags`（`WF_MIGRATED` + `WF_RQ_SELECTED`，局部变量 `int wake_flags = 0;`）传给 `ttwu_do_activate()`，使 `activate_task()` 带上 `ENQUEUE_RQ_SELECTED`。case 1 不受影响。带 `Fixes: 3539c6411a7c`、`Cc: stable@vger.kernel.org # v6.15+`、`Acked-by: Tejun Heo`、`Reviewed-by: Andrea Righi`。
- **patch 2/2 `selftests/sched_ext: Test SCX_ENQ_CPU_SELECTED with queued wakeups`**：新增 `enq_cpu_selected` selftest，调度器设 `SCX_OPS_ALLOW_QUEUED_WAKEUP`，`ops.select_cpu()` 在 task storage 记录是否运行及 CPU，`ops.enqueue()` 对照 `SCX_ENQ_CPU_SELECTED` 统计 `nr_selected`/`nr_queued`/`nr_missing`/`nr_spurious`；每对 ping-pong 任务各自亲和到自己的两个 CPU 并 dispatch 到 `SCX_DSQ_LOCAL`，保证 waker/wakee 不共享 CPU 且 wakee 的 CPU 无其它任务（满足 `ttwu_queue_cond()` 的 LLC 内排队条件）；少于 4 CPU 或无 queued wakeup 时 skip。
- **v3 变更**：按 Tejun 要求把基线从 `tip/sched/urgent (f4eb2ace3efd)` 改为 `sched_ext/for-7.4-fixes (d43078a23723)`；patch 1 增加 `Cc: stable # v6.15+`；patch 2 在 `setup()` 加载失败路径销毁 BPF skeleton，在 `spawn_pair()` 错误路径关闭已打开的 pipe fd，并让 fork 出的 worker 关闭未使用的 pipe 端（Sashiko 发现）。提交说明指出 `kernel/sched/core.c` 的改动仅被 sched_ext 消费，与 `2f7928516314 ("sched/core: Pass ENQUEUE_RQ_SELECTED on initial enqueue")` 经 sched_ext 树收取的先例一致。

## 版本演进与当前进展

*current_version: v3（2026-11-30，`<20261130130447.2225810-1-jpiecuch@google.com>`，2 补丁）*。

- v1（2026-10-23，`<20261023144811.2230393-1-jpiecuch@google.com>`）→ v2（2026-10-26，`<20261026114429.209588-1-jpiecuch@google.com>`）：patch 1 按 Andrea 意见重述描述、区分 `->select_task_rq()` 前后的 wakelist 路径并修正 `ttwu_do_activate()` 名称，加入 Tejun Acked-by 与 Andrea Reviewed-by；patch 2 按 Sashiko 意见给每对任务独立两 CPU 并 dispatch 到 `SCX_DSQ_LOCAL`、<4 CPU 时 skip。
- v2 RESEND（2026-11-24，`<20261123171637.3859594-1-jpiecuch@google.com>`）：仅 rebase 到 tip/sched/urgent（`f4eb2ace3efd`），无代码或提交信息改动（<a class="article-ref" href="/lkm/2026/11/24/sched-20261124-006-sched-fix-scx-enq-cpu-selected-for-queued-wakeups.html">sched-20261124-006</a>）。
- **v3（2026-11-30）**：rebase 到 `sched_ext/for-7.4-fixes (d43078a23723)`（Tejun 要求），patch 1 补 `Cc: stable`，patch 2 补 skeleton/pipe fd 清理（Sashiko）；21:08 另在旧 RESEND 线程回帖指向 v3（`<20261130130832.3442351-1-jpiecuch@google.com>`）。v3 刚发出，尚无新 review。

## Maintainer 意见与讨论焦点

- **Tejun Heo（sched_ext 维护者）**：此前给 patch 1 `Acked-by` 并询问是否可经 sched_ext 树收取；v3 的 `Changes in v3` 注明 rebase 到 `sched_ext/for-7.4-fixes` 是按 Tejun 要求，说明其收取路径已定。
- **Andrea Righi（sched_ext 维护者）**：patch 1 已给 `Reviewed-by`；v2 时推动描述与测试改造，v3 未见表态（无反对）。
- **Sashiko（AI reviewer）**：v3 前对 selftest 提出资源泄漏问题（BPF skeleton 未在加载失败时销毁、pipe fd 未在错误路径/worker 中关闭），已在 patch 2 中处理。
- 无 NAK；未决点仅为 v3 新清理代码的 review 与收取时间。

## 合入评估

*likelihood=high*。修复小而清晰、带真实复现与 selftest，patch 1 有 Tejun Acked-by 与 Andrea Reviewed-by，基线已按维护者要求改到 `sched_ext/for-7.4-fixes` 并补 `Cc: stable`，patch 2 的 Sashiko 清理也已落实；只差 Tejun 收入 sched_ext 树。*blocking_issues*：① v3 尚无 final review/收取；② 需确认 patch 2 新增的错误路径清理完整（无 fd/skeleton 残留）。*next_action*：Tejun 复核 v3 并收入 sched_ext 树；随后进入主线并为 stable 提供 `Fixes: 3539c6411a7c` 的回合依赖。

## 效果评估

作者此前在 4-vCPU VM 上给出 A/B（cover 所述）：2 秒内约 100k 次 queued wakeup，无 patch 1 时这些唤醒全部出现「`ops.select_cpu()` 被调用但 `SCX_ENQ_CPU_SELECTED` 为 clear」，打 patch 1 后为 0；selftest 可自动检测 `nr_missing`/`nr_spurious` 与错误 CPU 的 queued wakeup。无性能开销数据；本日 v3 未附新数据。

## 我可以参与的点

- **testing**：在 ≥4 CPU 的 lockdep/KCSAN 内核上运行 `enq_cpu_selected` selftest，并注入加载失败/pipe 错误路径验证 patch 2 的 skeleton 与 fd 清理无泄漏；验证未设 `SCX_OPS_ALLOW_QUEUED_WAKEUP` 的调度器行为不受影响。
- **review**：核对 `sched_rq_selected` 位与 `sched_remote_wakeup` 同字/可见性注释的正确性，以及 `sched_ttwu_pending()` 在 `WARN_ON_ONCE(task_cpu(p) != cpu_of(rq))` 修正路径下标志是否仍正确。
- **discussion**：确认 `sched_rq_selected` 字段布局对 `task_struct` 大小/热点缓存行的影响，以及 `Kernel doc` 中是否需同步说明 `SCX_ENQ_CPU_SELECTED` 的 queued wakeup 语义。

## 参考链接

- v3 cover（今天）: https://lore.kernel.org/all/20261130130447.2225810-1-jpiecuch@google.com/
- v3 patch 1/2: https://lore.kernel.org/all/20261130130447.2225810-2-jpiecuch@google.com/
- v3 patch 2/2: https://lore.kernel.org/all/20261130130447.2225810-3-jpiecuch@google.com/
- 旧线程指向 v3: https://lore.kernel.org/all/20261130130832.3442351-1-jpiecuch@google.com/
- RESEND v2 cover（前序）: https://lore.kernel.org/all/20261123171637.3859594-1-jpiecuch@google.com/
- Tejun 询问经 sched_ext 收取（前序）: https://lore.kernel.org/all/63a74522c0ac114cc14846a3880424e3@kernel.org/
- v2: https://lore.kernel.org/all/20261026114429.209588-1-jpiecuch@google.com/
- v1: https://lore.kernel.org/all/20261023144811.2230393-1-jpiecuch@google.com/
