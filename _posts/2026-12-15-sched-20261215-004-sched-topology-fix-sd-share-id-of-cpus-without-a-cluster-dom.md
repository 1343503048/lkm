---
id: sched-20261215-004
date: '2026-12-15'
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
current_version: v3
patch_series:
- version: v1
  msgid: <20261204145254.145557-1-keisuke.nishimura@inria.fr>
  date: '2026-12-04'
  summary: sd_share_id 改为 cluster 首 CPU -> SMT 首 CPU -> 自身 CPU 三级回退，不再用 LLC 首 CPU
    作默认
  review_outcome: 12-07 Valentin LGTM 并提出 degeneration 前计算思路；12-08 Tim 提简化 fallback
- version: v2
  msgid: null
  date: '2026-12-09'
  summary: 按 Tim 建议：无 cluster domain 时 fallback 用 SMT sibling mask 与当前调度域 span 交集首
    CPU；更新 cpus_share_resources() 注释
  review_outcome: Tim 认可、Valentin LGTM 仍有效；12-10/11 Tim 指出 sched_cluster_active 时序与无
    CLUSTER/sd==NULL 的 stale 问题
- version: v3
  msgid: <20261214164220.533352-1-keisuke.nishimura@inria.fr>
  date: '2026-12-15'
  summary: 实现同 v2，在 update_top_cache_domain() 中用 SD_CLUSTER 首 CPU -> base domain span
    ∩ SMT mask 首 CPU -> CPU 自身，补注释说明 SMT fallback 限定在 base domain span 内
  review_outcome: Tim Chen 给 Reviewed-by；作者确认实现未变仅加注释；无其他回复
upstream_commit: null
fixes_commit: b95303e0aeaf
merged_branch: null
merge_assessment:
  likelihood: high
  blocking_issues:
  - 缺 sched 顶层维护者最终收取与 tip/sched/core 落地
  - Alder Lake 等混合拓扑上 select_idle_sibling() 变化缺性能实测（作者无硬件）
  - sd==NULL 与 sched_cluster_active 路径正确性主要靠代码论证，无公开随机拓扑回归结果
  next_action: 等待 sched 维护者评审/收取；在真实混合拓扑上补性能与 cpus_share_resources 回归数据；作者可把随机拓扑测试结果贴上
contribution_opportunities:
- kind: testing
  description: Alder Lake/混合拓扑或 QEMU smp-cache 模拟上对比 v3 前后 cpus_share_resources 与
    select_idle_sibling 并跑 hackbench/schbench
- kind: testing
  description: QEMU 构造单 root domain、无 CLUSTER、SMT 跨分区、isolated/offline 与 rebuild 拓扑核对
    sd_share_id 与 sd==NULL 路径
- kind: review
  description: 核对 rcu_dereference_sched_domain(cpu_rq(cpu)->sd) 的 RCU 上下文、cpu_smt_mask
    边界及 cpumask_first_and 可能返回 nr_cpu_ids 的处理
- kind: discussion
  description: 请维护者确认非 cluster 机器上 cpus_share_resources 始终不被调用（含 sched_ext/模块）以验证
    id 变化不改行为的前提
