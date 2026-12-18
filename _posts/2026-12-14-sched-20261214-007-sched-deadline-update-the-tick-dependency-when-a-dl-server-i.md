---
id: sched-20261214-007
date: '2026-12-14'
subject: 'sched/deadline: Update the tick dependency when a dl_server is (de)queued'
subsystem: sched
type: bug
status: under_review
severity: medium
thread_root_msgid: <20261209111510.346562-1-michalblk@google.com>
lore_url: https://lore.kernel.org/all/20261209111510.346562-1-michalblk@google.com/
authors:
- Michal Blaszczyk
maintainers_involved:
- Juri Lelli
current_version: v1
patch_series:
- version: v1
  msgid: <20261209111510.346562-1-michalblk@google.com>
  date: '2026-12-09'
  summary: dl_server (de)queue 时显式调用 sched_update_tick_dependency()，仍不计入 nr_running；修
    nohz_full tick 无法停止回归
  review_outcome: 12-14 Juri Lelli 认可方向，指出 Sashiko 报的 CPU offline (!rq->online) 边界需在
    v2 跳过更新，要求 v2
upstream_commit: null
fixes_commit: 52d15521eb75
merged_branch: null
merge_assessment:
  likelihood: high
  blocking_issues:
  - v2 需对 !rq->online 的 dl_server 跳过 tick dependency 更新（或由 tick_nohz_dep_set_cpu 侧防护）
  - 需确认 Frederic Weisbecker 对 tick_nohz_dep_set_cpu 是否改动的偏好
  next_action: 作者发 v2 加入 offline 边界处理，Juri 收取
contribution_opportunities:
- kind: testing
  description: 在 CPU hotplug 循环+nohz_full+sched_ext(fair server) 下验证 v2，确认 offline
    不产生 tick kick/WARN
- kind: review
  description: 审 v2 的 !rq->online 判断位置及其与 sched_can_stop_tick() 在 offline/online 过渡期的交互
- kind: discussion
  description: 请 Frederic 对 patch 内 rq->online 判断 vs tick_nohz_dep_set_cpu 侧防护表态，帮助定
    v2
- kind: testing
  description: 复测 dl-server nohz full aware 独立提案与本补丁的边界不冲突
generated_at: '2026-12-14T23:59:00+08:00'
source_email_count: 1
related_articles:
- sched-20261209-007
tags:
- deadline
- dl_server
- nohz
title: 'sched/deadline: Update the tick dependency when a dl_server is (de)queued'
layout: article
---

## TL;DR

本文为增量更新，完整脉络见下。

- <a class="article-ref" href="/lkm/2026/12/09/sched-20261209-007-sched-deadline-update-the-tick-dependency-when-a-dl-server-i.html">sched-20261209-007</a>：Michal Blaszczyk 发单补丁修复 dl_server 排入/移出 runqueue 时不更新 tick dependency 的回归：commit 52d15521eb75 为修 CPU hotplug stall 让 dl_server 不再计入 `rq->nr_running`（`inc_dl_tasks()`/`dec_dl_tasks()` 对 server 跳过 `add_nr_running()`/`sub_nr_running()`），但这两个 helper 同时负责更新 tick dependency，于是 server (de)queue 后无人重算它；若在 server 排队期间置上了 `TICK_DEP_BIT_SCHED`，server 出队后该位可能长期残留，nohz_full CPU 上的单任务本可 tickless 却持续以 HZ 频率收 tick。修复在 `inc_dl_tasks()`/`dec_dl_tasks()` 对 server 分支显式调用 `sched_update_tick_dependency()`，同时保持 server 不计入 `rq->nr_running`。附 4-vCPU QEMU + scx_simple 复现：本地 timer 中断 333–1009/s → 0–1/s。带 `Fixes: 52d15521eb75`；v1 刚发出，暂无 review。
- sched-20261214（今天）：**Juri Lelli（sched/deadline 维护者）认可方向并给出 v2 要求**——「Makes sense, thanks.」；但他指出 Sashiko 报了一个 CPU offline 边界（他判断「real, if narrow」），建议 v2 对 `!rq->online` 的 server 跳过 tick dependency 更新（或者 Frederic 更愿意在 `tick_nohz_dep_set_cpu()` 不对 offline CPU 发 kick），并明确要求「Please drop this in v2.」本日无作者 v2。

## 背景与问题

