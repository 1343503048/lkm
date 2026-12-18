---
id: sched-20261216-003
date: '2026-12-16'
subject: 'sched/deadline: Update the tick dependency when a dl_server is (de)queued'
subsystem: sched
type: fix
status: under_review
severity: medium
thread_root_msgid: <20261215153044.1181809-1-michalblk@google.com>
lore_url: https://lore.kernel.org/all/20261215153044.1181809-1-michalblk@google.com/
authors:
- Michal Blaszczyk
maintainers_involved:
- Juri Lelli
- Frederic Weisbecker
current_version: v2
patch_series:
- version: v1
  msgid: <20261209111510.346562-1-michalblk@google.com>
  date: '2026-12-09'
  summary: 在 inc_dl_tasks()/dec_dl_tasks() 对 dl_server 分支显式调用 sched_update_tick_dependency()，保持
    server 不计入 rq->nr_running
  review_outcome: v1 刚发出，暂无 review 意见
- version: v2
  msgid: <20261215153044.1181809-1-michalblk@google.com>
  date: '2026-12-15'
  summary: 增加 rq->online 检查；保持 inc/dec_dl_tasks 对 dl_server 调用 sched_update_tick_dependency()
    的局部修复语义
  review_outcome: Juri Lelli 给 Reviewed-by（local fix 可先行，tick 侧加固另做）；Frederic Weisbecker
    认可 rq->online 检查，建议可选加 offline CPU warning
upstream_commit: null
fixes_commit: 52d15521eb75
merged_branch: null
merge_assessment:
  likelihood: high
  blocking_issues:
  - 是否加入给 offline CPU 设 dependency 时的 warning 待定（非阻塞）
  next_action: 作者整合 Reviewed-by（可选加 warning），交由 sched/deadline 维护者收取
contribution_opportunities:
- kind: testing
  description: nohz_full/HZ 不同组合与 CFS/RT/DL/sched_ext 混合负载下复测本地 timer 中断与 hotplug
    回归
- kind: review
  description: 核对 inc/dec_dl_tasks 中 rq->online 检查与 sched_update_tick_dependency()
    顺序
- kind: discussion
  description: 衔接 tick 侧加固与 queued dl_server 是否真需要 tick 的设计讨论
generated_at: '2026-12-16T23:59:00+08:00'
source_email_count: 2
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
Michal Blaszczyk 发单补丁修复 dl_server 排入/移出 runqueue 时不更新 tick dependency 的回归：commit 52d15521eb75 为修 CPU hotplug stall 让 dl_server 不再计入 `rq->nr_running`（`inc_dl_tasks()`/`dec_dl_tasks()` 对 server 跳过 `add_nr_running()`/`sub_nr_running()`），但这两个 helper 同时负责更新 tick dependency，于是 server (de)queue 后无人重算它；若在 server 排队期间（任务 enqueue/dequeue 触发）置上了 `TICK_DEP_BIT_SCHED`，server 出队后该位可能长期残留，nohz_full CPU 上的单任务本可 tickless 却持续以 HZ 频率收 tick。修复在 `inc_dl_tasks()`/`dec_dl_tasks()` 对 server 分支显式调用 `sched_update_tick_dependency()`，同时保持 server 不计入 `rq->nr_running` 以不复发 hotplug stall。附 4-vCPU QEMU + scx_simple 复现：本地 timer 中断 333–1009/s → 0–1/s。带 `Fixes: 52d15521eb75`；v1 刚发出，暂无 review。
- <a class="article-ref" href="/lkm/2026/12/16/sched-20261216-003-sched-deadline-update-the-tick-dependency-when-a-dl-server-i.html">sched-20261216-003</a>（今天）：Juri Lelli 对 v2 给出 Reviewed-by，认为把修复限制在 local 即可，tick 侧加固可另做；Frederic Weisbecker 确认检查 rq->online 看起来正确——给 offline CPU 设置 scheduler dependency 本身没有意义，并同意可以加 warning（可选）。

## 背景与问题
commit `52d15521eb75 ("sched/deadline: Don't count nr_running for dl_server proxy tasks")` 为解决 CPU hotplug stall，不再把 dl_server 计入 `rq->nr_running`：`inc_dl_tasks()` 与 `dec_dl_tasks()` 对 `dl_server(dl_se)` 跳过 `add_nr_running()` 与 `sub_nr_running()`。而这两个 helper 也负责更新 tick dependency，因此自该提交起，server 被 queued/dequeued 时没有任何地方重新评估 tick dependency——尽管已排队的 server 仍计入 `rq->dl.dl_nr_running`，而 `sched_can_stop_tick()` 会优先检查这个计数。

