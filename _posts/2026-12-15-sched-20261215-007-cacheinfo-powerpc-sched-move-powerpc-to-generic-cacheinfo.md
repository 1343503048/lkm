---
id: sched-20261215-007
date: '2026-12-15'
subject: 'cacheinfo, powerpc, sched: Move powerpc to generic cacheinfo'
subsystem: sched
type: feature
status: under_review
severity: none
thread_root_msgid: <20261214104354.200832-1-sshegde@linux.ibm.com>
lore_url: https://lore.kernel.org/all/20261214104354.200832-1-sshegde@linux.ibm.com/
authors:
- Shrikanth Hegde
maintainers_involved: []
current_version: v4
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
  review_outcome: LPM 未测、作者休假前发出；sashiko 报 powermac split L2/L3 风险与 post_mobility_fixup
    锁边界
- version: v3
  msgid: <20261209141544.388107-1-sshegde@linux.ibm.com>
  date: '2026-12-09'
  summary: 6 补丁：不在 DT 更新期持写锁、cache 叶子用 cache-size、online 前处理 stale of_node、改用 of_cpu_device_node_get、简化
    LPM/DLPAR 锁设计
  review_outcome: Sashiko 指出 powermac split L2/L3 风险与 post_mobility_fixup 锁边界；作者请求
    powermac 测试并给出 level 递增修复 diff；Tim 对 v2 意见仍在
- version: v4
  msgid: <20261214104354.200832-1-sshegde@linux.ibm.com>
  date: '2026-12-15'
  summary: 9 补丁（cover/补丁正文不在本日缓存）；作者请其它 PowerPC 平台测试不同 device-tree cache 描述
  review_outcome: Matt Turner 在 iMac G4（ppc32、CONFIG_SMP=n、v7.4-rc6）给 Tested-by：L1
    cache sysfs/lscpu 不变、无 dmesg 错误、新增 uevent；但 L2 路径未覆盖，L1 无 id 文件（cache_of_set_id
    匹配起点）
upstream_commit: null
fixes_commit: null
merged_branch: null
merge_assessment:
  likelihood: medium
  blocking_issues:
  - powermac split L2/L3 兼容性无平台实测确认（Matt 的 iMac G4 无 L2 描述）
  - unified/split L2 路径（patch 2/4）未被测试覆盖，需有 L2 OF 描述的 PowerPC 平台
  - L1 无 id 文件的覆盖偏差需作者澄清/修（cache_of_set_id/match_cache_node 起点）
  - LPM teardown/rebuild 与 DLPAR 实测结果未出现
  - LPM/DLPAR 锁简化方案（write_lock）待复核
  - sched_ext 改用 llc_mask 的后续补丁未发出
  - 缺跨子系统维护者 review 与收取
  next_action: 等待更多 PowerPC 平台（含 L2 描述）测试与 LPM 结果；作者澄清 id 暴露范围、回应 sashiko 并对齐 sched_ext
    llc_mask 补丁；子系统维护者评审收取
contribution_opportunities:
- kind: testing
  description: 带 l2-cache 描述的 PowerPC 平台（PowerMac G5/POWER9 裸机）测试 v4 的 patch 2/4 与
    cache index*/id，回帖 lscpu -C/sysfs/dmesg
- kind: testing
  description: pSeries LPM/DLPAR 补测 teardown/rebuild；与 sched/cache footprint 系列组合在
    IC922 跑 stress-ng sem/NAS MG 验证 CAS 行为
- kind: review
  description: 核对 cache_of_set_id/match_cache_node 的 fw_token 匹配起点、patch 3 锁边界、sched_ext
    scx_cid_init/cpu_llc_mask 是否改 llc_mask
- kind: discussion
  description: 确认 powermac split L2/L3 是否必须支持及 level 修复是否纳入，明确 id 暴露范围预期语义
generated_at: '2026-12-15T23:59:00+08:00'
source_email_count: 1
related_articles:
- sched-20261119-010
- sched-20261127-019
- sched-20261209-011
- sched-20261211-010
tags:
- topology
title: 'cacheinfo, powerpc, sched: Move powerpc to generic cacheinfo'
layout: article
---

