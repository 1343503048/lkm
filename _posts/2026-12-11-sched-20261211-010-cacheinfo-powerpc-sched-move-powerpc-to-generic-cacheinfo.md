---
id: sched-20261211-010
date: '2026-12-11'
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
  summary: 6 补丁：新增 cacheinfo 自定义 ID/d-cache 统一 cache/teardown-rebuild 扩展、PowerPC CPUHP
    顺序调整、迁移与注释更新
  review_outcome: LPM 未测、作者休假前发出；暂无 sched 维护者 review
- version: v3
  msgid: <20261209141544.388107-1-sshegde@linux.ibm.com>
  date: '2026-12-09'
  summary: v3 原文未在缓存；今天回复提到改动主要围绕 DLPAR stale offline node reference 与简化 LPM 代码中的锁
  review_outcome: Sashiko 指出 powermac split L2/L3 风险与 post_mobility_fixup 锁边界；作者请求
    powermac 测试并倾向简化锁
upstream_commit: null
fixes_commit: null
merged_branch: null
merge_assessment:
  likelihood: medium
  blocking_issues:
  - powermac Split L2/L3 兼容性待 Thorsten/Matt 实测确认，可能需 cache_setup_of_node 修复
  - post_mobility_fixup 锁边界与锁简化方案待落实复核
  - sched_ext 改用 llc_mask 的后续补丁尚未发出
  - 缺 sched/cacheinfo/powerpc 维护者 review 与 LPM 测试结果
  next_action: 等待 powermac 测试反馈；作者决定是否合入 split L2/L3 修复、发 sched_ext llc_mask 补丁并整理
    v4；维护者跨子系统评审
contribution_opportunities:
- kind: testing
  description: powermac Split L2/L3 启动与 cache sysfs 验证；LPAR/PowerNV 补跑 LPM teardown/rebuild
    与 DLPAR
- kind: review
  description: 审阅 cache_setup_of_node level 递增逻辑与改用 read_lock 后所有 info_list 调用点覆盖
- kind: discussion
  description: 讨论是否支持 powermac split L2/L3 及 sched_ext 改用 llc_mask 的取舍
- kind: review
  description: 复核 sched/topology patch 6/6 注释与 cacheinfo_rebuild_all/teardown_all
    调用关系
generated_at: '2026-12-11T23:59:00+08:00'
source_email_count: 1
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

- <a class="article-ref" href="/lkm/2026/11/19/sched-20261119-010-sched-topology-remove-stale-comment-around-llc-bytes-on-powe.html">sched-20261119-010</a>：Shrikanth Hegde（IBM）发 5 补丁系列的最后一枚 sched 侧补丁：PowerPC 现已填充 generic cacheinfo（前 4 枚多半是 arch/powerpc 侧改动，本日缓存仅在 sched 侧捕获到 patch 5/5），`get_effective_llc_bytes()` 已能在 PowerPC 上读取 LLC size，故删除 `sched_update_llc_bytes()` 上方「PowerPC 上 `get_effective_llc_bytes()` 恒返回 0、因而 cache-aware 调度在 PowerPC 上被禁用」的过期注释。纯注释清理，7 行删除，无功能变更。当日未见 review。
- <a class="article-ref" href="/lkm/2026/11/27/sched-20261127-019-cacheinfo-powerpc-sched-move-powerpc-to-generic-cacheinfo.html">sched-20261127-019</a>：**系列重发为 v2（6 补丁）**，cover subject 变为 `cacheinfo, powerpc, sched: Move powerpc to generic cacheinfo`。v2 相对 v1：增加 generic cacheinfo 的完整 teardown 与事务性 rebuild helper（应对 pSeries LPM 固件拓扑替换与 DLPAR 移除/添加）、LPM 期间持 CPU hotplug 写锁、新增一个排在 generic cacheinfo 之前的 PowerPC CPUHP 状态以保证 DLPAR 新 CPU 的 `cpu_dev->of_node` 已关联、清理 DLPAR 失败/移除后的 cache 状态。patch 6/6 仍为 `sched/topology: Remove stale comment around llc_bytes on powerpc`，但注释更新为同时提及 `cacheinfo_rebuild_all()`/`cacheinfo_teardown_all()`。作者在 PowerVM LPAR（Dedicated/Shared）与 PowerNV（Power9）测试通过（LPM teardown/rebuild 未测），并说明接下来休假两周、等 LPM 测试结果后再更新线程。
- sched-20261211（今天）：**v3 后作者 Shrikanth Hegde 向 Thorsten、Matt 求助测试 powermac，并重新审视 LPM/DLPAR 锁设计**。本日缓存仅有作者回复（`<af36ee7d-c079-42db-827f-ac21f5188a4e@linux.ibm.com>`，回复其 12-09 v3 cover `<20261209141544.388107-1-sshegde@linux.ibm.com>`，v3 原文未在缓存中）。要点：① Sashiko 指出若 powermac 有 Split L2/L3 cache，迁到 generic cacheinfo 可能破坏启动（generic cacheinfo 目前只处理 split L1）；作者希望仅在存在实际在用的平台（不只是 `arch/powerpc/boot/dts` 里的 legacy 平台）时才改动，请 Thorsten、Matt 在其机器上测试并比较 `/sys/devices/system/cpu/cpu<N>/cache`，并给出一个可能的修复 diff（`cache_setup_of_node()` 递增 `level` 跟踪）。② v3 改动主要围绕 DLPAR stale offline node reference 与简化 LPM 代码中的锁；Sashiko 对 `post_mobility_fixup` 中复杂锁提出若干边界情况，部分真实、部分非常假设（DLPAR 已不再用 ofdt 做操作）。作者重新审视后认为目标只是阻止并发读者访问 cache leaf 的 `info_list`：`write_lock` 可阻止已有读者，但所有调用点几乎都在 hotplug 下已串行化持有锁、不会在持读锁时调用；只有 sched_ext 在不持该上下文访问（可能有问题），作者认为它应改用 `llc_mask`（正确做法）并将尽快发补丁，去掉该点后仅用 `read_lock` 即可覆盖所有情况。

