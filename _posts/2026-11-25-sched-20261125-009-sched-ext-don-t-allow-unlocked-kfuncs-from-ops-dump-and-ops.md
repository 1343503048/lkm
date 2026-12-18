---
id: sched-20261125-009
date: '2026-11-25'
subject: 'sched_ext: Don''t allow unlocked kfuncs from ops.dump() and ops.init_cids()'
subsystem: sched
type: fix
status: merged_tip
severity: medium
thread_root_msgid: <20261123135343.4131146-1-jpiecuch@google.com>
lore_url: https://lore.kernel.org/all/20261123135343.4131146-1-jpiecuch@google.com/
authors:
- Kuba Piecuch
maintainers_involved:
- Tejun Heo
current_version: v1
patch_series:
- version: v1
  msgid: <20261123135343.4131146-1-jpiecuch@google.com>
  date: '2026-11-23'
  summary: 加载期拒绝从 ops.dump()/ops.init_cids() 调用需锁或会移动任务的 kfunc，并附 selftest
  review_outcome: 'Tejun Applied 1-2 到 sched_ext/for-7.4-fixes，1/2 补 Cc stable # v7.3+'
upstream_commit: null
fixes_commit: null
merged_branch: sched_ext/for-7.4-fixes
merge_assessment:
  likelihood: high
  blocking_issues: []
  next_action: '等待 v7.4-rc4 pull 合入主线并按 Cc stable # v7.3+ 回合'
contribution_opportunities: []
generated_at: '2026-11-26T00:07:00+08:00'
source_email_count: 1
related_articles: []
tags:
- sched_ext
title: 'sched_ext: Don''t allow unlocked kfuncs from ops.dump() and ops.init_cids()'
layout: article
---

## TL;DR

Kuba Piecuch 的两补丁修复禁止 BPF scheduler 从 `ops.dump()`（调试转储）与 `ops.init_cids()`（CPU ID 布局）回调里调用会移动任务的「需要持锁 rq」kfunc：这两类回调应运行在无 rq 锁的上下文，此前却可能调用移动任务的 kfunc。Tejun Heo 当日将 1-2 两枚 Applied 到 `sched_ext/for-7.4-fixes`，并给 1/2 加上 `Cc: stable@vger.kernel.org # v7.3+`；补丁已随 `[GIT PULL] sched_ext: Fixes for v7.4-rc4` 提交。

## 背景与问题

sched_ext 的 `ops.dump()` 用于错误退出时的调试信息输出，`ops.init_cids()` 用于 CPU ID 布局初始化；这两类回调执行时没有持任务的 rq 锁，语义上不应做调度状态变更。但此前 BPF scheduler 可以从这两个回调里调用需要 rq 锁、会移动任务的 kfunc（如移动任务/操作 DSQ 的接口），可能在不持锁的上下文错误地改动任务状态或破坏调度器内部不变量。该问题与同批修复中「BPF scheduler enable/disable 竞态」「private stacks JIT 支持」等一起在 sched_ext for-7.4-rc4 修复窗口中处理。

## 技术方案

从邮件与同日的 `[GIT PULL] sched_ext: Fixes for v7.4-rc4` 说明可知：补丁在加载期拒绝从 `ops.dump()` 和 `ops.init_cids()` 中调用此类需要锁/会移动任务的 kfunc（load-time rejection），并附带 selftest（`unlocked_kfunc` 系列，含 fail_dump/fail_init_cids 负例以及 unlocked_kfunc_cid）。具体 diff 未在当日缓存中；补丁 1/2 为拒绝逻辑，2/2 为测试。

## 版本演进与当前进展

*current_version: v1（2026-11-23，`<20261123135343.4131146-1-jpiecuch@google.com>`）*。当日进展：Tejun Heo 回复「Applied 1-2 to sched_ext/for-7.4-fixes with the following tag added to 1/2: Cc: stable@vger.kernel.org # v7.3+」；随后 17:40 的 `[GIT PULL] sched_ext: Fixes for v7.4-rc4`（`<64abac4b00009285ade1874468a34990@kernel.org>`）包含这两枚（以及 Kuba 的另外两枚 RCU/初始化修复）。

## Maintainer 意见与讨论焦点

- **Tejun Heo（sched_ext 维护者）**：直接 Applied 1-2 到 `sched_ext/for-7.4-fixes`，并为 1/2 补 `Cc: stable # v7.3+`，无异议、无 NAK。
- 当日缓存无其他评审意见；维护者已在 pull request 中说明「debug dump 和 CPU ID layout 回调可能调用移动任务的 kfunc，现已在加载时拒绝」。

## 合入评估

*likelihood=high*。补丁已被 sched_ext 维护者应用进 `sched_ext/for-7.4-fixes`（`merged_branch=sched_ext/for-7.4-fixes`），并纳入当日发给 Linus 的 v7.4-rc4 fixes pull（顶部 commit `97e1c7d467d07734f8f5c8c64730e1f7c415bd46`）。*blocking_issues*：无；等待 Linus 收取 pull 后进主线，并按 `Cc: stable # v7.3+` 回合 stable。*next_action*：跟踪 v7.4-rc4 pull 合入与 stable 回合。

## 效果评估

暂无性能数据；属加载期安全校验修复，防止 BPF scheduler 在无锁上下文中调用移动任务的 kfunc 导致状态破坏。当日缓存未给出测试日志（selftest 内容见 pull diffstat）。

## 我可以参与的点

当前阶段暂无明显参与空间：补丁已进 for-7.4-fixes 并随 pull 提交，等待合入主线与 stable；可关注 selftest `unlocked_kfunc*` 在旧 stable 内核回合时是否需适配。

## 参考链接

- 补丁线程: https://lore.kernel.org/all/20261123135343.4131146-1-jpiecuch@google.com/
- Tejun Applied 回复: https://lore.kernel.org/all/7cbc63295439a7a0aefd345e042c3d11@kernel.org/
- sched_ext v7.4-rc4 GIT PULL: https://lore.kernel.org/all/64abac4b00009285ade1874468a34990@kernel.org/