## TL;DR

本文为增量更新，完整脉络见下。

- <a class="article-ref" href="/lkm/2026/11/19/sched-20261119-010-sched-topology-remove-stale-comment-around-llc-bytes-on-powe.html">sched-20261119-010</a>：Shrikanth Hegde（IBM）发 5 补丁系列的最后一枚 sched 侧补丁：PowerPC 现已填充 generic cacheinfo（前 4 枚多半是 arch/powerpc 侧改动），`get_effective_llc_bytes()` 已能在 PowerPC 上读取 LLC size，故删除 `sched_update_llc_bytes()` 上方「PowerPC 上 `get_effective_llc_bytes()` 恒返回 0、因而 cache-aware 调度在 PowerPC 上被禁用」的过期注释。纯注释清理，7 行删除，无功能变更。当日未见 review。
- <a class="article-ref" href="/lkm/2026/11/27/sched-20261127-019-cacheinfo-powerpc-sched-move-powerpc-to-generic-cacheinfo.html">sched-20261127-019</a>：**系列重发为 v2（6 补丁）**，cover subject 变为 `cacheinfo, powerpc, sched: Move powerpc to generic cacheinfo`。v2 相对 v1：增加 generic cacheinfo 的完整 teardown 与事务性 rebuild helper（应对 pSeries LPM 固件拓扑替换与 DLPAR 移除/添加）、LPM 期间持 CPU hotplug 写锁、新增一个排在 generic cacheinfo 之前的 PowerPC CPUHP 状态以保证 DLPAR 新 CPU 的 `cpu_dev->of_node` 已关联、清理 DLPAR 失败/移除后的 cache 状态。patch 6/6 仍为 `sched/topology: Remove stale comment around llc_bytes on powerpc`，但注释更新为同时提及 `cacheinfo_rebuild_all()`/`cacheinfo_teardown_all()`。作者在 PowerVM LPAR（Dedicated/Shared）与 PowerNV（Power9）测试通过（LPM teardown/rebuild 未测），并说明接下来休假两周、等 LPM 测试结果后再更新线程。
- <a class="article-ref" href="/lkm/2026/12/09/sched-20261209-011-cacheinfo-powerpc-sched-move-powerpc-to-generic-cacheinfo.html">sched-20261209-011</a>：**v3 发出（6 补丁）**，回应 v2 的 sashiko 与并发意见：不在 device tree 更新期间持有写锁（可能运行很久）；cache 叶子计算统一改用 `cache-size`；处理从未 online 过、或 DLPAR 移除/加入时带不同固件节点的 stale `dev->of_node`（在 online 前检查并更新引用）；改用 `of_cpu_device_node_get` 而非 `of_get_cpu_node`；sashiko 指出 powermac 可能有 Split L2/L3 cache 风险并要求其它 PowerPC 平台测试；作者就锁边界提出简化方案。
- <a class="article-ref" href="/lkm/2026/12/11/sched-20261211-010-cacheinfo-powerpc-sched-move-powerpc-to-generic-cacheinfo.html">sched-20261211-010</a>：v3 后作者向 Thorsten、Matt 求助在 powermac 上测试，并重新审视 LPM/DLPAR 锁设计：Sashiko 指 powermac Split L2/L3 迁到 generic cacheinfo 可能破坏启动（generic cacheinfo 目前只处理 split L1），作者希望只在真实在用的平台改动，请测试并比较 `/sys/devices/system/cpu/cpu<N>/cache`，给出可能的 `cache_setup_of_node()` level 递增修复 diff；作者认为目标只是阻止并发读者访问 cache leaf 的 `info_list`，所有调用点几乎都在 hotplug 锁下串行，唯一例外是 sched_ext 的 `scx_cid_init`/`cpu_llc_mask`，可能需改用 `llc_mask`。
- sched-20261215（今天）：**Matt Turner 在 iMac G4（PowerMac6,1，7448，ppc32，CONFIG_SMP=n，v7.4-rc6）上完成测试并给 `Tested-by`**：该机 Open Firmware 只在 cpu 节点用 `d-cache-*`/`i-cache-*` 描述 L1，没有 `l2-cache` 节点，因此 **unified 与 split L2 路径（patch 2 与 patch 4）未被覆盖**；`/sys/.../cpu0/cache/index{0,1}` 的 Data/Instruction、16K、4-way、128 sets、32-byte lines 与补丁前相同，`lscpu -C` 不变，dmesg 无 cacheinfo 错误/警告，唯一新增文件是 `uevent`。**但他报告没有 `id` 文件**：`cache_of_set_id()` 对 fw_token 就是 cpu 节点本身的叶子永远匹配不到，因为 `match_cache_node()` 从下一层开始遍历；因此 cover letter 里「additionally exposes id」对 L2 及以上成立、对大核 L1（经 `cacheinfo_get_arch_id()`）成立，但对一般 L1 不成立。系列已到 **v4（9 补丁，cover `<20261214104354.200832-1-sshegde@linux.ibm.com>`）**，封面/补丁正文不在本日缓存；本日无作者回复。

