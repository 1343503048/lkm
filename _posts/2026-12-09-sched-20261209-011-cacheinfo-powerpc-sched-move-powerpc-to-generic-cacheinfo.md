---
id: sched-20261209-011
date: '2026-12-09'
subject: 'cacheinfo, powerpc, sched: Move powerpc to generic cacheinfo'
subsystem: sched
type: feature
status: under_review
severity: none
thread_root_msgid: <20261209141544.388107-1-sshegde@linux.ibm.com>
lore_url: https://lore.kernel.org/all/20261209141544.388107-1-sshegde@linux.ibm.com/
authors:
- Shrikanth Hegde
maintainers_involved: []
current_version: v3
patch_series:
- version: v1
  msgid: <20261118163639.890546-6-sshegde@linux.ibm.com>
  date: '2026-11-18'
  summary: 5 补丁系列：PowerPC 迁移 generic cacheinfo；sched/topology 删除 llc_bytes 过期注释
  review_outcome: 当日无 review（sched 侧仅捕获 5/5）
- version: v2
  msgid: <20261127152242.306333-1-sshegde@linux.ibm.com>
  date: '2026-11-27'
  summary: 6 补丁：cacheinfo 自定义 ID/统一 d-cache/teardown-rebuild、PowerPC CPUHP 顺序调整、迁移与注释更新
  review_outcome: LPM 未测、作者休假前发出；暂无 sched 维护者 review
- version: v3
  msgid: <20261209141544.388107-1-sshegde@linux.ibm.com>
  date: '2026-12-09'
  summary: 6 补丁：不跨 DT 更新持写锁、用 cache-size 计算统一叶子、处理 stale dev->of_node、改用 of_cpu_device_node_get；补
    LPM/DLPAR 测试表
  review_outcome: 发出并询问跨树合并路径与 hotplug/sched 维护者意见；当日无回复
upstream_commit: null
fixes_commit: null
merged_branch: null
merge_assessment:
  likelihood: medium
  blocking_issues:
  - 缺少 drivers/base/cacheinfo、powerpc、hotplug 与 sched 维护者 review/ack
  - 跨树合并路径未定（cacheinfo.c、CPUHP 新状态、sched/topology patch 6/6）
  - generic cacheinfo 扩展 vs arch_llc_bytes hook 路线仍需维护者认可
  next_action: 等待各子系统维护者回复合并路径与 review；按意见可能拆分或调整，sched patch 6/6 可随 powerpc 树或单独发出
contribution_opportunities:
- kind: testing
  description: 在 PowerPC LPAR/PowerNV 的 DLPAR、LPM 迁移与未 online CPU 场景验证 cacheinfo 与
    llc_bytes，覆盖 v3 新改动
- kind: review
  description: 审阅 cacheinfo 扩展、CPUHP_AP_POWERPC_OF_NODE_ONLINE 顺序与 sched/topology
    注释更新
- kind: discussion
  description: 推动明确跨子系统合并路径及 cacheinfo 扩展 vs arch hook 路线取舍
generated_at: '2026-12-09T23:59:00+08:00'
source_email_count: 2
related_articles:
- sched-20261119-010
- sched-20261127-019
tags:
- topology
title: 'cacheinfo, powerpc, sched: Move powerpc to generic cacheinfo'
layout: article
---

## TL;DR

本文为增量更新，完整脉络见下。

