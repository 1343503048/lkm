---
id: sched-20261126-006
date: '2026-11-26'
subject: 'sched/fair: SIS_UTIL limit in select_idle_capacity() leaves busy tasks on
  little CPUs while big CPUs are idle'
subsystem: sched
type: regression
status: under_review
severity: high
thread_root_msgid: <CY5P221MB09262B7D6A68954CC1B3199FBD442@CY5P221MB0926.NAMP221.PROD.OUTLOOK.COM>
lore_url: https://lore.kernel.org/all/CY5P221MB09265EFF7DA86632B51FFE74BD432@CY5P221MB0926.NAMP221.PROD.OUTLOOK.COM/
authors:
- James Buck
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
  - Chen Yu 的 diff 尚未正式提交为补丁，也未有 revert 的最终决定
  - SMT 系统下 max(llc_weight, 32) 是否引入扫描开销回退未评估
  - 是否补 has_idle_core 时 nr_scan 下限 3 未定
  next_action: 维护者决定 revert 或采纳预算修正；作者把 Chen Yu diff 正式提交并附各平台 Tested-by
contribution_opportunities:
- kind: testing
  description: 在 SMT 与小 LLC big.LITTLE 系统上复测 max(llc_weight,32) 方案并回帖
- kind: new_patch
  description: 把 Chen Yu 的草拟 diff 整理为正式补丁（含 Fixes/Cc stable 与可选下限 3）
- kind: review
  description: 评估 has_idle_core 下限 3 与 {set,test}_idle_cores() 扩展方案的取舍
- kind: testing
  description: 验证不同 CPU 编号排布（little 在前/后）下的效果
generated_at: '2026-11-26T23:55:00+08:00'
source_email_count: 1
related_articles:
- sched-20261113-001
- sched-20261124-018
- sched-20261125-008
tags:
- cfs
- load_balance
- regression
- arm64
title: 'sched/fair: SIS_UTIL limit in select_idle_capacity() leaves busy tasks on
  little CPUs while big CPUs are idle'
layout: article
---

## TL;DR

本文为增量更新，完整脉络见下。

- <a class="article-ref" href="/lkm/2026/11/13/sched-20261113-001-revert-sched-fair-add-sis-util-support-to-select-idle-capaci.html">sched-20261113-001</a>：Usama Arif 提交 revert 补丁，回退 `61ea17a63719`（给 `select_idle_capacity()` 套用 SIS_UTIL 扫描预算）：该提交在非对称路径下因零扫描预算而跳过 allowed domain 的全量搜索，导致唤醒型延迟敏感负载的分钟级 p50 延迟从 129ms 恶化到 223ms。补丁带完整 benchmark 数据与 `Fixes:` 标签并 Cc stable，当日无维护者表态。
- <a class="article-ref" href="/lkm/2026/11/24/sched-20261124-018-regression-sched-fair-sis-util-limit-in-select-idle-capacity.html">sched-20261124-018</a>：**第二份回归报告出现，维护者倾向 revert**——James Buck 在 Orange Pi 6（CIX CD8180，12 核 big.LITTLE arm64）报告同一 commit 使 CPU-bound 多线程负载慢 12-19%（llama.cpp 8 线程 pp512/tg128 从 123.5/36.5 降到 109.0/29.5）；Andrea Righi 表示「reverting the commit seems the safest thing to do for now」；Vincent Guittot 在 radxa O6 上复现同现象。
- <a class="article-ref" href="/lkm/2026/11/25/sched-20261125-008-sched-fair-sis-util-limit-in-select-idle-capacity-leaves-bus.html">sched-20261125-008</a>：讨论转向「最小扫描预算」方案——Christian Loehle 在 Pixel 6 复现同样问题；K Prateek Nayak 提议把 `{set,test}_idle_cores()` 扩展到 !SMT 作为门控；Vincent 指出 SIS_UTIL 对 LLC 核数少的系统不公平（12 核 LLC 平均利用率 839 就跳过扫描，64 核 LLC 同利用率仍扫 5 个 CPU）；Chen Yu 给出把 `llc_weight` 下限放大到 32 的草拟 diff（`y *= max(llc_weight, 32); do_div(y, SCHED_CAPACITY_SCALE); y = min_t(u64, y, llc_weight);`），Vincent 实测在其 radxa O6 上恢复 `nr_idle_scan` 满值并确认修复回归（llc<32 核、平均利用率 <~550 时）。
- sched-20261126（今天）：**James Buck 对 Chen Yu 的草拟补丁给出 `Tested-by` 与完整数据**——在 CIX P1（8×Cortex-A720 1024/984/905/866 + 4×Cortex-A520 279，单 LLC 12 CPU）、v7.3.5 去掉本地 `NO_SIS_UTIL` workaround 后：v6.18 123.5/36.5、v7.3.5 109.0/29.5、v7.3.5 + 该补丁 122.0/35.5（+ patch、NO_SIS_UTIL 121.2/35.8），开启与关闭 SIS_UTIL 结果与 v6.18 在约 1% 噪声内一致；采样线程放置显示忙线程落在 A720 上、至多一个在 A520。Vincent 昨日 radxa O6 的验证也同列于该邮件引用中。

