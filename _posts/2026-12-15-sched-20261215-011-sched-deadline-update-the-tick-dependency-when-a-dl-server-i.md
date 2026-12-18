---
id: sched-20261215-011
date: '2026-12-15'
subject: 'sched/deadline: Update the tick dependency when a dl_server is (de)queued'
subsystem: sched
type: fix
status: under_review
severity: medium
thread_root_msgid: <20261215153044.1181809-1-michalblk@google.com>
lore_url: https://lore.kernel.org/all/20261215153044.1181809-1-michalblk@google.com/
authors:
- Michal Blaszczyk
maintainers_involved: []
current_version: v2
patch_series:
- version: v1
  msgid: <20261209111510.346562-1-michalblk@google.com>
  date: '2026-12-09'
  summary: 在 inc_dl_tasks()/dec_dl_tasks() 对 dl_server 分支显式调用 sched_update_tick_dependency()，保持
    server 不计入 rq->nr_running
  review_outcome: v1 刚发出，暂无 review 意见；随后 Sashiko/Juri 指出 offline rq 上 kick irq_work
    残留问题
- version: v2
  msgid: <20261215153044.1181809-1-michalblk@google.com>
  date: '2026-12-15'
  summary: 对 offline rq 跳过 tick dependency 更新（rq->online 检查），避免 sched_cpu_dying 后
    pending kick irq_work 导致 online 后 nohz_full kicks 丢失；去 Change-Id；rebase tip/sched/core；Notes
    讨论改 tick_nohz_dep_set_cpu 的替代方案
  review_outcome: v2 刚发出，本日缓存无人类回复；作者按 Sashiko/Juri 意见加 rq->online 检查
upstream_commit: null
fixes_commit: 52d15521eb75
merged_branch: null
merge_assessment:
  likelihood: medium
  blocking_issues:
  - 缺 sched/deadline 维护者 review
  - rq->online 检查与 hotplug 路径的同步/先后（sched_cpu_deactivate 与 sched_cpu_dying）需确认
  - 局部 rq->online 检查 vs tick_nohz_dep_set_cpu 通用检查未定
  - queued dl_server 是否在 nohz_full 真正需要 tick（Juri 未合入系列）未决
  - 测试仅 4-vCPU QEMU/scx_simple，缺更多 nohz_full/HZ/负载与 hotplug 回归
  next_action: 等待 sched/deadline 维护者评审，确认 rq->online 方案或迁到 tick_nohz_dep_set_cpu；补充
    nohz_full 混合负载与 hotplug 回归测试（offline->online 后 kick 不丢）
contribution_opportunities:
- kind: testing
  description: nohz_full 不同 HZ/纯 CFS/RT/DL/sched_ext 下复测本地 timer 中断与 TICK_DEP_BIT_SCHED，补
    hotplug offline->online 后 kick 送达回归
- kind: testing
  description: 构造 fair+ext server 同时在排队的 dying 场景验证 rq->online 分支阻止 offline CPU 依赖置位与
    kick 排队
- kind: review
  description: 核对 sched_update_tick_dependency 调用上下文与 rq->online 同步、sched_can_stop_tick
    对 dl_nr_running 处理一致性
- kind: discussion
  description: 就局部 rq->online vs tick_nohz_dep_set_cpu 通用检查提供意见，讨论与 Juri nohz_full
    系列取舍
generated_at: '2026-12-15T23:59:00+08:00'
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