- <a class="article-ref" href="/lkm/2026/11/19/sched-20261119-010-sched-topology-remove-stale-comment-around-llc-bytes-on-powe.html">sched-20261119-010</a>：Shrikanth Hegde（IBM）发 5 补丁系列的最后一枚 sched 侧补丁：PowerPC 现已填充 generic cacheinfo（前 4 枚多半是 arch/powerpc 侧改动），`get_effective_llc_bytes()` 已能在 PowerPC 上读取 LLC size，故删除 `sched_update_llc_bytes()` 上方「PowerPC 上 `get_effective_llc_bytes()` 恒返回 0、因而 cache-aware 调度在 PowerPC 上被禁用」的过期注释。纯注释清理，7 行删除，无功能变更。当日未见 review。
- <a class="article-ref" href="/lkm/2026/11/27/sched-20261127-019-cacheinfo-powerpc-sched-move-powerpc-to-generic-cacheinfo.html">sched-20261127-019</a>：**系列重发为 v2（6 补丁）**，cover subject 变为 `cacheinfo, powerpc, sched: Move powerpc to generic cacheinfo`。v2 相对 v1：增加 generic cacheinfo 完整 teardown 与事务性 rebuild helper（应对 pSeries LPM 固件拓扑替换与 DLPAR 移除/添加）、LPM 期间持 CPU hotplug 写锁、新增排在 generic cacheinfo 之前的 PowerPC CPUHP 状态保证 DLPAR 新 CPU 的 `cpu_dev->of_node` 已关联、清理 DLPAR 失败/移除后的 cache 状态。patch 6/6 仍为 `sched/topology: Remove stale comment around llc_bytes on powerpc`，注释更新为同时提及 `cacheinfo_rebuild_all()`/`cacheinfo_teardown_all()`。作者在 PowerVM LPAR（Dedicated/Shared）与 PowerNV（Power9）测试通过（LPM teardown/rebuild 未测），并说明接下来休假两周、等 LPM 测试结果后再更新线程。
- sched-20261209（今天）：**v3 发出（6 补丁）**，回应 v2 的 sashiko 与并发意见：① 不在 device tree 更新期间持有写锁（可能运行很久）；② 统一 cache 叶子计算改用 `cache-size`；③ 处理从未 online 过、或 DLPAR 移除/加入时带不同固件节点的 stale `dev->of_node`（在 online 前检查并更新引用）；④ 改用 `of_cpu_device_node_get` 而非 `of_get_cpu_node`，因为新的 hotplug state 总会在 cache_info hotplug handler 前设置好。作者补上 LPM cacheinfo teardown/rebuild、DLPAR 增删、带 lockdep 等 12 项测试结果（多数 Success，标 `*` 者为 v2 版本测过；未标星的 v3 路径 LPM teardown/rebuild 等显示 Success）。cover 同时抛出路由问题：`drivers/base/cacheinfo.c` 改动能否经 powerpc 树、新增 `CPUHP_AP_POWERPC_OF_NODE_ONLINE`（powerpc only）能否经 powerpc 树、以及 patch 6 的 `sched/topology.c` 注释删除是经 powerpc 树还是单独发；当日缓存暂无回复。

## 背景与问题

- <a class="article-ref" href="/lkm/2026/11/19/sched-20261119-010-sched-topology-remove-stale-comment-around-llc-bytes-on-powe.html">sched-20261119-010</a> / <a class="article-ref" href="/lkm/2026/11/27/sched-20261127-019-cacheinfo-powerpc-sched-move-powerpc-to-generic-cacheinfo.html">sched-20261127-019</a>：在 PowerPC 上启用 Cache Aware Scheduling（带 `llc_override` 内核参数）时，调度器通过 `get_effective_llc_bytes()` 获取有效 LLC 容量，而该函数依赖 generic cacheinfo；PowerPC 维护独立 cacheinfo 实现且不填充 `struct cpu_cacheinfo`，导致 `llc_bytes` 为 0，byte-capacity 检查在进程有可见内存占用后实际上禁用了 cache-aware placement。作者选择把 PowerPC 迁到 generic cacheinfo（而非在 arch 中加 physical LLC size fallback），同时移除 PowerPC 独立 cache sysfs 接口。`kernel/sched/topology.c` 的 `sched_update_llc_bytes()` 上方过时注释声称 PowerPC 不走 generic cacheinfo、`get_effective_llc_bytes()` 返回 0，迁移后该前提不成立。v2 进一步指出 PowerPC 固件 cache node 不总对应一个硬件 cache 实例（如 Power11 一个 firmware CPU node 可代表 8 threads，`ibm,thread-groups` 分成两个 SMT4 共享 cache 组），且 pSeries LPM 会在运行时替换固件拓扑、DLPAR 会摘除/添加 CPU 及其 cache node，需要 generic cacheinfo 支持自定义 ID、统一 cache 描述、teardown/rebuild 与正确的 CPUHP 顺序。
- sched-20261209（今天）：v3 针对 v2 review（sashiko 及并发/生命周期关注）修补：持写锁跨 device tree 更新风险、统一 cache 叶子大小取值来源、CPU 从未 online / DLPAR 换不同 FW node 时 `dev->of_node` 可能陈旧、以及 `of_get_cpu_node` 与新增 hotplug state 的配合问题；并通过扩展测试覆盖 LPM 与 DLPAR 场景。

