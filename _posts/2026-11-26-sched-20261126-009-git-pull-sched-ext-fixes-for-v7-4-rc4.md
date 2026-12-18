---
id: sched-20261126-009
date: '2026-11-26'
subject: '[GIT PULL] sched_ext: Fixes for v7.4-rc4'
subsystem: sched
type: fix
status: merged_tip
severity: high
thread_root_msgid: <64abac4b00009285ade1874468a34990@kernel.org>
lore_url: https://lore.kernel.org/all/179564951559.1391833.17447441742356594698.pr-tracker-bot@kernel.org/
authors:
- Tejun Heo
maintainers_involved:
- Tejun Heo
current_version: null
patch_series: []
upstream_commit: f441d24349a3fb7f0b0f8f76f05686e448fd0b10
fixes_commit: null
merged_branch: torvalds/master
merge_assessment:
  likelihood: merged
  blocking_issues: []
  next_action: 已合入，后续观察是否进入 stable 分支
contribution_opportunities: []
generated_at: '2026-11-26T23:55:00+08:00'
source_email_count: 1
related_articles:
- sched-20261125-020
tags:
- sched_ext
- riscv
title: '[GIT PULL] sched_ext: Fixes for v7.4-rc4'
layout: article
---

## TL;DR

本文为增量更新，完整脉络见下。

- <a class="article-ref" href="/lkm/2026/11/25/sched-20261125-020-git-pull-sched-ext-fixes-for-v7-4-rc4.html">sched-20261125-020</a>：Tejun Heo 向 Linus 发出 sched_ext 的 v7.4-rc4 修复 pull request（tag `sched_ext-for-7.4-rc4-fixes`，范围 `700a332c3fe3`..`97e1c7d467d0`，顶部 commit `97e1c7d467d07734f8f5c8c64730e1f7c415bd46`），共 7 个提交（9 文件 +323/-25）：修 scheduler enable/disable 与任务换类竞态、无 private stacks 支持的 JIT 架构（如 riscv64）加载失败、`ops.dump()`/`ops.init_cids()` 可调用移动任务 kfunc、fork 后首次 enqueue 未带 `ENQUEUE_RQ_SELECTED`、以及两个 kfunc 的 RCU lockdep 误报。
- sched-20261126（今天）：pr-tracker-bot 通知该 pull **已合入 torvalds/linux.git**，merge commit `f441d24349a3fb7f0b0f8f76f05686e448fd0b10`（原 pull 于 Tue, 24 Nov 2026 23:40:42 -1000 发出）。

## 背景与问题

（承接 <a class="article-ref" href="/lkm/2026/11/25/sched-20261125-020-git-pull-sched-ext-fixes-for-v7-4-rc4.html">sched-20261125-020</a>）合入窗口期 Tejun 汇总 sched_ext 修复分支发 pull。pull 涵盖的问题：

- **enable/disable 与任务换类竞速**：enable 时任务可能在 scheduler core 开始 pick sched_ext 任务前就切换为 sched_ext 类，导致可运行任务滞留、CPU 进入 idle；disable 时 RT 任务可能饿死正在回落到 fair 类的任务，使 disable 停滞。分别由 Kuba 的 `Don't route tasks to SCX before __scx_enabled is fully patched` 与 Hang 的 `Attach fair_server before tasks fall back to fair on disable` 修复。
- **无 private stacks 支持的 JIT 架构**：BPF scheduler（非 sub-scheduler）在 BPF JIT 不支持 private stacks 的架构（如 riscv64）上加载失败；现改为只在这些架构上拒绝 sub-scheduler（Cheng-Yang Chou）。
- **dump/CPU ID layout 回调可调用移动任务 kfunc**：`ops.dump()` 与 `ops.init_cids()` 中现在加载期即拒绝这类 kfunc（Kuba）。
- **较小修复**：fork 后首次 enqueue 未告知 BPF scheduler CPU 选择已跑过（Tao Cui 的 `sched/core: Pass ENQUEUE_RQ_SELECTED on initial enqueue`）；两个 kfunc 在 BPF timer 回调中引发假 RCU lockdep 警告（Kuba 的 `Fix suspicious RCU usage in KF_RCU_PROTECTED kfuncs`）。

