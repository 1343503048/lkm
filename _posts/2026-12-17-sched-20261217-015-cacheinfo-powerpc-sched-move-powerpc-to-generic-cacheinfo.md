---
id: sched-20261217-015
date: '2026-12-17'
subject: 'cacheinfo, powerpc, sched: Move powerpc to generic cacheinfo'
subsystem: sched
type: feature
status: under_review
severity: none
thread_root_msgid: <20261209141544.388107-1-sshegde@linux.ibm.com>
lore_url: https://lore.kernel.org/all/b5e03a92-9da1-4f45-8e94-05549879a920@linux.ibm.com/
authors:
- Shrikanth Hegde
maintainers_involved: []
current_version: v4
patch_series:
- version: v1
  msgid: <20261118163639.890546-6-sshegde@linux.ibm.com>
  date: '2026-11-18'
  summary: 5 补丁系列，sched 侧删除 PowerPC get_effective_llc_bytes() 恒返回 0 的过期注释
  review_outcome: 无 review
- version: v2
  msgid: <20261127152242.306333-1-sshegde@linux.ibm.com>
  date: '2026-11-27'
  summary: 6 补丁：新增 generic cacheinfo teardown/rebuild helper、PowerPC CPUHP 时序、DLPAR/LPM
    支持与注释更新
  review_outcome: 作者在 PowerVM/PowerNV 测试通过，等 LPM 测试与平台反馈
- version: v3
  msgid: <20261209141544.388107-1-sshegde@linux.ibm.com>
  date: '2026-12-09'
  summary: 围绕 DLPAR stale offline node reference 与 LPM 代码锁简化
  review_outcome: 作者回复 Sashiko 意见，计划让 sched_ext 改用 llc_mask，倾向 read_lock 简化
- version: v4
  msgid: null
  date: '2026-12-16'
  summary: '9 补丁（含 PATCH 4 cacheinfo: Support higher level split caches）；作者感谢 Matt
    测试，未见 split L2 cache，计划无反馈则 drop PATCH 4'
  review_outcome: 今日无 PowerPC/sched 维护者新 review
upstream_commit: null
fixes_commit: null
merged_branch: null
merge_assessment:
  likelihood: medium
  blocking_issues:
  - 需确认是否存在使用中的 split L2/L3 powermac 平台以决定 PATCH 4 去留
  - 缺 PowerPC/cacheinfo/sched 维护者正式 review
  - LPM/DLPAR 锁简化与 sched_ext 改用 llc_mask 尚未闭环
  - v4 完整 cover/changelog 未在今日缓存获取到
  next_action: 作者收集平台反馈后决定 drop PATCH 4 并定稿；维护者评审锁方案与 sched_ext 侧改动
contribution_opportunities:
- kind: testing
  description: 在 powermac/不同 device-tree PowerPC 与 PowerNV/LPAR 上启动 v4，比较 cache sysfs
    拓扑并回帖平台信息
- kind: testing
  description: 在 PowerPC 上启用 cache-aware scheduling 复测 LLC size 与 stress-ng/hackbench
    负载收益
- kind: review
  description: 审 LPM/DLPAR teardown/rebuild helper、read_lock 简化与 sched_ext llc_mask
    改动
generated_at: '2026-12-17T23:59:00+08:00'
source_email_count: 1
related_articles:
- sched-20261119-010
- sched-20261127-019
- sched-20261211-010
tags:
- topology
title: 'cacheinfo, powerpc, sched: Move powerpc to generic cacheinfo'
layout: article
---

## TL;DR
本文为增量更新，完整脉络见下。

