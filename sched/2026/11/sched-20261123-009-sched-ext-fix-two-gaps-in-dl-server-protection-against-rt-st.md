# sched_ext: Fix two gaps in dl_server protection against RT starvation

## TL;DR

Hang Zhengyang 发 2 补丁修复 sched_ext 下 dl_server 保护 RT 饥饿的两个缺口：patch 1 在 full mode 关闭调度器时提前 attach fair_server（此前要等最后 `dl_server_swap_bw()` 循环，但任务早已回落到 fair；等待 RCU grace period 的 disable 会被被 RT 饿死的任务卡住直到 RT 停止）；patch 2 让 `enqueue_task_scx()` 每次入队都 `dl_server_start()`（此前只在 `nr_running` 0→1 时启动，而 disable 期间 `scx_claim_exit()` 置 aborting 后 DSQ 不再取任务、`nr_running` 保持 >0，停止的 ext_server 不会重启）。作者给出 8 vCPU KVM guest 上的复现/压测数据（patch 1 单独可把 37/300 stuck 降到 0/300；patch 2 单独仍会 hung，两补丁一起 6/7 stress 通过），并注明用 Claude Code 找问题、写补丁和测试。刚发出，暂无 review。

## 背景与问题

cover 说明两个问题都源于「本应有 dl_server 保护任务不被 RT 饿死，但 server 没在跑，被饿死的任务拖住 scheduler disable，直到 RT 停止才结束」。两者由同一个压力测试（scx_simple + CPU hotplug + stress-ng + SCHED_FIFO spinner）发现，互相独立。

**Patch 1 场景（full mode disable）**：full mode 的 enable 路径会 detach fair_server（因为无任务跑 fair 里）；`scx_root_disable()` 只在最后的 `dl_server_swap_bw()` 循环才重新 attach，但任务在此之前已回落到 fair：`scx_switching_all` 清除后新 fork 与 `sched_setscheduler()` 立即回 fair，switch 循环会搬其余任务。swap 之前 fair_server 无法启动，于是占着 CPU 的 RT 任务会饿死该 CPU 上的 fair 任务。同时 disable 路径在 `scx_fork_rwsem` 与 `scx_cgroup_ops_rwsem` 的 `percpu_down_write()` 中等待 RCU grace period；grace period 可以等一个被饿死的任务（PREEMPT_RCU 下被抢占的 reader，或 grace-period kthread 自己），因此 disable 无法完成直到 RT 任务停止。复现：加载 scx_simple，把 SCHED_NORMAL 任务（/proc walker、stress-ng --fork）和 SCHED_FIFO spinner 绑到 CPU 1，spinner 启动 50ms 后卸载调度器，disable 卡在：

```
  synchronize_rcu_normal+0x1da/0x1f0
  rcu_sync_enter+0x56/0x140
  scx_root_disable+0x230/0x420
  kthread_worker_fn+0xf0/0x270
```

直到 spinner 停止。期间等待 `scx_cgroup_lock()` 时还持有 `scx_fork_rwsem` 与 `cgroup_mutex`，fork 也被堵住。

**Patch 2 场景（ext_server 不重启）**：自 commit `a3a70caf7906 ("sched/deadline: Fix dl_server behaviour")` 起，ext_server 在一次 pick 找不到任务时停止，后续 wakeup 再重启；但 `enqueue_task_scx()` 只在 `rq->scx.nr_running` 从 0→1 时启动它。sched_ext 里 pick 可以在任务仍计入 rq 时找不到任务：disable 期间 `scx_claim_exit()` 设置 `sch->aborting`，此后 `scx_consume_dispatch_q()` 不再从调度器 DSQ 取任务，`nr_running` 保持 >0，没有 enqueue 会重启 server。占着 CPU 的 RT 任务于是饿死该 CPU 上的 sched_ext 任务。debug 内核的压力测试在 CPU hotplug 关闭 scx_simple 时命中：CPU 0 的 server 停止时仍有 3 个任务被计数，SCHED_FIFO spinner 占住 CPU 后有 15 个任务在等，其中一个正是 RCU grace-period kthread：

```
  rcu: rcu_preempt kthread starved for 65011 jiffies! ... ->state=R ->cpu=0
```

