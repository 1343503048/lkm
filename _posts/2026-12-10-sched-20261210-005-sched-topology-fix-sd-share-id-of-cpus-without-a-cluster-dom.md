---
id: sched-20261210-005
date: '2026-12-10'
subject: 'sched/topology: Fix sd_share_id of CPUs without a cluster domain'
subsystem: sched
type: fix
status: under_review
severity: low
thread_root_msgid: <20261204145254.145557-1-keisuke.nishimura@inria.fr>
lore_url: https://lore.kernel.org/all/20261208172817.272007-1-keisuke.nishimura@inria.fr/
authors:
- Keisuke Nishimura
maintainers_involved:
- Valentin Schneider
current_version: v2
patch_series:
- version: v1
  msgid: <20261204145254.145557-1-keisuke.nishimura@inria.fr>
  date: '2026-12-04'
  summary: sd_share_id 取值优先级改为 cluster 首 CPU → SMT 首 CPU → 自身 CPU ID，修复 cluster id
    冲突与 SMT-only L2 误判
  review_outcome: 12-04 发出时暂无 review；12-07 Valentin Schneider 回复 LGTM，并提出 degeneration
    前计算 sd_share_id 的可选思路
- version: v2
  msgid: <20261208172817.272007-1-keisuke.nishimura@inria.fr>
  date: '2026-12-09'
  summary: 按 Tim Chen 建议，无 cluster 时取 cpu_smt_mask 与 top sched domain span 的交集首 CPU，补注释与
    cpus_share_resources() 注释
  review_outcome: Tim Chen 认可（and 交集可加注释 nit）；Valentin 12-10 称 That works 并附未测试的 pre-degeneration
    替代实现
upstream_commit: null
fixes_commit: b95303e0aeaf
merged_branch: null
merge_assessment:
  likelihood: high
  blocking_issues:
  - 是否采用 Valentin 的 pre-degeneration 实现（重构 for_each_domain 与 cpu_attach_domain）需作者确认并测试
  - 替代实现标为 untested，需验证 hotplug/sched_cluster_active 动态变化下的正确性
  next_action: 作者与 Valentin 就 pre-degeneration 版本达成一致或说明 v2 差异，测试后由 sched/topology
    维护者收取
contribution_opportunities:
- kind: testing
  description: 在 QEMU 构造 cluster/无 cluster 混合与 SMT-only L2 拓扑，对 v2 与 pre-degeneration
    实现验证 sd_share_id/cpus_share_resources，覆盖 hotplug/isolated 与退化场景
- kind: review
  description: 评估 __for_each_domain/cpu_attach_domain 方案与 lowest_flag_domain 实现的等价性与执行时机
- kind: discussion
  description: 反馈两种实现选择，帮助作者与 Valentin 收敛
generated_at: '2026-12-10T23:59:00+08:00'
source_email_count: 1
related_articles:
- sched-20261204-012
- sched-20261207-020
- sched-20261208-004
- sched-20261209-001
tags:
- topology
- hyperthreading
title: 'sched/topology: Fix sd_share_id of CPUs without a cluster domain'
layout: article
---

## TL;DR

本文为增量更新，完整脉络见下。

