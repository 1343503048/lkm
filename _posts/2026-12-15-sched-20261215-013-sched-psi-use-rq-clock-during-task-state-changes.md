---
id: sched-20261215-013
date: '2026-12-15'
subject: 'sched: psi: use rq_clock() during task state changes'
subsystem: sched
type: feature
status: stalled
severity: none
thread_root_msgid: <20260114154317.1815429-1-hannes@cmpxchg.org>
lore_url: https://lore.kernel.org/all/20260114154317.1815429-1-hannes@cmpxchg.org/
authors:
- Johannes Weiner
maintainers_involved: []
current_version: v1
patch_series:
- version: v1
  msgid: <20260114154317.1815429-2-hannes@cmpxchg.org>
  date: '2026-01-14'
  summary: resend 2/2：在 psi_task_change()/psi_task_switch() 中用 rq_clock() 替代 cpu_clock()；patch
    1/2 内容未在本日缓存获取到
  review_outcome: 2026-02-02 Peter Zijlstra 与该系列有过回复（内容未在本日缓存获取到）；2026-12-15 Chris
    Down 追问是否复推并给出 2662 ns vs 2776 ns 对比
upstream_commit: null
fixes_commit: null
merged_branch: null
merge_assessment:
  likelihood: low
  blocking_issues:
  - 缺维护者（Johannes/Peter）对复推的明确意愿
  - 系列过旧需 rebase 到当前主线（rq_clock 语义与 PSI 已演进）
  - 原 patch 1/2 与 2026-02 review 结论未在本日缓存获取到
  - psi_task_change() 无 rq lock 调用点读 rq_clock 的可靠性需审计
  - 收益数据仅单机 pipe 微基准（2662 vs 2776 ns）
  next_action: 等待原作者或维护者回应 Chris Down 的追问；若复推需 rebase、补 patch 1/2 并重新测多场景收益与 rq_clock
    正确性
contribution_opportunities:
- kind: testing
  description: 当前主干复现 rq_clock() 替换，在 pipe/schbench/上下文切换与压力触发 PSI 负载下测开销并回帖
- kind: review
  description: 审计 psi_task_change/psi_task_switch 调用点是否持 rq lock/rq clock 已更新，及与 cpu_clock
    基准差异对 PSI 窗口精度影响
- kind: discussion
  description: 回应 revival 询问，汇总历史 review 结论与复推成本，讨论是否由新作者重发
- kind: new_patch
  description: 若方向可行，基于当前主干重写最小版本 RFC 并致谢原作者
generated_at: '2026-12-15T23:59:00+08:00'
source_email_count: 1
related_articles: []
tags:
- psi
- perf
title: 'sched: psi: use rq_clock() during task state changes'
layout: article
---

## TL;DR

这是一个 2026-01-14 发出后长期没有进展的 PSI 优化补丁系列（`[PATCH resend 2/2]`，2 补丁）：把 `psi_task_change()`/`psi_task_switch()` 里读取的 `cpu_clock()` 换成 `rq_clock()`，以降低每次任务状态变化与上下文切换的时钟读取开销。今天 Chris Down 在列表中追问「Any plan to revive this one?」，并给出新数据：在完成另一 PSI 优化系列（<a class="article-ref" href="/lkm/2026/12/15/sched-20261215-012-sched-psi-save-irq-accounting-a-trip-to-the-clock.html">sched-20261215-012</a>）时发现时钟读取是其剩余最大开销项，其测试中 `psi_task_change()`/`psi_task_switch()` 用 `rq_clock()` 的 pipe 往返为 2662 ns、用 `cpu_clock()` 为 2776 ns。目前无人回应是否复推，维护者态度与 patch 1/2 内容未在本日缓存中获取到，价值在于作为「可复推的历史补丁」记录。

## 背景与问题

PSI（Pressure Stall Information）的任务状态变化路径（`psi_task_change()`）与上下文切换路径（`psi_task_switch()`）需要记录状态切换时间，当前使用 `cpu_clock()` 读取时钟。每次任务状态变化与调度切换都涉及时钟读取，开销可观；改用 `rq_clock()` 可利用 rq 已维护的时钟（在持 rq lock 的路径上）避免额外高精度时钟读取。

