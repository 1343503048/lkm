---
id: sched-20261205-013
date: '2026-12-05'
subject: 'sched/fair: Cut per-group work from sched domain rebuilds'
subsystem: sched
type: feature
status: under_review
severity: none
thread_root_msgid: <20261120-bug-sched-fair-offline-active-v3-0-325e9eefa56d@linux.dev>
lore_url: https://lore.kernel.org/all/20261120-bug-sched-fair-offline-active-v3-0-325e9eefa56d@linux.dev/
authors:
- Qiliang Yuan
maintainers_involved:
- Peter Zijlstra
current_version: v3
patch_series:
- version: v2
  msgid: <20261118-bug-sched-fair-offline-active-v2-0-b6ede596c6a6@linux.dev>
  date: '2026-11-18'
  summary: 给 rq_online/offline 回调加 hotplug 布尔参，状态未变时跳过 fair 全量 walk
  review_outcome: Li kunyu 质疑 hotplug 参数看似未用
- version: v3
  msgid: <20261120-bug-sched-fair-offline-active-v3-0-325e9eefa56d@linux.dev>
  date: '2026-11-21'
  summary: 改专用 rq_attach_root()/rq_detach_root() 回调（rt/dl），保持 active CPU 在线，删死代码
  review_outcome: Li kunyu 逐补丁正面评审；12-05 Qiliang ping Peter/Prateek，仍适用 tip/sched/core
    74ce3843347b，无回复
upstream_commit: null
fixes_commit: null
merged_branch: null
merge_assessment:
  likelihood: medium
  blocking_issues:
  - 维护者 Peter/Dietmar 尚未对 v3 给出评审/Reviewed-by
  - 依赖 tip/sched/core 上未进主线的 c6ff5c553093
  - 缺第三方在大规模 cgroup + hotplug 场景的复现数据
  next_action: 等待 Peter/Prateek 回复 ping 并评审 v3；作者争取正式 Reviewed-by 与合入基线确认
contribution_opportunities:
- kind: testing
  description: 在 >1000 cgroup + 频繁 hot-add vCPU 的 VM 复测 v3 重建耗时与回归
- kind: review
  description: 核对 rt/dl 回调与 rq_online/offline 调用顺序一致性及 tip 基线差异影响
- kind: discussion
  description: 推动维护者回复/Reviewed-by 并明确合入基线与 patch 3 边界
generated_at: '2026-12-05T23:59:00+08:00'
source_email_count: 1
related_articles:
- sched-20261112-003
- sched-20261119-004
- sched-20261121-010
- sched-20261123-015
tags:
- cfs
- topology
- perf
title: 'sched/fair: Cut per-group work from sched domain rebuilds'
layout: article
---

## TL;DR

本文为增量更新，完整脉络见下。

