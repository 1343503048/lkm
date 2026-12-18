# sched: Fix the sysrq-n resets and the rt/dl wait statistics

## TL;DR
Mathieu Desnoyers 发 v1 七补丁系列，修 sysrq-n（`normalize_rt_tasks()`）与 RT/DL schedstats 的两类统计错误：① sysrq-n 仍把用户任务的 `exec_start` 与 schedstats 起始时间清零，而自 `3e51f33fcc7f` 起 runqueue clock 不再清零，导致运行中任务被按「开机以来时间」计费、跨 sysrq-n 的睡眠/等待被丢失（patch 1/6 保留 `exec_start` 与 wait/sleep/block start，patch 7 加 selftest）；② 开启 schedstats 时 `/proc/<pid>/sched` 可把 RT/DL 等待显示为近似 uptime，并漏掉 deadline 任务的 sleep（patch 2 跳过无起始时间的 wait、patch 3 在 deadline dequeue 时恢复更新 schedstats、patch 4 仅对在 dl_rq 上等待的任务启动 wait、patch 5 把 deadline wait 启动移到 runtime 更新之后）。补丁 1-6 面向 stable，patch 6 需 v7.1+；作者在 VM 中逐补丁验证并给出大量具体复现数字，称无 case 修复后复发。属新系列 v1，暂无 review。

## 背景与问题
`sysrq-n` 会调用 `normalize_rt_tasks()`：它把每个用户任务的 `exec_start` 以及 `wait_start`/`sleep_start`/`block_start` 设为 0，并把 RT/Deadline 任务切换为 SCHED_NORMAL。commit `dd41f596cda0 ("sched: cfs core code")` 当初同时把 runqueue clock 与 CFS fair clock 归零，所以 0 与时钟匹配；`3e51f33fcc7f ("sched: add optional support for CONFIG_HAVE_UNSTABLE_SCHED_CLOCK")` 让 runqueue clock 跟随 `sched_clock_cpu()` 并移除了时钟清零，却保留了这些起始时间的清零。从此：

- 非运行任务下次被 pick 时会获得新的 `exec_start`，但运行中任务不会；其下一次 runtime 更新会把「自开机以来」的时间全算给它。
- 起始时间为 0 在语义上表示「没有进行中的 sleep/wait」，所以清零使 `/proc/<pid>/sched` 丢失 sysrq-n 时刻进行中的 sleep/wait。
- 同时 RT/DL 的 schedstats 实现遗漏了若干更新（源自公平类但没有「无起始时间则跳过」保护，以及 deadline dequeue 后不再调用 `update_stats_dequeue_dl()` 等），导致等待时间可膨胀到 uptime、deadline 任务 sleep 不计数。

patch 1 的问题症状（作者在约 60s uptime 实测）：运行中 SCHED_FIFO 任务 CPU time 跳增约 60s；运行中 SCHED_OTHER nice 0 任务获得同样计费后约 60s 不运行（同 CPU busy 任务抢占总带宽；`cpu.max` 50ms/100ms 的 cgroup 被节流约 2×uptime）；运行中 SCHED_DEADLINE（100us/1ms）0-lag time 被推前约 10×uptime，root domain 在此期间保有该任务带宽，新 DL 任务如需该带宽会 EBUSY（读代码发现）。

## 技术方案
7 补丁（4 files，+248/−12，基于 tip sched/core）：

