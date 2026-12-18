# sched/proxy: Reschedule when a blocked task is woken under a proxy

## TL;DR

Mathieu Desnoyers 的 RFC v1 8 补丁系列之 1/8 修 proxy execution 下的唤醒/重调度缺陷：mutex owner（作为 proxy 运行 donor 的调度上下文）unlock 时唤醒 donor，但 `ttwu_runnable()` 里的 `wakeup_preempt()` 把 donor 与 `rq->donor`（即它自己）比较，不会触发重调度，导致 owner 继续占用 donor 的高优先级（如 FIFO 99）上下文直到自己睡眠。Ramin Moussavi 当日给出单 CPU 生产硬件上的实地复现与三处补丁原型（6.18.y），确认该机制并指出 UP 的 `proxy_needs_return()` shortcut、signal/锁被抢两种 6.18 额外路径，并请求补丁带 `Fixes:`/`Cc: stable` 以便 LT6.18.y 回合；两种复现器实测 FIFO 任务延迟从 51ms 级降到 5.6ms 级。

## 背景与问题

Proxy execution（`CONFIG_SCHED_PROXY_EXEC=y`）下，owner 以被阻塞 donor 的调度上下文运行。问题链路：owner 的 `mutex_unlock()` 清掉 donor 的 `blocked_on` 并唤醒它；`ttwu_runnable()` 调用 `wakeup_preempt()`，却把 donor 与 `rq->donor`（此时就是 donor 自己）比较，因而不会请求抢占；owner 会继续持有 FIFO 99 等高优先级上下文，直到它自己睡眠。

Ramin 的实地报告（ARM Cortex-A5 / SAMA5D2，单 CPU，6.18.64，PREEMPT，HZ=100，`SCHED_PROXY_EXEC=y`）：工业以太网交换机固件运行约 65 个 SCHED_FIFO 线程；一个环网冗余管理线程（FIFO 99，6ms 周期）每天约两次卡顿 25–60ms，且所有其他 RT 线程一起被拖住；1ms 采样 hrtimer 显示期间一直有 SCHED_OTHER 任务运行（部分在用户态），而 FIFO 99 线程处于 runnable、`need_resched` 从未置位。这正是上述 `wakeup_preempt()` 比较自身而不触发 reschedule 的机制。

此外报告指出 6.18.y 上还有两类路径让唤醒本身成为 no-op（waiter 已 `TASK_RUNNING`，`ttwu_state_match()` 失败）：

- (a) 信号发给在 `mutex_lock_interruptible()` 中的 donor：置 `TASK_RUNNING` 但保留 `blocked_on`；`find_proxy_task()` 再次选中 owner，donor 直到 unlock 才能处理信号；unlock 时对已 running 的 donor 唤醒无效，owner 再次占用 donor 上下文。
- (b) 第一个 waiter 早先被唤醒但未运行、锁被抢走，donor 排在其后；unlock 唤醒已 running 的第一个 waiter，同样不触发重调度。Ramin 认为 mainline 会把锁交给 `blocked_donor`，因此 (b) 应不存在；6.18 没有 `blocked_donor`，选第一个 waiter。

## 技术方案

原 RFC 1/8 补丁：在 proxy 唤醒路径（`ttwu_runnable()`）检测 `rq->curr != rq->donor` 时补 `resched_curr(rq)`。Ramin 当日提出三点结构性修正/补充：

1. **UP 与 `proxy_needs_return()` shortcut**：单 CPU 上 `task_cpu(p) == p->wake_cpu` 恒成立，`proxy_needs_return()` 顶部的 shortcut 总被命中，donor 永远不会走 `proxy_reset_donor()`。线程中讨论的「把 resched 放进 `proxy_needs_return()` 的 else 分支」在 UP 上只有在 shortcut 完全移除后才有效；若保留 shortcut，则必须保证 shortcut 被命中时 resched 仍可达（如 patch 1 的做法）。
2. **6.18.y 的三处原型改动（RFC，仅供讨论/作为起点）**：
   - `ttwu_runnable()`：`wakeup_preempt()` 后若 `sched_proxy_exec() && rq->curr != rq->donor` 则 `resched_curr(rq)`；
   - `__mutex_unlock_slowpath()`：唤醒 waiter 后若当前任务以 proxy 身份运行，调用 `sched_proxy_unlock_resched()` 给自身置 `need_resched`（覆盖 (a)/(b) 唤醒 no-op 的情况）；
   - `find_proxy_task()`：若链上任务 `READ_ONCE(p->__state) == TASK_RUNNING` 但 `blocked_on` 仍置位（信号），清 `blocked_on` 并返回该任务自身运行，使其能从 `schedule()` 返回并检查信号。
   原型共改 `include/linux/sched.h`、`kernel/locking/mutex.c`、`kernel/sched/core.c` 3 文件 +58 行（未按上游可合形式整理）。
