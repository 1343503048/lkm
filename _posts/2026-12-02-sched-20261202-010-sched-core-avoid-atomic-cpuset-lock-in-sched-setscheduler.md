---
id: sched-20261202-010
date: '2026-12-02'
subject: 'sched/core: Avoid atomic cpuset_lock() in __sched_setscheduler()'
subsystem: sched
type: bug
status: superseded
severity: high
thread_root_msgid: <20261125222729.1450842-1-elkin@google.com>
lore_url: https://lore.kernel.org/all/20261125222729.1450842-1-elkin@google.com/
authors:
- Elkin Cruz
maintainers_involved:
- Juri Lelli
current_version: v1
patch_series:
- version: v1
  msgid: <20261125222729.1450842-1-elkin@google.com>
  date: '2026-11-25'
  summary: cpuset_lock() 以 pi 为条件并在退出时只要 cpuset_locked 就解锁
  review_outcome: Juri 指出 Mathieu 补丁已覆盖；12-02 作者确认并请求 drop
upstream_commit: null
fixes_commit: 111cd11bbc54
merged_branch: null
merge_assessment:
  likelihood: rejected
  blocking_issues: []
  next_action: 维护者 drop 该补丁；关注 Mathieu 系列对应修复的合入与 stable 回合
contribution_opportunities: []
generated_at: '2026-12-02T23:59:00+08:00'
source_email_count: 1
related_articles:
- sched-20261126-023
tags:
- deadline
- cgroup
- hang
- crash
title: 'sched/core: Avoid atomic cpuset_lock() in __sched_setscheduler()'
layout: article
---

## TL;DR

本文为增量更新，完整脉络见下。

- <a class="article-ref" href="/lkm/2026/11/26/sched-20261126-023-sched-core-avoid-atomic-cpuset-lock-in-sched-setscheduler.html">sched-20261126-023</a>：Elkin Cruz 发单补丁修 `__sched_setscheduler()` 在原子上下文里锁 mutex 的问题：Magic SysRq-N 触发 `normalize_rt_tasks()` 时持 `read_lock(&tasklist_lock)`（原子上下文）调用 `__sched_setscheduler(p, &attr, false, false)` 且 `pi == false`；若任务当前为 SCHED_DEADLINE，仍会调用 `cpuset_lock()`（`mutex_lock(&cpuset_mutex)`），而退出时因 `cpuset_unlock()` 被 `if (pi)` 门控而永不解锁，导致 `cpuset_mutex` 永久持有。修复把 `cpuset_lock()` 同样以 `pi` 为条件，并在退出时只要 `cpuset_locked` 就解锁。作者说明由 Clang 静态分析发现、AI 辅助写 changelog、只在 linux-next 核对过、未在硬件测试。**Juri Lelli 回复**认为 Mathieu Desnoyers 的补丁可能已覆盖该问题并给出补丁链接。
- sched-20261202（今天）：**Elkin Cruz 确认并撤下补丁**：「Yes, you are correct. Mathieu's patch completely covers this fix. Please drop my patch :) Thanks for the pointer!」。该修复已由 Mathieu 的 SCHED_DEADLINE 系列覆盖，无后续版本。

## 背景与问题

（承接 <a class="article-ref" href="/lkm/2026/11/26/sched-20261126-023-sched-core-avoid-atomic-cpuset-lock-in-sched-setscheduler.html">sched-20261126-023</a>）

- 触发路径：Magic SysRq-N 调用 `normalize_rt_tasks()`，在原子上下文持 `read_lock(&tasklist_lock)`，对每个任务调用 `__sched_setscheduler(p, &attr, false, false)`（`pi == false`）。
- 问题点：`__sched_setscheduler()` 中条件为 `if (dl_policy(policy) || dl_policy(p->policy))` 时调用 `cpuset_lock()`（`mutex_lock(&cpuset_mutex)`）；目标为 SCHED_DEADLINE（`dl_policy(p->policy)` 为真）时会在原子上下文（`tasklist_lock` 读锁下）锁 mutex。
- 后果：`__sched_setscheduler()` 尾部原代码是 `if (pi) { if (cpuset_locked) cpuset_unlock(); rt_mutex_adjust_pi(p); }`——因 `pi == false`，`cpuset_unlock()` 被跳过，`cpuset_mutex` 永久保持锁定。
- `Fixes: 111cd11bbc54 ("sched/cpuset: Bring back cpuset_mutex")`；补丁 `Cc: stable@vger.kernel.org`。

