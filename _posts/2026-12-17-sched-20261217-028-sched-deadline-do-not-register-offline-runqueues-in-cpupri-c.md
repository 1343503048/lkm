---
id: sched-20261217-028
date: '2026-12-17'
subject: 'sched/deadline: Do not register offline runqueues in cpupri/cpudl'
subsystem: sched
type: fix
status: under_review
severity: medium
thread_root_msgid: <20261207144641.295484-1-keisuke.nishimura@inria.fr>
lore_url: https://lore.kernel.org/all/ayPyD7TDID1MRmCA@jlelli-thinkpadt14gen4.remote.csb/
authors:
- Keisuke Nishimura
maintainers_involved:
- Juri Lelli
current_version: v2
patch_series:
- version: v1
  msgid: <20261207144641.295484-1-keisuke.nishimura@inria.fr>
  date: '2026-12-07'
  summary: inc_dl_deadline()/dec_dl_deadline() 仅在 rq->online 时更新 cpupri/cpudl；Fixes
    b13772f81356
  review_outcome: 当日无 review；今日 Juri 详细 review 并附条件给 Reviewed-by
- version: v2
  msgid: null
  date: '2026-12-16'
  summary: v2（今日缓存未含邮件）；按 Juri 要求补 changelog 场景与 cpudl 后果、加第二个 Fixes 6bfd6d72f51c5、保持
    earliest_dl.curr 原更新顺序
  review_outcome: Mathieu 同意原样携带进其拆分系列（Keisuke 保持 author）；Juri 重排测试分支
upstream_commit: null
fixes_commit: b13772f81356
merged_branch: null
merge_assessment:
  likelihood: high
  blocking_issues:
  - v2 需按 Juri 意见补 changelog、第二个 Fixes 6bfd6d72f51c5、保持 earliest_dl.curr 原更新顺序
  - 与 Mathieu v17 系列携带合并（保留作者）及测试辅助声明整理
  next_action: Keisuke 确认/更新 v2；Mathieu 在 v17 系列纳入并回复 Juri，随后进入 sched/core
contribution_opportunities:
- kind: testing
  description: 按 isolcpus=domain,2 + CPU7 hotplug 场景在 tip 与打补丁内核对照复现并跑 deadline_bw_test
    cpudl 用例
- kind: review
  description: 核对 v2 的更新顺序、两个 Fixes 标签与 changelog 场景描述
- kind: testing
  description: 在 Mathieu v17 叠加后回归 CPU hotplug 与 isolcpus=domain 的 DL 放置行为
generated_at: '2026-12-17T23:59:00+08:00'
source_email_count: 3
related_articles:
- sched-20261207-019
tags:
- deadline
- rt
- affinity
title: 'sched/deadline: Do not register offline runqueues in cpupri/cpudl'
layout: article
---

## TL;DR
本文为增量更新，完整脉络见下。

