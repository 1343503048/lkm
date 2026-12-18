---
id: sched-20261207-020
date: '2026-12-07'
subject: 'sched/topology: Fix sd_share_id of CPUs without a cluster domain'
subsystem: sched
type: fix
status: under_review
severity: low
thread_root_msgid: <20261204145254.145557-1-keisuke.nishimura@inria.fr>
lore_url: https://lore.kernel.org/all/20261204145254.145557-1-keisuke.nishimura@inria.fr/
authors:
- Keisuke Nishimura
maintainers_involved:
- Valentin Schneider
current_version: v1
patch_series:
- version: v1
  msgid: <20261204145254.145557-1-keisuke.nishimura@inria.fr>
  date: '2026-12-04'
  summary: sd_share_id 取值优先级改为 cluster 首 CPU → SMT 首 CPU → 自身 CPU ID，修复 cluster id
    冲突与 SMT-only L2 误判
  review_outcome: 12-04 发出时暂无 review；12-07 Valentin Schneider 回复 LGTM，并提出 degeneration
    前计算 sd_share_id 的可选思路；无 v2
upstream_commit: null
fixes_commit: b95303e0aeaf
merged_branch: null
merge_assessment:
  likelihood: high
  blocking_issues: []
  next_action: 等待 sched/topology 维护者收取；作者可回应 Valentin 的 pre-degeneration 计算建议并在要求时发
    v2
contribution_opportunities:
- kind: testing
  description: 在 QEMU 构造 cluster/无 cluster 混合与 SMT-only L2 拓扑验证 sd_share_id 与 cpus_share_resources()
    行为
- kind: review
  description: 评估在 degeneration 前计算 sd_share_id 的方案与当前 lowest_flag_domain 实现的等价性
- kind: discussion
  description: 回应 Valentin 的 topology generator 询问或补充 cluster 拓扑描述
generated_at: '2026-12-07T23:59:00+08:00'
source_email_count: 1
related_articles:
- sched-20261204-012
tags:
- topology
- hyperthreading
title: 'sched/topology: Fix sd_share_id of CPUs without a cluster domain'
layout: article
---

## TL;DR

本文为增量更新，完整脉络见下。

- <a class="article-ref" href="/lkm/2026/12/04/sched-20261204-012-sched-topology-fix-sd-share-id-of-cpus-without-a-cluster-dom.html">sched-20261204-012</a>：Keisuke Nishimura（INRIA）修 `sd_share_id` 的两个分配错误：当某 CPU 没有 cluster domain 时，id 回退到 LLC 的第一个 CPU，导致 ① 与同 LLC 内某个 cluster 的 id 撞车（CPU 被 isolated/offline 时触发），② 在没有 cluster domain（cluster 退化为 SMT domain）的混合拓扑上让不共享 L2 的 CPU 判定为共享资源（如 Alder Lake）。修法是按「cluster 首 CPU → SMT 首 CPU → 自身 CPU」选 id。带 `Fixes: b95303e0aeaf ("sched: Add cpus_share_resources API")`；作者注明第二类改动可能影响 `select_idle_sibling()` 的选核结果但无 Alder Lake 机器、未测性能，当日零 review。
- sched-20261207（今天）：**Valentin Schneider 给出 review**——认为「不让 CLUSTER domain degeneration」未必有用/不现实，但提出可以先在 degeneration 前计算 `sd_share_id`（此前也多次思考过 pre-degeneration 计算 topology 信息），并分享自己维护的 QEMU topology 仓库 `https://github.com/valschneider/numacyclopedia`；最终明确「Anywho, besides pre-degeneration computation musing, this LGTM.」，且理解补丁目标是「CLUSTER 层级以下带 `SD_SHARE_CPUCAPACITY` 的最高 domain」（通常即 SMT，短期内不会变）。补丁方向获认可，尚待在 degeneration 前计算的可选改进与最终收取。

## 背景与问题

