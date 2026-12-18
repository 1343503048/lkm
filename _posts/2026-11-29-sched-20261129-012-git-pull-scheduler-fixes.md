---
id: sched-20261129-012
date: '2026-11-29'
subject: '[GIT PULL] scheduler fixes'
subsystem: sched
type: fix
status: merged_tip
severity: high
thread_root_msgid: <awwwY8hActOg4A7U@gmail.com>
lore_url: https://lore.kernel.org/all/awwwY8hActOg4A7U@gmail.com/
authors:
- Ingo Molnar
maintainers_involved:
- Ingo Molnar
current_version: null
patch_series: []
upstream_commit: edf8ee40167473828c1ae20ab9c6442f2e66dded
fixes_commit: null
merged_branch: sched-urgent-2026-11-29
merge_assessment:
  likelihood: high
  blocking_issues:
  - 当日缓存未见 Linus 合并确认
  next_action: '关注 Linus 收取 sched-urgent-2026-11-29，跟踪各修复（含 Cc: stable）的 stable 回合'
contribution_opportunities:
- kind: testing
  description: 在 v7.4/stable 回归 cs_dl_server_test、cs_forceidle_test 与 h_nr_runnable/sched_domain_shared
    路径
- kind: new_patch
  description: 评估回合到 OLK-6.6 等旧分支的可行性并核对前置上下文同构性
- kind: review
  description: 核对 edf8ee40 的 __prio_less/__task_prio 新签名与 prio_less 调用点语义
generated_at: '2026-11-29T23:59:00+08:00'
source_email_count: 1
related_articles:
- sched-20261122-008
- sched-20261123-026
tags:
- deadline
- dl_server
- core_sched
- load_balance
- topology
- hyperthreading
title: '[GIT PULL] scheduler fixes'
layout: article
---

## TL;DR

本文为增量更新，完整脉络见下。

- <a class="article-ref" href="/lkm/2026/11/22/sched-20261122-008-git-pull-scheduler-fixes.html">sched-20261122-008</a>：Ingo Molnar 向 Linus 发 sched/urgent 修复 pull request（tip 树 `sched-urgent-2026-11-22`，顶部 commit 342fe98c34311969950fa58a840fd0b95a16c9dd），含四枚此前各自补丁系列已过 review 的正确性修复：cfs_rq::idle 处理重构（Peter Zijlstra）、delayed task 瞬时重复记账（K Prateek Nayak）、cgroup 更新锁上提修 sched-ext 分歧（Michal Blaszczyk）。四枚修复均已有独立文章（sched-20261118 系列）。当日缓存未见 Linus 合并回帖。
- <a class="article-ref" href="/lkm/2026/11/23/sched-20261123-026-git-pull-scheduler-fixes.html">sched-20261123-026</a>：**pull request 已被 Linus 合入**——pr-tracker-bot 回复：「The pull request you sent on Sun, 22 Nov 2026 12:01:32 +0100: has been merged into torvalds/linux.git: https://git.kernel.org/torvalds/c/7aafce4af6537d2202301a0319a4150e8d97eade」。四枚修复已进入主线；等待各自 stable 回合。
- <a class="article-ref" href="/lkm/2026/11/29/sched-20261129-012-git-pull-scheduler-fixes.html">sched-20261129-012</a>（今天）：Ingo Molnar 再发 `[GIT PULL] scheduler fixes`（tip 树 `sched-urgent-2026-11-29`，顶部 commit `edf8ee40167473828c1ae20ab9c6442f2e66dded`），含 9 枚修复/自测：Fernand Sieber 4 枚（DL server core-sched 两修复 + `cs_dl_server_test` + ranking 补丁）、Ibrahim Elshahed 2 枚（清 stale `rq->core_pick` + forced idle 时不走 idle fast path）、Fushuai Wang 1 枚（`sched_non_preferred_cpu_push_stop()` TOCTOU）、Breno Leitao 1 枚（`sched_domain_shared` 重复声明）、Lad Prabhakar 1 枚（`dequeue_hierarchy()` `h_nr_runnable` 泄漏）。diffstat：9 文件 +512/−25，新建 `cs_dl_server_test.c`（402 行）。当日缓存未见 Linus 合并确认；另有两封 tip-bot 通知：ranking 补丁以 `edf8ee40` 合入 `sched/urgent`，Ibrahim 的 `cs_forceidle_test` 以 `74ce3843` 合入 `sched/core`。

