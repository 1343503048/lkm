---
id: sched-20261216-011
date: '2026-12-16'
subject: 'x86, sched, mm: Speed up CPU hotplug on large systems'
subsystem: sched
type: feature
status: under_review
severity: none
thread_root_msgid: <20261019011446.834487-1-pasha.tatashin@soleen.com>
lore_url: https://lore.kernel.org/all/20261019011446.834487-1-pasha.tatashin@soleen.com/
authors: []
maintainers_involved: []
current_version: v2
patch_series:
- version: v2
  msgid: <20261019011446.834487-1-pasha.tatashin@soleen.com>
  date: '2026-10-19'
  summary: 8 补丁跨 x86/sched/mm 系列加速大系统 CPU hotplug 与 sched domain 构建；patches 5-7 为
    sched 优化
  review_outcome: 'Saurabh Singh Sengar 报告 Hyper-V 640 vCPU boot 测 sched_init_smp
    85ms→35ms，给 Tested-by # 5/8-7/8；未测 hotplug；无维护者表态'
upstream_commit: null
fixes_commit: null
merged_branch: null
merge_assessment:
  likelihood: unknown
  blocking_issues:
  - 本日缓存未获取 cover/补丁正文，无法评估完整实现与 review 状态
  - 缺 sched/x86/mm 维护者评审意见
  - 仅有 boot 测试，未测试 CPU hotplug 实际路径
  next_action: 等待各子系统维护者 review 并补充 CPU hotplug 测试与完整补丁内容
contribution_opportunities:
- kind: testing
  description: 在大 CPU/多 NUMA 系统补测 CPU hotplug 耗时与正确性并回帖数据
- kind: review
  description: 审阅 patches 5-7 对 sched domain 构建/重建的并发与锁语义
generated_at: '2026-12-16T23:59:00+08:00'
source_email_count: 1
related_articles: []
tags:
- topology
- x86
- perf
title: 'x86, sched, mm: Speed up CPU hotplug on large systems'
layout: article
---

## TL;DR
跨 x86/sched/mm 的 8 补丁系列 [PATCH v2 0/8] 加速大系统 CPU hotplug/调度域构建；Saurabh Singh Sengar 本日回帖给出启动测试：Hyper-V 640 vCPU（AMD EPYC 9965，10 NUMA 节点）上 patches 5-7 把 `sched_init_smp()` 从 85 ms 降到 35 ms（3 次 boot 均值），无新 warning，给出 Tested-by # 5/8-7/8（仅 boot，未测 CPU hotplug）；本日无维护者 review。

## 背景与问题
大 CPU 数量系统上 CPU hotplug 与启动阶段的 sched domain 构建会成为明显开销：`sched_init_smp()` 需要为所有 CPU 建立调度域。该 8 补丁 v2 系列跨 x86、sched、mm 三个子系统优化这些路径，其中 patches 5-7 属于调度域优化，目标是把大系统 hotplug/boot 时的调度域重建成本降下来。

## 技术方案
系列共 8 补丁（patch 5-8 涉及 sched，patch 5-7 被本次测试覆盖），但本日缓存仅包含测试回复，未包含补丁正文/cover 详细内容，具体实现细节未获取到。已知目标是加速大系统 CPU hotplug 与启动时的 sched domain 构建；Saurabh Sengar 在 v7.3 基础树上仅叠加 patches 5-7 测得 `sched_init_smp()` 耗时下降。

## 版本演进与当前进展
*current_version: v2（<20261019011446.834487-1-pasha.tatashin@soleen.com>，2026-10-19）*。

- v2 8 补丁系列发出；本日（2026-12-16）Saurabh Singh Sengar 回帖报告 boot 测试数据并加 Tested-by # 5/8-7/8。
- 本日缓存无新版本或其他 review；补丁提交者姓名未在邮件正文中出现（thread root msgid 属于 pasha.tatashin@soleen.com）。

## Maintainer 意见与讨论焦点
- **本日无维护者表态**。
- **Saurabh Singh Sengar（测试者）**：提供 Hyper-V 640 vCPU boot 数据，给 `Tested-by: Saurabh Sengar <ssengar@linux.microsoft.com> # 5/8-7/8, boot`；明确没有测试 CPU hotplug 本身。
- 无反对意见，但缺 sched/x86/mm 维护者评审。

## 合入评估
*likelihood=unknown*。目前仅有第三方 boot 测试数据，缺补丁正文内容与维护者意见。*blocking_issues*：① 本日缓存未获取 cover/补丁正文，无法评估系列完整实现与 review 状态；② 缺 sched/x86/mm 维护者评审意见；③ Saurabh 只测 boot，未测试实际 CPU hotplug 路径。*next_action*：等待各子系统维护者 review，并补充 hotplug 场景测试与完整补丁内容。

## 效果评估
- Saurabh Singh Sengar 的测试：Hyper-V guest，640 vCPUs（AMD EPYC 9965，10 NUMA 节点），基于 v7.3 树叠加 patches 5-7，`sched_init_smp()` 从 **85 ms → 35 ms**（每项 3 次 boot 均值）；boot 日志无新 warning；未测试 CPU hotplug。
- 无其他性能数据。

## 我可以参与的点
- **testing**：在大 CPU 系统（640+ vCPU、多 NUMA）上补测 CPU hotplug 路径的耗时/正确性，并把数据回帖。
- **review**：审阅 patches 5-7 对 sched domain 构建/重建的并发与锁语义；补齐 cover 与各补丁内容后再评估。

## 参考链接
- v2 cover: https://lore.kernel.org/all/20261019011446.834487-1-pasha.tatashin@soleen.com/
- Saurabh Singh Sengar 测试回复: https://lore.kernel.org/all/ayGSXCel82tmLhd0@linuxonhyperv3.guj3yctzbm1etfxqx2vob5hsef.xx.internal.cloudapp.net/
