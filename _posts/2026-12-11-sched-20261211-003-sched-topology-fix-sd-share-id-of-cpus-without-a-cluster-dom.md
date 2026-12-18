---
id: sched-20261211-003
date: '2026-12-11'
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
- Tim Chen
current_version: v2
patch_series:
- version: v1
  msgid: <20261204145254.145557-1-keisuke.nishimura@inria.fr>
  date: '2026-12-04'
  summary: sd_share_id 改为 cluster 首 CPU → SMT 首 CPU → 自身 CPU 三级回退，不再用 LLC 首 CPU 作默认
  review_outcome: 12-07 Valentin LGTM 并提出 degeneration 前计算思路
- version: v2
  msgid: null
  date: null
  summary: 采纳 Valentin 建议，在 CLUSTER span degeneration 前取 id（patch 原文不在本日缓存）
  review_outcome: 12-11 Tim Chen 指出 sched_cluster_active 置位时序与无 CLUSTER/sd==NULL 默认值缺失
upstream_commit: null
fixes_commit: b95303e0aeaf
merged_branch: null
merge_assessment:
  likelihood: medium
  blocking_issues:
  - sched_cluster_active 置位前 sd_share_id 可能保持 0，任意两 CPU 被判共享资源
  - 无 CLUSTER 层级（整域单 SMT core）与 sd==NULL 时 id stale，需要默认值
  - v2 原文与测试/复现数据未在缓存获取到
  next_action: 作者回应 Tim 的 review，补 span 首 CPU/自身 CPU 默认值并核对 sched_cluster_active 时序后发
    v3
contribution_opportunities:
- kind: testing
  description: QEMU 构造单 root domain、无 CLUSTER、rebuild 与混合拓扑，检查 sd_share_id 与 cpus_share_resources()
- kind: review
  description: 核对 sched_cluster_active 递增/递减时机与 update_top_cache_domain() 调用顺序及默认值
- kind: discussion
  description: 明确无 cluster 但同 LLC 机器上 cpus_share_resources() 的预期语义
generated_at: '2026-12-11T23:59:00+08:00'
source_email_count: 1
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

- <a class="article-ref" href="/lkm/2026/12/04/sched-20261204-012-sched-topology-fix-sd-share-id-of-cpus-without-a-cluster-dom.html">sched-20261204-012</a>：Keisuke Nishimura（INRIA）修 `sd_share_id` 的两个分配错误：当某 CPU 没有 cluster domain 时，id 回退到 LLC 的第一个 CPU，导致 ① 与同 LLC 内某个 cluster 的 id 撞车（CPU 被 isolated/offline 时触发），② 在没有 cluster domain（cluster 退化为 SMT domain）的混合拓扑上让不共享 L2 的 CPU 判定为共享资源（如 Alder Lake）。修法是按「cluster 首 CPU → SMT 首 CPU → 自身 CPU」选 id。带 `Fixes: b95303e0aeaf ("sched: Add cpus_share_resources API")`；作者注明第二类改动可能影响 `select_idle_sibling()` 的选核结果但无 Alder Lake 机器、未测性能，当日零 review。
- <a class="article-ref" href="/lkm/2026/12/07/sched-20261207-020-sched-topology-fix-sd-share-id-of-cpus-without-a-cluster-dom.html">sched-20261207-020</a>：**Valentin Schneider 给出 review**——认为「不让 CLUSTER domain degeneration」未必有用/不现实，但提出可以先在 degeneration 前计算 `sd_share_id`（此前也多次思考过 pre-degeneration 计算 topology 信息），并分享自己维护的 QEMU topology 仓库 `https://github.com/valschneider/numacyclopedia`；最终明确「Anywho, besides pre-degeneration computation musing, this LGTM.」，且理解补丁目标是「CLUSTER 层级以下带 `SD_SHARE_CPUCAPACITY` 的最高 domain」（通常即 SMT，短期内不会变）。补丁方向获认可，尚待在 degeneration 前计算的可选改进与最终收取。
- sched-20261211（今天）：**v2 出现后 Tim Chen 指出两个新问题**。本日缓存仅含 Tim Chen 的 review 回复（其回复对象为 Valentin Schneider 的消息，v2 patch 原文未在缓存中），从回复可知 v2 采纳了「在 CLUSTER span degeneration 之前取 id」。Tim 认为该方向不错，但指出：① `sched_cluster_active` 此时尚未置位——`build_sched_domains()` 要到 `cpu_attach_domain()` 循环之后才递增它，`detach_destroy_domains()` 又在 rebuild 前将其减掉；因此单 root domain 下 `sd_share_id` 可能从未被写入、所有 CPU 保持 0，一旦 key 打开则任意两 CPU 的 `cpus_share_resources()` 都为 true。② 没有 CLUSTER 层级时 id 会保留 stale（整个 root domain 是单个 SMT core 时 `build_sched_domains()` 在第一个 span 等于 cpu_map 的层级就停止；以及 `detach_destroy_domains()` 中 `sd` 为 NULL 时）。Tim 建议补一个默认值：取 sd span 的第一个 CPU，`sd` 为 NULL 时取 CPU 自身。