## 技术方案

- <a class="article-ref" href="/lkm/2026/11/19/sched-20261119-010-sched-topology-remove-stale-comment-around-llc-bytes-on-powe.html">sched-20261119-010</a>：v1 patch 5/5 删除 `sched_update_llc_bytes()` 上方 7 行过期注释（含「get_effective_llc_bytes() returns 0 on PowerPC」「PowerPC does not use the generic cacheinfo framework」等），保留函数说明；无行为变化。
- <a class="article-ref" href="/lkm/2026/11/27/sched-20261127-019-cacheinfo-powerpc-sched-move-powerpc-to-generic-cacheinfo.html">sched-20261127-019</a>：v2 六补丁（9 文件 +368/-953）：1 `cacheinfo: Allow architectures to provide custom cache IDs`（架构可基于物理 cache-sharing 拓扑提供 cache ID）；2 `cacheinfo: Support unified caches described by d-cache properties`（通用 cacheinfo 读取 PowerPC `d-cache-*` 属性并保留 `CACHE_TYPE_UNIFIED`）；3 `cacheinfo: Add firmware topology replacement helpers`（pSeries LPM 与 DLPAR 的显式整树 teardown/rebuild helper，在 CPU hotplug 写锁下替换）；4 `powerpc: Set CPU device OF node before generic cacheinfo setup`（新增紧邻 `CPUHP_AP_BASE_CACHEINFO_ONLINE` 之前的 PowerPC CPUHP 状态，确保 DLPAR 新 CPU 初始化时 `cpu_dev->of_node` 已关联，离线反序执行）；5 `powerpc/cacheinfo: Move to generic cacheinfo`（迁移主体并删除 `arch/powerpc/kernel/cacheinfo.h`）；6 `sched/topology: Remove stale comment around llc_bytes on powerpc`（删除过期注释并更新 `sched_update_llc_bytes()` 注释提及 `cacheinfo_rebuild_all()`/`cacheinfo_teardown_all()`，+2/-9）。作者提示若 generic cacheinfo 扩展有争议，可能退回 `arch_llc_bytes` hook 方案。
- sched-20261209（今天）：**v3（9 文件 +394/-954，base `powerpc/next-test 80bdafc64130`）**相对 v2 的改动：① 不在 device tree 更新期间持写锁（DT update 可能耗时很长）；② 统一 cache 叶子计算改用 `cache-size`；③ 对从未 online 的 CPU 及 DLPAR 移除/加入不同 FW node 的 CPU，online 前检查并更新 `dev->of_node` 引用，避免 stale `dev->of_node`；④ 使用 `of_cpu_device_node_get` 替代 `of_get_cpu_node`，因为新增的 hotplug state 总会在 cache_info hotplug handler 前设置好该引用。patch 6/6 仍为 `sched/topology: Remove stale comment around llc_bytes on powerpc`：删除「get_effective_llc_bytes() returns 0 on PowerPC」等 stale comment，并把 `sched_update_llc_bytes()` 注释更新为「Called from cacheinfo_cpu_online(), cacheinfo_cpu_pre_down(), cacheinfo_rebuild_all(), cacheinfo_teardown_all with cpu hotplug lock held.」。系列仍包含上述 6 补丁结构，作者说明大量代码与 changelog 在 AI 辅助下完成并经人工复核。

## 版本演进与当前进展

*current_version: v3（2026-12-09，`<20261209141544.388107-1-sshegde@linux.ibm.com>`，6 补丁）*。

- **v1**（2026-11-18/19 发出，`<20261118163639.890546-6-sshegde@linux.ibm.com>` 等）：5 补丁系列，本日缓存仅捕获 sched 侧 patch 5/5 注释清理，无 review。
- **v2**（2026-11-27，`<20261127152242.306333-1-sshegde@linux.ibm.com>`，6 补丁）：重组为 `cacheinfo, powerpc, sched` 系列，新增 cacheinfo 扩展与 CPUHP 调整；当日无 sched 维护者 review，作者预告休假并要求 LPM 测试。
- **v3**（2026-12-09，今天）：按 sashiko/并发意见修 4 点（不跨 DT 更新持写锁、`cache-size`、stale `dev->of_node`、`of_cpu_device_node_get`），补上 LPM teardown/rebuild 等测试表，并询问 drivers/base、CPUHP、sched/topology patch 6/6 的合并路径；本日暂无回复。

