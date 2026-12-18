# sched_ext: Enforce SCX_CAP_BASE in core-sched task selection

## TL;DR

Kuba Piecuch 的 2 补丁系列（sched_ext/for-7.4-fixes）修 `CONFIG_SCHED_CORE` 下子调度器任务的权限绕过：`ext_sched_class` 未设置 `.task_is_throttled`，导致 `sched_core_find()` 与 `try_steal_cookie()` 直接从 `rq->core_tree` 选任务时绕过 `pick_task_scx()`，把与 SMT sibling 共享 cookie 的子调度器任务选到/偷到其子调度器没有 `SCX_CAP_BASE` 的 CPU 上运行。Patch 1 在 `CONFIG_SCHED_CORE` 下实现 `task_is_throttled_scx()` 并挂到 `ext_sched_class.task_is_throttled`；Patch 2 新增 `sub_core_caps` 自测（root + child sub-scheduler，SMT pair）。带 `Fixes:` 与 `Cc: stable # v7.3+`；当日刚发出、无 review。

## 背景与问题

在 `CONFIG_EXT_SUB_SCHED` 下，子调度器只能在持有 `SCX_CAP_BASE` 的 CPU 上运行任务（除 migration-disabled 任务与 `rq->scx.rescue.curr` 例外），sched_ext 的 dispatch 路径用 `scx_task_can_stay_on_cpu()` 与 `scx_rescuee()` 做了约束。但 `CONFIG_SCHED_CORE` 下：

- `pick_next_task()` 会调用 `sched_core_find()` 在同 core 的 sibling runqueue 上挑任务；
- `sched_core_balance()` 会调用 `try_steal_cookie()` 跨 CPU 偷任务。

两者都直接从 `rq->core_tree` 选任务，并依赖 `sched_task_is_throttled()` 过滤不合格任务、以免绕过 `pick_task_scx()`。而 `ext_sched_class` 的 `.task_is_throttled` 为空。结果是：与 SMT sibling 共享 core-scheduling cookie 的子调度器任务，会被 `sched_core_find()` 选中或被 `try_steal_cookie()` 偷走到其子调度器缺少 `SCX_CAP_BASE` 的 CPU 上运行，既不经过 `ops.dispatch()`，也绕过了子调度器的 CPU 隔离约束。

## 技术方案

系列基于 `0919f8bea37e7e354b342c2dff52dd8f5b958d6a`，共 5 文件 +790：

- **Patch 1 `sched_ext: Enforce SCX_CAP_BASE in core-sched task selection`**（`kernel/sched/ext/ext.c` +11）：在 `CONFIG_SCHED_CORE` 下实现：

```c
+static int task_is_throttled_scx(struct task_struct *p, int cpu)
+{
+	struct rq *rq = cpu_rq(cpu);
+
+	return !scx_task_can_stay_on_cpu(rq, p) && p != scx_rescuee(rq);
+}
```

并挂到 `DEFINE_SCHED_CLASS(ext)` 的 `.task_is_throttled = task_is_throttled_scx`。作者说明：两个调用者都持有 `cpu_rq(cpu)` 锁；`scx_task_can_stay_on_cpu()` 已对 `!scx_has_subs()`（以及 `CONFIG_EXT_SUB_SCHED=n`）走快速路径，允许本地 migration-disabled 任务，并通过 `scx_exec_sched()` 处理 bypass。

- **Patch 2 `selftests/sched_ext: Add sub_core_caps test for core-sched SCX_CAP_BASE`**：新增 `sub_core_caps` selftest（616 行 C + 两个 BPF 调度器），用 cid-form root scheduler + child sub-scheduler 跑在 SMT sibling pair 上，子调度器任务与 sibling 0 上的 root 任务共享 cookie，并被放入 sibling 1 的用户 DSQ，同时 sibling 1 有未打标 root 任务竞争：
  - Phase 1（sibling 1 无 `SCX_CAP_BASE`）：验证 `sched_core_find()` 不会把子调度器任务出队或在 sibling 1 上运行；
  - Phase 2（sibling 1 获 `SCX_CAP_ENQ_IMMED`/`SCX_CAP_ENQ` 授权）：验证子任务变得可运行并在 sibling 1 上运行。
  需要 `CONFIG_SCHED_CORE=y`（selftest config 默认未开）以及一个 SMT sibling pair + 第三个 CPU，不满足则 skip。无 Patch 1 时测试失败：

  ```
  ERR: sub_core_caps.c:534
  Sub task ran on denied CPU 1 via core-sched (run=6 deq_cse=6)
  ```