## 背景与问题

（承接 <a class="article-ref" href="/lkm/2026/11/19/sched-20261119-010-sched-topology-remove-stale-comment-around-llc-bytes-on-powe.html">sched-20261119-010</a> 与 <a class="article-ref" href="/lkm/2026/11/27/sched-20261127-019-cacheinfo-powerpc-sched-move-powerpc-to-generic-cacheinfo.html">sched-20261127-019</a>）

`kernel/sched/topology.c` 的 `sched_update_llc_bytes()` 曾有一段注释声称 PowerPC 不走 generic cacheinfo 框架、`get_effective_llc_bytes()` 读不到 LLC size，因此 cache-aware 调度在 PowerPC 上关闭。随着 PowerPC 迁移到 generic cacheinfo，该前提已不成立，注释变成误导。

v2 cover 进一步说明动机：在 PowerPC 上启用 Cache Aware Scheduling（带 `llc_override` 内核参数）时，调度器通过 `get_effective_llc_bytes()` 获取有效 LLC 容量，而该函数依赖 generic cacheinfo；PowerPC 维护独立 cacheinfo 实现且不填充 `struct cpu_cacheinfo`，导致 `llc_bytes` 为 0，byte-capacity 检查在进程有可见内存占用后实际上禁用了 cache-aware placement。作者选择把 PowerPC 迁到 generic cacheinfo（而非在 arch 中加 physical LLC size 的 fallback），同时移除 PowerPC 独立的 cache sysfs 接口。

今天新增的风险与问题：

- **powermac Split L2/L3 cache 可能无法启动**：Sashiko 发现 generic cacheinfo 目前只处理 split L1 cache，若 powermac 有 Split L2/L3 cache，迁移后可能启动失败（「it may not even boot」）；作者强调只想在存在真实在用的平台时才改。
- **LPM/DLPAR 锁复杂度**：v3 及后续围绕 DLPAR stale offline node reference 和 LPM 锁简化，Sashiko 指出的边界情况需判断是否真实；作者重新梳理所有访问 `info_list` 的调用点（`per_cpu_cacheinfo_idx`、`last_level_cache_is_valid/shared`、`get_cpu_cacheinfo_llc`、`detect_cache_attributes`、`cache_shared_cpu_map_setup/remove`、`cache_add_dev`、`cpu_map_shared_cache`、`update_per_cpu_data_slice_size` 等，几乎均在 `CPUHP_AP_BASE_CACHEINFO_ONLINE` 的 hotplug 路径串行执行；`get_cpu_cacheinfo_level`/`get_cpu_cacheinfo` 的其它调用多在 x86/resctrl 或 arch_topology，不在 PowerPC 或不在运行期），发现唯一例外是 sched_ext 的 `scx_cid_init`/`cpu_llc_mask` 访问，可能需改为 `llc_mask`。

