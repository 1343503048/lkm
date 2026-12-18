---
id: sched-20261217-024
date: '2026-12-17'
subject: 'sched/topology: Fix sd_share_id of CPUs without a cluster domain'
subsystem: sched
type: fix
status: under_review
severity: low
thread_root_msgid: <20261214164220.533352-1-keisuke.nishimura@inria.fr>
lore_url: https://lore.kernel.org/all/xhsmh7bh8no5u.mognet@vschneid-thinkpadt14sgen2i.remote.csb/
authors:
- Keisuke Nishimura
maintainers_involved:
- Valentin Schneider
current_version: v3
patch_series:
- version: v1
  msgid: <20261204145254.145557-1-keisuke.nishimura@inria.fr>
  date: '2026-12-04'
  summary: sd_share_id 取值改为 cluster 首 CPU → SMT 首 CPU → 自身 CPU，去掉 LLC 首 CPU 回退
  review_outcome: 零 review；后 Valentin 给 LGTM 并建议 degeneration 前计算
- version: v2
  msgid: null
  date: '2026-12-10'
  summary: 按 Valentin 思路在 CLUSTER span degeneration 前取 id（原文未在缓存中获取到）
  review_outcome: Tim Chen 指出 sched_cluster_active 时序与无 CLUSTER/sd==NULL 默认值问题
- version: v3
  msgid: <20261214164220.533352-1-keisuke.nishimura@inria.fr>
  date: '2026-12-14'
  summary: v3 单补丁（原文未在今日缓存中获取到），应已处理 v2 评审意见
  review_outcome: Valentin Schneider 给 Reviewed-by
upstream_commit: null
fixes_commit: b95303e0aeaf
merged_branch: null
merge_assessment:
  likelihood: high
  blocking_issues:
  - v3 原文未在今日缓存，需确认 Tim Chen 的 sched_cluster_active 时序与默认值两点已修正
  - 需 sched 维护者收取
  next_action: 等待维护者收取；确认 v3 修复后评估是否回 stable
contribution_opportunities:
- kind: testing
  description: 在 Alder Lake 类混合拓扑与 isolated/offline CPU 的 QEMU 拓扑验证 sd_share_id 与
    cpus_share_resources 行为
- kind: review
  description: 核对 v3 对单 root domain/单 SMT root domain/sd==NULL 默认值与时序的处理
- kind: testing
  description: CPU hotplug/isolated 反复重建 sched domain 检查 sd_share_id 无 stale 残留
generated_at: '2026-12-17T23:59:00+08:00'
source_email_count: 1
related_articles:
- sched-20261204-012
- sched-20261207-020
- sched-20261211-003
tags:
- topology
- hyperthreading
title: 'sched/topology: Fix sd_share_id of CPUs without a cluster domain'
layout: article
---

## TL;DR
本文为增量更新，完整脉络见下。

- <a class="article-ref" href="/lkm/2026/12/04/sched-20261204-012-sched-topology-fix-sd-share-id-of-cpus-without-a-cluster-dom.html">sched-20261204-012</a>：Keisuke Nishimura（INRIA）修 `sd_share_id` 的两个分配错误：当某 CPU 没有 cluster domain 时，id 回退到 LLC 的第一个 CPU，导致 ① 与同 LLC 内某个 cluster 的 id 撞车（CPU 被 isolated/offline 时触发），② 在没有 cluster domain（cluster 退化为 SMT domain）的混合拓扑上让不共享 L2 的 CPU 判定为共享资源（如 Alder Lake）。修法是按「cluster 首 CPU → SMT 首 CPU → 自身 CPU」选 id。带 `Fixes: b95303e0aeaf ("sched: Add cpus_share_resources API")`；当日零 review。
- <a class="article-ref" href="/lkm/2026/12/07/sched-20261207-020-sched-topology-fix-sd-share-id-of-cpus-without-a-cluster-dom.html">sched-20261207-020</a>：**Valentin Schneider 给出 review**——认为「不让 CLUSTER domain degeneration」未必有用/不现实，但提出可以先在 degeneration 前计算 `sd_share_id`；最终明确「Anywho, besides pre-degeneration computation musing, this LGTM.」，并分享 QEMU topology 仓库 `https://github.com/valschneider/numacyclopedia`。
- <a class="article-ref" href="/lkm/2026/12/11/sched-20261211-003-sched-topology-fix-sd-share-id-of-cpus-without-a-cluster-dom.html">sched-20261211-003</a>：**v2 出现后 Tim Chen 指出两个新问题**：① `sched_cluster_active` 此时尚未置位（`build_sched_domains()` 要到 `cpu_attach_domain()` 循环后才递增它，`detach_destroy_domains()` 在 rebuild 前递减），单 root domain 下 `sd_share_id` 可能从未被写入、所有 CPU 保持 0，key 打开后任意两 CPU 的 `cpus_share_resources()` 都为 true；② 没有 CLUSTER 层级时 id 会保留 stale（整个 root domain 是单个 SMT core 时、以及 `detach_destroy_domains()` 中 `sd` 为 NULL 时），建议补默认值：取 sd span 的第一个 CPU，`sd` 为 NULL 时取 CPU 自身。
- <a class="article-ref" href="/lkm/2026/12/17/sched-20261217-024-sched-topology-fix-sd-share-id-of-cpus-without-a-cluster-dom.html">sched-20261217-024</a>（今天）：**v3 发出（2026-12-14，`<20261214164220.533352-1-keisuke.nishimura@inria.fr>`），Valentin Schneider 给出 `Reviewed-by: Valentin Schneider <vschneid@redhat.com>`**（`<xhsmh7bh8no5u.mognet@vschneid-thinkpadt14sgen2i.remote.csb>`）。今日缓存无其他讨论，作者未再回复；按此进展该补丁已获核心 reviewer 认可，只待维护者收取。