（据 Valentin 回复中引用的原始补丁正文）当两个 CPU 有相同 `sd_share_id` 时，应认为它们共享资源；该 id 只由 `cpus_share_resources()` 使用，其调用者先检查 `sched_cluster_active`。若 CPU 没有 cluster domain，原实现把 id 回退为 LLC 中第一个 CPU，存在两个问题：

1. **与现有 cluster 的 id 冲突**：若某 CPU 没有 cluster domain，但同一 LLC 中存在 cluster，其 id 可能等于其中一个 cluster 的 id。示例（CPU 7 isolated/offline）：

```
  CPU                    0   1   2   3   4   5   6   7
  L2 (hardware)         [------][------][------][------]
  cluster domain        [------][------][------]
  LLC domain            [--------------------------]
  sd_share_id (current)  0   0   2   2   4   4   0
  sd_share_id (patch)    0   0   2   2   4   4   6
```

2. **SMT-only L2 误判共享**：若某 CPU 的 L2 cache 只被 SMT siblings 共享，cluster domain 退化为 SMT domain，该 CPU 使用 LLC 第一个 CPU 作为 `sd_share_id`，于是 `cpus_share_resources()` 会对两个不共享 L2 的 CPU 返回 true。示例（如 Alder Lake）：

```
  CPU                    0   1   2   3   4   5   6   7
  L2 (hardware)         [------][------][--------------]
  SMT domain            [------][------]
  cluster domain                        [--------------]
  LLC domain            [------------------------------]
  sd_share_id (current)  0   0   0   0   4   4   4   4
  sd_share_id (patch)    0   0   2   2   4   4   4   4
```

作者说明该问题是在 QEMU 上随机测试发现的，并用 coding agents 辅助编写补丁。

## 技术方案

单补丁（`kernel/sched/topology.c`，`update_top_cache_domain()` 中约 3 行改动 + 注释更新）：

```c
 	sd = lowest_flag_domain(cpu, SD_CLUSTER);
+	if (!sd)
+		sd = lowest_flag_domain(cpu, SD_SHARE_CPUCAPACITY);
+
 	if (sd)
 		id = cpumask_first(sched_domain_span(sd));
 	...
 	/*
-	 * This assignment should be placed after the sd_llc_id as
-	 * we want this id equals to cluster id on cluster machines
-	 * but equals to LLC id on non-Cluster machines.
+	 * The first CPU of the cluster domain, or of the SMT domain
+	 * without one, or the CPU itself.
 	 */
 	per_cpu(sd_share_id, cpu) = id;
```

即 `sd_share_id` 取值优先级改为：① 有 cluster domain 时取 cluster 中第一个 CPU；② 否则有 SMT domain（`SD_SHARE_CPUCAPACITY`）时取 SMT 第一个 CPU；③ 都没有时保持自身 CPU ID（`id` 初值为 `cpu`）。此外补丁删除 `sd_llc` 分支里原先 `id = cpumask_first(sched_domain_span(sd))` 的初值赋值（不再以 LLC 首 CPU 作为默认 id），并更新 `cpus_share_resources()` 注释为「Whether CPUs are in the same cluster or, without a cluster domain, the same SMT core.」；2 文件共 +7/−6（`kernel/sched/topology.c` 9 行、`kernel/sched/core.c` 4 行注释）。`Fixes: b95303e0aeaf ("sched: Add cpus_share_resources API")`。

作者说明：非 cluster 机器上的 id 也会变化，但 `cpus_share_resources()` 在这些机器上不会被调用，因此不改变行为。

Valentin 的 review 提出一个替代/后续思路：不是阻止 CLUSTER domain degeneration，而是在 degeneration 之前计算 `sd_share_id`（他回忆此前也有过对「pre-degeneration computation of topology stuff」的类似想法，但记不清对应哪个 issue）。他认为当前补丁语义对应「CLUSTER 拓扑层级以下最高、带 `SD_SHARE_CPUCAPACITY` 的 domain」，即通常是 SMT（短期内不会变），因此仍觉得可在 degeneration 前计算会更自然；但总体给出 LGTM。

## 版本演进与当前进展