## 技术方案

（承接 <a class="article-ref" href="/lkm/2026/11/19/sched-20261119-010-sched-topology-remove-stale-comment-around-llc-bytes-on-powe.html">sched-20261119-010</a> 与 <a class="article-ref" href="/lkm/2026/11/27/sched-20261127-019-cacheinfo-powerpc-sched-move-powerpc-to-generic-cacheinfo.html">sched-20261127-019</a>）

v1 patch 5/5：删除 `sched_update_llc_bytes()` 上方 5 行/7 行过期注释（含「get_effective_llc_bytes() returns 0 on PowerPC」「PowerPC does not use the generic cacheinfo framework」等），保留函数说明；无行为变化。

**v2（6 补丁，9 文件 +368/-953）**：

1. `cacheinfo: Allow architectures to provide custom cache IDs`：PowerPC 固件 cache node 不总对应一个硬件 cache 实例（Power11 一个 firmware CPU node 可代表 8 threads，`ibm,thread-groups` 把其分为两个 SMT4 共享 cache 组），允许架构基于物理 cache-sharing 拓扑提供 cache ID。
2. `cacheinfo: Support unified caches described by d-cache properties`：PowerPC 设备树常用 `d-cache-*` 属性描述统一 cache，通用 cacheinfo 扩展为可读取这些属性并保留 `CACHE_TYPE_UNIFIED`。
3. `cacheinfo: Add firmware topology replacement helpers`：为 pSeries LPM（拓扑替换）与 DLPAR（CPU 及其 cache node 被摘除）新增显式的 generic cacheinfo 整树 teardown 与 rebuild helper，在 CPU hotplug 写锁下替换（排除 hotplug readers）；普通 hotplug 行为不变。
4. `powerpc: Set CPU device OF node before generic cacheinfo setup`：新增一个紧邻 `CPUHP_AP_BASE_CACHEINFO_ONLINE` 之前的 PowerPC CPUHP 状态，保证 DLPAR 新 CPU 在 generic cacheinfo 初始化时 `cpu_dev->of_node` 已关联；离线按反序执行，确保 generic cacheinfo 先移除再释放 OF-node 引用。
5. `powerpc/cacheinfo: Move to generic cacheinfo`：PowerPC 主体迁移到 generic cacheinfo，删除独立实现（`arch/powerpc/kernel/cacheinfo.c` 大幅精简、删除 `cacheinfo.h`）。
6. `sched/topology: Remove stale comment around llc_bytes on powerpc`：删除过期的「PowerPC `get_effective_llc_bytes()` 返回 0」注释，并更新 `sched_update_llc_bytes()` 注释为「Called from `cacheinfo_cpu_online()`, `cacheinfo_cpu_pre_down()`, `cacheinfo_rebuild_all()`, `cacheinfo_teardown_all` with cpu hotplug lock held.」（`kernel/sched/topology.c` +2/-9）。

作者 v2 明确风险：错误处理存在边界情况可能让消费者看到 stale info；请各 PowerPC 平台（不同 device tree quirk）测试。并提示若迁到 generic cacheinfo 因新增扩展而有争议，可能只能退回 `arch_llc_bytes` 类 hook 方案。

**今天（v3 后）的技术讨论**：

- **可能修复 powermac split L2/L3 的 diff（作者给出）**（`drivers/base/cacheinfo.c` `cache_setup_of_node()`）：引入 `unsigned int level = 1;`，把 `if (this_leaf->level != 1)` 改为 `if (this_leaf->level != level)`，并在向上找 `of_find_next_cache_node(np)` 后更新 `level = this_leaf->level;`，以在 split L1 之外的层级逐级匹配 cache node。