- <a class="article-ref" href="/lkm/2026/11/19/sched-20261119-010-sched-topology-remove-stale-comment-around-llc-bytes-on-powe.html">sched-20261119-010</a>：Shrikanth Hegde（IBM）发 5 补丁系列的最后一枚 sched 侧补丁：PowerPC 现已填充 generic cacheinfo，`get_effective_llc_bytes()` 已能在 PowerPC 上读取 LLC size，故删除 `sched_update_llc_bytes()` 上方「PowerPC 上 `get_effective_llc_bytes()` 恒返回 0、因而 cache-aware 调度在 PowerPC 上被禁用」的过期注释。纯注释清理，7 行删除，无功能变更。当日未见 review。
- <a class="article-ref" href="/lkm/2026/11/27/sched-20261127-019-cacheinfo-powerpc-sched-move-powerpc-to-generic-cacheinfo.html">sched-20261127-019</a>：**系列重发为 v2（6 补丁）**，cover subject 变为 `cacheinfo, powerpc, sched: Move powerpc to generic cacheinfo`。v2 相对 v1 增加 generic cacheinfo 的完整 teardown 与事务性 rebuild helper（应对 pSeries LPM 固件拓扑替换与 DLPAR 移除/添加）、LPM 期间持 CPU hotplug 写锁、新增排在 generic cacheinfo 之前的 PowerPC CPUHP 状态保证 DLPAR 新 CPU 的 `cpu_dev->of_node` 已关联、清理 DLPAR 失败/移除后的 cache 状态；patch 6/6 仍为 `sched/topology: Remove stale comment around llc_bytes on powerpc`。作者在 PowerVM LPAR 与 PowerNV（Power9）测试通过（LPM teardown/rebuild 未测），说明休假两周等 LPM 测试结果。
- <a class="article-ref" href="/lkm/2026/12/11/sched-20261211-010-cacheinfo-powerpc-sched-move-powerpc-to-generic-cacheinfo.html">sched-20261211-010</a>：**v3 后作者 Shrikanth Hegde 向 Thorsten、Matt 求助测试 powermac，并重新审视 LPM/DLPAR 锁设计**。Sashiko 指 powermac 若有 Split L2/L3 cache，迁到 generic cacheinfo 可能破坏启动（generic cacheinfo 目前只处理 split L1）；作者希望仅在存在实际在用平台（不只是设备树 legacy 平台）时才改，请 Thorsten/Matt 测试并比较 `/sys/devices/system/cpu/cpu<N>/cache`，并给出 `cache_setup_of_node()` 递增 `level` 跟踪的修复 diff；LPM/DLPAR 锁方面作者判断调用点几乎都在 hotplug 串行上下文，唯一例外是 sched_ext `cpu_llc_mask`/`scx_cid_init`（认为应改用 `llc_mask`），计划改用 `read_lock`。
- <a class="article-ref" href="/lkm/2026/12/17/sched-20261217-015-cacheinfo-powerpc-sched-move-powerpc-to-generic-cacheinfo.html">sched-20261217-015</a>（今天）：**v4（9 补丁）出现，Matt 已帮忙测试**（回复中感谢「Thanks for trying it. Appreciated!」；Matt 的测试邮件原文不在今日缓存）。作者表示「so far, we haven't seen split L2 caches」，并说会再 Cc MAINTAINERS 中更多相关维护者/平台负责人（「Feel free to shout at me if it breaks your system」）；**明确若无人报告 split L2/L3 cache，计划 drop PATCH 4 "cacheinfo: Support higher level split caches"**。今日无 sched/powerpc 维护者 review，无新版本。

## 背景与问题
（承接 <a class="article-ref" href="/lkm/2026/11/19/sched-20261119-010-sched-topology-remove-stale-comment-around-llc-bytes-on-powe.html">sched-20261119-010</a>、<a class="article-ref" href="/lkm/2026/11/27/sched-20261127-019-cacheinfo-powerpc-sched-move-powerpc-to-generic-cacheinfo.html">sched-20261127-019</a> 与 <a class="article-ref" href="/lkm/2026/12/11/sched-20261211-010-cacheinfo-powerpc-sched-move-powerpc-to-generic-cacheinfo.html">sched-20261211-010</a>）

