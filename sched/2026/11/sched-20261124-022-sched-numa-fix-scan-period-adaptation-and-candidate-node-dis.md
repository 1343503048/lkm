# sched/numa: Fix scan period adaptation and candidate node distance

## TL;DR

Herman Semenoff 发单补丁修两处 NUMA balancing 逻辑缺陷：① `update_task_scan_period()` 中自 `37ec97deb3a8`（"sched/numa: Slow down scan rate if shared faults dominate"）起，`ps_ratio`（private/(private+shared)）与 `lr_ratio`（local/(local+remote)）在条件分支里被弄反、共享 fault 检查误用 `lr_ratio`、加速分支 `diff = -(NUMA_PERIOD_THRESHOLD - max(lr_ratio, ps_ratio)) * period_slot` 在 `ps_ratio > threshold` 时变成正值反而降速、且 `local+remote==0`/`private+shared==0` 时有除零风险；② `task_numa_migrate()` 的候选节点循环在 `env.dst_nid = nid` 之前就调用 `node_distance(env.src_nid, env.dst_nid)`，实际查询的是上一个节点的距离而非候选节点 `nid`。补丁修正条件分支、补零保护、把 `dist` 改为 `node_distance(env.src_nid, nid)`。作者在 2×Xeon E5-2699 v3（72 CPU，2 NUMA 节点）上报告 `perf bench numa mem` 吞吐 16.165→27.247 GB/sec（+68.5%）、时延 2.227→1.321 ns/byte（-40.6%），`perf bench sched messaging` 无回退（1.783s vs 1.802s）。

## 背景与问题

`update_task_scan_period()` 中 `37ec97deb3a8` 的意图是：内存已主要在本地或访问被多任务共享时增大扫描周期（降速），在 private fault 命中远端页时加速扫描。作者列举实现中的严重反向：

1. `ps_ratio`（private 占比）与 `lr_ratio`（local 占比）在条件分支里被互换——第一个分支写着「Most memory accesses are local」却检查 `ps_ratio >= NUMA_PERIOD_THRESHOLD`，导致内存主要在远端但 private 访问为主的任务反而降速而不是加速；
2. 共享 fault 检查用的是 `lr_ratio >= NUMA_PERIOD_THRESHOLD`，而不是判断 shared 是否占主导；
3. 本意加速的 fallback 分支用 `diff = -(NUMA_PERIOD_THRESHOLD - max(lr_ratio, ps_ratio)) * period_slot`，当 `ps_ratio > threshold` 时 `diff` 为正，进一步降速而不是减小 period；
4. `local + remote == 0` 或 `private + shared == 0` 时存在除零可能。

另外，`task_numa_migrate()` 里 `for_each_node_state(nid, N_CPU)` 候选节点循环中，`dist = node_distance(env.src_nid, env.dst_nid)` 在 `env.dst_nid = nid` 之前求值，查的是上一个节点而非候选节点 `nid` 的距离。

## 技术方案

单补丁（kernel/sched/fair.c，+10/-8）：

- `task_numa_migrate()`：`dist = node_distance(env.src_nid, nid)`；
- `update_task_scan_period()`：零保护条件扩展为 `local + remote == 0 || private + shared == 0 || local + shared == 0 || p->numa_faults_locality[2]` 时降速（`numa_scan_period` 翻倍，封顶 `numa_scan_period_max`）；
- 修正分支：
  - 本地为主（`lr_ratio >= NUMA_PERIOD_THRESHOLD`）：`slot = lr_ratio - NUMA_PERIOD_THRESHOLD; if (!slot) slot = 1; diff = slot * period_slot;`（降速）；
  - 共享为主（`ps_ratio <= NUMA_PERIOD_SLOTS - NUMA_PERIOD_THRESHOLD`）：`slot = (NUMA_PERIOD_SLOTS - NUMA_PERIOD_THRESHOLD) - ps_ratio; if (!slot) slot = 1; diff = slot * period_slot;`（降速）；
  - 加速分支：`diff = -(NUMA_PERIOD_THRESHOLD - lr_ratio) * period_slot;`；
- `numa_scan_period` 仍通过 `clamp()` 约束在 min/max 之间。

## 版本演进与当前进展

*current_version: v1（2026-11-24，`<CAMnMt5Zoj5z1nqcPCp7na72se9f19Ch7SaXBBtzJ_kp49FMLTQ@gmail.com>`，单补丁）*。首版发出，当日无 review。补丁由作者（邮件 From/Date 头显示由 `4968f8e10002092fd82056772e5a8fc8927a3ff4 Mon Sep 17 00:00:00 2001` 手工生成格式）提交，含多组 `Signed-off-by`。

