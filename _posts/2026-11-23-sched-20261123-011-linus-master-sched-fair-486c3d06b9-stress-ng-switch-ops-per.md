---
id: sched-20261123-011
date: '2026-11-23'
subject: '[linus:master] [sched/fair]  486c3d06b9: stress-ng.switch.ops_per_sec 33.3%
  regression'
subsystem: sched
type: regression
status: under_review
severity: high
thread_root_msgid: <202611230853.e2e6401-lkp@intel.com>
lore_url: https://lore.kernel.org/all/202611230853.e2e6401-lkp@intel.com/
authors:
- Chen Yu
maintainers_involved:
- Vincent Guittot
current_version: v1
patch_series:
- version: v1
  msgid: <awPjsi/FiElpwjM+@chenyu-dev>
  date: '2026-11-23'
  summary: 补回 dequeue_hierarchy() 中丢失的 h_nr_runnable = 1（与 Prabhakar 补丁相同）
  review_outcome: K Prateek Nayak Reviewed-by；Vincent 指向更早的 Prabhakar 补丁，Chen Yu 让出
    credit
upstream_commit: 486c3d06b90240860e99686d29ed9f15637dc314
fixes_commit: null
merged_branch: tip/sched/urgent
merge_assessment:
  likelihood: high
  blocking_issues: []
  next_action: 收敛到 Prabhakar 更早的修复补丁并由维护者收取、回合 stable
contribution_opportunities:
- kind: testing
  description: 在其它平台复测 486c3d06b9 的 switch/fork 类吞吐回退并验证 Prabhakar 补丁恢复
- kind: review
  description: 审计 486c3d06b902 合入过程为何丢行及是否还有其它不一致
- kind: discussion
  description: 分析 h_nr_runnable 计数膨胀对 runnable_weight、PELT runnable_avg 与负载均衡的传导
generated_at: '2026-11-24T09:00:00+08:00'
source_email_count: 5
related_articles:
- sched-20261118-023
- sched-20261120-021
tags:
- cfs
- regression
- load_balance
title: '[linus:master] [sched/fair]  486c3d06b9: stress-ng.switch.ops_per_sec 33.3%
  regression'
layout: article
---

## TL;DR

Intel 0day（kernel test robot）报告：linus:master 上 commit `486c3d06b902`（"sched/fair: Avoid transient double accounting for delayed tasks"）在 Sapphire Rapids（224 线程、2 socket）上造成 **stress-ng.switch.ops_per_sec 33.3% 性能回退**（54,451,715→36,327,730），伴随每次 pipe context switch 纳秒数 +49.9%、involuntary context switches +63.2%。Chen Yu 把报告交给 AI 复现后定位到合入 `486c3d06b902` 时丢了 K Prateek Nayak 原补丁中的 `int h_nr_runnable = 1;`（`dequeue_hierarchy()` 中变成 0），并在线程内贴出同样的修复补丁，获 K Prateek Nayak Reviewed-by；Vincent Guittot 指出邮件列表上已有 Lad Prabhakar 更早发出的同一修法，Chen Yu 遂把 credit 让给 Prabhakar 并转去该线程补 Tested-by。根因与修复已在 `sched/fair: Fix h_nr_runnable leak in dequeue_hierarchy()` 独立系列中确认，本线程的回归结论为：由合入漏行导致，修复已发出。

## 背景与问题

`486c3d06b90240860e99686d29ed9f15637dc314 ("sched/fair: Avoid transient double accounting for delayed tasks")` 进入 linus:master 后，0day 对比其前一提交 `75545668ae ("sched/fair: Make cfs_rq::idle the sum of ancestor tg::idle")`，在 `stress-ng` 的 `switch` 子测试（method=pipe、nr_threads=100%、testtime=60s、cpufreq_governor=performance、config x86_64-rhel-9.4、gcc-14、test machine 224 threads 2 sockets Intel Xeon Platinum 8480CTDX Sapphire Rapids / 256G）上测到 33.3% 吞吐回退。

前情：<a class="article-ref" href="/lkm/2026/11/18/sched-20261118-023-sched-fair-avoid-transient-double-accounting-for-delayed-t.html">sched-20261118-023</a> 记录该修复合入 tip/sched/urgent；<a class="article-ref" href="/lkm/2026/11/20/sched-20261120-021-sched-fair-avoid-transient-double-accounting-for-delayed-tas.html">sched-20261120-021</a> 记录 Lad Prabhakar 已报告合入版相对原补丁丢了 `h_nr_runnable = 1;`、在 Renesas SoC 上出现性能下降。今日 0day 在 Sapphire Rapids 上给出更严重的 33.3% 回归数据，并把该问题放大到主线可见；随后 AI 分析与本线程讨论把根因独立确认到同一处漏改。

## 技术方案

本邮件为回归报告，无新补丁。0day 给出完整复现材料（config `x86_64-rhel-9.4`、gcc-14、Sapphire Rapids 224 线程/2 socket、256G、performance governor），并提示若在单独补丁/commit 修复请加 `Reported-by: kernel test robot` 与 `Closes` 标签。

Chen Yu 的定位与补丁（本线程中贴出，与 Prabhakar 的补丁相同）：把报告交给 AI 复现后，AI 指出 commit `486c3d06b902` 把 K Prateek Nayak 原补丁（`https://lore.kernel.org/all/20261112083447.25603-1-kprateek.nayak@amd.com/`）合并进 vanilla 时漏了 `dequeue_hierarchy()` 里：

