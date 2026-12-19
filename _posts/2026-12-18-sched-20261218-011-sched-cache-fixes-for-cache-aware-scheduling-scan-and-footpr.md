---
id: sched-20261218-011
date: 2026-12-18
subject: 'sched/cache: Fixes for Cache-Aware Scheduling scan and footprint'
subsystem: sched
type: fix
status: under_review
severity: medium
thread_root_msgid: <cover.1796981894.git.yu.c.chen@intel.com>
lore_url: https://lore.kernel.org/all/cover.1796981894.git.yu.c.chen@intel.com/
authors:
- Chen Yu
- Tim Chen
- Hang Zhengyang
- Jemmy Wong
maintainers_involved:
- Juri Lelli
current_version: v1
patch_series:
- version: v1
  msgid: <cover.1796981894.git.yu.c.chen@intel.com>
  date: 2026-12-12
  summary: 6 补丁合并系列：scan 修复 + footprint 原子化/即时记账 + exec 记账 + RSS floor
  review_outcome: 12-18 Jirka Hladky 给整系列 Tested-by（x86 回归全消）；提出 SMT4 阈值与 EWMA 丢步问题；Chen
    Yu 帖内给出两枚候选补丁
upstream_commit: null
fixes_commit: null
merged_branch: null
merge_assessment:
  likelihood: high
  blocking_issues:
  - SMT4 aggr_pct 缩放补丁待正式入系列
  - 与 Hygon NUMA 聚合方向的设计张力待裁定
  - MG D 残差未定
  next_action: 下一版携带 SMT 阈值 + EWMA 最小步长两补丁（Jirka 署名）后请求收取
contribution_opportunities:
- kind: testing
  description: 在 SMT4 双节点机器验证 preferred LLC 饱和时放弃偏好的方案
- kind: discussion
  description: 参与 per-workload opt-out 与 PR_SCHED_CACHE prctl 草案的接口统一讨论
generated_at: '2026-12-19T15:30:00'
source_email_count: 10
related_articles:
- sched-20261216-023
- sched-20261217-025
tags:
- cfs
- topology
title: 'sched/cache: Fixes for Cache-Aware Scheduling scan and footprint'
layout: article
---

## TL;DR

本文为增量更新，完整脉络见下。

- <a class="article-ref" href="/lkm/2026/11/09/sched-20261109-016-sched-cache-remove-the-old-cache-group-footprint-on-exec.html">sched-20261109-016</a> 至 <a class="article-ref" href="/lkm/2026/12/11/sched-20261211-001-sched-cache-avoid-cache-aware-scheduling-for-memory-heavy-pr.html">sched-20261211-001</a>：cache-aware scheduling 的 scan/footprint 修复线收敛——Jemmy Wong 的 exec 记账修复、Chen Yu 的 RSS/footprint 门控（v4 17/22）、Hang Zhengyang 的 `task_cache_work()` 冻结 bug 修复、Tim Chen 的即时记账；11 月结论：RSS bound + within-sweep 累积后 NAS MG D +58%→+0.3%、MG C +28%→-0.2%。
- sched-20261212：**Chen Yu 发出 6 补丁合并系列 `sched/cache: Fixes for Cache-Aware Scheduling scan and footprint`**（Hang Zhengyang 1、Chen Yu 2/3、Jemmy Wong 4、Tim Chen 5/6）；Jirka Hladky 指出 RSS floor 顺带堵上 POWER9 零 `llc_bytes` fail-open 漏洞（`stress-ng sem` 回退 29%）。
- <a class="article-ref" href="/lkm/2026/12/16/sched-20261216-023-sched-cache-fixes-for-cache-aware-scheduling-scan-and-footpr.html">sched-20261216-023</a> / <a class="article-ref" href="/lkm/2026/12/17/sched-20261217-025-sched-cache-use-the-rss-as-the-footprint-floor-until-the-sec.html">sched-20261217-025</a>：Chen Yu 提议 `exceed_llc_capacity()` 加 `if (!llc) return true;`；Shrikanth Hegde 等待 cacheinfo 系列填充 `llc_bytes`；Chen Yu 给出 Xeon sem 的 CAS off/on 对比（N=8/16/40 +182%/+182%/+93%）无法复现 Jirka 的大幅回退，并解释无 NUMA balancing 场景的 RSS 设计取舍。
- <a class="article-ref" href="/lkm/2026/12/18/sched-20261218-011-sched-cache-fixes-for-cache-aware-scheduling-scan-and-footpr.html">sched-20261218-011</a>（今天）：**Jirka Hladky 提交全平台测试报告并给整系列 `Tested-by`**——四个 x86 主机（Xeon 8558 2S、6740P 2S、6960E+ 2S、EPYC 9754 1S）上 NAS MG C（CAS on 最多慢 67%）的回归全部消除、MG D 16 线程从 +20%/+28% 改善到 +8%/+16%（残差未定）；POWER9 IC922 上确认 footprint 系列有效、sem 的损失是独立问题。**sem on POWER9 的分析**：SMT4 下 50% LLC 阈值允许每核两个忙线程（实测 -31%），Jirka 提出 SMT 感知的 busy 阈值与 EWMA 丢步问题；**Chen Yu 当场给出两枚候选补丁**（`fits_llc_capacity()` 按 SMT 宽度缩放 aggr_pct、`update_avg_scale()` 保证每步至少移动 1）并引用 Hygon NUMA 聚合系列说明取舍。