generated_at: '2026-12-15T23:59:00+08:00'
source_email_count: 3
related_articles:
- sched-20261204-012
- sched-20261207-020
- sched-20261208-004
- sched-20261209-001
- sched-20261210-005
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
- <a class="article-ref" href="/lkm/2026/12/07/sched-20261207-020-sched-topology-fix-sd-share-id-of-cpus-without-a-cluster-dom.html">sched-20261207-020</a>：**Valentin Schneider 给出 review**——认为「不让 CLUSTER domain degeneration」未必有用/不现实，但提出可以先在 degeneration 前计算 `sd_share_id`，并分享自己维护的 QEMU topology 仓库 `https://github.com/valschneider/numacyclopedia`；最终明确「Anywho, besides pre-degeneration computation musing, this LGTM.」，且理解补丁目标是「CLUSTER 层级以下带 `SD_SHARE_CPUCAPACITY` 的最高 domain」（通常即 SMT，短期内不会变）。补丁方向获认可，尚待在 degeneration 前计算的可选改进与最终收取。
- <a class="article-ref" href="/lkm/2026/12/08/sched-20261208-004-sched-topology-fix-sd-share-id-of-cpus-without-a-cluster-dom.html">sched-20261208-004</a>：**作者确认将发 v2 在 domain degeneration 之前计算 `sd_share_id`**，并公开测试拓扑方法（x86 QEMU `smp-cache` 参数 + hotplug；arm64 定制 DTB），计划公开随机拓扑测试脚本；Tim Chen 认为问题有效但提出更简化的 id 赋值方案（直接查 `SD_CLUSTER`，无 cluster 时用 `cpu_smt_mask(cpu)` 首 CPU），无需把 `update_top_cache_domain()` 移到 degeneration 之前；Valentin 随后收回部分意见。
- <a class="article-ref" href="/lkm/2026/12/09/sched-20261209-001-sched-topology-fix-sd-share-id-of-cpus-without-a-cluster-dom.html">sched-20261209-001</a>：**v2 发出**，按 Tim Chen 建议把无 cluster domain 时的 fallback 改为「SMT sibling mask 与当前调度域 span 的交集首 CPU」（`cpumask_first_and(cpu_smt_mask(cpu), sched_domain_span(sd))`），从而在分区拓扑下给出只落在本分区内的 id，并更新 `cpus_share_resources()` 注释；Tim 认可，Valentin LGTM 仍有效，v2 无新 blocker。
- <a class="article-ref" href="/lkm/2026/12/10/sched-20261210-005-sched-topology-fix-sd-share-id-of-cpus-without-a-cluster-dom.html">sched-20261210-005</a> / <a class="article-ref" href="/lkm/2026/12/11/sched-20261211-003-sched-topology-fix-sd-share-id-of-cpus-without-a-cluster-dom.html">sched-20261211-003</a>：v2 讨论中 Tim Chen 指出 `sched_cluster_active` 在 `update_top_cache_domain()` 时尚未置位（`build_sched_domains()` 在 `cpu_attach_domain()` 循环之后才递增、`detach_destroy_domains()` 又在 rebuild 前递减），单 root domain 下 `sd_share_id` 可能从未写入、所有 CPU 保持 0；且无 CLUSTER 层级（整 root domain 是单 SMT core）或 `sd == NULL` 时 id 会 stale，需要默认值（sd span 首 CPU 或 CPU 自身）。
- sched-20261215（今天）：**v3 发出**（`<20261214164220.533352-1-keisuke.nishimura@inria.fr>`）——不再把计算移到 degeneration 之前，而是在 `update_top_cache_domain()` 内按 `SD_CLUSTER` 首 CPU → base domain span（`rq->sd`）与 SMT mask 交集首 CPU → CPU 自身三级回退，并在 v3 注释中说明为何 SMT fallback 限制在 base domain 的 span 内。**作者确认实现与 v2 相同、仅补注释**；**Tim Chen 给出 `Reviewed-by`**；Tim 的 `Suggested-by` 已写入补丁。无新 NAK。

## 背景与问题

（承接 <a class="article-ref" href="/lkm/2026/12/04/sched-20261204-012-sched-topology-fix-sd-share-id-of-cpus-without-a-cluster-dom.html">sched-20261204-012</a> 至 <a class="article-ref" href="/lkm/2026/12/11/sched-20261211-003-sched-topology-fix-sd-share-id-of-cpus-without-a-cluster-dom.html">sched-20261211-003</a>）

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

作者说明该问题是在 QEMU 上随机测试发现的，并用 coding agents 辅助编写补丁。此前 v2 曾采纳「在 CLUSTER span degeneration 之前计算」的方向，但 Tim Chen 指出 `sched_cluster_active` 时序与无 CLUSTER 层级/`sd == NULL` 的 stale 问题（<a class="article-ref" href="/lkm/2026/12/11/sched-20261211-003-sched-topology-fix-sd-share-id-of-cpus-without-a-cluster-dom.html">sched-20261211-003</a>）；今天的 v3 改成在 `update_top_cache_domain()` 中按 cluster → SMT（限制在 base domain span 内）→ 自身 CPU 的回退，从而同时覆盖无 cluster domain、分区拓扑与单 SMT core root domain 场景。

## 技术方案