## 背景与问题

（承接 <a class="article-ref" href="/lkm/2026/12/04/sched-20261204-012-sched-topology-fix-sd-share-id-of-cpus-without-a-cluster-dom.html">sched-20261204-012</a> 与 <a class="article-ref" href="/lkm/2026/12/07/sched-20261207-020-sched-topology-fix-sd-share-id-of-cpus-without-a-cluster-dom.html">sched-20261207-020</a>）

当两个 CPU 有相同 `sd_share_id` 时，应认为它们共享资源；该 id 只由 `cpus_share_resources()` 使用，其调用者先检查 `sched_cluster_active`。若 CPU 没有 cluster domain，原实现把 id 回退为 LLC 中第一个 CPU，存在两个问题：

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

作者说明该问题是在 QEMU 上随机测试发现的，并用 coding agents 辅助编写补丁。今天 Tim Chen 的 review 又指出 v2 新方案在 `sched_cluster_active` 时序与「无 CLUSTER 层级 / `sd == NULL`」路径上的新遗漏（见 TL;DR 与下文）。

## 技术方案

（承接 <a class="article-ref" href="/lkm/2026/12/04/sched-20261204-012-sched-topology-fix-sd-share-id-of-cpus-without-a-cluster-dom.html">sched-20261204-012</a> 与 <a class="article-ref" href="/lkm/2026/12/07/sched-20261207-020-sched-topology-fix-sd-share-id-of-cpus-without-a-cluster-dom.html">sched-20261207-020</a>）

v1 单补丁（`kernel/sched/topology.c`，`update_top_cache_domain()` 中约 3 行改动 + 注释更新）：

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

作者说明：非 cluster 机器上的 id 也会变化，但 `cpus_share_resources()` 在这些机器上不会被调用，因此不改变行为。Valentin 在 12-07 review 中提出可选替代/后续思路：不阻止 CLUSTER domain degeneration，而是在 degeneration 之前计算 `sd_share_id`。

**今天 Tim Chen 的 review（v2）**：v2 patch 原文未在缓存中，Tim 仅确认「Taking the id from CLUSTER span before degeneration is nice.」并指出代码时序/默认值问题：

- `sched_cluster_active` 不是在此处设置：`build_sched_domains()` 在 `cpu_attach_domain()` 循环之后才递增，`detach_destroy_domains()` 在 rebuild 之前递减。结果如下：若只有一个 root domain，`sd_share_id` 永不写入、所有 CPU 保持 0，`cpus_share_resources()` 在 key 启用后对任意两 CPU 都返回 true；
- 没有 CLUSTER 层级时 id 也会 stale：整个 root domain 就是一个 SMT core 时 `build_sched_domains()` 在第一个 span == `cpu_map` 的层级停止；`detach_destroy_domains()` 中 `sd` 也可能为 NULL；
- 建议加默认值：`sd` span 的第一个 CPU，`sd == NULL` 时用 CPU 自身。

## 版本演进与当前进展

*current_version: v2（具体 patch 邮件与 msgid 未在 2026-12-11 缓存中获取到；12-04 为 v1，12-07 有 Valentin review，12-11 Tim Chen 对 v2 给出 review）*。

- 2026-12-04：Keisuke 发出 v1（`<20261204145254.145557-1-keisuke.nishimura@inria.fr>`，单补丁）。
- 2026-12-07：Valentin Schneider 回复 LGTM，提出 degeneration 前计算 `sd_share_id` 的思路（`<xhsmh8q21rua4.mognet@vschneid-thinkpadt14sgen2i.remote.csb>`）。
- **2026-12-11（今天）**：Tim Chen 回复 v2（其消息 `in_reply_to` 为 Valentin 的消息 `<xhsmhik12nm2l.mognet@vschneid-thinkpadt14sgen2i.remote.csb>`），承认「Taking the id from CLUSTER span before degeneration is nice」，但报告 `sched_cluster_active` 置位时机与无 CLUSTER / `sd == NULL` 默认值问题；本日缓存未见作者回复或 v3。