## 背景与问题

（承接 <a class="article-ref" href="/lkm/2026/11/22/sched-20261122-008-git-pull-scheduler-fixes.html">sched-20261122-008</a> / <a class="article-ref" href="/lkm/2026/11/23/sched-20261123-026-git-pull-scheduler-fixes.html">sched-20261123-026</a>）合入窗口期 Ingo 汇总 sched/urgent 分支的修复发 pull；上一轮 pull（`sched-urgent-2026-11-22`）已被 Linus 以 merge commit `7aafce4af6537d2202301a0319a4150e8d97eade` 合入主线。本轮 pull 汇集近日多个独立补丁系列的修复与自测，主要围绕 core scheduling 下的 DL server / forced idle 正确性与若干 sched 通用 bug：

- **core scheduling 下 DL server 饥饿系列**（Fernand Sieber）：此前几次合入后 ranking 补丁一度分在 sched/core 而 selftest 在 sched/urgent，导致 sched/urgent 上 selftest 8/8 失败；本日 ranking 以新 commit `edf8ee40` 合入 sched/urgent，本轮 pull 因此包含 Fernand 的 4 个提交。
- **core scheduling stale core_pick / forced idle**（Ibrahim Elshahed）：SM_IDLE fast path 下 `rq->core_pick` 残留与 forced-idle 记账指向已释放任务（UAF/oops），两枚修复合入 sched/urgent，selftest 在 sched/core。
- 其余为 `sched_non_preferred_cpu_push_stop()` 的 TOCTOU 修复、`sched_domain_shared` 重复声明修正、`dequeue_hierarchy()` 的 `h_nr_runnable` 泄漏修复。

## 技术方案

本轮无新代码，为 Ingo 向 Linus 发出的 `sched/urgent` 修复 pull。具体组成（邮件 27 原文）：

```
Breno Leitao (1):
      sched/topology: Don't claim sched_domain_shared twice on the same domain

Fernand Sieber (4):
      sched/deadline: Clear stale rq->dl_server when core-sched replaces a pick
      sched/deadline: Don't charge core-sched forced idle to the DL servers
      selftests/sched: Add a core-sched forced-idle DL server test
      sched/core: Rank DL server picks as deadline in the core-wide pick

Fushuai Wang (1):
      sched/core: Fix a TOCTOU bug in sched_non_preferred_cpu_push_stop()

Ibrahim Elshahed (2):
      sched/core: Clear a stale rq->core_pick after dequeue
      sched/core: Don't take the idle fast path while the core is forced idle

Lad Prabhakar (1):
      sched/fair: Fix h_nr_runnable leak in dequeue_hierarchy()
```

diffstat：

```
 kernel/sched/core.c                               |  94 +++--
 kernel/sched/fair.c                               |   2 +-
 kernel/sched/idle.c                               |   7 +
 kernel/sched/sched.h                              |  15 +
 kernel/sched/topology.c                           |   8 +-
 tools/testing/selftests/sched/.gitignore          |   1 +
 tools/testing/selftests/sched/Makefile            |   4 +-
 tools/testing/selftests/sched/config              |   4 +-
 tools/testing/selftests/sched/cs_dl_server_test.c | 402 ++++++++++++++++++++++
 9 files changed, 512 insertions(+), 25 deletions(-)
 create mode 100644 tools/testing/selftests/sched/cs_dl_server_test.c
```

pull 分支与顶部 commit：`git://git.kernel.org/pub/scm/linux/kernel/git/tip/tip.git sched-urgent-2026-11-29`，`edf8ee40167473828c1ae20ab9c6442f2e66dded`（即 `sched/core: Rank DL server picks as deadline in the core-wide pick`）。该 commit 正文说明：以 `rq_i->dl_server` 作为 sibling pick 经由的 DL server 重排优先级，`__prio_less()` 增加 `a_dl_server/b_dl_server` 参数，`prio_less()` 仍使用 `p->dl_server` 服务 core tree，`pick_next_task()` 用 `max_dl_server` 跟踪当前最大项；`Fixes: bd9bbc96e835`。另：Ibrahim 的 `selftests/sched: Add a test for stuck forced idle under core scheduling` 当日以 `74ce3843` 合入 `tip/sched/core`（不在本轮 sched/urgent pull 的 diffstat 内）。