- **patch 1/7 `sched: Keep the exec_start of a running task in normalize_rt_tasks()`**（`kernel/sched/core.c`，-1）：删除 `p->se.exec_start = 0;`，运行中任务只被计其实际运行时间。`Fixes: 3e51f33fcc7f`，`Cc: stable`。
- **patch 2/7 `sched/rt,dl: Skip a wait with no start time in the schedstats`**（`rt.c`、`deadline.c`，+17/−1）：在 `update_stats_wait_end_rt()` 与 `update_stats_wait_end_dl()` 增加 `schedstat_val(stats->wait_start)` 非 0 判断，无起始时间（schedstats 开启前开始、sysrq-n 清零、写 `/proc/<pid>/sched` 清零、proxy execution 下被 pick 但非 `rq->curr` 的 wait 等）直接跳过，与 fair 类 `update_stats_wait_end_fair()` 对齐（`Fixes: 57a5c2dafca8`、`b5eb4a5f6521`、`c0e1832ba6da`）。必须先于 patch 3/4，因为后两者会增加「结束的 wait 无起始时间」的情形。
- **patch 3/7 `sched/deadline: Update the schedstats when a deadline task is dequeued`**（`deadline.c`，+5/−3）：在 `dequeue_task_dl()` 重新调用 `update_stats_dequeue_dl(&rq->dl, &p->dl, flags)`，使 deadline 任务的 sleep/block 被记录且等待被 dequeue 中断时能正确结束 wait。`Fixes: 63ba8422f876`、`c0e1832ba6da`；依赖 patch 2。
- **patch 4/7 `sched/deadline: Start a schedstats wait only for a waiting task`**（`deadline.c`，+10/−5）：`enqueue_task_dl()` 中把 `update_stats_wait_start_dl(dl_rq, dl_se)` 移到 `enqueue_dl_entity(dl_se, flags)` 之后，且仅在 `on_dl_rq(dl_se) && !task_current_donor(rq, p)` 时启动 wait（被 pick 运行的任务与 throttled 后不在 dl_rq 上的任务不算等待）。修复 boosted owner 再次 enqueue 与 throttled 唤醒后 replenishment enqueue 时 `__update_stats_wait_start()` 把旧 wait_start 误当已等待时间导致 wait_max 接近 uptime 的问题。`Fixes: b5eb4a5f6521`。
- **patch 5/7 `sched/deadline: Start the schedstats wait after the runtime update`**（`deadline.c`，+5/−4）：`put_prev_task_dl()` 把 `update_curr_dl(rq)` 移到 `update_stats_wait_start_dl()` 之前，使 `update_curr_dl()` 刚 throttle 的任务不再启动 wait（此前 wait_start 残留，replenish 后再 enqueue 重新开始 wait 时导致 wait_max/wait_sum 接近 uptime）。`Fixes: b5eb4a5f6521`。
- **patch 6/7 `sched: Keep the schedstats start times in normalize_rt_tasks()`**（`core.c`，-4；`deadline.c`/`rt.c` 注释微调）：删除 `normalize_rt_tasks()` 对 `wait_start`/`sleep_start`/`block_start` 的清零，使跨 sysrq-n 的 sleep/wait 从真实开始时间计数。依赖 patch 3（否则切换到 SCHED_NORMAL 时的 dequeue 未结束 wait，下一次 fair wait 会把 wait_start 当已等待时间）；`Fixes: 3e51f33fcc7f`，`Cc: stable # 7.1.x`（需要 v7.1+ 的 `c0e1832ba6da`）。
- **patch 7/7 `selftests/sched: Test sysrq-n on a running deadline task`**：在 `deadline_switch_test.c` 增加 `sysrq_running_task` 用例：50ms/100ms deadline 任务自旋，在进入 SCHED_DEADLINE 5ms 后写 sysrq-n，验证 3 个 period 后 root domain `total_bw` 不高于进入前（通过 `/sys/kernel/debug/sched/debug` 读 `dl_rq[cpu]` 的 `.dl_bw->total_bw`；读不到则 skip）。

Backport/基线说明：patch 1-6 面向 stable；v7.2 之前部分补丁需上下文调整，patch 4 在 v7.2 前还需代码变化（`enqueue_task_dl()` 在 `96a6988fb595` 前没有 `dl_se`/`dl_rq` 局部变量），v6.13 前还需 `task_current_donor()`（`af0c8b2bf67b` 引入）。patch 4 与 v14 deadline bandwidth 系列 patch 22/39 改同一批行（`git am -3` 可合并）；patch 7 与 patch 39/39 冲突（fixup：保留新代码，删除本地 `report()`）。作者注明系列在 LLM 协助下开发。

## 版本演进与当前进展
*current_version: v1（2026-12-10，`<20261210144311.615876-1-mathieu.desnoyers@efficios.com>`，7 补丁）*。

- 2026-12-10（今天）：v1 7 补丁发出（cover + 1/7–7/7 全在缓存中）；cover 列出逐补丁动机、Fixes、backport 适用性、与 v14 deadline bandwidth 系列的冲突说明，以及逐补丁 VM 测试结果。本日缓存未获取到任何 review 回复、无 v2。