3. **stable 回合请求**：6.18 是 LTS 且带 `SCHED_PROXY_EXEC` 选项，但缺少 mainline 的 `is_blocked`/`proxy_needs_return()`/`blocked_donor` 基础设施，mainline 修复无法直接套用；请求最终修复携带 `Fixes: 7de9d4f94638 ("sched: Start blocked_on chain processing in find_proxy_task()")` 与 `Cc: stable@vger.kernel.org`。

## 版本演进与当前进展

*current_version: v1（RFC PATCH v1 1/8，2026-11-16，`<20261116192638.233125-2-mathieu.desnoyers@efficios.com>`）*。当日进展为 Ramin 的实地复现、测量与 6.18.y RFC 原型（`<179553677252.1695019.11863871723071982366@yacoub.de>`），尚未见作者回应或新版本。报告说明分析与复现器、补丁在其指导下用 AI 编码助手（Claude Code）开发，并由 GPT/Gemini 做了三轮 review，数字均来自硬件实测。

## Maintainer 意见与讨论焦点

- 当日缓存中无 sched 维护者回帖；作者 Mathieu Desnoyers 对该报告的具体回应未获取到。
- 讨论焦点集中在：① `proxy_needs_return()` shortcut 在 UP/同 CPU 场景是否应保留以及 resched 放置位置；② signal 导致的 `TASK_RUNNING + blocked_on` 状态与锁被抢路径是否需在 mainline 一并处理；③ 6.18.y LTS 缺少 `blocked_donor` 等基础设施，如何回退/分叉修复。无 NAK，但原型被作者明确标注「not for merging as is」。

## 合入评估

*likelihood=medium*。问题真实且已有生产硬件复现与量化改善，方向与 RFC 一致；但原 RFC 仍在 v1、没有维护者表态，6.18.y 是独立于 mainline 的临时方案，需要作者把三处修正整理进主线系列并回应 shortcut/回溯基础设施问题。*blocking_issues*：① 主线补丁需确认 `proxy_needs_return()` shortcut 路径的 resched 可达性；② signal/已 running waiter 两case 是否纳入主线修复；③ 6.18.y 回合需 `Fixes`/`Cc: stable` 及独立适配，缺维护者背书。*next_action*：作者基于实地报告出 RFC v2/正式版，并明确 stable 回合策略。

## 效果评估

Ramin 在同一 SoC 开发板上的硬件实测：

- **Reproducer A**（SCHED_OTHER 任务 O 对 pipe 读写后用户态 spin 50ms、睡眠 150ms；FIFO 99 任务 D 每 5ms 非阻塞 read 同一 pipe；FIFO 80 任务 M 做 1ms `clock_nanosleep()` 循环记录迟到）：
  - 6.18.64，proxy exec 开：M 几乎每周期迟到最多 51ms（≈O 的 spin 时长），D 的 read 最多迟 50ms；
  - `sched_proxy_exec=0`：M 最多迟 21ms，D 的 read 最多迟 220ms；
  - 加上原型补丁：M 最多迟 5.6ms，D 最多迟 1.05ms（5 轮 × 60s）。
- **Reproducer B**（测试模块：O 持 mutex 5ms 后可抢占内核循环、再用户态 spin 50ms；FIFO 99 任务 D 每 3ms `mutex_lock_interruptible()`，POSIX timer 每 7ms/3ms 发 SIGUSR1）：
  - 仅在 `ttwu_runnable()` 里 resched：0 次 EINTR，D 最多迟 18.7ms，M 最多迟 19.1ms；
  - 三处改动全上：127 / 425 次 EINTR，D 最多迟 4.97ms（≈持锁时间），M 最多迟 5.2ms。
