---
id: sched-20261208-004
date: '2026-12-08'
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
  review_outcome: 12-07 Valentin 回复 LGTM 并建议 degeneration 前计算；12-08 作者承诺发 v2 在 degeneration
    前计算，Tim 提 CLUSTER/SMT 直接查询简化方案，Valentin 称为 v1 整洁不值得外提代码
upstream_commit: null
fixes_commit: b95303e0aeaf
merged_branch: null
merge_assessment:
  likelihood: medium
  blocking_issues:
  - v2 尚未发出
  - 实现方向未统一：保留 v1 / 作者承诺的 degeneration 前计算 / Tim 的 CLUSTER+SMT 直接查询
  - Alder Lake 类混合拓扑的选核与性能数据仍缺
  next_action: 作者综合 Valentin 与 Tim 的意见决定 v1 或简化版 v2，并在 QEMU 与混合拓扑上补验证/性能数据
contribution_opportunities:
- kind: testing
  description: 用 QEMU smp-cache/arm64 定制 DTB 复现两种错误拓扑并对比三种写法的 sd_share_id/cpus_share_resources
    结果；在 Alder Lake 类机器补性能数据
- kind: review
  description: 评估 Tim 的 cpu_smt_mask(cpu) 写法在无 SMT/offline/SD_SHARE_CPUCAPACITY 缺失时与
    v1 的等价性，及 degeneration 前计算的影响
- kind: discussion
  description: 帮助作者在保留 v1 与重构 v2 之间取舍，整理 degeneration 备注与简化方案
generated_at: '2026-12-08T23:59:00+08:00'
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

- <a class="article-ref" href="/lkm/2026/12/04/sched-20261204-012-sched-topology-fix-sd-share-id-of-cpus-without-a-cluster-dom.html">sched-20261204-012</a>：Keisuke Nishimura（INRIA）修 `sd_share_id` 的两个分配错误：当某 CPU 没有 cluster domain 时，id 回退到 LLC 的第一个 CPU，导致 ① 与同 LLC 内某个 cluster 的 id 撞车（CPU 被 isolated/offline 时触发），② 在没有 cluster domain（cluster 退化为 SMT domain）的混合拓扑上让不共享 L2 的 CPU 判定为共享资源（如 Alder Lake）。修法是按「cluster 首 CPU → SMT 首 CPU → 自身 CPU」选 id。带 `Fixes: b95303e0aeaf ("sched: Add cpus_share_resources API")`；作者注明第二类改动可能影响 `select_idle_sibling()` 的选核结果但无 Alder Lake 机器、未测性能，当日零 review。
- <a class="article-ref" href="/lkm/2026/12/07/sched-20261207-020-sched-topology-fix-sd-share-id-of-cpus-without-a-cluster-dom.html">sched-20261207-020</a>：**Valentin Schneider 给出 review**——认为「不让 CLUSTER domain degeneration」未必有用/不现实，但提出可以先在 degeneration 前计算 `sd_share_id`，并分享自己维护的 QEMU topology 仓库 `https://github.com/valschneider/numacyclopedia`；最终明确「Anywho, besides pre-degeneration computation musing, this LGTM.」，且理解补丁目标是「CLUSTER 层级以下带 `SD_SHARE_CPUCAPACITY` 的最高 domain」（通常即 SMT，短期内不会变）。补丁方向获认可，尚待在 degeneration 前计算的可选改进与最终收取。
- <a class="article-ref" href="/lkm/2026/12/08/sched-20261208-004-sched-topology-fix-sd-share-id-of-cpus-without-a-cluster-dom.html">sched-20261208-004</a>（今天）：**作者确认将发 v2 在 domain degeneration 之前计算 `sd_share_id`**（「I will send a v2 that computes sd_share_id before domain degeneration」），并公开测试拓扑方法（x86 用 QEMU `-machine pc,smp-cache.0.cache=l2,smp-cache.0.topology=module -smp 12,sockets=1,modules=3,cores=2,threads=2` 配 CPU hotplug；arm64 用定制 DTB `rk8.dtb`），计划公开随机拓扑测试脚本。**Tim Chen 认为问题有效但提出更简化的 id 赋值方案**：直接查 `SD_CLUSTER`，无 cluster 时用 `cpu_smt_mask(cpu)` 的首 CPU，这样无需把 `update_top_cache_domain()` 移到 degeneration 之前。**Valentin Schneider 随后收回部分先前的 pre-degeneration 建议**，认为 v1「neat and tidy」，不值得为此外提 `update_top_cache_domain()` 的代码，只记为备注、将来遇到类似 degeneration 问题再处理，并感谢作者分享测试方法。当前仍是 v1，v2 尚未发出。

## 背景与问题

（据 Valentin 前日引用与作者说明）当两个 CPU 有相同 `sd_share_id` 时，应认为它们共享资源；该 id 只由 `cpus_share_resources()` 使用，其调用者先检查 `sched_cluster_active`。若 CPU 没有 cluster domain，原实现把 id 回退为 LLC 中第一个 CPU，存在两个问题：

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

