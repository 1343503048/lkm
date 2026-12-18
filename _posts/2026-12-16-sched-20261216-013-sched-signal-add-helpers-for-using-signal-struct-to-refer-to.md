---
id: sched-20261216-013
date: '2026-12-16'
subject: 'sched/signal: Add helpers for using signal_struct to refer to a process'
subsystem: sched
type: feature
status: under_review
severity: none
thread_root_msgid: <20261215205342.1042564-1-tj@kernel.org>
lore_url: https://lore.kernel.org/all/20261215205342.1042564-1-tj@kernel.org/
authors:
- Tejun Heo
maintainers_involved:
- Oleg Nesterov
current_version: v2
patch_series:
- version: v2
  msgid: <20261215205342.1042564-2-tj@kernel.org>
  date: '2026-12-15'
  summary: 13 补丁系列 patch 01/13：导出 get/put_signal_struct()，新增 signal_get_leader()；v2
    按 Oleg 意见改用 get_pid_task()
  review_outcome: Oleg Nesterov Acked-by、Zhan Xusheng Tested-by；后续 patches 02-13 与
    cover 未在本日缓存
upstream_commit: null
fixes_commit: null
merged_branch: null
merge_assessment:
  likelihood: medium
  blocking_issues:
  - 仅 patch 01/13 在缓存，系列其余 12 补丁与 cover 内容未获取
  - 除 Oleg Acked-by 外缺 sched/cgroup 维护者对整套设计的表态
  - cgroup 侧实际使用代码未在缓存中出现
  next_action: 等待完整系列评审并补齐后续补丁内容，确认 helper 语义与 cgroup 用途
contribution_opportunities:
- kind: review
  description: 审 get/put_signal_struct 引用生命周期与 signal_get_leader 在 reaped/并发 exit
    时语义
- kind: testing
  description: 在 cgroup 遍历与并发 fork/exit/exec 场景验证无 UAF/引用泄漏
- kind: discussion
  description: 跟进 patches 02-13 的 cgroup 用法与接口充分性
generated_at: '2026-12-16T23:59:00+08:00'
source_email_count: 1
related_articles: []
tags:
- cgroup
title: 'sched/signal: Add helpers for using signal_struct to refer to a process'
layout: article
---

## TL;DR
Tejun Heo 的 13 补丁系列 patch 01/13 为 cgroup 按 signal_struct 跟踪进程/遍历 cgroup 进程做前置准备：将 `get_signal_struct()`/`put_signal_struct()` 提供到 fork.c 之外，并新增 `signal_get_leader()`（返回带引用的 leader，已回收则 NULL）；v2 按 Oleg Nesterov 意见在 `signal_get_leader()` 中使用 `get_pid_task()`，已带 Oleg Acked-by 与 Zhan Xusheng Tested-by。本日仅收到 patch 01/13，无新增维护者意见。

## 背景与问题
`signal_struct` 被进程所有线程共享，且生命周期覆盖整个 thread group，但此前没有用它来指代进程的机制：只有线程组内任务持有引用，`put_signal_struct()` 是 `kernel/fork.c` 中的 static 函数，也没有从 `signal_struct` 找到 leader 任务的接口。cgroup 即将通过 `signal_struct` 跟踪进程所属 cgroup 并遍历 cgroup 内进程，因此先补一组引用计数与 leader 获取 helper。

## 技术方案
patch 01/13（`include/linux/sched/signal.h` +19/−0，`kernel/fork.c` +1/−1）：
- 将 `put_signal_struct()` 去掉 static、声明到 `include/linux/sched/signal.h`，使其可在 fork.c 外调用；
- 新增 `get_signal_struct(struct signal_struct *sig)`：调用 `refcount_inc(&sig->sigcnt)` 并返回 `sig`，用于在遍历期间 pin 住目标 signal_struct（调用者必须已知 sig 已有引用，例如来自其任务）；
- 新增 `signal_get_leader(struct signal_struct *sig)`：`return get_pid_task(sig->pids[PIDTYPE_TGID], PIDTYPE_TGID);` 返回带引用的 leader，若已被 reaped 返回 NULL。
版本说明 v2 按 Oleg 意见从原实现改用 `get_pid_task()`。

## 版本演进与当前进展
*current_version: v2（2026-12-15，<20261215205342.1042564-2-tj@kernel.org>）*。

- v2 为 13 补丁系列 patch 01/13：按 Oleg Nesterov 意见让 `signal_get_leader()` 使用 `get_pid_task()`；patch 正文带 `Acked-by: Oleg Nesterov`、`Tested-by: Zhan Xusheng`。
- 本日缓存仅收到 patch 01/13，后续 patches 02-13/13 与 cover 正文未获取到。

## Maintainer 意见与讨论焦点
- **Oleg Nesterov**：在 patch 正文给出 `Acked-by: Oleg Nesterov`；v2 采用其 `signal_get_leader()` 用 `get_pid_task()` 的建议。
- **Zhan Xusheng**：给出 `Tested-by`。
- 本日缓存无新的维护者讨论或反对意见；cgroup 侧实际使用方尚未在缓存中出现。

## 合入评估
*likelihood=medium*。该前置 helper 已有 Oleg Acked-by 与测试，但仅 patch 01/13 出现在缓存中，系列整体及 cgroup 后续使用者尚未确认。*blocking_issues*：① 仅 patch 01/13 在缓存中，系列其余 12 补丁与 cover 内容未获取到；② 除 Oleg Acked-by 外未见 sched/cgroup 维护者对整套设计的表态；③ cgroup 侧实际代码未在缓存中出现。*next_action*：等待完整系列评审，确认 helper 语义与 cgroup 用途；补齐后续补丁内容。

## 效果评估
本补丁为基础设施/重构（导出引用计数 helper 与新增 leader getter），无性能或行为 benchmark 数据。

## 我可以参与的点
- **review**：审 `get_signal_struct()`/`put_signal_struct()` 引用生命周期和 `signal_get_leader()` 在 leader 已 reaped/线程组并发 exit 时的语义。
- **testing**：在 cgroup 遍历与并发 fork/exit/exec 场景验证新 helper 无 UAF/引用泄漏。
- **discussion**：跟进 patches 02-13 的 cgroup 实际用法，确认接口是否足够。

## 参考链接
- 系列 cover: https://lore.kernel.org/all/20261215205342.1042564-1-tj@kernel.org/
- patch 01/13: https://lore.kernel.org/all/20261215205342.1042564-2-tj@kernel.org/