- 尚未在出现该卡顿的现场设备上测试补丁；case (b) 来自读代码、无复现器。Ramin 说明即使有 stall，proxy execution 仍开着（关掉后优先级反转更糟）。

## 我可以参与的点

- **testing**：在 mainline/6.18.y 上用作者两套复现器（pipe + mutex_lock_interruptible 信号场景）验证修复后 RT 任务延迟收敛，并覆盖 UP 与 SMP 的 `proxy_needs_return()` shortcut 路径。
- **review**：审阅 `find_proxy_task()` 处理 `TASK_RUNNING && blocked_on` 的清链逻辑是否与 mainline 的 `blocked_donor`/`is_blocked` 语义一致，以及 `sched_proxy_unlock_resched()` 在 `guard(preempt)()` 下直接置 `need_resched` 是否安全。
- **discussion**：推动明确 6.18.y LTS 回合所需的 `Fixes:` 与 `Cc: stable` 标签以及缺少 `blocked_donor` 时的最小适配方案。

## 参考链接

- RFC v1 系列 cover: https://lore.kernel.org/all/20261116192638.233125-1-mathieu.desnoyers@efficios.com/
- RFC v1 1/8 补丁: https://lore.kernel.org/all/20261116192638.233125-2-mathieu.desnoyers@efficios.com/
- Ramin 的实地报告与 6.18.y RFC: https://lore.kernel.org/all/179553677252.1695019.11863871723071982366@yacoub.de/

---
id: sched-20261125-005
date: '2026-11-25'
subject: "sched/proxy: Reschedule when a blocked task is woken under a proxy"
subsystem: sched
type: bug
status: rfc
severity: high
thread_root_msgid: "<20261116192638.233125-1-mathieu.desnoyers@efficios.com>"
lore_url: "https://lore.kernel.org/all/20261116192638.233125-2-mathieu.desnoyers@efficios.com/"
authors: [Mathieu Desnoyers, Ramin Moussavi]
maintainers_involved: []
current_version: v1
patch_series:
  - version: v1
    msgid: "<20261116192638.233125-2-mathieu.desnoyers@efficios.com>"
    date: '2026-11-16'
    summary: "proxy 唤醒路径检测 rq->curr != rq->donor 时 resched_curr，修 unlock 唤醒 donor 不重调度"
    review_outcome: "Ramin 给出单 CPU 实地复现、三处 6.18.y 原型与测量；无维护者表态"
  - version: 6.18.y-rfc
    msgid: "<179553677252.1695019.11863871723071982366@yacoub.de>"
    date: '2026-11-25'
    summary: "6.18.y 原型：ttwu_runnable/mutex unlock/find_proxy_task 三处补 resched 与 blocked_on 处理"
    review_outcome: "供讨论、非可直接合入；请求主线补丁带 Fixes 与 Cc stable"
upstream_commit: null
fixes_commit: "7de9d4f94638"
merged_branch: null
merge_assessment:
  likelihood: medium
  blocking_issues:
    - "RFC v1 尚无维护者 review，需将三处修正整理进主线系列"
    - "UP/proxy_needs_return() shortcut 路径的 resched 可达性待确认"
    - "6.18.y 缺 blocked_donor/is_blocked 等基础设施，stable 回合需独立适配与 Fixes/Cc stable"
  next_action: "作者基于实地报告出 RFC v2/正式版并明确 stable 回合策略"
contribution_opportunities:
  - kind: testing
    description: "用作者两套复现器在 mainline/6.18.y 验证 RT 延迟收敛，覆盖 UP 与 SMP shortcut 路径"
  - kind: review
    description: "审阅 find_proxy_task 对 TASK_RUNNING+blocked_on 的处理与 unlock 路径自置 need_resched 的安全性"
  - kind: discussion
    description: "推动 6.18.y 回合的 Fixes/Cc stable 与最小适配方案"
generated_at: "2026-11-25T23:58:00+08:00"
source_email_count: 1
related_articles: []
tags: [proxy_execution, rt]
---
