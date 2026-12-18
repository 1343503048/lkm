# sched/signal: Add helpers for using signal_struct to refer to a process

## TL;DR

Tejun Heo 在其 13 补丁系列中发出 patch 01/13《sched/signal: Add helpers for using signal_struct to refer to a process》：为「cgroup 通过 `signal_struct` 跟踪进程所在 cgroup，并沿 `signal_struct` 遍历 cgroup 内进程」做前置准备——把 `put_signal_struct()` 从 `fork.c` 导出，新增 `get_signal_struct()` 钉住遍历中的 `signal_struct`，并新增 `signal_get_leader()` 返回带引用的 leader（已被 reap 则返回 NULL）。今天（2026-12-14）Oleg Nesterov 给出 `Acked-by: Oleg Nesterov <oleg@redhat.com>`，并建议 `signal_get_leader()` 可简化为 `return get_pid_task(sig->pids[PIDTYPE_TGID], PIDTYPE_TGID);`。本日仅 patch 01 收到 review；系列其余 12 个补丁未获取到。

## 背景与问题

`signal_struct` 由进程的所有线程共享，生命周期与 thread group 一样长，但当前没有任何接口用它来指代一个「进程」：只有线程组内的任务各自持有对它的引用，`put_signal_struct()` 是 `fork.c` 内的 static 函数，且从 `signal_struct` 无法拿到 leader 任务。Tejun 的后续 cgroup 工作将通过 `signal_struct` 跟踪一个进程所在的 cgroup，并沿 `signal_struct` 遍历该 cgroup 的所有进程，因此需要先补充：
- 在 `fork.c` 之外取得/释放 `signal_struct` 引用的接口，用于在遍历中固定当前 `signal_struct`；
- 从 `signal_struct` 安全取得 leader 任务（带引用）的 helper，用于需要 task 指针的场景。

补丁说明（12-12 发出）给出的契约：`signal_struct` 可以代表它的进程，由进程全部线程共享，且至少与 thread group 同寿。

## 技术方案

patch 01/13（`include/linux/sched/signal.h` +25、`kernel/fork.c` +1/−1，共 26 insertions / 1 deletion）：

- **导出 `put_signal_struct()`**：`kernel/fork.c` 中 `static inline void put_signal_struct(struct signal_struct *sig)` 改为非 static 的 `void put_signal_struct(struct signal_struct *sig)`（内部仍是 `refcount_dec_and_test(&sig->sigcnt)` 后 `free_signal_struct(sig)`）；在 `include/linux/sched/signal.h` 声明。
- **`get_signal_struct()`**：`static inline struct signal_struct *get_signal_struct(struct signal_struct *sig)`，执行 `refcount_inc(&sig->sigcnt)` 后返回 `sig`；注释要求调用者必须已知 `@sig` 当前持有引用（例如来自它的某个任务）。
- **`signal_get_leader()`**：`static inline struct task_struct *signal_get_leader(struct signal_struct *sig)`，在 `guard(rcu)()` 下用 `pid_task(sig->pids[PIDTYPE_TGID], PIDTYPE_TGID)` 取 leader，若存在则 `get_task_struct(leader)` 后返回，否则返回 NULL（leader 已被 reap）。注释写明「return @sig's leader with a reference, or NULL if it was reaped」。
- 头文件添加整体注释：「A signal_struct can stand for its process. It is shared by all threads of the process and lasts at least as long as the thread group does.」

**今天 Oleg Nesterov 的建议**：`signal_get_leader()` 可直接写成

```c
	return get_pid_task(sig->pids[PIDTYPE_TGID], PIDTYPE_TGID);
```

（即复用 `get_pid_task()` 完成 RCU/pid 查找与取 task 引用，无需显式 `guard(rcu)()` + `pid_task()` + `get_task_struct()`），其余部分「looks obviously fine」。

## 版本演进与当前进展

*current_version: v1（2026-12-12，`<20261212013028.2105011-2-tj@kernel.org>`，作为 13 补丁系列的 patch 01/13）*。

- v1（2026-12-12）：Tejun Heo 发出 13 补丁系列，patch 01/13 为本 helper 补丁（`Cc: Oleg Nesterov`）；今日缓存仅包含 patch 01/13，其余补丁与 cover 未获取到。
- **2026-12-14（今天）**：Oleg Nesterov 回复 patch 01/13，给出 `Acked-by` 并建议用 `get_pid_task()` 简化 `signal_get_leader()`；无新版本。

## Maintainer 意见与讨论焦点

- **Oleg Nesterov（signal/fork 维护者/资深 reviewer）**：今天对 patch 01/13 明确表态 `Acked-by: Oleg Nesterov <oleg@redhat.com>`，称其为系列中唯一他能看懂的补丁且「looks obviously fine」；提出可选简化：`signal_get_leader()` 直接 `return get_pid_task(sig->pids[PIDTYPE_TGID], PIDTYPE_TGID);`。无反对意见。
- **Tejun Heo（作者）**：本日缓存无回复，是否采纳 `get_pid_task()` 简化待确认。
- **其他维护者（cgroup/sched 等）**：本日缓存无表态；系列其余 12 个补丁未在今日缓存中，其 review 状态未获取到。
- 无 NAK、无争议；唯一待定的是 `signal_get_leader()` 的实现写法（显式 RCU+pid_task+get_task_struct vs `get_pid_task()`）。