此前版本的技术内容（来自 <a class="article-ref" href="/lkm/2026/12/04/sched-20261204-012-sched-topology-fix-sd-share-id-of-cpus-without-a-cluster-dom.html">sched-20261204-012</a>、<a class="article-ref" href="/lkm/2026/12/07/sched-20261207-020-sched-topology-fix-sd-share-id-of-cpus-without-a-cluster-dom.html">sched-20261207-020</a>、<a class="article-ref" href="/lkm/2026/12/08/sched-20261208-004-sched-topology-fix-sd-share-id-of-cpus-without-a-cluster-dom.html">sched-20261208-004</a>、<a class="article-ref" href="/lkm/2026/12/09/sched-20261209-001-sched-topology-fix-sd-share-id-of-cpus-without-a-cluster-dom.html">sched-20261209-001</a>、<a class="article-ref" href="/lkm/2026/12/10/sched-20261210-005-sched-topology-fix-sd-share-id-of-cpus-without-a-cluster-dom.html">sched-20261210-005</a>、<a class="article-ref" href="/lkm/2026/12/11/sched-20261211-003-sched-topology-fix-sd-share-id-of-cpus-without-a-cluster-dom.html">sched-20261211-003</a>）：

- **v1**：在 `update_top_cache_domain()` 中把 `sd_share_id` 取值改为「cluster domain 首 CPU → SMT domain（`SD_SHARE_CPUCAPACITY`）首 CPU → 自身 CPU」三级回退；删除 `sd_llc` 分支里原先 `id = cpumask_first(sched_domain_span(sd))` 的默认赋值（不再以 LLC 首 CPU 作默认 id），并更新 `cpus_share_resources()` 注释为「Whether CPUs are in the same cluster or, without a cluster domain, the same SMT core.」；2 文件 +7/−6（`kernel/sched/topology.c` 9 行、`kernel/sched/core.c` 4 行注释）。
- **v2**（按 Tim Chen 建议）：无 cluster domain 时 fallback 改为 `cpumask_first_and(cpu_smt_mask(cpu), sched_domain_span(sd))`，在分区拓扑下给出只落在本分区内的 id，并补对应注释；曾讨论过在 CLUSTER span degeneration 之前计算的方案（Valentin 12-07 建议），后因 `sched_cluster_active` 置位时序与无 CLUSTER/`sd == NULL` 的 stale 问题（Tim 12-10/12-11 指出）在 v3 改为下面的直接回退。

**v3（今天，2 文件 +15/−9）**：

- `kernel/sched/topology.c`（`update_top_cache_domain()`）：

```c
 	sd = lowest_flag_domain(cpu, SD_CLUSTER);
-	if (sd)
+	if (sd) {
 		id = cpumask_first(sched_domain_span(sd));
-
+	} else {
+		sd = rcu_dereference_sched_domain(cpu_rq(cpu)->sd);
+		/*
+		 * Use the span of the base domain (rq->sd) to keep the
+		 * fallback ID within this CPU's sched domain partition
+		 * when SMT siblings are split across partitions.
+		 */
+		id = sd ? cpumask_first_and(cpu_smt_mask(cpu), sched_domain_span(sd)) : cpu;
+	}
 	/*
-	 * This assignment should be placed after the sd_llc_id as
-	 * we want this id equals to cluster id on cluster machines
-	 * but equals to LLC id on non-Cluster machines.
+	 * The first CPU of the cluster domain, or of the SMT domain
+	 * without one, or the CPU itself.
 	 */
 	per_cpu(sd_share_id, cpu) = id;
```

  同时删除 `sd_llc` 分支中原来 `id = cpumask_first(sched_domain_span(sd))` 的默认赋值，改为仅在无 cluster domain 时用 base domain（`cpu_rq(cpu)->sd`）span 与 `cpu_smt_mask(cpu)` 的交集首 CPU，`sd` 为 NULL 时回退到自身 `cpu`——此前 Tim Chen 担心的单 root domain 下 id 未写入与无 CLUSTER 层级 stale 问题由此避开了依赖 `sched_cluster_active` 的 pre-degeneration 计算路径。