disable 等 `scx_fork_rwsem` 的 reader 而永不结束。

## 技术方案

- **Patch 1 `sched_ext: Attach fair_server before tasks fall back to fair on disable`**：在 `scx_root_disable()` 中，当 `was_switched_all` 为真、清除 `__scx_switched_all` / `scx_switching_all` 之前，对每个 possible CPU 取 `rq_lock_irqsave`、`update_rq_clock()` 后调用 `dl_server_attach_bw(&rq->fair_server)`；与 enable 路径在任务切入 ext 前先 attach ext_server 对称。若 root domain 放不下两个 server 的带宽，原来的 `dl_server_swap_bw()` 循环仍会在末尾 attach fair_server。`Fixes: e7b63427fdb4 ("sched_ext: Auto-register/unregister dl_server reservations")`，`Cc: stable@vger.kernel.org # v7.2+`。
- **Patch 2 `sched_ext: Start ext_server on every enqueue`**：`enqueue_task_scx()` 无条件调用 `dl_server_start(&rq->ext_server)`，不再以 `nr_running == 1` 为条件。对运行中的 server 该调用只清 `dl_defer_idle`；对已停止的 server，若它在本 period 运行过，会立刻重启并 reschedule CPU（即使下面跑的是 RT 任务）。代价是 pick 找不到任务期间每次 enqueue 多一次 pick，最多持续一个 server period（默认 1s）。作者回应 Peter Zijlstra 此前「是否只在任务到 local DSQ 时才启动」的疑问：不够，因为任务往往正是通过本 CPU 自己的 pick 才到 local DSQ，而该 pick 需要 server 跑起来；本补丁不覆盖另一 CPU 把任务派发到本 CPU local DSQ 的情形。`Fixes: cd959a356205 ("sched_ext: Add a DL server for sched_ext tasks")`，`Cc: stable@vger.kernel.org # v7.0+`。

## 版本演进与当前进展

*current_version: v1（2026-11-23，`<20261123-scx-dlsrv-v1-0-87c342d8246e@gmail.com>`，2 补丁）*。首版刚发出，暂无 review。

## Maintainer 意见与讨论焦点

- **Peter Zijlstra（sched 维护者，历史意见）**：patch 2 引用其此前问询（Link: `20260202195035.GG1282955@noisy.programming.kicks-ass.net`）：是否应只在任务到达 local DSQ 时才启动 server。作者在 commit message 中正面回应了该问题，认为该条件不足。
- 今日缓存无新的维护者回复。预期待关注：patch 2 会在无任务可 pick 期间引入每次 enqueue 一次额外 pick（最长一个 1s period）的代价，以及 hotplug/disable 路径上每次 enqueue 调 `dl_server_start()` 是否被接受；作者未在 bare metal 或其它调度器上测试，也未写 selftest（两个 hang 都依赖时序）。
- 无 NAK。

## 合入评估

*likelihood=medium*。两个缺口解释清晰、都带 `Fixes:` 与 Cc stable，且复现/压测数据支持「两补丁需一起用」；但刚发出无 review，作者自陈仅在 8 vCPU KVM guest（PREEMPT、PREEMPT_RCU、NO_HZ_FULL）上测过、未上裸机、未覆盖其它调度器、无 selftest。*blocking_issues*：① 等待 sched_ext 维护者（Tejun Heo）及 Peter 对 patch 2 热路径上额外 pick 的评估；② 需更广测试（bare metal、其它 scx 调度器）；③ 未解的星号案例（第 7 次 stress 在 2.5 分钟时 fork 卡 75s，原因未查明）。*next_action*：维护者评审并决定是否要求 selftest/更多平台数据，随后收进 sched_ext/for-7.4-fixes。

## 效果评估

作者自测（8 vCPU KVM guest，PREEMPT、PREEMPT_RCU、NO_HZ_FULL，sched_ext/for-7.4-fixes `8e156b9218f9`）：

