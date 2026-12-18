---
id: sched-20261209-001
date: '2026-12-09'
subject: 'sched/topology: Fix sd_share_id of CPUs without a cluster domain'
subsystem: sched
type: fix
status: under_review
severity: low
thread_root_msgid: <20261208172817.272007-1-keisuke.nishimura@inria.fr>
lore_url: https://lore.kernel.org/all/20261208172817.272007-1-keisuke.nishimura@inria.fr/
authors:
- Keisuke Nishimura
maintainers_involved:
- Valentin Schneider
- Tim Chen
current_version: v2
patch_series:
- version: v1
  msgid: <20261204145254.145557-1-keisuke.nishimura@inria.fr>
  date: '2026-12-04'
  summary: sd_share_id 取值优先级改为 cluster 首 CPU → SMT 首 CPU → 自身 CPU ID，修复 cluster id
    冲突与 SMT-only L2 误判
  review_outcome: 12-07 Valentin Schneider 回复 LGTM，提出 degeneration 前计算 sd_share_id
    的可选思路
- version: v2
  msgid: <20261208172817.272007-1-keisuke.nishimura@inria.fr>
  date: '2026-12-09'
  summary: 按 Tim Chen 建议，无 cluster 时取 cpu_smt_mask 与 top sched domain span 的交集首 CPU，补注释与
    cpus_share_resources() 注释
  review_outcome: Tim Chen 认可，仅提 and 交集可加注释的轻微 nit，不反对；Valentin 的 LGTM 保持
upstream_commit: null
fixes_commit: b95303e0aeaf
merged_branch: null
merge_assessment:
  likelihood: high
  blocking_issues: []
  next_action: 等待 sched/topology 维护者收取 v2；可按 reviewer 意见补充 and 交集注释，或后续评估 pre-degeneration
    计算
contribution_opportunities:
- kind: testing
  description: 在 QEMU 构造 cluster/无 cluster 混合、isolated CPU、SMT-only L2 与 partition
    拓扑验证 v2 sd_share_id 与 cpus_share_resources() 行为
- kind: review
  description: 复核 cpumask_first_and(cpu_smt_mask, sched_domain_span) 在 rq->sd 为空、分区/隔离与
    SMT mask 变化下的边界
- kind: discussion
  description: 回应 Tim 关于 and 交集注释/简化建议，并评估 Valentin 的 pre-degeneration 计算方案是否作为 follow-up
generated_at: '2026-12-09T23:59:00+08:00'
source_email_count: 3
related_articles:
- sched-20261204-012
- sched-20261207-020
tags:
- topology
- hyperthreading
title: 'sched/topology: Fix sd_share_id of CPUs without a cluster domain'
layout: article
---

## TL;DR

本文为增量更新，完整脉络见下。

- <a class="article-ref" href="/lkm/2026/12/04/sched-20261204-012-sched-topology-fix-sd-share-id-of-cpus-without-a-cluster-dom.html">sched-20261204-012</a>：Keisuke Nishimura（INRIA）修 `sd_share_id` 的两个分配错误：当某 CPU 没有 cluster domain 时，id 回退到 LLC 的第一个 CPU，导致 ① 与同 LLC 内某个 cluster 的 id 撞车（CPU 被 isolated/offline 时触发），② 在没有 cluster domain（cluster 退化为 SMT domain）的混合拓扑上让不共享 L2 的 CPU 判定为共享资源（如 Alder Lake）。修法是按「cluster 首 CPU → SMT 首 CPU → 自身 CPU」选 id。带 `Fixes: b95303e0aeaf ("sched: Add cpus_share_resources API")`；作者注明第二类改动可能影响 `select_idle_sibling()` 的选核结果但无 Alder Lake 机器、未测性能。
- <a class="article-ref" href="/lkm/2026/12/07/sched-20261207-020-sched-topology-fix-sd-share-id-of-cpus-without-a-cluster-dom.html">sched-20261207-020</a>：Valentin Schneider 给出 review——认为「不让 CLUSTER domain degeneration」未必有用/不现实，但提出可以先在 degeneration 前计算 `sd_share_id`，并分享自己的 QEMU topology 仓库；最终明确「Anywho, besides pre-degeneration computation musing, this LGTM.」，理解补丁目标是「CLUSTER 层级以下带 `SD_SHARE_CPUCAPACITY` 的最高 domain」（通常即 SMT）。补丁方向获认可，尚待在 degeneration 前计算的可选改进与最终收取。
- sched-20261209（今天）：**v2 发出**，按 Tim Chen 建议把无 cluster domain 时的 fallback 改为「SMT sibling mask 与当前调度域 span 的交集首 CPU」（`cpumask_first_and(cpu_smt_mask(cpu), sched_domain_span(sd))`），从而在分区拓扑下为每个分区给出只落在本分区内的 id，并补上对应注释与 `cpus_share_resources()` 注释更新；Tim Chen 回复认可并称该交集不必真正实现（即使同一 core 的 SMT 被分到不同 partition、id 相同也不影响调度行为），只是若保留可加注释说明。**Valentin 的 LGTM 仍有效，v2 无新 blocker。**

