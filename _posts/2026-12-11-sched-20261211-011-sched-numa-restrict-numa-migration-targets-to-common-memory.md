---
id: sched-20261211-011
date: '2026-12-11'
subject: 'sched/numa: restrict NUMA migration targets to common memory'
subsystem: sched
type: fix
status: under_review
severity: low
thread_root_msgid: <20261211-private-numa-nodes-v7-0-1be29f58c80f@gourry.net>
lore_url: https://lore.kernel.org/all/20261211-private-numa-nodes-v7-10-1be29f58c80f@gourry.net/
authors:
- Gregory Price
maintainers_involved: []
current_version: v7
patch_series:
- version: v6
  msgid: <20261120-private_nodes_v6-v1-10-74f5f9a115c2@gourry.net>
  date: '2026-11-20'
  summary: should_numa_migrate_memory() 判定 N_MEMORY 收紧为 N_MEMORY_COMMON
  review_outcome: 无 review 信息
- version: v7
  msgid: <20261211-private-numa-nodes-v7-10-1be29f58c80f@gourry.net>
  date: '2026-12-11'
  summary: private numa nodes v7（65 补丁）之 10/65，代码与 v6 相同：N_MEMORY 收紧为 N_MEMORY_COMMON
  review_outcome: 本日无 review/维护者回复
upstream_commit: null
fixes_commit: null
merged_branch: null
merge_assessment:
  likelihood: unknown
  blocking_issues:
  - 无本系列 review 信息（本日仅收到 10/65）
  - 合入路径跟随 65 补丁 private nodes 大系列节奏
  next_action: 随 private numa nodes v7 系列整体评审推进
contribution_opportunities:
- kind: review
  description: 核对 N_MEMORY_COMMON 与 N_MEMORY 差异覆盖无 __GFP_THISNODE zonelist 的节点及所有调用路径
- kind: testing
  description: 在 memoryless/仅 common-memory 节点拓扑上构造 hinting fault，确认不再无效迁移
- kind: discussion
  description: 补充节点 zonelist 结构示例，确认 N_MEMORY_COMMON 判定
generated_at: '2026-12-11T23:59:00+08:00'
source_email_count: 1
related_articles:
- sched-20261121-013
tags:
- numa_balancing
title: 'sched/numa: restrict NUMA migration targets to common memory'
layout: article
---

## TL;DR

本文为增量更新，完整脉络见下。

- <a class="article-ref" href="/lkm/2026/11/21/sched-20261121-013-sched-numa-restrict-numa-migration-targets-to-common-memory.html">sched-20261121-013</a>：Gregory Price（Meta）的「private nodes v6」60 补丁大系列之 10/60：把 `should_numa_migrate_memory()` 迁移目标判定从 `N_MEMORY` 收紧为 `N_MEMORY_COMMON`，避免把 folio 迁到「有 CPU 但 `__GFP_THISNODE` zonelist 为空」的节点。单行 sched/numa 改动，当日仅该补丁命中调度关键词，未见本系列其它补丁与讨论。
- sched-20261211（今天）：**v7 大系列发出（65 补丁），本 patch 为 10/65**（`<20261211-private-numa-nodes-v7-10-1be29f58c80f@gourry.net>`）。改动与 v6 10/60 相同：`should_numa_migrate_memory()` 把 `!node_state(dst_nid, N_MEMORY)` 改为 `!node_state(dst_nid, N_MEMORY_COMMON)`（`kernel/sched/fair.c` 1 行，+1/-1），理由仍是 `N_MEMORY_COMMON` 之外的节点可能有 CPU 但 `__GFP_THISNODE` zonelist 为空，来自其 CPU 的 NUMA hinting fault 会把 folio 隔离、目标分配失败后又放回；并继续引用 commit `3fb43636876d ("sched/numa, mm: do not try to migrate memory to memoryless nodes")`。本日缓存仅取得 10/65 这一枚补丁，未见本系列其它补丁或 review 回复。

## 背景与问题

（承接 <a class="article-ref" href="/lkm/2026/11/21/sched-20261121-013-sched-numa-restrict-numa-migration-targets-to-common-memory.html">sched-20261121-013</a>）

`should_numa_migrate_memory()` 已拒绝向 memoryless 节点迁移 folio（commit `3fb43636876d`，「sched/numa, mm: do not try to migrate memory to memoryless nodes」）。但 `N_MEMORY_COMMON` 之外的节点可以有 CPU 却具有空的 `__GFP_THISNODE` zonelist：来自其 CPU 的 NUMA hinting fault 会把 folio 隔离、目标分配失败后又放回，做无用功。

