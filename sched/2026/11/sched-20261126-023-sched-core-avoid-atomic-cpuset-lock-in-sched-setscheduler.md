# sched/core: Avoid atomic cpuset_lock() in __sched_setscheduler()

## TL;DR

Elkin Cruz 发单补丁修 `__sched_setscheduler()` 在原子上下文里锁 mutex 的问题：Magic SysRq-N 触发 `normalize_rt_tasks()` 时持 `read_lock(&tasklist_lock)`（原子上下文）调用 `__sched_setscheduler(p, &attr, false, false)` 且 `pi == false`；若任务当前为 SCHED_DEADLINE，`__sched_setscheduler()` 仍会调用 `cpuset_lock()`（`mutex_lock(&cpuset_mutex)`），而退出时因 `cpuset_unlock()` 被 `if (pi)` 门控而永远不会解锁，导致 `cpuset_mutex` 永久持有。修复把 `cpuset_lock()` 同样以 `pi` 为条件，并在退出时只要 `cpuset_locked` 就调用 `cpuset_unlock()`。作者说明该问题由新的 Clang 静态分析检查发现、经分类与 AI 辅助撰写 commit message、只在 linux-next 上核对过、未在硬件上运行测试。**Juri Lelli 回复**：认为 Mathieu Desnoyers 的补丁可能已经覆盖该问题（并附上 Mathieu 第一系列某补丁的 lore 链接）；当日无更多讨论。

## 背景与问题

- 触发路径：Magic SysRq-N 调用 `normalize_rt_tasks()`，在原子上下文持 `read_lock(&tasklist_lock)`，对每个任务调用 `__sched_setscheduler(p, &attr, false, false)`——注意 `pi == false`。
- 问题点：`__sched_setscheduler()` 中条件为 `if (dl_policy(policy) || dl_policy(p->policy))` 时调用 `cpuset_lock()`（即 `mutex_lock(&cpuset_mutex)`）；当目标任务是 SCHED_DEADLINE（`dl_policy(p->policy)` 为真）时会在原子上下文（且 `tasklist_lock` 读锁下）锁 mutex。
- 后果：`__sched_setscheduler()` 尾部原代码是 `if (pi) { if (cpuset_locked) cpuset_unlock(); rt_mutex_adjust_pi(p); }`——因为 `pi == false`，`cpuset_unlock()` 被跳过，`cpuset_mutex` 永久保持锁定。
- `Fixes: 111cd11bbc54 ("sched/cpuset: Bring back cpuset_mutex")`；补丁 `Cc: stable@vger.kernel.org`。

## 技术方案

`kernel/sched/syscalls.c`（+5/-5）：

- 加锁条件改为 `if (pi && (dl_policy(policy) || dl_policy(p->policy))) { cpuset_locked = true; cpuset_lock(); }`——与非原子调用者的契约一致（`switched_from_dl()` 会在 rq/dl_bw 自旋锁下释放 deadline 利用率）；
- 退出路径改为先 `if (cpuset_locked) cpuset_unlock();`，再 `if (pi) rt_mutex_adjust_pi(p);`——只要 `cpuset_locked` 被置位就一定解锁。

作者备注：这是其在尝试新的 Clang 静态分析检查（针对 kernel bug class）时标记出的代码；findings 经人工 triage/fix，commit description 在 AI 辅助下起草，并对照 linux-next 核对（未做硬件运行测试）。

## 版本演进与当前进展

*current_version: v1（2026-11-25，`<20261125222729.1450842-1-elkin@google.com>`，单补丁）*。

- 11-25：补丁发出（v1）。
- 11-26（今天）：Juri Lelli 回复质疑是否已被 Mathieu 的补丁覆盖；作者未回应，无 v2。

## Maintainer 意见与讨论焦点

- **Juri Lelli（sched/deadline 维护者）**：回复「Thanks for this, but I believe Mathieu's patch takes care of it already?」并给出 Mathieu Desnoyers 邮件列表补丁的链接（`9194486f15bb0cb36b51e4525f471d1150c0d58b.1795115075.git.mathieu.desnoyers@efficios.com`）——暗示该问题可能已在 Mathieu 的 SCHED_DEADLINE 系列（其一补丁处理 policy/affinity 变更与 cpuset attach 的交互）中被修复，或至少与之重叠。
- 作者当日未回复；无明确 NAK，但方向是「考虑去重」。

