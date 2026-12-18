---
id: sched-20261217-026
date: '2026-12-17'
subject: 'sched/deadline: Use rd->online for DL affinity checks'
subsystem: sched
type: fix
status: under_review
severity: medium
thread_root_msgid: <20261207144504.294612-1-keisuke.nishimura@inria.fr>
lore_url: https://lore.kernel.org/all/ayPi7bjXf-i_P5g1@jlelli-thinkpadt14gen4.remote.csb/
authors:
- Keisuke Nishimura
maintainers_involved:
- Juri Lelli
current_version: v1
patch_series:
- version: v1
  msgid: <20261207144504.294612-1-keisuke.nishimura@inria.fr>
  date: '2026-12-07'
  summary: 把 __sched_setscheduler() 与 dl_task_check_affinity() 的 cpumask_subset 检查从
    rd->span 改为 rd->online
  review_outcome: Juri 要求改为 rd->span & cpu_active_mask、空集仍失败，并并入 Mathieu 的 v16 系列
upstream_commit: null
fixes_commit: e4099a5e9294
merged_branch: null
merge_assessment:
  likelihood: medium
  blocking_issues:
  - 需 Keisuke 发 v2：rd->span & cpu_active_mask、空集失败、更新注释与 changelog
  - 需与 Mathieu v16/v17 patch 16、21 协调携带
  - 需确认 hotplug_isolated 与 hotplug_sleeper_pinned 用例随修复合入
  next_action: Keisuke 发 v2；Mathieu 在 v17 携带（保留作者）并回复；随系列进入 sched/core
contribution_opportunities:
- kind: testing
  description: 在 isolcpus/isolated partition/hotplug/sleeping-on-offline-CPU 场景跑 hotplug_isolated
    与 hotplug_sleeper_pinned 对照 v1/v2
- kind: review
  description: 核对 v2 的 rd->span & cpu_active_mask 计算、空集判定、注释与 changelog 场景覆盖
- kind: testing
  description: 在 CPU 反复 hotplug 及与 Mathieu v16/v17 叠加时验证 dl_task_admit_cpu 与 set_cpus_allowed_dl
generated_at: '2026-12-17T23:59:00+08:00'
source_email_count: 3
related_articles:
- sched-20261207-018
tags:
- deadline
- affinity
- rt
title: 'sched/deadline: Use rd->online for DL affinity checks'
layout: article
---

## TL;DR
本文为增量更新，完整脉络见下。

- <a class="article-ref" href="/lkm/2026/12/07/sched-20261207-018-sched-deadline-use-rd-online-for-dl-affinity-checks.html">sched-20261207-018</a>：Keisuke Nishimura 发单补丁修 SCHED_DEADLINE 的 affinity 检查：创建新 DL 任务时要求其 affinity 覆盖 root domain 的全部 CPU；当某 CPU 下线并被移入 `def_root_domain`（如 isolated cpuset partition 场景），`def_root_domain` 的 `span` 仍包含已下线的 CPU，但 partition 内任务的 affinity 不可能包含该离线 CPU，导致在 `def_root_domain` 上无法创建 DL 任务。补丁把 `__sched_setscheduler()` 与 `dl_task_check_affinity()` 中的 `cpumask_subset(rd->span, ...)` 改为检查 `rd->online`，同时覆盖已有 DL 任务的 affinity 检查。补丁带 `Fixes: e4099a5e9294 ("sched/deadline: Fix up the smp-affinity mask tests")`；当日刚发出、无 review。
- <a class="article-ref" href="/lkm/2026/12/17/sched-20261217-026-sched-deadline-use-rd-online-for-dl-affinity-checks.html">sched-20261217-026</a>（今天）：**Juri Lelli 肯定方向但要求改写为 `rd->span & cpu_active_mask`**，并详细指出 Sashiko 与代码核对发现的两个 `rd->online` 问题：① 在离线 CPU 上睡眠的 DL 任务 `task_cpu()` 仍指向离线 CPU，`task_rq(p)->rd` 是 `def_root_domain`，若系统没有 isolated CPU 其 online mask 为空，subset 测试对任意 mask 都通过；更糟的是 `set_cpus_allowed_dl()` 会因 `dl_task_needs_bw_move()` 为真（`def_root_domain` span 只有该离线 CPU）而从 `def_root_domain` 扣除本就没加过的带宽，导致 `total_bw` 回绕；② isolated CPU 上线时 `rd->online` 滞后于 `cpu_active_mask`（`set_cpu_active()` 先执行，rebuild 尚未把它重新挂到 `def_root_domain`，`set_rq_online()` 在 `sched_cpu_activate()` 末尾），窗口内 `dl_bw_cpus()` 已计入而 affinity 检查忽略。Juri 说明 Mathieu 的 v16 patch 16/58 已改同两处检查以 `dl_task_admit_cpu()` 的 root domain 处理「睡在离线 CPU」的情况，patch 21/58 阻止该路径的带宽搬移，但仍测 `rd->span`、isolated 场景仍在；建议 Keisuke 同意的话把修复并入 Mathieu 的系列（保留 Keisuke 作者身份）。Keisuke 回复同意；Juri 随后要求 Keisuke 发 v2：改为 `rd->span & cpu_active_mask`、集合为空时仍失败、更新 changelog 与两处注释为」root domain 的 active CPUs，并指出 `deadline_bw_test` 已有相关用例（`hotplug_isolated`、`hotplug_sleeper_pinned`）可随修复一起带上。