Chris Down 今天引用的背景：他在推进另一组 PSI 热路径优化（`sched/psi: Save IRQ accounting a trip to the clock` 系列，<a class="article-ref" href="/lkm/2026/12/15/sched-20261215-012-sched-psi-save-irq-accounting-a-trip-to-the-clock.html">sched-20261215-012</a>）时发现时钟读取是该路径剩余的最大单项开销，因此重提这个 2026 年 1 月的老系列。本日缓存中只有 Chris Down 的追问邮件（`Re: [PATCH resend 2/2] ...`，回复 Johannes Weiner 的消息），不含原始补丁正文、cover、patch 1/2 与当时 review 的详细内容。

## 技术方案

据补丁标题与 Chris Down 今天的描述，方案是在 `psi_task_change()` 与 `psi_task_switch()` 中用 `rq_clock()` 替代 `cpu_clock()`；系列共 2 补丁（`[PATCH resend 2/2]` 指第 2/2 枚），patch 1/2 的主题/改动未在本日缓存中获取到。若 `rq_clock()` 依赖 rq lock 或 rq 时钟已更新（如需要 `update_rq_clock()`/锁上下文），则需要确认这些路径（任务阻塞/唤醒、调度切换、cgroup、schbench 等）的调用上下文是否满足——这是该方案的主要技术风险点，但本日缓存无原补丁注释可核对。

作者（原始系列发送者，msgid 与 reply 引用显示为 hannes@cmpxchg.org 的 Johannes Weiner）在 2026-01-14 发出 resend 2/2；随后 2026-02-02 Peter Zijlstra 曾在该线程回复（`<20260202204137.GK1395266@noisy.programming.kicks-ass.net>`），内容未在本日缓存中获取到。

## 版本演进与当前进展

*current_version: 未获取到（原系列为 2026-01-14 的 resend 2/2，无更新版本）*。

- 原始版本：2026-01-14 resend 2/2（references 含 `<20260114154317.1815429-1-hannes@cmpxchg.org>` 与 `<20260114154317.1815429-2-hannes@cmpxchg.org>`），发送者 Johannes Weiner。
- 讨论：2026-02-02 Peter Zijlstra 回复（内容未获取到）；Johannes 随后回复（`<aYIjpyQCkkxxJZ0s@cmpxchg.org>`，内容未在本日缓存获取到）。
- **2026-12-15（今天）**：Chris Down 回复 Johannes 2026 年的邮件追问「Any plan to revive this one?」，并给出 `rq_clock()` vs `cpu_clock()` 的 pipe 往返测试：**2662 ns vs 2776 ns**（在完成 <a class="article-ref" href="/lkm/2026/12/15/sched-20261215-012-sched-psi-save-irq-accounting-a-trip-to-the-clock.html">sched-20261215-012</a> 系列时观察到时钟读取是剩余最大开销项），附链接指向其新 PSI 系列 cover。无人回复，无新版本。

## Maintainer 意见与讨论焦点

- **本日缓存无维护者回复**；近期仅 Chris Down（PSI 活跃贡献者）追问是否复推。
- **历史上**：2026-02-02 Peter Zijlstra 曾回复此系列，Johannes 也回复过（`aYIjpyQCkkxxJZ0s@cmpxchg.org`），但两封邮件正文均未在本日缓存中获取到，无法判断当时是接受、要求修改还是搁置。
- **争议与未解决点**：① 系列已停滞约 11 个月，是否值得复推、由谁复推（原作者 Johannes 还是 Chris Down 等）未明确；② `rq_clock()` 在各调用上下文（无 rq lock、`psi_task_switch()` 的切换路径、nohz 或无 tick 场景）是否时钟已更新、`rq_clock()` 与 `cpu_clock()` 语义差异（如是否需 `update_rq_clock()`、是否可接受稍陈旧的 rq clock）未在缓存中获取到历史结论；③ 原 2026-01 版本的 patch 1/2 内容与当时 review 意见缺失。