```c
 static int cache_setup_of_node(unsigned int cpu)
 {
        struct cacheinfo *this_leaf;
        unsigned int index = 0;
+       unsigned int level = 1;
        struct device_node *np __free(device_node) = of_cpu_device_node_get(cpu);
        if (!np) {
                ...
        while (index < cache_leaves(cpu)) {
                this_leaf = per_cpu_cacheinfo_idx(cpu, index);
-               if (this_leaf->level != 1) {
+               if (this_leaf->level != level) {
                        struct device_node *prev __free(device_node) = np;
                        np = of_find_next_cache_node(np);
                        if (!np)
                                break;
+                       level = this_leaf->level;
                }
                cache_of_set_props(this_leaf, np, cpu);
                this_leaf->fw_token = np;
```

- **LPM/DLPAR 锁简化**：目标仅是阻止并发读者访问 cache leaf 的 `info_list`；检查所有调用点后确认几乎均在 hotplug 串行上下文（`CPUHP_AP_BASE_CACHEINFO_ONLINE` 等）中，唯一不在该上下文的是 sched_ext 的 `cpu_llc_mask`/`scx_cid_init` 路径；作者认为 sched_ext 应改用 `llc_mask`，将尽快发补丁，去掉这一点后只用 `read_lock` 即可（不再需要此前 v3/LPM 代码中的复杂同步与 write_lock 写侧保护）。

## 版本演进与当前进展

*current_version: v3（12-09 v3 cover `<20261209141544.388107-1-sshegde@linux.ibm.com>` 由本日回复的 `in_reply_to` 得知，v3 原文未在本日缓存中）*。

- v1（2026-11-18，`<20261118163639.890546-6-sshegde@linux.ibm.com>`，5 补丁）：sched 侧仅捕获到 patch 5/5 删过期注释，无 review（<a class="article-ref" href="/lkm/2026/11/19/sched-20261119-010-sched-topology-remove-stale-comment-around-llc-bytes-on-powe.html">sched-20261119-010</a>）。
- v2（2026-11-27，`<20261127152242.306333-1-sshegde@linux.ibm.com>`，6 补丁）：扩为 6 补丁，加入 cacheinfo 扩展/重建 helper、DF 节点时序与 DLPAR/LPM 支持，patch 6/6 更新注释；作者在 PowerVM LPAR 与 PowerNV 测试通过（LPM teardown/rebuild 未测试，<a class="article-ref" href="/lkm/2026/11/27/sched-20261127-019-cacheinfo-powerpc-sched-move-powerpc-to-generic-cacheinfo.html">sched-20261127-019</a>）。
- 2026-12-09：v3 cover 发出（未在 2026-12-11 缓存中；从今天回复可知 v3 改动主要围绕 DLPAR stale offline node reference 与简化 LPM 代码中的锁）。
- **2026-12-11（今天）**：Shrikanth Hegde 回复 v3 线程（`<af36ee7d-c079-42db-827f-ac21f5188a4e@linux.ibm.com>`）：向 Thorsten/Matt 求助 powermac split L2/L3 测试，给出 `cache_setup_of_node()` 潜在修复 diff；同时回应 Sashiko 对 `post_mobility_fixup` 锁复杂度的意见，提出改用 `read_lock` 并计划让 sched_ext 改用 `llc_mask`。本日无新版本、无 Thorsten/Matt 回复。

## Maintainer 意见与讨论焦点

- **Shrikanth Hegde（作者）**：主动请求 Thorsten、Matt 帮助确认 powermac 是否真的存在使用中的 Split L2/L3 平台（「i want to make a change only if there is real world platform being actively used (not just a legacy one residing in arch/powerpc/boot/dts)」）；承认 Sashiko 关于锁复杂度的部分意见真实、部分假设（DLPAR 已不再用 ofdt），并反思复杂同步是否必要，倾向简化为 `read_lock` + 让 sched_ext 改用 `llc_mask`。
- **Sashiko（review 机器人）**：此前指出 powermac split L2/L3 可能无法启动，以及 `post_mobility_fixup` 复杂锁的边界情况；作者已逐项评估并在今天公开回复。
- **Thorsten / Matt**：被请求测试 powermac 平台，本日缓存未见回复。
- 本日无 sched 维护者表态，无 NAK；核心争议点为「是否值得为可能的 powermac 回归保留/扩展 generic cacheinfo 的 split L2/L3 支持」与「LPM/DLPAR 锁是否需要复杂同步」。

## 合入评估