- <a class="article-ref" href="/lkm/2026/12/09/sched-20261209-007-sched-deadline-update-the-tick-dependency-when-a-dl-server-i.html">sched-20261209-007</a>：Michal Blaszczyk 发单补丁修复 dl_server 排入/移出 runqueue 时不更新 tick dependency 的回归：commit 52d15521eb75 为修 CPU hotplug stall 让 dl_server 不再计入 `rq->nr_running`（`inc_dl_tasks()`/`dec_dl_tasks()` 对 server 跳过 `add_nr_running()`/`sub_nr_running()`），但这两个 helper 同时负责更新 tick dependency，于是 server (de)queue 后无人重算它；若在 server 排队期间（任务 enqueue/dequeue 触发）置上了 `TICK_DEP_BIT_SCHED`，server 出队后该位可能长期残留，nohz_full CPU 上的单任务本可 tickless 却持续以 HZ 频率收 tick。修复在 `inc_dl_tasks()`/`dec_dl_tasks()` 对 server 分支显式调用 `sched_update_tick_dependency()`，同时保持 server 不计入 `rq->nr_running` 以不复发 hotplug stall。附 4-vCPU QEMU + scx_simple 复现：本地 timer 中断 333–1009/s → 0–1/s。带 `Fixes: 52d15521eb75`；v1 刚发出，暂无 review。
- sched-20261215（今天）：**v2 发出**（`<20261215153044.1181809-1-michalblk@google.com>`），相对 v1 的改动：① **对 offline rq 跳过 tick dependency 更新**（`rq->online` 检查）——原因由 Sashiko/Juri 指出：`sched_cpu_dying()` 在 `CPUHP_AP_SMPCFD_DYING` 已 flush 该 CPU 的 irq_work、`CPUHP_AP_TICK_DYING` 已清 tick dependency mask 之后才停止 fair/ext server；若两个 server 都排队，停第一个时看到另一个仍在 `dl_nr_running` 中，会置 dependency 并排队本地 nohz_full kick irq_work，而该工作已不会运行，CPU 重新上线后其 nohz_full kicks 会丢失直到其它 irq_work 运行；此时 `rq->online` 已在 `sched_cpu_deactivate()` 清除，且 offline CPU 的 tick dependency 无关紧要。② 去掉 Change-Id；③ rebase 到 `tip/sched/core`。作者在 Notes 中给出替代方案：让 `tick_nohz_dep_set_cpu()` 本身不对 offline CPU kick（`sched_cpu_dying()` 时 `cpu_online()` 已为 false），可覆盖所有调用者；他保留本地改动因只知 dl_server 路径会走到。并重申「已排队的 dl_server 是否根本需要 tick」是 Juri Lelli 未合入系列 `sched/deadline: Make dl-server nohz full aware` 的问题、本补丁独立。本日缓存无人类维护者回复。

## 背景与问题

（承接 <a class="article-ref" href="/lkm/2026/12/09/sched-20261209-007-sched-deadline-update-the-tick-dependency-when-a-dl-server-i.html">sched-20261209-007</a>）commit `52d15521eb75 ("sched/deadline: Don't count nr_running for dl_server proxy tasks")` 为解决 CPU hotplug stall，不再把 dl_server 计入 `rq->nr_running`：`inc_dl_tasks()` 与 `dec_dl_tasks()` 对 `dl_server(dl_se)` 跳过 `add_nr_running()` 与 `sub_nr_running()`。而这两个 helper 也负责更新 tick dependency，因此自该提交起，server 被 queued/dequeued 时没有任何地方重新评估 tick dependency——尽管已排队的 server 仍计入 `rq->dl.dl_nr_running`，而 `sched_can_stop_tick()` 会优先检查这个计数。

后果：若 tick dependency 在某个 server 仍处于排队状态时被评估（例如有任务 enqueue/dequeue 时），`TICK_DEP_BIT_SCHED` 被置位；server 出队后该位保持置位，直到别的事件更新 dependency。在只跑一个可 tickless 任务的 nohz_full CPU 上，可能很久都没有事件去清除它，于是 tick 持续以 HZ 频率运行。

作者给出的典型 sched_ext 触发路径：nohz_full CPU 上一个 `SCX_SLICE_INF` 任务本来 tickless，直到一个 per-CPU kworker 在该 CPU 运行；kworker 启动 fair server（dl_server）；当 server 的 zero-laxity timer 在 CPU 忙于 EXT 任务时触发，server 被 queued，随后 kworker 的下一次唤醒设置了 tick dependency；server 被 dequeued 后 tick 仍继续。复现环境：4-vCPU QEMU guest，`nohz_full=1-3`、`HZ=1000`，单个 CPU-bound `SCX_SLICE_INF` 任务 pin 到 CPU 2（scx_simple），执行 `echo 1 > /proc/sys/vm/stat_refresh`（会在每个 CPU 上排队工作）后测本地 timer 中断；即便不做该 echo，kworker 周期性运行也会触发。单个 CPU-bound CFS 任务在此测试中不受影响。

