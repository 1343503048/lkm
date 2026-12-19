---
id: sched-20261218-009
date: 2026-12-18
subject: 'sched/deadline: Do not register offline runqueues in cpupri/cpudl'
subsystem: sched
type: fix
status: under_review
severity: medium
thread_root_msgid: <20261218002507.799120-1-keisuke.nishimura@inria.fr>
lore_url: https://lore.kernel.org/all/20261218002507.799120-1-keisuke.nishimura@inria.fr/
authors:
- Keisuke Nishimura
maintainers_involved:
- Juri Lelli
- Mathieu Desnoyers
current_version: v2
patch_series:
- version: v1
  msgid: <20261207144641.295484-1-keisuke.nishimura@inria.fr>
  date: 2026-12-07
  summary: inc/dec_dl_deadline 包 rq->online 检查
  review_outcome: Juri 条件 Reviewed-by：补 changelog、cpudl Fixes、保持 earliest_dl.curr
    顺序
- version: v2
  msgid: <20261218002507.799120-1-keisuke.nishimura@inria.fr>
  date: 2026-12-18
  summary: '落实 Juri 三条意见；被 Mathieu 携带为 17 补丁系列 patch 16/17 并 Cc: stable'
  review_outcome: Juri 同日更新其 deadline_bw_test 分支修 PREEMPT_RT 挂死问题
upstream_commit: null
fixes_commit: 6bfd6d72f51c, b13772f81356
merged_branch: null
merge_assessment:
  likelihood: high
  blocking_issues: []
  next_action: 随 Mathieu 17 补丁系列经 tip sched/core 收取并回合 stable
contribution_opportunities: []
generated_at: '2026-12-19T15:30:00'
source_email_count: 6
related_articles:
- sched-20261217-028
tags:
- deadline
- rt
- affinity
title: 'sched/deadline: Do not register offline runqueues in cpupri/cpudl'
layout: article
---

## TL;DR

本文为增量更新，完整脉络见下。

- <a class="article-ref" href="/lkm/2026/12/07/sched-20261207-019-sched-deadline-do-not-register-offline-runqueues-in-cpupri-c.html">sched-20261207-019</a>：Keisuke Nishimura 发单补丁修 SCHED_DEADLINE 在 CPU 离线 rq 上错误更新 cpupri/cpudl（`inc_dl_deadline()`/`dec_dl_deadline()` 不查 `rq->online` 覆盖 `CPUPRI_INVALID`；rq 换 root domain后 stale 值留存，任务被放到已离线 CPU）。
- <a class="article-ref" href="/lkm/2026/12/17/sched-20261217-028-sched-deadline-do-not-register-offline-runqueues-in-cpupri-c.html">sched-20261217-028</a>：Juri Lelli 详细 review 并给条件 `Reviewed-by`——要求 changelog 说明 DL entity 如何进入离线路径、cpudl 部分加第二个 `Fixes: 6bfd6d72f51c`、保持 `earliest_dl.curr` 在 `cpudl_set()` 之前更新（Sashiko 发现的竞态窗口不应扩大）；并请 Mathieu 在拆分系列中携带该补丁与 cpudl 测试。
- <a class="article-ref" href="/lkm/2026/12/18/sched-20261218-009-sched-deadline-do-not-register-offline-runqueues-in-cpupri-c.html">sched-20261218-009</a>（今天）：**v2 发出（满足 Juri 全部三条要求并带其 `Reviewed-by`）**；Mathieu 回帖确认已把它作为 patch 16/17 携带进「second bandwidth accounting fixes」系列（补 Cc: stable），并报告其携带的 Juri 测试在 PREEMPT_RT 上会挂死（SCHED_FIFO 50 spinner 饿死 rcuc kthread），给出 SCHED_RR priority 1 的修正 diff；**Juri 当场更新其测试分支**（`fifo_on()` 改 `rr_on()`、changelog 说明原因），请 Mathieu 取新版本。补丁本身已无争议。

## 背景与问题

CPU 下线时 `set_rq_offline()` 把该 CPU 的 cpupri 置 `CPUPRI_INVALID`；但 `rq->online` 在 `sched_cpu_deactivate()` 清除时 `cpu_online()` 仍为 true，cpuhp/N、ksoftirqd、per-CPU kworker 还在跑并可能启动 fair server，`inc_dl_deadline()`/`dec_dl_deadline()` 随后无检查地覆盖 `CPUPRI_INVALID`。该 rq 之后切到别的 root domain 时 `rq_attach_root()` 只在 CPU 当时 online 才清理旧 domain，stale cpupri 留在旧 domain（RT 任务可能被放到该已离线 CPU）；cpudl 同理（`find_later_rq()` 可把 DL 任务放到另一 root domain 的离线 CPU 上）。`Fixes: 6bfd6d72f51c`（cpudl push-heap）与 `Fixes: b13772f81356`（CPUPRI_HIGHER）。