## 合入评估

*likelihood=low*。系列停在 2026-01，今日只是 Chris Down 的一句 revival 询问，还没有作者/维护者的复推表态或新版本；且本日缓存缺失 patch 1/2、原始 cover 与 Peter/Johannes 的历史回复内容，无法确认技术细节与阻塞点。若仅从 Chris Down 的新数据（2662 ns vs 2776 ns，约 4% 的 pipe 往返改进）看，收益有限但该路径在大规模任务切换负载下可能累积。

*blocking_issues*：① 缺维护者（Johannes/Peter）对复推的明确意愿；② 系列过旧需 rebase 到当前主线（rq_clock 语义与 PSI 已演进）；③ 原 patch 1/2 内容与 2026-02 的 review 结论未在本日缓存中获取到，无法确认当时是否已有反对/要求；④ `rq_clock()` 在无 rq lock 的 `psi_task_change()` 调用点是否可靠需要代码审计；⑤ 收益数据仅单机 pipe 微基准（2662 vs 2776 ns）。*next_action*：等待原作者 Johannes Weiner 或维护者回应 Chris Down 的追问；若复推，需 rebase、补齐 patch 1/2 并重新测多场景（pipe、schbench、上下文切换密集负载）的收益与 `rq_clock()` 正确性论证。

## 效果评估

- 今天 Chris Down 的数据：其测试中 `psi_task_change()`/`psi_task_switch()` 使用 `rq_clock()` 时 pipe 往返 **2662 ns**，使用 `cpu_clock()` 时为 **2776 ns**（约 4.1% 降低）；该测试场景与其新 PSI 系列相同（两任务经 pipe 往返），是作者主观实测、非维护者验证。
- 原 2026-01 系列的测试数据与性能影响未在本日缓存中获取到；无其它 benchmark。

## 我可以参与的点

- **testing**：在当前主线（或 tip/sched/core）上复现该改动（`psi_task_change()`/`psi_task_switch()` 的 `cpu_clock()` → `rq_clock()`），在 pipe 往返、schbench、上下文切换与压力触发 PSI 的负载下测吞吐/延迟与 `perf stat` 时钟读取开销，并把结果回帖到该线程。
- **review**：审计所有 `psi_task_change()`/`psi_task_switch()` 调用点的上下文：是否持 rq lock、rq clock 是否已在路径上 `update_rq_clock()`、无 rq lock 路径（如 cgroup、wakeup）能否安全读 rq_clock，以及 `rq_clock()` 与 `cpu_clock()` 的时间基准差异是否影响 PSI 窗口/trigger 精度。
- **discussion**：在列表回应 Chris Down 的 revival 询问，汇总原 2026-02 线程结论（需有历史缓存/列表可查）与复推成本；若原作者无意复推，讨论是否由测试者/贡献者重新以新系列发出（reference 原补丁并致谢原作者）。
- **new_patch**：若确认方向可行，可基于当前主干重写一个最小版本（并带上原 `Suggested-by`/原作者），只做 `rq_clock()` 替换与注释说明，发新 RFC 征求 Johannes/Peter 意见。

## 参考链接

- 原 patch 2/2（resend）: https://lore.kernel.org/all/20260114154317.1815429-2-hannes@cmpxchg.org/
- 原系列 patch 1/2: https://lore.kernel.org/all/20260114154317.1815429-1-hannes@cmpxchg.org/
- Peter 2026-02-02 回复（内容未在本日缓存获取到）: https://lore.kernel.org/all/20260202204137.GK1395266@noisy.programming.kicks-ass.net/
- Johannes 回复（内容未在本日缓存获取到）: https://lore.kernel.org/all/aYIjpyQCkkxxJZ0s@cmpxchg.org/
- Chris Down 今日追问: https://lore.kernel.org/all/ayBYAWTEGclPxFtM@chrisdown.name/
- 关联的新 PSI 系列 cover: https://lore.kernel.org/all/cover.1797236338.git.chris@chrisdown.name/
- tip-bot commit / stable backport: 未获取到
