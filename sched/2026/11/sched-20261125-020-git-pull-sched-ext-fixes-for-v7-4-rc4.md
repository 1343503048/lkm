# [GIT PULL] sched_ext: Fixes for v7.4-rc4

## TL;DR

Tejun Heo 向 Linus 发出 sched_ext 的 v7.4-rc4 修复 pull request（tag `sched_ext-for-7.4-rc4-fixes`，范围 `700a332c3fe3`..`97e1c7d467d0`，顶部 commit `97e1c7d467d07734f8f5c8c64730e1f7c415bd46`），共 7 个提交（9 文件 +323/-25）：修 scheduler enable/disable 与任务换类竞态（enable 侧任务切到 sched_ext 后 CPU 可能空转；disable 侧 RT 任务饿死回落 fair 的任务）、不支持 private stacks 的 BPF JIT 架构（如 riscv64）加载失败、`ops.dump()`/`ops.init_cids()` 可调用移动任务 kfunc、fork 后首次 enqueue 未带 `ENQUEUE_RQ_SELECTED`、以及两个 kfunc 的 RCU lockdep 误报。其中 Hang Zhengyang 的 fair_server 补丁与 Kuba 的 unlocked kfuncs 补丁同日另有单独文章。

## 背景与问题

合入窗口期 Tejun 汇总 sched_ext 修复分支发 pull。pull 说明列出的问题：

- **enable/disable 与任务换类竞速**：enable 时任务可能在 scheduler core 开始 pick sched_ext 任务前就切换为 sched_ext 类，导致可运行任务滞留而 CPU 进入 idle；disable 时 RT 任务可能饿死正在回落到 fair 类的任务，使 disable 本身停滞。分别由 Kuba 的 `Don't route tasks to SCX before __scx_enabled is fully patched` 与 Hang 的 `Attach fair_server before tasks fall back to fair on disable` 修复。
- **无 private stacks 支持的 JIT 架构**：BPF scheduler（非 sub-scheduler）在 BPF JIT 不支持 private stacks 的架构（如 riscv64）上加载失败；现在只有 sub-scheduler 需要 private stacks，故在这些架构上拒绝 sub-scheduler 而非让全部失败（Cheng-Yang Chou）。
- **dump/CPU ID layout 回调可调用移动任务 kfunc**：`ops.dump()` 与 `ops.init_cids()` 中可调用会移动任务的 kfunc，现加载期拒绝（Kuba）。
- **较小修复**：任务 fork 后首次 enqueue 未告知 BPF scheduler CPU 选择已经跑过（Tao Cui 的 `sched/core: Pass ENQUEUE_RQ_SELECTED on initial enqueue`）；两个 kfunc 在 BPF timer 回调中引发假 RCU lockdep 警告（Kuba 的 `Fix suspicious RCU usage in KF_RCU_PROTECTED kfuncs`）。

## 技术方案

本轮无新设计讨论，为已评审修复的合入汇总。pull 内容：

- 仓库：`https://git.kernel.org/pub/scm/linux/kernel/git/tj/sched_ext.git`，tag `sched_ext-for-7.4-rc4-fixes`；since `700a332c3fe33014bbd5ae852d71ba679fc29e0a`（`sched_ext: Reject DSQ iterator kfuncs in tracing programs`，2026-11-12），up to `97e1c7d467d07734f8f5c8c64730e1f7c415bd46`（`sched_ext: Attach fair_server before tasks fall back to fair on disable`，2026-11-24）。
- 提交与作者：
  - Cheng-Yang Chou：`sched_ext: Don't request private stacks the JIT can't provide`
  - Hang Zhengyang：`sched_ext: Attach fair_server before tasks fall back to fair on disable`
  - Kuba Piecuch（4 枚）：`sched_ext: Don't route tasks to SCX before __scx_enabled is fully patched`；`sched_ext: Fix suspicious RCU usage in KF_RCU_PROTECTED kfuncs`；`sched_ext: Don't allow unlocked kfuncs from ops.dump() and ops.init_cids()`；`selftests/sched_ext: Add unlocked_kfunc test`
  - Tao Cui：`sched/core: Pass ENQUEUE_RQ_SELECTED on initial enqueue`
- diffstat：`kernel/sched/core.c` 5 行变化、`kernel/sched/ext/ext.c` 79 行改、`kernel/sched/ext/sub.c` 6 行改，外加 selftests `unlocked_kfunc*` 等新增文件；总计 9 文件 +323/-25。

