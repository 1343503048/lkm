---
id: sched-20261214-008
date: '2026-12-14'
subject: 'cacheinfo, powerpc, sched: Move powerpc to generic cacheinfo'
subsystem: sched
type: feature
status: under_review
severity: low
thread_root_msgid: <20261214104354.200832-1-sshegde@linux.ibm.com>
lore_url: https://lore.kernel.org/all/20261214104354.200832-1-sshegde@linux.ibm.com/
authors:
- Shrikanth Hegde
maintainers_involved: []
current_version: v4
patch_series:
- version: v2
  msgid: <20261127152242.306333-1-sshegde@linux.ibm.com>
  date: '2026-11-27'
  summary: 6 补丁：架构自定义 cache ID、d-cache 属性统一 cache、LPM/DLPAR teardown/rebuild helper、PowerPC
    CPUHP OF node、迁移 generic cacheinfo、删 sched 过期注释
  review_outcome: Power11 LPAR/PowerNV 测试通过；LPM 未测
- version: v3
  msgid: <20261209141544.388107-1-sshegde@linux.ibm.com>
  date: '2026-12-09'
  summary: 围绕 DLPAR stale offline node reference 与 LPM 锁简化调整
  review_outcome: Sashiko 指出 powermac split L2/L3 风险；作者请 Thorsten/Matt 测试并重审锁设计，给出
    cache_setup_of_node 修复 diff
- version: v4
  msgid: <20261214104354.200832-1-sshegde@linux.ibm.com>
  date: '2026-12-14'
  summary: 9 补丁：新增 PATCH 3 索引单次查询、PATCH 4 L2+ split cache、PATCH 6 清理 offline CPU of_node；LPM
    回退 cpus_read_lock、rebuild best-effort
  review_outcome: v4 刚发出，暂无 review；作者询问 drivers/base、cpuhp、sched/topology 合并路径
upstream_commit: null
fixes_commit: null
merged_branch: null
merge_assessment:
  likelihood: medium
  blocking_issues:
  - drivers/base/cacheinfo.c 改动合并路径（powerpc 树 vs 拆分）需 Sudeep/drivers/base 维护者确认
  - 新 CPUHP 状态与 sched/topology patch 9 合并路径需 Thomas/Peter/Ingo 确认
  - powermac split L2/L3 实机验证与 LPM/DLPAR 并发安全 review
  - 无 review 回复
  next_action: 作者收集各子系统维护者合并路径答复与 powermac 测试结果，按反馈拆分/回应 review
contribution_opportunities:
- kind: testing
  description: 在 split L2/L3 的 powermac/旧 PowerPC 设备树平台测试 v4 boot 与 cache sysfs/lscpu
    拓扑
- kind: testing
  description: 在 Power11 LPAR 复跑 LPM teardown/rebuild、DLPAR 含 lockdep 与 cpus_read_lock
    并发验证
- kind: review
  description: 审 cacheinfo_rebuild_all/teardown_all 在 cpus_read_lock 下的并发安全、best-effort
    失败路径与 cache_setup_of_node level 跟踪
- kind: discussion
  description: 协助明确跨子系统合并路径并推动 sched_ext 改用 llc_mask 独立补丁
generated_at: '2026-12-14T23:59:00+08:00'
source_email_count: 2
related_articles:
- sched-20261119-010
- sched-20261127-019
- sched-20261211-010
tags:
- topology
- perf
title: 'cacheinfo, powerpc, sched: Move powerpc to generic cacheinfo'
layout: article
---

## TL;DR

本文为增量更新，完整脉络见下。