今天（v2）新增的 offline rq 问题：在 CPU dying 路径上，`sched_cpu_dying()` 在 `CPUHP_AP_SMPCFD_DYING`（flush irq_work）与 `CPUHP_AP_TICK_DYING`（清 tick dependency mask）之后才停止 fair/ext server；如果 fair server 与 ext server 两个都还在排队，停止第一个 server 时因另一个仍在 `dl_nr_running` 中会调用 `sched_update_tick_dependency()` 并置 dependency，进而向该 offline CPU 排队本地 nohz_full kick irq_work；该 irq_work 之后不会运行而停在 pending，CPU 重新 online 后它的 nohz_full kicks 会丢失直到该 CPU 上有其它 irq_work 运行。`sched_cpu_deactivate()` 此时已清除 `rq->online`，且 offline CPU 的 tick dependency 本身无关紧要，故 v2 在更新前检查 `rq->online`。

## 技术方案

**v1（2026-12-09，`<20261209111510.346562-1-michalblk@google.com>`）**（<a class="article-ref" href="/lkm/2026/12/09/sched-20261209-007-sched-deadline-update-the-tick-dependency-when-a-dl-server-i.html">sched-20261209-007</a>）：在 `inc_dl_tasks()`/`dec_dl_tasks()` 的 `else`（server 分支）调用 `sched_update_tick_dependency(rq_of_dl_rq(dl_rq))`，同时 server 仍不计入 `rq->nr_running`；`Fixes: 52d15521eb75 ("sched/deadline: Don't count nr_running for dl_server proxy tasks")`。

**v2（2026-12-15，今天）** 改 `kernel/sched/deadline.c`（+9 行）：

```c
 	/*
 	 * Servers aren't in nr_running, but sched_can_stop_tick() sees them.
 	 * Leave an offline rq alone: sched_cpu_dying() stops the servers after
 	 * the tick and irq_work of the CPU were torn down.
 	 */
 	if (!dl_server(dl_se))
 		add_nr_running(rq_of_dl_rq(dl_rq), 1);
+	else if (rq_of_dl_rq(dl_rq)->online)
+		sched_update_tick_dependency(rq_of_dl_rq(dl_rq));
```

`dec_dl_tasks()` 同样改为：

```c
 	if (!dl_server(dl_se))
 		sub_nr_running(rq_of_dl_rq(dl_rq), 1);
+	else if (rq_of_dl_rq(dl_rq)->online)
+		sched_update_tick_dependency(rq_of_dl_rq(dl_rq));
```

- v2 Notes 列出的改动：Skip the tick dependency update for servers on an offline rq（Sashiko, Juri）；Drop the Change-Id；Rebase onto `tip/sched/core`。
- 作者给出的替代方案：把 `tick_nohz_dep_set_cpu()` 改为不对 offline CPU kick（`sched_cpu_dying()` 时 `cpu_online()` 已为 false），这样任何调用者都安全；他因只知 dl_server 路径会走到而暂时保持改动局部化，并表示若维护者偏好可移到通用路径。
- 设计边界（作者重申）：queued dl_server 是否需要 tick 是另一个问题（Juri Lelli 的 `sched/deadline: Make dl-server nohz full aware`，未合入）；本补丁只恢复 tick dependency 更新，与该问题独立。

## 版本演进与当前进展

*current_version: v2（2026-12-15，`<20261215153044.1181809-1-michalblk@google.com>`）*。

- v1（2026-12-09，`<20261209111510.346562-1-michalblk@google.com>`）：单补丁，恢复 server (de)queue 的 tick dependency 更新；带 `Fixes: 52d15521eb75`；v1 刚发出暂无 review（<a class="article-ref" href="/lkm/2026/12/09/sched-20261209-007-sched-deadline-update-the-tick-dependency-when-a-dl-server-i.html">sched-20261209-007</a>）。
- **v2（2026-12-15，今天）**：按 Sashiko/Juri 意见加 `rq->online` 检查避免 offline rq 上排队 kick irq_work、去掉 Change-Id、rebase `tip/sched/core`；Notes 说明替代方案与与 Juri nohz_full 系列的关系。本日缓存无人类维护者回复。

## Maintainer 意见与讨论焦点