## 合入评估

*likelihood=low*。维护者认为可能已被现有补丁覆盖，需作者先行核对与 Mathieu 补丁的关系；且该修复本身仅是静态分析发现、未经运行验证。

*blocking_issues*：① 与 Mathieu Desnoyers 补丁的功能重叠需澄清（是重复、互补还是修了不同子问题）；② 未做运行测试（作者明言）；③ 需确认 SysRq-N 原子上下文调用是否还有其它未受保护的 mutex 获取路径。

*next_action*：作者核对 Mathieu 的补丁并回帖说明是否重复/是否需要 rebase；维护者给出合并/丢弃意见。

## 效果评估

- 无性能/运行测试数据。逻辑上可消除 `cpuset_mutex` 在 `pi == false` 路径上永久持有的死锁风险（作者主观判断，未经实机验证）。

## 我可以参与的点

- **review**：核对 Mathieu 系列中「Make deadline policy and affinity changes wait for a cpuset attach」等补丁是否已涵盖 `normalize_rt_tasks()` 的 `pi == false` 场景；若未涵盖，指出具体差异。
- **testing**：在 DEBUG_MUTEXES/lockdep 下用 SysRq-N 配合一个 SCHED_DEADLINE 任务复现（未打补丁应报原子上下文锁睡眠/死锁），验证修复效果。
- **review**：顺着静态分析的线索检查 `__sched_setscheduler()` 中其它以 `if (pi)` 门控/未门控的锁与回调，确认没有同类遗留。

## 参考链接

- 补丁原件: https://lore.kernel.org/all/20261125222729.1450842-1-elkin@google.com/
- Juri 的回复: https://lore.kernel.org/all/awgUBa_9VrhDahUt@jlelli-thinkpadt14gen4.remote.csb/
- Juri 引用的 Mathieu 补丁: https://lore.kernel.org/all/9194486f15bb0cb36b51e4525f471d1150c0d58b.1795115075.git.mathieu.desnoyers@efficios.com/

---
id: sched-20261126-023
date: '2026-11-26'
subject: "sched/core: Avoid atomic cpuset_lock() in __sched_setscheduler()"
subsystem: sched
type: bug
status: under_review
severity: high
thread_root_msgid: "<20261125222729.1450842-1-elkin@google.com>"
lore_url: "https://lore.kernel.org/all/20261125222729.1450842-1-elkin@google.com/"
authors: [Elkin Cruz]
maintainers_involved: [Juri Lelli]
current_version: v1
patch_series:
  - version: v1
    msgid: "<20261125222729.1450842-1-elkin@google.com>"
    date: '2026-11-25'
    summary: "cpuset_lock() 以 pi 为条件，并在退出时只要 cpuset_locked 就 cpuset_unlock()，避免 SysRq-N 路径永久持有 cpuset_mutex"
    review_outcome: "Juri Lelli 认为 Mathieu 的补丁可能已覆盖；作者未回应"
upstream_commit: null
fixes_commit: "111cd11bbc54"
merged_branch: null
merge_assessment:
  likelihood: low
  blocking_issues:
    - "与 Mathieu Desnoyers 补丁的功能重叠需澄清"
    - "未经运行测试"
    - "需检查同路径其它未受保护的锁获取"
  next_action: "作者核对 Mathieu 补丁并说明是否重复；维护者给出合并/丢弃意见"
contribution_opportunities:
  - kind: review
    description: "核对 Mathieu 系列是否已涵盖 normalize_rt_tasks() 的 pi==false 场景并指出差异"
  - kind: testing
    description: "在 lockdep/DEBUG_MUTEXES 下用 SysRq-N + SCHED_DEADLINE 任务复现并验证修复"
  - kind: review
    description: "检查 __sched_setscheduler() 其它以 if (pi) 门控的锁/回调是否存在同类遗留"
generated_at: "2026-11-26T23:55:00+08:00"
source_email_count: 2
related_articles: []
tags: [deadline, cgroup, hang, crash]
---
