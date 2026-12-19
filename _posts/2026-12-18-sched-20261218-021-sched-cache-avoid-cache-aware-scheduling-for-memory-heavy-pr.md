---
id: sched-20261218-021
date: 2026-12-18
subject: 'sched/cache: Avoid cache-aware scheduling for memory-heavy processes'
subsystem: sched
type: fix
status: under_review
severity: medium
thread_root_msgid: <cover.1775065312.git.tim.c.chen@linux.intel.com>
lore_url: https://lore.kernel.org/all/ayTg3TEJpdnHFrcg@chenyu-dev/
authors:
- Chen Yu
- Tim Chen
maintainers_involved: []
current_version: v4
patch_series:
- version: v4
  msgid: <cover.1775065312.git.tim.c.chen@linux.intel.com>
  date: 2026-11-18
  summary: 22 补丁系列中的 17/22：RSS 门控 memory-heavy 进程退出聚合
  review_outcome: 修复主体拆入 0/6 系列获 Tested-by；接口路线（内核启发式 vs 用户标注）12-16 起由 Qais 与 Chen
    Yu 辩论中
upstream_commit: null
fixes_commit: null
merged_branch: null
merge_assessment:
  likelihood: medium
  blocking_issues:
  - 接口路线未收敛（Qais 未回复 PID 打组方案）
  - Peter 对接口设计的裁定缺席
  next_action: 等 Qais 回应与 Peter 表态；prctl 接口草案可能单独发 RFC
contribution_opportunities:
- kind: discussion
  description: 回应 schedqos 是否可去掉用户态 cookie、以 PID 对直接打组的接口设计问题
- kind: extend
  description: 做 perf c2c HITM 自动发现共享组或 DAMON 内核化路径的原型
generated_at: '2026-12-19T15:30:00'
source_email_count: 1
related_articles:
- sched-20261216-016
tags:
- cfs
- topology
title: 'sched/cache: Avoid cache-aware scheduling for memory-heavy processes'
layout: article
---

## TL;DR

本文为增量更新，完整脉络见下。

- <a class="article-ref" href="/lkm/2026/11/18/sched-20261118-018-sched-cache-avoid-cache-aware-scheduling-for-memory-hea.html">sched-20261118-018</a>：Chen Yu（Intel）在 cache-aware scheduling v4（22 补丁）系列中提出 patch 17/22：对 RSS 超过 LLC 容量的 memory-heavy 进程暂停 cache-aware 聚合（RSS/footprint 门控 + 迟滞）；Red Hat 复测确认修复 VM 用例 20% 打包收益回归，代价约 16s 启动延迟。
- sched-20261211：Jirka Hladky 汇总 11 月结论（NAS MG D +58%→+0.3%、MG C +28%→-0.2%）；Tim Chen 承诺合并系列（即 0/6 修复系列）。
- <a class="article-ref" href="/lkm/2026/12/16/sched-20261216-016-sched-cache-avoid-cache-aware-scheduling-for-memory-heavy-pr.html">sched-20261216-016</a>：**Qais Yousef 回应 Peter 的观点，明确反对内核启发式，主张用户空间 opt-in 标注数据局部性**：用户用 perf 找出应共享 LLC 的任务、经 schedqos 的 cookie/配置文件描述分组；询问 Tim/Chen 是否愿意做内核 plumbing。
- <a class="article-ref" href="/lkm/2026/12/18/sched-20261218-021-sched-cache-avoid-cache-aware-scheduling-for-memory-heavy-pr.html">sched-20261218-021</a>（今天）：**Chen Yu 长回复 Qais**——同意用户提示有价值（正在做的 prctl 接口就是该方向，`cache_aware_prctl_v2` 树提供通用 helper 供 schedqos 等不同用户态工具使用）；主张「内核策略 + 用户空间可选标注」并行（生产部署最好对租户透明）；提出内核已有天然 cookie（`struct sched_cache_group` 的地址，类似 core scheduling），schedqos 可以用 PID 对直接把两个任务并入同组（`prctl(PR_SCHED_CACHE, PR_SCHED_CACHE_SHARE_FROM, pid_dst, pid_src, PIDTYPE_PID)`），无需用户态自造 cookie；perf c2c 的 HITM 事件可识别同数据集的读者/写者，且 DAMON 的 access-aware monitoring 正在把 perf 事件搬进内核，CAS 也可借力。

## 背景与问题

memory-heavy 进程（RSS > LLC）参与 cache-aware 聚合会挤掉真正的数据共享组（NAS MG 回归的根源），patch 17/22 用 RSS 上界门控。但 Peter 对「RSS 作 permit-side 上界」持保留意见（见 12-16 文），Qais Yousef 则从用户空间视角主张完全 opt-in：内核不应该猜测哪些任务共享数据，应由管理员/工具标注。12-18 Chen Yu 的回复代表作者侧（Intel）对这一路线之争的正式回应。