## 背景与问题

（承接 <a class="article-ref" href="/lkm/2026/11/19/sched-20261119-010-sched-topology-remove-stale-comment-around-llc-bytes-on-powe.html">sched-20261119-010</a>、<a class="article-ref" href="/lkm/2026/11/27/sched-20261127-019-cacheinfo-powerpc-sched-move-powerpc-to-generic-cacheinfo.html">sched-20261127-019</a>、<a class="article-ref" href="/lkm/2026/12/09/sched-20261209-011-cacheinfo-powerpc-sched-move-powerpc-to-generic-cacheinfo.html">sched-20261209-011</a>、<a class="article-ref" href="/lkm/2026/12/11/sched-20261211-010-cacheinfo-powerpc-sched-move-powerpc-to-generic-cacheinfo.html">sched-20261211-010</a>）

`kernel/sched/topology.c` 的 `sched_update_llc_bytes()` 曾有一段注释声称 PowerPC 不走 generic cacheinfo 框架、`get_effective_llc_bytes()` 读不到 LLC size，因此 cache-aware 调度在 PowerPC 上关闭。随着 PowerPC 迁移到 generic cacheinfo，该前提已不成立，注释变成误导。

v2 cover 进一步说明动机：在 PowerPC 上启用 Cache Aware Scheduling（带 `llc_override` 内核参数）时，调度器通过 `get_effective_llc_bytes()` 获取有效 LLC 容量，而该函数依赖 generic cacheinfo；PowerPC 维护独立 cacheinfo 实现且不填充 `struct cpu_cacheinfo`，导致 `llc_bytes` 为 0，byte-capacity 检查在进程有可见内存占用后实际上禁用了 cache-aware placement。作者选择把 PowerPC 迁到 generic cacheinfo（而非在 arch 中加 physical LLC size 的 fallback），同时移除 PowerPC 独立的 cache sysfs 接口。v2/v3 进一步补齐 LPM/DLPAR 的 teardown/rebuild 与锁设计。

今天（本日缓存中只剩 Matt Turner 对 v4 cover 的测试反馈；v4 的 9 个补丁正文与 cover 细节未在缓存中获取到）：iMac G4 只有 L1 由 OF 描述，因此 unified/split L2 路径未被测试覆盖；`id` 文件在 L1 上缺失暴露了 `cache_of_set_id()` 与 `match_cache_node()` 的匹配起点问题；其余 cache sysfs 输出与 dmesg 均无回归。

## 技术方案

