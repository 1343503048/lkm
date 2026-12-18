---
id: sched-20261205-006
date: '2026-12-05'
subject: '[GIT PULL] sched_ext: Fixes for v7.4-rc5'
subsystem: sched
type: fix
status: merged_tip
severity: high
thread_root_msgid: <6d3898fd23bd2d67f573f5dc5018094c@kernel.org>
lore_url: https://lore.kernel.org/all/6d3898fd23bd2d67f573f5dc5018094c@kernel.org/
authors:
- Tejun Heo
maintainers_involved:
- Tejun Heo
- Linus Torvalds
current_version: null
patch_series: []
upstream_commit: 1f9c740f15dae336d5dea23faf51e451e7e9f55b
fixes_commit: null
merged_branch: sched_ext-for-7.4-rc5-fixes
merge_assessment:
  likelihood: merged
  blocking_issues: []
  next_action: 跟踪各修复 stable 回合；后续 pull 将 selftests 移出 fixes 分支、fixes 只放修复
contribution_opportunities:
- kind: testing
  description: 在 v7.4-rc 跑 sub_core_caps/sub_caps_kfunc/sub_caps_kfunc_fail/dequeue_remote
    与 sched_ext runner 并多配置回归
- kind: review
  description: 核对 dispatch/dequeue 锁重构与 SCX_CAP_BASE 在 core-sched + sub-sched 组合下的边界
- kind: discussion
  description: 跟进 selftests 移出 fixes pull 的后续组织讨论并整理 stable 回合清单
generated_at: '2026-12-05T23:59:00+08:00'
source_email_count: 4
related_articles: []
tags:
- sched_ext
- core_sched
title: '[GIT PULL] sched_ext: Fixes for v7.4-rc5'
layout: article
---

## TL;DR
Tejun Heo 向 Linus 发出 sched_ext 的 v7.4-rc5 修复 pull（tag `sched_ext-for-7.4-rc5-fixes`，顶部 commit `82cd5232be43ff25236c47d7c9126b3f0777359d`），含 12 个提交、+1407/−159：Andrea Righi 的 bstr kfunc 无界格式串读取、Changwoo Min 的 `ops.exit_task()` 后重置任务字段、Chris Mason 的 `sched_ext_dead()` 不跳过 NONE 任务，以及 Kuba Piecuch 的 8 补丁（dispatch/dequeue 锁竞态、移除 `scx_wait_dispatching()`、core-sched 强制 `SCX_CAP_BASE`、拒绝 rq-lock 敏感 kfunc 与 4 个 selftest）。**Linus 已合入**（merge commit `1f9c740f15dae336d5dea23faf51e451e7e9f55b`），但要求以后 fixes 分支只放修复、selftests 尽量走开发分支；Tejun 也已主动询问是否把 selftests 移到开发分支。

## 背景与问题
本轮 pull 基于 `97e1c7d467d07734f8f5c8c64730e1f7c415bd46`（`sched_ext: Attach fair_server before tasks fall back to fair on disable`，2026-11-24），顶部 `82cd5232be43`（`sched_ext: Reset task fields after ops.exit_task()`，2026-12-04）。pull 所列修复覆盖：

- 为 BPF 调度器打印消息的 kfunc 读取格式串无长度限制，校验与使用之间格式串可能被改（无界读取）。
- 正在退出的任务可能继续指向之后被释放的调度器。
- 派发到共享队列的任务可能在 dispatch 完成前被另一 CPU 取走，之后再也不运行。
- core scheduling 下，sub-scheduler 的任务可能运行在该 sub-scheduler 不被允许使用的 CPU 上。
- 较小修复：依赖调用方锁上下文的 kfunc 现在从 sub-scheduler capability 回调中拒绝；任务的 exit 回调可能为下一个调度器留下 stale 调度状态。

## 技术方案
本轮 pull 无新代码，为 Tejun 汇集 `sched_ext/for-7.4-fixes` 的修复与伴随 selftest。提交清单（pull 邮件原文）：

```
Andrea Righi (1):
      sched_ext: Fix unbounded format string reads in the bstr kfuncs

Changwoo Min (1):
      sched_ext: Reset task fields after ops.exit_task()

Chris Mason (1):
      sched_ext: Don't skip NONE tasks in sched_ext_dead()

Kuba Piecuch (8):
      sched_ext: Factor out release_dispatching_and_lock_task_rq()
      sched_ext: Fix ops_state and ops.dequeue() locking races in dispatch
      sched_ext: Remove scx_wait_dispatching()
      selftests/sched_ext: Test that ops.dequeue() runs with the task's rq locked
      sched_ext: Enforce SCX_CAP_BASE in core-sched task selection
      selftests/sched_ext: Add sub_core_caps test for core-sched SCX_CAP_BASE
      sched_ext: Reject rq-lock-sensitive kfuncs from ops.sub_caps_updated()
      selftests/sched_ext: Add sub_caps_kfunc test
```

diffstat：12 文件 +1407/−159，新建 `tools/testing/selftests/sched_ext/` 下 `sub_caps_kfunc.bpf.c`、`sub_caps_kfunc.c`、`sub_caps_kfunc_fail.bpf.c`、`sub_core_caps.c`（616 行）、`sub_core_caps_root.bpf.c`、`sub_core_caps_sub.bpf.c`，并修改 `dequeue_remote.bpf.c`/`dequeue_remote.c`、`sched_ext/Makefile`，内核侧改 `kernel/sched/ext/ext.c`（427 行变动）、`internal.h`、`types.h`。