## 背景与问题

（承接 <a class="article-ref" href="/lkm/2026/11/13/sched-20261113-001-revert-sched-fair-add-sis-util-support-to-select-idle-capaci.html">sched-20261113-001</a> → <a class="article-ref" href="/lkm/2026/11/24/sched-20261124-018-regression-sched-fair-sis-util-limit-in-select-idle-capacity.html">sched-20261124-018</a> → <a class="article-ref" href="/lkm/2026/11/25/sched-20261125-008-sched-fair-sis-util-limit-in-select-idle-capacity-leaves-bus.html">sched-20261125-008</a>）`61ea17a63719`（"sched/fair: Add SIS_UTIL support to select_idle_capacity()"）把 SIS_UTIL 的扫描预算套用到 `select_idle_capacity()`。`select_idle_sibling()` 的早期检查先看 target、previous、recently used CPU；若都没选中，非对称路径调用 `select_idle_capacity()` 搜索 allowed domain。启用 SIS_UTIL 后，扫描预算为 0 时它在搜索之前就返回 -1，调用方随即返回所选 target，即使 domain 里还有未检查的 idle 且适配任务的 CPU；扫描预算由聚合 CFS utilization 推导，而任务唤醒时高聚合 utilization 可与 idle CPU 并存（Usama 在 72 核 Grace 上实测 p50 129ms→223ms）。

James 在 11-24 补充了「预算非零但仍太短」的第二种失效模式：任务 util 约 850-1018 超过所有 capacity 的 fitting 上限时，`select_idle_capacity()` 只能返回扫描到的最佳 idle CPU，而按 LLC 权重算出的 `nr_idle_scan`（其 Orange Pi 6 上约 6）让扫描在到达 idle big CPU 前就停止；Vincent 随后指出预算公式对 LLC 核数少的系统本身就不公平，并复现了该现象。

今天验证的修复方向（Chen Yu，11-25 提出）是把 `llc_weight` 下限虚拟放大到 32：

```c
/* equation [2] */
y *= max(llc_weight, 32);
do_div(y, SCHED_CAPACITY_SCALE);
y = min_t(u64, y, llc_weight);
```

即小 LLC 系统按 32 核虚拟 LLC 多扫，同时不超过实际 `llc_weight`；Chen Yu 还建议在 `has_idle_core` 为真时给 `nr_scan` 一个下限 3（主要针对 `nr_scan == 0` 的情形）。

## 技术方案

（承接 <a class="article-ref" href="/lkm/2026/11/13/sched-20261113-001-revert-sched-fair-add-sis-util-support-to-select-idle-capaci.html">sched-20261113-001</a> / 20261124-018 / 20261125-008）三种候选方案及今日落点：