- **本日缓存无人类维护者直接回复**；v2 的 Notes 将 offline rq 的问题归于「(Sashiko, Juri)」——即 Sashiko 自动复审与 Juri Lelli 此前指出 `sched_cpu_dying()` 的停 server 时序，作者据此在 v2 加了 `rq->online` 检查。
- **Juri Lelli（此前/间接）**：作者在 v1/v2 Notes 中提及 Juri 的关切（offline rq 上 kick irq_work 残留）与他的未合入系列 `sched/deadline: Make dl-server nohz full aware`（即「queued dl_server 是否根本需要 tick」是独立问题）；本日缓存无 Juri 本人的邮件。
- **争议与未解决点**：① 改在 `inc/dec_dl_tasks()` 加 `rq->online` 检查 vs 在 `tick_nohz_dep_set_cpu()` 通用检查（作者倾向局部，愿意迁移，待维护者选择）；② `rq->online` 在 server (de)queue 时对并发 hotplug 的可见性/同步（需确认 hotplug 锁与 `rq->online` 更新顺序）；③ queued dl_server 在 nohz_full 上是否真需要 tick（Juri 的独立系列未合入，若将来合入本补丁可能被替代）；④ 无 sched/deadline 维护者 review；⑤ 测试仍限于 4-vCPU QEMU + scx_simple 的 nohz_full 场景。

## 合入评估

*likelihood=medium*。补丁小、`Fixes:` 明确、作者响应了 Sashiko/Juri 关于 offline rq 的意见，且与既有 `nr_running` 修复兼容；但 v2 刚发出，尚无 sched/deadline 维护者 review；`rq->online` 局部检查与通用 `tick_nohz_dep_set_cpu()` 方案的取舍、与 Juri nohz_full 系列的方向衔接都待维护者表态。

*blocking_issues*：① 缺 sched/deadline 维护者 review；② `rq->online` 检查所在的锁/同步与 hotplug 路径（`sched_cpu_deactivate()` 清 online 与 `sched_cpu_dying()` 停 server 的先后）需代码级确认；③ 局部检查 vs `tick_nohz_dep_set_cpu()` 通用检查未定；④ queued dl_server 是否在 nohz_full 真正需要 tick（Juri 未合入系列）未决；⑤ 测试仅 4-vCPU QEMU/scx_simple，缺更多 nohz_full/HZ/负载组合。*next_action*：等待 sched/deadline 维护者评审，确认 `rq->online` 方案或迁移到 `tick_nohz_dep_set_cpu()`，必要时补充 nohz_full 混合负载与 hotplug 回归测试（含 offline→online 后 kick 不丢）。

## 效果评估

- v1 实测（沿用 <a class="article-ref" href="/lkm/2026/12/09/sched-20261209-007-sched-deadline-update-the-tick-dependency-when-a-dl-server-i.html">sched-20261209-007</a>）：4-vCPU QEMU guest + `nohz_full=1-3`、`HZ=1000`、单 CPU-bound `SCX_SLICE_INF` 任务 pin 到 CPU 2（scx_simple），`echo 1 > /proc/sys/vm/stat_refresh` 后测本地 timer 中断：**333–1009/s → 0–1/s**；单 CPU-bound CFS 任务不受影响。
- v2 邮件重述同一测试结果（「With this patch it takes 0-1/s. A single CPU-bound CFS task wasn't affected in this test」），未附新的 hotplug 回归数据（offline rq 路径是代码分析发现，未给出对应测量）。

## 我可以参与的点

- **testing**：在 nohz_full（HZ=100/250/1000）、纯 CFS/RT/DL 与 sched_ext（含 switch-all）负载下复测本地 timer 中断与 `TICK_DEP_BIT_SCHED`，重点补 v2 的 CPU hotplug 回归——offline→online 后该 CPU 的 nohz_full kick 是否仍能正常送达、无 pending irq_work 残留。
- **testing**：构造 fair server 与 ext server 同时在排队的 dying 场景（scx 负载 + hotplug 循环），验证 `rq->online` 分支确实阻止了 offline CPU 的依赖置位与 kick 排队。
- **review**：核对 `inc_dl_tasks()`/`dec_dl_tasks()` 中 `sched_update_tick_dependency()` 的调用上下文（是否持有 rq lock、是否可能休眠/触发 irq_work）、`rq->online` 在 server (de)queue 路径与 `sched_cpu_deactivate()` 的同步关系，以及 `sched_can_stop_tick()` 对 `dl_nr_running` 处理的等价性。
- **discussion**：就「局部 `rq->online` vs `tick_nohz_dep_set_cpu()` 通用 `cpu_online()` 检查」向维护者提供意见，并讨论本补丁与 Juri 的 nohz_full 系列（queued dl_server 是否需 tick）的取舍与先后顺序。

## 参考链接

- v2 patch: https://lore.kernel.org/all/20261215153044.1181809-1-michalblk@google.com/
- v1 patch（旧）: https://lore.kernel.org/all/20261209111510.346562-1-michalblk@google.com/
- tip-bot commit / stable backport: 未获取到
