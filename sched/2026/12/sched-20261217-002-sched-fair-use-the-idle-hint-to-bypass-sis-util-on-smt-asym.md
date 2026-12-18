# sched/fair: Use the idle hint to bypass SIS_UTIL on !SMT asym systems

## TL;DR
Usama Arif 的补丁在 !SMT 的非对称容量（asym capacity）系统上利用 idle hint 绕过 `SIS_UTIL` 扫描截断，恢复高负载下大量被拒绝的 idle CPU 扫描（来自 `61ea17a63719` 引入的 wakeup 路径回归）。今日 Andrea Righi 与 Arnav Aghav 分别给出 Vera/Grace 的详细对比与生产数据：补丁显著提高 idle-hit 率并改善延迟（Arnav 生产 p50 −44% / p99 −23%，`Tested-by`），但 Andrea 指出它必须与「Ignore marginal capacity gaps」补丁配合，否则重新开启的扫描会在整个 asym domain 空扫、使 wakeup p99 恶化（schbench -t 22 12→521us）；hackbench pipe 有约 2% 小回退。

## 背景与问题
`61ea17a63719`（`sched/fair: Add SIS_...`，正文未在今日缓存中完整给出）改变了 `SIS_UTIL` 相关行为后，在 !SMT 的 asym capacity 系统上高负载时出现 idle-hit 率下降/回归。Andrea Righi 分析指出另一层原因：利用率约 870–930 的任务在容量差很小（Vera CPPC 差 <3%）的 CPU 上无法通过 `util_fits_cpu()` 的 ~20% 余量检查，于是 `asym_fits_cpu()` 对 target、prev、recent_used_cpu 都为 false，即使它们 idle；每次唤醒落到 `select_idle_capacity()`，而 `SIS_UTIL` cutoff 返回 -1，任务最终回到（通常繁忙的）target。

Usama 的补丁方向是在这种 !SMT asym 系统上允许 idle hint 绕过 `SIS_UTIL` 的扫描截断，让 `select_idle_capacity()` 重新扫描 idle CPU。与「Ignore marginal capacity gaps in asym idle selection」处理「fast path 因容量余量误判而不可用」不同，本补丁处理「fast path 候选均忙、需要扫描」的场景；两者互补。

## 技术方案
今日缓存中**未包含原始补丁正文**（仅有 12-16 的 cover/patch msgid `<20261216141724.1653121-1-usama.arif@linux.dev>` 被回复引用，以及今日四封讨论邮件），因此具体实现细节未获取到；从讨论可确认的要点：

- 适用范围限定为 `!SMT` 且 asym capacity 的系统（Vera/Grace 类一 socket 单 LLC、`SD_ASYM_CPUCAPACITY_FULL` 场景）。
- 机制：利用 idle hint 在 `SIS_UTIL` 判断处绕过扫描深度截断，使 `select_idle_capacity()` 在高 `util_avg` 下仍执行空闲 CPU 扫描；对比项中包含 `NO_SIS_UTIL` 作为上界（Usama 表），结果显示「mine」（本补丁）与「NO_SIS_UTIL」的 idle-hit 和延迟几乎一致。
- 依赖/副作用（Andrea 的实测）：单独启用 idle-hint 会让扫描重新打开，但由于没有 fit-margin 补丁，没有任何 CPU 能通过 `util_fits_cpu()`（无 early return），扫描会走完整个 domain，wakeup 延迟反而更差；与 fit-margin 结合后所有指标改善。此外 idle entry 时更新 idle hint 可能在 hackbench -g 8（pipe）带来约 2% 小回退（2.20s→2.25s）。

## 版本演进与当前进展
*current_version: v1（2026-12-16 发出，`<20261216141724.1653121-1-usama.arif@linux.dev>`）*。今日为讨论/测试日，无新版本：

- Andrea Righi（01:50、04:10）指出 fit-margin 因素并给出 Vera-like 四列对比（base / fit-margin / idle-hint / both），邀请在 Grace 上分别单独与叠加测试。
- Usama Arif（04:40）给出 Grace（72 核、无 SMT、CPPC 1004–1024）完整的 idle-hit 与 schbench/hackbench 对比表（base / yours / mine / both / NO_SIS_UTIL）。
- Arnav Aghav（08:41）给出 Meta 生产 web 服务（20 台/内核，~44h，93–96% CPU）与 6 台基准测试结果，并给 `Tested-by: Arnav Aghav <aghav@meta.com>`。