## 版本演进与当前进展

*current_version: null（GIT PULL，无版本化补丁）*。当日进展：Tejun 于 17:40 发 pull；当日缓存未见 Linus 合并回帖（pr-tracker-bot 等）。

## Maintainer 意见与讨论焦点

无争议。Tejun 作为 sched_ext 维护者汇总已过评审/已应用的修复向 Linus 发 pull；相关补丁各自的评审已在此前完成（如 Hang 的 fair_server 由 Tejun Applied、Kuba 的 unlocked kfuncs 由 Tejun Applied 并补 Cc stable # v7.3+）。当日缓存无 NAK 或分歧意见。

## 合入评估

*likelihood=high*。pull 已发向 Linus，包含 7 枚修复（含 disable stall、load 失败、加载期 kfunc 安全等），顶部 commit 已明确；等待 Linus 收取。*blocking_issues*：等待 Linus 合入 v7.4-rc4；部分修复带 `Cc: stable # v7.3+`，后续需关注 stable 回合。*next_action*：跟踪该 pull 是否被 Linus 接受（可能因 rc 进度需调整），以及各修复的 stable 回退。

## 效果评估

无量化数据；属多枚正确性修复的集合（enable/disable 竞态防 CPU 空转与 disable 停滞、riscv64 等架构加载失败、加载期 kfunc 限制、ENQUEUE_RQ_SELECTED 语义、RCU lockdep 误报）。pull 正文未给出性能/复现数字。

## 我可以参与的点

- **testing**：在 v7.4-rc4 上回归 pull 涉及的场景——`scx_central`/RT hog 下的 disable、riscv64 或无 private stacks JIT 架构的 BPF scheduler 加载、`ops.dump()`/`ops.init_cids()` 调用被拒的 selftest、fork 后首次 enqueue 的 CPU 选择通知、BPF timer 回调 RCU 警告。
- **review**：核对 pull 中 `Don't route tasks to SCX before __scx_enabled is fully patched` 与 `Pass ENQUEUE_RQ_SELECTED on initial enqueue` 两枚此前未单独分析的修复是否正确覆盖 enable 竞态与首次入队语义。
- **new_patch**：评估将带 `Cc: stable # v7.3+` 的修复回合到下游/旧 stable 分支的可行性并核对路径同构性。

## 参考链接

- lore thread（GIT PULL）: https://lore.kernel.org/all/64abac4b00009285ade1874468a34990@kernel.org/
- fair_server 补丁线程: https://lore.kernel.org/all/20261123-scx-dlsrv-v1-0-87c342d8246e@gmail.com/
- unlocked kfuncs 补丁线程: https://lore.kernel.org/all/20261123135343.4131146-1-jpiecuch@google.com/

---
id: sched-20261125-020
date: '2026-11-25'
subject: "[GIT PULL] sched_ext: Fixes for v7.4-rc4"
subsystem: sched
type: fix
status: merged_tip
severity: high
thread_root_msgid: "<64abac4b00009285ade1874468a34990@kernel.org>"
lore_url: "https://lore.kernel.org/all/64abac4b00009285ade1874468a34990@kernel.org/"
authors: [Tejun Heo]
maintainers_involved: [Tejun Heo]
current_version: null
patch_series: []
upstream_commit: "97e1c7d467d07734f8f5c8c64730e1f7c415bd46"
fixes_commit: null
merged_branch: "sched_ext-for-7.4-rc4-fixes"
merge_assessment:
  likelihood: high
  blocking_issues:
    - "等待 Linus 收取 v7.4-rc4 pull"
  next_action: "跟踪 pull 合入与带 Cc stable # v7.3+ 修复的回合"
contribution_opportunities:
  - kind: testing
    description: "在 v7.4-rc4 回归 disable/load/kfunc 拒绝/ENQUEUE_RQ_SELECTED/RCU 警告场景"
  - kind: review
    description: "审阅 enable 竞态与首次入队两枚未单独分析的修复"
  - kind: new_patch
    description: "评估 stable # v7.3+ 修复回合到下游分支的可行性"
generated_at: "2026-11-26T00:39:00+08:00"
source_email_count: 1
related_articles: []
tags: [sched_ext, cfs]
---
