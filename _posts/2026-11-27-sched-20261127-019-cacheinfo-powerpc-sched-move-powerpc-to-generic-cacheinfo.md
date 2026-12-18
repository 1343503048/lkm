---
id: sched-20261127-019
date: '2026-11-27'
subject: 'cacheinfo, powerpc, sched: Move powerpc to generic cacheinfo'
subsystem: sched
type: feature
status: under_review
severity: none
thread_root_msgid: <20261127152242.306333-1-sshegde@linux.ibm.com>
lore_url: https://lore.kernel.org/all/20261127152242.306333-1-sshegde@linux.ibm.com/
authors:
- Shrikanth Hegde
maintainers_involved: []
current_version: v2
patch_series:
- version: v1
  msgid: <20261118163639.890546-6-sshegde@linux.ibm.com>
  date: '2026-11-18'
  summary: 5 补丁系列：PowerPC 迁移 generic cacheinfo；sched/topology 删除 llc_bytes 过期注释
  review_outcome: 当日无 review（sched 侧仅捕获 5/5）
- version: v2
  msgid: <20261127152242.306333-1-sshegde@linux.ibm.com>
  date: '2026-11-27'
  summary: 6 补丁：新增 cacheinfo 自定义 ID/d-cache 统一 cache/teardown-rebuild 扩展、PowerPC CPUHP
    顺序调整、迁移与注释更新
  review_outcome: LPM 未测、作者休假前发出；暂无 sched 维护者 review
upstream_commit: null
fixes_commit: null
merged_branch: null
merge_assessment:
  likelihood: medium
  blocking_issues:
  - 缺少 cacheinfo/powerpc/sched 维护者 review
  - LPM teardown/rebuild 未测试
  - generic cacheinfo 扩展是否被接受（否则退回 arch hook）
  next_action: 等待维护者评审，作者休假归来补 LPM 测试结果并迭代
contribution_opportunities:
- kind: testing
  description: 在 PowerPC LPAR/PowerNV 上测 cache sysfs 一致性、DLPAR 与 LPM 拓扑替换路径
- kind: review
  description: 审阅 CPUHP 顺序、teardown/rebuild 并发正确性与 sched/topology 注释更新
- kind: discussion
  description: 讨论 cacheinfo 扩展 vs arch_llc_bytes hook 路线取舍
generated_at: '2026-11-27T09:00:00+08:00'
source_email_count: 2
related_articles:
- sched-20261119-010
tags:
- topology
title: 'cacheinfo, powerpc, sched: Move powerpc to generic cacheinfo'
layout: article
---

## TL;DR

本文为增量更新，完整脉络见下。

- <a class="article-ref" href="/lkm/2026/11/19/sched-20261119-010-sched-topology-remove-stale-comment-around-llc-bytes-on-powe.html">sched-20261119-010</a>：Shrikanth Hegde（IBM）发 5 补丁系列的最后一枚 sched 侧补丁：PowerPC 现已填充 generic cacheinfo（前 4 枚多半是 arch/powerpc 侧改动，本日缓存仅在 sched 侧捕获到 patch 5/5），`get_effective_llc_bytes()` 已能在 PowerPC 上读取 LLC size，故删除 `sched_update_llc_bytes()` 上方「PowerPC 上 `get_effective_llc_bytes()` 恒返回 0、因而 cache-aware 调度在 PowerPC 上被禁用」的过期注释。纯注释清理，7 行删除，无功能变更。当日未见 review。
- <a class="article-ref" href="/lkm/2026/11/27/sched-20261127-019-cacheinfo-powerpc-sched-move-powerpc-to-generic-cacheinfo.html">sched-20261127-019</a>（今天）：**系列重发为 v2（6 补丁）**，cover subject 变为 `cacheinfo, powerpc, sched: Move powerpc to generic cacheinfo`。v2 相对 v1：增加 generic cacheinfo 的完整 teardown 与事务性 rebuild helper（应对 pSeries LPM 固件拓扑替换与 DLPAR 移除/添加）、LPM 期间持 CPU hotplug 写锁、新增一个排在 generic cacheinfo 之前的 PowerPC CPUHP 状态以保证 DLPAR 新 CPU 的 `cpu_dev->of_node` 已关联、清理 DLPAR 失败/移除后的 cache 状态。patch 6/6 仍为 `sched/topology: Remove stale comment around llc_bytes on powerpc`，但注释更新为同时提及 `cacheinfo_rebuild_all()`/`cacheinfo_teardown_all()`。作者在 PowerVM LPAR（Dedicated/Shared）与 PowerNV（Power9）测试通过（LPM teardown/rebuild 未测），并说明接下来休假两周、等 LPM 测试结果后再更新线程。

