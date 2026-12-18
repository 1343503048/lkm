# sched_ext: Enforce SCX_CAP_BASE in core-sched task selection

## TL;DR

Kuba Piecuch 的 sched_ext for-7.4-fixes 两补丁修复合入前的隔离漏洞：在 `CONFIG_EXT_SUB_SCHED` + `CONFIG_SCHED_CORE` 下，sub-scheduler 任务可能在未持有 `SCX_CAP_BASE` 的 SMT sibling CPU 上被 core-scheduling 的 `sched_core_find()` 选中或被 `try_steal_cookie()` 偷走，从而绕过 sub-scheduler 的 CPU 隔离。Patch 1 实现 `task_is_throttled_scx()` 并接到 `ext_sched_class.task_is_throttled`，patch 2 增加 `sub_core_caps` 自测复现/验证。2026-11-28 Tejun Heo 回复「Applied 1-2 to sched_ext/for-7.4-fixes」，两补丁已进 sched_ext 修复分支。

## 背景与问题

在 `CONFIG_EXT_SUB_SCHED` 下，sched_ext 在 dispatch 路径通过 `scx_task_can_stay_on_cpu()` 与 `scx_rescuee()` 强制 `SCX_CAP_BASE`：sub-scheduler 只允许在它持有 `SCX_CAP_BASE` 的 CPU 上运行任务（除 migration-disabled 任务与被接纳为 `rq->scx.rescue.curr` 的任务外）。但 `ext_sched_class` 未实现 `.task_is_throttled`（保持 NULL）。在 `CONFIG_SCHED_CORE` 下：

- `pick_next_task()` 会对 sibling runqueue 调用 `sched_core_find()`；
- `sched_core_balance()` 会跨 CPU 调用 `try_steal_cookie()`；

两者都直接从 `rq->core_tree` 选任务，并依赖 `sched_task_is_throttled()` 在绕过 `pick_task_scx()` 前过滤不合格任务。由于 `.task_is_throttled` 未设，一个与 sibling 上任务共享 core-scheduling cookie 的 sub-scheduler 任务，可能被 `sched_core_find()` 选中或被 `try_steal_cookie()` 偷到其 sub-scheduler 没有 `SCX_CAP_BASE` 的 CPU 上运行，绕过 `ops.dispatch()` 与 sub-scheduler CPU 隔离。

## 技术方案

**Patch 1（`sched_ext: Enforce SCX_CAP_BASE in core-sched task selection`，`kernel/sched/ext/ext.c` +11 行）**：

```c
static int task_is_throttled_scx(struct task_struct *p, int cpu)
{
	struct rq *rq = cpu_rq(cpu);

	return !scx_task_can_stay_on_cpu(rq, p) && p != scx_rescuee(rq);
}
```

在 `CONFIG_SCHED_CORE` 下定义该函数并接入 `ext_sched_class`：

```c
#ifdef CONFIG_SCHED_CORE
	.task_is_throttled	= task_is_throttled_scx,
#endif
```

设计要点：两个调用者都持有 `cpu_rq(cpu)` 的锁；`scx_task_can_stay_on_cpu()` 已对 `!scx_has_subs()`（以及 `CONFIG_EXT_SUB_SCHED=n`）做快速路径，允许本地 migration-disabled 任务，并通过 `scx_exec_sched()` 解析 bypass。`Fixes: 46a85ae6fe5b ("sched_ext: Tie cpu occupancy to SCX_CAP_BASE through the task slice")`，`Cc: stable@vger.kernel.org # v7.3+`。

**Patch 2（`selftests/sched_ext: Add sub_core_caps test for core-sched SCX_CAP_BASE`）**：新增 `sub_core_caps` 自测，使用 cid-form root scheduler 与 child sub-scheduler，在 SMT sibling pair 上验证：

- Phase 1（sibling 1 未授予 `SCX_CAP_BASE`）：共享 core-scheduling cookie 的 sub-scheduler 任务被排在 sibling 1 的用户 DSQ，同时 sibling 1 有 untagged root 任务竞争；确认 `sched_core_find()` 不会 dequeue/运行该 sub-scheduler 任务。
- Phase 2（sibling 1 授予 `SCX_CAP_ENQ_IMMED | SCX_CAP_ENQ`）：确认 sub-scheduler 任务变得可运行并在 sibling 1 上运行。

自测要求 `CONFIG_SCHED_CORE=y`（`tools/testing/selftests/sched_ext/config` 默认未开）与 SMT sibling pair + 第三个 CPU，不具备时 SKIP。无 Patch 1 时自测失败输出：

```
ERR: sub_core_caps.c:534
Sub task ran on denied CPU 1 via core-sched (run=6 deq_cse=6)
```

作者注明补丁在 AI 编码助手协助下完成，已自行审查并验证测试由工具运行通过。

## 版本演进与当前进展

*current_version: v1（2026-11-27，`<20261126213212.3930589-1-jpiecuch@google.com>`，2 补丁）*。