## 背景与问题
（承接 <a class="article-ref" href="/lkm/2026/12/04/sched-20261204-012-sched-topology-fix-sd-share-id-of-cpus-without-a-cluster-dom.html">sched-20261204-012</a>、<a class="article-ref" href="/lkm/2026/12/07/sched-20261207-020-sched-topology-fix-sd-share-id-of-cpus-without-a-cluster-dom.html">sched-20261207-020</a>、<a class="article-ref" href="/lkm/2026/12/11/sched-20261211-003-sched-topology-fix-sd-share-id-of-cpus-without-a-cluster-dom.html">sched-20261211-003</a>）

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

v2 采纳 Valentin 建议改为在 CLUSTER span degeneration 之前取 id；Tim Chen 因此指出 `sched_cluster_active` 时序与无 CLUSTER/`sd == NULL` 路径的默认值问题。v3 应在 v2 基础上处理这些意见（v3 patch 原文未在今日缓存中获取到，具体如何处理以 v3 作者提交为准）。

## 技术方案
（承接 <a class="article-ref" href="/lkm/2026/12/04/sched-20261204-012-sched-topology-fix-sd-share-id-of-cpus-without-a-cluster-dom.html">sched-20261204-012</a>、<a class="article-ref" href="/lkm/2026/12/07/sched-20261207-020-sched-topology-fix-sd-share-id-of-cpus-without-a-cluster-dom.html">sched-20261207-020</a>、<a class="article-ref" href="/lkm/2026/12/11/sched-20261211-003-sched-topology-fix-sd-share-id-of-cpus-without-a-cluster-dom.html">sched-20261211-003</a>）

v1 单补丁（`kernel/sched/topology.c`，`update_top_cache_domain()` 约 3 行 + 注释）：

```c
 	sd = lowest_flag_domain(cpu, SD_CLUSTER);
+	if (!sd)
+		sd = lowest_flag_domain(cpu, SD_SHARE_CPUCAPACITY);
+
 	if (sd)
 		id = cpumask_first(sched_domain_span(sd));
```

即优先级：① cluster domain 首 CPU；② 无 cluster 时 SMT（`SD_SHARE_CPUCAPACITY`）首 CPU；③ 都无时保持自身 CPU ID；同时删除原先 LLC 分支对 id 的初值赋值，并更新 `cpus_share_resources()` 注释为「Whether CPUs are in the same cluster or, without a cluster domain, the same SMT core.」；2 文件 +7/−6；`Fixes: b95303e0aeaf`。

v2（方向，未在 12-11 缓存中取得原文）：按 Valentin 思路在 CLUSTER span degeneration 前计算 `sd_share_id`。Tim Chen 的评审要求补默认值（span 首 CPU，`sd == NULL` 用自身 CPU）并修正 `sched_cluster_active` 时序导致单 root domain 下 id 未写入的问题。v3（今日获 Valentin `Reviewed-by`，原文未在今日缓存中获取到）应已处理上述反馈；具体 diff 需以 v3 patch 原文为准（未获取到）。

## 版本演进与当前进展
*current_version: v3（2026-12-14，`<20261214164220.533352-1-keisuke.nishimura@inria.fr>`，单补丁）*。

