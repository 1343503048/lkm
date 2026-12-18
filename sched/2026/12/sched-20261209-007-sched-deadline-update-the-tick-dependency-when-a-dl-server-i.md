# sched/deadline: Update the tick dependency when a dl_server is (de)queued

## TL;DR

Michal Blaszczyk 发单补丁修复 dl_server 排入/移出 runqueue 时不更新 tick dependency 的回归：commit 52d15521eb75 为修 CPU hotplug stall 让 dl_server 不再计入 `rq->nr_running`（`inc_dl_tasks()`/`dec_dl_tasks()` 对 server 跳过 `add_nr_running()`/`sub_nr_running()`），但这两个 helper 同时负责更新 tick dependency，于是 server (de)queue 后无人重算它；若在 server 排队期间（任务 enqueue/dequeue 触发）置上了 `TICK_DEP_BIT_SCHED`，server 出队后该位可能长期残留，nohz_full CPU 上的单任务本可 tickless 却持续以 HZ 频率收 tick。修复在 `inc_dl_tasks()`/`dec_dl_tasks()` 对 server 分支显式调用 `sched_update_tick_dependency()`，同时保持 server 不计入 `rq->nr_running` 以不复发 hotplug stall。附 4-vCPU QEMU + scx_simple 复现：本地 timer 中断 333–1009/s → 0–1/s。带 `Fixes: 52d15521eb75`；v1 刚发出，暂无 review。

## 背景与问题

commit `52d15521eb75 ("sched/deadline: Don't count nr_running for dl_server proxy tasks")` 为解决 CPU hotplug stall，不再把 dl_server 计入 `rq->nr_running`：`inc_dl_tasks()` 与 `dec_dl_tasks()` 对 `dl_server(dl_se)` 跳过 `add_nr_running()` 与 `sub_nr_running()`。而这两个 helper 也负责更新 tick dependency，因此自该提交起，server 被 queued/dequeued 时没有任何地方重新评估 tick dependency——尽管已排队的 server 仍计入 `rq->dl.dl_nr_running`，而 `sched_can_stop_tick()` 会优先检查这个计数。

后果：若 tick dependency 在某个 server 仍处于排队状态时被评估（例如有任务 enqueue/dequeue 时），`TICK_DEP_BIT_SCHED` 被置位；server 出队后该位保持置位，直到别的事件更新 dependency。在只跑一个可 tickless 任务的 nohz_full CPU 上，可能很久都没有事件去清除它，于是 tick 持续以 HZ 频率运行。

作者给出的典型 sched_ext 触发路径：nohz_full CPU 上一个 `SCX_SLICE_INF` 任务本来 tickless，直到一个 per-CPU kworker 在该 CPU 运行；kworker 启动 fair server（dl_server）；当 server 的 zero-laxity timer 在 CPU 忙于 EXT 任务时触发，server 被 queued，随后 kworker 的下一次唤醒设置了 tick dependency；server 被 dequeued 后 tick 仍继续。复现环境：4-vCPU QEMU guest，`nohz_full=1-3`、`HZ=1000`，单个 CPU-bound `SCX_SLICE_INF` 任务 pin 到 CPU 2（scx_simple），执行 `echo 1 > /proc/sys/vm/stat_refresh`（会在每个 CPU 上排队工作）后测本地 timer 中断；即便不做该 echo，kworker 周期性运行也会触发。单个 CPU-bound CFS 任务在此测试中不受影响。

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

## 版本演进与当前进展

*current_version: v1（2026-12-09，`<20261209111510.346562-1-michalblk@google.com>`，单补丁）*。

- 2026-12-09（今天）：v1 发出，含问题链路、sched_ext 复现步骤与 QEMU 数据以及 2 处 hunk 的补丁；本日缓存暂无 review 或维护者回复。

## Maintainer 意见与讨论焦点

本日缓存暂无任何 review 或维护者意见。作者在 Notes 中主动划出的讨论点：是否应让 queued dl_server 在 nohz_full CPU 上根本不需要 tick（与 Juri Lelli 的「sched/deadline: Make dl-server nohz full aware」未合入系列相关），本补丁只做回归修复、不处理该设计问题；另一潜在关注点是 `sched_update_tick_dependency()` 在 `inc_dl_tasks()`/`dec_dl_tasks()` 中被调用的位置/持锁上下文（当前改动紧随 `add_nr_running()`/`sub_nr_running()` 的对称位置），需 deadline 维护者确认。