作者说明该问题是在 QEMU 上随机测试发现的，并用 coding agents 辅助编写补丁。前日 Valentin 指出这些错误发生在 CLUSTER domain degeneration 之后，建议考虑在 degeneration 前计算拓扑信息；作者今天接受该方向并承诺发 v2。同时，作者公开了用于随机拓扑测试的 QEMU 配置：x86 可用 `-machine pc,smp-cache.0.cache=l2,smp-cache.0.topology=module -smp 12,sockets=1,modules=3,cores=2,threads=2`（配 CPU hotplug），arm64 可用修改 QEMU 生成 DTB 的定制 `rk8.dtb` 配合 `qemu-system-aarch64 -M virt,gic-version=3 -cpu cortex-a57 -accel tcg,thread=multi -smp 8 -m 512M -dtb rk8.dtb` 构造灵活拓扑。Tim Chen 今天则认为问题有效，但可直接按 CLUSTER/SMT 查首 CPU 而无需把 `update_top_cache_domain()` 整体前移；Valentin 在进一步思考后也表示 v1 简洁，不建议为此外提代码。

## 技术方案

v1 单补丁（`kernel/sched/topology.c`，`update_top_cache_domain()` 中约 3 行改动 + 注释更新，另 `kernel/sched/core.c` 注释 4 行）：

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

即 `sd_share_id` 取值优先级改为：① 有 cluster domain 时取 cluster 中第一个 CPU；② 否则有 SMT domain（`SD_SHARE_CPUCAPACITY`）时取 SMT 第一个 CPU；③ 都没有时保持自身 CPU ID（`id` 初值为 `cpu`）。补丁删除 `sd_llc` 分支里原先 `id = cpumask_first(sched_domain_span(sd))` 的初值赋值，并更新 `cpus_share_resources()` 注释为「Whether CPUs are in the same cluster or, without a cluster domain, the same SMT core.」；2 文件共 +7/−6。`Fixes: b95303e0aeaf ("sched: Add cpus_share_resources API")`。

**今天的两个备选/修订方向**：

- **作者宣布的 v2 方向**：按 Valentin 前日建议，把 `sd_share_id` 的计算移到 domain degeneration 之前，使其直接基于退化前仍保留的 CLUSTER/SMT domain 拓扑信息（具体实现未在邮件中给出）。
- **Tim Chen 提出的简化 diff**（认为可不必前移 `update_top_cache_domain()`）：在 `update_top_cache_domain()` 里不再维护 `int id = cpu;`，保留 `sd_llc` 的 size/shared 逻辑，然后在末尾直接查 CLUSTER/SMT：

```diff
-	int id = cpu;
 	int size = 1;
...
-	sd = lowest_flag_domain(cpu, SD_CLUSTER);
-	if (sd)
-		id = cpumask_first(sched_domain_span(sd));
-
 	/*
-	 * This assignment should be placed after the sd_llc_id as
-	 * we want this id equals to cluster id on cluster machines
-	 * but equals to LLC id on non-Cluster machines.
+	 * CPUs in the same cluster domain use the first CPU of the cluster
+	 * as their id. Without a cluster domain, SMT siblings use the first
+	 * CPU of the core, which is the CPU itself when there is no SMT.
 	 */
-	per_cpu(sd_share_id, cpu) = id;
+	sd = lowest_flag_domain(cpu, SD_CLUSTER);
+	per_cpu(sd_share_id, cpu) = cpumask_first(sd ? sched_domain_span(sd)
+						      : cpu_smt_mask(cpu));
```

该写法用 `cpu_smt_mask(cpu)` 的首 CPU 作为无 cluster 时的 id（无 SMT 时即自身 CPU），同样避免把 LLC 首 CPU 当默认值，且不需要前移函数。

- **Valentin 的最新表态**：认为 v1 是「neat and tidy」的，考虑到为这一点把 `update_top_cache_domain()` 的部分代码外提「probably not worth the hassle」，建议先记下这个 degeneration 相关问题，将来出现类似问题时再处理；对作者分享测试拓扑表示「Nice! Thanks for sharing.」这使 v1 与「degeneration 前计算」的取舍出现轻微分歧，需作者在 v2 中权衡。

## 版本演进与当前进展

*current_version: v1（2026-12-04，`<20261204145254.145557-1-keisuke.nishimura@inria.fr>`，单补丁）*。

- 2026-12-04：v1 发出，当日无 review；作者自曝 Alder Lake 场景缺性能数据。
- 2026-12-07：Valentin Schneider 回复 LGTM，并提议 degeneration 前计算 `sd_share_id`；分享 QEMU topology 仓库。
- **2026-12-08（今天）**：Keisuke 回复接受 Valentin 的建议、承诺发 v2 在 degeneration 前计算并分享 QEMU 拓扑命令/脚本计划；Tim Chen 提出直接查 CLUSTER/SMT 的简化实现；Valentin 再回复认为 v1 已整洁，不值得为此外提代码，只记备注。尚无 v2 邮件。