- **A. Usama 的 revert**：直接回退 `61ea17a63719`，恢复对 allowed domain 的搜索（保留 capacity、uclamp、SMT 规则及早退），副作用是可能重新引入全量扫描的 CPU 成本。Andrea Righi 曾认为先 revert 最稳妥。
- **B. Prateek 的门控**：把 `{set,test}_idle_cores()` 推广到 !SMT 作为「本 LLC 有 idle core」的 bypass 门控；Vincent 表示数月前（`20251202181242.1536213-6-vincent.guittot@linaro.org`）测过该方向。
- **C. Chen Yu 的最小扫描保证（今日获得两份 Tested-by）**：`y *= max(llc_weight, 32); y = min_t(u64, y, llc_weight);`（小 LLC 在中等利用率下仍保持足够扫描数），可选再加 `has_idle_core` 时 `nr_scan` 下限 3。该 diff 目前是邮件中的草拟补丁，尚未见正式提交版本，也未见 Andrea/维护者表态采纳哪种。
- 今日无新代码变化；James 的邮件仅包含复测方法、数据与 `Tested-by: James Buck <jbuck2005.linux@outlook.com>`（测试条件：v7.3.5 加该补丁，并移除其本地「在 `select_idle_capacity()` 中去掉 SIS_UTIL 限制」的 workaround）。

## 版本演进与当前进展

*current_version: null（本线程为回归报告 + 候选修复讨论，尚无正式版本化补丁）*。

- 11-13：Usama 发 revert 补丁（`Fixes:` + Cc stable）。
- 11-24：James Buck 报告第二个回归场景；Andrea 倾向 revert；Vincent 复现。
- 11-25：Christian 复现；Prateek 提门控方案；Vincent 指出 LLC 规模不公平；Chen Yu 给出 `max(llc_weight, 32)` 草拟 diff；Vincent 在 radxa O6 上实测有效。
- 11-26（今天）：James 在 CIX P1 上复测 Chen Yu 的 diff 并给出 `Tested-by` 与 llama.cpp 数据；该 diff 仍未成为正式 patch 提交。

## Maintainer 意见与讨论焦点

- **Vincent Guittot（sched/fair 维护者）**：认为当前 SIS_UTIL 对小型系统不公平（12 核 LLC 平均利用率 839 即跳过，此时仍有超过 2 个 CPU 算力未用，util_est 会令情况更糟；64 核 LLC 同利用率仍扫 5 个 CPU）；在 radxa O6 上验证 Chen Yu 的 `max(llc_weight, 32)` 方案 「fixes the regression by keeping nr_idle_scan full for llc smaller than 32 CPUs while the avg utilization per CPU is below ~550」；此前也坚持 `select_idle_cpu` 与 `select_idle_capacity` 应保持同一套 SIS_UTIL 算法。
- **Andrea Righi（reviewer）**：11-24 表示综合两份报告先 revert 最稳妥，可之后再统一讨论对称/非对称 CPU 选择策略；今天未再表态。
- **K Prateek Nayak**：提醒历史上 SIS_UTIL 在 SMT 上截断搜索有收益，主张用 idle core 的存在性做门控（而非直接无限扫描）；今天未再表态。
- **James Buck（报告者）**：明确 `Tested-by` Chen Yu 的方案，并称测试时移除了本地 workaround；采样显示线程放置恢复（忙线程在 A720 上、至多一个在 A520）。
- 分歧仍在于「revert 还是改预算公式」以及「是否同时保留 SMT 侧重扫描裁剪」——今日无维护者明确拍板选哪种方案。

## 合入评估

*likelihood=medium*。回归已被两位报告者与维护者复现、且有可用的最小修复方案（Chen Yu 的 diff 已获 James 与 Vincent 两平台验证），但该方案尚未以正式 patch 形式发出、也无维护者明确接受（Andrea 倾向 revert、Prateek 担心 SMT 回归），补丁去留未定。