## Maintainer 意见与讨论焦点
- **Andrea Righi（作者/维护者，另一补丁作者）**：明确两补丁互补；给出数据证明 idle-hint 单独会让 schbench -t 22 wake p99 从 12us 涨到 521us，fit-margin 单独几乎不改变 idle-hit（47%），两者合用 idle-hit 47%→76%、wake p99 回到 11us。也指出 hackbench pipe -g8 约 2% 小回退，并希望看到 Usama 的生产负载数据。
- **Usama Arif（本补丁作者）**：Grace 测试显示本补丁把 hackbench thread -g 8 idle-hit 15%→41%、-g 16 4%→22%、pipe 7%→15%；延迟/RPS 数据与 `NO_SIS_UTIL` 基本一致；认可 Andrea 的 fit-margin 补丁与自己的补丁「两者合用」效果最好。
- **Arnav Aghav（Meta，生产测试者）**：生产流量下 p50 −44%、p99 −23%、requests/host +3.5%、CPU/request 不变；基准 DjangoBench p95/p99 −11%/−16%、FeedSim QPS +3.5%、schbench -m8 -t16 rps +24% / request p99 −20%；但 schbench -m4 -t16 wakeup p99 36→527us（与 Andrea Vera 的 2/4 工作线程现象一致，revert `61ea17a63719` 也可见）；并指出 Andrea 的补丁单独对生产 p50 无改善（+5%、p99 −8%），二者互补。
- **sched/fair 维护者（Peter Zijlstra / Vincent Guittot 等）**：今日缓存未见回帖；无 NAK。

## 合入评估
*likelihood=medium*。有大规模生产数据与 `Tested-by`、有明确互补关系；但补丁单独引入 wakeup p99 恶化（在无 fit-margin 时）和 hackbench 约 2% 回退，且仍缺 sched/fair 维护者 review。若按 Andrea/Usama 的结论需要与 fit-margin 补丁成组或保证调用顺序，维护者可能要求合并/协调两个补丁的依赖。*blocking_issues*：缺维护者 review；需解决 idle-hint 单独开启时的全 domain 空扫（依赖 fit-margin 或加自保护）；hackbench pipe 2% 小回退需解释/缓解；idle entry 更新 hint 的开销需评估。*next_action*：作者与 Andrea 推进两补丁协同（同一系列或说明依赖顺序），补充更多架构/负载数据并等待维护者评审。

## 效果评估
- **Andrea（Vera-like：SMT off，单 socket 88-CPU LLC，CPPC 999–1010，MC domain `SD_ASYM_CPUCAPACITY_FULL`，schbench -m 4，每内核 8 次）**：

  | 指标 | base | fit-margin | idle-hint | both |
  |---|---|---|---|---|
  | -t 16 wake p99 (us) | 127 | 6 | 126 | 6 |
  | -t 20 wake p99 (us) | 6 | 6 | 128 | 6 |
  | -t 22 wake p99 (us) | 12 | 9 | 521 | 11 |
  | -t 22 idle hits (%) | 47 | 47 | 74 | 76 |
  | -t 22 req p99 (us) | 12824 | 12700 | 12712 | 12460 |
  | -t 22 rps | 7133 | 7146 | 7139 | 7156 |

  `base = v7.4-rc7`；hackbench -g 8 (pipe) 在 idle-hint 下 2.20s→2.25s（约 −2%，作者推测来自 idle entry 更新 idle hint）。

- **Usama（Grace 72 核，无 SMT，CPPC 1004–1024）**：

  idle-hit %：

  | 负载 | base | yours | mine | both | NO_SIS_UTIL |
  |---|---|---|---|---|---|
  | hackbench thread -g 8 | 15 | 16 | 41 | 42 | 42 |
  | hackbench thread -g 16 | 4 | 4 | 22 | 22 | 23 |
  | hackbench pipe -g 8 | 7 | 7 | 15 | 12 | 12 |
  | schbench -m 2 -t 36 | 89 | 89 | 93 | 93 | 92 |
  | schbench -t 36 -n 40 | 50 | 49 | 55 | 54 | 53 |

  性能（base / yours / mine / both / NO_SIS_UTIL）：

  | 指标 | base | yours | mine | both | NO_SIS_UTIL |
  |---|---|---|---|---|---|
  | schbench -m2 -t36 rps | 21052 | 21023 | 21960 | 21986 | 21987 |
  | schbench -m2 -t36 wake p99 (us) | 715 | 707 | 563 | 559 | 559 |
  | schbench -m2 -t36 request p99 (us) | 4600 | 4584 | 3724 | 3692 | 3692 |
  | schbench -t36 -n40 wake p99 (us) | 729 | 731 | 563 | 569 | 559 |
  | schbench -m2 -t18 wake p99 (us) | 10 | 10 | 29 | 26 | 26 |
  | schbench -R 22000 rps | 19547 | 19524 | 18734 | 18695 | 18745 |
  | hackbench pipe -g8 (s) | 1.76 | 1.77 | 1.68 | 1.72 | 1.74 |
  | hackbench thread -g8 (s) | 5.00 | 4.98 | 5.13 | 5.13 | 5.15 |
  | hackbench thread -g16 (s) | 9.48 | 9.48 | 9.57 | 9.55 | 9.58 |

