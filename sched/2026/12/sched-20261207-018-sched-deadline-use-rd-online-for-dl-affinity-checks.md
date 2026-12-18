# sched/deadline: Use rd->online for DL affinity checks

## TL;DR

Keisuke Nishimura 发单补丁修 SCHED_DEADLINE 的 affinity 检查：创建新 DL 任务时要求其 affinity 覆盖 root domain 的全部 CPU；当某 CPU 下线并被移入 `def_root_domain`（如 isolated cpuset partition 场景），`def_root_domain` 的 `span` 仍包含已下线的 CPU，但 partition 内任务的 affinity 不可能包含该离线 CPU，导致在 `def_root_domain` 上无法创建 DL 任务。补丁把 `__sched_setscheduler()` 与 `dl_task_check_affinity()` 中的 `cpumask_subset(rd->span, ...)` 改为检查 `rd->online`（online CPUs），同时覆盖已有 DL 任务的 affinity 检查。补丁带 `Fixes: e4099a5e9294 ("sched/deadline: Fix up the smp-affinity mask tests")`，作者说明问题由随机测试发现、用 coding agents 辅助编写；今日刚发出，暂无 review。

## 背景与问题

（据补丁正文）创建一个新的 SCHED_DEADLINE 任务时，其 affinity 需要覆盖 root domain 中的所有 CPU（`__sched_setscheduler()` 中的 `if (!cpumask_subset(rd->span, &p->cpus_mask) || rq->rd->dl_bw.bw == 0)` 检查，以及 `dl_task_check_affinity()` 对已有 DL 任务使用 `rcu_dereference_root_domain(task_rq(p)->rd)->span` 的检查）。

问题出现在有 CPU 下线并被移入 `def_root_domain` 时：`def_root_domain` 的 `span` 包含该已下线 CPU，但该 CPU 不能出现在某任务（如 isolated cpuset partition 内任务）的 affinity 中，因此即便任务 affinity 已覆盖所有可用的 online CPU，按 `span` 检查仍会失败，无法在 `def_root_domain` 上创建/校验 DL 任务。补丁把检查对象从 root domain 的 `span` 改为 `online` 掩码，即只要求覆盖实际在线的 CPU。作者说明该问题是在随机测试中发现的，并使用 coding agents 帮助编写补丁。

## 技术方案

单补丁（`kernel/sched/syscalls.c`，+2/−2）：

```diff
@@ -646,7 +646,7 @@ int __sched_setscheduler(struct task_struct *p,
-			if (!cpumask_subset(rd->span, &p->cpus_mask) ||
+			if (!cpumask_subset(rd->online, &p->cpus_mask) ||
 			    rq->rd->dl_bw.bw == 0) {

@@ -1149,7 +1149,7 @@ int dl_task_check_affinity(struct task_struct *p, const struct cpumask *mask)
-	if (!cpumask_subset(rcu_dereference_root_domain(task_rq(p)->rd)->span, mask))
+	if (!cpumask_subset(rcu_dereference_root_domain(task_rq(p)->rd)->online, mask))
 		return -EBUSY;
```

设计取舍：不改 root domain / cpuset partition 结构，只把两处 affinity 检查从 `span` 换为 `online`，使离线 CPU 不再成为任务 affinity 无法满足的伪需求；`Fixes: e4099a5e9294 ("sched/deadline: Fix up the smp-affinity mask tests")`。

## 版本演进与当前进展

*current_version: v1（2026-12-07，`<20261207144504.294612-1-keisuke.nishimura@inria.fr>`，单补丁）*。首版今日刚发出，无 review 回复、无 v2。

## Maintainer 意见与讨论焦点

本日缓存无维护者或社区回复（未获取到 review 意见）；无 NAK，也无关于 `rd->online` 与 `rd->span` 在 hotplug/isolated partition/rebuild 期间更新时序是否足够安全的讨论。潜在关注点：`rd->online` 的维护时机（cpuset attach、CPU hotplug、root domain rebuild）是否在所有调用路径上都已同步，以及同时修改 `__sched_setscheduler()` 与 `dl_task_check_affinity()` 两处后已有的相关测试（`deadline_bw_test` 套件中 affinity/cpuset 用例）是否会改变预期。