## 版本演进与当前进展
*current_version: null（GIT PULL，无版本化补丁）*。

- 2026-12-05 01:11：Tejun 发出 `[GIT PULL] sched_ext: Fixes for v7.4-rc5`（`tags/sched_ext-for-7.4-rc5-fixes`，top `82cd5232be43`）。
- 2026-12-05 01:13：Tejun 追问 Linus 是否更希望 selftests 走开发分支而非 fixes pull，理由是 selftests 数量持续增长、把测试与对应修复放一起虽更合逻辑但可以拆分。
- 2026-12-05 01:42：Linus 回复「Yes. I've pulled this one, but going forward it would be good to keep the fixes branch for fixes only.」，同时说明 selftests 位于 selftest 目录、在用户态运行，不影响内核代码，因此问题较小；但强调 ext4 曾有测试改坏内核本身，那是「a complete no-no」。
- 2026-12-05 02:28：pr-tracker-bot 确认 pull 已合入 torvalds/linux.git，merge commit `1f9c740f15dae336d5dea23faf51e451e7e9f55b`。

## Maintainer 意见与讨论焦点
- **Tejun Heo（sched_ext 维护者）**：发出 pull；主动询问 selftests 是否应与 fixes 分开走开发分支，接受将 selftests 从 fixes 分支剥离的方向。
- **Linus Torvalds（主线维护者）**：接受本次 pull（允许这次同时带 selftests，因其在用户态且不影响内核代码），但明确以后「keep the fixes branch for fixes only」；以 ext4 曾因测试改动内核本身为例强调可接受边界。
- 无 NAK、无未决技术争议；流程焦点是 selftests 以后走哪个分支。

## 合入评估
*likelihood=merged*。pull 已被 Linus 合入 torvalds/linux.git（merge commit `1f9c740f15dae336d5dea23faf51e451e7e9f55b`），全部 12 提交进入主线。*merged_branch=sched_ext-for-7.4-rc5-fixes*。*blocking_issues*：无。*next_action*：跟踪各修复的 stable 回合（至少 Changwoo 的 `ops.exit_task()` 字段重置此前在 v2 线程中被合入时已带 stable 说明），并按 Linus 要求调整后续 pull：fixes 分支只放修复、selftests 移出。

## 效果评估
无新增量化数据；为正确性修复集（无界格式串读取、退出任务指向已释放 scheduler、共享队列 dispatch/dequeue 竞态与永久不运行、core-sched 下 sub-scheduler 越权 CPU、kfunc 锁上下文校验、exit 回调 stale 状态）。其中多项此前各自有独立文章与测试（如 <a class="article-ref" href="/lkm/2026/12/01/sched-20261201-001-sched-ext-fix-unbounded-format-string-reads-in-the-bstr-kfun.html">sched-20261201-001</a> 的无界格式串读取、<a class="article-ref" href="/lkm/2026/12/01/sched-20261201-005-sched-ext-reject-rq-lock-sensitive-kfuncs-from-ops-sub-caps.html">sched-20261201-005</a>/006 的 rq-lock 敏感 kfunc 与 sub_caps 上下文）；本轮 pull 各提交的 selftest 随 fixes 一起合入（diffstat 中 4 个新 selftest 文件）。

## 我可以参与的点
- **testing**：在 v7.4-rc 上跑本轮新增的 `sub_core_caps`、`sub_caps_kfunc`、`sub_caps_kfunc_fail`、`dequeue_remote` 与 sched_ext runner，并在不同 `CONFIG_EXT_SUB_SCHED`/core-sched 配置下回归，回帖报告结果。
- **review**：核对 `sched_ext/ext.c`（427 行变动）中 dispatch/dequeue 锁流程重构（`release_dispatching_and_lock_task_rq()`、移除 `scx_wait_dispatching()`）与 `SCX_CAP_BASE` 强制路径在 core-sched + sub-sched 组合下的边界。
- **discussion**：跟进列表关于 selftests 从 fixes 分支移到开发分支后如何组织 pull 的后续讨论，并协助整理出需要同步到 stable 的修复清单。

## 参考链接
- pull 请求（`sched_ext-for-7.4-rc5-fixes`）: https://lore.kernel.org/all/6d3898fd23bd2d67f573f5dc5018094c@kernel.org/
- Tejun 询问 selftests 是否走开发分支: https://lore.kernel.org/all/479190828ef22bb4af9ca7580a77abc1@kernel.org/
- Linus 回复（已合入，fixes 分支只放修复）: https://lore.kernel.org/all/CAHk-=wh-JCr_ep_WhNb=b3VG9EUQd2FdxeAvE8yxq8-c5KUzoA@mail.gmail.com/
- pr-tracker-bot 合并确认（merge commit `1f9c740f15da`）: https://lore.kernel.org/all/179640891176.1800517.7119481311790345509.pr-tracker-bot@kernel.org/
- tip-bot commit: 未获取到
- stable backport: 未获取到
