---
id: sched-20261123-003
date: '2026-11-23'
subject: 'sched/wait: Queue non-exclusive waiters at the head in do_wait_intr*()'
subsystem: sched
type: bug
status: under_review
severity: high
thread_root_msgid: <20261122-b4-sched-wait-intr-head-v2-0-4a764b64e8ce@columbia.edu>
lore_url: https://lore.kernel.org/all/20261122-b4-sched-wait-intr-head-v2-0-4a764b64e8ce@columbia.edu/
authors:
- Mani Tofigh
maintainers_involved:
- Oleg Nesterov
current_version: v2
patch_series:
- version: v1
  msgid: <20261111-b4-sched-wait-intr-head-v1-1-17cf2af5b964@columbia.edu>
  date: '2026-11-11'
  summary: 非独占等待者插队头，避免被 EPOLLEXCLUSIVE 条目挡住而永久睡眠
  review_outcome: Oleg 认可并建议更彻底重构 __wait_event_interruptible_locked
- version: v2
  msgid: <20261122-b4-sched-wait-intr-head-v2-0-4a764b64e8ce@columbia.edu>
  date: '2026-11-23'
  summary: rebase 到 cea5f91daa3a；新增 2/2 传 wq_flags 代替 0/1 exclusive 参数
  review_outcome: Oleg Nesterov 对两补丁均 Reviewed-by，并建议以后抽 trivial helper
upstream_commit: null
fixes_commit: 22c43c81a51e
merged_branch: null
merge_assessment:
  likelihood: high
  blocking_issues: []
  next_action: 等 Peter/Oleg 收取进 tip/sched/urgent 并走 stable 回退
contribution_opportunities:
- kind: testing
  description: 在 eventfd/timerfd + EPOLLEXCLUSIVE epoll 场景跑 reproducer，验证不再永久睡眠且独占语义无回归
- kind: review
  description: 核对 2/2 改传 wq_flags 后全部调用点 flags 语义等价
- kind: new_patch
  description: 按 Oleg 建议抽取 do_wait_intr* 的入队分支为 trivial helper 并复用到 prepare_to_wait_event()
generated_at: '2026-11-24T09:00:00+08:00'
source_email_count: 5
related_articles:
- sched-20261112-005
tags:
- hang
title: 'sched/wait: Queue non-exclusive waiters at the head in do_wait_intr*()'
layout: article
---

## TL;DR

本文为增量更新，完整脉络见下。

- <a class="article-ref" href="/lkm/2026/11/12/sched-20261112-005-sched-wait-queue-non-exclusive-waiters-at-the-head-in-do-wai.html">sched-20261112-005</a>：Mani Tofigh 修一个可让任务永久睡眠的 waitqueue 缺陷：`wait_event_interruptible_locked_irq()`（eventfd/timerfd 用）把非独占读等待者加到队列尾部，若同一文件上先加了一个 `EPOLLEXCLUSIVE` 的 epoll 观察者，`__wake_up_common()` 唤醒独占条目后就停，被唤醒的 epoll 任务若被杀或离开而不读，读等待者就永远不醒。修复把 `do_wait_intr()/do_wait_intr_irq()` 的非独占加入改为插到队头（与 `prepare_to_wait_event()`/`add_wait_queue()` 一致），带 `Cc: stable`；Oleg Nesterov 认可方向并建议更进一步废弃 `__wait_event_interruptible_locked()`。
- <a class="article-ref" href="/lkm/2026/11/23/sched-20261123-003-sched-wait-queue-non-exclusive-waiters-at-the-head-in-do-wai.html">sched-20261123-003</a>（今天）：**v2 发出（2 补丁）**——1/2 为原修复 rebase 到 `cea5f91daa3a`，2/2 按 Oleg 建议让 `__wait_event_interruptible_locked()` 接收 `wq_flags` 而非 0/1 exclusive 参数（纯可读性、无功能变化）。Oleg Nesterov 对两补丁都给 `Reviewed-by`，并对 1/2 附一句「以后可以把新增的 trivial helper 抽出来，`prepare_to_wait_event()` 也能用」。

## 背景与问题

（承接 <a class="article-ref" href="/lkm/2026/11/12/sched-20261112-005-sched-wait-queue-non-exclusive-waiters-at-the-head-in-do-wai.html">sched-20261112-005</a>）`Fixes: 22c43c81a51e ("wait_event_interruptible_locked() interface")`，`Cc: stable`。eventfd/timerfd 用 `wait_event_interruptible_locked_irq()` 等待；`do_wait_intr_irq()` 把 reader 加到队列尾部，排在 `EPOLLEXCLUSIVE` 的 epoll 条目之后，而 `__wake_up_common()` 唤醒到独占条目即停。若被唤醒的 epoll 任务被杀掉或因故不读该文件，writer 的唤醒信号不会再被传递到排在其后的普通 reader——reader 永远睡眠，即使文件已可读；周期性 timerfd 也不会再唤它（timer 只在 read 时重启）。作者给出了确定性 hypervisor 复现与 C reproducer（约 2 秒内命中），并指出 gpiolib-cdev 与 cros_ec_chardev 使用相同 helper 也可被 poll，同样受此影响。

