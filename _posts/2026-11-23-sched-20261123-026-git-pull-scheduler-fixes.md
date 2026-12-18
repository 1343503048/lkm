---
id: sched-20261123-026
date: '2026-11-23'
subject: '[GIT PULL] scheduler fixes'
subsystem: sched
type: fix
status: merged_tip
severity: high
thread_root_msgid: <awLLjKQ1IUKuQ3eb@gmail.com>
lore_url: https://lore.kernel.org/all/awLLjKQ1IUKuQ3eb@gmail.com/
authors:
- Ingo Molnar
maintainers_involved:
- Ingo Molnar
current_version: null
patch_series: []
upstream_commit: 7aafce4af6537d2202301a0319a4150e8d97eade
fixes_commit: null
merged_branch: sched-urgent-2026-11-22
merge_assessment:
  likelihood: merged
  blocking_issues: []
  next_action: 关注四修复各自 stable 回合，并跟进 486c3d06b902 漏行回归修复
contribution_opportunities:
- kind: new_patch
  description: 评估回合到 OLK-6.6 等旧分支的可行性并核对路径同构性
- kind: testing
  description: 在 v7.4/stable 回归 cfs_rq::idle 与 delayed task 记账路径，验证漏行修复随 stable 回退
generated_at: '2026-11-24T09:00:00+08:00'
source_email_count: 1
related_articles:
- sched-20261122-008
tags:
- cfs
- load_balance
- cgroup
- sched_ext
title: '[GIT PULL] scheduler fixes'
layout: article
---

## TL;DR

本文为增量更新，完整脉络见下。

- <a class="article-ref" href="/lkm/2026/11/22/sched-20261122-008-git-pull-scheduler-fixes.html">sched-20261122-008</a>：Ingo Molnar 向 Linus 发 sched/urgent 修复 pull request（tip 树 `sched-urgent-2026-11-22`，顶部 commit 342fe98c34311969950fa58a840fd0b95a16c9dd），含四枚此前各自补丁系列已过 review 的正确性修复：cfs_rq::idle 处理重构（Peter Zijlstra）、delayed task 瞬时重复记账（K Prateek Nayak）、cgroup 更新锁上提修 sched-ext 分歧（Michal Blaszczyk）。四枚修复均已有独立文章（sched-20261118 系列）。当日缓存未见 Linus 合并回帖。
- <a class="article-ref" href="/lkm/2026/11/23/sched-20261123-026-git-pull-scheduler-fixes.html">sched-20261123-026</a>（今天）：**pull request 已被 Linus 合入**——pr-tracker-bot 回复：「The pull request you sent on Sun, 22 Nov 2026 12:01:32 +0100: has been merged into torvalds/linux.git: https://git.kernel.org/torvalds/c/7aafce4af6537d2202301a0319a4150e8d97eade」。四枚修复已进入主线；等待各自 stable 回合。

## 背景与问题

（承接 <a class="article-ref" href="/lkm/2026/11/22/sched-20261122-008-git-pull-scheduler-fixes.html">sched-20261122-008</a>）合入窗口期 Ingo 汇总 sched/urgent 分支的四枚修复发 pull。四枚修复均为此前独立补丁系列里已过 review 的正确性修复（分别对应 sched/fair、sched_ext/cgroup 子系统），其背景与合入过程散见于各自系列的历史文章。今日 pr-tracker-bot 确认 pull 已合并进 torvalds/linux.git，关闭了「等待 Linus 收取」这一状态。

## 技术方案

本轮无新代码，为 sched/urgent 四修复的合入确认（已由 pr-tracker-bot 确认进入主线 commit `7aafce4af6537d2202301a0319a4150e8d97eade`）。具体组成（承接）：

- Peter Zijlstra（2 枚）：`sched/fair: Use guard in sched_group_set_idle()`；`sched/fair: Make cfs_rq::idle the sum of ancestor tg::idle`。
- K Prateek Nayak（1 枚）：`sched/fair: Avoid transient double accounting for delayed tasks`。
- Michal Blaszczyk（1 枚）：`sched: Lift cgroup update locking to core to prevent CFS/SCX divergence`。

diffstat：4 文件 +125/-96（core.c / debug.c / fair.c / sched.h）。

补充：今日 `486c3d06b902`（即 K Prateek 的 delayed accounting commit）被 kernel test robot 发现在合入时丢失 `h_nr_runnable = 1;` 造成 stress-ng.switch 33.3% 回归（另有 Pixel6 功耗/ RK3576 频率问题），修复补丁已由 Lad Prabhakar 发出并有 Reviewed-by/Tested-by；此为该 pull 内容的后续追补，不影响本 pull 的合并确认。

## 版本演进与当前进展

*current_version: null（GIT PULL，无版本化补丁）*。

- **2026-11-22**：Ingo 发 pull（tip 顶部 `342fe98c34311969950fa58a840fd0b95a16c9dd`），含四枚修复。
- **2026-11-23（今天）**：pr-tracker-bot 确认已合入 torvalds/linux.git，merge commit `7aafce4af6537d2202301a0319a4150e8d97eade`。

## Maintainer 意见与讨论焦点

无争议。四修复此前均已过 review，Ingo 作为维护者汇总收取并向 Linus 发 pull，今日 Linus 已合入。无 NAK、无新分歧。

## 合入评估

*likelihood=merged*。pull request 已合并进 torvalds/linux.git（`7aafce4af6537d2202301a0319a4150e8d97eade`），四枚修复进入主线。*blocking_issues*：无。*next_action*：关注四修复各自的 stable 回合；另需跟进 `486c3d06b902` 的 `h_nr_runnable` 漏行回归修复（Lad Prabhakar 补丁）随 sched/urgent 收取并回合 stable。

## 效果评估

无量化数据，属正确性修复集（idle 记账、delayed task 重复记账、cgroup 更新锁分歧）。今日仅确认合并，无新 benchmark。

## 我可以参与的点

- **new_patch**：评估将其中修复回合到 OLK-6.6 等旧分支的可行性（如 cfs_rq::idle 重构涉及 proxy/EEVDF 上下文差异，回合时需核对路径同构性并引用 OLK-6.6 对应 commit）。
- **testing**：在 v7.4 或 stable 上回归 cfs_rq::idle 记账与 delayed task 记账路径；重点验证 `486c3d06b902` 的 `h_nr_runnable` 漏行回归修复是否随 stable 一并回退。

## 参考链接

- lore thread（pull 请求）: https://lore.kernel.org/all/awLLjKQ1IUKuQ3eb@gmail.com/
- pr-tracker-bot 合并确认: https://lore.kernel.org/all/179537214167.1494759.8219757241038056433.pr-tracker-bot@kernel.org/
