# sched_ext: Don't skip NONE tasks in sched_ext_dead()

## TL;DR

Chris Mason 修 sched_ext 的一处 use-after-free：`sched_ext_dead()` 对处于 `SCX_TASK_NONE` 的任务直接跳过，而 `scx_fail_parent()`→`scx_punt_task()` 会留下一个 `p->scx.sched` 仍指向父调度器的 NONE 任务，父 `scx_sched` 被 RCU 释放后仍被解引用。v1 删除该跳过分支（每个死亡任务都取 rq lock、调 `scx_disable_and_exit_task()` 并置 `SCX_TASK_DEAD`）；Andrea Righi 认可分析但要求加 `SCX_DISABLED` 快路径避免无 BPF 调度器时的额外 rq lock，并指出 `scx_rehome_task()` 的无锁 NONE 窗口本身也是竞态；v2 合并两点，当日即被 Tejun Heo 以 `scoped_guard(task_rq_lock)` 改写后合入 `sched_ext/for-7.4-fixes`（并加 `Cc: stable # v7.1+`）。

## 背景与问题

`p->scx.sched` 的任务不持有其 sched 的引用，因此 sched 被释放前必须清掉 `p->scx.sched`。原 `sched_ext_dead()` 只在任务状态不是 `SCX_TASK_NONE` 时才做这件事，而 `scx_fail_parent()` 会通过 `scx_punt_task()` 留下一个活着的 NONE 任务且 `p->scx.sched = parent`：

```
    scx_sub_disable(sub)
      __scx_init_task(parent) fails
      scx_fail_parent()
        scx_punt_task(parent, p)      NONE, p->scx.sched = parent
    sched_ext_dead(p)
      list_del_init()                 p is off scx_tasks
      state is NONE                   p->scx.sched stays
    scx_root_disable(parent)
      scx_task_iter_next_locked()     doesn't visit p
    scx_sched_free_rcu_work()
      kfree(parent)
    scx_bpf_select_cpu_and(p)         a new root has a sub-sched
      scx_error(p->scx.sched)
```

触发条件：cgroup sub-sched 启用/禁用路径中 `__scx_init_task(parent)` 失败（`scx_fail_parent()`），随后该任务死亡，再在另一个 root 上启用带 sub-sched 的调度器时调 `scx_bpf_select_cpu_and()`。结果是 `scx_sched` 被 RCU 释放后仍被读取——v2 的 KASAN 报告为 `slab-use-after-free in scx_vexit()`，释放栈 `kfree → scx_sched_free_rcu_work`，调用栈 `scx_vexit → __scx_exit → scx_bpf_select_cpu_and → bpf_prog_test_run_syscall`。

第二个问题是 `sched_ext_dead()` 在无 rq lock 下读任务状态，可与 `scx_rehome_task()` 竞态——后者在持 rq lock 但不持 `scx_tasks_lock` 时短暂经过 NONE：

```
    scx_sub_disable(sub)              sched_ext_dead(p)
    ====================              =================
    task_rq_lock(p)
    scx_rehome_task(parent, p)
      scx_disable_and_exit_task()
        state = NONE
                                      state is NONE, skip
      p->scx.sched = parent
```

（该窗口不限于 `ops.init_task()` 失败的情况，Andrea 指出即使没有任何失败也可能命中。）

引入该行为的提交：`Fixes: 337ec00b1d9c ("sched_ext: Implement cgroup sub-sched enabling and disabling")`。

## 技术方案

- **v1**（1 个补丁，`kernel/sched/ext/ext.c`，+11/-13）：删掉 `sched_ext_dead()` 里的 `if (scx_get_task_state(p) != SCX_TASK_NONE)` 跳过分支，让每个死亡任务都在 `task_rq_lock()` 下（除 `SCX_TASK_INIT_BEGIN` 外）调用 `scx_disable_and_exit_task(scx_task_sched(p), p)` 并置 `SCX_TASK_DEAD`；同步更新注释（原注释称「NONE tasks need no marking: cgroup iteration is only used from sub-sched paths…」）。作者自述这是 AI 生成的修复（"This is an AI generated fix, on top of v7.4-rc5"），并提示「It makes every exiting task take its rq lock in sched_ext_dead(), even without a BPF scheduler loaded. I haven't benchmarked that.」
- **Andrea Righi 的建议（采纳进 v2）**：在 `scx_tasks_lock` 范围内、移除 `scx_tid_hash` 之后加 fast path——若 `scx_enable_state() == SCX_DISABLED` 则只 `scx_set_task_state(p, SCX_TASK_DEAD); return;`，跳过 rq lock（此时 `@p` 已 off `scx_tasks`，不会被并发的 root enable 捡到）；并建议在 commit message 里补上 `scx_rehome_task()` 的 NONE 窗口案例。
- **v2**（`kernel/sched/ext/ext.c`，+22/-15）：
  - 在 `scx_tasks_lock` 块内加入 `SCX_DISABLED` 快路径；
  - 无条件走 `task_rq_lock()` → `if (scx_get_task_state(p) != SCX_TASK_INIT_BEGIN) scx_disable_and_exit_task(...)` → `scx_set_task_state(p, SCX_TASK_DEAD)`；
  - 更新 `scx_task_iter_next_locked()` 与 `sched_ext_dead()` 的注释，说明 `%SCX_TASK_DEAD` 现在也会在 disabled 时于 `scx_tasks_lock` 下设置。