## 技术方案

v2 两补丁：

- **1/2 `sched/wait: Queue non-exclusive waiters at the head in do_wait_intr*()`**：`do_wait_intr()` 与 `do_wait_intr_irq()` 里的非独占等待者改为插到队头（`wait->flags & WQ_FLAG_EXCLUSIVE` 时仍走队尾），与 `prepare_to_wait_event()`/`add_wait_queue()` 及 eventfd 切换 helper 前的旧实现一致。只改变非独占等待者的被唤醒顺序：每个等待者仍会收到每次唤醒。v2 将补丁 rebase 到 Linus 的 `cea5f91daa3a ("wait-event: clean up the internal helper arguments")`。
- **2/2 `sched/wait: Pass wq_flags to __wait_event_interruptible_locked()`**（新增）：`___wait_event()` 已改为接收 wait entry 的 flags，而 `__wait_event_interruptible_locked()` 仍接收 0/1 exclusive 参数；本补丁改为传 `wq_flags`，使 `_exclusive_locked` 变体显式写 `WQ_FLAG_EXCLUSIVE` 而非无解释的 `1`。纯接口可读性整理，无功能变化。这正是 Oleg 此前建议的跟进项。

## 版本演进与当前进展

*current_version: v2（2026-11-23，`<20261122-b4-sched-wait-intr-head-v2-0-4a764b64e8ce@columbia.edu>`，2 补丁）*。

- **v1**（`<20261111-b4-sched-wait-intr-head-v1-1-17cf2af5b964@columbia.edu>`）：单补丁修 `do_wait_intr*()` 的队尾插入问题。
- **v2**（今天）：rebase 到 `cea5f91daa3a`；新增 2/2 传 `wq_flags` 的整理；补丁数 1→2；当日 Oleg Nesterov 对两补丁 Review。

## Maintainer 意见与讨论焦点

- **Oleg Nesterov（waitqueue 资深维护者）**：对 1/2 回「perhaps it makes sense to add the new trivial helper later, prepare_to_wait_event() can use it too.」并给 `Reviewed-by`；对 2/2 直接给 `Reviewed-by`。他此前也建议过更彻底的重构（基于 `___wait_event` 重写 `wait_event_interruptible_locked()`、废弃 `__wait_event_interruptible_locked()`），v2 的 2/2 部分采纳了该方向的可读性改进。
- 无 NAK；核心修复方向与实现均已获 Oleg 认可。剩余可选项是未来把那段「判断是否空链表并区分 exclusive/non-exclusive 入队」的 trivial helper 抽取出来供 `prepare_to_wait_event()` 共用。

## 合入评估

*likelihood=high*。修复小而正确、带 `Cc: stable` 与确定性 reproducer，v2 已按 Oleg 意见完成 rebase 与接口整理，并获得两个 `Reviewed-by`。*blocking_issues*：无硬阻塞。*next_action*：等 Peter/Oleg 收取进 tip/sched/urgent 并走 stable 回退；可选的 helper 抽取留待后续。

## 效果评估

作者给出确定性复现：eventfd/timerfd reader 在 `EPOLLEXCLUSIVE` 观察者不再读时永久睡眠；附 C reproducer 约 2 秒命中，补丁后 reader 被 write 正常唤醒；gpiolib-cdev、cros_ec_chardev 同样受益。属正确性（hang 类）修复，无性能数据。

## 我可以参与的点

- **testing**：在 eventfd/timerfd + `EPOLLEXCLUSIVE` epoll 场景跑作者的 reproducer，验证补丁后不再永久睡眠；附带验证 `WQ_FLAG_EXCLUSIVE` 独占等待者语义未回归。
- **review**：核对 2/2 的 `__wait_event_interruptible_locked()` 改传 `wq_flags` 后，所有调用点的 flags 语义等价（尤其 `DEFINE_WAIT()` 初值被覆盖后是否有遗留字段）。
- **new_patch**：按 Oleg 建议，把 `do_wait_intr*()` 的入队分支抽成 trivial helper 并复用到 `prepare_to_wait_event()`，作为后续清理。

## 参考链接

- lore thread（v2 cover）: https://lore.kernel.org/all/20261122-b4-sched-wait-intr-head-v2-0-4a764b64e8ce@columbia.edu/
- v1 thread: https://lore.kernel.org/all/20261111-b4-sched-wait-intr-head-v1-1-17cf2af5b964@columbia.edu/
- Oleg 对 1/2 的 Reviewed-by: https://lore.kernel.org/all/awRNkGITm1FlgdRr@redhat.com/
- Oleg 对 2/2 的 Reviewed-by: https://lore.kernel.org/all/awRPIenAyY1fCRIg@redhat.com/