- 2026-11-27：Kuba Piecuch 发出 `[PATCHSET sched_ext/for-7.4-fixes]` 两补丁（patch 1 实现 `task_is_throttled_scx()`，patch 2 新增 `sub_core_caps` 自测），带 base-commit `0919f8bea37e7e354b342c2dff52dd8f5b958d6a`。
- 2026-11-28（今天）：Tejun Heo 回复「Applied 1-2 to sched_ext/for-7.4-fixes.」，两补丁已被收取进 sched_ext for-7.4-fixes 分支。

## Maintainer 意见与讨论焦点

- **Tejun Heo（sched_ext 维护者）**：直接应用 patch 1-2 到 `sched_ext/for-7.4-fixes`，未提出修改意见。
- 无其他维护者回帖、无分歧、无 NAK。

## 合入评估

*likelihood=merged*。两补丁已被 Tejun 应用至 `sched_ext/for-7.4-fixes`（*status=merged_tip*，*merged_branch=sched_ext/for-7.4-fixes*），且 patch 1 带 `Fixes:` 与 `Cc: stable # v7.3+`，后续随 sched_ext 修复 pull 进入主线并走 stable 回合。*blocking_issues*：无。*next_action*：等待 sched_ext for-7.4-fixes 的 pull request 进入主线。

## 效果评估

无性能数据；属正确性/隔离修复。邮件给出自测对比：无 patch 1 时 `sub_core_caps` 失败并打印 `Sub task ran on denied CPU 1 via core-sched (run=6 deq_cse=6)`；有 patch 1 时该任务不会在未授权 sibling 上被选出，授权后正常运行。作者同时说明测试由工具运行通过，未给出更大规模功能/性能测试数据。

## 我可以参与的点

- **testing**：在具备 SMT pair + 第三 CPU、开启 `CONFIG_SCHED_CORE=y` 与 `CONFIG_EXT_SUB_SCHED` 的机器上运行 `sub_core_caps` 与既有 sched_ext selftests，验证授权/未授权 sibling 行为及无回归。
- **review**：核对 `task_is_throttled_scx()` 在 `scx_task_can_stay_on_cpu()`/`scx_rescuee()` 语义下对 bypass、migration-disabled、special entity 等边界是否与 dispatch 路径一致；确认 `Fixes:`/stable 范围 v7.3+ 是否恰当。
- **discussion**：跟踪 for-7.4-fixes 是否进入 v7.4 修复窗口，以及在 core scheduling + sub-scheduler 组合下的其它选择路径（如 core balance）是否需要补充覆盖。

## 参考链接

- cover letter: https://lore.kernel.org/all/20261126213212.3930589-1-jpiecuch@google.com/
- patch 1: https://lore.kernel.org/all/20261126213212.3930589-2-jpiecuch@google.com/
- patch 2: https://lore.kernel.org/all/20261126213212.3930589-3-jpiecuch@google.com/
- Tejun Applied 回复: https://lore.kernel.org/all/d9173a4ad2d24937ae5310a3066c19f7@kernel.org/

---
id: sched-20261128-004
date: '2026-11-28'
subject: "sched_ext: Enforce SCX_CAP_BASE in core-sched task selection"
subsystem: sched
type: fix
status: merged_tip
severity: medium
thread_root_msgid: "<20261126213212.3930589-1-jpiecuch@google.com>"
lore_url: "https://lore.kernel.org/all/20261126213212.3930589-1-jpiecuch@google.com/"
authors: [Kuba Piecuch]
maintainers_involved: [Tejun Heo]
current_version: v1
patch_series:
  - version: v1
    msgid: "<20261126213212.3930589-1-jpiecuch@google.com>"
    date: '2026-11-27'
    summary: "patch 1 实现 task_is_throttled_scx() 并接到 ext_sched_class；patch 2 新增 sub_core_caps selftest，验证 core-sched 下 SCX_CAP_BASE 隔离"
    review_outcome: "Tejun Heo 2026-11-28 Applied 1-2 到 sched_ext/for-7.4-fixes"
upstream_commit: null
fixes_commit: "46a85ae6fe5b"
merged_branch: "sched_ext/for-7.4-fixes"
merge_assessment:
  likelihood: merged
  blocking_issues: []
  next_action: "等待 sched_ext/for-7.4-fixes pull request 进入主线"
contribution_opportunities:
  - kind: testing
    description: "在 SMT + CONFIG_SCHED_CORE=y + CONFIG_EXT_SUB_SCHED 环境跑 sub_core_caps 与 sched_ext selftests"
  - kind: review
    description: "核对 task_is_throttled_scx 在 bypass/migration-disabled/rescue 边界与 dispatch 路径一致性"
  - kind: discussion
    description: "跟踪 for-7.4-fixes 进入主线的进度，评估其它 core-sched 选择路径的覆盖"
generated_at: "2026-11-29T09:00:00+08:00"
source_email_count: 1
related_articles: []
tags: [sched_ext, core_sched, hyperthreading]
---