- **Tejun 合入时改写**：把 `sched_ext_dead()` 的 rq 锁转换成 `scoped_guard(task_rq_lock, p) { ... }`，删除局部 `struct rq_flags rf; struct rq *rq;`，并加 `Cc: stable@vger.kernel.org # v7.1+`。
- 设计取舍：保留「所有死亡任务都清理 sched」的语义以保证 `scx_task_iter_next_locked()` 与 sub-sched 路径的一致性，只在 `SCX_DISABLED` 全局状态下以状态机快路径规避退出路径的额外 rq lock 开销；在 BPF 调度器已加载时，退出任务通常本来就是 READY/ENABLED，本来就取 rq lock，因此不引入新开销。

## 版本演进与当前进展

*current_version: v2（2026-12-04，`<20261204091840.14930-1-mason@kernel.org>`，单补丁）*。

- v1（2026-12-04 04:28，`<20261203202815.32456-1-mason@kernel.org>`）：删除 NONE 跳过分支，AI 生成修复，无额外快路径。
- 2026-12-04 06:45 Andrea Righi 回复：认可分析（「The analysis makes sense to me.」），对「无 BPF 调度器时每个退出任务都取 rq lock」表示担忧，附 `SCX_DISABLED` 快路径 diff，并指出 `scx_rehome_task()` 的无锁 NONE 窗口也是竞态。
- v2（2026-12-04 22:34，`<20261204091840.14930-1-mason@kernel.org>`）：采纳快路径与注释/描述更新，附两路径的 KASAN 复现结果。
- 2026-12-04 23:37 Tejun Heo 回复：**Applied to sched_ext/for-7.4-fixes**，改为 `scoped_guard(task_rq_lock)` 并加 `Cc: stable # v7.1+`。

## Maintainer 意见与讨论焦点

- **Andrea Righi（sched_ext 维护者）**：认可根因分析；唯一实质意见是无 BPF 调度器时所有退出任务都取 rq lock 的代价（「Yeah, this is a bit concerning」），并给出 `scx_enable_state() == SCX_DISABLED` 快路径实现；另外补充了一条作者未写的竞态路径（`scx_rehome_task()` 在 rq lock 下、不持 `scx_tasks_lock` 短暂经过 NONE），以及「作者补丁同时修掉了该场景，且快路径不会重新引入」。两条建议均被 v2 采纳，无 NAK。
- **Tejun Heo（sched_ext 主维护者）**：直接合入 `sched_ext/for-7.4-fixes`，只做机械改写（`scoped_guard(task_rq_lock)`）并补充 stable 标签（`# v7.1+`），无技术异议。
- **Chris Mason（作者）**：坦承未 benchmark v1 的额外锁开销，v2 用快路径回应；自述修复由 AI 生成并已用 KASAN 复现两条路径。

## 合入评估

*likelihood=merged*。已合入 `sched_ext/for-7.4-fixes`（`merged_branch=sched_ext/for-7.4-fixes`，合入时带 `Cc: stable@vger.kernel.org # v7.1+`，`Fixes: 337ec00b1d9c`，无冲突意见）。*blocking_issues*：无。*next_action*：无需再动作；关注该补丁进入 for-7.4 合并窗口与 v7.1+ stable 回退，以及 Tejun 改写后的版本是否与作者的 KASAN 复现环境一致。

## 效果评估

- 作者的 KASAN 复现（v2 commit message）：被 `scx_punt_task()` 留下的任务 **10/10 次**命中 bug；`scx_rehome_task()` 竞态 **8/3,168 次**命中；加本补丁后两条路径均不复现，sched_ext selftests 全部通过。
- 典型 KASAN 报告：
  `BUG: KASAN: slab-use-after-free in scx_vexit+0xe9/0x100`，调用链 `scx_vexit → __scx_exit → scx_bpf_select_cpu_and → bpf_prog_test_run_syscall`，释放方 `kfree → scx_sched_free_rcu_work`，由 task 73 触发。
