---
id: sched-20261125-008
date: '2026-11-25'
subject: 'sched/fair: SIS_UTIL limit in select_idle_capacity() leaves busy tasks on
  little CPUs while big CPUs are idle'
subsystem: sched
type: regression
status: under_review
severity: high
thread_root_msgid: <CY5P221MB09262B7D6A68954CC1B3199FBD442@CY5P221MB0926.NAMP221.PROD.OUTLOOK.COM>
lore_url: https://lore.kernel.org/all/CY5P221MB09262B7D6A68954CC1B3199FBD442@CY5P221MB0926.NAMP221.PROD.OUTLOOK.COM/
authors: []
maintainers_involved:
- Vincent Guittot
current_version: null
patch_series: []
upstream_commit: null
fixes_commit: 61ea17a63719
merged_branch: null
merge_assessment:
  likelihood: medium
  blocking_issues:
  - 尚无正式修复补丁（revert 或修正 SIS_UTIL 预算）
  - max(llc_weight, 32) 与 idle_cores !SMT 门控方案需收敛并验证扫描开销
  - 需更多平台验证
  next_action: Chen Yu 按草拟 diff 发正式补丁，维护者评审并决定是否先 revert 保底
contribution_opportunities:
- kind: testing
  description: 在手机 SoC、非对称 x86 与不同 LLC 规模平台复测修正方案与 revert 的延迟/扫描开销
- kind: review
  description: 审阅 max(llc_weight,32) 与 idle_cores !SMT 门控的边界行为
- kind: discussion
  description: 在 revert 保底与修正 SIS_UTIL 路线间给出取舍意见并补充平台数据
generated_at: '2026-11-26T00:05:00+08:00'
source_email_count: 5
related_articles:
- sched-20261113-001
tags:
- cfs
- load_balance
- regression
title: 'sched/fair: SIS_UTIL limit in select_idle_capacity() leaves busy tasks on
  little CPUs while big CPUs are idle'
layout: article
---

## TL;DR

本文为增量更新，完整脉络见下。

- <a class="article-ref" href="/lkm/2026/11/13/sched-20261113-001-revert-sched-fair-add-sis-util-support-to-select-idle-capaci.html">sched-20261113-001</a>：Usama Arif 提交 revert 补丁，回退 `61ea17a63719`（给 `select_idle_capacity()` 套用 SIS_UTIL 扫描预算）：该提交在非对称路径下因零扫描预算而跳过 allowed domain 的全量搜索，导致唤醒型延迟敏感负载的分钟级 p50 延迟从 129ms 恶化到 223ms。补丁带完整 benchmark 数据与 `Fixes:` 标签，并 Cc stable，属于明确的回归修复，但当日尚未有维护者表态。
- <a class="article-ref" href="/lkm/2026/11/25/sched-20261125-008-sched-fair-sis-util-limit-in-select-idle-capacity-leaves-bus.html">sched-20261125-008</a>（今天）：回归线程继续发酵——Christian Loehle 在 Pixel 6（无 CLS）复现同样问题、主要影响 CPU7，并确认 James 的补丁恢复良好行为；K Prateek Nayak 提议把 `{set,test}_idle_cores()` 扩展到 !SMT 作为是否跳过 SIS_UTIL 的门控；Vincent Guittot 指出 SIS_UTIL 对每 LLC 核心数少的系统不公平（12 核 LLC 在平均利用率 839 就跳过扫描，而 64/更大 LLC 同样利用率仍扫 5/10 个 CPU）；Chen Yu 给出把 `llc_weight` 下限放大到 32 的草拟 diff，Vincent 实测在其 radxa O6 上恢复 `nr_idle_scan` 满值并确认修复回归（llc<32 核、平均利用率 <~550 时）。

## 背景与问题

（承接 <a class="article-ref" href="/lkm/2026/11/13/sched-20261113-001-revert-sched-fair-add-sis-util-support-to-select-idle-capaci.html">sched-20261113-001</a>）`61ea17a63719`（"sched/fair: Add SIS_UTIL support to select_idle_capacity()"）把 SIS_UTIL 的扫描预算套用到 `select_idle_capacity()`。`select_idle_sibling()` 的早期检查会先看几个特定候选（target、previous、recently used CPU）；若都没选中，非对称路径会调用 `select_idle_capacity()` 搜索 allowed domain。但启用 SIS_UTIL 后，扫描预算为 0 时会让它在搜索之前就返回 -1，调用方随即返回所选 target，即使 domain 里还有未检查的 idle 且适配任务的 CPU。