## 合入评估

*likelihood=medium*。补丁小且针对明确问题（`def_root_domain` 的 `span` 含 offline CPU 导致 isolated cpuset partition 内无法创建/校验 DL 任务），带 `Fixes:` 标签；但刚发出且无任何 review 或测试数据（作者仅说明随机测试发现）。*blocking_issues*：① 缺 sched/deadline 维护者 review；② 需确认 `rd->online` 更新时序与 hotplug/cpuset attach 边界；③ 需确认现有 deadline selftests（尤其 affinity/cpuset 用例）兼容。*next_action*：等待 Juri Lelli/Peter Zijlstra 等 review；作者可补复现步骤与 selftest 用例，必要时发 v2。

## 效果评估

正确性修复，无性能数据；作者未给出复现次数或量化指标。修复效果是让 `def_root_domain`（含离线 CPU）上的 DL 任务 affinity 检查只要求覆盖 online CPU，从而可在 isolated cpuset partition 等场景创建/校验 SCHED_DEADLINE 任务。

## 我可以参与的点

- **testing**：在 isolcpus/isolated cpuset partition 场景下让 CPU 下线并进入 `def_root_domain`，复现补丁前无法创建 SCHED_DEADLINE 任务的现象，并验证打补丁后可创建且 affinity 满足约束；同时在 CPU 反复 hotplug 下验证 `rd->online` 语义。
- **review**：核对 `rd->online` 在 root domain rebuild、cpuset attach、CPU hotplug 各路径上的更新顺序，确认两处检查的替换不会让 affinity 检查在 CPU 上线瞬间变得过松或过严。
- **testing**：在 sched/deadline selftests（`deadline_bw_test`、`deadline_switch_test`）中运行 affinity/cpuset 相关用例，确认无回归并可补充新用例。

## 参考链接

- 补丁: https://lore.kernel.org/all/20261207144504.294612-1-keisuke.nishimura@inria.fr/
- tip-bot commit / stable backport: 未获取到

---
id: sched-20261207-018
date: '2026-12-07'
subject: "sched/deadline: Use rd->online for DL affinity checks"
subsystem: sched
type: fix
status: under_review
severity: medium
thread_root_msgid: "<20261207144504.294612-1-keisuke.nishimura@inria.fr>"
lore_url: "https://lore.kernel.org/all/20261207144504.294612-1-keisuke.nishimura@inria.fr/"
authors: [Keisuke Nishimura]
maintainers_involved: []
current_version: v1
patch_series:
  - version: v1
    msgid: "<20261207144504.294612-1-keisuke.nishimura@inria.fr>"
    date: '2026-12-07'
    summary: "把 __sched_setscheduler() 与 dl_task_check_affinity() 的 cpumask_subset 检查从 rd->span 改为 rd->online，容忍 def_root_domain 中的 offline CPU"
    review_outcome: "今日刚发出，暂无 review"
upstream_commit: null
fixes_commit: "e4099a5e9294"
merged_branch: null
merge_assessment:
  likelihood: medium
  blocking_issues:
    - "缺 sched/deadline 维护者 review"
    - "需确认 rd->online 在 hotplug/cpuset attach/rebuild 下的更新时序"
    - "需确认现有 deadline selftests 的 affinity/cpuset 用例兼容"
  next_action: "等待 Juri Lelli/Peter Zijlstra review；作者补复现与 selftest 用例后视反馈发 v2"
contribution_opportunities:
  - kind: testing
    description: "在 isolcpus/isolated cpuset partition 下让 CPU 下线并进入 def_root_domain，复现并验证补丁"
  - kind: review
    description: "核对 rd->online 更新时序与两处 affinity 检查替换的边界"
  - kind: testing
    description: "运行 deadline_bw_test/deadline_switch_test 的 affinity/cpuset 用例并补新用例"
generated_at: "2026-12-07T23:59:00+08:00"
source_email_count: 1
related_articles: []
tags: [deadline, affinity]
---