```diff
-	int h_nr_runnable = 0;
+	int h_nr_runnable = 1;
```

Chen Yu 据此贴出 `[PATCH] sched/fair: Fix h_nr_runnable leak in dequeue_hierarchy()`（`From 850d8788c72d6ae459034b85584cd5ea01df920e Mon Sep 17 00:00:00 2001`，1 行改动，`Fixes: 486c3d06b902`、`Reported-by: kernel test robot`、`Closes: https://lore.kernel.org/all/202611230853.e2e6401-lkp@intel.com/`）。

## 版本演进与当前进展

*current_version: v1（回归报告；线程内修复补丁，`<awPjsi/FiElpwjM+@chenyu-dev>`，2026-11-23）*。

- 0day 报告（`<202611230853.e2e6401-lkp@intel.com>`）给出回归数据与责任 commit 序。
- Chen Yu 当日贴出修复补丁与分析。
- K Prateek Nayak 回复给 `Reviewed-by`，并致歉「Sorry for not spotting that earlier on the tip!」。
- Vincent Guittot 指出邮件列表上已有同一补丁（Lad Prabhakar 的 `20261123001213.7609-1-prabhakar.mahadev-lad.rj@bp.renesas.com`）。
- Chen Yu 回应：Prabhakar 的修复更早，credit 应归他；自己会去该补丁线程回复 `Tested-by`，并请 K Prateek 也去回复（随后确有 Tested-by 回帖）。无新版本迭代。

## Maintainer 意见与讨论焦点

- **Vincent Guittot（sched 维护者）**：指出已有更早的同一修复（Prabhakar 补丁），间接确认了修法方向；未在本线程对补丁本身提异议。
- **K Prateek Nayak（原补丁作者）**：给 Chen Yu 的重复补丁 `Reviewed-by`，并为未在 tip 上及时发现漏行致歉。
- **Chen Yu（Intel）**：把根因归为合入丢行，主动把修复 credit 让给 Prabhakar，决定在该补丁线程补 `Tested-by` 并请 K Prateek 也回复。
- 无 NAK。此线程实际收敛为「缺陷确认 + 修复去重」，真正的补丁评审在 Prabhakar 的线程（正式修复补丁的评审与 Tested-by 反馈见其对应线程）。

## 合入评估

*likelihood=high*。根因已由 0day 数据 + 源码 diff + 原补丁作者确认，修复为补回一行且已有更早的正式补丁（Prabhakar）。*blocking_issues*：无实质阻塞；重复补丁需收敛到 Prabhakar 版本。*next_action*：维护者收取 Prabhakar 的 `sched/fair: Fix h_nr_runnable leak in dequeue_hierarchy()` 并回合 stable；KTR 回归数据可作为 486c3d06b902 的回归证据。

## 效果评估

0day 实测（commit `75545668ae` → `486c3d06b9`）：

- `stress-ng.switch.ops`：3.265e+09 → 2.178e+09（**-33.3%**）
- `stress-ng.switch.ops_per_sec`：54451715 → 36327730（**-33.3%**）
- `stress-ng.switch.nanosecs_per_context_switch_pipe_method`：4113 → 6165（**+49.9%**）
- `stress-ng.time.involuntary_context_switches`：77740057 ±6% → 1.269e+08 ±6%（**+63.2%**）
- `stress-ng.time.voluntary_context_switches`：6.431e+09 → 3.81e+09（-40.8%）
- `stress-ng.time.minor_page_faults`：37428 → 35727 ±2%（-4.5%）
- `stress-ng.time.percent_of_cpu_this_job_got`：21920 → 18382（-16.1%）；system_time 12118→10162（-16.1%）；user_time 1052→881.56（-16.2%）

平台：Sapphire Rapids 224 threads 2 sockets，x86_64-rhel-9.4 / gcc-14 / performance / 60s。

## 我可以参与的点

- **testing**：在其它平台复测 `486c3d06b9` 相对 `75545668ae` 的 switch/fork 类吞吐回退，确认与 Pixel6 功耗回退、RK3576 频率钉高问题为同一根因，并验证 Prabhakar 补丁恢复。
- **review**：审计 `486c3d06b902` 这次合入为何会丢行（是否手工 rebase/冲突解错），检查该 commit 是否还有其它与原作者补丁不一致之处。
- **discussion**：如需，可分析 `h_nr_runnable` 计数膨胀如何传导到 `se->runnable_weight`、PELT runnable_avg 与负载均衡，给出机制解释。

## 参考链接

- lore thread（0day 报告）: https://lore.kernel.org/all/202611230853.e2e6401-lkp@intel.com/
- K Prateek Nayak Reviewed-by: https://lore.kernel.org/all/207b8999-73f3-4173-8a2e-8e9ee3b1a767@amd.com/
- Vincent Guittot 指向 Prabhakar 补丁: https://lore.kernel.org/all/CAKfTPtCiENFwCzFnsA-p8+zDSh9riv5G-ZsiEU80+4QhrpYt=A@mail.gmail.com/
- Chen Yu 让出 credit: https://lore.kernel.org/all/awPxB4E9+mhwr3BT@chenyu-dev/
- 原补丁: https://lore.kernel.org/all/20261112083447.25603-1-kprateek.nayak@amd.com/