扫描预算由聚合的 CFS utilization 推导。任务唤醒时，高聚合 utilization 可以与 idle CPU 并存——这正是问题所在。作者在 72 核 NVIDIA Grace arm64 服务器上复现：单个 LLC 内 1013-1024 的微小 capacity 差异即触发非对称选择，reference 与受影响内核都观测到零扫描 hint；reference 内核忽略 hint 仍搜索 domain，受影响内核则直接返回。延迟敏感的唤醒密集型生产负载的分钟级 p50 延迟平均值：reference 129ms，受影响 223ms。

今天的讨论进一步揭示：SIS_UTIL 预算公式按 `llc_weight` 缩放，小 LLC 系统在中等平均利用率下就完全跳过扫描——大核（big CPU）空闲、小核上的忙任务被留在小核，且 misfit 惩罚高；Pixel 6 等真实设备也中招。

## 技术方案

（承接 <a class="article-ref" href="/lkm/2026/11/13/sched-20261113-001-revert-sched-fair-add-sis-util-support-to-select-idle-capaci.html">sched-20261113-001</a>）原 revert 方案：直接回退 `61ea17a63719`，恢复对 allowed domain 的搜索，同时保留 capacity、uclamp 与 SMT 选择规则及其早退逻辑。副作用是：domain 中无合适 idle CPU 时可能再次需要全量扫描，扫描 CPU 成本可能回升。补丁附带关/开 SIS_UTIL 的对照数据。

今日提出的替代/渐进方案：

- **K Prateek Nayak 提议**：把 `{set,test}_idle_cores()` 扩展到 !SMT 系统，作为「本 LLC 是否存在 idle core」的门控指标（类似 `!get_rd_overloaded()` 作为 newidle balance 的门控）：CPU 变 idle 或 load balancer 看到 idle CPU 时置 true，之后 SIS_UTIL 被 bypass。SMT 系统仍合理（SMT 下只有整个 core 空闲才有 capacity 意义）；非 SMT 的 ASYM_CAPACITY 系统上 SIS_UTIL 截断意义不大，因为 misfit 惩罚更高。
- **Vincent Guittot 数据**：他数月前（链接 `20251202181242.1536213-6-vincent.guittot@linaro.org`）就测过 !SMT 的 idle_cores tracking。当前 SIS_UTIL 对小型系统不公平：每 LLC 12 核时平均每 CPU 利用率超过 839 就跳过循环（此时仍有超过 2 个 CPU 的算力未用，util_est 会令情况更糟）；每 LLC 64 核时，同样的平均每 CPU 利用率仍会尝试 5 个 CPU；更大 LLC（邮件原文写作 12864 cores LLC）时是 10 个 CPU。
- **Chen Yu 草拟 diff**：给 `update_idle_cpu_scan()` 的 `llc_weight` 设下限 32，即 `y *= max(llc_weight, 32); do_div(y, SCHED_CAPACITY_SCALE); y = min_t(u64, y, llc_weight);`，让小 LLC 系统按虚拟 32 核 LLC 放大扫描数，同时仍不超过实际 `llc_weight`；并建议 `has_idle_core` 为真时（SMT 与 !SMT）给 `nr_scan` 一个下限 3（主要针对 `nr_scan == 0` 的情形）。

## 版本演进与当前进展

*current_version: null（讨论线程，无正式版本化补丁；相关 revert 见 <a class="article-ref" href="/lkm/2026/11/13/sched-20261113-001-revert-sched-fair-add-sis-util-support-to-select-idle-capaci.html">sched-20261113-001</a> v1）*。今日 5 封邮件推进了从「是否 revert」到「如何修正 SIS_UTIL 计算」的讨论：

- Christian Loehle 在 Pixel 6（无 CLS）复现相同现象，受影响 CPU 为 CPU7；
- K Prateek Nayak 提出 !SMT 的 idle_cores 门控思路；
- Vincent 给出小 LLC 系统不公平的量化对比并认同 idle_cores 走向；
- Chen Yu 给出 `max(llc_weight, 32)` 草拟补丁；
- Vincent 实测反馈该改动在其 radxa O6 上修复回归。

## Maintainer 意见与讨论焦点

