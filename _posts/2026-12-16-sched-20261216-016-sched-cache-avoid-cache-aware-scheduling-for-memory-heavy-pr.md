---
id: sched-20261216-016
date: '2026-12-16'
subject: 'sched/cache: Avoid cache-aware scheduling for memory-heavy processes'
subsystem: sched
type: fix
status: under_review
severity: medium
thread_root_msgid: <cover.1775065312.git.tim.c.chen@linux.intel.com>
lore_url: https://lore.kernel.org/all/cover.1775065312.git.tim.c.chen@linux.intel.com/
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
  review_outcome: Red Hat 复测确认两个回归消除；Jirka 追问进展，Tim 表示正在整理合并系列；无 NAK；12-16 Qais Yousef
    反对内核启发式，主张用户空间 opt-in 标注（schedqos cookie/config），问 Tim/Chen 是否做内核 plumbing
upstream_commit: null
fixes_commit: null
merged_branch: null
merge_assessment:
  likelihood: low
  blocking_issues:
  - cache-aware 策略方向未定：内核启发式 vs 用户空间 opt-in 标注
  - Qais 的 schedqos 需内核通用接口/plugin patch，尚未实现
  - Tim Chen/Chen Yu 未回应是否接受委托用户空间
  - Peter 对启发式/RSS bound 的意见仍未闭合
  next_action: Tim Chen/Chen Yu 与 Qais 就策略方向达成一致，明确内核与用户空间分工后再推进新系列
contribution_opportunities:
- kind: discussion
  description: 比较内核启发式与用户空间 opt-in 标注在自动性、可调性、维护成本上的取舍
- kind: review
  description: 若 schedqos 内核接口落地，审 cookie 传递与 cache group 归属/释放
- kind: testing
  description: 对 nginx/postgres 示例的用户空间标注方案做多 LLC 原型测试并回报数据
generated_at: '2026-12-16T23:59:00+08:00'
source_email_count: 1
related_articles:
- sched-20261118-018
- sched-20261211-001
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
- <a class="article-ref" href="/lkm/2026/12/16/sched-20261216-016-sched-cache-avoid-cache-aware-scheduling-for-memory-heavy-pr.html">sched-20261216-016</a>（今天）：Qais Yousef 回应 Peter 此前观点，明确反对内核启发式方案，主张由用户空间 opt-in 标注数据局部性：用户可用 perf 找出应共享 LLC 的任务，通过 schedqos 的 cookie/配置文件（global/local cookie、`SCHED_QOS_DATA_DEP`、`thread_qos` 等）描述进程或线程分组，配置更新后重启 daemon 即可生效，无需重启 workload；他询问 Tim Chen/Chen Yu 是否愿意做内核 plumbing，把标注完全委托给用户空间，并称后续可加对齐 cgroup 的 group 支持。

## 背景与问题
（承接 <a class="article-ref" href="/lkm/2026/11/18/sched-20261118-018-sched-cache-avoid-cache-aware-scheduling-for-memory-hea.html">sched-20261118-018</a>）cache-aware scheduling 把任务按 LLC 聚合以提升缓存局部性，但对「内存占用超 LLC」的进程会产生回归：这些进程先被聚合到同一 LLC，随后 wake_affine 把 wakee 反复放到 waker 所在的同一 LLC；而负载均衡跨 LLC 扩散太慢（active load balance 需超 `cache_nice_tries+2=4` 次失败、min_interval 192ms，288 核 2 node 约 1.4s 才拉走一个任务）。Red Hat（Phil Auld）在 288-CPU 机器上报告：VM 用例丢失 20% 打包收益。根因是对 memory-heavy 进程不该做聚合。

今天 Jirka 回顾的遗留/后续项也属于该问题域：grant/withdraw 决策上的迟滞（hysteresis）、将 `aggr_tolerance` 与 RSS bound 解耦、以及 `rss_bound` 的启动竞态；这些可在核心两个修复合入后作为 follow-up。

### 2026-12-16 更新
cache-aware scheduling 对 memory-heavy 进程的处理路线出现设计分歧：作者侧此前倾向内核启发式（RSS 超 LLC 暂停聚合 + footprint 修复），Qais 认为启发式会来回摇摆，主张把任务/数据共享关系的标注交给用户空间显式完成（基于其 schedqos 通用接口提案与 LPC 讨论）。

## 技术方案
（承接 <a class="article-ref" href="/lkm/2026/11/18/sched-20261118-018-sched-cache-avoid-cache-aware-scheduling-for-memory-hea.html">sched-20261118-018</a>）

- **patch 17/22（Chen Yu）**：RSS 超过 LLC 的进程不再聚合；RSS 门控只在首次 address-space sweep 完成（约 16s）前生效，之后由 fault-based 足迹估计接管、可重新分组，故最坏只是有界启动延迟。
- **配套（Tim Chen，第二补丁）**：当足迹历史为 0 时回退到 RSS 判定。
- **迟滞（hysteresis）**：Chen Yu 认同「对 RSS/足迹应用迟滞」以避免阈值附近抖动；并指出「大 RSS 但不共享数据的进程」是 cache-aware 不应干预的信号，可由用户态 prctl 或 NUMA balancing 的 numa_group 提供。