- <a class="article-ref" href="/lkm/2026/12/07/sched-20261207-019-sched-deadline-do-not-register-offline-runqueues-in-cpupri-c.html">sched-20261207-019</a>：Keisuke Nishimura 发单补丁修 SCHED_DEADLINE 在 CPU 离线 rq 上错误更新 cpupri/cpudl 的问题：CPU 下线时 `set_rq_offline()` 把其 cpupri 设为 `CPUPRI_INVALID`，但之后 DL 任务（如 fair server）仍可能在该 rq 上 enqueue/dequeue，`inc_dl_deadline()`/`dec_dl_deadline()` 未检查 `rq->online` 就覆盖 `CPUPRI_INVALID`；当该 rq 之后切换到其他 root domain 时，`rq_attach_root()` 只在 CPU 当时 online 才清理旧 root domain，导致 stale cpupri 值留在旧 root domain，任务可能被错误放到已在旧 domain 中离线的 CPU 上。补丁按 RT 侧 `inc_rt_prio_smp()`/`dec_rt_prio_smp()` 的做法，仅在 `rq->online` 时更新 cpupri/cpudl。带 `Fixes: b13772f81356 ("sched/cpupri: Add CPUPRI_HIGHER")`，作者说明问题由 QEMU 随机测试发现、用 coding agents 辅助编写；当日刚发出、暂无 review。
- <a class="article-ref" href="/lkm/2026/12/17/sched-20261217-028-sched-deadline-do-not-register-offline-runqueues-in-cpupri-c.html">sched-20261217-028</a>（今天）：**Juri Lelli 给出详细 review 并给 `Reviewed-by`（附条件修改 changelog/第二个 Fixes tag）**——认可修复与 RT 侧一致，要求 changelog 说明 DL entity 如何进入该路径（`rq->online` 在 `sched_cpu_deactivate()` 清除、仅在 `sched_cpu_activate()` 置位，而 `cpu_online()` 仍为 true，cpuhp/N、ksoftirqd 与 per-CPU kworker 仍运行并启动 fair server，随后 `sched_cpu_dying()` 在 rq 已离线时停止它；`rq_online_dl()` 从 `earliest_dl.curr` 重建 cpudl，因此上线时不丢状态）。Juri 同时指出：**Sashiko 发现把 `earliest_dl.curr` 更新移到 `cpudl_set()` 之后会扩大已有竞态窗口**（`dl_task_is_earliest_deadline()` 在 `cpudl_find()` 后无 rq lock 读 `earliest_dl.curr`，若 `dl_nr_running` 已为 1 而 curr 仍为 0 则返回 false 使 `find_lock_later_rq()` 放弃 push；窗口已存在但不应扩大），给出保持原顺序的写法。**cpudl 部分确有可见问题**：fair server 是延迟的，仅在该窗口内若该 CPU 的 fair 任务曾被饿死才会入队；`sched_cpu_dying()` dequeue 与上线路径 enqueue（在 `sched_cpu_activate()` 之前）会在 `def_root_domain` 的 cpupri 留下 `CPUPRI_HIGHER`（RT 放置会跳过）和 cpudl 条目；在 `isolcpus=domain,2` 且 CPU 7 被如此反复 hotplug 时，允许在 CPU 2 与 7 上运行的 DL 任务在 CPU 2 被唤醒、而 2 上有更早 deadline 任务运行时，会被 `find_later_rq()` 放到另一 root domain 的 CPU 7 上（tip sched/core 可复现，打此补丁不复现）。Juri 已为此与 `rd->online` 补丁写了 `deadline_bw_test` 用例。要求 changelog 提及 cpudl 并为它加第二个 `Fixes`：`6bfd6d72f51c5`（"sched/deadline: speed up SCHED_DEADLINE pushes with a push-heap"，无条件的 `cpudl_set()` 早于 `b13772f81356`）；满足后可直接加其 `Reviewed-by`。Juri 还请 Mathieu 在其拆分的第一部分（1-10 加 42、43）携带该补丁与 cpudl 测试：Mathieu 同意原样携带 Keisuke 的 v2（作者不变），并问能否把测试依赖的 `HP_STATE` 与 `read_online()` 前声明移进 cpudl 测试以便独立应用；Juri 随即把测试分支重排为 cpudl 测试在前且独立、`rd->online` 测试在后，确认可按序应用。

## 背景与问题
（承接 <a class="article-ref" href="/lkm/2026/12/07/sched-20261207-019-sched-deadline-do-not-register-offline-runqueues-in-cpupri-c.html">sched-20261207-019</a>）DL 任务 enqueue 时会把其 CPU 在 root domain 中的 cpupri 设为 `CPUPRI_HIGHER`，dequeue 时设为剩余任务中的最高优先级。CPU 下线时 `set_rq_offline()` 把该 rq 的 cpupri 设为 `CPUPRI_INVALID`。然而 DL 任务（例如 fair server）之后仍可能在 rq 上 enqueue/dequeue，`inc_dl_deadline()` 与 `dec_dl_deadline()` 可能不检查 `rq->online` 就覆盖 `CPUPRI_INVALID`。stale 值会在 rq 移到其他 root domain 后留在旧 root domain（因为 `rq_attach_root()` 只在 CPU 当时 online 才清理旧 root domain），旧 root domain 中的任务于是可能被放到该 CPU 上。

v1 补丁给出的场景（`isolcpus=1`）：CPU 2 下线，一个 DL entity 在其上 enqueue 又 dequeue，然后 CPU 2 上线（`def` 为 `def_root_domain`）：

```
                     initially       CPU 2 offline     CPU 2 online
                     def  other      def    other      def    other
  CPUs               1    0,2,3      1,2    0,3        1      0,2,3
  valid in cpupri    1    0,2,3      1,2    0,3        1,2    0,2,3
```

CPU 2 上线后，`def_root_domain` 的 cpupri 仍把 CPU 2 记为有效；在 CPU 1 上唤醒一个 affinity 包含 CPU 2 的 RT 任务时，它可能被放到 CPU 2。

**今天 Juri 的补充分析**：