（承接 <a class="article-ref" href="/lkm/2026/11/19/sched-20261119-010-sched-topology-remove-stale-comment-around-llc-bytes-on-powe.html">sched-20261119-010</a>、<a class="article-ref" href="/lkm/2026/11/27/sched-20261127-019-cacheinfo-powerpc-sched-move-powerpc-to-generic-cacheinfo.html">sched-20261127-019</a>、<a class="article-ref" href="/lkm/2026/12/09/sched-20261209-011-cacheinfo-powerpc-sched-move-powerpc-to-generic-cacheinfo.html">sched-20261209-011</a>、<a class="article-ref" href="/lkm/2026/12/11/sched-20261211-010-cacheinfo-powerpc-sched-move-powerpc-to-generic-cacheinfo.html">sched-20261211-010</a>）

- v1 patch 5/5：删除 `sched_update_llc_bytes()` 上方过期注释。
- **v2（6 补丁，9 文件 +368/−953）**：
  1. `cacheinfo: Allow architectures to provide custom cache IDs`：允许架构基于物理 cache-sharing 拓扑提供 cache ID（PowerPC 固件 cache node 不总对应一个硬件 cache 实例，如 Power11 一个 firmware CPU node 代表 8 threads 并可由 `ibm,thread-groups` 分为两个 SMT4 共享 cache 组）。
  2. `cacheinfo: Support unified caches described by d-cache properties`：通用 cacheinfo 扩展为可读取 PowerPC 常用 `d-cache-*` 属性并保留 `CACHE_TYPE_UNIFIED`。
  3. `cacheinfo: Add firmware topology replacement helpers`：为 pSeries LPM 与 DLPAR 新增显式整树 teardown 与 rebuild helper，在 CPU hotplug 写锁下替换。
  4. `powerpc: Set CPU device OF node before generic cacheinfo setup`：新增紧邻 `CPUHP_AP_BASE_CACHEINFO_ONLINE` 之前的 PowerPC CPUHP 状态，保证 DLPAR 新 CPU 在 generic cacheinfo 初始化时 `cpu_dev->of_node` 已关联。
  5. `powerpc/cacheinfo: Move to generic cacheinfo`：PowerPC 主体迁移到 generic cacheinfo，删除独立实现。
  6. `sched/topology: Remove stale comment around llc_bytes on powerpc`：删除过期注释并更新 `sched_update_llc_bytes()` 注释（引用 `cacheinfo_cpu_online()`、`cacheinfo_cpu_pre_down()`、`cacheinfo_rebuild_all()`、`cacheinfo_teardown_all`）。
- v3：不在 device tree 更新期间持写锁；cache 叶子计算改用 `cache-size`；online 前处理 stale `dev->of_node`（`of_cpu_device_node_get`）；作者给出 `cache_setup_of_node()` 递增 `level` 以支持 powermac split L2/L3 的可能修复 diff；对 LPM/DLPAR 锁做简化（`write_lock` 阻止并发读者访问 cache leaf 的 `info_list`，调用点几乎都在 hotplug 串行上下文，唯一例外为 sched_ext）。
- **v4（今天，据邮件 subject 为 `[PATCH v4 0/9]`，9 补丁；cover/补丁正文不在本日缓存）**：作者请其它 PowerPC 平台（尤其是不同 device-tree cache 描述的机器）测试；Matt Turner 明确说明本次测试只覆盖 L1 描述（Open Firmware 仅在 cpu 节点提供 `d-cache-*`/`i-cache-*`，无 `l2-cache` 节点），因此 patch 2（unified cache）与 patch 4 的 L2 相关路径未被 exercised；`id` 暴露问题：`cache_of_set_id()` 对 fw_token 为 cpu 节点自身的叶子匹配失败，因 `match_cache_node()` 从下一层开始走。

## 版本演进与当前进展

*current_version: v4（2026-12-15，`<20261214104354.200832-1-sshegde@linux.ibm.com>`，9 补丁；封面/补丁正文未在本日缓存中获取到）*。

