# sched_ext: Attach fair_server before tasks fall back to fair on disable

## TL;DR

Hang Zhengyang 的 sched_ext/for-7.4-fixes 系列 1/2 修 scheduler disable 时 fair_server 挂载时机：disable 过程中任务回落到 fair 类之前若未先 attach `fair_server`，一个忙碌的 RT 任务可能饿死这些回落到 fair 的任务，甚至卡住 disable 本身。Tejun Heo 当日 Applied 到 `sched_ext/for-7.4-fixes`，该补丁并成为当日 `[GIT PULL] sched_ext: Fixes for v7.4-rc4` 的顶部 commit（`97e1c7d467d07734f8f5c8c64730e1f7c415bd46`）。

## 背景与问题

从 Tejun 的 v7.4-rc4 pull 说明可知：sched_ext scheduler 的 disable 路径中，任务从 sched_ext 回落到 fair 类时，`fair_server`（fair 类的 deadline server）需要先就绪；否则若 CPU 上有 RT 类任务持续占用，新回落到 fair 的任务会得不到运行机会，disable 流程被拖住甚至停滞。同系列 2/2（`sched_ext: Start ext_server on every enqueue`）处理的是另一方向（ext_server 启动时机），但已被 Tejun 认为方案不足并另发补丁替代（见另一篇 `sched_ext: Start ext_server on every enqueue`）。

## 技术方案

补丁 diff 正文未在当日缓存中；从标题与 pull 摘要可知：在 disable 流程中提前 attach `fair_server`（在任务真正回落到 fair 类之前挂载），确保回落任务能被 fair_server 调度，不被 RT 任务永久饿住，从而让 disable 顺利完成。与补丁 2/2 一起共 2 枚发到 sched_ext/for-7.4-fixes 分支。

## 版本演进与当前进展

*current_version: v1（2026-11-23，`<20261123-scx-dlsrv-v1-1-87c342d8246e@gmail.com>`，系列 1/2）*。当日（11-25）Tejun 回复「Applied to sched_ext/for-7.4-fixes」；随后 17:40 的 `[GIT PULL] sched_ext: Fixes for v7.4-rc4` 将本补丁列为顶部 commit（`97e1c7d467d07734f8f5c8c64730e1f7c415bd46`）。

## Maintainer 意见与讨论焦点

- **Tejun Heo（sched_ext 维护者）**：直接 Applied 到 `sched_ext/for-7.4-fixes`，无异议；并在 pull request 说明中把「enable/disable 与任务换类竞速」列为本次修复重点之一。无 NAK，无其他争论。

## 合入评估

*likelihood=high*。补丁已被维护者应用进 `sched_ext/for-7.4-fixes`，并作为 v7.4-rc4 fixes pull 的顶部 commit 提交给 Linus。*blocking_issues*：无；等待 Linus 收取 v7.4-rc4 pull。*next_action*：跟踪该 pull 合入与 stable 回合（若相关）。

## 效果评估

暂无性能数据；属正确性修复，避免 disable 时回落 fair 的任务被 RT 任务饿死、disable 卡住。邮件中未给出具体测试日志。

## 我可以参与的点

当前阶段暂无明显参与空间：补丁已进 for-7.4-fixes 并随 pull 提交，等待主线合入；可在 v7.4-rc4 上验证 RT hog + sched_ext disable 场景不再 stall，作为回归确认。

## 参考链接

- 系列 cover: https://lore.kernel.org/all/20261123-scx-dlsrv-v1-0-87c342d8246e@gmail.com/
- 1/2 补丁: https://lore.kernel.org/all/20261123-scx-dlsrv-v1-1-87c342d8246e@gmail.com/
- Tejun Applied: https://lore.kernel.org/all/53d9cc0246e20e98bce12beade9c019b@kernel.org/
- GIT PULL: https://lore.kernel.org/all/64abac4b00009285ade1874468a34990@kernel.org/

---
id: sched-20261125-017
date: '2026-11-25'
subject: "sched_ext: Attach fair_server before tasks fall back to fair on disable"
subsystem: sched
type: fix
status: merged_tip
severity: medium
thread_root_msgid: "<20261123-scx-dlsrv-v1-0-87c342d8246e@gmail.com>"
lore_url: "https://lore.kernel.org/all/20261123-scx-dlsrv-v1-1-87c342d8246e@gmail.com/"
authors: [Hang Zhengyang]
maintainers_involved: [Tejun Heo]
current_version: v1
patch_series:
  - version: v1
    msgid: "<20261123-scx-dlsrv-v1-1-87c342d8246e@gmail.com>"
    date: '2026-11-23'
    summary: "disable 时在任务回落 fair 前先 attach fair_server，避免被 RT 任务饿死"
    review_outcome: "Tejun Applied 到 sched_ext/for-7.4-fixes，成为 v7.4-rc4 pull 顶部 commit"
upstream_commit: "97e1c7d467d07734f8f5c8c64730e1f7c415bd46"
fixes_commit: null
merged_branch: "sched_ext/for-7.4-fixes"
merge_assessment:
  likelihood: high
  blocking_issues: []
  next_action: "等待 Linus 收取 v7.4-rc4 fixes pull"
contribution_opportunities: []
generated_at: "2026-11-26T00:30:00+08:00"
source_email_count: 1
related_articles: []
tags: [sched_ext]
---