## 合入评估

*likelihood=high*（针对 patch 01/13 本身）。补丁小且职责清晰（导出已有 `put_signal_struct()` + 两个 helper），已获 signal/fork 资深维护者 Oleg Nesterov 的 `Acked-by`，唯一意见是可选的代码简化；作为 13 补丁系列的前置 helper，它本身没有明显技术障碍。但整个系列（另外 12 个补丁）的评审/合入情况未获取到，且 cgroup 侧新接口可能需要 cgroup 维护者（Tejun 本人为该领域维护者）与 sched 侧确认。*blocking_issues*：① 整个 13 补丁系列的其余补丁未在今日缓存、评审状态未获取到；② `signal_get_leader()` 是否采纳 `get_pid_task()` 简化；③ 需要 cgroup/sched 维护者确认后续接口命名与语义。*next_action*：Tejun 按 Oleg 建议简化（或说明保留现实现的理由），随系列其余补丁继续推进评审。

## 效果评估

暂无效果数据（纯 helper/重构前置补丁，无性能或行为指标；邮件中未给出测试数据，本日缓存亦无相关基准）。作者在 12-12 补丁说明中仅陈述后续 cgroup 将使用这些 helper 做进程 cgroup 跟踪与遍历。

## 我可以参与的点

- **review**：审阅 `signal_get_leader()` 的引用/生命周期语义——`pid_task()` 在 `guard(rcu)()` 下取 leader 后 `get_task_struct()` 与 Oleg 的 `get_pid_task()` 写法是否等价（尤其 leader reap 竞态、`PIDTYPE_TGID` 查找与 `RCU` 读锁作用域），并检查调用者在 `signal_struct` 与 leader 引用之间是否可能 deadlock 或泄漏。
- **discussion**：在列表回应 `signal_get_leader()` 的简化建议，确认采用 `get_pid_task()` 后是否还需保留 `guard(rcu)()` 注释与 `pid_task` 契约说明。
- **testing**：结合系列后续 cgroup 进程遍历补丁（未在今日缓存），测试 exec/exit/线程组 leader reap 并发下 `get_signal_struct()`/`signal_get_leader()` 的引用计数与 RCU 正确性（KASAN/refcount 检查）。
- **review**：追踪该 13 补丁系列后续版本，检查 cgroup 通过 `signal_struct` 引用进程时对 `put_signal_struct()` 导出范围与头文件依赖的影响。

## 参考链接

- Oleg Nesterov 的 Acked-by 与简化建议（今天）: https://lore.kernel.org/all/ax_psgvWUO5g8MqB@redhat.com/
- patch 01/13（被回复，12-12）: https://lore.kernel.org/all/20261212013028.2105011-2-tj@kernel.org/
- 系列 cover 0/13（引用中出现，12-12）: https://lore.kernel.org/all/20261212013028.2105011-1-tj@kernel.org/
- 其余 12 个补丁与 cover 正文: 未获取到
- tip-bot commit / stable backport: 未获取到

---
id: sched-20261214-009
date: '2026-12-14'
subject: "sched/signal: Add helpers for using signal_struct to refer to a process"
subsystem: sched
type: feature
status: under_review
severity: low
thread_root_msgid: "<20261212013028.2105011-1-tj@kernel.org>"
lore_url: "https://lore.kernel.org/all/20261212013028.2105011-1-tj@kernel.org/"
authors: [Tejun Heo]
maintainers_involved: [Oleg Nesterov]
current_version: v1
patch_series:
  - version: v1
    msgid: "<20261212013028.2105011-2-tj@kernel.org>"
    date: '2026-12-12'
    summary: "patch 01/13：导出 put_signal_struct()，新增 get_signal_struct()/signal_get_leader() 供 cgroup 以 signal_struct 指代和遍历进程"
    review_outcome: "12-14 Oleg Nesterov 给 Acked-by 并建议 signal_get_leader() 用 get_pid_task() 简化；系列其余补丁未在缓存"
upstream_commit: null
fixes_commit: null
merged_branch: null
merge_assessment:
  likelihood: high
  blocking_issues:
    - "系列其余 12 个补丁未在今日缓存，评审状态未获取到"
    - "signal_get_leader() 是否采纳 get_pid_task() 简化待作者确认"
    - "需 cgroup/sched 维护者确认后续接口"
  next_action: "Tejun 按 Oleg 建议简化或说明理由，并推进系列其余补丁评审"
contribution_opportunities:
  - kind: review
    description: "审 signal_get_leader() 的 RCU/get_task_struct 生命周期与 get_pid_task() 等价性、leader reap 竞态"
  - kind: discussion
    description: "回应是否采用 get_pid_task() 简化及保留 guard(rcu)/pid_task 契约说明"
  - kind: testing
    description: "结合后续 cgroup 进程遍历补丁测试 exec/exit/leader reap 并发下引用计数与 RCU 正确性"
  - kind: review
    description: "追踪 13 补丁系列后续版本与 put_signal_struct 导出范围/头文件依赖"
generated_at: "2026-12-14T23:59:00+08:00"
source_email_count: 1
related_articles: []
tags: [cgroup]
---
