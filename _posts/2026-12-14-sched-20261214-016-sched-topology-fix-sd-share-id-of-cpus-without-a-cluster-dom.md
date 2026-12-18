---
id: sched-20261214-016
date: '2026-12-14'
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
- Tim Chen
current_version: v2
patch_series:
- version: v1
  msgid: <20261204145254.145557-1-keisuke.nishimura@inria.fr>
  date: '2026-12-04'
  summary: 单补丁：sd_share_id 按 cluster 首 CPU → SMT 首 CPU → 自身 CPU 取值，删 LLC 首 CPU 默认；Fixes
    b95303e0aeaf
  review_outcome: Valentin 认为方向 LGTM，提出可选在 CLUSTER degeneration 前计算；Tim 后指出 v2 时序与默认值问题
- version: v2
  msgid: null
  date: '2026-12-10'
  summary: 采纳在 CLUSTER span degeneration 之前取 id；v2 patch 原文未在今日缓存中
  review_outcome: 12-11 Tim Chen 指出 sched_cluster_active 时序与无 CLUSTER/sd==NULL stale
    两问；12-14 Valentin 承认看漏该部分、认为改时机不值得，表态支持把计算放在 update_top_cache_domain()
upstream_commit: null
fixes_commit: b95303e0aeaf
merged_branch: null
merge_assessment:
  likelihood: medium
  blocking_issues:
  - sched_cluster_active 时序导致单 root domain 下 sd_share_id 可能恒为 0
  - 无 CLUSTER 层级与 sd == NULL 路径的 stale id 默认值缺失
  - 计算位置最终定夺（update_top_cache_domain vs degeneration 前）
  next_action: 作者按 Tim/Valentin 反馈发 v3（补默认值、处理时序、放回 update_top_cache_domain），请 Valentin
    最终 review 后收取
contribution_opportunities:
- kind: testing
  description: 在 Alder Lake 类混合拓扑真机验证 sd_share_id/cpus_share_resources/select_idle_sibling
    行为
- kind: review
  description: 检查 sched_cluster_active 递增/递减时序与默认 id 写入交互，确认单 root domain 不再全 0
- kind: review
  description: 审 v3 默认值逻辑在 hotplug/offline/isolcpus/detach_destroy_domains 路径的覆盖
- kind: discussion
  description: 推动就 update_top_cache_domain() 放置达成共识并收敛 v3
generated_at: '2026-12-14T23:59:00+08:00'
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