commit `52d15521eb75 ("sched/deadline: Don't count nr_running for dl_server proxy tasks")` 为解决 CPU hotplug stall，不再把 dl_server 计入 `rq->nr_running`：`inc_dl_tasks()` 与 `dec_dl_tasks()` 对 `dl_server(dl_se)` 跳过 `add_nr_running()` 与 `sub_nr_running()`。而这两个 helper 也负责更新 tick dependency，因此自该提交起，server 被 queued/dequeued 时没有任何地方重新评估 tick dependency——尽管已排队的 server 仍计入 `rq->dl.dl_nr_running`，而 `sched_can_stop_tick()` 会优先检查这个计数。

后果：若 tick dependency 在某个 server 仍处于排队状态时被评估（例如有任务 enqueue/dequeue 时），`TICK_DEP_BIT_SCHED` 被置位；server 出队后该位保持置位，直到别的事件更新 dependency。在只跑一个可 tickless 任务的 nohz_full CPU 上，可能很久都没有事件去清除它，于是 tick 持续以 HZ 频率运行。作者给出的典型 sched_ext 触发路径：nohz_full CPU 上一个 `SCX_SLICE_INF` 任务本来 tickless，直到一个 per-CPU kworker 在该 CPU 运行；kworker 启动 fair server（dl_server）；当 server 的 zero-laxity timer 在 CPU 忙于 EXT 任务时触发，server 被 queued，随后 kworker 的下一次唤醒设置了 tick dependency；server 被 dequeued 后 tick 仍继续。复现环境：4-vCPU QEMU guest，`nohz_full=1-3`、`HZ=1000`，单个 CPU-bound `SCX_SLICE_INF` 任务 pin 到 CPU 2（scx_simple），执行 `echo 1 > /proc/sys/vm/stat_refresh`（会在每个 CPU 上排队工作）后测本地 timer 中断；即便不做该 echo，kworker 周期性运行也会触发。单个 CPU-bound CFS 任务在此测试中不受影响。

今天 Juri 补充的边界：CPU offline 时 `!rq->online` 的 dl_server 若被 (de)queue 而调用 `sched_update_tick_dependency()`，会对已离线 CPU 更新/通知 tick dependency（可能触发 `tick_nohz_dep_set_cpu()` 对 offline CPU 的 kick），需要跳过或由 tick/nohz 侧处理。

## 技术方案

单补丁改 `kernel/sched/deadline.c`（+5 行）：

```c
 	dl_rq->dl_nr_running++;
 
+	/* Servers aren't in nr_running, but sched_can_stop_tick() sees them. */
 	if (!dl_server(dl_se))
 		add_nr_running(rq_of_dl_rq(dl_rq), 1);
+	else
+		sched_update_tick_dependency(rq_of_dl_rq(dl_rq));
```

`dec_dl_tasks()` 同样在 `else` 分支调用 `sched_update_tick_dependency(rq_of_dl_rq(dl_rq))`。即恢复 server 在 (de)queue 时对 tick dependency 的更新，但 server 仍不计入 `rq->nr_running`，所以此前修掉的 hotplug stall 不会回来；与 `nr_running` 改动之前一致，已排队的 server 在 nohz_full CPU 上仍保持 tick 运行，这与 `sched_can_stop_tick()` 对 `dl_nr_running` 的处理一致。

设计边界：作者在 Notes 中明确，是否「已排队的 dl_server 根本需要 tick」是另一个问题，参见 Juri Lelli 的 `sched/deadline: Make dl-server nohz full aware`（未合入）；本补丁只恢复 tick dependency 更新，与那个问题独立。补丁带 `Fixes: 52d15521eb75 ("sched/deadline: Don't count nr_running for dl_server proxy tasks")`。

**今天 Juri 要求的 v2 改动**：对 `!rq->online` 的 dl_server 跳过 tick dependency 更新（即上述 else 分支需判断 `rq->online`），或按 Sashiko 建议在 CPU offline 的边界采用更保守做法；Juri 提到 Frederic（Weisbecker，tick/nohz 维护者）可能更倾向于不在 `tick_nohz_dep_set_cpu()` 对 offline CPU 发 kick，需要 v2 体现其中一种方案。

## 版本演进与当前进展

*current_version: v1（2026-12-09，`<20261209111510.346562-1-michalblk@google.com>`）*。

- v1（2026-12-09）：Michal Blaszczyk 发出单补丁，附 4-vCPU QEMU + scx_simple 复现数据；12-09 至 12-13 无 review。
- **2026-12-14（今天）**：Juri Lelli 回复认可方向，指出 Sashiko 报告的 CPU offline 边界（`!rq->online`）需在 v2 中跳过更新（或由 `tick_nohz_dep_set_cpu()` 侧处理），要求 v2；无 v2 发出。

## Maintainer 意见与讨论焦点