## Maintainer 意见与讨论焦点

- **Valentin Schneider（sched/topology reviewer，12-07）**：方向认可（LGTM），提出 degeneration 前计算 `sd_share_id` 的想法，并分享 QEMU topology 仓库；不构成阻塞。
- **Tim Chen（Intel，今天）**：认可 v2 在 CLUSTER span degeneration 前取 id 的改法，但指出 `sched_cluster_active` 在 `build_sched_domains()`/`detach_destroy_domains()` 中的设置时序导致单 root domain 下 id 可能永不写入（全 0 → `cpus_share_resources()` 对任意两 CPU 为 true），且无 CLUSTER 层级或 `sd == NULL` 时 id stale，建议补 span 首 CPU / 自身 CPU 默认值。这是本日主要的阻塞性反馈。
- **Keisuke Nishimura（作者）**：本日缓存未见对 Tim 意见的回复；v2 原文不在缓存。
- 无 NAK；焦点从「是否 pre-degeneration 计算」转为「新方案下的默认值与 `sched_cluster_active` 时序」。

## 合入评估

*likelihood=medium*。v2 采纳了 Valentin 的 pre-degeneration 方向，但 Tim Chen 指出了两个具体的正确性缺口：`sched_cluster_active` 置位前 `sd_share_id` 可能保持 0（使任意两 CPU 被判共享资源），以及无 CLUSTER 层级/`sd == NULL` 时 id stale；需作者补默认值与确认调用时序后才能合入。*blocking_issues*：① `sd_share_id` 写入与 `sched_cluster_active` 递增/递减的时序（单 root domain 场景）；② 无 CLUSTER 层级（整体为单 SMT core）与 `detach_destroy_domains()` 中 `sd == NULL` 的默认值；③ v2 原文与 selftest/复现数据未在缓存中获取到；④ Valentin 提出的 pre-degeneration 计算是否还有其他调用点影响。*next_action*：作者回应 Tim 的 review，加入「span 首 CPU / 自身 CPU」默认值并核对 `sched_cluster_active` 时序后发 v3；维护者评审收取。

## 效果评估

无性能数据（v1 作者明确未在 Alder Lake 上测试；今天无新数据）。正确性方面，v1 的修正在图中把 CPU 7 的 id 由 0 改为 6、CPU 2/3 由 0 改为 2，使 `cpus_share_resources()` 只在真正共享 L2 的 CPU 间返回 true；但今天 Tim 指出 v2 在单 root domain 场景可能让所有 CPU 的 `sd_share_id` 保持 0，反而使任意两 CPU 都被判共享资源，需修正后才具备预期效果。邮件未给出性能或测试量化数字。

## 我可以参与的点

- **testing**：在 QEMU 构造单 root domain、无 CLUSTER 层级（整域为单 SMT core）、`detach_destroy_domains()` rebuild 以及 cluster/无 cluster 混合拓扑，打印 `sd_share_id` 数组与 `cpus_share_resources()` 返回值，验证 Tim 指出的「全 0」与 stale 场景在 v3 修复后符合预期。
- **review**：核对 `sched_cluster_active` 的递增/递减时机与 `update_top_cache_domain()` 的调用顺序，确认默认值（span 首 CPU / 自身 CPU）在 `sd == NULL` 与单 tick 重建路径都正确。
- **discussion**：在列表上补充「无 cluster 但同 LLC」机器上 `cpus_share_resources()` 的预期语义，并帮助整理该场景的测试矩阵。

## 参考链接

- v1 补丁: https://lore.kernel.org/all/20261204145254.145557-1-keisuke.nishimura@inria.fr/
- Valentin Schneider review（12-07）: https://lore.kernel.org/all/xhsmh8q21rua4.mognet@vschneid-thinkpadt14sgen2i.remote.csb/
- Tim Chen 对 v2 的 review（今天）: https://lore.kernel.org/all/18ae59995c5c22b1751c639401ad3d19bdc5b682.camel@linux.intel.com/
- QEMU topology 仓库（Valentin 分享）: https://github.com/valschneider/numacyclopedia
- v2 patch 原文 / msgid: 未获取到（不在本日缓存）
- tip-bot commit / stable backport: 未获取到