## 背景与问题
（承接 <a class="article-ref" href="/lkm/2026/12/07/sched-20261207-018-sched-deadline-use-rd-online-for-dl-affinity-checks.html">sched-20261207-018</a>）创建一个新的 SCHED_DEADLINE 任务时，其 affinity 需要覆盖 root domain 中的所有 CPU（`__sched_setscheduler()` 中的 `if (!cpumask_subset(rd->span, &p->cpus_mask) || rq->rd->dl_bw.bw == 0)` 检查，以及 `dl_task_check_affinity()` 对已有 DL 任务使用 `rcu_dereference_root_domain(task_rq(p)->rd)->span` 的检查）。

问题出现在有 CPU 下线并被移入 `def_root_domain` 时：`def_root_domain` 的 `span` 包含该已下线 CPU，但该 CPU 不能出现在某任务（如 isolated cpuset partition 内任务）的 affinity 中，因此即便任务 affinity 已覆盖所有可用的 online CPU，按 `span` 检查仍会失败，无法在 `def_root_domain` 上创建/校验 DL 任务。v1 把检查对象从 `rd->span` 改为 `rd->online`（online CPUs）。

今日 Juri 的评审基于 Sashiko 报告与代码核对，指出 `rd->online` 的两个问题：

1. **睡在离线 CPU 上的 DL 任务**：`task_cpu()` 仍保留在离线 CPU，`task_rq(p)->rd` 为 `def_root_domain`；若系统没有 isolated CPU，`def_root_domain` 的 online mask 为空，`cpumask_subset(空集, mask)` 对任意 mask 都通过。更严重的是 `set_cpus_allowed_dl()` 随后看到 `dl_task_needs_bw_move()` 为真（`def_root_domain` span 仅含该离线 CPU），于是从 `def_root_domain` 减去该任务带宽——而该带宽从未加在这里，导致 `total_bw` 回绕。今天的旧检查在该场景返回 `-EBUSY`（不准确但无害）。
2. **`rd->online` 滞后于 `cpu_active_mask`**：isolated CPU 上线时 `set_cpu_active()` 先执行，rebuild 没有把它重新挂到 `def_root_domain`，`set_rq_online()` 要到 `sched_cpu_activate()` 末尾才发生；该窗口内 `dl_bw_cpus()` 已把该 CPU 计入带宽，而 affinity 检查忽略它。

## 技术方案
**v1**（`kernel/sched/syscalls.c`，+2/−2）：两处把 `rd->span` 改为 `rd->online`：

```diff
-			if (!cpumask_subset(rd->span, &p->cpus_mask) ||
+			if (!cpumask_subset(rd->online, &p->cpus_mask) ||
 			    rq->rd->dl_bw.bw == 0) {
...
-	if (!cpumask_subset(rcu_dereference_root_domain(task_rq(p)->rd)->span, mask))
+	if (!cpumask_subset(rcu_dereference_root_domain(task_rq(p)->rd)->online, mask))
 		return -EBUSY;
```

**今日 Juri 要求的 v2 方案**：

- 两处比较对象改为 **`rd->span & cpu_active_mask`**（即该 root domain 上实际计入带宽的 active CPU 集合），而不是 `rd->online`；
- 当该集合为空时（睡在离线 CPU 上的任务可能落到 `def_root_domain`），检查**仍应失败**，不能因空集 subset 通过；
- changelog 说明触发场景：任务运行在 isolated CPU（isolated partition 或 `isolcpus=`），其 rq 属于 `def_root_domain`，另有 CPU 离线停在该 domain；并明确**不修复** [1] 中讨论的两个 isolated partitions 情形；
- 更新 `__sched_setscheduler()` 与 `dl_task_check_affinity()` 两处注释为"active CPUs of the root domain"；
- 与 Mathieu Desnoyers 的 v16 patch 16/58 协同：patch 16 已把同样两处检查改为测试 `dl_task_admit_cpu()` 的 root domain（正确处理睡在离线 CPU 的任务），patch 21/58 阻止该路径带宽搬移；Keisuke 的修复测 `span & cpu_active_mask` 后 isolated 场景也被覆盖，Juri 建议 Keisuke 同意后由 Mathieu 携带（Keisuke 保持 author）在 16 之上；
- 配套测试：Juri 的 `deadline_bw_test` 分支已有 `hotplug_isolated`（isolated partition 场景）与 `hotplug_sleeper_pinned`（Sashiko 发现的 sleeping task 场景）用例，可随修复带上。

## 版本演进与当前进展
*current_version: v1（2026-12-07，`<20261207144504.294612-1-keisuke.nishimura@inria.fr>`，单补丁）；今日 Juri 要求发 v2（尚未发出）*。