*blocking_issues*：① 尚无正式提交的修复补丁（Chen Yu 的 diff 只是邮件草稿），也没有针对 revert 的最终决定；② SMT 系统下 `max(llc_weight, 32)` 是否引入扫描开销回退未评估；③ 是否给 `has_idle_core` 场景补 `nr_scan` 下限 3 未定。

*next_action*：维护者（Andrea/Vincent/Peter）选择 revert 或采纳 Chen Yu 方案；作者把 Chen Yu 的 diff 正式提交并附上各平台 Tested-by。

## 效果评估

James Buck 在 CIX P1（8×Cortex-A720@1024/984/905/866 + 4×Cortex-A520@279，单 LLC 12 CPU）上，llama.cpp 8 线程 Qwen2.5-1.5B Q4_K_M，`llama-bench` pp512 / tg128（tok/s）：

| 内核/配置 | pp512 / tg128 |
|---|---|
| v6.18 | 123.5 / 36.5 |
| v7.3.5（回归） | 109.0 / 29.5 |
| v7.3.5 + `NO_SIS_UTIL` | 122.1 / 35.9 |
| v7.3.5 + Chen Yu 补丁 | 122.0 / 35.5 |
| v7.3.5 + 补丁 + `NO_SIS_UTIL` | 121.2 / 35.8 |

- 打补丁后 SIS_UTIL 开关的差异与 v6.18 之间均在约 1% 噪声内；采样线程放置恢复为忙线程在 A720 上、至多一个在 A520（与关闭 SIS_UTIL 时一致）。
- Vincent Guittot（11-25，radxa O6）：该补丁让 llc 小于 32 CPU 且平均每 CPU 利用率低于 ~550 时 `nr_idle_scan` 保持满值，修复回归。

## 我可以参与的点

- **testing**：在其他小 LLC 的 big.LITTLE / SMT 系统上复测 `max(llc_weight, 32)` 方案，特别是 SMT 系统上的扫描开销与延迟变化，回帖 `Tested-by`/`Tested-by: ... (SMT)`。
- **new_patch**：把 Chen Yu 的草拟 diff 整理为正式补丁（含 commit message、`Fixes:`、`Cc: stable`、以及可选 `has_idle_core` 下限 3）发到列表。
- **review**：评估 `has_idle_core` 场景下 `nr_scan` 下限 3 的收益/成本，以及它与 Prateek 的 `{set,test}_idle_cores()` 扩展方案的关系。
- **testing**：用 James 提供的拓扑与 trace 方法验证更多编号排布（little 在前/在后）下的效果。

## 参考链接

- James 今日 Tested-by: https://lore.kernel.org/all/CY5P221MB09265EFF7DA86632B51FFE74BD432@CY5P221MB0926.NAMP221.PROD.OUTLOOK.COM/
- 今日邮件引用的 Vincent 回复（radxa O6 验证 + 引用 Chen Yu 草拟 diff）: https://lore.kernel.org/all/CAKfTPtCukFOD6nKD6oDYvjEiXXUY5fHui4w6fgnhNw+jpE=0RA@mail.gmail.com/
- Chen Yu 的草拟 diff 邮件 Message-ID: `<awa3/FFd4hAnvtxK@chenyu-dev>`（11-25，lore 链接未获取到）
- 前几日文章: <a class="article-ref" href="/lkm/2026/11/13/sched-20261113-001-revert-sched-fair-add-sis-util-support-to-select-idle-capaci.html">sched-20261113-001</a>、<a class="article-ref" href="/lkm/2026/11/24/sched-20261124-018-regression-sched-fair-sis-util-limit-in-select-idle-capacity.html">sched-20261124-018</a>、<a class="article-ref" href="/lkm/2026/11/25/sched-20261125-008-sched-fair-sis-util-limit-in-select-idle-capacity-leaves-bus.html">sched-20261125-008</a>