- **DL entity 如何进入该路径**：`rq->online` 在 `sched_cpu_deactivate()` 清除、仅在 `sched_cpu_activate()` 置位，而期间 `cpu_online()` 仍为 true，cpuhp/N、ksoftirqd 与 per-CPU kworker 仍运行并启动 fair server，`sched_cpu_dying()` 在 rq 已离线时停止它；`rq_online_dl()` 从 `earliest_dl.curr` 重建 cpudl（该字段保持更新），故 CPU 回来时状态不丢。
- **cpudl 部分的可见问题**：fair server 是延迟的，只在该窗口内若该 CPU 的 fair 任务此前被饿死才会入队；随后 `sched_cpu_dying()` dequeue 与上线路径在 `sched_cpu_activate()` 前的 enqueue 会在 `def_root_domain` 的 cpupri 留下 `CPUPRI_HIGHER`（RT placement 会跳过）并在 cpudl 留条目。`isolcpus=domain,2` 且反复 hotplug CPU 7 时，允许在 CPU 2、7 上运行的 DL 任务在 CPU 2 被唤醒且 CPU 2 上有更早 deadline 任务运行时，会被 `find_later_rq()` 放到另一 root domain 的 CPU 7——在 `tip sched/core` 上发生，打本补丁后不发生。
- **不要扩大 `earliest_dl.curr` 竞态窗口**：原 v1 改动顺序把 `earliest_dl.curr = deadline` 放到 `cpudl_set()` 之后；`dl_task_is_earliest_deadline()` 在 `cpudl_find()` 选中 CPU 后无 rq lock 读 `earliest_dl.curr`，若 `dl_nr_running` 已为 1 而 `curr` 仍为 0 会返回 false 使 `find_lock_later_rq()` 放弃 push（窗口本就存在，因为 `dl_nr_running` 先自增且 CPU 在 `cpudl_set()` 前位于 free_cpus，但不应扩大，且保持原顺序 diff 更小）。

## 技术方案
**v1**（`kernel/sched/deadline.c`，+13/−7）：在 `inc_dl_deadline()` 与 `dec_dl_deadline()` 更新 cpupri/cpudl 时增加 `rq->online` 检查：

- `inc_dl_deadline()`：仅当 `rq->online` 时执行 `cpupri_set(&rd->cpupri, rq->cpu, CPUPRI_HIGHER)`（当 `earliest_dl.curr == 0` 时）与 `cpudl_set(&rd->cpudl, rq->cpu, deadline)`；`dl_rq->earliest_dl.curr` 仍照常更新。
- `dec_dl_deadline()`：`cpupri_set(...)` 仅在 `rq->online` 时执行；`cpudl_set(...)`（非空分支）也在 `rq->online` 时执行；`cpudl_clear(...)` 原本已传 `rq->online`，保持。

**Juri 今日要求的修正（v2/最终形态）**：

保持原更新顺序，避免扩大 `earliest_dl.curr` 读取窗口：

```c
	if (rq->online && dl_rq->earliest_dl.curr == 0)
		cpupri_set(...CPUPRI_HIGHER);
	dl_rq->earliest_dl.curr = deadline;
	if (rq->online)
		cpudl_set(...);
```

- changelog 补充：DL entity 进入该路径的解释（`rq->online` 清除时 `cpu_online()` 仍 true、fair server 等）、以及 cpudl 的可见后果（`isolcpus=domain,2` + CPU 7 hotplug 导致 DL 任务被放到另一 root domain 的 CPU 7）；
- 增加第二个 `Fixes:` 标签指向 `6bfd6d72f51c5`（"sched/deadline: speed up SCHED_DEADLINE pushes with a push-heap"，无条件的 `cpudl_set()` 更老），保留原 `Fixes: b13772f81356`（"sched/cpupri: Add CPUPRI_HIGHER"）；
- 满足上述修改后 Juri 认可给 `Reviewed-by: Juri Lelli <juri.lelli@redhat.com>`；
- 携带安排：Mathieu 同意在其 v16 拆分的第一部分（1-10、42、43）之后原样携带 Keisuke 的 v2（Keisuke 保持 author），并把 cpudl 测试依赖的 `HP_STATE`/`read_online()` 前声明移入测试以便独立；Juri 已将测试分支重排为 cpudl 测试独立在前、`rd->online` 测试在后使用它，确认与 Keisuke 补丁一起可按序应用。

## 版本演进与当前进展
*current_version: v2（从今日 Mathieu 回复「I will take your v2 unchanged」可知已有 v2；v2 邮件未在今日缓存中获取到）*。

- 2026-12-07：v1 发出，无 review（<a class="article-ref" href="/lkm/2026/12/07/sched-20261207-019-sched-deadline-do-not-register-offline-runqueues-in-cpupri-c.html">sched-20261207-019</a>）。
- 2026-12-17（今天）：Juri 详细 review（肯定方向、要求补 changelog 场景与 cpudl 说明、第二个 Fixes、保持更新顺序不扩大竞态窗口），附条件给 `Reviewed-by`；请 Mathieu 在其拆分系列第一部分携带补丁与 cpudl 测试；Mathieu 同意原样携带 Keisuke 的 v2 并询问移动测试辅助声明；Juri 重排测试分支确认可应用。