- <a class="article-ref" href="/lkm/2026/11/19/sched-20261119-010-sched-topology-remove-stale-comment-around-llc-bytes-on-powe.html">sched-20261119-010</a>：Shrikanth Hegde（IBM）发 5 补丁系列的最后一枚 sched 侧补丁：PowerPC 现已填充 generic cacheinfo（前 4 枚多半是 arch/powerpc 侧改动，当日缓存仅在 sched 侧捕获到 patch 5/5），`get_effective_llc_bytes()` 已能在 PowerPC 上读取 LLC size，故删除 `sched_update_llc_bytes()` 上方「PowerPC 上 `get_effective_llc_bytes()` 恒返回 0、因而 cache-aware 调度在 PowerPC 上被禁用」的过期注释。纯注释清理，7 行删除，无功能变更。当日未见 review。
- <a class="article-ref" href="/lkm/2026/11/27/sched-20261127-019-cacheinfo-powerpc-sched-move-powerpc-to-generic-cacheinfo.html">sched-20261127-019</a>：**系列重发为 v2（6 补丁）**，cover subject 变为 `cacheinfo, powerpc, sched: Move powerpc to generic cacheinfo`。v2 相对 v1：增加 generic cacheinfo 的完整 teardown 与事务性 rebuild helper（应对 pSeries LPM 固件拓扑替换与 DLPAR 移除/添加）、LPM 期间持 CPU hotplug 写锁、新增一个排在 generic cacheinfo 之前的 PowerPC CPUHP 状态以保证 DLPAR 新 CPU 的 `cpu_dev->of_node` 已关联、清理 DLPAR 失败/移除后的 cache 状态。patch 6/6 仍为 `sched/topology: Remove stale comment around llc_bytes on powerpc`，但注释更新为同时提及 `cacheinfo_rebuild_all()`/`cacheinfo_teardown_all()`。作者在 PowerVM LPAR（Dedicated/Shared）与 PowerNV（Power9）测试通过（LPM teardown/rebuild 未测），并说明接下来休假两周、等 LPM 测试结果后再更新线程。
- <a class="article-ref" href="/lkm/2026/12/11/sched-20261211-010-cacheinfo-powerpc-sched-move-powerpc-to-generic-cacheinfo.html">sched-20261211-010</a>：**v3 后作者向 Thorsten、Matt 求助测试 powermac，并重新审视 LPM/DLPAR 锁设计**——Sashiko 指出若 powermac 有 Split L2/L3 cache，迁到 generic cacheinfo 可能无法启动（generic cacheinfo 只处理 split L1）；作者希望仅在存在实际在用的平台时才改，请 Thorsten、Matt 在其机器上测试并比较 `/sys/devices/system/cpu/cpu<N>/cache`，并给出可能的 `cache_setup_of_node()` 修复 diff（递增 `level` 跟踪）。v3 改动主要围绕 DLPAR stale offline node reference 与简化 LPM 锁；作者重新审视所有访问 `info_list` 的调用点，认为几乎都在 hotplug 串行上下文，唯一例外是 sched_ext 的 `scx_cid_init`/`cpu_llc_mask` 访问（作者认为它应改用 `llc_mask` 并会单独发补丁），去掉这一点后仅用 `read_lock` 即可。
- sched-20261214（今天）：**v4 发出（9 补丁），吸收 powermac split cache 修复与锁简化**——v3→v4 改动：① LPM 改回使用 `cpus_read_lock` 跨整个 LPM，简化锁序与竞态；② 新增 `cacheinfo: Get index once while setting the cache properties`（PATCH 3，只查一次 device tree 索引）；③ 新增 `cacheinfo: Support higher level split caches`（PATCH 4，因 powermac split L2/L3 报告的严重性放在任何 powermac 用户报告前）；④ rebuild 改为 best-effort 而非回滚；⑤ 新增 `powerpc/dlpar: Clear any firmware node info of an offline CPU`（PATCH 6，清理 offline CPU 的 stale of_node 引用）；⑥ 简化 `register_cpu_of_node` 逻辑。v4 共 9 补丁、9 文件 +353/−964（删除 `arch/powerpc/kernel/cacheinfo.h` 与大幅精简 `arch/powerpc/kernel/cacheinfo.c`），sched 侧 patch 9/9 只删过期注释并更新 `sched_update_llc_bytes()` 注释为「called from cacheinfo_cpu_online(), cacheinfo_cpu_pre_down(), cacheinfo_rebuild_all(), cacheinfo_teardown_all with cpu hotplug lock held」。作者在 Dedicated/Shared Power11 LPAR 与 PowerNV（Power9）测试（v2 验证 DLPAR/PowerNV，v3 验证 LPM，v4 预计保持），并询问 Sudeep 与 drivers/base 维护者 `drivers/base/cacheinfo.c` 能否走 powerpc 树，询问 Thomas/Peter 新 CPUHP 状态能否走 powerpc 树，询问 Peter/Ingo patch 9 能否走 powerpc 树或单独发；另列出将在单独补丁处理的三个独立问题（sched_ext 应改用 `llc_mask`、`__store_smt_control` 不检查 `cpu_hotplug_disabled`、powerpc DLPAR present CPU 查找 O(n) 优化）。本日无 review 回复。