## Maintainer 意见与讨论焦点

当日缓存无维护者/社区回帖。潜在讨论点：`37ec97deb3a8` 的原始作者与 sched/numa 维护者（Peter Zijlstra、Raghavendra K T、Bharata B Rao 等）需确认这些「反向」是否确为 bug 而非刻意设计（尤其 `lr_ratio` vs `ps_ratio` 的分支语义与 `ps_ratio <= NUMA_PERIOD_SLOTS - NUMA_PERIOD_THRESHOLD` 的判定形式）；补丁中 `task_numa_migrate()` 的 `node_distance(env.src_nid, nid)` 修正在 NUMA_BACKPLANE 拓扑下的 `taskweight` 计算影响也需评估。

## 合入评估

*likelihood=medium*。两处问题逻辑清晰、有 commit 指向与 benchmark 数据；但当日无 review，且此类长期存在的扫描周期逻辑反转可能牵涉性能权衡（原实现或许是多次调参后的结果），需 NUMA 维护者确认预期语义。*blocking_issues*：无 review；需确认 `lr_ratio`/`ps_ratio` 分支语义与零保护对现有 NUMA 负载的影响。*next_action*：等 sched/numa 维护者评审，作者可补 NUMA_BACKPLANE 拓扑下的距离修正验证数据。

## 效果评估

作者自测（server motherboard LGA 2011-3 Lenovo RD450X，2×Intel Xeon E5-2699 v3 Haswell，72 CPU，2 NUMA 节点，SLIT 距离 10/21）：

- `perf bench numa mem`（36 线程，2 节点）：吞吐 16.165 GB/sec → 27.247 GB/sec（+68.5%）；时延 2.227 ns/byte → 1.321 ns/byte（-40.6%）；
- `perf bench sched messaging`：无回退（1.783s vs 1.802s）。

均为作者自测，未见第三方复现。

## 我可以参与的点

- **review**：核对 `update_task_scan_period()` 修正后的分支覆盖与语义（尤其 `ps_ratio <= NUMA_PERIOD_SLOTS - NUMA_PERIOD_THRESHOLD` 与 `lr_ratio` 分母为 0 的边界），确认与 `37ec97deb3a8` 原意一致。
- **testing**：在 NUMA_BACKPLANE 与多节点（3+ 节点）系统上跑 `perf bench numa mem` 与自定义 private/shared fault 比例负载，验证扫描周期变化与 `node_distance` 修正的效果。

## 参考链接

- lore thread: https://lore.kernel.org/all/CAMnMt5Zoj5z1nqcPCp7na72se9f19Ch7SaXBBtzJ_kp49FMLTQ@mail.gmail.com/

---
id: sched-20261124-022
date: '2026-11-24'
subject: "sched/numa: Fix scan period adaptation and candidate node distance"
subsystem: sched
type: fix
status: under_review
severity: medium
thread_root_msgid: "<CAMnMt5Zoj5z1nqcPCp7na72se9f19Ch7SaXBBtzJ_kp49FMLTQ@mail.gmail.com>"
lore_url: "https://lore.kernel.org/all/CAMnMt5Zoj5z1nqcPCp7na72se9f19Ch7SaXBBtzJ_kp49FMLTQ@mail.gmail.com/"
authors: [Herman Semenoff]
maintainers_involved: []
current_version: v1
patch_series:
  - version: v1
    msgid: "<CAMnMt5Zoj5z1nqcPCp7na72se9f19Ch7SaXBBtzJ_kp49FMLTQ@mail.gmail.com>"
    date: '2026-11-24'
    summary: "修正 update_task_scan_period 的 lr/ps 分支反转、共享判定、加速符号与除零保护；task_numa_migrate 用 node_distance(src, nid)"
    review_outcome: "暂无 review"
upstream_commit: null
fixes_commit: null
merged_branch: null
merge_assessment:
  likelihood: medium
  blocking_issues: ["无 review 表态", "需确认原实现语义与现有 NUMA 负载影响"]
  next_action: "等 sched/numa 维护者评审；可补 NUMA_BACKPLANE 下距离修正验证数据"
contribution_opportunities:
  - kind: review
    description: "核对扫描周期分支修正与零保护边界是否与 37ec97deb3a8 原意一致"
  - kind: testing
    description: "NUMA_BACKPLANE 与 3+ 节点系统上验证扫描周期变化与 node_distance 修正"
generated_at: "2026-11-25T09:00:00+08:00"
source_email_count: 1
related_articles: []
tags: [numa_balancing, perf]
---