- <a class="article-ref" href="/lkm/2026/11/12/sched-20261112-003-sched-fair-cut-per-group-work-from-sched-domain-rebuilds.html">sched-20261112-003</a>：Qiliang Yuan 的 v1 针对「sched domain 重建时 `rq_offline_fair()`/`rq_online_fair()` 对每个 CPU 遍历全部 task group」的 O(nr_cpus × nr_task_groups) 开销做优化；Dietmar Eggemann 在 f60a631ab9ed 评审时就点出 offline 侧问题；痛点场景是 AI agent harness 主机上千个 cpu cgroup、VM 运行中 hot-add vCPU。
- <a class="article-ref" href="/lkm/2026/11/19/sched-20261119-004-sched-fair-cut-per-group-work-from-sched-domain-rebuilds.html">sched-20261119-004</a>（v2）：给 `rq_online()/rq_offline()` 回调加 `hotplug` 布尔参告知 CPU 是否真改变状态，据此跳过 fair 侧全量 walk；Li kunyu 质疑该参数在 fair 实现里看似未被使用。
- <a class="article-ref" href="/lkm/2026/11/21/sched-20261121-010-sched-fair-cut-per-group-work-from-sched-domain-rebuilds.html">sched-20261121-010</a>：**v3 换方案**——不再加 `hotplug` 参数，而是给 root domain 迁移专门的 `sched_class` 回调 `rq_attach_root()/rq_detach_root()`（仅 rt/dl 实现，patch 1），让保持 active 的 CPU 在线、只迁移 root domain 状态（patch 2），并删掉由此死掉的 fair 侧 active-CPU 检查（patch 3）。实测 partition root -93%、cpu offline -68%、cpu online -64%，且 `rq_attach_root()` 单次耗时（关中断）中位/上限均大幅下降。
- <a class="article-ref" href="/lkm/2026/11/23/sched-20261123-015-sched-fair-cut-per-group-work-from-sched-domain-rebuilds.html">sched-20261123-015</a>：**Li kunyu 对 v3 三补丁给出正面 review 意见**——patch 1 的抽象干净分离 RT/DL 的 root domain 处理且完全不影响 CFS，结构良好；patch 2 认为检查 `rq->cpu` 是否 active 能有效防止 active CPU 下线再上线（root domain 更新后）等问题，并调用 RT/DL 的抽象函数保持整体逻辑正确，同时追问 `base-commit: b251360cb2e6c7b74d962831f5797a4520511b36` 是否指向开发分支（如 tip/sched/core），因为 `rq_attach_root()` 代码与主线略不同；patch 3 认为按 patch 2 该检查不再需要。Qiliang Yuan 答复确认 base-commit 是 tip/sched/core，差异来自 commit `c6ff5c553093 ("sched/core: Annotate rq->rd with __rcu and update lockless readers")`（尚未进主线），并确认 patch 3 的推理正确、向 reviewer 致谢。无代码改动、无新版本。
- <a class="article-ref" href="/lkm/2026/12/05/sched-20261205-013-sched-fair-cut-per-group-work-from-sched-domain-rebuilds.html">sched-20261205-013</a>（今天）：Qiliang Yuan 向 Peter Zijlstra、Prateek 发出 gentle ping：系列仍可应用到 tip/sched/core（`74ce3843347b`），并说明 Li kunyu 已逐一看过三个补丁，询问是否还有需要修改之处。无新版本、无新数据、无维护者回复。

## 背景与问题

（承接 <a class="article-ref" href="/lkm/2026/11/12/sched-20261112-003-sched-fair-cut-per-group-work-from-sched-domain-rebuilds.html">sched-20261112-003</a> / <a class="article-ref" href="/lkm/2026/11/19/sched-20261119-004-sched-fair-cut-per-group-work-from-sched-domain-rebuilds.html">sched-20261119-004</a> / <a class="article-ref" href="/lkm/2026/11/21/sched-20261121-010-sched-fair-cut-per-group-work-from-sched-domain-rebuilds.html">sched-20261121-010</a> / <a class="article-ref" href="/lkm/2026/11/23/sched-20261123-015-sched-fair-cut-per-group-work-from-sched-domain-rebuilds.html">sched-20261123-015</a>）sched domain 重建（CPU hotplug 或 cpuset 分区变更）通过 `rq_attach_root()` 把每个 active CPU 移到新 root domain，每颗 CPU 都要在持有 rq lock、关中断下跑 `rq_offline_fair()` + `rq_online_fair()` 遍历所有 task group，开销 O(nr_cpus × nr_task_groups)。承载上千 cpu cgroup、运行中 hot-add vCPU 的 AI 主机上，重建路径放大为可观测卡顿。v2 的 `hotplug` 参数方案被评「声明了却看似没用」，v3 改为更贴合语义的专用回调：root domain 状态迁移只与 rt/dl 有关，fair 的 task group 状态不依赖 root domain。今日仅为 ping，背景不变。

## 技术方案

v3（3 补丁，今日无改动）：