## 背景与问题

`kernel/sched/topology.c` 的 `sched_update_llc_bytes()` 曾有一段注释声称 PowerPC 不走 generic cacheinfo 框架、`get_effective_llc_bytes()` 读不到 LLC size，因此 cache-aware 调度在 PowerPC 上关闭。随着 PowerPC 迁移到 generic cacheinfo，该前提已不成立，注释变成误导。

动机：在 PowerPC 上启用 Cache Aware Scheduling（带 `llc_override` 内核参数）时，调度器通过 `get_effective_llc_bytes()` 获取有效 LLC 容量，而该函数依赖 generic cacheinfo；PowerPC 维护独立 cacheinfo 实现且不填充 `struct cpu_cacheinfo`，导致 `llc_bytes` 为 0，byte-capacity 检查在进程有可见内存占用后实际上禁用了 cache-aware placement。作者选择把 PowerPC 迁到 generic cacheinfo（而非在 arch 中加 physical LLC size 的 fallback），同时移除 PowerPC 独立的 cache sysfs 接口。

系列要解决的平台挑战（v4 cover 复述）：
1. PowerPC 固件 cache node 不总对应一个硬件 cache 实例（Power11 一个 firmware CPU node 可代表 8 threads，`ibm,thread-groups` 把其分为两个 SMT4 共享 cache 组）。
2. PowerPC 设备树常用 `d-cache-*` 属性描述统一 cache，部分旧设备树用 `cache-size` 而无显式 `cache-unified`。
3. generic OF cacheinfo 对 L2 及更高层级的 split cache 支持不足（v3 后 Sashiko 指出 powermac split L2/L3 可能无法启动，v4 新增 PATCH 4 修复）。
4. generic cacheinfo 默认跨 CPU offline/online 保留 per-CPU cache leaves，这在 pSeries LPM 替换固件拓扑、DLPAR 移除 cache node 时不适用（v4 在 LPM 期间持 `cpus_read_lock`，DLPAR removal 在 hotplug teardown 后、固件节点解绑前清理保留的 cacheinfo）。
5. generic cacheinfo 运行在 `CPUHP_AP_BASE_CACHEINFO_ONLINE`，早于 PowerPC 现有动态 CPUHP 回调关联 `cpu_dev->of_node`，DLPAR 新增 CPU 的 cache 发现会失败（v4 增加 `CPUHP_AP_POWERPC_OF_NODE_ONLINE` 紧邻 generic cacheinfo 之前，并（PATCH 6）清理离线 CPU 的 stale of_node 引用）。

## 技术方案

**v1 patch 5/5**：删除 `sched_update_llc_bytes()` 上方 5 行/7 行过期注释（含「get_effective_llc_bytes() returns 0 on PowerPC」「PowerPC does not use the generic cacheinfo framework」等），保留函数说明；无行为变化。

**v2（6 补丁，9 文件 +368/−953）**：