## 背景与问题

- <a class="article-ref" href="/lkm/2026/12/04/sched-20261204-012-sched-topology-fix-sd-share-id-of-cpus-without-a-cluster-dom.html">sched-20261204-012</a>：`sd_share_id` 的语义是：两个 CPU 若 `sd_share_id` 相同，则应共享资源（在 cluster 机器上是同一 L2/L2 tag，无 cluster 机器的对应语义由 `cpus_share_resources()` 定义）。该 id 只被 `cpus_share_resources()` 使用，而 `cpus_share_resources()` 的调用者都会先检查 `sched_cluster_active`。当前实现 `update_top_cache_domain()` 在 `sd_llc` 分支里先取 `id = cpumask_first(sched_domain_span(sd))`（LLC 首 CPU），然后若有 `SD_CLUSTER` 域再用 cluster 首 CPU 覆盖。这造成两类错误：① 同 LLC 内有 cluster、但某 CPU 没有 cluster domain（例如该 CPU 被 isolated/offline）时，`sd_share_id` 会撞上某个 cluster 的 id；② 某 CPU 的 L2 只被 SMT 兄弟共享时，cluster domain 退化为 SMT domain，该 CPU 仍以 LLC 首 CPU 作 `sd_share_id`，于是 `cpus_share_resources()` 对不共享 L2 的两个 CPU 返回 true（如 Alder Lake）。作者说明该问题是通过在 QEMU 上随机测试发现的，并使用了 coding agents 协助写补丁。
- <a class="article-ref" href="/lkm/2026/12/07/sched-20261207-020-sched-topology-fix-sd-share-id-of-cpus-without-a-cluster-dom.html">sched-20261207-020</a>：Valentin Schneider 的 review 进一步说明，当前补丁语义对应「CLUSTER 拓扑层级以下最高、带 `SD_SHARE_CPUCAPACITY` 的 domain」，即通常是 SMT（短期内不会变）；他认为在 topology degeneration 之前计算 `sd_share_id` 可能更自然，但总体给出 LGTM。补丁的 `Fixes: b95303e0aeaf ("sched: Add cpus_share_resources API")` 指向引入该 API 的提交。
- sched-20261209（今天）：v2 的新背景是「分区（partition）场景下 SMT mask 可能跨 partition」：`cpu_smt_mask(cpu)` 只表示同 core 的 SMT 兄弟，未必都落在当前 sched domain 分区内；直接用 `cpumask_first(cpu_smt_mask(cpu))` 可能给出属于另一个分区的 CPU id。v2 因此与当前 rq 的 top sched domain span 取交集，保证 fallback id 来自本分区。Tim Chen 补充指出实际调度器不会把同一 core 的 SMT 兄弟拆到不同 partition（「pretty crazy」），所以即使不做交集、同 core 用同一 id 也不影响调度行为；他只是建议若保留交集逻辑则加注释说明。