- `kernel/sched/core.c`：更新 `cpus_share_resources()` 注释为「Whether CPUs are in the same cluster or, without a cluster domain, the same SMT core.」
- 补丁带 `Fixes: b95303e0aeaf ("sched: Add cpus_share_resources API")`、`Suggested-by: Tim Chen <tim.c.chen@linux.intel.com>`；作者注明「The ids on non-cluster machines change too, but should not change the behavior. This is because `cpus_share_resources()` is not called there.」
- 作者在 v3 补丁下的说明：对第二类问题，该改动可能影响性能（`select_idle_sibling()` 结果变化），但没有 Alder Lake 这类高性能机器、未做性能测试。

## 版本演进与当前进展

*current_version: v3（2026-12-15，`<20261214164220.533352-1-keisuke.nishimura@inria.fr>`）*。

- v1（2026-12-04，`<20261204145254.145557-1-keisuke.nishimura@inria.fr>`）：三级回退（cluster 首 CPU → SMT 首 CPU → 自身 CPU），当日零 review（<a class="article-ref" href="/lkm/2026/12/04/sched-20261204-012-sched-topology-fix-sd-share-id-of-cpus-without-a-cluster-dom.html">sched-20261204-012</a>）。
- 12-07 Valentin Schneider 评审 LGTM 并提出 degeneration 前计算思路，分享 QEMU topology 仓库（<a class="article-ref" href="/lkm/2026/12/07/sched-20261207-020-sched-topology-fix-sd-share-id-of-cpus-without-a-cluster-dom.html">sched-20261207-020</a>）。
- 12-08 作者确认发 v2 在 degeneration 前计算，公开 QEMU/DTB 测试方法；Tim Chen 提出简化方案（<a class="article-ref" href="/lkm/2026/12/08/sched-20261208-004-sched-topology-fix-sd-share-id-of-cpus-without-a-cluster-dom.html">sched-20261208-004</a>）。
- v2（2026-12-09，msgid 未在当日缓存中）：fallback 改为 `cpumask_first_and(cpu_smt_mask(cpu), sched_domain_span(sd))`，更新注释；Tim 认可、Valentin LGTM 仍有效（<a class="article-ref" href="/lkm/2026/12/09/sched-20261209-001-sched-topology-fix-sd-share-id-of-cpus-without-a-cluster-dom.html">sched-20261209-001</a>）。
- 12-10/12-11 Tim Chen 指出 `sched_cluster_active` 时序问题与无 CLUSTER/`sd==NULL` 的 stale 问题，建议默认值（<a class="article-ref" href="/lkm/2026/12/10/sched-20261210-005-sched-topology-fix-sd-share-id-of-cpus-without-a-cluster-dom.html">sched-20261210-005</a>、<a class="article-ref" href="/lkm/2026/12/11/sched-20261211-003-sched-topology-fix-sd-share-id-of-cpus-without-a-cluster-dom.html">sched-20261211-003</a>）。
- **v3（2026-12-15，今天）**：实现与 v2 相同，仅按 Tim 意见补充「SMT fallback 限制在 base domain span 内」的注释；作者 00:46 回帖说明已发 v3、实现未变；**Tim Chen 于 02:59 给 `Reviewed-by: Tim Chen <tim.c.chen@linux.intel.com>`**；无其他回复、无新版本。

## Maintainer 意见与讨论焦点

- **Tim Chen**：在 v3 上直接回复 `Reviewed-by: Tim Chen <tim.c.chen@linux.intel.com>`（「Thanks. Tim」），表明 v3 的 cluster → base-domain-span ∩ SMT → self 方案解决了此前指出的两个问题（`sched_cluster_active` 时序、无 CLUSTER/`sd == NULL` 的 stale 默认值）。此前的具体建议（SMT sibling mask 作为 fallback、默认值取 sd span 首 CPU 或 CPU 自身）已被采纳并写入 `Suggested-by`。
- **Valentin Schneider（此前轮次）**：v1 阶段给出 LGTM 与「在 degeneration 之前计算」的思路（<a class="article-ref" href="/lkm/2026/12/07/sched-20261207-020-sched-topology-fix-sd-share-id-of-cpus-without-a-cluster-dom.html">sched-20261207-020</a>），v2 时未再提 blocker（<a class="article-ref" href="/lkm/2026/12/09/sched-20261209-001-sched-topology-fix-sd-share-id-of-cpus-without-a-cluster-dom.html">sched-20261209-001</a>）。
- **作者 Keisuke Nishimura**：回应 v2 评论称感谢 Valentin 与 Tim 的反馈，已发 v3 仅加注释、实现未变；此前说明第二类问题可能影响 `select_idle_sibling()` 选核性能但自己无 Alder Lake 机器可测，属未解决的风险披露（非阻塞）。
- **争议与未解决点**：无 NAK；唯一未决是对 Alder Lake/混合拓扑的性能影响缺实测（作者明言无硬件）；另外补丁依赖「无 cluster 机器上 `cpus_share_resources()` 不被调用」这一前提，今日讨论中未再挑战。