## 技术方案

当日讨论的三个设计点（Chen Yu）：

1. **接口分层**：内核提供通用 helper（prctl/sched_setattr 级别），schedqos 等用户态工具都能用——「deploy without interfering with user space」与「explicit tagging」两种部署形态并存；对生产租户透明是硬需求（难以强制部署 admin-only binaries）。
2. **cookie 的归属**：用户态自造 cookie 需要内核再做「哪些任务同 cookie」的排序/搜索/绑定；而内核已为每任务动态分配 `struct sched_cache_group`，其地址天然是 cookie（与 core scheduling 同构）——schedqos 只需按 PID 对把任务并组，`prctl(PR_SCHED_CACHE, PR_SCHED_CACHE_SHARE_FROM, pid_dst, pid_src, PIDTYPE_PID)`（其树中 commit `5705f6d73b09` 已有实现）。
3. **数据共享发现**：perf c2c 的 HITM（同一 cache line 的写者/读者）可识别共享同数据集的任务并打同组标签；更长期地，DAMON 的 access-aware monitoring（LPC 2025 材料 + 正在开发的内核内 perf 事件路径）可能让 CAS 直接在内核内获得访问模式信息（作者表示在研究）。

## 版本演进与当前进展

*current_version: v4（22 补丁系列中 17/22；修复部分已拆入 0/6 系列）*

- 12-18：接口之争进入实质讨论（Chen Yu 的三点方案 vs Qais 的全 opt-in）；无新补丁版本。

## Maintainer 意见与讨论焦点

- **Qais Yousef**（12-16）：内核启发式不可靠，用户空间标注（schedqos cookie）+ 内核 plumbing。
- **Chen Yu**（12-18）：同意用户提示有价值，但反对「只留用户态标注」——生产透明部署、sched_cache_group 天然 cookie、perf c2c/DAMON 内核化三条论据；反问 schedqos 能否不引入用户态 cookie、直接以 PID 对打组。
- 未解决：Peter Zijlstra 对该接口设计的态度未出现（此前他对 RSS permit-side 上界有保留）；Qais 对「PID 对打组」方案尚未回复。

## 合入评估

*likelihood=medium*。修复主体（0/6 系列）已获 `Tested-by` 独立推进；本接口讨论属长期设计，走向（内核自动 vs 用户标注 vs 混合）未定。*blocking_issues*：接口路线未收敛（Qais 未回复）；Peter 的最终裁定缺席。*next_action*：等 Qais 对 PID 打组方案的回应与 Peter 的表态；prctl 接口草案（`cache_aware_prctl_v2`）可能单独发 RFC。*status=under_review*。

## 效果评估

当日无新数据（接口讨论）。既有数据：NAS MG D +58%→+0.3%、MG C +28%→-0.2%（RSS bound + within-sweep 累积，见 sched-20261211/011）；0/6 系列的最新全平台验证见 <a class="article-ref" href="/lkm/2026/12/18/sched-20261218-011-sched-cache-fixes-for-cache-aware-scheduling-scan-and-footpr.html">sched-20261218-011</a>。

## 我可以参与的点

- kind: discussion — Chen Yu 向 Qais 抛出的具体问题（「schedqos 能否不暴露 cookie、以 PID 对直接打组」）当前无人接；对用户态调度工具（schedqos）与内核 cookie 机制有经验的人可直接回复这场接口设计讨论。
- kind: extend — 「perf c2c HITM 自动发现共享组 + 打标签」的自动化管线（用户态先做）与 DAMON 内核化路径都是该系列列出的明确延伸方向，可做原型。

## 参考链接

- Chen Yu 的回复: https://lore.kernel.org/all/ayTg3TEJpdnHFrcg@chenyu-dev/
- Qais 12-16 的意见: 见 <a class="article-ref" href="/lkm/2026/12/16/sched-20261216-016-sched-cache-avoid-cache-aware-scheduling-for-memory-heavy-pr.html">sched-20261216-016</a>（IRT `<ayHxcSaHvbidlrj8@aerith>`）
- prctl 草案树: https://github.com/chen-yu-surf/linux/tree/cache_aware_prctl_v2
- prctl 示例 commit: https://github.com/chen-yu-surf/linux/commit/5705f6d73b0992a8eaa213c15e938e070fce5746
- DAMON access-aware: https://lore.kernel.org/damon/20260910171623.6638-1-ravis.opensrc@gmail.com/
- 相关旧文: <a class="article-ref" href="/lkm/2026/12/16/sched-20261216-016-sched-cache-avoid-cache-aware-scheduling-for-memory-heavy-pr.html">sched-20261216-016</a>、<a class="article-ref" href="/lkm/2026/12/18/sched-20261218-011-sched-cache-fixes-for-cache-aware-scheduling-scan-and-footpr.html">sched-20261218-011</a>
- tip-bot commit: 未获取到