## Maintainer 意见与讨论焦点
本日缓存暂无任何维护者或资深 reviewer 的回复（无 sched/core、sched/deadline、sched/rt 维护者表态）；无 NAK。作者在 cover 主动标出的潜在评审焦点：① patch 2 先于 patch 3/4 的必要性；② patch 6 对 patch 3 与 v7.1 `c0e1832ba6da` 的依赖及 v7.0 回退路径；③ patch 4/7 与 v14 deadline bandwidth 系列的上下文/冲突处理；④ selftest 依赖 `/sys/kernel/debug/sched/debug` 可读性并在不可读时 skip。是否有人反对目前未获取到。

## 合入评估
*likelihood=medium*。系列定位清晰、根因与每个修复都有具体代码路径与 VM 复现数据，多个补丁带 `Fixes`/`Cc: stable` 与精确 backport 版本说明，作者还给了 selftest；但 v1 尚未获任何维护者 review，跨 core/rt/deadline 三块并有 backport 与 v14 系列冲突需要维护者（Peter/Juri 等）确认。*blocking_issues*：① 尚无 sched 维护者 review；② 与 v14 deadline bandwidth 系列的 patch 冲突/合并顺序待确认（patch 4 与 22/39，patch 7 与 39/39）；③ stable backport 建议（尤其 patch 6 需 v7.1+、patch 4 的版本内代码调整）需 stable 维护者与原作者确认；④ patch 2 对「无起始时间则丢弃该段等待时间」的取舍（sysrq-n 前的等待时间会丢失）需社区接受。*next_action*：等待 Peter Zijlstra / Juri Lelli / 其他 reviewer 评审；作者按意见调整 backport 策略或拆分/重排；可在 v14 系列落地前先处理冲突。

## 效果评估
作者在 VM 中逐补丁测试（除 patch 6 的 v7.0 情形），称修复后没有用例再次失败：
- **patch 1**（约 60s uptime 写 sysrq-n）：修复前运行中 SCHED_FIFO CPU time 跳增约 60s；SCHED_OTHER nice 0 同样增加约 60s 后约 60s 不运行；cgroup `cpu.max` 50ms/100ms 被节流约 2×uptime；SCHED_DEADLINE 100us/1ms 的 0-lag time 被推前约 10×uptime，root domain 保留带宽直到那时，新 DL 任务可能 EBUSY。
- **patch 2**：修复前 schedstats 开启时正在等待的 SCHED_FIFO/SCHED_DEADLINE 任务、或等待中 sysrq-n 的 SCHED_FIFO 任务，`wait_max` 与 `wait_sum` 增长约 uptime。
- **patch 3**：修复前 deadline 任务以 50ms 睡眠时 `sleep_max` 始终为 0；在 63s uptime 时被 dequeue 中断的等待任务 `wait_max` 达 63s；修复后正确记录 sleep/block 并结束等待。
- **patch 4**：修复前 PI boost 的 SCHED_OTHER owner 与 throttled 唤醒的 deadline 任务 `wait_max` 接近 uptime；修复后仅真正等待（on dl_rq 且非 current donor）才启动 wait。
- **patch 5**：修复前 RT/DL 自旋任务被抢占后 `wait_max` 接近 uptime（30 次运行中 24 次出现），开启 HRTICK_DL 后 20 次中 1 次；修复后不再出现。
- **patch 6**：修复前跨 sysrq-n 睡或 block 3s 的任务 `sleep_max`/`block_max` 为 0、SCHED_FIFO 丢失 1s 等待；修复后从真实开始计数。
- **patch 7 selftest**：在 tip sched/core 无 patch 1 时 `sysrq_running_task` 9/9 次失败（total_bw 保持比进入前多该任务带宽），打补丁后 53/53 通过。