## Maintainer 意见与讨论焦点

本日缓存暂无 review 或维护者回复（v2 亦无 sched 侧 review）。作者在 cover 中提出的待决路由/维护者关注点：
- 给 drivers/base maintainers 与 Sudeep：`drivers/base/cacheinfo.c` 改动能否经 powerpc 树走，或需拆分（拆分可能因缺少上下文而令人困惑）；
- 给 Thomas Gleixner、Peter Zijlstra：新增的 `CPUHP_AP_POWERPC_OF_NODE_ONLINE` hotplug state（patch 4）为 powerpc 专用，能否经 powerpc 树；
- 给 Peter Zijlstra、Ingo Molnar：patch 6 删除 `sched/topology.c` 中 powerpc 注释，是经 powerpc 树还是单独后发。
- 潜在技术争议（前序提出，未解决）：generic cacheinfo 增加扩展的路线 vs 退回 `arch_llc_bytes` hook；错误处理边界下消费者可能看到 stale cache info；不同 PowerPC 平台 device tree quirk 覆盖度。

## 合入评估

*likelihood=medium*。v3 已回应 v2 的并发与生命周期问题、并补齐 LPM/DLPAR 测试表，sched 侧 patch 6/6 仅为注释清理、风险低；但整个系列跨 drivers/base、powerpc、sched、cpuhotplug 多子系统，仍需各维护者认可合并路径，且缺少 sched 侧明确 review。*blocking_issues*：① 缺 drivers/base/cacheinfo、powerpc、hotplug 与 sched 维护者 review/ack；② 跨树合并路径未定（cover 三个问题）；③ generic cacheinfo 扩展路线是否被接受（否则退回 arch hook）。*next_action*：等待各维护者回复合并路径与 review；作者按意见可能拆分或调整；sched patch 6/6 可在 powerpc 树带或单独发出。

## 效果评估

本系列无性能 benchmark。v3 测试结果（全部在 powerpc 上，`*` 表示用 v2 版本测过）：
- Normal boot on dedicated LPARs — Success
- Normal boot on shared LPARs — Success
- Normal boot with lockdep on dedicated — Success *
- CPU Hotplug (Dedicated and Shared LPAR) — Success
- CPU Hotplug with lockdep — Success *
- LPM cacheinfo teardown and rebuild — Success
- DLPAR CPU remove and add — Success
- DLPAR CPU remove and add with lockdep — Success *
- DLPAR add logical CPUs not present at boot — Success
- DLPAR reuse free CPUid from different node — Success *
- Normal boot on PowerNV — Success *
- CPU hotplug on PowerNV — Success *

作者声明测试用例验证 cache 值是否保持（「The testcases are covered and marked as success if cache values are preserved」），并声明对 generic cacheinfo 改动不影响其它架构尽最大理解。

## 我可以参与的点

- **testing**：在 PowerPC LPAR（dedicated/shared）、PowerNV、DLPAR 热插拔与 LPM 迁移场景验证 generic cacheinfo 数值与 cache-aware scheduling 的 `llc_bytes`，特别是 v3 新改的 `cache-size`、`of_cpu_device_node_get` 与未 online CPU 路径，并把日志回帖。
- **review**：审阅 `drivers/base/cacheinfo.c` 扩展（自定义 ID、统一 d-cache、teardown/rebuild、写锁范围）与 `CPUHP_AP_POWERPC_OF_NODE_ONLINE` 顺序，以及 sched/topology patch 6/6 注释准确性。
- **discussion**：在列表上推动明确跨子系统合并路径（powerpc 树 vs 拆分）及 generic cacheinfo 扩展 vs arch hook 的路线取舍。

## 参考链接

- v3 cover: https://lore.kernel.org/all/20261209141544.388107-1-sshegde@linux.ibm.com/
- v3 patch 6/6（sched/topology）: https://lore.kernel.org/all/20261209141544.388107-7-sshegde@linux.ibm.com/
- v2 cover: https://lore.kernel.org/all/20261127152242.306333-1-sshegde@linux.ibm.com/
- v1 sched 侧 patch: https://lore.kernel.org/all/20261118163639.890546-6-sshegde@linux.ibm.com/
- lore thread: https://lore.kernel.org/all/20261209141544.388107-1-sshegde@linux.ibm.com/
- tip-bot commit: 未获取到
- stable backport: 未获取到