**今天的新进展**：Jirka 把 11 月收敛后的两个修复（Fix 1：RSS 作为无足迹估计时的上界门控；Fix 2：within-sweep 累积 `task_numa_fault()` 页）视为一个整体；Tim Chen 表示会把 `RSS bound` 这一修复与其它 footprint estimation 修复打包为一个系列重新发出，并 CC 测试方。邮件未给出新系列的代码/diff。

### 2026-12-16 更新
Qais Yousef 的提案要点：
- 内核提供通用 schedqos 接口/契约，用户空间通过配置文件描述进程/线程 cookie（scope 为 local/global，QoS 如 `QOS_USER_INTERACTIVE`、`SCHED_QOS_DATA_DEP`，并支持 `thread_qos` 通配符）；
- 配置示例中 nginx 进程设置本地 cookie `nginx_workers`，其部分线程（nginx-db*）使用 global cookie `nginx_postgres_cache`，postgres 进程使用同一 global cookie，从而把跨进程需共享 LLC 的任务分组；
- `sudo make install` 与 `sudo schedqos restart --daemon` 后新配置即生效，可迭代测试而无需重启被控 workload；
- 用户空间 daemon 可基于 perf 采集 workload 行为自动生成初始配置（run perf、run workload、识别工作在同一数据集的任务并打标）；
- 可按进程统一打 cookie，或用 `thread_qos` 只给真正受益的线程打标，避免 over-commit；策略留给用户；后续计划增加 group 支持以镜像 cgroup 允许按组定制策略。

## 版本演进与当前进展
*current_version: v4（系列 patch 17/22，2026 年内；具体 v4 cover 未在缓存，关联线程 cover <cover.1775065312.git.tim.c.chen@linux.intel.com>）*。

- 12-11 线程中 Jirka 追踪进展、Tim Chen 表示正在整理合并 footprint estimation 修复的新系列；无 NAK。
- 2026-12-16（今天）：Qais Yousef 在 Patch v4 17/22 线程回复，提出完全不同的用户空间 opt-in 方向（schedqos cookie/config），问 Tim/Chen 是否做内核 plumbing；本日 Tim/Chen/Peter 未回复。

## Maintainer 意见与讨论焦点
- **Qais Yousef（schedqos 提案者）**：直接表示不喜欢 heuristic based approach，认为应由用户空间 opt-in 决定哪些任务需要 cache-aware；提出 schedqos 配置接口并问 Tim Chen/Chen Yu 是否愿意做内核 plumbing，将标注委托给用户空间。
- **Tim Chen / Chen Yu**：本日未在缓存中回应 Qais 的开放问题。
- **Peter Zijlstra**：此前对 RSS 作 permit-side 上界的意见仍未闭合；今日无直接回复。
- 方向性分歧明显（内核启发式 vs 用户空间显式标注），无正式 NAK。

## 合入评估
*likelihood=low*。虽然此前 Red Hat 复测确认 RSS 门控 + fault accumulation 可消除回归，但本日出现路线级异议：Qais 主张用户空间 opt-in 替代内核启发式，作者侧 Tim/Chen 尚未回应，设计方向未定。*blocking_issues*：① cache-aware 策略方向未定（内核启发式 vs 用户空间 opt-in 标注）；② Qais 的 schedqos 需要内核通用接口/plugin patch（基于其 schedqos 提案），尚未实现；③ Tim/Chen 是否接受委托用户空间未回应；④ Peter 对启发式/RSS bound 的意见仍未闭合。*next_action*：Tim Chen/Chen Yu 与 Qais 就策略方向达成一致，明确内核启发式与用户空间标注的分工，再推进新系列。

## 效果评估
本日无新 benchmark 数据。Qais 的 schedqos 方案仅展示配置示例与工作流，未提供性能数字；前人 Red Hat 的 NAS MG D/C 与 VM 用例测试数据仍为既有结果，不能直接支持用户空间标注方案。

## 我可以参与的点
- **discussion**：在列表回应 Qais 的 schedqos 方案，比较内核启发式（RSS/footprint 门控）与用户空间 opt-in 标注在自动性、可调性和维护成本上的取舍。
- **review**：若 Qais 落地内核 schedqos plugin，审阅 cookie 传递与 cache group 归属/释放路径。
- **testing**：在多 LLC 平台上对用户空间标注方案（nginx/postgres 示例）做原型测试并回报数据。

## 参考链接
- Qais Yousef 今日回复: https://lore.kernel.org/all/ayHxcSaHvbidlrj8@aerith/
- 关联系列 cover: https://lore.kernel.org/all/cover.1775065312.git.tim.c.chen@linux.intel.com/