- **patch 1**：给 `struct sched_class` 新增 `rq_attach_root()/rq_detach_root()` 回调，用于 root domain 状态迁移；把 rt（overload mask、cpupri、cpudl、RT runtime）与 dl 转换到这两个回调，`set_rq_online()/set_rq_offline()` 逐类同时调用两套回调，保持调用点与顺序不变。fair 完全不管这些（其 task group 状态不依赖 root domain）。
- **patch 2**：重建时让保持 active 的 CPU 一直 online，只用 `rq_attach_root()/rq_detach_root()` 迁移其 root domain 状态；真正上线由 `sched_cpu_activate()`、下线由 `sched_cpu_deactivate()` 完成。
- **patch 3**：删掉 `unthrottle_offline_cfs_rqs()` 里的 active-CPU 提前返回检查——重建不再把 active CPU 拉下线，该检查恒为假（承 commit af98d8a36a96）。

补充依赖说明（Qiliang 11-23）：v3 的 `base-commit` 是 tip/sched/core，`rq_attach_root()` 与主线略有差异因为 tip/sched/core 上有 `c6ff5c553093 ("sched/core: Annotate rq->rd with __rcu and update lockless readers")`，通过 `rcu_dereference_root_domain()` 读 `rq->rd`，尚未进主线。今日 ping 补充：系列仍能干净应用到 tip/sched/core `74ce3843347b`。

## 版本演进与当前进展

*current_version: v3（2026-11-21，`<20261120-bug-sched-fair-offline-active-v3-0-325e9eefa56d@linux.dev>`，3 补丁）*。

- **v1**（2026-11-11，`<20261111-bug-sched-fair-offline-active-v1-0-4f54523c5a70@linux.dev>`，2 补丁）：削 rebuild 的逐组遍历；Peter 质疑为慢路径加成员变量并建议 boolean 参数方案（<a class="article-ref" href="/lkm/2026/11/12/sched-20261112-003-sched-fair-cut-per-group-work-from-sched-domain-rebuilds.html">sched-20261112-003</a>）。
- **v2**（2026-11-18，`<20261118-bug-sched-fair-offline-active-v2-0-b6ede596c6a6@linux.dev>`，3 补丁）：按 Peter 方向改 `hotplug` 布尔参数；Li kunyu 质疑参数看似未用（<a class="article-ref" href="/lkm/2026/11/19/sched-20261119-004-sched-fair-cut-per-group-work-from-sched-domain-rebuilds.html">sched-20261119-004</a>）。
- **v3**（2026-11-21）：改为专用 `rq_attach_root()/rq_detach_root()` 回调（仅 rt/dl），保持 active CPU 在线，删死代码（<a class="article-ref" href="/lkm/2026/11/21/sched-20261121-010-sched-fair-cut-per-group-work-from-sched-domain-rebuilds.html">sched-20261121-010</a>）。
- 2026-11-23：Li kunyu 逐补丁正面评审，作者回复确认 base 分支与 patch 3 推理（<a class="article-ref" href="/lkm/2026/11/23/sched-20261123-015-sched-fair-cut-per-group-work-from-sched-domain-rebuilds.html">sched-20261123-015</a>）。
- **2026-12-05（今天）**：Qiliang 再次 gentle ping Peter Zijlstra 与 Prateek，说明系列仍适用 tip/sched/core `74ce3843347b`、Li kunyu 已看过全部三个补丁，询问是否需改动；无维护者回复、无新版本。

## Maintainer 意见与讨论焦点

- **Peter Zijlstra（sched 维护者）**：早期（v1）质疑 CPU hotplug 是慢路径、为「从不发生」的事加成员变量是否值得，建议改传 boolean 参数实现（该方向已在 v2 尝试、v3 调整为专用回调）；v2 之后未见其对 v3 表态，今日被 ping 未回复。
- **Li kunyu（reviewer）**：11-23 给出三补丁正面评审——patch 1 抽象干净分离 RT/DL 的 root domain 处理且不影响 CFS、结构良好；patch 2 的 active 检查能防止 active CPU 下线再上线问题并调用 RT/DL 抽象保持逻辑正确；追问 base-commit 是否 tip/sched/core（已由作者澄清为 `c6ff5c553093` 差异）；patch 3 认同可删。尚未给出正式 `Reviewed-by`（缓存中未见）。
- **Prateek（被 ping）**：本日未回复；此前提及（v1 文章记录）K Prateek Nayak 是 patch 1 的 Suggested-by。
- **Dietmar Eggemann**：在 f60a631ab9ed 评审时点出 offline 侧问题，本系列承接其建议。
- 无 NAK；未决焦点仍是获取维护者（Peter/Dietmar）正式评审、明确基于 tip/sched/core 的合入基线，以及 rt/dl 专用回调与 hotplug 常规路径的交互确认。