`kernel/sched/topology.c` 的 `sched_update_llc_bytes()` 曾有一段注释声称 PowerPC 不走 generic cacheinfo 框架、`get_effective_llc_bytes()` 读不到 LLC size，因此 cache-aware 调度在 PowerPC 上关闭。随着 PowerPC 迁移到 generic cacheinfo，该前提已不成立，注释变成误导。

v2 cover 进一步说明动机：在 PowerPC 上启用 Cache Aware Scheduling（带 `llc_override` 内核参数）时，调度器通过 `get_effective_llc_bytes()` 获取有效 LLC 容量，而该函数依赖 generic cacheinfo；PowerPC 维护独立 cacheinfo 实现且不填充 `struct cpu_cacheinfo`，导致 `llc_bytes` 为 0、byte-capacity 检查在进程有可见内存占用后实际上禁用了 cache-aware placement。作者选择把 PowerPC 迁到 generic cacheinfo（而非在 arch 中加 physical LLC size 的 fallback），同时移除 PowerPC 独立的 cache sysfs 接口。

今天新增的风险/问题进展：

- **powermac Split L2/L3 cache 风险缓解**：Sashiko 此前担心 generic cacheinfo 只支持 split L1，若 powermac 存在 Split L2/L3，迁移后可能启动失败；今日作者表示在已测试平台（含 Matt 的测试）上「haven't seen split L2 caches」，将再 Cc MAINTAINERS 中的平台负责人并请大家测试；若无人报告 split L2/L3，**计划在 v5 或最终版 drop 第 4 补丁**（`cacheinfo: Support higher level split caches`），以缩小改动面。
- **LPM/DLPAR 锁简化**：此前 Sashiko 对 `post_mobility_fixup` 复杂锁提边界情况；作者认为目标仅是阻止并发读者访问 cache leaf 的 `info_list`，并指出 sched_ext 的访问是唯一非 hotplug 串行上下文（计划让其改用 `llc_mask`）。

## 技术方案
（承接 <a class="article-ref" href="/lkm/2026/11/19/sched-20261119-010-sched-topology-remove-stale-comment-around-llc-bytes-on-powe.html">sched-20261119-010</a>、<a class="article-ref" href="/lkm/2026/11/27/sched-20261127-019-cacheinfo-powerpc-sched-move-powerpc-to-generic-cacheinfo.html">sched-20261127-019</a> 与 <a class="article-ref" href="/lkm/2026/12/11/sched-20261211-010-cacheinfo-powerpc-sched-move-powerpc-to-generic-cacheinfo.html">sched-20261211-010</a>）

v1 patch 5/5：删除 `sched_update_llc_bytes()` 上方过期注释（含「get_effective_llc_bytes() returns 0 on PowerPC」「PowerPC does not use the generic cacheinfo framework」等），保留函数说明；无行为变化。

**v2（6 补丁，9 文件 +368/−953）**：

1. `cacheinfo: Allow architectures to provide custom cache IDs`：PowerPC 固件 cache node 不总对应一个硬件 cache 实例（Power11 一个 firmware CPU node 可代表 8 threads，`ibm,thread-groups` 把其分为两个 SMT4 共享 cache 组），允许架构基于物理 cache-sharing 拓扑提供 cache ID。
2. `cacheinfo: Support unified caches described by d-cache properties`：PowerPC 设备树常用 `d-cache-*` 属性描述统一 cache，通用 cacheinfo 扩展为可读取这些属性并保留 `CACHE_TYPE_UNIFIED`。
3. `cacheinfo: Add firmware topology replacement helpers`：为 pSeries LPM（拓扑替换）与 DLPAR（CPU 及其 cache node 被摘除）新增显式 generic cacheinfo 整树 teardown 与 rebuild helper，在 CPU hotplug 写锁下替换（排除 hotplug readers）；普通 hotplug 行为不变。
4. `powerpc: Set CPU device OF node before generic cacheinfo setup`：新增紧邻 `CPUHP_AP_BASE_CACHEINFO_ONLINE` 之前的 PowerPC CPUHP 状态，保证 DLPAR 新 CPU 在 generic cacheinfo 初始化时 `cpu_dev->of_node` 已关联；离线按反序执行，确保 generic cacheinfo 先移除再释放 OF-node 引用。
5. `powerpc/cacheinfo: Move to generic cacheinfo`：PowerPC 主体迁移到 generic cacheinfo，删除独立实现（`arch/powerpc/kernel/cacheinfo.c` 大幅精简、删除 `cacheinfo.h`）。
6. `sched/topology: Remove stale comment around llc_bytes on powerpc`：删除过期注释并更新 `sched_update_llc_bytes()` 注释。