- <a class="article-ref" href="/lkm/2026/12/04/sched-20261204-012-sched-topology-fix-sd-share-id-of-cpus-without-a-cluster-dom.html">sched-20261204-012</a>：Keisuke Nishimura（INRIA）修 `sd_share_id` 的两个分配错误：当某 CPU 没有 cluster domain 时，id 回退到 LLC 的第一个 CPU，导致 ① 与同 LLC 内某个 cluster 的 id 撞车（CPU 被 isolated/offline 时触发），② 在没有 cluster domain（cluster 退化为 SMT domain）的混合拓扑上让不共享 L2 的 CPU 判定为共享资源（如 Alder Lake）。修法是按「cluster 首 CPU → SMT 首 CPU → 自身 CPU」选 id。带 `Fixes: b95303e0aeaf ("sched: Add cpus_share_resources API")`；作者注明第二类改动可能影响 `select_idle_sibling()` 的选核结果但无 Alder Lake 机器、未测性能，当日零 review。
- <a class="article-ref" href="/lkm/2026/12/07/sched-20261207-020-sched-topology-fix-sd-share-id-of-cpus-without-a-cluster-dom.html">sched-20261207-020</a>：Valentin Schneider 给出 review——认为「不让 CLUSTER domain degeneration」未必有用/不现实，但提出可以先在 degeneration 前计算 `sd_share_id`（此前也多次思考过 pre-degeneration 计算 topology 信息），并分享自己维护的 QEMU topology 仓库 `https://github.com/valschneider/numacyclopedia`；最终明确「Anywho, besides pre-degeneration computation musing, this LGTM.」，且理解补丁目标是「CLUSTER 层级以下带 `SD_SHARE_CPUCAPACITY` 的最高 domain」（通常即 SMT，短期内不会变）。补丁方向获认可，尚待在 degeneration 前计算的可选改进与最终收取。
- <a class="article-ref" href="/lkm/2026/12/08/sched-20261208-004-sched-topology-fix-sd-share-id-of-cpus-without-a-cluster-dom.html">sched-20261208-004</a>：作者确认将发 v2 在 domain degeneration 之前计算 `sd_share_id`，并公开测试拓扑方法（x86 QEMU `smp-cache` 参数 + hotplug；arm64 定制 DTB），计划公开随机拓扑测试脚本；Tim Chen 认为问题有效但提出更简化的 id 赋值方案（直接查 `SD_CLUSTER`，无 cluster 时用 `cpu_smt_mask(cpu)` 首 CPU），无需把 `update_top_cache_domain()` 移到 degeneration 之前；Valentin 随后收回部分 pre-degeneration 建议，认为 v1「neat and tidy」、不值得外提代码，只记为备注。当前仍是 v1，v2 尚未发出。
- <a class="article-ref" href="/lkm/2026/12/09/sched-20261209-001-sched-topology-fix-sd-share-id-of-cpus-without-a-cluster-dom.html">sched-20261209-001</a>：**v2 发出**，按 Tim Chen 建议把无 cluster domain 时的 fallback 改为「SMT sibling mask 与当前调度域 span 的交集首 CPU」（`cpumask_first_and(cpu_smt_mask(cpu), sched_domain_span(sd))`），从而在分区拓扑下为每个分区给出只落在本分区内的 id，并补注释与 `cpus_share_resources()` 注释更新；Tim 回复认可（称交集不必真正实现，同 core SMT 分到不同 partition 也不影响调度，若保留可加注释）；Valentin 的 LGTM 仍有效，v2 无新 blocker。
- sched-20261210（今天）：**Valentin Schneider 回复 v2**：「That works, but it really shows that we want this be a transitive-down property of the CLUSTER level, which I think pre-degeneration processing handles better」，并附上自己写的、未测试的替代补丁（见「技术方案」），问作者「What do you think? (blatantly untested)」。本日缓存中作者尚未回应。**Valentin Schneider 回复 v2**：「That works, but it really shows that we want this be a transitive-down property of the CLUSTER level, which I think pre-degeneration processing handles better」，并附上自己写的、未测试的替代补丁：新增 `__for_each_domain()`，在 `cpu_attach_domain()` 中 degeneration 之前遍历 `SD_CLUSTER` domain 并设置 `per_cpu(sd_share_id, cpu)`，同时从 `update_top_cache_domain()` 移除原 `sd_share_id` 赋值；他说明这样更好表达 `cpus_share_cache()` 的需求，并问作者「What do you think? (blatantly untested)」。本日缓存中作者尚未回应。

## 背景与问题

（承接 <a class="article-ref" href="/lkm/2026/12/04/sched-20261204-012-sched-topology-fix-sd-share-id-of-cpus-without-a-cluster-dom.html">sched-20261204-012</a> / <a class="article-ref" href="/lkm/2026/12/07/sched-20261207-020-sched-topology-fix-sd-share-id-of-cpus-without-a-cluster-dom.html">sched-20261207-020</a>）当两个 CPU 有相同 `sd_share_id` 时，应认为它们共享资源；该 id 只由 `cpus_share_resources()` 使用，其调用者先检查 `sched_cluster_active`。若 CPU 没有 cluster domain，原实现把 id 回退为 LLC 中第一个 CPU，存在两个问题：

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

