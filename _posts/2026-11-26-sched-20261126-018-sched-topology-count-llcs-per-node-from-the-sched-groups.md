---
id: sched-20261126-018
date: '2026-11-26'
subject: 'sched/topology: Count LLCs per node from the sched groups'
subsystem: sched
type: fix
status: under_review
severity: medium
thread_root_msgid: <20261125-feat-sched-nr-llcs-v1-1-05f8e23a5f8f@linux.dev>
lore_url: https://lore.kernel.org/all/71dc8425-c2bb-72ed-2627-186b6168d84e@open-hieco.net/
authors:
- Qiliang Yuan
maintainers_involved: []
current_version: v1
patch_series:
- version: v1
  msgid: <20261125-feat-sched-nr-llcs-v1-1-05f8e23a5f8f@linux.dev>
  date: '2026-11-25'
  summary: adjust_numa_imbalance() 改为数父域 sched_group 数，取代按 span 权重相除估算 LLC 数
  review_outcome: Li kunyu 建议加 static key 默认走原路径；作者未回复，无维护者 review
upstream_commit: null
fixes_commit: e496132ebedd
merged_branch: null
merge_assessment:
  likelihood: medium
  blocking_issues:
  - 无维护者 review
  - Li kunyu 的 static key 提议未获作者回应
  - 需确认 sd_llc->parent->groups 遍历在各类拓扑下成立
  next_action: 作者回应 Li kunyu；维护者评审并合入
contribution_opportunities:
- kind: review
  description: 验证父域 sched_group 计数在单 LLC、多 NUMA、SMT、cpuset partition 下正确
- kind: discussion
  description: 就 static key 门控提议权衡检测复杂度与默认路径纯粹性
- kind: testing
  description: 在 CCX 数不一致的 AMD/Hygon 硬件上实测 NUMA imbalance 行为
generated_at: '2026-11-26T23:55:00+08:00'
source_email_count: 1
related_articles:
- sched-20261125-026
tags:
- topology
- numa_balancing
- cfs
title: 'sched/topology: Count LLCs per node from the sched groups'
layout: article
---

## TL;DR

本文为增量更新，完整脉络见下。

- <a class="article-ref" href="/lkm/2026/11/25/sched-20261125-026-sched-topology-count-llcs-per-node-from-the-sched-groups.html">sched-20261125-026</a>：Qiliang Yuan 修 `adjust_numa_imbalance()` 计算 `imb_numa_nr` 的假设缺陷——原代码用父域 span 权重除以 LLC span 权重估算 node 内 LLC 数，假定同 node 内所有 LLC 大小一致；在 Hygon C86-4G 7493 这类有 fused-off core slot 的拓扑上（每 node 四个 CCX 为 4/4/3/3 核，LLC 为 8/8/6/6 CPU），大 CCX 的 CPU 算出 `28/8=3`、小 CCX 的 CPU 算 `28/6=4`，同一 node 的 CPU 在各 NUMA 层应用不同的 imbalance 限制。补丁改为直接数父域的 sched_group 数（建域时每 LLC 一个 group），等大时与除法一致、不等大时给出一致计数；带 `Fixes:` 与实测表。
- sched-20261126（今天）：**Li kunyu 提议加一个 static key 开关**——在调度域初始化或重建时，若检测到非对称 LLC 布局就启用该 key 走新代码路径；key 默认关闭，保留原始代码路径（即默认不走新逻辑）。作者当日未回复，v1 无新版本。

## 背景与问题

（承接 <a class="article-ref" href="/lkm/2026/11/25/sched-20261125-026-sched-topology-count-llcs-per-node-from-the-sched-groups.html">sched-20261125-026</a>）`adjust_numa_imbalance()` 根据 LLC 的父域下有多少 LLC 来设置 `imb_numa_nr`，以便只有在本地 node 的所有 LLC 都被占用后任务才 spill 到另一 node。此前用 `sd_llc->parent->span_weight / sd_llc->span_weight` 估算该数目，隐含假设 node 内所有 LLC 大小相同。在 Hygon C86-4G 7493 上，每个 node 有四个 CCX，因每 node 两个 core slot 被 fused off，四个 CCX 分别有 4/4/3/3 核，对应 LLC 为 8/8/6/6 CPU（共 28 CPU）——落在较大 CCX 的 CPU 计算 `28 / 8 = 3` 个 LLC，其余 CPU 计算 `28 / 6 = 4` 个 LLC，同一 node 的 CPU 在每个 NUMA level 上应用不同的 imbalance 限制。`Fixes: e496132ebedd ("sched/fair: Adjust the allowed NUMA imbalance when SD_NUMA spans multiple LLCs")`。