- **Arnav（Meta 生产 web，Grace 72 CPUs 无 SMT 单 LLC，v7.1 基线含 `61ea17a63719`，20 台/内核，~44h，93–96% CPU）**：p50 −44%、p99 −23%、requests/host +3.5%、CPU/request unchanged；6 台同机基准：DjangoBench p95/p99 −11%/−16%、FeedSim QPS at SLO +3.5%、schbench -m8 -t16 rps +24% / request p99 −20%、schbench -m4 -t16 wakeup p99 36→527us、schbench -m2 -t16 wakeup p99 7→9us，hackbench/TaoBench/MediaWiki 在噪声内；Andrea 补丁单独 p50 +5%、p99 −8%。

## 我可以参与的点
- **testing**：在 x86 !SMT asym（cgroup/capacity 差异小）与 big.LITTLE 系统上复现 `61ea17a63719` 回归并对比本补丁、fit-margin 补丁、两者叠加与 `NO_SIS_UTIL`，验证 Usama/Andrea 的结论是否跨平台成立。
- **review**：审阅补丁对 idle hint 的读取/更新时序（尤其 idle entry 更新的开销与 hackbench pipe 2% 回退），并评估与 fit-margin 补丁的依赖顺序或是否应合并。
- **testing**：在真实生产负载（多核高利用率）上用 bpftrace 复测 idle-hit 率与 wakeup p99，验证 Arnav 观测到的 32/64 worker wakeup p99 上升是否可接受。

## 参考链接
- 原始补丁（v1，msgid 来自今日回复引用）: https://lore.kernel.org/all/20261216141724.1653121-1-usama.arif@linux.dev/
- Andrea Righi 分析（fit-margin 因素）: https://lore.kernel.org/all/ayLPWU6u75qIfimV@gpd4/
- Andrea Righi Vera 数据: https://lore.kernel.org/all/ayLwN8V3T_Ifk8vg@gpd4/
- Usama Arif Grace 数据: https://lore.kernel.org/all/41b0d98e-c972-42ba-9b94-cc177be1d6b7@linux.dev/
- Arnav Aghav 生产数据 + Tested-by: https://lore.kernel.org/all/CANtwnHacBOC1ReCmE3P9AnenYsV_=Go3kME2jR9w3dV116LXEw@mail.gmail.com/
- 相关 fit-margin 补丁: https://lore.kernel.org/all/20261216174419.2427463-1-arighi@nvidia.com/
- tip-bot commit: 未获取到
- stable backport: 未获取到

---
id: sched-20261217-002
date: '2026-12-17'
subject: "sched/fair: Use the idle hint to bypass SIS_UTIL on !SMT asym systems"
subsystem: sched
type: fix
status: under_review
severity: medium
thread_root_msgid: "<20261216141724.1653121-1-usama.arif@linux.dev>"
lore_url: "https://lore.kernel.org/all/20261216141724.1653121-1-usama.arif@linux.dev/"
authors: [Usama Arif]
maintainers_involved: []
current_version: v1
patch_series:
  - version: v1
    msgid: "<20261216141724.1653121-1-usama.arif@linux.dev>"
    date: '2026-12-16'
    summary: "在 !SMT asym 系统上用 idle hint 绕过 SIS_UTIL 截断，恢复 select_idle_capacity() 对 idle CPU 的扫描；原始补丁正文未在今日缓存中获取到"
    review_outcome: "Andrea Righi 指出与 fit-margin 补丁互补并给 Vera 数据；Usama 给 Grace 对比；Arnav Aghav 给生产数据并 Tested-by"
upstream_commit: null
fixes_commit: null
merged_branch: null
merge_assessment:
  likelihood: medium
  blocking_issues:
    - "idle-hint 单独启用时因无 CPU 通过 util_fits_cpu() 导致全 domain 空扫、wakeup p99 恶化，依赖 fit-margin 补丁"
    - "hackbench pipe 约 2% 回退与 idle entry 更新 hint 开销需评估"
    - "缺 sched/fair 维护者 review"
  next_action: "与 fit-margin 补丁协同成组/说明依赖，补充跨平台数据并等待维护者评审"
contribution_opportunities:
  - kind: testing
    description: "在 x86 !SMT asym 与 big.LITTLE 系统上复现回归并对比本补丁/fit-margin/叠加/NO_SIS_UTIL"
  - kind: review
    description: "审阅 idle hint 读写时序与 idle entry 更新开销，评估与 fit-margin 的依赖顺序"
  - kind: testing
    description: "生产高利用率负载下复测 idle-hit 与 wakeup p99，验证 Arnav 的观测"
generated_at: "2026-12-17T23:59:00+08:00"
source_email_count: 4
related_articles: []
tags: [cfs, regression, perf]
---