v7 10/65 的提交信息重申了同一问题：「A node outside N_MEMORY_COMMON can have CPUs but has an empty __GFP_THISNODE zonelist, so a NUMA hinting fault from one of its CPUs would isolate the folio, fail to allocate the destination and put the folio back.」因此检查 `N_MEMORY_COMMON`。

## 技术方案

把判定 `!node_state(dst_nid, N_MEMORY)` 改为 `!node_state(dst_nid, N_MEMORY_COMMON)`（`kernel/sched/fair.c`，`should_numa_migrate_memory()`，1 行 +1/-1），使其与「memoryless 不迁移」的既有语义落在同一张图上：

```c
 	/*
 	 * Cannot migrate to memoryless nodes.
 	 */
-	if (!node_state(dst_nid, N_MEMORY))
+	if (!node_state(dst_nid, N_MEMORY_COMMON))
 		return false;
```

v6 10/60 与 v7 10/65 的代码改动一致；v7 系列其余 64 个补丁（private numa nodes 相关 mm/numa 部分）未在本日缓存中获取到，无法评估是否有相邻联动改动。

## 版本演进与当前进展

*current_version: v7（2026-12-11，`<20261211-private-numa-nodes-v7-10-1be29f58c80f@gourry.net>`，65 补丁系列之 10）*。

- v6（2026-11-20，`<20261120-private_nodes_v6-v1-10-74f5f9a115c2@gourry.net>`，60 补丁系列之 10）：单行语义收紧，当日无 review（<a class="article-ref" href="/lkm/2026/11/21/sched-20261121-013-sched-numa-restrict-numa-migration-targets-to-common-memory.html">sched-20261121-013</a>）。
- **v7（今天）**：Gregory Price via B4 Relay 发出 v7系列，本 patch 为 10/65（`<20261211-private-numa-nodes-v7-10-1be29f58c80f@gourry.net>`，`in_reply_to` 指向 v7 cover `<20261211-private-numa-nodes-v7-0-1be29f58c80f@gourry.net>`），补丁内容与 v6 相同；本日无 review 或维护者回复。

## Maintainer 意见与讨论焦点

本日缓存未见对本补丁或本系列的 review/维护者表态，也无 NAK 信息。与 v6 一样，作为 private numa nodes 大系列中的调度侧切片，其评审节奏跟随整个 65 补丁系列的讨论；本日未捕获到系列 cover 之外的其它补丁邮件。

## 合入评估

*likelihood=unknown*。单行语义收紧、风险低，但作为 65 补丁大系列之一，合入路径跟随整系列节奏；本日缓存无任何 review 信息，v7 相对 v6 的系列级变化也未获取到。*blocking_issues*：① 无本系列 review 信息（本日仅收到 10/65 一枚）；② 需随 private nodes 系列整体评审推进。*next_action*：随 private numa nodes v7 系列整体评审推进；需要时补看系列 cover 与其它补丁/评审。

## 效果评估

无性能数据；价值在避免「迁到无 common memory 的节点」导致的无效迁移与 folio 隔离。邮件未给出 benchmark 或复现计数，v7 10/65 亦无新增数据。

## 我可以参与的点

- **review**：核对 `N_MEMORY_COMMON` 与 `N_MEMORY` 在 NUMA hinting fault 路径上的差异是否完全覆盖「有 CPU 但无 `__GFP_THISNODE` zonelist」的节点类型，并确认该条件在 `should_numa_migrate_memory()` 的所有调用路径（如 promotion/demotion 相关）上语义一致。
- **testing**：在带 memoryless / 仅 common-memory（如 CXL/GPU 等特殊节点）拓扑的 QEMU 或硬件上构造从这些 CPU 发起的 NUMA hinting fault，确认补丁后不再隔离 folio 做无效迁移。
- **discussion**：在 v7 线程中补充该节点的 `__GFP_THISNODE` zonelist 结构示例，帮助确认 `N_MEMORY_COMMON` 是正确判定条件。

## 参考链接

- v7 patch 10/65（今天）: https://lore.kernel.org/all/20261211-private-numa-nodes-v7-10-1be29f58c80f@gourry.net/
- v7 cover（由 `in_reply_to` 指向）: https://lore.kernel.org/all/20261211-private-numa-nodes-v7-0-1be29f58c80f@gourry.net/
- v6 patch 10/60（旧版本）: https://lore.kernel.org/all/20261120-private_nodes_v6-v1-10-74f5f9a115c2@gourry.net/
- Fixes 相关提交（补丁正文引用）: 3fb43636876d（"sched/numa, mm: do not try to migrate memory to memoryless nodes"）
- tip-bot commit / stable backport: 未获取到