| 测试 | 无补丁 | patch 1 | patch 2 | 两补丁 |
|---|---|---|---|---|
| patch 1 repro | 37/300 stuck | 0/300 | - | 0/300 |
| 同上 KASAN+lockdep | 3/100 stuck | 0/100 | - | 0/100 |
| stress, KASAN+lockdep | hung, 4 min | hung, 2-5 min | 1/3 hung | 6/7 ok [*] |
| stress, no debug | - | 2/2 ok | - | 3/3 ok |
| selftests | - | 38 ok, 2 skip | - | 38 ok, 2 skip |
| perf bench sched messaging | 1.849 s | - | - | 1.821 s |

每次 stress 运行 15 分钟；perf bench 为 `perf bench sched messaging -g 8 -l 1000` 在 scx_simple 下 15 次均值。`[*]` 第 7 次运行 2.5 分钟停止，一个 fork 在 scheduler enabled 下卡 75s 后继续，不是 disable hang，原因未找到。

代价数据：scheduler reload 时一个 CPU 上 ext_server 在 41ms 内重启并停止 238 次；在 scx_simple/scx_central 下同 CPU 有 RT spinner 时，patch 2 不改变重启次数也不改变 RT 任务失去的时间。

## 我可以参与的点

- **testing**：在 bare metal、其它 scx 调度器（scx_qmap/scx_central 等）与不同 PREEMPT_RT/NO_HZ_FULL 组合上复跑作者的复现与 15 分钟 stress，验证两补丁组合及 75s fork stall 是否复现。
- **review**：评估 patch 2 在每次 enqueue 调用 `dl_server_start()` 的开销与语义（尤其 `dl_defer_idle` 清除、RT 任务下 reschedule 的副作用），并分析那个未定位的 fork stall。
- **discussion**：帮忙确认「任务由另一 CPU 派发到本 CPU local DSQ」的缺口是否也需覆盖。

## 参考链接

- lore thread（cover）: https://lore.kernel.org/all/20261123-scx-dlsrv-v1-0-87c342d8246e@gmail.com/
- patch 1/2: https://lore.kernel.org/all/20261123-scx-dlsrv-v1-1-87c342d8246e@gmail.com/
- patch 2/2: https://lore.kernel.org/all/20261123-scx-dlsrv-v1-2-87c342d8246e@gmail.com/

---
id: sched-20261123-009
date: '2026-11-23'
subject: "sched_ext: Fix two gaps in dl_server protection against RT starvation"
subsystem: sched
type: fix
status: under_review
severity: high
thread_root_msgid: "<20261123-scx-dlsrv-v1-0-87c342d8246e@gmail.com>"
lore_url: "https://lore.kernel.org/all/20261123-scx-dlsrv-v1-0-87c342d8246e@gmail.com/"
authors: [Hang Zhengyang]
maintainers_involved: [Peter Zijlstra]
current_version: v1
patch_series:
  - version: v1
    msgid: "<20261123-scx-dlsrv-v1-0-87c342d8246e@gmail.com>"
    date: '2026-11-23'
    summary: "2 补丁：disable 提前 attach fair_server；每次 enqueue 启动 ext_server；附复现/压测数据"
    review_outcome: "刚发出，暂无新 review（作者回应 Peter 此前关于 local DSQ 的疑问）"
upstream_commit: null
fixes_commit: "e7b63427fdb4"
merged_branch: null
merge_assessment:
  likelihood: medium
  blocking_issues: ["等待 sched_ext 维护者与 Peter 评估 patch 2 的额外 pick 开销", "需 bare metal 与其它 scx 调度器测试", "第 7 次 stress 的 75s fork stall 原因未查明"]
  next_action: "维护者评审并决定是否要求 selftest/更多平台数据，随后收进 sched_ext/for-7.4-fixes"
contribution_opportunities:
  - kind: testing
    description: "在 bare metal、其它 scx 调度器与不同 PREEMPT/NO_HZ_FULL 组合复跑复现与 15 分钟 stress"
  - kind: review
    description: "评估每次 enqueue 调 dl_server_start 的开销与副作用，分析未定位的 75s fork stall"
  - kind: discussion
    description: "确认另一 CPU 派发到本 CPU local DSQ 的缺口是否需一并覆盖"
generated_at: "2026-11-24T09:00:00+08:00"
source_email_count: 3
related_articles: []
tags: [sched_ext, dl_server, rt]
---