## 技术方案

- <a class="article-ref" href="/lkm/2026/12/04/sched-20261204-012-sched-topology-fix-sd-share-id-of-cpus-without-a-cluster-dom.html">sched-20261204-012</a>：v1 改 2 个文件共 +7/-6（`kernel/sched/topology.c` 9 行、`kernel/sched/core.c` 4 行注释）：`update_top_cache_domain()` 删除 `sd_llc` 分支里 `id = cpumask_first(sched_domain_span(sd))` 的初值赋值（不再以 LLC 首 CPU 作为默认 id）；选择 `SD_CLUSTER` 域失败时退到 `SD_SHARE_CPUCAPACITY`（SMT）域，`if (sd) id = cpumask_first(sched_domain_span(sd));`，否则保留自身 CPU ID，即「cluster 首 CPU → SMT 首 CPU → 自身 CPU」三级回退；`cpus_share_resources()` 注释更新为「Whether CPUs are in the same cluster or, without a cluster domain, the same SMT core.」。设计取舍是放弃 LLC 首 CPU 作为保底（撞车根源），改用 SMT 首 CPU 再以自身 CPU ID 保底；非 cluster 机器上的 id 也会变化但不改变行为，因为那里不调用 `cpus_share_resources()`。
- <a class="article-ref" href="/lkm/2026/12/07/sched-20261207-020-sched-topology-fix-sd-share-id-of-cpus-without-a-cluster-dom.html">sched-20261207-020</a>：Valentin 提出一个可选替代/后续思路：不是阻止 CLUSTER domain degeneration，而是在 degeneration 之前计算 `sd_share_id`（pre-degeneration computation of topology stuff），认为这样更自然；但当前「CLUSTER 以下最高 `SD_SHARE_CPUCAPACITY` domain（通常 SMT）」的语义仍可接受，因此给出 LGTM。未形成代码改动。
- sched-20261209（今天）：v2 在 `update_top_cache_domain()` 中改为：

```c
	sd = lowest_flag_domain(cpu, SD_CLUSTER);
	if (sd) {
		id = cpumask_first(sched_domain_span(sd));
	} else {
		sd = rcu_dereference_sched_domain(cpu_rq(cpu)->sd);
		id = sd ? cpumask_first_and(cpu_smt_mask(cpu),
					    sched_domain_span(sd)) : cpu;
	}
	/*
	 * The first CPU of the cluster domain, or of the SMT domain
	 * without one, or the CPU itself.
	 */
	per_cpu(sd_share_id, cpu) = id;
```

  即无 cluster domain 时不再用 `lowest_flag_domain(cpu, SD_SHARE_CPUCAPACITY)` 盲取 SMT 首 CPU，而是取「当前 rq 顶级调度域 span 与 `cpu_smt_mask(cpu)` 的交集」的首 CPU；若交集为空（或无 top sd）则退回自身 CPU ID。同时保留 v1 删除 `sd_llc` 分支中 LLC 首 CPU 默认赋值的改动，以及 `cpus_share_resources()` 注释更新；补丁带 `Suggested-by: Tim Chen`。

## 版本演进与当前进展

*current_version: v2（2026-12-08 发出，`<20261208172817.272007-1-keisuke.nishimura@inria.fr>`）*。

- **v1**（2026-12-04，`<20261204145254.145557-1-keisuke.nishimura@inria.fr>`）：首版按「cluster 首 CPU → SMT 首 CPU（`lowest_flag_domain(SD_SHARE_CPUCAPACITY)`）→ 自身」回退；12-07 获 Valentin Schneider LGTM，并提出 pre-degeneration 计算的可选思路，无技术 blocker。
- **v2**（2026-12-09，今天）：依 Tim Chen 建议改为 SMT sibling mask 与 top sched domain span 取交集作为 fallback，补注释与 `cpus_share_resources()` 注释；Keisuke 另行回复 Tim 与 Valentin 说明 v2 基于 Tim 建议，并在使用 SMT mask 时额外考虑了调度域分区（「takes the scheduling domain into account when using the SMT sibling mask」）。Tim 当日回帖继续讨论「and」交集的注释/nit，不反对方向。