## 背景与问题

cache-aware scheduling（CAS）的扫描与 footprint 估算缺陷：`nr_running_avg` 冻结（进程永久失去 CAS）、footprint 只在 exit 路径记账、第二 NUMA sweep 前无 footprint 下限等（见前文脉络）。v1 系列合并了 6 个修复。12-18 的报告把剩余问题聚焦到 **SMT4 平台的阈值设计**：`can_migrate_llc()` 注释称 50% LLC busy 阈值「对其他 SMT-n 平台也是安全截止」，但 8-CPU LLC 在 SMT4 下只有两个核——50% 允许每核两个忙线程，恰是实测损失 ~31% 的放置；POWER9 上 sem 还叠加「LLC 偏好把进程钉在 node 0、node 8 空置」（N=16 时 32/0 分布、aggr_tolerance=0 才散开）。

## 技术方案

系列 v1 六补丁（背景见前文）：Hang Zhengyang 的 scan 修复、Chen Yu 的 footprint 原子化 + 每 NUMA placement 更新一次、Jemmy Wong 的 exec 记账、Tim Chen 的即时记账 + RSS floor。

12-18 新增的两个候选改动（Chen Yu，帖内 diff、拟以 Jirka 署名进下一版）：

1. `fits_llc_capacity()` SMT 感知：SMT1 维持原 1.5x 放宽；SMT>1 时 `util * 100 * cpu_smt_num_threads < max * aggr_pct * 2`——SMT2 保持 50%、SMT4 25%、SMT8 12.5%（Jirka 在 IC922 上手工验证 overaggr_pct=25：核心共享在 N=4 消失、N=8 从 -15% 降到 -5%）。
2. `update_avg_scale()` 最小步长：`div64_s64(diff, divisor)` 结果为 0 且 diff 非零时强制 ±1——2 线程 sem 的 `nr_running_avg` 因除 2 的 EWMA 丢步长期停在 1，无法被 `exceed_llc_nr()` 拒绝。

Jirka 的长期建议：per-workload opt-out（prctl 类）应对「每个 gate 都按设计工作但负载仍输」的场景；preferred LLC 过载且 node 无余量时放弃偏好让通用 balancer 扩散。

## 版本演进与当前进展

*current_version: v1（0/6 系列待发下一版；两枚 SMT 候选补丁为帖内 diff）*

- 12-18：系列获得整系列 `Tested-by: Jirka Hladky`（四 x86 主机 + POWER9 回移组合）；SMT 阈值与 EWMA 步长的两枚候选补丁由 Chen Yu 在回帖中给出，将进下一版。

## Maintainer 意见与讨论焦点

- Jirka Hladky：全平台验证 + `Tested-by`；提出 SMT busy 阈值按核计数（引用 `exceed_llc_nr()` 已按 `cpu_smt_num_threads` 缩放的先例）、preferred LLC 饱和时放弃偏好的想法、长期 per-workload opt-out。
- Chen Yu：采纳 SMT 阈值方案并给 diff（请 Jirka 署名）；指出 Jianyong（Hygon）正在推 NUMA 节点聚合方向（跨节点延迟是其瓶颈）——两个方向存在张力；对 node 0 钉死给出「调 EWMA 步长让 sem 被 `exceed_llc_nr()` 拒绝聚合」的替代路径。
- 分歧/未解决：SMT 阈值补丁与 NUMA 聚合偏好的取舍（Intel 侧聚合收益 vs Hygon/POWER 侧扩散诉求）；`fits_llc_capacity()` 用全局 `cpu_smt_num_threads` 还是 per-LLC 核数（hybrid LLC 与 runtime SMT 变更）未定；MG D 残差是否真实存在未定（run-to-run 方差大）。