## 背景与问题

（承接 <a class="article-ref" href="/lkm/2026/11/19/sched-20261119-010-sched-topology-remove-stale-comment-around-llc-bytes-on-powe.html">sched-20261119-010</a>）`kernel/sched/topology.c` 的 `sched_update_llc_bytes()` 曾有一段注释声称 PowerPC 不走 generic cacheinfo 框架、`get_effective_llc_bytes()` 读不到 LLC size，因此 cache-aware 调度在 PowerPC 上关闭。随着 PowerPC 迁移到 generic cacheinfo，该前提已不成立，注释变成误导。

v2 cover 进一步说明动机：在 PowerPC 上启用 Cache Aware Scheduling（带 `llc_override` 内核参数）时，调度器通过 `get_effective_llc_bytes()` 获取有效 LLC 容量，而该函数依赖 generic cacheinfo；PowerPC 维护独立 cacheinfo 实现且不填充 `struct cpu_cacheinfo`，导致 `llc_bytes` 为 0，byte-capacity 检查在进程有可见内存占用后实际上禁用了 cache-aware placement。作者选择把 PowerPC 迁到 generic cacheinfo（而非在 arch 中加 physical LLC size 的 fallback），同时移除 PowerPC 独立的 cache sysfs 接口。

## 技术方案

（承接 <a class="article-ref" href="/lkm/2026/11/19/sched-20261119-010-sched-topology-remove-stale-comment-around-llc-bytes-on-powe.html">sched-20261119-010</a>）v1 patch 5/5：删除 `sched_update_llc_bytes()` 上方 5 行/7 行过期注释（含「get_effective_llc_bytes() returns 0 on PowerPC」「PowerPC does not use the generic cacheinfo framework」等），保留函数说明；无行为变化。

**今日 v2（6 补丁，9 文件 +368/-953）**：

1. `cacheinfo: Allow architectures to provide custom cache IDs`：PowerPC 固件 cache node 不总对应一个硬件 cache 实例（Power11 一个 firmware CPU node 可代表 8 threads，`ibm,thread-groups` 把其分为两个 SMT4 共享 cache 组），允许架构基于物理 cache-sharing 拓扑提供 cache ID。
2. `cacheinfo: Support unified caches described by d-cache properties`：PowerPC 设备树常用 `d-cache-*` 属性描述统一 cache，通用 cacheinfo 扩展为可读取这些属性并保留 `CACHE_TYPE_UNIFIED`。
3. `cacheinfo: Add firmware topology replacement helpers`：为 pSeries LPM（拓扑替换）与 DLPAR（CPU 及其 cache node 被摘除）新增显式的 generic cacheinfo 整树 teardown 与 rebuild helper，在 CPU hotplug 写锁下替换（排除 hotplug readers）；普通 hotplug 行为不变。
4. `powerpc: Set CPU device OF node before generic cacheinfo setup`：新增一个紧邻 `CPUHP_AP_BASE_CACHEINFO_ONLINE` 之前的 PowerPC CPUHP 状态，保证 DLPAR 新 CPU 在 generic cacheinfo 初始化时 `cpu_dev->of_node` 已关联；离线按反序执行，确保 generic cacheinfo 先移除再释放 OF-node 引用。
5. `powerpc/cacheinfo: Move to generic cacheinfo`：PowerPC 主体迁移到 generic cacheinfo，删除独立实现（`arch/powerpc/kernel/cacheinfo.c` 大幅精简、删除 `cacheinfo.h`）。
6. `sched/topology: Remove stale comment around llc_bytes on powerpc`：删除过期的「PowerPC `get_effective_llc_bytes()` 返回 0」注释，并更新 `sched_update_llc_bytes()` 注释为「Called from `cacheinfo_cpu_online()`, `cacheinfo_cpu_pre_down()`, `cacheinfo_rebuild_all()`, `cacheinfo_teardown_all` with cpu hotplug lock held.」（`kernel/sched/topology.c` +2/-9）。

作者明确风险：错误处理存在边界情况可能让消费者看到 stale info；请各 PowerPC 平台（不同 device tree quirk）测试。并提示若迁到 generic cacheinfo 因新增扩展而有争议，可能只能退回 `arch_llc_bytes` 类 hook 方案。

## 版本演进与当前进展

*current_version: v2（2026-11-27，`<20261127152242.306333-1-sshegde@linux.ibm.com>`，6 补丁）*。

