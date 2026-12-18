# sched/fair: Don't pick recent_used_cpu if target has no LLC domain

## TL;DR

Keisuke Nishimura 发单补丁修一个隔离 CPU 间的错误迁移：`select_idle_sibling()` 在 prev/recent_used_cpu 空闲且与 target 共享 LLC（`cpus_share_cache()`）时可直接返回它们；但对孤立（isolated）CPU，`sd_llc_id` 从未设置、保持初始值，`cpus_share_cache()` 对任意两个孤立 CPU 都返回 true，于是任务会在 `isolcpus=1,2` 这类配置下被 `recent_used_cpu` 挪到另一个隔离 CPU。修复为检查 target 是否有 LLC domain（`per_cpu(sd_llc, target)` 非 NULL）后才采用 prev/recent_used_cpu 路径；prev 路径因 target 孤立时 `target == prev` 本不受影响，但为一致也加同样检查。`Fixes: 32e839dda3ba`；作者用 Frama-C 形式化验证发现。当日刚发出，无 review。

## 背景与问题

`select_idle_sibling()` 可以返回 `prev` 或 `recent_used_cpu`（若它们空闲并与 target 共享 LLC）。然而 `cpus_share_cache()` 对任意两个 isolcpus 隔离的 CPU 都返回 true，因为它们的 `sd_llc_id` 从未被设置、保持初始值。作者给出具体场景：

- `isolcpus=1,2`
- `recent_used_cpu=1`
- `target=prev=2`
- 任务 affinity=1,2

当 CPU 1 空闲而 CPU 2 忙时，`select_idle_sibling()` 会返回 `recent_used_cpu`（CPU 1），把任务从隔离的 CPU 2 迁到另一个隔离的 CPU 1——违背 isolcpus 用户的隔离意图（「To prevent the scheduler from moving the task among isolated CPUs」）。作者说明该 bug 是其借助 Frama-C 进行验证（formal verification）时发现的。

## 技术方案

单补丁（kernel/sched/fair.c，+9/-7）：

- 在 `select_idle_sibling()` 中提前获取 `sd = rcu_dereference_all(per_cpu(sd_llc, target));`（注释标明「NULL if target has no LLC domain, e.g. isolcpus」）；
- prev 路径条件加 `sd &&`：`if (prev != target && sd && cpus_share_cache(prev, target) && choose_idle_cpu(prev, p) && asym_fits_cpu(...))`；
- recent_used_cpu 路径条件同样加 `sd &&`；
- 因 `sd` 变量已被 `sd_llc` 使用，原 `sd_asym_cpucapacity` 部分改用新局部变量 `sd_asym`，并移除函数尾部重复的 `sd = rcu_dereference_all(per_cpu(sd_llc, target))`。

作者说明 prev 路径本来不受影响（target 孤立时有 `target == prev`），加检查仅为保持一致。

## 版本演进与当前进展

*current_version: v1（2026-11-24，`<20261124155107.358643-1-keisuke.nishimura@inria.fr>`，单补丁）*。首版发出，当日无 review。带 `Fixes: 32e839dda3ba`（sched/fair: Use a recently used CPU as an idle candidate and the basis for SIS）。

## Maintainer 意见与讨论焦点

当日缓存无维护者/社区回帖。潜在讨论点：以 `sd_llc` 是否为空来判断「是否隔离开启下的无效共享缓存」是否覆盖无 LLC domain 但非 isolcpus 的拓扑（如无 SMT/无共享缓存的架构）；以及 `cpus_share_cache()` 自身是否该修正 `sd_llc_id` 初始化，作者的方案是在调用处加 `sd` 守卫（最小改动、不影响正常 LLC 系统）。

## 合入评估

*likelihood=medium*。bug 描述与复现场景明确、改动小且带 `Fixes` 标签、逻辑清晰（仅对无 LLC domain 的 target 关闭 prev/recent 早选路径，对常规系统无行为变化）；但当日无任何 review，且影响范围限于 isolcpus 边界场景。*blocking_issues*：无 review 表态；需 sched/fair 维护者确认以 `sd_llc` 判断是否恰当（是否会影响 `SIS_PROP`/无 LLC 的同构架构行为）。*next_action*：等 sched/fair 维护者评审，或补充一个 isolcpus=1,2 下的确定性复现/自测。

## 效果评估

无性能数据；属正确性/隔离语义修复。作者给出逻辑复现条件（isolcpus=1,2、recent_used_cpu=1、target=prev=2、affinity=1,2，CPU1 idle/CPU2 busy）；该 bug 由 Frama-C 验证工具发现，未见运行期测量。

## 我可以参与的点

- **testing**：在 `isolcpus=1,2` + 绑定 `sched_setaffinity(1,2)` 的负载上，验证打补丁前后任务是否仍会被 `recent_used_cpu` 在隔离 CPU 间迁移（可用 trace_sched_migrate_task 观察）。
- **review**：评估无 LLC domain 的非 isolcpus 拓扑（如纯单核/PCPU 系统）下 `sd` 为 NULL 是否会导致错过合理的 prev CPU 复用。

## 参考链接

- lore thread: https://lore.kernel.org/all/20261124155107.358643-1-keisuke.nishimura@inria.fr/

---
id: sched-20261124-021
date: '2026-11-24'
subject: "sched/fair: Don't pick recent_used_cpu if target has no LLC domain"
subsystem: sched
type: fix
status: under_review
severity: low
thread_root_msgid: "<20261124155107.358643-1-keisuke.nishimura@inria.fr>"
lore_url: "https://lore.kernel.org/all/20261124155107.358643-1-keisuke.nishimura@inria.fr/"
authors: [Keisuke Nishimura]
maintainers_involved: []
current_version: v1
patch_series:
  - version: v1
    msgid: "<20261124155107.358643-1-keisuke.nishimura@inria.fr>"
    date: '2026-11-24'
    summary: "select_idle_sibling 在 target 无 LLC domain 时跳过 prev/recent_used_cpu 早选，避免任务在孤立 CPU 间迁移"
    review_outcome: "暂无 review"
upstream_commit: null
fixes_commit: "32e839dda3ba"
merged_branch: null
merge_assessment:
  likelihood: medium
  blocking_issues: ["无 review 表态", "以 sd_llc 判空对无 LLC 同构拓扑的影响待确认"]
  next_action: "等 sched/fair 维护者评审，可补充 isolcpus 确定性复现/自测"
contribution_opportunities:
  - kind: testing
    description: "isolcpus=1,2 + affinity 1,2 负载验证任务不再在隔离 CPU 间迁移"
  - kind: review
    description: "评估无 LLC non-isolcpus 拓扑下 sd==NULL 对 prev CPU 复用的影响"
generated_at: "2026-11-25T09:00:00+08:00"
source_email_count: 1
related_articles: []
tags: [cfs, affinity, topology]
---