- 性能代价：作者明确表示未对「无 BPF 调度器时退出任务额外取 rq lock」做 benchmark（未见性能数据）；v2 的 `SCX_DISABLED` 快路径用于消除该顾虑。

## 我可以参与的点

- **testing**：在 `for-7.4-fixes` + KASAN/lockdep 上独立复跑作者的复现（cgroup sub-sched 启用失败 + 任务退出 + 新 root 带 sub-sched 调 `scx_bpf_select_cpu_and()`），并补测 `scx_rehome_task()` 竞态；同时 benchmark 无 BPF 调度器时 fork/exit 密集负载确认 `SCX_DISABLED` 快路径没有可观测开销。
- **review**：审阅 Tejun 的 `scoped_guard(task_rq_lock)` 改写与 v2 的 `SCX_DISABLED` 快路径之间的交互：`scx_tasks_lock` 下设置 `SCX_TASK_DEAD` 与 `scx_task_iter_next_locked()` 读该状态是否存在需要额外内存序的地方。
- **extend**：同类「任务状态无锁读取 vs `scx_rehome_task()`/sub-sched 路径」的窗口可做一次系统性审查（`sched_ext_dead()` 之外是否还有别处无 rq lock 判断 NONE）。

## 参考链接

- v1 补丁: https://lore.kernel.org/all/20261203202815.32456-1-mason@kernel.org/
- Andrea Righi v1 评审与快路径 diff: https://lore.kernel.org/all/axHw8narViIjBWHC@gpd4/
- v2 补丁（含 KASAN 数据）: https://lore.kernel.org/all/20261204091840.14930-1-mason@kernel.org/
- Tejun Heo 合入（scoped_guard + stable 标签）: https://lore.kernel.org/all/6aabb6d7293b3ecd8a6eb97edff93d92@kernel.org/
- tip-bot commit: 未获取到
- stable backport: 未获取到（Tejun 合入时标注 `Cc: stable@vger.kernel.org # v7.1+`）

---
id: sched-20261204-005
date: '2026-12-04'
subject: "sched_ext: Don't skip NONE tasks in sched_ext_dead()"
subsystem: sched
type: fix
status: merged_tip
severity: high
thread_root_msgid: "<20261203202815.32456-1-mason@kernel.org>"
lore_url: "https://lore.kernel.org/all/20261203202815.32456-1-mason@kernel.org/"
authors: [Chris Mason]
maintainers_involved: [Andrea Righi, Tejun Heo]
current_version: v2
patch_series:
  - version: v1
    msgid: "<20261203202815.32456-1-mason@kernel.org>"
    date: '2026-12-04'
    summary: "删除 sched_ext_dead() 对 SCX_TASK_NONE 任务的跳过，所有死亡任务都清 sched 并置 SCX_TASK_DEAD"
    review_outcome: "Andrea 认可分析，要求加 SCX_DISABLED 快路径并补充 scx_rehome_task() 竞态说明"
  - version: v2
    msgid: "<20261204091840.14930-1-mason@kernel.org>"
    date: '2026-12-04'
    summary: "加入 SCX_DISABLED 快路径、补充 scx_rehome_task() 竞态描述与注释更新；附两条路径 KASAN 复现数据"
    review_outcome: "Tejun 以 scoped_guard(task_rq_lock) 改写并合入 sched_ext/for-7.4-fixes，加 Cc: stable # v7.1+"
upstream_commit: null
fixes_commit: "337ec00b1d9c"
merged_branch: "sched_ext/for-7.4-fixes"
merge_assessment:
  likelihood: merged
  blocking_issues: []
  next_action: "无需再动作；跟踪进入 for-7.4 合并窗口与 v7.1+ stable 回退"
contribution_opportunities:
  - kind: testing
    description: "在 for-7.4-fixes + KASAN 上复跑 cgroup sub-sched 失败与 scx_rehome_task() 两条路径，并 benchmark 无 BPF 调度器时 fork/exit 开销"
  - kind: review
    description: "审阅 Tejun 的 scoped_guard(task_rq_lock) 改写与 SCX_DISABLED 下设置 SCX_TASK_DEAD 的交互与内存序"
  - kind: extend
    description: "系统审查 sched_ext 中其它无 rq lock 判断任务状态与 sub-sched 路径的竞态窗口"
generated_at: "2026-12-04T23:59:00+08:00"
source_email_count: 4
related_articles: []
tags: [sched_ext, cgroup, crash]
---
