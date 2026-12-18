---
id: sched-20261125-014
date: '2026-11-25'
subject: 'sched/cache: Enable LLC aggregation above the first NUMA level'
subsystem: sched
type: feature
status: under_review
severity: none
thread_root_msgid: <20261112065445.592968-1-wujianyong@hygon.cn>
lore_url: https://lore.kernel.org/all/20261112065445.592968-1-wujianyong@hygon.cn/
authors:
- Jianyong Wu
maintainers_involved: []
current_version: v2
patch_series:
- version: v1
  msgid: <20261104141313.185433-1-wujianyong@hygon.cn>
  date: '2026-11-04'
  summary: 让 group_llc_balance 在第一层 NUMA 之上可达
  review_outcome: Tim Chen 给重构、Chen Yu 要求 benchmark 与定位改写
- version: v2
  msgid: <20261112065445.592968-1-wujianyong@hygon.cn>
  date: '2026-11-12'
  summary: 采纳 busiest_llc_balance 重构、补 benchmark、标题改 Enable 并 drop Fixes
  review_outcome: Chen Yu 追加 src_cpu 选取问题；11-25 双方同意拆成独立修复
upstream_commit: null
fixes_commit: null
merged_branch: null
merge_assessment:
  likelihood: medium
  blocking_issues:
  - 等待调度维护者对 v2 的正式评审
  - llc_balance src_cpu 一致性问题待 Chen Yu 独立补丁提交与联合测试
  next_action: Chen Yu 发独立修复并联合测试；调度维护者评审 v2
contribution_opportunities:
- kind: testing
  description: 在 Intel SNC/AMD NPS/多 sub-NUMA 平台复测 v2 与独立修复叠加效果
- kind: review
  description: 核对 src_cpu 选择一致性与 busiest_llc_balance 门控
generated_at: '2026-11-26T00:21:00+08:00'
source_email_count: 2
related_articles:
- sched-20261105-008
- sched-20261112-006
- sched-20261119-008
tags:
- load_balance
- numa_balancing
- topology
title: 'sched/cache: Enable LLC aggregation above the first NUMA level'
layout: article
---

## TL;DR

本文为增量更新，完整脉络见下。

- <a class="article-ref" href="/lkm/2026/11/05/sched-20261105-008-sched-cache-fix-group-llc-balance-being-unreachable-above-th.html">sched-20261105-008</a>：Jianyong Wu（Hygon）的 v1 修复 cache-aware 调度里 `group_llc_balance` 在第一层 NUMA 之上不可达的缺陷；Tim Chen 给 busiest_llc_balance 重构、Chen Yu 质疑「fix vs 增强」定位并要求补 benchmark。
- <a class="article-ref" href="/lkm/2026/11/12/sched-20261112-006-sched-cache-enable-llc-aggregation-above-the-first-numa-leve.html">sched-20261112-006</a>：**v2 发出**——采纳 Tim Chen 重构、补 NUMA balancing 开/关的 schbench/hackbench 数据、标题从「Fix」改「Enable」并 drop `Fixes:`。schbench p99 唤醒延迟 3/4 线程单 LLC 聚合率 53-80% → 97-100%，延迟改善 15.5%-26.7%。
- <a class="article-ref" href="/lkm/2026/11/19/sched-20261119-008-sched-cache-enable-llc-aggregation-above-the-first-numa-leve.html">sched-20261119-008</a>：**Chen Yu 对 v2 追加一个技术疑问**——LLC 聚合开放到 NUMA level 2 之后，`llc_balance()` 里用 `cpumask_first(sched_group_span(dst_group))` 取的是「busiest NUMA node 的第一个 CPU」，在 sub-NUMA（如 N2.1/N2.2）场景下可能取错 src_cpu，建议改用「busiest NUMA node 里最忙的 CPU」。
- <a class="article-ref" href="/lkm/2026/11/25/sched-20261125-014-sched-cache-enable-llc-aggregation-above-the-first-numa-leve.html">sched-20261125-014</a>（今天）：**问题定性达成初步一致**——Jianyong Wu 确认 Chen Yu 描述的 `llc_balance()` 用组内第一个 LLC 判断、而 `sched_balance_find_src_rq()` 又按任务最偏好 dst LLC 选 rq，可能出现「用 LLC A 判定 group 可聚合、却从 LLC B 选任务迁移」的不一致；他认同 Chen Yu 的做法（先选最偏好 dst LLC 的 rq 再做 `llc_balance()` 检查）并称该问题早于本补丁就存在、应作为独立修复。Chen Yu 回应会在后续与其它 cache-aware 修复一起单独发补丁，并在该修复 + Jianyong 补丁之上做测试。