- v1（2026-11-18 左右，`<20261118163639.890546-6-sshegde@linux.ibm.com>`）：单枚 sched 侧补丁，当日无 review（<a class="article-ref" href="/lkm/2026/11/19/sched-20261119-010-sched-topology-remove-stale-comment-around-llc-bytes-on-powe.html">sched-20261119-010</a>）。
- v2（2026-11-27，`<20261127152242.306333-1-sshegde@linux.ibm.com>`）：6 补丁扩展 generic cacheinfo 与 PowerPC 迁移，作者休假前发出；sashiko 报 powermac split L2/L3 与锁边界（<a class="article-ref" href="/lkm/2026/11/27/sched-20261127-019-cacheinfo-powerpc-sched-move-powerpc-to-generic-cacheinfo.html">sched-20261127-019</a>）。
- v3（2026-12-09，`<20261209141544.388107-1-sshegde@linux.ibm.com>`）：6 补丁，修正 v2 的 sashiko/并发意见，作者在 PowerVM LPAR 与 PowerNV 测试（LPM 未测），请求 powermac 测试（<a class="article-ref" href="/lkm/2026/12/09/sched-20261209-011-cacheinfo-powerpc-sched-move-powerpc-to-generic-cacheinfo.html">sched-20261209-011</a>）。
- 12-11：作者向 Thorsten、Matt 再次求助测试，重新审视 LPM/DLPAR 锁与 sched_ext 访问路径（<a class="article-ref" href="/lkm/2026/12/11/sched-20261211-010-cacheinfo-powerpc-sched-move-powerpc-to-generic-cacheinfo.html">sched-20261211-010</a>）。
- **v4（2026-12-15，今天）**：扩为 9 补丁（具体新增/改动未在本日缓存中获取到）；**Matt Turner 在 iMac G4（PowerMac6,1、7448、ppc32、CONFIG_SMP=n、v7.4-rc6）上测试并给 `Tested-by`**，确认现有 L1 cache sysfs 与 `lscpu -C` 不变、dmesg 无 cacheinfo 错误/警告、唯一新增文件为 `uevent`；同时报告 L1 无 `id` 文件的原因（`cache_of_set_id()` 匹配起点）以及 L2 路径未被覆盖。无作者回复。

## Maintainer 意见与讨论焦点

- **Matt Turner（PowerPC 测试者）**：今天给出唯一反馈——iMac G4 上测试通过并 `Tested-by: Matt Turner <mattst88@gmail.com>`；同时提出两点技术观察：① 该机 OF 只描述 L1，unified/split L2 路径（patch 2 与 4）未被覆盖；② 通用路径下 L1 叶子不生成 `id` 文件，因为 `cache_of_set_id()` 需匹配叶子自身的 fw_token，而 `match_cache_node()` 从下一级节点开始遍历，因此 cover letter 所述「additionally exposes id」对 L2 及以上、以及大核经 `cacheinfo_get_arch_id()` 的 L1 成立，对一般 L1 不成立。
- **Thorsten（此前被求助者）**：本日缓存无其回复。
- **sashiko-bot（此前轮次）**：曾在 v2/v3 指出 powermac Split L2/L3 启动风险与 `post_mobility_fixup` 锁边界；v4 是否已处理这些发现未在本日缓存中获取到。
- **争议与未解决点**：① powermac split L2/L3 兼容性仍未验证（Matt 的机器无 L2 描述）；② `id` 暴露覆盖范围的偏差是补注释/调整 cover 还是修 `cache_of_set_id()` 未定；③ LPM teardown/rebuild 实测结果仍未出现；④ sched_ext 改用 `llc_mask` 的后续补丁未发出；⑤ 本日无 sched/cacheinfo/powerpc 维护者 review。

## 合入评估

*likelihood=medium*。系列经过 v1→v4 多轮迭代、PowerNV 与 PowerVM 已测、iMac G4 今天新获 `Tested-by`；但该系列横跨 cacheinfo、powerpc、sched/topology 三个子系统（9 补丁/9 文件 +368/−953），LPM teardown/rebuild 与 split L2/L3 仍缺实测，`id` 暴露偏差与 sched_ext 访问点未闭合，且本日无维护者表态。