**v3 后至今日（v4，9 补丁）的技术讨论**：

- **powermac split L2/L3 潜在修复 diff（此前给出，v4 中是否保留/调整未在今日缓存中获取到）**：`drivers/base/cacheinfo.c` `cache_setup_of_node()` 引入 `unsigned int level = 1;`，把 `if (this_leaf->level != 1)` 改为 `if (this_leaf->level != level)`，向上找 `of_find_next_cache_node(np)` 后 `level = this_leaf->level;`，以在 split L1 之外逐级匹配。今天作者倾向若确认没有 split L2/L3 即 drop patch 4（`cacheinfo: Support higher level split caches`），而非依赖该 diff。
- **LPM/DLPAR 锁简化**：目标仅是阻止并发读者访问 cache leaf 的 `info_list`；此前检查所有调用点后确认几乎均在 `CPUHP_AP_BASE_CACHEINFO_ONLINE` 等 hotplug 串行上下文，唯一例外是 sched_ext 的 `cpu_llc_mask`/`scx_cid_init` 路径，作者认为 sched_ext 应改用 `llc_mask`，去掉该点后仅用 `read_lock` 即可。

## 版本演进与当前进展
*current_version: v4（2026-12-16/17，`[PATCH v4 0/9]`，9 补丁；v4 cover 原文未在今日缓存中获取到）*。

- v1（2026-11-18，`<20261118163639.890546-6-sshegde@linux.ibm.com>`，5 补丁）：sched 侧仅捕获 patch 5/5 删过期注释，无 review（<a class="article-ref" href="/lkm/2026/11/19/sched-20261119-010-sched-topology-remove-stale-comment-around-llc-bytes-on-powe.html">sched-20261119-010</a>）。
- v2（2026-11-27，`<20261127152242.306333-1-sshegde@linux.ibm.com>`，6 补丁）：扩为 6 补丁，加 cacheinfo 扩展/重建 helper、DF 节点时序与 DLPAR/LPM 支持（<a class="article-ref" href="/lkm/2026/11/27/sched-20261127-019-cacheinfo-powerpc-sched-move-powerpc-to-generic-cacheinfo.html">sched-20261127-019</a>）。
- v3（2026-12-09，`<20261209141544.388107-1-sshegde@linux.ibm.com>`）：围绕 DLPAR stale offline node reference 与 LPM 锁简化（<a class="article-ref" href="/lkm/2026/12/11/sched-20261211-010-cacheinfo-powerpc-sched-move-powerpc-to-generic-cacheinfo.html">sched-20261211-010</a>）。
- **v4（今天进入缓存）**：9 补丁，含 PATCH 4 `cacheinfo: Support higher level split caches`；作者感谢 Matt 测试，表示未见 split L2 cache，将再 Cc MAINTAINERS 中平台负责人；若无人报告 split L2/L3，计划 drop PATCH 4。作者在今日回复中未给出 v4 相对 v3 的完整 changelog（原文未在今日缓存）。

