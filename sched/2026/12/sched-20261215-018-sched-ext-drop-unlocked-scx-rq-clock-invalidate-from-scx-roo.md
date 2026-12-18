# sched_ext: Drop unlocked scx_rq_clock_invalidate() from scx_root_disable()

## TL;DR

这是一个面向 **6.18.y stable** 的 sched_ext 回补补丁（`[PATCH 6.18.y]`）：从 `scx_root_disable()` 中去掉未持 rq lock 的 `scx_rq_clock_invalidate()` 调用——Sasha Levin 在回复中引用的补丁说明为「scx_root_disable() invalidates each rq's clock before taking the rq lock」。今天 Sasha Levin 回复 **「Queued for 6.18, thanks.」**，该回补已被接受进入 6.18 stable 队列。本日缓存只有 Sasha 这一封回复（补丁提交者姓名与完整补丁正文未在本日缓存中获取到，msgid 显示来自 `jpiecuch@google.com`）。属于小型 stable 修复，无需跟进 review。

## 背景与问题

`sched_ext` 的 `scx_root_disable()` 路径在禁用 BPF 调度器（root disable）时需要在 rq lock 保护下处理各 rq 的时钟状态；原 6.18 代码在拿 rq lock 之前就对每个 rq 的 clock 做 invalidate（未持锁的 `scx_rq_clock_invalidate()`），属于未加锁访问 rq 时钟的问题。6.18.y 回补补丁的主题为 `sched_ext: Drop unlocked scx_rq_clock_invalidate() from scx_root_disable()`，按 Sasha 引用的一句说明其目标是消除「在获得 rq lock 之前 invalidate 每个 rq 时钟」的做法。

本日缓存仅包含 Sasha Levin 对 `[PATCH 6.18.y]` 补丁邮件的回复，补丁正文、上游对应 commit、提交者姓名与版本历史均未在本日缓存中获取到（仅可从邮件头 `in_reply_to` 得到补丁 msgid `<20261214142726.3217537-1-jpiecuch@google.com>`）。

## 技术方案

据邮件标题与 Sasha 回复中的引用：该补丁从 `scx_root_disable()` 中删除未持 rq lock 时执行的 `scx_rq_clock_invalidate()`，使 rq 时钟的 invalidate 只在持有 rq lock 的正确位置/上下文中进行（具体改动位置与是否随后重新在锁内 invalidate，因补丁正文不在本日缓存中而无法确认）。补丁属 stable-only（[PATCH 6.18.y]）回补，提交者邮箱为 `jpiecuch@google.com`（姓名未在缓存中获取到）。

## 版本演进与当前进展

*current_version: unknown（6.18.y 回补，单补丁；完整补丁正文未在本日缓存中获取到）*。

- 补丁发出：2026-12-14（msgid `<20261214142726.3217537-1-jpiecuch@google.com>`，由 Sasha 回复的 `in_reply_to` 与 `references` 可得）。
- **2026-12-15（今天）**：Sasha Levin 回复「Queued for 6.18, thanks.」——回补被接受排入 6.18 stable 队列。
- 本日无其他讨论、无 v2。

## Maintainer 意见与讨论焦点

- **Sasha Levin（stable 维护者）**：今天唯一回复——引用补丁首句「scx_root_disable() invalidates each rq's clock before taking the rq lock.」并回复「Queued for 6.18, thanks.」，表示接受进入 6.18 队列，无进一步技术意见。
- **sched_ext 维护者**：本日缓存中无人回复（补丁是否已被上游 sched_ext 维护者 acked、对应上游 commit hash 均未获取到）。
- 无争议、无 NAK；讨论焦点仅在于这是一条纯 stable 回补路径，需等待 6.18.y 队列发布。

## 合入评估

*likelihood=high*。作为 6.18.y 回补，Sasha Levin 已明确回复「Queued for 6.18, thanks.」，即已被 stable 队列接受；补丁范围小（仅移除 `scx_root_disable()` 中未加锁的 clock invalidate）。当前只差 6.18.y 正式发布落地。

*blocking_issues*：无（Sasha 已 Queued for 6.18）；仅本日缓存未包含上游 commit hash、补丁提交者姓名与补丁正文，无法核对上游来源与具体代码改动。*next_action*：等待 6.18.y 队列发布后确认提交与回归测试；如需可对照上游对应 mainline commit（未获取到）。

## 效果评估

本日无性能或测试数据。该修复为锁正确性回补（避免未持 rq lock 时 invalidate rq clock），预期消除该路径上的未加锁访问风险；Sasha 的回复未附带测试结果，补丁正文中的说明（若含测试/复现）未在本日缓存中获取到。

## 我可以参与的点

- **testing**：在 6.18.y（加入该回补后）上跑 `tools/testing/selftests/sched/` 的 sched_ext 相关测试、加载/禁用 BPF 调度器（如 scx_simple/scx_central）与 CPU hotplug/CPU 频率切换压力，确认 `scx_root_disable()` 路径无 lockdep/rq clock 相关 warning，并回帖结果。
- **review**：核对 6.18.y 中 `scx_root_disable()` 与上游的差异——上游是否已有相同的锁内 invalidate 路径、是否遗漏其它未持锁的 `scx_rq_clock_invalidate()` 调用；若发现 6.12.y 也有同样问题可提供分析。
- **discussion**：如本日回复中关于上游对应 commit 的信息缺失，可在列表询问或补充该 6.18.y 回补对应的 mainline commit，便于 stable 用户核对。

## 参考链接

- 6.18.y patch（补丁 msgid）: https://lore.kernel.org/all/20261214142726.3217537-1-jpiecuch@google.com/
- Sasha Levin「Queued for 6.18」回复: https://lore.kernel.org/all/2026-12-14-1-daily-reply-0013@kernel.org/
- 上游 mainline commit: 未获取到
- tip-bot commit: 未获取到

---
id: sched-20261215-018
date: '2026-12-15'
subject: "sched_ext: Drop unlocked scx_rq_clock_invalidate() from scx_root_disable()"
subsystem: sched
type: fix
status: under_review
severity: medium
thread_root_msgid: "<20261214142726.3217537-1-jpiecuch@google.com>"
lore_url: "https://lore.kernel.org/all/20261214142726.3217537-1-jpiecuch@google.com/"
authors: []
maintainers_involved: [Sasha Levin]
current_version: unknown
patch_series:
  - version: v1
    msgid: "<20261214142726.3217537-1-jpiecuch@google.com>"
    date: '2026-12-14'
    summary: "6.18.y 回补：从 scx_root_disable() 去掉未持 rq lock 的 scx_rq_clock_invalidate() 调用；补丁正文未在本日缓存获取到"
    review_outcome: "Sasha Levin 回复 Queued for 6.18, thanks."
upstream_commit: null
fixes_commit: null
merged_branch: null
merge_assessment:
  likelihood: high
  blocking_issues: []
  next_action: "等待 6.18.y 队列发布后确认提交与回归测试"
contribution_opportunities:
  - kind: testing
    description: "6.18.y 上跑 sched_ext selftests、加载/禁用 BPF 调度器与 hotplug/频率切换压力，确认 scx_root_disable 路径无 lockdep/rq clock warning"
  - kind: review
    description: "核对 6.18.y 与上游 scx_root_disable 差异，检查是否遗漏其它未持锁 scx_rq_clock_invalidate 调用"
  - kind: discussion
    description: "补充该 6.18.y 回补对应的 mainline commit 信息便于用户核对"
generated_at: "2026-12-15T23:59:00+08:00"
source_email_count: 1
related_articles: []
tags: [sched_ext]
---