- **Juri Lelli（sched/deadline 维护者）**：今天表态「Makes sense, thanks.」——认可恢复 server (de)queue 时更新 tick dependency 的修复方向；同时指出 Sashiko 标记的 CPU offline 角落（`!rq->online` 的 server），认为「real, if narrow」，建议 v2 对 `!rq->online` 的 server 跳过更新，「or Frederic might prefer not kicking on an offline CPU in tick_nohz_dep_set_cpu()」；明确要求「Please drop this in v2.」。他给出的 Sashiko 报告链接为 `https://sashiko.dev/#/patchset/20261209111510.346562-1-michalblk%40google.com`。
- **Sashiko-bot（AI review，非维护者）**：通过 Juri 转述的报告指出 CPU offline 边界（`!rq->online` server 的 tick dependency 更新），Juri 认为真实但范围窄。
- **Michal Blaszczyk（作者）**：本日缓存无回复，尚未发 v2。
- **Frederic Weisbecker（tick/nohz 维护者）**：本日无表态；Juri 提到其可能倾向在 `tick_nohz_dep_set_cpu()` 不对 offline CPU 发 kick。
- 无 NAK；唯一未决是 offline 边界的落点（v2 patch 内 `!rq->online` 判断 vs tick_nohz 侧防护），以及是否顺带处理 Juri 提到的 `dl-server nohz full aware` 独立问题（作者已说明不在本补丁范围）。

## 合入评估

*likelihood=high*。问题明确、修复直接（恢复 server (de)queue 的 tick dependency 更新、保留不计入 `nr_running`），带 `Fixes:`；sched/deadline 维护者 Juri Lelli 已明确认可（「Makes sense, thanks.」）并仅要求 v2 处理一个范围窄的 offline 边界；作者已在 Notes 中说明与 `dl-server nohz full aware` 问题独立。只要 v2 补上 `!rq->online` 跳过（或与 Frederic 达成 tick_nohz 侧修的共识）并按 Juri 要求 drop 该改动，合入障碍很小。*blocking_issues*：① v2 需对 `!rq->online` server 跳过 tick dependency 更新（或 tick_nohz 侧防护）；② 需确认 Frederic 对 `tick_nohz_dep_set_cpu()` 是否改动的意见。*next_action*：作者发 v2（加 `rq->online` 判断或与 Frederic 协调），Juri 收取。

## 效果评估

本日无新增数据。v1 的作者复现数据（承接 <a class="article-ref" href="/lkm/2026/12/09/sched-20261209-007-sched-deadline-update-the-tick-dependency-when-a-dl-server-i.html">sched-20261209-007</a>）：4-vCPU QEMU guest、`nohz_full=1-3`、`HZ=1000`、`SCX_SLICE_INF` 任务 pin CPU 2 + scx_simple，执行 `echo 1 > /proc/sys/vm/stat_refresh` 后测本地 timer 中断，修复前 333–1009/s，修复后 0–1/s；未做 echo 时 kworker 周期性运行也可触发；单 CPU-bound CFS 任务不受影响。今日 Juri 的反馈为代码审查，无新数字。

## 我可以参与的点

- **testing**：在 CPU hotplug 循环（offline/online）与 nohz_full + sched_ext（scx_simple/fair server）组合下验证 v1 与 v2 候选补丁，确认 offline 时不再产生 tick kick/WARN，且 `!rq->online` 跳过不影响 online 后的 tickless 收敛。
- **review**：检查 v2 对 `!rq->online` 判断应放在 `inc_dl_tasks()`/`dec_dl_tasks()` 还是 `sched_update_tick_dependency()` 内部，以及它与 `sched_can_stop_tick()` 在 offline/online 过渡期的交互。
- **discussion**：在列表回应 Juri 提到的两种方案（patch 内 `!rq->online` 判断 vs `tick_nohz_dep_set_cpu()` 不对 offline CPU kick），请 Frederic 给出偏好，帮助作者定 v2。
- **testing**：复测 Juri 的 `sched/deadline: Make dl-server nohz full aware` 与本案的边界，确认两者不冲突（已排队的 dl_server 是否需要 tick 属另一问题）。

## 参考链接

- Juri Lelli 的 review 与 v2 要求（今天）: https://lore.kernel.org/all/ax_BYnynvIbfBY8f@jlelli-thinkpadt14gen4.remote.csb/
- v1 patch（被回复）: https://lore.kernel.org/all/20261209111510.346562-1-michalblk@google.com/
- Sashiko 报告（正文引用，非 lore）: https://sashiko.dev/#/patchset/20261209111510.346562-1-michalblk%40google.com
- tip-bot commit / stable backport: 未获取到