1. `cacheinfo: Allow architectures to provide custom cache IDs`：PowerPC 固件 cache node 不总对应一个硬件 cache 实例（Power11 一个 firmware CPU node 可代表 8 threads，`ibm,thread-groups` 把其分为两个 SMT4 共享 cache 组），允许架构基于物理 cache-sharing 拓扑提供 cache ID。
2. `cacheinfo: Support unified caches described by d-cache properties`：PowerPC 设备树常用 `d-cache-*` 属性描述统一 cache，通用 cacheinfo 扩展为可读取这些属性并保留 `CACHE_TYPE_UNIFIED`。
3. `cacheinfo: Add firmware topology replacement helpers`：为 pSeries LPM（拓扑替换）与 DLPAR（CPU 及其 cache node 被摘除）新增显式的 generic cacheinfo 整树 teardown 与 rebuild helper，在 CPU hotplug 写锁下替换（排除 hotplug readers）；普通 hotplug 行为不变。
4. `powerpc: Set CPU device OF node before generic cacheinfo setup`：新增一个紧邻 `CPUHP_AP_BASE_CACHEINFO_ONLINE` 之前的 PowerPC CPUHP 状态，保证 DLPAR 新 CPU 在 generic cacheinfo 初始化时 `cpu_dev->of_node` 已关联；离线按反序执行，确保 generic cacheinfo 先移除再释放 OF-node 引用。
5. `powerpc/cacheinfo: Move to generic cacheinfo`：PowerPC 主体迁移到 generic cacheinfo，删除独立实现（`arch/powerpc/kernel/cacheinfo.c` 大幅精简、删除 `cacheinfo.h`）。
6. `sched/topology: Remove stale comment around llc_bytes on powerpc`：删除过期注释并更新 `sched_update_llc_bytes()` 注释。

**v3 后讨论的技术调整**（12-11 作者给出）：
- powermac split L2/L3 可能修复 diff：`drivers/base/cacheinfo.c` 的 `cache_setup_of_node()` 引入 `unsigned int level = 1;`，把 `if (this_leaf->level != 1)` 改为 `if (this_leaf->level != level)`，在向上取 `of_find_next_cache_node(np)` 后更新 `level = this_leaf->level;`。
- sched_ext 的 `scx_cid_init()`/`cpu_llc_mask` 是唯一在非 hotplug 上下文访问 `info_list` 的用户，作者认为应改用 `llc_mask` 并单独发补丁；去掉该点后 LPM/DLPAR 侧仅需 `read_lock` 即可。

**v4（9 补丁，9 文件 +353/−964，删除 `arch/powerpc/kernel/cacheinfo.h`）**，补丁列表：

1. `cacheinfo: Allow architectures to provide custom cache IDs`
2. `cacheinfo: Support unified caches described by d-cache properties`
3. `cacheinfo: Get index once while setting the cache properties`（v4 新增：只查一次 device tree 索引避免重复查询）
4. `cacheinfo: Support higher level split caches`（v4 新增：支持 L2 及以上层级的 split cache，回应 powermac 风险；作者因报告严重性将其放在任何 powermac 用户报告之前）
5. `cacheinfo: Add firmware topology replacement helpers`
6. `powerpc/dlpar: Clear any firmware node info of an offline CPU`（v4 新增：清理离线 CPU 的 stale of_node 引用，简化 `register_cpu_of_node`）
7. `powerpc: Set CPU device OF node before generic cacheinfo setup`（新增 `CPUHP_AP_POWERPC_OF_NODE_ONLINE`，顺序为：PowerPC 关联 `cpu_dev->of_node` → generic cacheinfo 初始化层级 → PowerPC 创建其余 CPU sysfs 属性；离线反序，保证 generic cacheinfo 先移除再释放 OF-node）
8. `powerpc/cacheinfo: Move to generic cacheinfo`
9. `sched/topology: Remove stale comment around llc_bytes on powerpc`（`kernel/sched/topology.c` +2/−9：删除「get_effective_llc_bytes() returns 0 on PowerPC …」注释，并把函数注释更新为「Called from cacheinfo_cpu_online(), cacheinfo_cpu_pre_down(), cacheinfo_rebuild_all(), cacheinfo_teardown_all with cpu hotplug lock held.」）

v3→v4 汇总：LPM 回退为跨整个 LPM 使用 `cpus_read_lock` 以简化锁序；新增 PATCH 3、4、6；rebuild 改为 best-effort 而非 rollback；简化 `register_cpu_of_node`。作者在 cover 中列出将在单独补丁处理的三个独立问题：① sched_ext 派生 llc mask 有误，应改用 `llc_mask`；② `__store_smt_control` 未检查 `cpu_hotplug_disabled`；③ powerpc DLPAR 查找 present CPUs 为 O(num_present_cpus * nr_smt_threads)，可优化到 O(num_present_cpus + nr_smt_threads)。