## 我可以参与的点
- **testing**：在 v7.2/v6.13/v7.0 等不同基线及 `CONFIG_SCHED_PROXY_EXEC`、`CONFIG_SCHED_STATS` 开关组合下复跑作者的 VM 用例与 `sysrq_running_task` selftest，验证 backport 版本调整（patch 4 的局部变量与 `task_current_donor()`、patch 6 对 `c0e1832ba6da` 的依赖）确实正确，并把结果/通过日志回帖。
- **review**：审阅 patch 2 的「无起始时间则跳过」语义是否会在 proxy execution / `sched_setattr()` / throttle-dequeue 组合下漏记合法等待；核对 patch 7 与 v14 deadline bandwidth 系列 patch 39/39 的冲突 fixup 是否保留全部测试断言。
- **new_patch**：若社区关注丢失 sysrq-n 前已等待时长，可基于 patch 2 设计保留部分统计的替代方案（例如记录 sysrq-n 时刻并作特殊处理），或补充 `util_sum` 类边界测试。
- **discussion**：在列表上整理 `normalize_rt_tasks()` 是否应继续重置这些字段的语义（是否保留 0 表示无 wait 的不变量 versus 保留跨 sysrq-n 的真实等待），帮助维护者形成结论。

## 参考链接
- v1 cover: https://lore.kernel.org/all/20261210144311.615876-1-mathieu.desnoyers@efficios.com/
- patch 1/7: https://lore.kernel.org/all/20261210144311.615876-2-mathieu.desnoyers@efficios.com/
- patch 2/7: https://lore.kernel.org/all/20261210144311.615876-3-mathieu.desnoyers@efficios.com/
- patch 3/7: https://lore.kernel.org/all/20261210144311.615876-4-mathieu.desnoyers@efficios.com/
- patch 4/7: https://lore.kernel.org/all/20261210144311.615876-5-mathieu.desnoyers@efficios.com/
- patch 5/7: https://lore.kernel.org/all/20261210144311.615876-6-mathieu.desnoyers@efficios.com/
- patch 6/7: https://lore.kernel.org/all/20261210144311.615876-7-mathieu.desnoyers@efficios.com/
- patch 7/7: https://lore.kernel.org/all/20261210144311.615876-8-mathieu.desnoyers@efficios.com/
- tip-bot commit: 未获取到
- stable backport: 未获取到

---
id: sched-20261210-011
date: '2026-12-10'
subject: "sched: Fix the sysrq-n resets and the rt/dl wait statistics"
subsystem: sched
type: fix
status: under_review
severity: medium
thread_root_msgid: "<20261210144311.615876-1-mathieu.desnoyers@efficios.com>"
lore_url: "https://lore.kernel.org/all/20261210144311.615876-1-mathieu.desnoyers@efficios.com/"
authors: [Mathieu Desnoyers]
maintainers_involved: []
current_version: v1
patch_series:
  - version: v1
    msgid: "<20261210144311.615876-1-mathieu.desnoyers@efficios.com>"
    date: '2026-12-10'
    summary: "7 补丁：保留 sysrq-n 下 exec_start 与 schedstats start times；RT/DL 跳过无起始时间 wait、恢复 deadline dequeue schedstats、仅在 dl_rq 且非 current donor 启动 wait、put_prev_task_dl 先 update_curr_dl；新增 sysrq_running_task selftest"
    review_outcome: "v1 刚发出，本日缓存无 review"
upstream_commit: null
fixes_commit: "3e51f33fcc7f"
merged_branch: null
merge_assessment:
  likelihood: medium
  blocking_issues:
    - "尚无 sched 维护者 review"
    - "与 v14 deadline bandwidth 系列 patch 22/39、39/39 的冲突与合并顺序待确认"
    - "stable backport 版本差异（patch 6 需 v7.1+、patch 4 需代码调整）待维护者确认"
    - "patch 2 丢弃无起始时间 wait 的时间段需社区接受"
  next_action: "等待 Peter Zijlstra / Juri Lelli 等评审；按意见调整 backport 与冲突处理"
contribution_opportunities:
  - kind: testing
    description: "在不同基线（v7.2/v6.13/v7.0）与 proxy_exec/SCHED_STATS 组合下复跑 VM 用例与 sysrq_running_task selftest 并回帖"
  - kind: review
    description: "审阅 patch 2 无起始时间跳过语义在 proxy/sched_setattr/throttle 组合下是否漏记，及 patch 7 与 v14 系列 39/39 的冲突 fixup"
  - kind: new_patch
    description: "设计保留 sysrq-n 前等待时长的替代方案或补充边界测试"
  - kind: discussion
    description: "梳理 normalize_rt_tasks 是否应继续清零 start times 的语义不变量"
generated_at: "2026-12-10T23:59:00+08:00"
source_email_count: 8
related_articles: []
tags: [deadline, rt, sched_debug]
---
