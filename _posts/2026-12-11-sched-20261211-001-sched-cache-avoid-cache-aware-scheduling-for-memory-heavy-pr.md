---
id: sched-20261211-001
date: '2026-12-11'
subject: 'sched/cache: Avoid cache-aware scheduling for memory-heavy processes'
subsystem: sched
type: fix
status: under_review
severity: medium
thread_root_msgid: null
lore_url: null
authors:
- Chen Yu
maintainers_involved: []
current_version: v4
patch_series:
- version: v4
  msgid: null
  date: null
  summary: RSS 超 LLC 的进程暂停 cache-aware 聚合（系列 patch 17/22）；作者侧将把 RSS bound 与 footprint
    estimation 修复合并重发
  review_outcome: Red Hat 复测确认两个回归消除；Jirka 追问进展，Tim 表示正在整理合并系列；无 NAK
upstream_commit: null
fixes_commit: null
merged_branch: null
merge_assessment:
  likelihood: medium
  blocking_issues:
  - 清理后的新系列尚未 post
  - Peter Zijlstra 对 RSS 作 permit-side 上界的意见未获取到
  - 迟滞、aggr_tolerance 解耦、rss_bound boot race 留待 follow-up
  next_action: Tim/Chen Yu 发出合并 footprint estimation 修复的系列并 CC Jirka；Red Hat 回测；等待维护者评审
contribution_opportunities:
- kind: testing
  description: 新系列发出后在多 LLC 平台复测 NAS MG D/C 与 VM 用例，验证 RSS 门控 + fault accumulation
    组合
- kind: review
  description: 就大 RSS 不共享进程的跳过信号来源（prctl vs numa_group）与 RSS bound 解耦方式给出取舍意见
- kind: discussion
  description: 补充 rss_bound boot race 与迟滞阈值的测试数据，协助判断 RSS 作 permit-side 上界
generated_at: '2026-12-11T23:59:00+08:00'
source_email_count: 3
related_articles:
- sched-20261118-018
tags:
- load_balance
- numa_balancing
- cgroup
title: 'sched/cache: Avoid cache-aware scheduling for memory-heavy processes'
layout: article
---

## TL;DR

本文为增量更新，完整脉络见下。

- <a class="article-ref" href="/lkm/2026/11/18/sched-20261118-018-sched-cache-avoid-cache-aware-scheduling-for-memory-hea.html">sched-20261118-018</a>：Chen Yu（Intel）在 cache-aware scheduling v4（22 补丁）系列中提出 patch 17/22：对 RSS 超过 LLC（last-level cache）容量的 memory-heavy 进程暂停 cache-aware 聚合，改用 RSS/足迹门控 + 迟滞避免「先聚合再被 wake_affine 锁死在本地 LLC」的回归。Red Hat 的 Jirka Hladky 与 Phil Auld 复测确认：RSS 门控修复了 VM 用例 20% 打包收益的回归（默认容差 22.47s vs 21.81s），代价是聚合前约 16s 的启动延迟（非永久）。属对已合入 cache-aware 特性的修正，方向获各方认可。
- sched-20261211（今天）：**Jirka Hladky 节后重开线程追问进展，并汇总 11 月收敛结论**——Fix 1（无足迹估计时以 RSS 作上界门控）+ Fix 2（within-sweep 累积 `task_numa_fault()` 页）合用后两个回归均消除：NAS MG D 1x64 从 +58% 降到 +0.3%，MG C 1x4 从 +28% 降到 -0.2%，VM 复现用例在 `aggr_tolerance=4` 下保留打包收益；其余改进（迟滞、`aggr_tolerance` 与 RSS bound 解耦、`rss_bound` boot race）可作为后续 patch；唯一开放设计问题是 Peter 对「用 RSS 作 permit-side 上界」的看法。**Tim Chen 回复**（代表作者侧）：正在整理干净的补丁版本，会把该修复与其它 footprint estimation 修复合成一个系列发出，发出时 CC Jirka。Jirka 确认以便一次测全貌。

## 背景与问题