今日的增量只有合入确认，无新的技术讨论。

## 技术方案

（承接 <a class="article-ref" href="/lkm/2026/11/25/sched-20261125-020-git-pull-sched-ext-fixes-for-v7-4-rc4.html">sched-20261125-020</a>）pull 内容（无变化）：

- 仓库：`https://git.kernel.org/pub/scm/linux/kernel/git/tj/sched_ext.git`，tag `sched_ext-for-7.4-rc4-fixes`；since `700a332c3fe33014bbd5ae852d71ba679fc29e0a`（`sched_ext: Reject DSQ iterator kfuncs in tracing programs`，2026-11-12），up to `97e1c7d467d07734f8f5c8c64730e1f7c415bd46`（`sched_ext: Attach fair_server before tasks fall back to fair on disable`，2026-11-24）。
- 提交与作者：Cheng-Yang Chou（`Don't request private stacks the JIT can't provide`）；Hang Zhengyang（`Attach fair_server before tasks fall back to fair on disable`）；Kuba Piecuch 4 枚（`Don't route tasks to SCX before __scx_enabled is fully patched`、`Fix suspicious RCU usage in KF_RCU_PROTECTED kfuncs`、`Don't allow unlocked kfuncs from ops.dump() and ops.init_cids()`、`selftests/sched_ext: Add unlocked_kfunc test`）；Tao Cui（`sched/core: Pass ENQUEUE_RQ_SELECTED on initial enqueue`）。
- diffstat：`kernel/sched/core.c` 5 行变化、`kernel/sched/ext/ext.c` 79 行改、`kernel/sched/ext/sub.c` 6 行改，外加 selftests `unlocked_kfunc*` 等新增；总计 9 文件 +323/-25。
- 今日确认的合入点：merge commit `f441d24349a3fb7f0b0f8f76f05686e448fd0b10`（torvalds/linux.git）。

## 版本演进与当前进展

*current_version: null（GIT PULL，非版本化 patch 系列）*。

- 11-24 23:40:42 -1000：Tejun 发出 pull request。
- 11-25：pull 内容归档分析（<a class="article-ref" href="/lkm/2026/11/25/sched-20261125-020-git-pull-sched-ext-fixes-for-v7-4-rc4.html">sched-20261125-020</a>）。
- 11-26（今天）：pr-tracker-bot 确认已合入 torvalds/linux.git（merge commit `f441d24349a3fb7f0b0f8f76f05686e448fd0b10`）。

## Maintainer 意见与讨论焦点

- **Tejun Heo（sched_ext 维护者）**：发出 pull 并在其中汇总各作者修复与 `Tested-by`/审查背景；无争议。
- **Linus Torvalds**：未在缓存中给出文字评论，但 pull 已通过 pr-tracker 确认合入（说明接受）。
- 本 pull 无分歧或未解决争议。

## 合入评估

*likelihood=merged*。已合入 torvalds/linux.git，merge commit `f441d24349a3fb7f0b0f8f76f05686e448fd0b10`；后续按需走 stable 回合（本 pull 未提及 stable 标签，具体 `Cc: stable` 情况未在缓存中获取到）。

*blocking_issues*：无。*next_action*：无（已合入），后续观察是否进入 stable 分支。

## 效果评估

- 无性能数据；本 pull 为修复集合。效果为消除 sched_ext enable/disable 与任务换类竞态引发的空转/饿死、riscv64 等架构加载失败、以及假 RCU lockdep 告警。

## 我可以参与的点

- 当前阶段暂无明显参与空间，可持续观察后续修复是否进入 stable、以及 riscv64 等架构上的 sched_ext 实测反馈。

## 参考链接

- pr-tracker 合入确认: https://lore.kernel.org/all/179564951559.1391833.17447441742356594698.pr-tracker-bot@kernel.org/
- pull request: https://lore.kernel.org/all/64abac4b00009285ade1874468a34990@kernel.org/
- 前一日文章: <a class="article-ref" href="/lkm/2026/11/25/sched-20261125-020-git-pull-sched-ext-fixes-for-v7-4-rc4.html">sched-20261125-020</a>