## Maintainer 意见与讨论焦点
- **Shrikanth Hegde（作者，IBM）**：感谢 Matt 测试；表示目前未见 split L2 cache；主动扩大 Cc 到 MAINTAINERS 中可能有不同平台的维护者；承诺若无人报告 split L2/L3 则 drop PATCH 4，以降低风险与变更面；此前也倾向简化 LPM 锁并让 sched_ext 改用 `llc_mask`。
- **Matt（测试者，身份来自作者回复称呼）**：今日缓存正文前作者回复感谢 Matt 尝试 v4（Matt 的原始测试结果/使用的平台未在今日缓存中获取到）。
- **Thorsten / PowerPC 维护者、Sashiko**：此前 Sashiko 指出 powermac split L2/L3 启动风险；作者今日仍在等待真实平台反馈；今日缓存无 Thorsten 或 PowerPC 维护者新回复。
- 无 NAK；焦点是 **PATCH 4（cacheinfo: Support higher level split caches）是否保留** 以及 LPM/DLPAR 锁是否可简化为 `read_lock`。

## 合入评估
*likelihood=medium*。系列解决 PowerPC cache-aware 调度因 `llc_bytes == 0` 失效的问题，v4 已获至少一位测试者尝试且作者准备在无 split L2/L3 平台时删掉风险最高的 PATCH 4，方向清晰；但仍缺 PowerPC/sched 维护者（如 Thorsten、Ingo/Peter）正式 review，v4 完整 changelog 未在今日缓存、LPM/DLPAR 的锁简化还取决于 sched_ext 改用 `llc_mask` 的补丁是否先落地。*blocking_issues*：① 需确认是否存在使用中的 split L2/L3 powermac 平台（决定 PATCH 4 去留）；② 缺 PowerPC/cacheinfo/sched 维护者 review；③ LPM/DLPAR 锁简化与 sched_ext `llc_mask` 修改需闭环；④ v3→v4 改动细节需作者提供 changelog。*next_action*：作者收集平台反馈后决定 drop PATCH 4 并发 v5/定稿；维护者评审并处理 LPM/DLPAR 锁与 sched_ext 侧改动。

## 效果评估
- 此前 PowerPC 实测背景（来自 v2）：`llc_bytes` 为 0 导致 byte-capacity 检查实际禁用 cache-aware placement；作者 PowerVM LPAR 与 PowerNV（Power9）测试通过，LPM teardown/rebuild 未测。
- 今日新效果数据：作者仅确认「so far, we haven't seen split L2 caches」与 Matt 已尝试 v4；无新的量化性能/兼容性测试数字，Matt 的原始测试细节未在今日缓存中获取到。
- 相关 cache-aware 系列（另文）曾报告 POWER9 上 `stress-ng sem` 因零 LLC fail-open 回退 29%，本系列落地后该问题按预期消失（Tim Chen 在另文中的判断）。

## 我可以参与的点
- **testing**：在 powermac / 带 Split L2/L3 或不同 device-tree 的 PowerPC 平台（以及 PowerNV/PowerVM LPAR）启动 v4，比较 `/sys/devices/system/cpu/cpu<N>/cache`，把平台型号与 `lscpu`/拓扑结果回帖，回答作者「是否存在 split L2/L3 平台」的疑问，决定 PATCH 4 去留。
- **testing**：在 PowerPC 上启用 cache-aware scheduling（`llc_override`）复测 `get_effective_llc_bytes()` 与 `stress-ng sem`/hackbench 等负载，验证 LLC size 正确报告后的收益。
- **review**：审阅 LPM/DLPAR teardown/rebuild helper 与 `read_lock` 简化方案，以及 sched_ext `cpu_llc_mask` 改用 `llc_mask` 的必要性。

## 参考链接
- 今日回复（v4 9 补丁线程，作者）: https://lore.kernel.org/all/b5e03a92-9da1-4f45-8e94-05549879a920@linux.ibm.com/
- v3 cover（此前）: https://lore.kernel.org/all/20261209141544.388107-1-sshegde@linux.ibm.com/
- v2 cover: https://lore.kernel.org/all/20261127152242.306333-1-sshegde@linux.ibm.com/
- v1 patch 5/5: https://lore.kernel.org/all/20261118163639.890546-6-sshegde@linux.ibm.com/
- v4 cover: 未获取到（今日仅含作者回复）
- tip-bot commit: 未获取到
- stable backport: 未获取到