*current_version: v1（2026-12-04，`<20261204145254.145557-1-keisuke.nishimura@inria.fr>`，单补丁）*。

- 2026-12-04：Keisuke 发出补丁（v1，当日缓存无 review 意见，作者自曝 Alder Lake 类场景缺性能数据）；今日 Valentin 回复完整引用了 patch 正文与 diff。
- **2026-12-07（今天）**：Valentin Schneider 回复 review（msgid `<xhsmh8q21rua4.mognet@vschneid-thinkpadt14sgen2i.remote.csb>`）：赞同修复方向（「this LGTM」），提出 degeneration 前计算 `sd_share_id` 的想法，并询问作者是否有 QEMU topology generator（分享自己的 `https://github.com/valschneider/numacyclopedia`）；未提出必须修改的硬性要求，无 v2。

## Maintainer 意见与讨论焦点

- **Valentin Schneider（sched/topology reviewer）**：认为「not degeneration the CLUSTER domain」不现实/不必要，但提出「computing sd_share_id before degeneration」作为可能的更自然做法（「this isn't the first time I ponder about pre-degeneration computation of topology stuff」）；对补丁本身明确「Anywho, besides pre-degeneration computation musing, this LGTM.」；理解补丁目标是「highest domain with SD_SHARE_CPUCAPACITY below the CLUSTER topology level」（通常就是 SMT，短期不会变），并再次表达对 pre-degeneration 计算的兴趣。
- **Keisuke Nishimura（作者）**：本日缓存未见对 pre-degeneration 建议的回复；作者此前说明问题由 QEMU 随机测试发现、借助 coding agents 写补丁。
- 无 NAK；遗留讨论仅为「是否应在 degeneration 前计算 topology 信息」的设计 musing，不构成对当前补丁的阻塞。

## 合入评估

*likelihood=high*。Valentin 明确 LGTM 且未提硬性修改要求；修复两个具体 `sd_share_id` 错误（cluster id 冲突、SMT-only L2 被误判为共享），逻辑清晰、影响面限定于 `cpus_share_resources()` 调用者。*blocking_issues*：无硬阻塞；可选讨论为 Valentin 的 pre-degeneration 计算思路是否需要作为后续重构。*next_action*：等待 sched/topology 维护者收取；作者可回应 pre-degeneration 建议（说明当前方案或是否重做），并在被要求时发 v2。

## 效果评估

正确性修复，无性能数据。补丁修正后的 `sd_share_id` 示例见「背景与问题」：CPU 7（无 cluster）从 0 改为 6；Alder Lake 示例中 CPU 2/3 从 0 改为 2，使 `cpus_share_resources()` 只在真正共享 L2 的 CPU 间返回 true。邮件未给出性能或测试量化数字。

## 我可以参与的点

- **testing**：在 QEMU 构造含 cluster/无 cluster 混合与 SMT-only L2 的拓扑（可参考 Valentin 分享的 topology 描述），验证 `sd_share_id` 与 `cpus_share_resources()` 返回值在补丁前后符合预期，特别覆盖 hotplug/isolated CPU 场景。
- **review**：评估 Valentin 提出的 pre-degeneration 计算 `sd_share_id` 方案：是否能在 `update_top_cache_domain()` 更早阶段完成并避免依赖退化后的 `lowest_flag_domain()`，以及两种实现的所有调用点等价性。
- **discussion**：回应 Valentin 关于 QEMU topology generator 的问题，或补充可复用的 cluster 拓扑描述到 `numacyclopedia`。

## 参考链接

- 原始补丁（被 Valentin 回复引用）: https://lore.kernel.org/all/20261204145254.145557-1-keisuke.nishimura@inria.fr/
- Valentin Schneider 回复（今天）: https://lore.kernel.org/all/xhsmh8q21rua4.mognet@vschneid-thinkpadt14sgen2i.remote.csb/
- QEMU topology 仓库（Valentin 分享）: https://github.com/valschneider/numacyclopedia
- tip-bot commit / stable backport: 未获取到