## 版本演进与当前进展

*current_version: v4（2026-12-14，`<20261214104354.200832-1-sshegde@linux.ibm.com>`，9 补丁）*。

- v1（2026-11-19 时间段，5 补丁）→ v2（2026-11-27，6 补丁）→ v3（2026-12-09，`<20261209141544.388107-1-sshegde@linux.ibm.com>`）→ **v4（2026-12-14，9 补丁，`<20261214104354.200832-1-sshegde@linux.ibm.com>`）**。
- 2026-12-11：作者就 v3 后的 powermac split cache 风险向 Thorsten/Matt 求助测试并讨论 LPM/DLPAR 锁简化（<a class="article-ref" href="/lkm/2026/12/11/sched-20261211-010-cacheinfo-powerpc-sched-move-powerpc-to-generic-cacheinfo.html">sched-20261211-010</a>）。
- **2026-12-14（今天）**：v4 发出（cover 0/9 + patch 9/9 在今日缓存），新增 PATCH 3/4/6，LPM 改回 `cpus_read_lock`、rebuild 改 best-effort；作者列出测试矩阵（Power11 Dedicated/Shared LPAR、PowerNV Power9 的 boot/hotplug/DLPAR/LPM，v2 验证 DLPAR/PowerNV、v3 验证 LPM，v4 预计保持）与验证脚本链接；尚未见 review。

## Maintainer 意见与讨论焦点

- **Shrikanth Hegde（作者）**：v4 cover 中提出多个合并路径问题与风险——① 询问 Sudeep Holla 与 drivers/base 维护者：`drivers/base/cacheinfo.c` 的改动能否经 powerpc 树合并，还是拆开（作者认为无上下文拆分会更困惑）；② 询问 Thomas Gleixner/Peter Zijlstra：新增的 `CPUHP_AP_POWERPC_OF_NODE_ONLINE` 仅用于 powerpc，能否经 powerpc 树；③ 询问 Peter/Ingo：`sched/topology.c` 的注释删除（PATCH 9）能否经 powerpc 树或单独稍后发；④ Limitations 中承认 generic cacheinfo 失败会导致 CPU online 失败（旧实现不传播），且 LPM teardown/rebuild 复用 per-CPU hotplug 回调会有冗余 PCP/调度 LLC 更新，可能增加大型机 LPM 时间；⑤ 承认补丁/changelog 初稿由 LLM 按其指导撰写，本人逐条 review 并承担责任。
- **Sudeep Holla / drivers/base 维护者、Thomas Gleixner、Peter Zijlstra、Ingo Molnar**：本日缓存无回复；上述合并路径与 patch 9 归属待表态。
- **Thorsten、Matt（powermac 测试者）**：12-11 被请求测试 powermac 并比较 cache sysfs，今日缓存未见其结果；v4 已新增 PATCH 4 支持 L2+ split cache，作者因此将其提前。
- **sched_ext（Tejun 等）/ 其他维护者**：作者指出 sched_ext 使用 `cpu_llc_mask` 访问 `info_list` 的问题将单独发补丁，尚未发出。
- 无 NAK；未决焦点是跨子系统合并路径（drivers/base、cpuhp、sched/topology 注释）与 powermac 实机验证、LPM 锁简化后的并发安全确认。

## 合入评估

