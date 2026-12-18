---
id: sched-20261216-009
date: '2026-12-16'
subject: 'sched/psi: Inline psi_group_change()'
subsystem: sched
type: feature
status: stalled
severity: none
thread_root_msgid: <cover.1797236338.git.chris@chrisdown.name>
lore_url: https://lore.kernel.org/all/cover.1797236338.git.chris@chrisdown.name/
authors:
- Chris Down
maintainers_involved:
- Johannes Weiner
current_version: v1
patch_series:
- version: v1
  msgid: <cover.1797236338.git.chris@chrisdown.name>
  date: '2026-12-14'
  summary: 3 补丁系列 patch 3/3：内联 psi_group_change() 降低唤醒/切换热路径调用开销
  review_outcome: Johannes Weiner 质疑基准；Chris 补 256K L1i 冲刷测试仍见收益但承认合成，拟先收 1-2 并暂 drop
    patch 3
upstream_commit: null
fixes_commit: null
merged_branch: null
merge_assessment:
  likelihood: low
  blocking_issues:
  - patch 3 缺真实 web workload 收益数据，仅有合成 microbenchmark
  - L1i/代码布局影响未完全排除，patches 1-2 与 patch 3 的拆分需确认
  next_action: 作者提供 web workload 数据后再评估 patch 3；维护者可先行收取 patches 1-2
contribution_opportunities:
- kind: testing
  description: 在真实 web/服务负载上 benchmark psi_group_change() 内联收益并覆盖代码布局影响
- kind: review
  description: 审 patches 1-2 与 patch 3 拆分及替代优化方案
- kind: discussion
  description: 补充真实负载数据，帮助决定 patch 3 去留
generated_at: '2026-12-16T23:59:00+08:00'
source_email_count: 1
related_articles: []
tags:
- psi
- perf
title: 'sched/psi: Inline psi_group_change()'
layout: article
---

## TL;DR
Chris Down 的 3 补丁系列 patch 3/3 尝试把 `psi_group_change()` 内联，以降低唤醒/切换热路径的函数调用开销。Johannes Weiner 质疑原测试不能代表真实场景（未覆盖 L1i eviction 等效应）；Chris 补测在每个任务交接前执行 256K 其他代码冲刷 L1i 后仍看到收益（1621 ns→1550 ns/handoff；无额外代码时对照 1418 ns→1372 ns），但承认仍是合成测试，表示当前可先合入 patches 1-2、暂 drop patch 3，待拿到 web workload 数据再评估。

## 背景与问题
`psi_group_change()` 位于 PSI 记账与任务切换/唤醒相关路径，patch 3/3 通过内联尝试削减调用开销。但评审担心这种微优化的收益可能被代码布局/L1 指令缓存（L1i）效应干扰，需要更接近真实负载的数据来证明收益；作者原测试没有真正制造 L1i 驱逐场景。

## 技术方案
patch 3/3 将 `psi_group_change()` 内联（inline），减少热路径函数调用开销；同系列还有 patches 1-2（具体内容本日缓存未展开）。为回应 Johannes 的质疑，Chris Down 在 v1 后补充了一项 L1i 干扰测试：每个任务在交接前先执行 256K 其他代码以驱逐 L1i，只计时 wakeup 和 switch，结果如下：
- 有额外 256K 代码冲刷 L1i：handoff 1621 ns → 1550 ns；
- 无额外代码对照组：1418 ns → 1372 ns。
作者明确这仍是合成测试，决定去拿 web workload 数据；当前建议 patches 1-2 先行、patch 3 暂时 drop。

## 版本演进与当前进展
*current_version: v1（2026-12-14，<cover.1797236338.git.chris@chrisdown.name>）*。

- v1（3 补丁系列）发出后，Johannes Weiner 对 patch 3 的测试方法提出质疑（原测试不测 L1i eviction）。
- 2026-12-16（今天）：Chris Down 补充 L1i 干扰测试数据，承认仍是合成测试，提出先收 patches 1-2、drop patch 3，待 web workload 数据再决定 patch 3 去留。

## Maintainer 意见与讨论焦点
- **Johannes Weiner（PSI 维护者）**：质疑 patch 3 的 benchmark 代表性，指出原测试没有真正测试 L1i eviction，建议用更真实负载验证。
- **Chris Down（作者）**：认可质疑，补充 256K 冲刷 L1i 的测试仍见收益，但坦承合成；主动提出当前先合 patches 1-2、去掉 patch 3，并承诺补 web workload 数据。
- 无明确 NAK；patch 3 被作者暂时搁置。

## 合入评估
*likelihood=low*（针对 patch 3；patches 1-2 可另行推进）。*blocking_issues*：① patch 3 缺真实 web workload 收益数据，当前仅有合成 microbenchmark；② L1i/代码布局效应对收益的影响尚未完全排除；③ patches 1-2 与 patch 3 的依赖/拆分需确认。*next_action*：作者提供 web workload 数据后再评估 patch 3；维护者可先收取 patches 1-2。

## 效果评估
- 作者补充的 L1i 冲刷测试（合成）：有 256K 额外代码时 handoff 1621 ns → 1550 ns（约 −71 ns/handoff）；无额外代码对照组 1418 ns → 1372 ns（约 −46 ns/handoff）。
- 作者明确此为合成测试，尚不能代表真实 web workload；没有 web workload 的数字。

## 我可以参与的点
- **testing**：在真实 web/服务负载（含不同代码布局、开启/关闭 L1i 压力）上 benchmark 内联 psi_group_change() 的收益与代价。
- **review**：审 patches 1-2 与 patch 3 的拆分，评估是否有其他降低热路径开销的方式。
- **discussion**：在列表补充真实负载数据，帮助决定 patch 3 是最终丢弃还是重提。

## 参考链接
- 系列 cover: https://lore.kernel.org/all/cover.1797236338.git.chris@chrisdown.name/
- patch 3/3: https://lore.kernel.org/all/f5ba3a23fceb81df08a3fad2db5ab987cfd96e48.1797236338.git.chris@chrisdown.name/
- Chris Down 今日回复: https://lore.kernel.org/all/ayGMNpuVb3sA8jfP@chrisdown.name/
