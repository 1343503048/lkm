# sched/topology: Count LLCs per node from the sched groups

## TL;DR

Qiliang Yuan 修 `adjust_numa_imbalance()` 计算 `imb_numa_nr` 时的一个假设缺陷：原代码用父域 span 权重除以 LLC span 权重估算 node 内 LLC 数，假定同 node 内所有 LLC 大小一致。在 Hygon C86-4G 7493 这类存在 fused-off core slot 的拓扑上（每 node 四个 CCX 为 4/4/3/3 核，LLC 为 8/8/6/6 CPU），大 CCX 的 CPU 算出 28/8=3、小 CCX 的 CPU 算出 28/6=4，同一 node 的 CPU 在各 NUMA 层应用不同的 NUMA imbalance 限制。补丁改为直接数父域的 sched_group 数（建域时每 LLC 一个 group），所有 LLC 等大时与除法结果一致，不等大时给出一致计数。带 `Fixes:` 与实测表。

## 背景与问题

`adjust_numa_imbalance()` 根据 LLC 的父域下有多少 LLC 来设置 `imb_numa_nr`，以便只有在本地 node 的所有 LLC 都被占用后任务才 spill 到另一 node。此前用 `sd_llc->parent->span_weight / sd_llc->span_weight` 估算该数目。该除法隐含假设 node 内所有 LLC 大小相同；在 Hygon C86-4G 7493 上，每个 node 有四个 CCX，因每 node 两个 core slot 被 fused off，四个 CCX 分别有 4、4、3、3 核，对应 LLC 为 8、8、6、6 CPU（共 28 CPU）。于是落在较大 CCX 的 CPU 计算 `28 / 8 = 3` 个 LLC，其余 CPU 计算 `28 / 6 = 4` 个 LLC，同一 node 的 CPU 在每个 NUMA level 上应用不同的 imbalance 限制。`Fixes: e496132ebedd ("sched/fair: Adjust the allowed NUMA imbalance when SD_NUMA spans multiple LLCs")`。

## 技术方案

在 `adjust_numa_imbalance()` 中不再做 span 权重相除，改为遍历父域的 sched_group 计数：

```c
sg = sd_llc->parent->groups;
do {
	nr_llcs++;
	sg = sg->next;
} while (sg != sd_llc->parent->groups);
```

理由：父域的 sched groups 由子域（每个 LLC 一个）构建，且在计算 `imb_numa_nr` 之前就存在，因此直接计数是准确的；所有 LLC 等大时结果与原除法一致，不等大时无论 CPU 位于哪个 CCX 都得到同一 node LLC 计数。改动 `kernel/sched/topology.c` +14/-2，并加注释说明 LLC 在 node 内可能不等大（例如 CCX 部分 core 被 fused off）。未提及被放弃的备选方案。

## 版本演进与当前进展

*current_version: v1（2026-11-25，`<20261125-feat-sched-nr-llcs-v1-1-05f8e23a5f8f@linux.dev>`）*。v1 刚发出，暂无 review 意见。

## Maintainer 意见与讨论焦点

当日无维护者回帖。补丁带 `Fixes:` 标签、base-commit `c47af85667065c6dd5b79564203c2d29948ef60e`，并用 KVM guest 复现与 debugfs 读数支撑。无 NAK、无争议；等待 sched/NUMA 维护者评审是否接受以 sched_group 遍历取代乘法除法。

## 合入评估

*likelihood=medium*。修复根因明确、改动小、带 `Fixes:` 与实测数据，且解决「同 node 不同 CPU 得到不同 imbalance 限制」的不一致；但刚发出无 review，需确认遍历 `parent->groups` 的开销（初始化路径）与在各类非对称拓扑/NUMA 层级上 group 构建时机确实早于 `adjust_numa_imbalance()`，以及是否已有更合适的现成计数。*blocking_issues*：暂无硬阻塞，待维护者 review。*next_action*：等待 Peter/Ingo 等评审；作者可补充更多非对称（SNC/NPS）拓扑验证。

## 效果评估

作者在 KVM guest（2 sockets × 2 nodes，SLIT 15/25/27，offline 掉 fused-off core slots）上用测试用 debugfs 文件读取每个域的 `imb_numa_nr`（4-core CCX 的变化）：

| domain (CPUs) | 补丁前，4-core CCX | 补丁前，3-core CCX | 补丁后 | 变化 |
|---|---|---|---|---|
| NODE (28) | 3 | 4 | 4 | +33% |
| NUMA (56) | 3 | 4 | 4 | +33% |
| NUMA (84) | 3 | 4 | 4 | +33% |
| NUMA (112) | 6 | 8 | 8 | +33% |

即修补后同一 node 内不同 CCX 的 CPU 用一致的限制；3-core CCX 路径原本就是正确值，4-core CCX 提高 33%。

## 我可以参与的点

- **testing**：在 Intel SNC、AMD NPS、其他 CCX 不等大（fused off）硬件上验证 `imb_numa_nr` 一致性，并跑 NUMA 负载观察 spill 行为与性能影响。
- **review**：确认 `sd_llc->parent->groups` 在 `adjust_numa_imbalance()` 调用时已完整建立（含 hotplug 后重建 sched domain 的场景），以及循环遍历 group 的开销可接受。
- **testing**：回归所有 LLC 等大拓扑，验证 `imb_numa_nr` 与旧除法结果完全一致、无行为变化。

## 参考链接

- v1 补丁: https://lore.kernel.org/all/20261125-feat-sched-nr-llcs-v1-1-05f8e23a5f8f@linux.dev/

---
id: sched-20261125-026
date: '2026-11-25'
subject: "sched/topology: Count LLCs per node from the sched groups"
subsystem: sched
type: fix
status: under_review
severity: medium
thread_root_msgid: "<20261125-feat-sched-nr-llcs-v1-1-05f8e23a5f8f@linux.dev>"
lore_url: "https://lore.kernel.org/all/20261125-feat-sched-nr-llcs-v1-1-05f8e23a5f8f@linux.dev/"
authors: [Qiliang Yuan]
maintainers_involved: []
current_version: v1
patch_series:
  - version: v1
    msgid: "<20261125-feat-sched-nr-llcs-v1-1-05f8e23a5f8f@linux.dev>"
    date: '2026-11-25'
    summary: "adjust_numa_imbalance() 改数父域 sched_group 得到 node 内 LLC 数，修不等大 CCX 下计数不一致"
    review_outcome: "刚发出，暂无 review"
upstream_commit: null
fixes_commit: "e496132ebedd"
merged_branch: null
merge_assessment:
  likelihood: medium
  blocking_issues:
    - "等待维护者 review；需确认 parent->groups 构建时机与遍历开销"
  next_action: "等待 Peter/Ingo 等评审，补充 SNC/NPS 等非对称拓扑验证"
contribution_opportunities:
  - kind: testing
    description: "在 SNC/NPS/fused-off 硬件验证 imb_numa_nr 一致性与 NUMA spill 性能"
  - kind: review
    description: "确认 sched_group 构建时机（含 hotplug 重建）与遍历开销"
  - kind: testing
    description: "回归所有等大 LLC 拓扑与旧除法结果完全一致"
generated_at: "2026-11-26T00:57:00+08:00"
source_email_count: 1
related_articles: []
tags: [topology, numa_balancing, load_balance]
---