补丁带 `Fixes: 46a85ae6fe5b ("sched_ext: Tie cpu occupancy to SCX_CAP_BASE through the task slice")`、`Cc: stable@vger.kernel.org # v7.3+`，作者注明由 AI 编码助手协助编写并已 review/验证测试。

## 版本演进与当前进展

*current_version: v1（2026-11-27，`<20261126213212.3930589-1-jpiecuch@google.com>`，2 补丁）*。当日刚发出，暂无 review 意见、无后续版本。

## Maintainer 意见与讨论焦点

- 当日缓存无维护者/社区回帖；无 NAK，也无分歧记录。
- 潜在讨论点：`task_is_throttled_scx()` 在 `sched_core_find()`/`try_steal_cookie()` 持锁路径中调用 `scx_task_can_stay_on_cpu()`/`scx_rescuee()` 的锁与开销约束；以及 selftest 依赖 `CONFIG_SCHED_CORE=y` 与 SMT 拓扑导致覆盖率受限。

## 合入评估

*likelihood=medium*。问题描述具体、根因清晰（子调度器 CPU 隔离被 core-sched 选择路径绕过）、带 `Fixes` 与 stable 标签，且有可复现失败的 selftest；但当日无任何 review，属于 for-7.4-fixes 的修复还需 Tejun 等维护者确认。*blocking_issues*：① 缺少维护者评审（尤其 Tejun）；② 需确认 `task_is_throttled` 回调在 core-sched 锁上下文中的安全性；③ selftest 需 `CONFIG_SCHED_CORE` + SMT 拓扑。*next_action*：等待 Tejun/维护者评审，并可补充非 SMT/无 core scheduling 场景的回归说明。

## 效果评估

暂无性能数据。作者给出 selftest 的确定性失败输出：无 Patch 1 时子调度器任务在无权 CPU 1 上通过 core-sched 运行（`run=6 deq_cse=6`，断言失败）；打上 Patch 1 后 Phase 1 不再被选中/偷走、Phase 2 授权后可正常运行（通过输出未在邮件中贴出）。

## 我可以参与的点

- **testing**：在 SMT + `CONFIG_SCHED_CORE=y` + `CONFIG_EXT_SUB_SCHED=y` 环境运行 `sub_core_caps` selftest，确认 patch 1 后 Phase 1/2 均通过，并在无 Patch 1 时复现 `ERR: sub_core_caps.c:534`。
- **review**：核对 `task_is_throttled_scx()` 在 `sched_core_find()` 与 `try_steal_cookie()` 调用上下文中的锁与 RCU 条件，以及 `scx_rescuee()`/`scx_task_can_stay_on_cpu()` 在持 rq 锁时的安全性。

## 参考链接

- 系列 cover: https://lore.kernel.org/all/20261126213212.3930589-1-jpiecuch@google.com/
- 1/2 补丁: https://lore.kernel.org/all/20261126213212.3930589-2-jpiecuch@google.com/
- 2/2 selftest: https://lore.kernel.org/all/20261126213212.3930589-3-jpiecuch@google.com/

---
id: sched-20261127-005
date: '2026-11-27'
subject: "sched_ext: Enforce SCX_CAP_BASE in core-sched task selection"
subsystem: sched
type: fix
status: under_review
severity: medium
thread_root_msgid: "<20261126213212.3930589-1-jpiecuch@google.com>"
lore_url: "https://lore.kernel.org/all/20261126213212.3930589-1-jpiecuch@google.com/"
authors: [Kuba Piecuch]
maintainers_involved: []
current_version: v1
patch_series:
  - version: v1
    msgid: "<20261126213212.3930589-1-jpiecuch@google.com>"
    date: '2026-11-27'
    summary: "CONFIG_SCHED_CORE 下实现 task_is_throttled_scx 并挂到 ext_sched_class；新增 sub_core_caps selftest"
    review_outcome: "刚发出，暂无 review"
upstream_commit: null
fixes_commit: "46a85ae6fe5b"
merged_branch: null
merge_assessment:
  likelihood: medium
  blocking_issues: ["当日无维护者评审", "需确认 task_is_throttled 回调在 core-sched 锁上下文中的安全性", "selftest 依赖 CONFIG_SCHED_CORE 与 SMT 拓扑"]
  next_action: "等待 Tejun/维护者评审并确认回调安全性"
contribution_opportunities:
  - kind: testing
    description: "在 SMT + CONFIG_SCHED_CORE + CONFIG_EXT_SUB_SCHED 环境运行 sub_core_caps selftest"
  - kind: review
    description: "核对 task_is_throttled_scx 在 sched_core_find/try_steal_cookie 持锁上下文中的安全性"
generated_at: "2026-11-27T09:00:00+08:00"
source_email_count: 3
related_articles: []
tags: [sched_ext, core_sched]
---