- <a class="article-ref" href="/lkm/2026/12/04/sched-20261204-012-sched-topology-fix-sd-share-id-of-cpus-without-a-cluster-dom.html">sched-20261204-012</a>：Keisuke Nishimura（INRIA）修 `sd_share_id` 的两个分配错误：当某 CPU 没有 cluster domain 时，id 回退到 LLC 的第一个 CPU，导致 ① 与同 LLC 内某个 cluster 的 id 撞车（CPU 被 isolated/offline 时触发），② 在没有 cluster domain（cluster 退化为 SMT domain）的混合拓扑上让不共享 L2 的 CPU 判定为共享资源（如 Alder Lake）。修法是按「cluster 首 CPU → SMT 首 CPU → 自身 CPU」选 id。带 `Fixes: b95303e0aeaf ("sched: Add cpus_share_resources API")`；作者注明第二类改动可能影响 `select_idle_sibling()` 的选核结果但无 Alder Lake 机器、未测性能，当日零 review。
- <a class="article-ref" href="/lkm/2026/12/07/sched-20261207-020-sched-topology-fix-sd-share-id-of-cpus-without-a-cluster-dom.html">sched-20261207-020</a>：**Valentin Schneider 给出 review**——认为「不让 CLUSTER domain degeneration」未必有用/不现实，但提出可以先在 degeneration 前计算 `sd_share_id`（此前也多次思考过 pre-degeneration 计算 topology 信息），并分享自己维护的 QEMU topology 仓库 `https://github.com/valschneider/numacyclopedia`；最终明确「Anywho, besides pre-degeneration computation musing, this LGTM.」，且理解补丁目标是「CLUSTER 层级以下带 `SD_SHARE_CPUCAPACITY` 的最高 domain」（通常即 SMT，短期内不会变）。补丁方向获认可，尚待在 degeneration 前计算的可选改进与最终收取。
- <a class="article-ref" href="/lkm/2026/12/11/sched-20261211-003-sched-topology-fix-sd-share-id-of-cpus-without-a-cluster-dom.html">sched-20261211-003</a>：**v2 出现后 Tim Chen 指出两个新问题**。本日缓存仅含 Tim Chen 的 review 回复（v2 patch 原文未在缓存中），从回复可知 v2 采纳了「在 CLUSTER span degeneration 之前取 id」。Tim 认为该方向不错，但指出：① `sched_cluster_active` 此时尚未置位——`build_sched_domains()` 要到 `cpu_attach_domain()` 循环之后才递增它，`detach_destroy_domains()` 又在 rebuild 前将其减掉；因此单 root domain 下 `sd_share_id` 可能从未被写入、所有 CPU 保持 0，一旦 key 打开则任意两 CPU 的 `cpus_share_resources()` 都为 true。② 没有 CLUSTER 层级时 id 会保留 stale（整个 root domain 是单个 SMT core 时 `build_sched_domains()` 在第一个 span 等于 `cpu_map` 的层级就停止；以及 `detach_destroy_domains()` 中 `sd` 为 NULL 时）。Tim 建议补一个默认值：取 sd span 的第一个 CPU，`sd` 为 NULL 时取 CPU 自身。
- sched-20261214（今天）：**Valentin Schneider 回应 Tim Chen，承认此前看漏并在 `update_top_cache_domain()` 放置问题上表态**——「Ah damn, I glanced over that part too quickly.」他表示那部分可以改，但个人认为「not worth the hassle」并为此前的噪音致歉；同时称 Tim 的反馈「is another vote for having this in update_top_cache_domain() then」（又为把该计算放在 `update_top_cache_domain()` 里增加了一票）。本日作者 Keisuke 无回复，无 v3。

## 背景与问题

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

作者说明该问题是在 QEMU 上随机测试发现的，并用 coding agents 辅助编写补丁；测试在 QEMU 上进行、无 Alder Lake 真机性能数据。12-11 Tim Chen 的 review 指出 v2 新方案在 `sched_cluster_active` 时序与「无 CLUSTER 层级 / `sd == NULL`」路径上的新遗漏；今天 Valentin 承认此前对该部分看得太快，并表态修改时序/位置「not worth the hassle」、支持把计算放在 `update_top_cache_domain()`。

## 技术方案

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

即 `sd_share_id` 取值优先级改为：① 有 cluster domain 时取 cluster 中第一个 CPU；② 否则有 SMT domain（`SD_SHARE_CPUCAPACITY`）时取 SMT 第一个 CPU；③ 都没有时保持自身 CPU ID（`id` 初值为 `cpu`）。此外补丁删除 `sd_llc` 分支里原先 `id = cpumask_first(sched_domain_span(sd))` 的初值赋值（不再以 LLC 首 CPU 作为默认 id），并更新 `cpus_share_resources()` 注释为「Whether CPUs are in the same cluster or, without a cluster domain, the same SMT core.」；2 文件共 +7/−6（`kernel/sched/topology.c` 9 行、`kernel/sched/core.c` 4 行注释）。`Fixes: b95303e0aeaf ("sched: Add cpus_share_resources API")`。作者说明：非 cluster 机器上的 id 也会变化，但 `cpus_share_resources()` 在这些机器上不会被调用，因此不改变行为。Valentin 在 12-07 review 中提出可选替代/后续思路：不阻止 CLUSTER domain degeneration，而是在 degeneration 之前计算 `sd_share_id`。