后果：若 tick dependency 在某个 server 仍处于排队状态时被评估（例如有任务 enqueue/dequeue 时），`TICK_DEP_BIT_SCHED` 被置位；server 出队后该位保持置位，直到别的事件更新 dependency。在只跑一个可 tickless 任务的 nohz_full CPU 上，可能很久都没有事件去清除它，于是 tick 持续以 HZ 频率运行。

作者给出的典型 sched_ext 触发路径：nohz_full CPU 上一个 `SCX_SLICE_INF` 任务本来 tickless，直到一个 per-CPU kworker 在该 CPU 运行；kworker 启动 fair server（dl_server）；当 server 的 zero-laxity timer 在 CPU 忙于 EXT 任务时触发，server 被 queued，随后 kworker 的下一次唤醒设置了 tick dependency；server 被 dequeued 后 tick 仍继续。复现环境：4-vCPU QEMU guest，`nohz_full=1-3`、`HZ=1000`，单个 CPU-bound `SCX_SLICE_INF` 任务 pin 到 CPU 2（scx_simple），执行 `echo 1 > /proc/sys/vm/stat_refresh`（会在每个 CPU 上排队工作）后测本地 timer 中断；即便不做该 echo，kworker 周期性运行也会触发。单个 CPU-bound CFS 任务在此测试中不受影响。

### 2026-12-16 更新
v2（2026-12-15 发出）在 v1 基础上增加 rq->online 检查，避免在 offline CPU 上更新 scheduler tick dependency；两位维护者今日均表态支持，讨论基本收口。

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

### 2026-12-16 更新
v2 技术路径与 v1 一致：inc_dl_tasks()/dec_dl_tasks() 对 dl_server 分支显式调用 sched_update_tick_dependency()，同时 server 仍不计入 rq->nr_running。新增检查 rq->online（Frederic 确认 "Checking rq->online looks good"）；对于「给 offline CPU 设 dependency」这一不该发生的情况，可加 warning 但非必需。

## 版本演进与当前进展
*current_version: v2（2026-12-15，<20261215153044.1181809-1-michalblk@google.com>）*。

- v1（2026-12-09，<20261209111510.346562-1-michalblk@google.com>）：初版只补 server 分支的 sched_update_tick_dependency()，无 review。
- v2（2026-12-15）：按反馈加入 rq->online 检查；本日 Juri Lelli 给 Reviewed-by，Frederic Weisbecker 认可 rq->online 检查并建议可选 warning。

## Maintainer 意见与讨论焦点
- **Juri Lelli**：`Reviewed-by: Juri Lelli`；评论 "Local is fine with me for the fix; hardening the tick side can come separately if Frederic wants it."（认可局部修复，tick 侧加固可独立后做）。
- **Frederic Weisbecker**："Checking rq->online looks good." 认为给 offline CPU 设 scheduler dependency 无意义（offline CPU 按定义没有排队任务），但可以加 warning 捕获异常。
- 无 NAK；除可选 warning 外无明显分歧。

## 合入评估
*likelihood=high*。明确回归修复（Fixes 52d15521eb75），仅 5 行量级改动，v2 已加入 rq->online 检查，并获 Juri Lelli Reviewed-by 与 Frederic Weisbecker 认可。*blocking_issues*：是否加入 offline CPU warning 尚未决定（非阻塞）；最终收取待 sched/deadline 维护者/Ingo 动作。*next_action*：作者整合 Reviewed-by（可选加 warning）后交由 sched/deadline 维护者收取。

## 效果评估
本日无新 benchmark 数据；v1 给出的复现结果（4-vCPU QEMU、nohz_full=1-3、HZ=1000、scx_simple，本地 timer 中断 333–1009/s → 0–1/s）仍为本系列主要量化证据。

## 我可以参与的点
- **testing**：在 nohz_full 与不同 HZ、纯 CFS/RT/DL/sched_ext 混合负载下复测 TICK_DEP_BIT_SCHED 与本地 timer 中断，确认 hotplug stall 未回归。
- **review**：核对 inc_dl_tasks()/dec_dl_tasks() 中 rq->online 检查与 sched_update_tick_dependency() 调用顺序，以及 offline 情况是否应 WARN。
- **discussion**：若 Frederic 希望做 tick 侧加固，可跟进讨论 queued dl_server 在 nohz_full 是否真的需要 tick。

## 参考链接
- v2 补丁: https://lore.kernel.org/all/20261215153044.1181809-1-michalblk@google.com/
- Juri Lelli Reviewed-by: https://lore.kernel.org/all/ayFw4o0fSD4_ZzGW@jlelli-thinkpadt14gen4.remote.csb/
- Frederic Weisbecker 回复: https://lore.kernel.org/all/ayKYXigrL58GtAGT@localhost.localdomain/
- v1 thread root: https://lore.kernel.org/all/20261209111510.346562-1-michalblk@google.com/