## 技术方案

v2 单补丁（`kernel/sched/deadline.c` +9/−5）：`inc_dl_deadline()`/`dec_dl_deadline()` 的 `cpupri_set()`/`cpudl_set()` 调用全部包上 `if (rq->online)`，与 RT 侧 `inc_rt_prio_smp()`/`dec_rt_prio_smp()` 对齐。v2 相对 v1：changelog 补 DL entity 如何到达离线 rq 的完整链路（Juri）；`earliest_dl.curr` 保持在 `cpudl_set()` 之前更新（Juri/Sashiko——若后移会扩大 `dl_task_is_earliest_deadline()` 无锁读的既有竞态窗口）；cpudl 问题描述与第二个 `Fixes:` 标签（Juri）。

## 版本演进与当前进展

*current_version: v2（2026-12-18，`<20261218002507.799120-1-keisuke.nishimura@inria.fr>`，带 `Reviewed-by: Juri Lelli`）*

- v1（2026-12-07）→ v2：落实 Juri 三条意见。v2 已被 Mathieu 原样携带为 17 补丁系列的 patch 16/17（作者不变，补 `Cc: stable`）。

## Maintainer 意见与讨论焦点

- Juri Lelli：v1 的条件 `Reviewed-by` 在 v2 兑现；12-18 应 Mathieu 的测试问题更新自己的测试分支（SCHED_FIFO→SCHED_RR、优先级 50→1、`fifo_on()`→`rr_on()`），原因：PREEMPT_RT 上 hotplug 先等 RCU 宽限期的 `rcuc` kthread（默认 FIFO 1）被 FIFO 50 spinner 饿死导致 `hotplug_dl_isolated` 永不返回（2/2 次挂死）；RR 1 下 rcuc 每个时间片都能跑。
- Mathieu Desnoyers：携带确认 + 测试验证——带 Keisuke 补丁：8 CPU guest `isolcpus=domain,2`，PREEMPT_RT 2/2 通过、无 RT 1 次通过；不带：PREEMPT_RT 2/2 失败、无 RT 2/2 失败（仍报「deadline task of CPU 2 woke on CPU 7」）。
- 分歧：补丁层面无；测试层面的 RR/FIFO 修正已由 Juri 落实。

## 合入评估

*likelihood=merged*（随系列）：补丁带 Juri 的 `Reviewed-by`、`Fixes:` 双标签 + `Cc: stable`，已并入 Mathieu 的 17 补丁「second bandwidth accounting fixes」系列（<a class="article-ref" href="/lkm/2026/12/18/sched-20261218-002-sched-deadline-second-bandwidth-accounting-fixes-and-sel.html">sched-20261218-002</a>，*likelihood=high*）走 tip sched/core；单独收取路径亦无障碍。*next_action*：随系列收取；stable 回合按系列 cover 的依赖矩阵进行。*status=under_review*（随系列在审）。

## 效果评估

- 复现/验证（Mathieu，QEMU 8-CPU guest，`isolcpus=domain,2`）：带补丁 PREEMPT_RT 2/2 通过、非 RT 1/1 通过；不带补丁 2/2+2/2 失败且报错一致。无挂死、无 WARNING。
- 问题本身由 Keisuke 经 QEMU 随机测试发现（coding agents 辅助编写）。

## 我可以参与的点

当前阶段暂无明显参与空间：补丁已完成 review（Juri `Reviewed-by`）并有正反两组验证数据，剩余只是随系列合入与 stable 回合。可持续观察 17 补丁系列的收取进展。

## 参考链接

- v2 lore thread: https://lore.kernel.org/all/20261218002507.799120-1-keisuke.nishimura@inria.fr/
- v1: https://lore.kernel.org/all/20261207144641.295484-1-keisuke.nishimura@inria.fr/
- Juri 更新的测试分支: https://github.com/jlelli/linux/commits/tests/dl-offline
- Mathieu 的携带确认: https://lore.kernel.org/all/40751fc0-95c6-4951-b16c-bdeea2a60791@efficios.com/
- 相关文章: <a class="article-ref" href="/lkm/2026/12/18/sched-20261218-002-sched-deadline-second-bandwidth-accounting-fixes-and-sel.html">sched-20261218-002</a>（携带该补丁的系列）、<a class="article-ref" href="/lkm/2026/12/17/sched-20261217-028-sched-deadline-do-not-register-offline-runqueues-in-cpupri-c.html">sched-20261217-028</a>（v1 与 Juri review）
- tip-bot commit: 未获取到