（承接 <a class="article-ref" href="/lkm/2026/11/18/sched-20261118-018-sched-cache-avoid-cache-aware-scheduling-for-memory-hea.html">sched-20261118-018</a>）cache-aware scheduling 把任务按 LLC 聚合以提升缓存局部性，但对「内存占用超 LLC」的进程会产生回归：这些进程先被聚合到同一 LLC，随后 wake_affine 把 wakee 反复放到 waker 所在的同一 LLC；而负载均衡跨 LLC 扩散太慢（active load balance 需超 `cache_nice_tries+2=4` 次失败、min_interval 192ms，288 核 2 node 约 1.4s 才拉走一个任务）。Red Hat（Phil Auld）在 288-CPU 机器上报告：VM 用例丢失 20% 打包收益。根因是对 memory-heavy 进程不该做聚合。

今天 Jirka 回顾的遗留/后续项也属于该问题域：grant/withdraw 决策上的迟滞（hysteresis）、将 `aggr_tolerance` 与 RSS bound 解耦、以及 `rss_bound` 的启动竞态；这些可在核心两个修复合入后作为 follow-up。

## 技术方案

（承接 <a class="article-ref" href="/lkm/2026/11/18/sched-20261118-018-sched-cache-avoid-cache-aware-scheduling-for-memory-hea.html">sched-20261118-018</a>）

- **patch 17/22（Chen Yu）**：RSS 超过 LLC 的进程不再聚合；RSS 门控只在首次 address-space sweep 完成（约 16s）前生效，之后由 fault-based 足迹估计接管、可重新分组，故最坏只是有界启动延迟。
- **配套（Tim Chen，第二补丁）**：当足迹历史为 0 时回退到 RSS 判定。
- **迟滞（hysteresis）**：Chen Yu 认同「对 RSS/足迹应用迟滞」以避免阈值附近抖动；并指出「大 RSS 但不共享数据的进程」是 cache-aware 不应干预的信号，可由用户态 prctl 或 NUMA balancing 的 numa_group 提供。

**今天的新进展**：Jirka 把 11 月收敛后的两个修复（Fix 1：RSS 作为无足迹估计时的上界门控；Fix 2：within-sweep 累积 `task_numa_fault()` 页）视为一个整体；Tim Chen 表示会把 `RSS bound` 这一修复与其它 footprint estimation 修复打包为一个系列重新发出，并 CC 测试方。邮件未给出新系列的代码/diff。

## 版本演进与当前进展

*current_version: v4（cache-aware scheduling 系列，22 补丁；本 patch 为 17/22）*。今天缓存未包含新版本 patch 邮件，仅 3 封线程续聊（Jirka 追问、Tim 回复、Jirka 确认）。

- 2026-11-18：v4 patch 17/22 + Red Hat 复测与设计讨论（<a class="article-ref" href="/lkm/2026/11/18/sched-20261118-018-sched-cache-avoid-cache-aware-scheduling-for-memory-hea.html">sched-20261118-018</a>）。
- **2026-12-11（今天）**：Jirka Hladky 节后重新发起讨论，询问是否还缺什么才能把两个修复作为系列发出，并提示剩余细节可作 follow-up；Tim Chen 回复「We're working on a cleaned up version of the patches. Will be grouping this fix along with other fixes for footprint estimation in a series. Will cc you when we post the series.」；Jirka 感谢并确认「we will do it promptly once it is posted」。新系列尚未在缓存中出现。

## Maintainer 意见与讨论焦点

- **Jirka Hladky（Red Hat，测试者）**：明确表示「From my side nothing is blocking: I am happy to re-test a posted revision promptly.」提出剩余改进（迟滞、解耦 `aggr_tolerance` 与 RSS bound、`rss_bound` boot race）可作 follow-ups；并指出线程停止时唯一开放的设计问题是 Peter 对「用 RSS 作 permit-side bound」的看法（本日缓存未见 Peter Zijlstra 回复）。
- **Tim Chen（Intel，补丁作者侧）**：确认会重发干净版本并把该修复与其它 footprint estimation 修复合并为同一系列，发出时 CC Jirka。
- 无 NAK；原方向已在 11 月获各方认可，本日无新的技术分歧。