*blocking_issues*：① powermac split L2/L3（及可能需 `cache_setup_of_node()` level 修复）仍无平台实测确认；② unified/split L2 路径（patch 2/4）未被 Matt 测试覆盖，需有 L2 OF 描述的 PowerPC 平台验证；③ L1 无 `id` 文件的覆盖偏差需作者澄清/修；④ LPM teardown/rebuild 与 DLPAR 实测结果未出现；⑤ LPM/DLPAR 锁简化方案（`write_lock`）待复核；⑥ sched_ext 改用 `llc_mask` 的后续补丁未发出；⑦ 缺跨子系统维护者 review 与收取。*next_action*：等待更多 PowerPC 平台（含 L2 cache 描述的机器）测试反馈与 LPM 测试结果；作者澄清 `id` 暴露范围（修 `cache_of_set_id()`/`match_cache_node()` 或更新 cover/changelog）、整理 v4 对 sashiko 意见的回应并发 sched_ext `llc_mask` 补丁；各子系统维护者评审收取。

## 效果评估

本日无性能数据。Matt 的测试为功能回归验证：iMac G4 上 `/sys/devices/system/cpu/cpu0/cache/index{0,1}`（Data/Instruction、16K、4-way、128 sets、32-byte lines）与 `lscpu -C` 输出与补丁前一致，dmesg 无 cacheinfo 错误/警告，仅新增 `uevent` 文件；这是「无回归」的证据而非收益数据。系列的预期收益（PowerPC 上 `llc_bytes` 正确、cache-aware scheduling 可启用）仍需在 PowerPC 上测 CAS（例如 Jirka 的 IC922 `stress-ng sem`，见 <a class="article-ref" href="/lkm/2026/12/15/sched-20261215-006-sched-cache-use-the-rss-as-the-footprint-floor-until-the-sec.html">sched-20261215-006</a>）才能验证。

## 我可以参与的点

- **testing**：在带 L2 cache 设备树描述（`l2-cache` 节点）的 PowerPC 平台（如 PowerMac G5、POWER9 裸机）上测试 v4，重点覆盖 patch 2 的 unified cache 与 patch 4 的路径、以及 `/sys/.../cache/index*/id` 是否出现；把 `lscpu -C`、cache sysfs 与 dmesg 结果回帖。
- **testing**：在 pSeries LPM 环境补测 `cacheinfo_rebuild_all()`/`cacheinfo_teardown_all()` 与 DLPAR 流程，并可把本系列与 `sched/cache` footprint 系列组合在 IC922 上跑 `stress-ng sem`/NAS MG，验证 `llc_bytes` 非 0 后 CAS 行为（回应 Jirka 在 <a class="article-ref" href="/lkm/2026/12/15/sched-20261215-006-sched-cache-use-the-rss-as-the-footprint-floor-until-the-sec.html">sched-20261215-006</a> 的提议）。
- **review**：核对 `cache_of_set_id()`/`match_cache_node()` 的 fw_token 匹配起点，判断 L1 无 `id` 是否应在代码里修（把 cpu 节点自身也作为可匹配层级）而非仅改 cover；审阅 patch 3 的 teardown/rebuild 与 `cacheinfo_cpu_online()` 调用关系的锁边界；检查 sched_ext `scx_cid_init`/`cpu_llc_mask` 是否需改 `llc_mask`。
- **discussion**：在列表确认 powermac split L2/L3 是否属于必须支持的范围（以及 `cache_setup_of_node()` level 修复是否纳入 v4/v5），并明确 `id` 暴露范围的预期语义。

## 参考链接

- v4 cover: https://lore.kernel.org/all/20261214104354.200832-1-sshegde@linux.ibm.com/
- Matt Turner 的 Tested-by（今天）: https://lore.kernel.org/all/CAEdQ38H8Uup076EdfXWiwi_KzSVFgwcQWpKUvjNZpn3G=F0OuA@mail.gmail.com/
- v3 cover（旧）: https://lore.kernel.org/all/20261209141544.388107-1-sshegde@linux.ibm.com/
- v2 cover（旧）: https://lore.kernel.org/all/20261127152242.306333-1-sshegde@linux.ibm.com/
- tip-bot commit / stable backport: 未获取到