**v2 与 12-11 Tim Chen 的 review**（v2 patch 原文未在缓存中）：v2 采纳「在 CLUSTER span degeneration 之前取 id」。Tim 确认「Taking the id from CLUSTER span before degeneration is nice.」但指出：

- `sched_cluster_active` 不是在此处设置：`build_sched_domains()` 在 `cpu_attach_domain()` 循环之后才递增，`detach_destroy_domains()` 在 rebuild 之前递减。结果：若只有一个 root domain，`sd_share_id` 永不写入、所有 CPU 保持 0，`cpus_share_resources()` 在 key 启用后对任意两 CPU 都返回 true；
- 没有 CLUSTER 层级时 id 也会 stale：整个 root domain 就是一个 SMT core 时 `build_sched_domains()` 在第一个 span == `cpu_map` 的层级停止；`detach_destroy_domains()` 中 `sd` 也可能为 NULL；
- 建议加默认值：`sd` span 的第一个 CPU，`sd == NULL` 时用 CPU 自身。

**今天 Valentin 的回应**：Valentin 对 Tim 的回复中承认自己此前「glanced over that part too quickly」，表示那部分「could be changed but IMO not worth the hassle」，为噪音致歉，并称「And that's another vote for having this in `update_top_cache_domain()` then.」——即他倾向把 `sd_share_id` 的计算保留/放回 `update_top_cache_domain()`（与 patch 的位置一致），而不是为 degeneration 时序再引入额外改动。列表尚未显示作者据此调整 v2 的具体方案。

## 版本演进与当前进展

*current_version: v2（2026-12-10 前后，msgid 未在今日缓存中获取到；v1 为 `<20261204145254.145557-1-keisuke.nishimura@inria.fr>`）*。

- v1（2026-12-04）：单补丁，改 `sd_share_id` 回退逻辑为 cluster → SMT → self；`Fixes: b95303e0aeaf`；无 review。
- v2（2026-12-10/11 时间段）：采纳 Valentin 的「degeneration 前取 id」思路重发；12-11 Tim Chen 指出 `sched_cluster_active` 时序与无 CLUSTER/`sd == NULL` 的 stale 默认值两问。
- **2026-12-14（今天）**：Valentin 回复 Tim，承认此前看漏该部分、认为修改「not worth the hassle」并致歉，同时表态支持把该计算放在 `update_top_cache_domain()`（「another vote」）；无 v3、无作者回复。

## Maintainer 意见与讨论焦点

- **Valentin Schneider（sched/topology 维护者）**：12-07 已表示补丁方向 LGTM，仅把「在 degeneration 前计算」作为可选改进；今天对 Tim 的新发现回应——承认自己此前看得太快（「Ah damn, I glanced over that part too quickly」），认为那部分虽然可以改但「IMO not worth the hassle」，为此前的噪音道歉；并称 Tim 的反馈是「another vote for having this in `update_top_cache_domain()` then」，倾向把 `sd_share_id` 计算放在 `update_top_cache_domain()` 中（即认同 patch 在 `update_top_cache_domain()` 里做而不是另找位置）。
- **Tim Chen（Intel，社区 reviewer）**：12-11 指出 v2 的两个问题——`sched_cluster_active` 在 `build_sched_domains()`/`detach_destroy_domains()` 的时序会让单 root domain 下 `sd_share_id` 从未写入（全 0，`cpus_share_resources()` 对任意两 CPU 都为 true）；以及无 CLUSTER 层级/`sd == NULL` 时 id stale，建议补默认值（sd span 首 CPU，sd 为 NULL 用自身 CPU）。今日无 Tim 后续回复。
- **Keisuke Nishimura（作者）**：本日缓存无回复；需根据 Tim 的两点与 Valentin 的 `update_top_cache_domain()` 表态整理 v3。
- 无 NAK；未决焦点：① `sched_cluster_active` 时序导致单 root domain 下 id 未写入的修法（默认值/写入时机）；② 无 CLUSTER 或 `sd == NULL` 时的默认 id（sd span 首 CPU / CPU 自身）如何实现；③ Valentin 与 Tim 均倾向保留在 `update_top_cache_domain()` 计算，是否意味着撤回 v2 的 degeneration 前计算改动、回到 v1 位置并加默认值。