- <a class="article-ref" href="/lkm/2026/12/08/sched-20261208-004-sched-topology-fix-sd-share-id-of-cpus-without-a-cluster-dom.html">sched-20261208-004</a>：作者接受 Valentin 的 pre-degeneration 方向并承诺发 v2；Tim Chen 指出可以直接查 CLUSTER 域、无 cluster 时取 `cpu_smt_mask(cpu)` 首 CPU 的简化方案；Valentin 最新意见转为 v1 已足够整洁，不值得为此外提 `update_top_cache_domain()` 代码，建议记下该 degeneration 相关问题将来再处理。
- <a class="article-ref" href="/lkm/2026/12/09/sched-20261209-001-sched-topology-fix-sd-share-id-of-cpus-without-a-cluster-dom.html">sched-20261209-001</a>：v2 的新背景是「分区（partition）场景下 SMT mask 可能跨 partition」：`cpu_smt_mask(cpu)` 只表示同 core 的 SMT 兄弟，未必都落在当前 sched domain 分区内；v2 因此与当前 rq 的 top sched domain span 取交集，保证 fallback id 来自本分区。Tim 补充实际调度器不会把同 core SMT 兄弟拆到不同 partition，所以即使不做交集也不影响调度行为，仅建议若保留交集则加注释。

作者说明该问题是在 QEMU 上随机测试发现的，并用 coding agents 辅助编写补丁。Valentin 的讨论进一步指出核心设计点：`sd_share_id` 本质上是 CLUSTER 层级的传递性质，CLUSTER domain 因 hotplug 或拓扑布局（如 SMT 与 CLUSTER span 相同）被 degeneration 掉之前仍携带相关信息，因此在 degeneration 前处理更自然（<a class="article-ref" href="/lkm/2026/12/07/sched-20261207-020-sched-topology-fix-sd-share-id-of-cpus-without-a-cluster-dom.html">sched-20261207-020</a> 已提出该思路，今天给出具体补丁）。

## 技术方案

（承接 <a class="article-ref" href="/lkm/2026/12/04/sched-20261204-012-sched-topology-fix-sd-share-id-of-cpus-without-a-cluster-dom.html">sched-20261204-012</a> / <a class="article-ref" href="/lkm/2026/12/07/sched-20261207-020-sched-topology-fix-sd-share-id-of-cpus-without-a-cluster-dom.html">sched-20261207-020</a>）v1 单补丁（`kernel/sched/topology.c` 约 3 行改动 + 注释、`kernel/sched/core.c` 注释）：

```c
 	sd = lowest_flag_domain(cpu, SD_CLUSTER);
+	if (!sd)
+		sd = lowest_flag_domain(cpu, SD_SHARE_CPUCAPACITY);
+
 	if (sd)
 		id = cpumask_first(sched_domain_span(sd));
```

即 `sd_share_id` 取值优先级为：① cluster domain 首 CPU；② 无 cluster 时 SMT domain（`SD_SHARE_CPUCAPACITY`）首 CPU；③ 否则自身 CPU ID。并删除 `sd_llc` 分支里的默认 `id` 赋值，更新 `cpus_share_resources()` 注释为「Whether CPUs are in the same cluster or, without a cluster domain, the same SMT core.」。`Fixes: b95303e0aeaf`。作者说明非 cluster 机器上 id 也变但 `cpus_share_resources()` 不调用故无行为变化。

**v2（2026-12-09，按 Tim Chen 建议）**：在 `update_top_cache_domain()` 中改为：

```c
 	sd = lowest_flag_domain(cpu, SD_CLUSTER);
 	if (sd) {
 		id = cpumask_first(sched_domain_span(sd));
 	} else {
 		sd = rcu_dereference_sched_domain(cpu_rq(cpu)->sd);
 		id = sd ? cpumask_first_and(cpu_smt_mask(cpu),
 					    sched_domain_span(sd)) : cpu;
 	}
 	per_cpu(sd_share_id, cpu) = id;
```

即无 cluster domain 时不再用 `lowest_flag_domain(cpu, SD_SHARE_CPUCAPACITY)` 盲取 SMT 首 CPU，而是取「当前 rq 顶级调度域 span 与 `cpu_smt_mask(cpu)` 的交集」的首 CPU；交集为空或无 top sd 时退回自身 CPU ID。保留 v1 删除 LLC 默认赋值与 `cpus_share_resources()` 注释更新；带 `Suggested-by: Tim Chen`。Valentin 今天回复「That works」表明方向可行。