## 合入评估

*likelihood=medium*。两个修复已有 Red Hat 独立复测背书、回归消除明确，且双方对打包方式达成一致（RSS bound 与 footprint estimation 修复合并成系列）；但目前尚未发出新系列、也需要 Peter Zijlstra 对「RSS 作 permit-side 上界」的确认，且该 patch 仍依附于 cache-aware scheduling 主系列的后续迭代。*blocking_issues*：① 清理后的新系列尚未 post（无代码可评审）；② Peter 对「RSS 作 permit-side bound」的设计意见未获取到；③ 迟滞、`aggr_tolerance` 解耦、`rss_bound` boot race 留待 follow-up，是否需随主修复一并处理待维护者定。*next_action*：Tim/Chen Yu 发出合并 footprint estimation 修复的系列并 CC Jirka；Red Hat 立即回测全套；等待 Peter Zijlstra 等维护者评审。

## 效果评估

本日无新增测试数据，Jirka 复述 11 月收敛结果（详细原始数字见 <a class="article-ref" href="/lkm/2026/11/18/sched-20261118-018-sched-cache-avoid-cache-aware-scheduling-for-memory-hea.html">sched-20261118-018</a>）：

- NAS MG D 1x64：应用 Fix 1 + Fix 2 后从 +58% 回退收窄到 +0.3%；
- NAS MG C 1x4：从 +28% 回退收窄到 -0.2%；
- VM 复现用例：在 `aggr_tolerance=4` 下保留打包收益（此前 <a class="article-ref" href="/lkm/2026/11/18/sched-20261118-018-sched-cache-avoid-cache-aware-scheduling-for-memory-hea.html">sched-20261118-018</a> 中 22.47s → 17.70s）。

以上为 Jirka 对既有数据的汇总，今天未附新的 n=5 中位数或其它新 benchmark 结果；作者侧也未给出新数据。

## 我可以参与的点

- **testing**：等新系列发出后，在 Intel SRF/AMD 多 LLC 平台上跑 memory-heavy 进程（RSS>LLC）的 wake_affine 场景，复测 NAS MG D/C 与 VM 用例，验证 RSS 门控 + within-sweep fault accumulation 的组合收益并检查是否还有聚合饥饿。
- **review**：就「大 RSS 不共享进程 → 应跳过 cache-aware」这一信号来源（prctl vs numa_group）以及 RSS bound 的 `aggr_tolerance` 解耦方式给出取舍意见。
- **discussion**：在列表上补充 `rss_bound` boot race 与迟滞阈值的测试数据，帮助 Peter 判断 RSS 作 permit-side 上界是否可接受。

## 参考链接

- Jirka Hladky 追问与 11 月结论汇总（今天）: https://lore.kernel.org/all/CAE4VaGBTfpHyZcFoL=2SvFf9-9tRxqkKUv4zJT_ae-f_SgxkXQ@mail.gmail.com/
- Tim Chen 回复将合并系列（今天）: https://lore.kernel.org/all/7179817428fb6bb18878601ac9c6d51c1bbfc7d4.camel@linux.intel.com/
- Jirka 确认等待新系列（今天）: https://lore.kernel.org/all/CAE4VaGBScmAPG73wJjC_X_aXpNM9Uub1CDmkxpCov890tN1SUQ@mail.gmail.com/
- 此前 Red Hat 复测报告（<a class="article-ref" href="/lkm/2026/11/18/sched-20261118-018-sched-cache-avoid-cache-aware-scheduling-for-memory-hea.html">sched-20261118-018</a> 引用）: https://lore.kernel.org/all/CAE4VaGBf__ktY48MbL3FkG4TvQaAQDUdhRKphjivPuou_MmhRA@mail.gmail.com/
- 原始 patch 17/22 线程: 未获取到（patch 正文不在本日缓存）
- tip-bot commit / stable backport: 未获取到