## 版本演进与当前进展

*current_version: null（GIT PULL，无版本化补丁）*。

- 2026-11-22：Ingo 发上一轮 pull `sched-urgent-2026-11-22`（顶部 `342fe98c34311969950fa58a840fd0b95a16c9dd`，4 枚修复）。
- 2026-11-23：pr-tracker-bot 确认已合入 torvalds/linux.git，merge commit `7aafce4af6537d2202301a0319a4150e8d97eade`。
- 2026-11-29（今天）：Ingo 发新一轮 pull `sched-urgent-2026-11-29`（顶部 `edf8ee40`，9 枚修复/自测，+512/−25）；同日 tip-bot 通知 ranking 补丁进 sched/urgent、`cs_forceidle_test` 进 sched/core，Ingo 在 selftest 线程回 Fernand「I've done this, thanks Fernand!」。缓存未见 Linus 合并回帖。

## Maintainer 意见与讨论焦点

- **Ingo Molnar（sched 维护者）**：本轮 pull 的发送者，同时将 ranking 与 selftest 收入 tip 对应分支，并回复 Fernand 请求已照做；无争议记录。
- 上一轮 pull 已由 Linus 合入主线；本轮 pull 尚待 Linus 收取。缓存中无 NAK、无对 pull 内容的反对意见。
- 历史关注点（已由今日合入解决）：Fernand 指出 ranking 与 selftest 若分属 sched/urgent 与 sched/core 会导致 sched/urgent 上 selftest 失败；今日 ranking 已以 `edf8ee40` 进入 sched/urgent，并随本轮 pull 提交。

## 合入评估

*likelihood=high*。9 枚修复/自测均已过各自系列评审并进入 tip/sched/urgent，Ingo 已向 Linus 发 pull（顶部 `edf8ee40`）；仅差 Linus 收取。*blocking_issues*：等待 Linus 合入（当日缓存未见合并确认）。*next_action*：关注 Linus 是否收取 `sched-urgent-2026-11-29`，并跟踪各修复（尤其 DL server 与 core_pick 修复的 Cc: stable）的 stable 回合。

## 效果评估

无新增量化数据，属正确性修复集：core-sched 下 DL server 份额恢复至 4.0-5.2%（预留 5%）/forced-idle 记账正确、`rq->core_pick` UAF 与 oops 修复、`sched_non_preferred_cpu_push_stop()` TOCTOU 修复、`sched_domain_shared` 重复声明、`h_nr_runnable` 泄漏修复；具体测试数据已在各系列文章中记录，pull 邮件本身未附 benchmark。

## 我可以参与的点

- **testing**：在 v7.4 或 stable 上回归本轮 core-scheduling 修复（`cs_dl_server_test`、`cs_forceidle_test`）与 `h_nr_runnable`/`sched_domain_shared` 路径。
- **new_patch**：评估将其中修复回合到 OLK-6.6 等旧分支的可行性，尤其 core-sched DL server 修复需与 `bd9bbc96e835` 等前置上下文核对路径同构性。
- **review**：核对 `edf8ee40` 中 `__prio_less()`/`__task_prio()` 新签名与 `prio_less()` 调用点，确认 core tree 排序语义未变。

## 参考链接

- 本轮 pull 请求（今天）: https://lore.kernel.org/all/awwwY8hActOg4A7U@gmail.com/
- tip-bot Rank DL server picks（今天）: https://lore.kernel.org/all/179596082758.1190409.3375537221335737018.tip-bot2@tip-bot2/
- Ingo 回复 Fernand（今天）: https://lore.kernel.org/all/awwwe-xwrom2dc-K@gmail.com/
- tip-bot cs_forceidle_test（今天，sched/core）: https://lore.kernel.org/all/179596116805.1190409.17865526705472962653.tip-bot2@tip-bot2/
- 上一轮 pull（sched-urgent-2026-11-22）: https://lore.kernel.org/all/awLLjKQ1IUKuQ3eb@gmail.com/
- 上一轮 pr-tracker-bot 合并确认: https://lore.kernel.org/all/179537214167.1494759.8219757241038056433.pr-tracker-bot@kernel.org/