## 合入评估

*likelihood=medium*。补丁方向获 sched/topology 维护者 Valentin Schneider 的 LGTM 与 Tim Chen 的认可（「Taking the id from CLUSTER span before degeneration is nice」），问题（id 撞车与 SMT-only L2 误判共享）清晰且有 QEMU 复现；但 v2 引入的新位置/时机被 Tim 指出 `sched_cluster_active` 时序与无 CLUSTER 默认值两个实质漏洞，尚未修复，而 Valentin 今天又倾向把计算放回 `update_top_cache_domain()`（等同于对 patch 位置再做调整）。需要作者发 v3 定稿；缺少 Alder Lake 真机性能验证但目前不影响正确性判断。*blocking_issues*：① `sched_cluster_active` 时序导致单 root domain 下 `sd_share_id` 可能恒为 0；② 无 CLUSTER 层级与 `sd == NULL` 路径的 stale id 默认值缺失；③ 计算位置最终定夺（`update_top_cache_domain()` vs degeneration 前）。*next_action*：Keisuke 按 Tim/Valentin 的反馈发 v3（补默认值、处理 `sched_cluster_active` 时序、把计算放回 `update_top_cache_domain()`），并请 Valentin 给出最终 Reviewed-by/Ack 后收取。

## 效果评估

今日无新增性能数据。此前作者说明：问题在 QEMU 上随机测试发现；改动可能影响 `select_idle_sibling()` 的选核结果（第二类，无 cluster domain 的 SMT-only L2 拓扑），但没有 Alder Lake 真机、未测性能，属未验证的行为修正；第二类问题在 `cpus_share_resources()` 仅在 `sched_cluster_active` key 启用时才被调用（非 cluster 机器上不调用），故非 cluster 机器行为不变。今日 Valentin/Tim 的讨论为代码时序分析，无新数字。

## 我可以参与的点

- **testing**：在 Alder Lake 类混合拓扑（SMT-only L2 + 另一侧带 cluster domain）真机上验证 v1/v2/v3 的 `sd_share_id`、`cpus_share_resources()` 与 `select_idle_sibling()` 选核结果，补充作者缺失的性能/行为数据。
- **review**：检查 `sched_cluster_active` 的递增/递减时序（`build_sched_domains()` 的 `cpu_attach_domain()` 循环后、`detach_destroy_domains()`）与 `update_top_cache_domain()` 中写入默认 id 的交互，确认单 root domain 场景不再出现全 0 id。
- **review**：审 v3 的默认值逻辑（sd span 首 CPU / sd 为 NULL 用 CPU 自身）是否在 CPU hotplug、offline、isolcpus、`detach_destroy_domains()` 路径都能覆盖且不漏写。
- **discussion**：在列表明确「计算放在 `update_top_cache_domain()`」的共识（Valentin 与 Tim 均倾向），推动作者收敛 v3 而不是继续争论 degeneration 前计算。

## 参考链接

- Valentin Schneider 回应 Tim Chen（今天）: https://lore.kernel.org/all/xhsmha4m7opk1.mognet@vschneid-thinkpadt14sgen2i.remote.csb/
- Tim Chen 对 v2 的两点 review（12-11）: https://lore.kernel.org/all/18ae59995c5c22b1751c639401ad3d19bdc5b682.camel@linux.intel.com/
- v1 patch（12-04）: https://lore.kernel.org/all/20261204145254.145557-1-keisuke.nishimura@inria.fr/
- tip-bot commit / stable backport: 未获取到