## Maintainer 意见与讨论焦点
- **Juri Lelli（sched/deadline 维护者）**：肯定修复「matches what inc/dec_rt_prio_smp() already do」；要求 changelog 精确描述 fair server 如何触达、指出 cpudl 的真实可见问题（DL 任务被放到其他 root domain 的离线/周期 CPU）、要求第二个 Fixes（`6bfd6d72f51c5`）且不要扩大 `earliest_dl.curr` 竞态窗口；确认修改后可加 `Reviewed-by`；主动安排 Mathieu 携带并将测试分支重排。
- **Mathieu Desnoyers（x16 系列作者）**：同意把本补丁（Keisuke 保持 author）与 cpudl 测试放入拆分的第一部分（1-10、42、43 之后）；提出把 `HP_STATE` 与 `read_online()` 前声明移入 cpudl 测试以解耦依赖。
- **Keisuke Nishimura（作者）**：今日缓存未见其回复（但 v2 存在，Mathieu 表示将原样携带）。
- **Sashiko（自动 review）**：发现 `earliest_dl.curr` 顺序改动扩大竞态窗口的问题，被 Juri 采纳并据此要求保持原顺序。
- 无 NAK；当前只剩 v2 的 changelog/第二个 Fixes 与顺序调整落实，以及 Mathieu 系列携带的流程协调。

## 合入评估
*likelihood=high*。问题真实且有可复现场景（`isolcpus=domain,2` + CPU hotplug，tip 上可复现、打补丁后消失），修法获 Juri 明确认可并附条件 `Reviewed-by`，Mathieu 已同意在其拆分系列第一部分携带，Juri 也提供独立可用的 `deadline_bw_test` cpudl 用例。*blocking_issues*：① v2 需按 Juri 意见补 changelog（fair server 路径 + `isolcpus=domain,2` 场景）、加第二个 Fixes `6bfd6d72f51c5`、保持 `earliest_dl.curr` 原更新顺序；② 与 Mathieu v17 系列的携带合并（保留作者身份）；③ 测试分支/辅助声明整理需按 Mathieu/Juri 约定落地。*next_action*：Keisuke 确认/更新 v2（或 Mathieu 原样携带）；Mathieu 在 v17 系列中纳入并回复 Juri；随后随系列进入 sched/core。

## 效果评估
正确性修复，无性能数据。v1 示例说明 `def_root_domain` 的 cpupri 在 CPU 2 上线后本应只有 CPU 1 有效、修复后不再残留 CPU 2；今日 Juri 给出可复现场景（`isolcpus=domain,2`，反复 hotplug CPU 7，DL 任务被错误放到另一 root domain 的 CPU 7），并说明 tip sched/core 上可复现、加该补丁后不再复现；配套 `deadline_bw_test` 用例（cpudl 与 `rd->online` 两组）尚未在今日缓存给出运行结果数字。

## 我可以参与的点
- **testing**：按 Juri 的场景（`isolcpus=domain,2`，反复 offline/online CPU 7，期间让 fair 任务被饿死触发 fair server 入队）在 `tip sched/core` 与打补丁内核上对照复现并跑 `deadline_bw_test` 的 cpudl 用例。
- **review**：核对 v2 是否保持 `earliest_dl.curr` 原更新顺序、两个 Fixes 标签与 changelog 场景描述完整，以及 `dec_dl_deadline()` 的 `cpudl_set` 保护是否有遗漏。
- **testing**：在 Mathieu v17 系列叠加后回归 CPU hotplug 与 isolcpus=domain 下的 DL 放置（`rq_online_dl()` 重建 cpudl）行为。

## 参考链接
- Juri Lelli 今日 review: https://lore.kernel.org/all/ayPyD7TDID1MRmCA@jlelli-thinkpadt14gen4.remote.csb/
- Mathieu 回复同意携带: https://lore.kernel.org/all/a7f2d47c-e255-449b-8499-4cfeac5d95ed@efficios.com/
- Juri 重排测试分支确认: https://lore.kernel.org/all/ayP8AIdgdBngwTTP@jlelli-thinkpadt14gen4.remote.csb/
- v1 补丁: https://lore.kernel.org/all/20261207144641.295484-1-keisuke.nishimura@inria.fr/
- Juri 的测试分支: https://github.com/jlelli/linux/commits/tests/dl-offline
- tip-bot commit: 未获取到
- stable backport: 未获取到