## 合入评估

*likelihood=medium*。v3 结构贴合语义、量化收益扎实，且已获 Li kunyu 三补丁正面评审与"看过全部补丁"的确认；但维护者 Peter 自 v1 后未表态、v3 仍缺正式 `Reviewed-by`，且依赖 tip/sched/core 上尚未进主线的 `c6ff5c553093`。*blocking_issues*：① 维护者（Peter/Dietmar）尚未对 v3 给出评审/Reviewed-by；② 依赖 tip/sched/core 上的 `c6ff5c553093`（非主线），需明确合入基线/路径；③ 缺第三方在真实大规模 cgroup + hotplug 场景的复现数据。*next_action*：等待 Peter/Prateek 回复 ping 并评审 v3；作者争取正式 Reviewed-by 与合入基线确认；若需 rebase 到主线需先解决 `rcu_dereference_root_domain()` 依赖。

## 效果评估

作者自测（4000 cpu cgroup / 32 CPU VM / rt_group_sched=0，20 次分区切换 + 16 次 hotplug 中位数，同轮对比；今日无新增数据）：

- partition root：15.97 → 1.19 ms（-93%）
- cpu offline：49.66 → 15.74 ms（-68%）
- cpu online：37.39 → 13.33 ms（-64%）
- `rq_attach_root()` 单次（关中断）：baseline 中位 229 us、p90 265us、max 1335us，v3 有大幅下降（原文未列完整新值）。

为作者自测，未见第三方独立复现；无新版本数据。

## 我可以参与的点

- **testing**：在大规模 cgroup（>1000）+ 频繁 hot-add vCPU 的 VM 上复测 v3（含应用到 tip/sched/core `74ce3843347b` 的版本）重建耗时与功能回归，补充第三方数据。
- **review**：核对 rt/dl 改用 `rq_attach_root()/rq_detach_root()` 后与原有 `rq_online/offline` 的调用顺序、状态一致性在 cpuset 分区重建 + hotplug 交织下是否安全；确认基于 tip/sched/core 的 `rcu_dereference_root_domain()` 差异对补丁无影响。
- **discussion**：在列表推动维护者回复并给出 Reviewed-by，同时明确 patch 3 死代码删除在无活跃 root domain 场景的边界与合入基线（主线 vs tip/sched/core）。

## 参考链接

- lore thread（v3 cover）: https://lore.kernel.org/all/20261120-bug-sched-fair-offline-active-v3-0-325e9eefa56d@linux.dev/
- Li kunyu 评审 patch 1: https://lore.kernel.org/all/a8196fdd-9b96-2479-9b5d-9bdc8be3cf7f@open-hieco.net/
- Li kunyu 评审 patch 2: https://lore.kernel.org/all/a0be247c-24be-5b13-ce39-48ed45d2eb64@open-hieco.net/
- Qiliang 回复 patch 2（base-commit）: https://lore.kernel.org/all/20261123074356.496146-1-qiliang.yuan@linux.dev/
- Li kunyu 评审 patch 3: https://lore.kernel.org/all/1add44bb-c9a4-2bf2-6de0-a748648e99bc@open-hieco.net/
- Qiliang 回复 patch 3: https://lore.kernel.org/all/20261123074827.671080-1-qiliang.yuan@linux.dev/
- Qiliang 今日 gentle ping: https://lore.kernel.org/all/20261205153105.3125276-1-qiliang.yuan@linux.dev/
- tip-bot commit: 未获取到
- stable backport: 未获取到