**Valentin 今天给出的替代实现（标记「blatantly untested」）**：

```c
+#define __for_each_domain(start_sd, tmp_sd) \
+	for (tmp_sd = start_sd; tmp_sd; tmp_sd = tmp_sd->parent)
...
-#define for_each_domain(cpu, __sd) \
-	for (__sd = rcu_dereference_sched_domain(cpu_rq(cpu)->sd); \
-			__sd; __sd = __sd->parent)
+#define for_each_domain(cpu, tmp_sd) \
+	__for_each_domain(rcu_dereference_sched_domain(cpu_rq(cpu)->sd), tmp_sd)
```

在 `update_top_cache_domain()` 中删除 `sd_share_id` 相关逻辑（`lowest_flag_domain(cpu, SD_CLUSTER)` 与 `per_cpu(sd_share_id, cpu) = id`），改为在 `cpu_attach_domain()` 的 degeneration 之前执行：

```c
+	if (static_branch_unlikely(&sched_cluster_active)) {
+		__for_each_domain(sd, tmp) {
+			if (tmp->flags & SD_CLUSTER) {
+				per_cpu(sd_share_id, cpu) = cpumask_first(sched_domain_span(tmp));
+				break;
+			}
+		}
+	}
```

配套注释说明 SD_CLUSTER 代表真实硬件属性，但可能因 hotplug/拓扑布局退化（例如 SMT 与 CLUSTER span 相同），它们在退化前仍携带 `cpus_share_resources()` 所需信息。Valentin 认为这更接近 `cpus_share_cache()` 的需求，并主动问作者意见。

## 版本演进与当前进展

*current_version: v2（2026-12-09，`<20261208172817.272007-1-keisuke.nishimura@inria.fr>`，单补丁）*。

- 2026-12-04：v1 发出（`<20261204145254.145557-1-keisuke.nishimura@inria.fr>`，单补丁），当日零 review（<a class="article-ref" href="/lkm/2026/12/04/sched-20261204-012-sched-topology-fix-sd-share-id-of-cpus-without-a-cluster-dom.html">sched-20261204-012</a>）。
- 2026-12-07：Valentin 回复 review（`<xhsmh8q21rua4.mognet@vschneid-thinkpadt14sgen2i.remote.csb>`），LGTM 并提出 degeneration 前计算的思路（<a class="article-ref" href="/lkm/2026/12/07/sched-20261207-020-sched-topology-fix-sd-share-id-of-cpus-without-a-cluster-dom.html">sched-20261207-020</a>）。
- 2026-12-08：作者承诺发 v2 并分享 QEMU topology 测试方法；Tim 提简化方案；Valentin 转而认为 v1 已整洁（<a class="article-ref" href="/lkm/2026/12/08/sched-20261208-004-sched-topology-fix-sd-share-id-of-cpus-without-a-cluster-dom.html">sched-20261208-004</a>）。
- 2026-12-09：v2 发出（SMT mask 与 top domain span 交集 fallback，`Suggested-by: Tim Chen`）；Tim 回复仅 nit（<a class="article-ref" href="/lkm/2026/12/09/sched-20261209-001-sched-topology-fix-sd-share-id-of-cpus-without-a-cluster-dom.html">sched-20261209-001</a>）。
- **2026-12-10（今天）**：Valentin 回复 v2，称「That works」并给出 pre-degeneration 实现补丁，请作者评价；本日无作者回复、无新版本。

## Maintainer 意见与讨论焦点