## 合入评估

*likelihood=high*。系列核心（x86 回归消除）已获 `Tested-by`，作者与测试者对剩余问题（SMT4）已有候选补丁且方向一致；PeterZ 对「RSS 作 permit-side 上界」的历史疑虑未见新反对。*blocking_issues*：SMT4 的 aggr_pct 缩放补丁尚未正式入系列；与 NUMA 聚合方向（Hygon）的设计张力需 Tim Chen/Peter 裁定；MG D 残差待确认。*next_action*：Chen Yu 发下一版携带 SMT 阈值 + EWMA 步长两补丁（Jirka 署名），再等 Tim/Peter 收取。*status=under_review*。

## 效果评估

Jirka 12-18 的数据（7.4-rc6 基线、CAS on/off 同 boot、8 runs/配置）：

- x86 四主机（8558 2S/6740P 2S/6960E+ 2S/9754 1S）：无系列时 CAS on 使 MG C（3.3 GiB）最多慢 67%（EPYC、8 线程）、两台 Xeon 约 20%；带系列后 MG C 在全部主机 4/8 线程中性、IC922 8/16 线程中性。MG D（26.4 GiB）16 线程在 8558/6740P 从 +20%/+28% 改善到 +8%/+16%（残差未定）。
- POWER9 IC922（SMT4、2 节点、10 LLC/节点，`llc_bytes` 经 Shrikanth cacheinfo 系列正确为 10 MiB）：sem real-time bogo ops/s（CAS off vs on）：N=4 +2%、N=8 -15%、N=10 -8%、N=16 -20%、N=20 -24%、N=40 -20%；CAS on 时 node0/node8 分布 32/0、2+ 忙线程核数 9-20。定界实验：两实例放同一 LLC 3.21M vs 四 LLC 4.76M（+48%）；同核 SMT 兄弟 1.76M（-31%）vs 同 LLC 两核 2.55M。手工 overaggr_pct=25：N=4 核心共享消失、N=8 -15%→-5%。
- 对照：作者 Xeon（无 SMT、单 NUMA、CAS off 时 18-24% 对共享 LLC）co-location +182%——解释了两种平台相反的最优解。

## 我可以参与的点

- kind: testing — Jirka 的第 2 条提案（preferred LLC 过载且 node 满时放弃偏好）尚无人实现/验证；在 SMT4 双节点机器上测「聚合偏好 vs 节点扩散」的矩阵是开放测试点。
- kind: discussion — per-workload opt-out（prctl）与既有的 `PR_SCHED_CACHE` prctl 草案（Chen Yu 的 cache_aware_prctl_v2 树）如何统一，属于接口设计讨论，可参与（另见 <a class="article-ref" href="/lkm/2026/12/18/sched-20261218-021-sched-cache-avoid-cache-aware-scheduling-for-memory-heavy-pr.html">sched-20261218-021</a>）。

## 参考链接

- 系列封面: https://lore.kernel.org/all/cover.1796981894.git.yu.c.chen@intel.com/
- Jirka 的测试报告（6/6 线程）: https://lore.kernel.org/all/CAE4VaGBNw4ZzGGbOv6BXJSRxwqMenh0U4hJWjsbCANJ6E5dMGw@mail.gmail.com/
- Jirda 的 Tested-by（0/6 线程）: https://lore.kernel.org/all/CAE4VaGCDoY8fU74NnPT=Wf-BkA7FiSUA=YRAgS1g_ssweWWLuA@mail.gmail.com/
- Chen Yu 的两枚候选补丁: https://lore.kernel.org/all/ayVEYKSx7ZYzgVNi@chenyu-dev/
- 相关旧文: <a class="article-ref" href="/lkm/2026/12/16/sched-20261216-023-sched-cache-fixes-for-cache-aware-scheduling-scan-and-footpr.html">sched-20261216-023</a>、<a class="article-ref" href="/lkm/2026/12/17/sched-20261217-025-sched-cache-use-the-rss-as-the-footprint-floor-until-the-sec.html">sched-20261217-025</a>
- tip-bot commit: 未获取到