## 合入评估

*likelihood=high*。单补丁、带 `Fixes:`，前两轮问题已按 Tim Chen 的建议在 v2/v3 收敛，v3 拿到 Tim 的 `Reviewed-by`，Valentin 此前 LGTM 未被撤销，无 NAK。

*blocking_issues*：① 缺 sched 顶层维护者（Peter/Ingo 等）的最终收取与 `tip/sched/core` 落地；② Alder Lake 等混合拓扑上 `select_idle_sibling()` 的变化缺性能实测（作者明确无硬件），属风险披露；③ `sd == NULL` 与 `sched_cluster_active` 路径的正确性目前靠代码论证，无公开的拓扑回归测试数据（作者曾称将公开随机拓扑测试脚本，本日未附结果）。*next_action*：等待 sched 维护者评审/收取；可在真实 Alder Lake/混合拓扑上补性能与 `cpus_share_resources()` 回归数据；作者可把随机拓扑测试结果贴上以消除剩余疑问。

## 效果评估

本日无新性能数据。补丁本身是拓扑 id 的修正：非 cluster 机器的 id 也会变化，但因 `cpus_share_resources()` 调用方先查 `sched_cluster_active`、非 cluster 机器不调用该函数，作者判断行为不变；第二类问题（SMT-only L2）会改变 `select_idle_sibling()` 的结果，作者明确表示无 Alder Lake 机器、未测性能，故潜在收益（避免错误共享 L2 判定）与潜在代价均属设计推断，未见实测数据。

## 我可以参与的点

- **testing**：在 Alder Lake 等混合拓扑机器（或 QEMU `smp-cache` 模拟）上对比 v3 前后 `cpus_share_resources()` 与 `select_idle_sibling()` 结果，并跑 hackbench/schbench 记录性能变化，回帖回应作者未测的性能风险。
- **testing**：用 QEMU 构造单 root domain、无 CLUSTER 层级、SMT 跨分区、CPU isolated/offline 与 rebuild 等拓扑，核对 `sd_share_id` 与 `sd == NULL` 路径；将随机拓扑测试脚本运行结果公开贴到线程。
- **review**：核对 `rcu_dereference_sched_domain(cpu_rq(cpu)->sd)` 在 `update_top_cache_domain()` 上下文的 RCU 保护与 `cpu_smt_mask()` 在 `CONFIG_SCHED_SMT=n`/无 SMT 时报文路径的边界；确认 `id` 初值与 `cpumask_first_and` 返回 `nr_cpu_ids` 时是否可能落到非法 CPU id（需在代码里检查）。
- **discussion**：请维护者明确非 cluster 机器上 `cpus_share_resources()` 是否始终不被调用（包括 sched_ext/外部模块），以验证「id 变化不改行为」的前提。

## 参考链接

- v3 patch: https://lore.kernel.org/all/20261214164220.533352-1-keisuke.nishimura@inria.fr/
- v3 上的 Reviewed-by: https://lore.kernel.org/all/cbc1c5a4ffeda24d007d2af2b5c7761bd6a7c86f.camel@linux.intel.com/
- 作者确认 v3 已发（回复 v2）: https://lore.kernel.org/all/dff24a42-a1fe-4664-b7dc-3fdcfdfcb8c8@inria.fr/
- v1 cover（旧）: https://lore.kernel.org/all/20261204145254.145557-1-keisuke.nishimura@inria.fr/
- tip-bot commit / stable backport: 未获取到