- 2026-12-07：v1 发出，无 review（<a class="article-ref" href="/lkm/2026/12/07/sched-20261207-018-sched-deadline-use-rd-online-for-dl-affinity-checks.html">sched-20261207-018</a>）。
- 2026-12-17（今天）：Juri 给出方向性 review（肯定方向、要求从 `rd->online` 改为 `rd->span & cpu_active_mask`、补充场景与 changelog/注释、与 Mathieu 系列协同）→ Keisuke 同意并入 Mathieu 系列 → Juri 请 Keisuke 发 v2（基于当前 base、按上述改动、保留作者身份）并提示 `deadline_bw_test` 用例；Mathieu 尚未在今日缓存回复（12-17 22:39 之后）。

## Maintainer 意见与讨论焦点
- **Juri Lelli（sched/deadline 维护者）**：方向认可（带宽按 active CPU 计算，affinity 检查应看同一集合），但明确 v1 的 `rd->online` 不安全：两个问题（空 online mask 导致 subset 通过并可能使 `total_bw` 回绕；`rd->online` 滞后 `cpu_active_mask`）；要求改 `rd->span & cpu_active_mask`、集合为空仍失败、更新两处注释与 changelog、并明确不涵盖两个 isolated partitions 场景；建议将修复并入 Mathieu 的系列（在 patch 16 之上、由 Mathieu 携带）。
- **Keisuke Nishimura（作者）**：接受 Juri/Sashiko 的意见，同意把修复并入 Mathieu 系列，询问自己还需要做什么；Juri 答：请发 v2。
- **Mathieu Desnoyers（v16 系列作者）**：Juri 在邮件中 Cc 并建议由他在 patch 16 之后携带该修复；今日缓存中未见 Mathieu 对此具体邮件的回复（其当日 28 封 v16 回复针对 sashiko）。
- 无 NAK；当前待办是 Keisuke 发 v2 并协调 Mathieu 系列携带。

## 合入评估
*likelihood=medium*。问题方向与修法已被 sched/deadline 维护者 Juri 明确认可并给出具体修改路径，Keisuke 也同意并入 Mathieu 的 v16 系列，配套 selftest 已由 Juri 提供；但 v2 尚未发出，且依赖 Mathieu v16 系列的 patch 16/21 合并节奏。*blocking_issues*：① 需 Keisuke 发 v2（`rd->span & cpu_active_mask`、空集失败、注释/changelog 更新）；② 需与 Mathieu v16/v17 系列的 patch 16、21 合并/协调；③ 需确认 `hotplug_isolated`/`hotplug_sleeper_pinned` 用例随修复合入。*next_action*：Keisuke 发出 v2；Mathieu 在 v17 系列中携带（保留 Keisuke 作者）并回复 Juri；随后随 v16/v17 系列进入 sched/core。

## 效果评估
正确性修复，无性能数据。v1 说明修复效果是让 `def_root_domain`（含离线 CPU）上的 DL 任务 affinity 检查只要求覆盖可用 CPU，从而可在 isolated cpuset partition 等场景创建/校验 SCHED_DEADLINE 任务；今日 Juri/Sashiko 分析指出 v1 的 `rd->online` 在 sleeping-on-offline-CPU 与 hotplug 窗口会引入更严重的 `total_bw` 回绕/检查过松风险；没有量化测试数据，配套 `deadline_bw_test` 用例尚未在今日缓存给出运行结果。

## 我可以参与的点
- **testing**：在 isolcpus/isolated cpuset partition、CPU hotplug 与 sleeping-on-offline-CPU 场景运行 Juri 的 `deadline_bw_test` 用例（`hotplug_isolated`、`hotplug_sleeper_pinned`），在 v1 与 v2 上对照验证 `total_bw` 不变量与 affinity 检查行为。
- **review**：核对 v2 中 `rd->span & cpu_active_mask` 的计算（cpumask 临时变量/锁上下文）、空集判定，以及两处注释与 changelog 是否覆盖 Juri 要求的所有场景（包括明确不修复两个 isolated partitions）。
- **testing**：在 CPU 反复 offline/online（isolated CPU 回归）以及 Mathieu v16/v17 系列叠加时，验证 `dl_task_admit_cpu()` 与 `set_cpus_allowed_dl()` 行为正确。

## 参考链接
- Juri Lelli 今日 review: https://lore.kernel.org/all/ayPi7bjXf-i_P5g1@jlelli-thinkpadt14gen4.remote.csb/
- Keisuke 回复同意并入系列: https://lore.kernel.org/all/ec5386fc-11c5-406d-9669-7e38b80695db@inria.fr/
- Juri 要求发 v2: https://lore.kernel.org/all/ayP0KG3tCL6LPljs@jlelli-thinkpadt14gen4.remote.csb/
- v1 补丁: https://lore.kernel.org/all/20261207144504.294612-1-keisuke.nishimura@inria.fr/
- Juri 的 deadline_bw_test 用例分支: https://github.com/jlelli/linux/commits/tests/dl-offline
- tip-bot commit: 未获取到
- stable backport: 未获取到