- v1（2026-11-18，`<20261118163639.890546-6-sshegde@linux.ibm.com>`，5 补丁）：sched 侧仅捕获到 patch 5/5 删过期注释，无 review（<a class="article-ref" href="/lkm/2026/11/19/sched-20261119-010-sched-topology-remove-stale-comment-around-llc-bytes-on-powe.html">sched-20261119-010</a>）。
- v2（今天）：扩为 6 补丁，加入 cacheinfo 扩展/重建 helper、DF 节点时序与 DLPAR/LPM 支持，patch 6/6 更新注释；作者在 PowerVM LPAR 与 PowerNV 测试通过（LPM teardown/rebuild 未测试）。

## Maintainer 意见与讨论焦点

- 当日缓存无 sched 维护者回帖；v2 首枚/末枚均未有 sched 侧 review。
- 作者在 cover 中提醒社区：LPM 的 cacheinfo teardown/rebuild 尚未测试（等结果后更新线程），并因将休假两周提前发出；请求其他 PowerPC 平台测试 device tree quirk 与错误处理边界。
- 潜在讨论点：generic cacheinfo 增加 device-tree 专用扩展（d-cache 属性、自定义 cache ID、事务性 rebuild）是否可接受，或应改用 arch hook；DLPAR/LPM 热路径的锁与生命周期正确性。

## 合入评估

*likelihood=medium*。v2 对 v1→v2 的反馈做了较完整回应（teardown/rebuild、CPUHP 顺序、DLPAR 清理），并在 PowerVM/PowerNV 基础场景通过；但系列跨 drivers/base/cacheinfo、powerpc 架构与 sched/topology，需 cacheinfo/powerpc/sched 多方维护者评审，且 LPM 测试未完成、作者休假两周。*blocking_issues*：① 缺少 sched/cacheinfo/powerpc 维护者 review；② LPM teardown/rebuild 尚未测试；③ generic cacheinfo 扩展是否被接受（否则需退回 arch hook）。*next_action*：等待维护者评审（尤其 sched/topology patch 6/6 与 cacheinfo 扩展），作者休假归来后补 LPM 测试结果并迭代。

## 效果评估

无性能数据。功能效果：PowerPC 填充 generic cacheinfo 后，`get_effective_llc_bytes()` 能获得物理 LLC 大小与共享信息，为 Cache Aware Scheduling（`llc_override` 系列）提供容量数据，也给 page allocator 提供正确信息；同时移除了 PowerPC 独立 cache sysfs 实现。

作者给出的测试矩阵（均为成功，除 LPM）：Normal boot on dedicated/shared LPAR（含 lockdep）、CPU Hotplug（dedicated/shared LPAR，含 lockdep）、DLPAR CPU remove/add（含 lockdep、DLPAR add 不在 boot 时存在的 logical CPUs、DLPAR 复用不同 node 的 free CPUid）、Normal boot on PowerNV、CPU hotplug on PowerNV；**LPM cacheinfo teardown and rebuild 未测试**。

## 我可以参与的点

- **testing**：在 PowerPC 平台（不同 device tree quirk、Power9/Power10/Power11、LPAR/PowerNV）跑 v2，重点验证 cache sysfs 值/层级保持一致、DLPAR 增删 CPU 与 LPM 拓扑替换路径；补上作者未完成的 LPM 测试。
- **review**：审阅 `powerpc: Set CPU device OF node before generic cacheinfo setup` 的 CPUHP 顺序与 DLPAR 新 CPU 的 of_node 关联、`cacheinfo: Add firmware topology replacement helpers` 在 hotplug 写锁下 rebuild/teardown 的并发正确性，以及 sched/topology patch 6/6 注释更新与 `cacheinfo_rebuild_all()`/`cacheinfo_teardown_all()` 调用关系。
- **discussion**：就 generic cacheinfo 是否应接受 d-cache 属性/自定义 cache ID 扩展，还是提供 `arch_llc_bytes` hook 的替代路线给出取舍意见。

## 参考链接

- v2 系列 cover: https://lore.kernel.org/all/20261127152242.306333-1-sshegde@linux.ibm.com/
- v2 6/6 sched/topology 补丁: https://lore.kernel.org/all/20261127152242.306333-7-sshegde@linux.ibm.com/
- v1 5/5 补丁（旧文）: https://lore.kernel.org/all/20261118163639.890546-6-sshegde@linux.ibm.com/
- v1 系列 cover（cover 中引用）: https://lore.kernel.org/all/20261023131646.2907938-1-sshegde@linux.ibm.com/