## Maintainer 意见与讨论焦点

- **Valentin Schneider（sched/topology reviewer）**：前日 LGTM 并提出 degeneration 前计算；今天进一步思考后认为「given your v1 is neat and tidy it's probably not worth the hassle to lift some of update_top_cache_domain()'s code out just for this」，但建议「we should make a note of this and bite the bullet if a similar degeneration-related issue comes up」；称赞作者的拓扑测试方法。
- **Tim Chen（Intel，社区 reviewer）**：确认「I think the issue pointed to by Keisuke is valid.」，提议把 id 赋值简化为直接查 CLUSTER 域、无 cluster 时取 `cpu_smt_mask(cpu)` 首 CPU，这样无需把 `update_top_cache_domain()` 移到 degeneration 之前；给出具体 diff。
- **Keisuke Nishimura（作者）**：接受 Valentin 前日建议，计划发 v2 在 degeneration 前计算 `sd_share_id`；对 Valentin 分享的 QEMU 拓扑工具表示兴趣，并计划公开自己的随机拓扑测试脚本；详细给出 x86（QEMU `smp-cache` 参数 + hotplug）与 arm64（定制 DTB）的复现方法。
- 未决点：v2 采用「degeneration 前计算」还是 Tim 的「直接查 CLUSTER/SMT」简化，Valentin 最新意见偏向保留 v1 整洁；无 NAK。

## 合入评估

*likelihood=medium*。问题被 Valentin 与 Tim 明确认可，v1 此前获 LGTM；但作者已承诺发 v2 改走向 degeneration 前计算，而 Valentin 随后又认为不值得为此重构 `update_top_cache_domain()`，Tim 也提出第三种简化写法，实现方向尚未统一，且 v2 未发出。*blocking_issues*：① v2 尚未发出；② 方案选择未定（v1 现状 / 作者承诺的 degeneration 前计算 / Tim 的 CLUSTER+SMT 直接查询）；③ Alder Lake 类混合拓扑的选核/性能数据仍缺。*next_action*：作者综合 Valentin 与 Tim 的意见决定是否保留 v1 或发简化版 v2；在 QEMU 上补两种错误拓扑的验证与混合拓扑性能数据，等待 sched/topology 维护者收取。

## 效果评估

正确性修复，无性能数据。补丁修正后的 `sd_share_id` 示例：第一例 CPU 7（无 cluster）由 0 改为 6，避免与 CPU 0/1 所在 cluster 撞车；第二例 Alder Lake 中 CPU 2/3 由 0 改为 2，避免 `cpus_share_resources()` 对不共享 L2 的 CPU 返回 true。今天作者分享的 QEMU 配置可用于复现 12 CPU（3 module × 2 core × 2 thread）cluster 拓扑与 arm64 定制拓扑，但未给出新的测试数字；Alder Lake 性能影响仍未测。

## 我可以参与的点

- **testing**：用作者分享的 x86 `smp-cache` 配置与 arm64 定制 DTB 在 QEMU 中复现文中两种错误拓扑，对比 v1、Tim 的简化 diff 与 degeneration 前计算三种写法下 `sd_share_id`/`cpus_share_resources()` 的结果；在 Alder Lake 等 SMT-only L2 机器上补 `select_idle_sibling()` 命中率与基准数据。
- **review**：评估 Tim 的 `cpu_smt_mask(cpu)` 写法在无 SMT、部分 CPU offline、`SD_SHARE_CPUCAPACITY` 域缺失时是否与 v1 语义等价，以及 degeneration 前计算需要把哪些 topology 字段前移、是否会影响 `sd_llc` 相关逻辑。
- **discussion**：在列表上帮助作者决定 v1 保留还是 v2 重构，并把 Valentin 的 degeneration 备注与 Tim 的简化方案整理成可执行的结论。

## 参考链接

- 原始补丁（v1）: https://lore.kernel.org/all/20261204145254.145557-1-keisuke.nishimura@inria.fr/
- Valentin Schneider 前日 review: https://lore.kernel.org/all/xhsmh8q21rua4.mognet@vschneid-thinkpadt14sgen2i.remote.csb/
- Keisuke Nishimura 回复（今天）: https://lore.kernel.org/all/a1feae41-984c-4db0-8b51-d4df87367e66@inria.fr/
- Tim Chen 简化方案（今天）: https://lore.kernel.org/all/7d31998db04bde5ef582915a57ae964159ab3352.camel@linux.intel.com/
- Valentin Schneider 再回复（今天）: https://lore.kernel.org/all/xhsmh5wx4sr6j.mognet@vschneid-thinkpadt14sgen2i.remote.csb/
- QEMU topology 仓库（Valentin 分享）: https://github.com/valschneider/numacyclopedia
- tip-bot commit / stable backport: 未获取到