*likelihood=medium*。系列已迭代到 v4，结构完整（9 补丁，覆盖架构自定义 cache ID、d-cache 属性、L2+ split cache、LPM/DLPAR teardown/rebuild、CPUHP 顺序、DLPAR stale OF node、sched 注释清理），并有 Power11 LPAR/PowerNV 的积极测试记录与验证脚本；但 v4 跨 drivers/base、arch/powerpc、kernel/cpu hotplug、kernel/sched 多个子系统，作者自己也在 cover 中询问 drivers/base cacheinfo.c、新增 CPUHP 状态、sched/topology 注释能否经 powerpc 树合并，尚未获得相关维护者答复；powermac 实机验证仍无反馈（PATCH 4 支持了 L2+ split cache 但未经实机确认）；LPM 的 `cpus_read_lock` 简化与 keep best-effort rebuild 也需并发 review。这是架构迁移类系列，合入通常需要各子系统 maintainer 明确 Ack。*blocking_issues*：① drivers/base/cacheinfo.c 改动归属（powerpc 树 vs 拆分）需 Sudeep/drivers/base 维护者确认；② 新 CPUHP 状态与 sched/topology patch 9 的合并路径需 Thomas/Peter/Ingo 确认；③ powermac split L2/L3 平台实机验证（PATCH 4）与 LPM/DLPAR 并发安全 review；④ 无任何 review 回复。*next_action*：作者收集各子系统维护者对合并路径的答复、获取 powermac 测试结果并回应可能的 review，按反馈拆出需单独处理的驱动/热插拔/调度补丁。

## 效果评估

今天无新增性能数据；v4 cover 给出测试矩阵（Power11 Dedicated/Shared LPAR、PowerNV Power9）：正常 boot（dedicated/shared LPAR、lockdep）成功、CPU hotplug（dedicated/shared、lockdep）成功、LPM cacheinfo teardown/rebuild（v3 验证）成功、DLPAR CPU remove/add（含 lockdep、未在 boot 时存在的 CPU、复用另一 NUMA 节点的 CPU ID）成功、PowerNV normal boot/hotplug（v2 验证）成功；现有 cache sysfs 层级与值保持不变，generic cacheinfo 额外暴露 `id` 与 `uevent`。另给出验证脚本链接（比较 cache 层级/属性值、online/offline/possible/present mask、lscpu 拓扑）。Limitations：sched_ext 访问 `info_list` 属罕见竞态（将单独改用 `llc_mask`）；generic cacheinfo 失败会传播到 CPU online；LPM teardown/rebuild 复用 hotplug 回调产生冗余更新；PowerPC 释放 OF-node 引用缺少对 lockless `dev->of_node` 读者的同步属既有问题（另案修复）。无实际性能提升/回退数字；cache-aware 调度在 PowerPC 上仍受 `llc_override` 参数控制。

## 我可以参与的点

- **testing**：在有 split L2/L3 cache 的 powermac / 旧 PowerPC 设备树平台上测试 v4（boot、`/sys/devices/system/cpu/cpu<N>/cache` 层级与属性值、lscpu 拓扑），补充作者所缺的实机证据，尤其是 PATCH 4。
- **testing**：在 Power11 LPAR 上复跑 LPM teardown/rebuild 与 DLPAR 移除/添加（含 lockdep、未 boot 时存在的 CPU、复用 NUMA 节点 CPU ID）以及 `cpus_read_lock` 跨 LPM 的并发验证。
- **review**：审 `cacheinfo_rebuild_all()`/`cacheinfo_teardown_all()` 在 `cpus_read_lock` 下的并发安全与 best-effort rebuild 的失败恢复路径，检查 `cache_setup_of_node()` 的 `level` 跟踪是否覆盖 split L2/L3 与 unified/d-cache 组合。
- **discussion**：在列表协助明确跨子系统合并路径（drivers/base、cpuhp、sched/topology 注释）并推动 sched_ext 改用 `llc_mask` 的独立补丁。

## 参考链接

- v4 cover（0/9，今天）: https://lore.kernel.org/all/20261214104354.200832-1-sshegde@linux.ibm.com/
- v4 patch 9/9（今天）: https://lore.kernel.org/all/20261214104354.200832-10-sshegde@linux.ibm.com/
- v3 cover: https://lore.kernel.org/all/20261209141544.388107-1-sshegde@linux.ibm.com/
- v2 cover: https://lore.kernel.org/all/20261127152242.306333-1-sshegde@linux.ibm.com/
- 作者 12-11 关于 powermac/锁简化的回复: https://lore.kernel.org/all/af36ee7d-c079-42db-827f-ac21f5188a4e@linux.ibm.com/
- tip-bot commit / stable backport: 未获取到