## 背景与问题

（承接 <a class="article-ref" href="/lkm/2026/11/05/sched-20261105-008-sched-cache-fix-group-llc-balance-being-unreachable-above-th.html">sched-20261105-008</a> → <a class="article-ref" href="/lkm/2026/11/12/sched-20261112-006-sched-cache-enable-llc-aggregation-above-the-first-numa-leve.html">sched-20261112-006</a> → <a class="article-ref" href="/lkm/2026/11/19/sched-20261119-008-sched-cache-enable-llc-aggregation-above-the-first-numa-leve.html">sched-20261119-008</a>）cache-aware 调度此前只允许在第一层 NUMA 内的 LLC 之间聚合任务；v2 把聚合开放到第一层 NUMA 之上。由此带来一个选择偏差：在「每 socket 多 NUMA node、每 node 又有 sub-NUMA」的多层拓扑上，聚合允许跨 node 后，`llc_balance()` 评估 dst LLC 与 src group 首个 CPU 所在 LLC 的利用率时，`cpumask_first(sched_group_span(N2))` 恒定返回 N2.1 的第一个 CPU，而真正的 busiest 可能在 N2.2。

今天 Jianyong 补充分析：该不一致本质是「判定与选源不一致」——当含多个 LLC 的 sched group 传入 `llc_balance()` 时，函数只用组内第一个 LLC 做检查与打 `group_llc_balance` 标记，而 `sched_balance_find_src_rq()` 随后挑选的是任务最偏好 dst LLC 的那个 rq；两者可能不是同一个 LLC。该问题在非 SNC/NPS1 系统就存在，而当前补丁会让 SNC 系统也受影响。

## 技术方案

（承接各版）v2 关键变化（采纳 Tim Chen / Peter 早期意见）：「只对 `sibling_imbalance()` 情形要求 `sds.prefer_sibling`（这是它最初引入的目的）」，把条件拆成两个显式测试，`llc_balance` 那条 gate 在 `sched_cache_enabled()` 之后（helper `busiest_llc_balance()`），使非 cache-aware 场景不读 group type，`CONFIG_SCHED_CACHE` 关闭时该检查在编译期消失。

今日未改主补丁代码；Chen Yu（承接 <a class="article-ref" href="/lkm/2026/11/19/sched-20261119-008-sched-cache-enable-llc-aggregation-above-the-first-numa-leve.html">sched-20261119-008</a> 的建议）提出把 `llc_balance()` 里「取 src group 第一个 CPU」改为「取 busiest NUMA node 里最忙的 CPU」（此前附 `record_sg_llc_stats()` 附近 diff 示意），Jianyong 认可该方向与 `sched_balance_find_src_rq()` 的选源逻辑一致，并明确它独立于本补丁。

## 版本演进与当前进展

*current_version: v2（2026-11-12，`<20261112065445.592968-1-wujianyong@hygon.cn>`）*。

- v1（2026-11-04）：让 `group_llc_balance` 在第一层 NUMA 之上可达。
- v2（2026-11-12）：采纳 Tim Chen 重构、补 benchmark、改 Enable 并 drop Fixes。
- 2026-11-19：Chen Yu 质疑 `llc_balance()` 的 src_cpu 选取（用组内首个 CPU）。
- 今天（2026-11-25）：Jianyong 承认该不一致、愿意保持现有修复范围不扩大；Chen Yu 明确后续单独发 cache-aware 修复补丁并做联合测试，本补丁本身无新版本。