## Maintainer 意见与讨论焦点

- **Valentin Schneider（sched/topology 维护者）**：12-07 对 v1 明确 LGTM（「Anywho, besides pre-degeneration computation musing, this LGTM.」）；理解并认可补丁目标语义（CLUSTER 以下最高的 `SD_SHARE_CPUCAPACITY` domain，通常是 SMT），仅有 pre-degeneration 计算的 musing，不构成阻塞。
- **Tim Chen（Intel，reviewer）**：v2 的 SMT mask fallback 来自其建议；今日回帖指出对 SMT mask 与 partition span 做「and」以让不同 partition 各自得到本分区内 CPU 的 id，可以加注释说明，但「I think this is not really needed」——实际把同一 core 的 SMT 兄弟分到不同 partition 本身很罕见，且即使同 id 也不影响调度行为。属轻微 nit，无反对意见。
- 无 NAK、无未解决技术分歧；唯一可选改进仍是 Valentin 提到的「在 degeneration 前计算 `sd_share_id`」，当前版本未采用。

## 合入评估

*likelihood=high*。v1 已获 Valentin Schneider LGTM，v2 按 Tim Chen 建议吸收 fallback 细节并回应分区场景，两位 reviewer 均无阻塞意见；补丁带 `Fixes` 标签、改动集中在 `update_top_cache_domain()`，风险低。*blocking_issues*：无明确阻塞；`next_action`：等待 sched/topology 维护者收取 v2，若维护者要求可考虑把「and」交集注释补充进去，或再评估 pre-degeneration 计算方案。*merged_branch*：未合入（null）。

## 效果评估

补丁未提供性能 benchmark。作者在 v1 说明第二类修复（SMT-only L2 误判）可能改变 `select_idle_sibling()` 的选核结果，但没有 Alder Lake 等高性能混合拓扑机器，**未做性能测试**（作者主观说明可能影响性能，未见数据）；逻辑正确性通过 QEMU 随机 topology 测试发现（v1），v2 仅调整 fallback 取值，无新测试数据。非 cluster 机器上 `sd_share_id` 数值变化但 `cpus_share_resources()` 不被调用，作者判断不影响行为。

## 我可以参与的点

- **testing**：在 QEMU 构造 cluster/无 cluster 混合拓扑、isolated/offline CPU、SMT-only L2（Alder Lake 风格）以及 cpuset/partition 场景，验证 v2 的 `sd_share_id` 取值与 `cpus_share_resources()` 结果，并把结果回帖。
- **review**：复核 `cpumask_first_and(cpu_smt_mask(cpu), sched_domain_span(sd))` 在 rq->sd 为空、分区/隔离 CPU 与 `cpu_smt_mask` 变化时的边界行为，以及 `cpus_share_resources()` 注释与实现是否一致。
- **discussion**：回应 Tim 关于「and」交集是否需要注释/是否该简化为 SMT 首 CPU 的建议，并评估 Valentin 的 pre-degeneration 计算方案是否值得作为 follow-up。

## 参考链接

- v2 补丁: https://lore.kernel.org/all/20261208172817.272007-1-keisuke.nishimura@inria.fr/
- v1 补丁: https://lore.kernel.org/all/20261204145254.145557-1-keisuke.nishimura@inria.fr/
- Keisuke 回复 Tim/Valentin（说明 v2 改动）: https://lore.kernel.org/all/5739ef2e-ea5d-4e75-b6df-0d8a93a5086a@inria.fr/
- Tim Chen 对 v2 的回复: https://lore.kernel.org/all/f2978e76686ecb9921ede10e42ce439348480711.camel@linux.intel.com/
- lore thread: https://lore.kernel.org/all/20261208172817.272007-1-keisuke.nishimura@inria.fr/
- tip-bot commit: 未获取到
- stable backport: 未获取到
