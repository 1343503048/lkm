# sched/fair: Reorder variable reads in get_scan_cpumasks()

## TL;DR

Li kunyu 发单补丁微优化 `get_scan_cpumasks()`：在 `pref_nid == NUMA_NO_NODE` 提前返回之前，函数原本就读取 `grp->cpu`、`curr_cpu` 并通过 `cpu_to_node()` 推导 `nid`，但这些值只在检查之后才使用；补丁把这些读取移到检查之后，避免在 `NUMA_NO_NODE` 路径上做无用的 `READ_ONCE()`、`cpu_to_node()` 与 `task_cpu()`。纯代码顺序调整，当日无 review。

## 背景与问题

`get_scan_cpumasks()`（NUMA balancing 扫描 cpumask 构造）在检查 `static_branch_likely(&sched_numa_balancing)` 后，先行读取：

- `cpu = READ_ONCE(grp->cpu); if (cpu != -1) nid = cpu_to_node(cpu);`
- `curr_cpu = task_cpu(p);`

随后才计算 `pref_nid` 并在 `pref_nid == NUMA_NO_NODE` 时 `goto out`。当 `pref_nid` 为 `NUMA_NO_NODE`（任务没有 preferred NUMA node 的常见情形）时，上述读取结果被直接丢弃，属冗余开销。

## 技术方案

单补丁（`kernel/sched/fair.c`，+4/-5）：把三行读取移到 `if (pref_nid == NUMA_NO_NODE) goto out;` 之后：

```diff
@@ -1934,11 +1934,6 @@ static void get_scan_cpumasks(cpumask_var_t cpus, struct task_struct *p,
 	if (!static_branch_likely(&sched_numa_balancing))
 		goto out;
 
-	cpu = READ_ONCE(grp->cpu);
-	if (cpu != -1)
-		nid = cpu_to_node(cpu);
-	curr_cpu = task_cpu(p);
-
 	/*
 	 * Scanning in the preferred NUMA node is ideal. ...
 	 */
@@ -1954,6 +1949,10 @@ static void get_scan_cpumasks(cpumask_var_t cpus, struct task_struct *p,
 	if (pref_nid == NUMA_NO_NODE)
 		goto out;
 
+	cpu = READ_ONCE(grp->cpu);
+	if (cpu != -1)
+		nid = cpu_to_node(cpu);
+	curr_cpu = task_cpu(p);
 	cpumask_or(cpus, cpus, cpumask_of_node(pref_nid));
```

语义等价（读取结果只在检查之后被消费），只改变执行顺序以减少 redundant 操作。

## 版本演进与当前进展

*current_version: v1（2026-11-27，`<20261127101444.4162-1-likunyu@open-hieco.net>`，单补丁）*。当日发出，无 review、无新版本。

## Maintainer 意见与讨论焦点

当日缓存无维护者或社区成员回帖；无 NAK、无争议。潜在讨论点：读取提前是否被编译器/流水线部分抵消（收益可能微小），以及是否值得为微优化增加一次独立提交。

## 合入评估

*likelihood=medium*。改动正确且等价，符合 `pref_nid == NUMA_NO_NODE` 时省去三次操作的意图；但属微小优化、当日无任何 review，需 sched/fair 维护者判断是否接收。*blocking_issues*：缺少 review/收益量化数据。*next_action*：等待 sched/fair 维护者评审，可补充微基准或说明该路径调用频率。

## 效果评估

无性能数据；作者仅指出在 `pref_nid == NUMA_NO_NODE` 路径可避免一次 `READ_ONCE()`、`cpu_to_node()` 与 `task_cpu()`。属作者主观判断/逻辑观察，未见量化数据。

## 我可以参与的点

- **testing**：在 NUMA balancing 开启且大量任务无 preferred node 的负载（如普通多线程 fork/exec 负载）下用 perf 对比 `get_scan_cpumasks()` 调用开销，量化该微优化的实际收益。
- **review**：确认移动读取后没有隐含的可见性/顺序假设（如 `grp->cpu` 或 `task_cpu(p)` 的读取是否依赖原先相对 `pref_nid` 计算的时序），以及 `curr_cpu`/`nid` 在所有分支都已初始化。

## 参考链接

- 补丁: https://lore.kernel.org/all/20261127101444.4162-1-likunyu@open-hieco.net/

---
id: sched-20261127-012
date: '2026-11-27'
subject: "sched/fair: Reorder variable reads in get_scan_cpumasks()"
subsystem: sched
type: discussion
status: under_review
severity: none
thread_root_msgid: "<20261127101444.4162-1-likunyu@open-hieco.net>"
lore_url: "https://lore.kernel.org/all/20261127101444.4162-1-likunyu@open-hieco.net/"
authors: [Li kunyu]
maintainers_involved: []
current_version: v1
patch_series:
  - version: v1
    msgid: "<20261127101444.4162-1-likunyu@open-hieco.net>"
    date: '2026-11-27'
    summary: "把 grp->cpu/curr_cpu 读取移到 pref_nid == NUMA_NO_NODE 检查之后，去掉冗余读取"
    review_outcome: "当日无 review"
upstream_commit: null
fixes_commit: null
merged_branch: null
merge_assessment:
  likelihood: medium
  blocking_issues: ["缺少 review 与收益量化数据"]
  next_action: "等待 sched/fair 维护者评审，可补充调用频率/微基准"
contribution_opportunities:
  - kind: testing
    description: "在 NUMA balancing 开启、任务无 preferred node 负载下 perf 量化 get_scan_cpumasks 开销"
  - kind: review
    description: "确认移动读取后无时序/初始化假设问题"
generated_at: "2026-11-27T09:00:00+08:00"
source_email_count: 1
related_articles: []
tags: [numa_balancing, cfs]
---