- **Valentin Schneider（sched/topology reviewer/维护者）**：12-07 已给 LGTM；12-08 转而认为 v1「neat and tidy」不值得外提代码；12-09 的 v2 评论无新 blocker（LGTM 保持）；今天对 v2 表示「That works」，但仍坚持 `sd_share_id` 应是 CLUSTER 层级的 transitive-down property，并展示 pre-degeneration 计算的具体实现（自称 blatantly untested），直接问作者「What do you think?」；他此前对补丁方向的理解为「CLUSTER 拓扑层级以下最高、带 `SD_SHARE_CPUCAPACITY` 的 domain」（通常即 SMT）。
- **Tim Chen（Intel，reviewer）**：12-08 提议用 `cpu_smt_mask(cpu)` 首 CPU 简化 fallback；v2 收为 `Suggested-by`；12-09 对 v2 的「and 交集」表示认可，认为不必真实现、若保留可加注释（非阻塞 nit）。本日缓存未见新回复。
- **Keisuke Nishimura（作者）**：本日缓存未见对 v2 reviewer 替代方案的回应。
- 无 NAK；分歧仅为实现位置与方式：作者 v2 方案 vs Valentin 的 pre-degeneration 版本（涉及 `for_each_domain()` helper 与 `cpu_attach_domain()`，需评估两种方式对 hotplug/退化/`sched_cluster_active` 动态切换的等价性）。

## 合入评估

*likelihood=high*。问题真实（两个具体 `sd_share_id` 算错场景）、修复范围小、带 `Fixes` 标签，Valentin Schneider 对 v1/v2 都表示方向可行（「That works」「LGTM」），并在今天给出进一步改进实现。*blocking_issues*：无硬阻塞；待决定的点是否采用 Valentin 的 pre-degeneration 实现（涉及重构 `for_each_domain()` 与 `update_top_cache_domain()`），以及该替代实现未测试、在 `sched_cluster_active` 动态变化/hotplug 下的正确性需确认。*next_action*：作者与 Valentin 就 pre-degeneration 版本达成一致（或保留 v2 并说明差异），更新/测试后由 sched/topology 维护者收取。

## 效果评估

正确性修复，无性能数据。补丁修正后的 `sd_share_id` 示例见「背景与问题」：CPU 7（无 cluster）从 0 改为 6；Alder Lake 示例中 CPU 2/3 从 0 改为 2，使 `cpus_share_resources()` 只在真正共享 L2 的 CPU 间返回 true。邮件未给出性能或测试量化数字；Valentin 的替代补丁明确标注未测试（blatantly untested）。

## 我可以参与的点

- **testing**：在 QEMU 构造含 cluster/无 cluster 混合与 SMT-only L2 拓扑，对 v2 与 Valentin pre-degeneration 实现分别验证 `sd_share_id` 与 `cpus_share_resources()` 返回值，覆盖 hotplug/isolated CPU、`sched_cluster_active` 开关与 CLUSTER 退化（SMT span 与 CLUSTER 相同）场景；把对照结果回帖。
- **review**：评估 Valentin 的 `__for_each_domain()`/`cpu_attach_domain()` 方案与当前 `lowest_flag_domain()` 实现的等价性，特别是 `cpu_attach_domain()` 执行时机是否总在 domain 构建完成且 `sd_share_id` 被其他 CPU 读取之前，以及 `sched_cluster_active` 为 false 时 per-CPU 旧值处理。
- **discussion**：在列表上反馈两种实现的选择（保持 v2 简单改法 vs 迁移到 degeneration 前计算），帮助作者和 Valentin 收敛。

## 参考链接

- v2 补丁（本日被回复对象）: https://lore.kernel.org/all/20261208172817.272007-1-keisuke.nishimura@inria.fr/
- Keisuke 回复 Tim/Valentin（说明 v2 改动）: https://lore.kernel.org/all/5739ef2e-ea5d-4e75-b6df-0d8a93a5086a@inria.fr/
- Tim Chen 对 v2 的回复: https://lore.kernel.org/all/f2978e76686ecb9921ede10e42ce439348480711.camel@linux.intel.com/
- Valentin Schneider 今天回复（含替代补丁）: https://lore.kernel.org/all/xhsmhik12nm2l.mognet@vschneid-thinkpadt14sgen2i.remote.csb/
- v1 补丁（历史）: https://lore.kernel.org/all/20261204145254.145557-1-keisuke.nishimura@inria.fr/
- Valentin 12-07 回复（历史）: https://lore.kernel.org/all/xhsmh8q21rua4.mognet@vschneid-thinkpadt14sgen2i.remote.csb/
- QEMU topology 仓库（Valentin 分享）: https://github.com/valschneider/numacyclopedia
- tip-bot commit: 未获取到
- stable backport: 未获取到