今天 Li kunyu 的担忧是：对常见（对称 LLC）拓扑，新逻辑与原除法等价但仍有额外遍历/改动风险，因此建议用 static key 默认保持原路径、仅在检测到非对称 LLC 布局时才走新路径。

## 技术方案

（承接 <a class="article-ref" href="/lkm/2026/11/25/sched-20261125-026-sched-topology-count-llcs-per-node-from-the-sched-groups.html">sched-20261125-026</a>）在 `adjust_numa_imbalance()` 中不再做 span 权重相除，改为遍历父域的 sched_group 计数：

```c
sg = sd_llc->parent->groups;
do {
	nr_llcs++;
	sg = sg->next;
} while (sg != sd_llc->parent->groups);
```

理由：父域的 sched groups 由子域（每个 LLC 一个）构建，且在计算 `imb_numa_nr` 之前就存在，因此直接计数准确；所有 LLC 等大时结果与原除法一致，不等大时无论 CPU 位于哪个 CCX 都得到同一 node LLC 计数。改动 `kernel/sched/topology.c` +14/-2，并加注释说明 LLC 在 node 内可能不等大（如 CCX 部分 core 被 fused off）。

今日 Li kunyu 的替代/折中建议（原文要点）：

> add a static key switch. During scheduling-domain initialization or rebuild, if an asymmetric LLC layout is detected, enable the key and take the new code path. The key is disabled by default, so the original code path is retained.

即引入 static key：默认关闭、走原除法路径；在 sched domain 初始化/重建时检测到非对称 LLC 布局再开启、走新计数路径。作者未回应，补丁未更新。

## 版本演进与当前进展

*current_version: v1（2026-11-25，`<20261125-feat-sched-nr-llcs-v1-1-05f8e23a5f8f@linux.dev>`）*。

- 11-25：v1 发出（每 node 直接数 sched_group），附 Hygon 实测表。
- 11-26（今天）：Li kunyu 建议改为 static key 门控（默认原路径）；作者未回复，无 v2。

## Maintainer 意见与讨论焦点

- **Li kunyu（社区成员）**：提议用 static key 隔离新路径——默认关闭保留原除法，检测到非对称 LLC 布局时才启用新路径。其动机是避免对绝大多数对称拓扑引入行为/性能不确定性，属优化建议而非反对。
- 今日无维护者表态；作者未回复。
- 未决点：是否需要 static key（会引入静态分支与检测逻辑的复杂度），以及「非对称 LLC 布局」如何在 `sd_init`/重建阶段可靠检测。

## 合入评估

*likelihood=medium*。补丁很小、逻辑清晰、有 `Fixes:` 与实测，方向未见反对；但维护者尚未 review，且 Li kunyu 提出的 static key 门控意见需作者回应（接受或论证直接替换原逻辑更简单）。

*blocking_issues*：① 无维护者 review；② Li kunyu 的 static key 提议未获作者回应；③ 需确认 `sd_llc->parent->groups` 的遍历在各类拓扑（NUMA 关、SMT、多 partition）下都成立。

*next_action*：作者回应 Li kunyu（解释直接计数为何安全/或采纳 static key）；维护者评审并合入。

## 效果评估

- 11-25 实测表（Hygon C86-4G 7493）：原除法在不等大 CCX 上给出 3 vs 4 的不一致计数，改为数 sched_group 后所有 CPU 得到一致结果（具体数值表中列出；今日无新增数据）。
- 无性能数据。

## 我可以参与的点

- **review**：验证 `adjust_numa_imbalance()` 中父域 sched_group 计数在各类拓扑（单 LLC、多 NUMA node、SMT、cpuset partition）下与预期一致，并给出实测/`sched_domain` dump。
- **discussion**：就 Li kunyu 的 static key 提议给出权衡（额外检测复杂度 vs 默认路径纯粹性）。
- **testing**：在同类非对称 LLC 硬件（如 CCX 数不一致的 AMD/Hygon）上实测 NUMA imbalance 行为变化。

## 参考链接

- Li kunyu 今日建议: https://lore.kernel.org/all/71dc8425-c2bb-72ed-2627-186b6168d84e@open-hieco.net/
- v1 补丁: https://lore.kernel.org/all/20261125-feat-sched-nr-llcs-v1-1-05f8e23a5f8f@linux.dev/
- 前一日文章: <a class="article-ref" href="/lkm/2026/11/25/sched-20261125-026-sched-topology-count-llcs-per-node-from-the-sched-groups.html">sched-20261125-026</a>