- 2026-12-04：v1 发出（`<20261204145254.145557-1-keisuke.nishimura@inria.fr>`），零 review（<a class="article-ref" href="/lkm/2026/12/04/sched-20261204-012-sched-topology-fix-sd-share-id-of-cpus-without-a-cluster-dom.html">sched-20261204-012</a>）。
- 2026-12-07：Valentin Schneider 回复 LGTM 并提 degeneration 前计算的思路（<a class="article-ref" href="/lkm/2026/12/07/sched-20261207-020-sched-topology-fix-sd-share-id-of-cpus-without-a-cluster-dom.html">sched-20261207-020</a>）。
- 2026-12-11：Tim Chen 对 v2 指出 `sched_cluster_active` 时序与无 CLUSTER/`sd == NULL` 默认值问题（<a class="article-ref" href="/lkm/2026/12/11/sched-20261211-003-sched-topology-fix-sd-share-id-of-cpus-without-a-cluster-dom.html">sched-20261211-003</a>）。
- **2026-12-14/17**：v3 发出并今日进入缓存；Valentin Schneider 今日在 v3 上给出 `Reviewed-by`；无其他回复。

## Maintainer 意见与讨论焦点
- **Valentin Schneider（sched/topology 资深 reviewer）**：12-07 已表示 LGTM 并提出 pre-degeneration 计算思路；**今日在 v3 上直接给 `Reviewed-by`**，表明 v2/v3 的演进达到其预期。
- **Tim Chen（Intel）**：12-11 对 v2 的 `sched_cluster_active` 时序与默认值问题提出阻塞性反馈；今日缓存未见其对 v3 的回复（若 v3 已按其意见修改，可能默认接受但未表态）。
- **Keisuke Nishimura（作者）**：今日缓存未见发言；v3 已提交。
- 无 NAK；无未解决的技术分歧记录（v3 原文不在今日缓存，具体处理需以原文核对）。

## 合入评估
*likelihood=high*。补丁小而针对明确问题、带 `Fixes:`，v3 已获 sched/topology 资深 reviewer Valentin Schneider 的 `Reviewed-by`；此前的阻塞性意见（Tim Chen 的时序/默认值）应在 v3 中处理（据其拿 R-b 判断）。*blocking_issues*：① v3 原文未在今日缓存，需确认 Tim Chen 的两点（`sched_cluster_active` 时序与无 CLUSTER/`sd == NULL` 默认值）确实已修正；② 需 sched 维护者（Peter/Ingo/Vincent）收取；③ Tim Chen 是否对 v3 满意未在今日缓存体现。*next_action*：等待维护者收取；v3 若已覆盖 Tim 意见可直接进入 sched 树，并评估是否回 stable（`Fixes: b95303e0aeaf`）。

## 效果评估
正确性修复，无性能数据。v1 说明两类拓扑误判（id 撞车/不共享 L2 被误判共享）；Valentin 此前指出非 cluster 机器上 id 也会变化但 `cpus_share_resources()` 在这些机器不会调用，不改变行为；无量化测试数字。今日仅有 Valentin `Reviewed-by`。

## 我可以参与的点
- **testing**：在 Alder Lake 等 cluster 退化为 SMT 的混合拓扑、以及含 isolated/offline CPU 的 QEMU 拓扑上验证 `sd_share_id` 与 `cpus_share_resources()` 行为（可结合 Valentin 的 QEMU topology 仓库），确认 v3 在单 root domain 下 id 不会全 0。
- **review**：核对 v3 中 `sched_cluster_active` 时序与默认值处理是否覆盖 Tim Chen 指出的三种情形（单 root domain、整 root domain 单 SMT core、`detach_destroy_domains()` 时 `sd == NULL`）。
- **testing**：在 CPU hotplug/isolated 场景下反复重建 sched domain，检查 `sd_share_id` 无 stale 残留。

## 参考链接
- Valentin Schneider 今日 Reviewed-by: https://lore.kernel.org/all/xhsmh7bh8no5u.mognet@vschneid-thinkpadt14sgen2i.remote.csb/
- v3 补丁（被回复的线程根）: https://lore.kernel.org/all/20261214164220.533352-1-keisuke.nishimura@inria.fr/
- v1 补丁: https://lore.kernel.org/all/20261204145254.145557-1-keisuke.nishimura@inria.fr/
- Valentin 12-07 review: https://lore.kernel.org/all/xhsmh8q21rua4.mognet@vschneid-thinkpadt14sgen2i.remote.csb/
- Tim Chen 12-11 review: 未获取到其邮件 msgid（前文记录于 <a class="article-ref" href="/lkm/2026/12/11/sched-20261211-003-sched-topology-fix-sd-share-id-of-cpus-without-a-cluster-dom.html">sched-20261211-003</a>）
- Valentin 的 QEMU topology 仓库: https://github.com/valschneider/numacyclopedia
- tip-bot commit: 未获取到
- stable backport: 未获取到