- **Vincent Guittot（sched/fair 维护者）**：指出当前 SIS_UTIL 对小 LLC 系统不公平（12 核 LLC 在平均每 CPU 利用率 >839 就跳过，64 核仍扫 5 个，更大 LLC 扫 10 个）；确认 `max(llc_weight, 32)` 草拟改动在其 radxa O6 上修复回归——「keeping nr_idle_scan full for llc smaller than 32 CPUs while the avg utilization per CPU is below ~550」。
- **Christian Loehle**：Pixel 6 复现（无 CLS，影响 CPU7），认为 James 的补丁恢复了好行为，且「目前看不到不做全量扫描的办法」（`don't see a way to not do the full scan in select_idle_capacity()`）。
- **K Prateek Nayak**：回顾过去 Chenyu 迭代 SIS_UTIL 时的高利用率搜索机会低问题（SMT 下截断 !idle core 有益），认为无 SMT 系统应等价于 `test_idle_core()` 恒真的 SMT 系统，提议扩展 `{set,test}_idle_cores()` 到 !SMT 作门控。
- **Chen Yu**：提出草拟 diff 回应 Vincent 此前的建议，并询问是否可把 `llc_weight` 放大到虚拟 32 核 LLC。
- 无 NAK；焦点从「revert 还是修」转为「如何在保持 SIS_UTIL 成本控制的同时修复小 LLC/非对称平台」。

## 合入评估

*likelihood=medium*。回归在多平台上被复现（Grace、Pixel 6、radxa O6），维护者 Vincent 已确认一种修正方向可修复问题；但当前还是讨论/草拟 diff，未形成正式补丁，且需兼顾 SMT vs !SMT、不同 LLC 规模与扫描成本。*blocking_issues*：① 尚无正式 patch（revert 或修正版）；② `{set,test}_idle_cores()` !SMT 扩展与 `max(llc_weight, 32)` 方案需收敛并证明不引入扫描开销/性能回退；③ 需要更广平台验证。*next_action*：Chen Yu 按草拟 diff 发正式补丁（可结合 idle_cores 门控），Vincent 等维护者评审并决定是否先 revert 保底。

## 效果评估

（承接 <a class="article-ref" href="/lkm/2026/11/13/sched-20261113-001-revert-sched-fair-add-sis-util-support-to-select-idle-capaci.html">sched-20261113-001</a>）分钟级 p50 延迟 129ms→223ms（+72.9%）；关闭 SIS_UTIL 后非自愿上下文切换率 71.6k/s→13.3k/s；每请求内核 CPU 时间 -10.9%（72 核 Grace arm64 实测）。

今日新增：Vincent 在 radxa O6 上实测 `max(llc_weight, 32)` 改动——llc 小于 32 CPU 且平均每 CPU 利用率低于约 550 时保持 `nr_idle_scan` 满值，修复该平台回归。Christian 的 Pixel 6 复现与 James 补丁效果为定性描述，未见具体数字。

## 我可以参与的点

- **testing**：在 Pixel 类智能手机 SoC、非对称 x86 hybrid 与不同 LLC 规模（12/32/64+ 核）平台复测 `max(llc_weight, 32)` 与 revert 两种方案，量化唤醒延迟、调度延迟与扫描 CPU 开销。
- **review**：审阅 Chen Yu 草拟 diff 中 `min_t(u64, y, llc_weight)` 是否会让 32 核以下系统在高利用率时反而过度扫描，以及 `{set,test}_idle_cores()` 扩展到 !SMT 的置位/清除时机。
- **discussion**：在 revert 保底 vs 修正 SIS_UTIL 两条路线间给出工程取舍意见，并补充其他 SoC 的复现数据。

## 参考链接

- 回归线程 root: https://lore.kernel.org/all/CY5P221MB09262B7D6A68954CC1B3199FBD442@CY5P221MB0926.NAMP221.PROD.OUTLOOK.COM/
- Christian Loehle 复现: https://lore.kernel.org/all/cea5c1cb-5bad-49ea-88c7-bbf1cf6e02fb@arm.com/
- K Prateek Nayak 提议: https://lore.kernel.org/all/ce38fb8b-94d7-48ba-93bb-3b72cfcb3e61@amd.com/
- Vincent 小 LLC 数据: https://lore.kernel.org/all/CAKfTPtCudy4NV8sU+JWE=dcJpbKd+LVNZPZztU_0nD1a04Ca9g@mail.gmail.com/
- Vincent 实测确认: https://lore.kernel.org/all/CAKfTPtCukFOD6nKD6oDYvjEiXXUY5fHui4w6fgnhNw+jpE=0RA@mail.gmail.com/
- 旧文 <a class="article-ref" href="/lkm/2026/11/13/sched-20261113-001-revert-sched-fair-add-sis-util-support-to-select-idle-capaci.html">sched-20261113-001</a> 的 revert 线程: https://lore.kernel.org/all/20261113153157.2495664-1-usama.arif@linux.dev/