本日结论：Juri 所指的 Mathieu Desnoyers 补丁已完全覆盖该问题（Mathieu 的 deadline 系列中处理 policy/affinity 变更与 cpuset attach 的补丁），作者确认撤回。

## 技术方案

（承接 <a class="article-ref" href="/lkm/2026/11/26/sched-20261126-023-sched-core-avoid-atomic-cpuset-lock-in-sched-setscheduler.html">sched-20261126-023</a>）原 v1 方案：`kernel/sched/syscalls.c`（+5/-5）：

- 加锁条件改为 `if (pi && (dl_policy(policy) || dl_policy(p->policy))) { cpuset_locked = true; cpuset_lock(); }`——与非原子调用者的契约一致；
- 退出路径改为先 `if (cpuset_locked) cpuset_unlock();`，再 `if (pi) rt_mutex_adjust_pi(p);`——只要 `cpuset_locked` 置位就一定解锁。

该方案不再推进，实际修复由 Mathieu Desnoyers 的 SCHED_DEADLINE 系列承担。

## 版本演进与当前进展

*current_version: v1（2026-11-25，`<20261125222729.1450842-1-elkin@google.com>`，单补丁）*。

- 11-25：v1 发出。
- 11-26：Juri Lelli 指出可能已被 Mathieu 的补丁覆盖（<a class="article-ref" href="/lkm/2026/11/26/sched-20261126-023-sched-core-avoid-atomic-cpuset-lock-in-sched-setscheduler.html">sched-20261126-023</a>）。
- 12-02（今天）：作者核对后确认完全被 Mathieu 的补丁覆盖，请维护者 drop 自己的补丁；本日结束，无 v2。

## Maintainer 意见与讨论焦点

- **Juri Lelli（sched/deadline 维护者）**：11-26 回复「Thanks for this, but I believe Mathieu's patch takes care of it already?」并给出 Mathieu 的补丁链接（`9194486f15bb0cb36b51e4525f471d1150c0d58b.1795115075.git.mathieu.desnoyers@efficios.com`）。
- **Elkin Cruz（作者）**：今天确认「Mathieu's patch completely covers this fix. Please drop my patch」，并感谢指点。
- 无分歧：双方一致同意该补丁由 Mathieu 的系列取代。

## 合入评估

*likelihood=rejected*。作者已主动请求 drop，确认被 Mathieu Desnoyers 的 SCHED_DEADLINE 系列补丁完全覆盖；本补丁不再推进。*blocking_issues*：无（已撤回）。*next_action*：维护者 drop 该补丁；关注 Mathieu 系列中对应修复的合入与 stable 回合即可。

## 效果评估

无性能/运行测试数据。作者自述修复由静态分析得出、未在硬件验证；逻辑上可消除 `cpuset_mutex` 在 `pi == false` 路径永久持有的死锁风险，但该修复现由 Mathieu 的系列实际测试与覆盖。

## 我可以参与的点

当前阶段暂无明显参与空间，可持续观察后续版本。（如仍想确认，可在 lockdep/DEBUG_MUTEXES 下用 SysRq-N + SCHED_DEADLINE 任务复测 Mathieu 系列合入后的行为，但本补丁本身无需跟进。）

## 参考链接

- 补丁原件: https://lore.kernel.org/all/20261125222729.1450842-1-elkin@google.com/
- Juri 的回复: https://lore.kernel.org/all/awgUBa_9VrhDahUt@jlelli-thinkpadt14gen4.remote.csb/
- Juri 引用的 Mathieu 补丁: https://lore.kernel.org/all/9194486f15bb0cb36b51e4525f471d1150c0d58b.1795115075.git.mathieu.desnoyers@efficios.com/
- Elkin 确认撤回（今天）: https://lore.kernel.org/all/20261202005924.3487311-1-elkin@google.com/
