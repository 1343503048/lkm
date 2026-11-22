# [GIT PULL] scheduler fixes

## TL;DR

Ingo Molnar 向 Linus 发 sched/urgent 修复 pull request（tip 树 `sched-urgent-2026-11-22`，顶部 commit 342fe98c34311969950fa58a840fd0b95a16c9dd），含四枚此前各自补丁系列已过 review 的正确性修复：cfs_rq::idle 处理重构（Peter Zijlstra）、delayed task 瞬时重复记账（K Prateek Nayak）、cgroup 更新锁上提修 sched-ext 分歧（Michal Blaszczyk）。四枚修复均已有独立文章（sched-20261118 系列）。当日缓存未见 Linus 合并回帖。

## 背景与问题

合入窗口期 Ingo 汇总 sched/urgent 分支的四枚修复发 pull。四枚修复均为此前独立补丁系列里已过 review 的正确性修复（分别对应 sched/fair、sched_ext/cgroup 子系统），其背景与合入过程散见于各自系列的历史文章。

## 技术方案

本轮无新代码，为 sched/urgent 四修复的合入确认 pull。具体组成：

- Peter Zijlstra（2 枚）：`sched/fair: Use guard in sched_group_set_idle()`；`sched/fair: Make cfs_rq::idle the sum of ancestor tg::idle`。
- K Prateek Nayak（1 枚）：`sched/fair: Avoid transient double accounting for delayed tasks`。
- Michal Blaszczyk（1 枚）：`sched: Lift cgroup update locking to core to prevent CFS/SCX divergence`。

diffstat：4 文件 +125/-96（core.c / debug.c / fair.c / sched.h）。

## 版本演进与当前进展

*current_version: null（GIT PULL，无版本化补丁）*。当日进展：四修复由 Ingo 发 pull，等待 Linus 收取。

## Maintainer 意见与讨论焦点

无争议。四修复均已过 review，Ingo 作为维护者汇总收取并向 Linus 发 pull。无 NAK。

## 合入评估

*likelihood=high*。四修复已进 tip/sched/urgent 并被 Ingo 发 pull；当日缓存未见 pr-tracker-bot 合并确认。*blocking_issues*：等待 Linus 收取。*next_action*：关注 Linus 合入与四修复各自的 stable 回合。

## 效果评估

无量化数据，属正确性修复集（idle 记账、delayed task 重复记账、cgroup 更新锁分歧）。

## 我可以参与的点

- **new_patch**：评估将其中修复回合到 OLK-6.6 等旧分支的可行性（如 cfs_rq::idle 重构涉及 proxy/EEVDF 上下文差异，回合时需核对路径同构性并引用 OLK-6.6 对应 commit）。
- **testing**：在 v7.4 或 stable 上回归 cfs_rq::idle 记账与 delayed task 记账路径。

## 参考链接

- lore thread: https://lore.kernel.org/all/awLLjKQ1IUKuQ3eb@gmail.com/

---
id: sched-20261122-008
date: '2026-11-22'
subject: "[GIT PULL] scheduler fixes"
subsystem: sched
type: fix
status: merged_tip
severity: high
thread_root_msgid: "<awLLjKQ1IUKuQ3eb@gmail.com>"
lore_url: "https://lore.kernel.org/all/awLLjKQ1IUKuQ3eb@gmail.com/"
authors: [Ingo Molnar]
maintainers_involved: [Ingo Molnar]
current_version: null
patch_series: []
upstream_commit: "342fe98c34311969950fa58a840fd0b95a16c9dd"
fixes_commit: null
merged_branch: "sched-urgent-2026-11-22"
merge_assessment:
  likelihood: high
  blocking_issues:
    - "当日缓存未见 pr-tracker-bot 合并确认"
  next_action: "等待 Linus 合入，关注四修复各自的 stable 回合"
contribution_opportunities:
  - kind: new_patch
    description: "评估回合到 OLK-6.6 等旧分支的可行性并核对路径同构性"
  - kind: testing
    description: "在 v7.4/stable 上回归 cfs_rq::idle 与 delayed task 记账路径"
generated_at: "2026-11-23T01:00:00+08:00"
source_email_count: 1
related_articles: []
tags: [cfs, load_balance, cgroup, sched_ext]
---