## 合入评估

*likelihood=medium*。这是一个明确的回归修复：`Fixes` 指向 52d15521eb75，改动仅 5 行、对称地恢复 server 分支的 tick dependency 更新而不改 `nr_running` 语义，复现与效果数据具体（QEMU 本地 timer 中断 333–1009/s → 0–1/s）。*blocking_issues*：v1 尚无 review；需 deadline 维护者确认与 Juri 的 dl-server nohz_full 方向如何衔接。*next_action*：等待 sched/deadline 维护者（Juri Lelli 等）评审；作者可补 nohz_full 下 CFS/RT/DL 混合与纯 CFS 任务回归数据。

## 效果评估

作者给出数据（4-vCPU QEMU guest、`nohz_full=1-3`、`HZ=1000`，单 CPU-bound `SCX_SLICE_INF` 任务 pin CPU 2，scx_simple）：

| 版本 | 本地 timer interrupts/s |
|------|------------------------|
| 未打补丁（含 stat_refresh 后） | 333–1009/s，run-to-run 波动 |
| 打补丁 | 0–1/s |

注：即便不做 `stat_refresh`，kworker 周期性运行也会触发；单个 CPU-bound CFS 任务在该测试中不受影响。未给出其它架构/负载数据。

## 我可以参与的点

- **testing**：在 nohz_full + HZ 不同配置、纯 CFS/RT/DL 以及 sched_ext switch-all/partial 负载下复测本地 timer interrupt 频率与 `TICK_DEP_BIT_SCHED` 状态，确认补丁只清除残留且不引入 CPU hotplug stall 回归。
- **review**：核对 `inc_dl_tasks()`/`dec_dl_tasks()` 中 `sched_update_tick_dependency()` 的调用上下文与对称性，以及它与 `sched_can_stop_tick()` 对 `dl_nr_running` 判断的一致性。
- **discussion**：就「queued dl_server 是否在 nohz_full 上真正需要 tick」衔接 Juri Lelli 的 dl-server nohz_full 系列，帮助界定本回归修复与后续优化的边界。

## 参考链接

- v1 补丁: https://lore.kernel.org/all/20261209111510.346562-1-michalblk@google.com/
- lore thread: https://lore.kernel.org/all/20261209111510.346562-1-michalblk@google.com/
- tip-bot commit: 未获取到
- stable backport: 未获取到

---
id: sched-20261209-007
date: '2026-12-09'
subject: "sched/deadline: Update the tick dependency when a dl_server is (de)queued"
subsystem: sched
type: fix
status: under_review
severity: medium
thread_root_msgid: "<20261209111510.346562-1-michalblk@google.com>"
lore_url: "https://lore.kernel.org/all/20261209111510.346562-1-michalblk@google.com/"
authors: [Michal Blaszczyk]
maintainers_involved: []
current_version: v1
patch_series:
  - version: v1
    msgid: "<20261209111510.346562-1-michalblk@google.com>"
    date: '2026-12-09'
    summary: "在 inc_dl_tasks()/dec_dl_tasks() 对 dl_server 分支显式调用 sched_update_tick_dependency()，保持 server 不计入 rq->nr_running"
    review_outcome: "v1 刚发出，暂无 review 意见"
upstream_commit: null
fixes_commit: "52d15521eb75"
merged_branch: null
merge_assessment:
  likelihood: medium
  blocking_issues:
    - "v1 刚发出，尚无 sched/deadline 维护者 review"
    - "与 Juri Lelli 的 dl-server nohz_full 未合入方向如何衔接待确认"
  next_action: "等待 sched/deadline 维护者评审，必要时补充 nohz_full 混合负载与 hotplug 回归测试"
contribution_opportunities:
  - kind: testing
    description: "在 nohz_full/HZ 不同组合、纯 CFS/RT/DL 与 sched_ext 负载下复测本地 timer 中断与 TICK_DEP_BIT_SCHED，并验证 hotplug stall 未回归"
  - kind: review
    description: "核对 inc/dec_dl_tasks 中 sched_update_tick_dependency() 调用上下文及与 sched_can_stop_tick() dl_nr_running 判断的一致性"
  - kind: discussion
    description: "就 queued dl_server 是否在 nohz_full 真正需要 tick 衔接 Juri Lelli 的 dl-server nohz_full 系列"
generated_at: "2026-12-09T23:59:00+08:00"
source_email_count: 1
related_articles: []
tags: [deadline, dl_server, nohz]
---