## Maintainer 意见与讨论焦点

- **Chen Yu（Intel，cache-aware 领域活跃评审）**：先前要求 benchmark 与定位改写均已落实；昨天/前天提出 `llc_balance()` src_cpu 选取问题；今天确认该问题在非 SNC/NPS1 已存在、本补丁使 SNC 也受影响，将把它作为独立修复与其他 cache-aware 修复一起后发并在其上测试本补丁。
- **Jianyong Wu（作者）**：同意 Chen Yu 描述的「用于判断的 LLC 与最终选源 rq 所在 LLC 不一致」问题存在，认为 Chen Yu 的方案（先选最偏好 dst LLC 的 rq 再做 `llc_balance()` 检查）与后续 `sched_balance_find_src_rq()` 一致，但强调该修复独立于 v2。
- 调度维护者（Peter/Ingo）当日未直接表态；无 NAK。

## 合入评估

*likelihood=medium*。v2 已闭环上一轮评审（重构 + benchmark + 定位），今日争议被拆分为「本补丁」与「独立 cache-aware 修复」两件事，作者与 Chen Yu 达成一致；但本补丁仍需等待调度维护者对 v2 的正式评审，且用户实际合入可能依赖 Chen Yu 后续独立修复的进展。*blocking_issues*：待调度维护者评审 v2；Chen Yu 的 src_cpu 一致性修复尚未提交。*next_action*：Chen Yu 尽快发独立修复补丁并完成联合测试；调度维护者评审 v2。

## 效果评估

（承接 <a class="article-ref" href="/lkm/2026/11/12/sched-20261112-006-sched-cache-enable-llc-aggregation-above-the-first-numa-leve.html">sched-20261112-006</a>）Hygon 2 socket / 每 socket 4 NUMA node / 每 node 4 LLC / 每 LLC 4 core / SMT-2 机器（baseline `fb7bd3a2aad7`，aggr_tolerance 调为 2、C2 关闭以凸显差异，schbench `-m 1 -t 3/4 -r 30 -i 100` 各 30 跑）。p99 唤醒延迟（相对 baseline）：NUMA balancing 开时 3 线程 -21.9%、4 线程 -25.8%；关时 -15.5%、-26.7%。所有线程同处一个 LLC 的聚合率：开时 80%→97%（3t）/60%→97%（4t）、关时 80%→100%（3t）/53%→100%（4t）。hackbench 与其余 schbench 配置（默认 aggr_tolerance=1、C2 开）无显著回归（个别配置 ±3% 以内噪声）。今日无新增数据。

## 我可以参与的点

- **testing**：在 Intel SNC / AMD NPS / 多 sub-NUMA 平台复测 v2，并在 Chen Yu 的独立修复完成后验证两者叠加下的跨 node 聚合与无回归。
- **review**：核对 Chen Yu 的 src_cpu 选取 diff 与 `sched_balance_find_src_rq()` 选源的一致性，以及 `busiest_llc_balance()` 门控在非 cache-aware 配置下是否严格不读 group type。

## 参考链接

- v2 线程: https://lore.kernel.org/all/20261112065445.592968-1-wujianyong@hygon.cn/
- Jianyong 今日回复: https://lore.kernel.org/all/497d83de86d54fc3a390862f23cd6a57@hygon.cn/
- Chen Yu 今日回复: https://lore.kernel.org/all/awbQoyE80w8AFxut@chenyu-dev/
- 旧文 Chen Yu 评审: https://lore.kernel.org/all/av7XHYkg+XLO+Xm4@chenyu-dev/
- v1 线程: https://lore.kernel.org/all/20261104141313.185433-1-wujianyong@hygon.cn/