*likelihood=medium*。v2 已有完整迁移与测试矩阵（LPAR/PowerNV，除 LPM），今天作者又给出了 powermac split L2/L3 的潜在修复与锁简化方向；但仍有两个关键不确定性：① powermac（Split L2/L3）是否真实在用、是否需要为它修改 generic cacheinfo（否则该系列可能造成启动回归）；② LPM/DLPAR 锁方案的最终形态与 sched_ext `llc_mask` 后续补丁是否被接受；且跨 drivers/base/cacheinfo、powerpc 与 sched/topology，仍需多方维护者评审，LPM 测试仍未见结果。*blocking_issues*：① powermac Split L2/L3 兼容性待 Thorsten/Matt 测试确认，必要时要给 `cache_setup_of_node()` 修复；② Sashiko 指出的 `post_mobility_fixup` 边界情况与锁简化方案待作者落实并复核；③ sched_ext 改用 `llc_mask` 的后续补丁尚未发出；④ 缺 sched/cacheinfo/powerpc 维护者 review 与 LPM 测试结果。*next_action*：等待 Thorsten/Matt 的 powermac 测试反馈；作者按反馈决定是否合入 split L2/L3 修复、发出 sched_ext `llc_mask` 补丁并整理 v4；维护者评审跨子系统系列。

## 效果评估

无性能数据。功能效果（承接 v2）：PowerPC 填充 generic cacheinfo 后，`get_effective_llc_bytes()` 能获得物理 LLC 大小与共享信息，为 Cache Aware Scheduling（`llc_override` 系列）提供容量数据，也给 page allocator 提供正确信息；同时移除了 PowerPC 独立 cache sysfs 实现。

v2 作者测试矩阵（均成功，除 LPM）：Normal boot on dedicated/shared LPAR（含 lockdep）、CPU Hotplug（dedicated/shared LPAR，含 lockdep）、DLPAR CPU remove/add（含 lockdep、DLPAR add 不在 boot 时存在的 logical CPUs、DLPAR 复用不同 node 的 free CPUid）、Normal boot on PowerNV、CPU hotplug on PowerNV；**LPM cacheinfo teardown and rebuild 未测试**。今天无新测试数字；powermac Split L2/L3 场景尚未得到实测结果（仅 Sashiko 静态风险判断与作者提出的修复 diff）。

## 我可以参与的点

- **testing**：在 PowerPC powermac（含 Split L2/L3 cache 的平台）上启动 v3 及带 `cache_setup_of_node()` 修复的版本，比较 `/sys/devices/system/cpu/cpu<N>/cache` 内容，确认不启动失败且 cache 层级/size 正确；同时在 Power9/Power10/Power11 LPAR/PowerNV 补跑 LPM teardown/rebuild 与 DLPAR 测试。
- **review**：审阅 `cache_setup_of_node()` 的 `level` 递增逻辑在多层级 split cache、`of_find_next_cache_node()` 返回 NULL 时是否正确；核对改用 `read_lock` 后所有 `per_cpu_cacheinfo_idx`/`get_cpu_cacheinfo` 调用点（特别是 sched_ext 的 `cpu_llc_mask`）是否真的都在 hotplug 串行上下文或已改用 `llc_mask`。
- **discussion**：就「是否应无条件支持 powermac Split L2/L3」以及 sched_ext 改用 `llc_mask` 的补丁在列表上给出取舍意见。
- **review**：复核 sched/topology patch 6/6 的注释更新与 `cacheinfo_rebuild_all()`/`cacheinfo_teardown_all()` 调用关系。

## 参考链接

- 作者今天回复（含 powermac 测试请求与 diff）: https://lore.kernel.org/all/af36ee7d-c079-42db-827f-ac21f5188a4e@linux.ibm.com/
- v3 系列 cover（由 `in_reply_to` 指向，原文未在缓存）: https://lore.kernel.org/all/20261209141544.388107-1-sshegde@linux.ibm.com/
- v2 系列 cover: https://lore.kernel.org/all/20261127152242.306333-1-sshegde@linux.ibm.com/
- v2 6/6 sched/topology 补丁: https://lore.kernel.org/all/20261127152242.306333-7-sshegde@linux.ibm.com/
- v1 5/5 补丁: https://lore.kernel.org/all/20261118163639.890546-6-sshegde@linux.ibm.com/
- v1 系列 cover: https://lore.kernel.org/all/20261023131646.2907938-1-sshegde@linux.ibm.com/
- tip-bot commit / stable backport: 未获取到
