---
id: sched-20261124-011
date: '2026-11-24'
subject: 'sched/wait: Queue non-exclusive waiters at the head in do_wait_intr*()'
subsystem: sched
type: bug
status: stalled
severity: high
thread_root_msgid: <20261111-b4-sched-wait-intr-head-v1-1-17cf2af5b964@columbia.edu>
lore_url: https://lore.kernel.org/all/CAHk-=wj_eqNh+gNhCQh3exrL5Pmo5hbZBcL0W-4Ah_Nw0Kegzw@mail.gmail.com/
authors:
- Mani Tofigh
maintainers_involved:
- Linus Torvalds
- Oleg Nesterov
current_version: v2
patch_series:
- version: v1
  msgid: <20261111-b4-sched-wait-intr-head-v1-1-17cf2af5b964@columbia.edu>
  date: '2026-11-11'
  summary: 非独占等待者插队头，避免被 EPOLLEXCLUSIVE 条目挡住而永久睡眠
  review_outcome: Oleg 认可并建议更彻底重构 __wait_event_interruptible_locked
- version: v2
  msgid: <20261122-b4-sched-wait-intr-head-v2-1-4a764b64e8ce@columbia.edu>
  date: '2026-11-22'
  summary: 同方案重发（正文未在本日缓存中获取到）
  review_outcome: Linus 反对该 approach 并要求重构 waitqueue/epoll；Oleg 主张先合入并提 WQ_FLAG_EPOLLEXCLUSIVE
    折中
upstream_commit: null
fixes_commit: 22c43c81a51e
merged_branch: null
merge_assessment:
  likelihood: low
  blocking_issues:
  - Linus Torvalds 明确反对该 approach
  - 社区未就重构方案达成一致
  - changelog 被要求不提 EPOLLEXCLUSIVE
  next_action: 等社区在「先合 Mani 补丁」与「按 Linus 方向重构 waitqueue 唤醒」间达成共识
contribution_opportunities:
- kind: review
  description: 评估 WQ_FLAG_EPOLLEXCLUSIVE + seen_epoll 草案对 __wake_up_common 各调用方（ret<0
    语义）的影响
- kind: discussion
  description: 盘点手写 wait->func/自定义 wakeup 路径的代码，为全局清理提供清单
- kind: testing
  description: 跑原 eventfd/timerfd + EPOLLEXCLUSIVE reproducer 并验证独占等待者语义不回归
generated_at: '2026-11-25T09:00:00+08:00'
source_email_count: 3
related_articles:
- sched-20261112-005
tags:
- hang
title: 'sched/wait: Queue non-exclusive waiters at the head in do_wait_intr*()'
layout: article
---

## TL;DR

本文为增量更新，完整脉络见下。

- <a class="article-ref" href="/lkm/2026/11/12/sched-20261112-005-sched-wait-queue-non-exclusive-waiters-at-the-head-in-do-wai.html">sched-20261112-005</a>：Mani Tofigh 修一个可让任务永久睡眠的 waitqueue 缺陷：`wait_event_interruptible_locked_irq()`（eventfd/timerfd 用）把非独占读等待者加到队列尾部，若同一文件上先加了一个 `EPOLLEXCLUSIVE` 的 epoll 观察者，`__wake_up_common()` 唤醒独占条目后就停，被唤醒的 epoll 任务若被杀或离开而不读，读等待者就永远不醒。修复把 `do_wait_intr()/do_wait_intr_irq()` 的非独占加入改为插到队头（与 `prepare_to_wait_event()`/`add_wait_queue()` 一致）。带 `Cc: stable`；Oleg Nesterov 认可方向但建议更进一步直接废弃 `__wait_event_interruptible_locked()`。
- <a class="article-ref" href="/lkm/2026/11/24/sched-20261124-011-sched-wait-queue-non-exclusive-waiters-at-the-head-in-do-wai.html">sched-20261124-011</a>（今天）：**Linus Torvalds 明确反对该方向**——「Honestly, I don't think this is the right approach. We need to fix the disaster area that is epoll, rather than work around more epoll bugs elsewhere and make other places more fragile and complex.」主张彻底停止 wait-queue 顺序游戏：唤醒时总是遍历整个队列、只是不唤醒多个独占等待者；把 `WQ_FLAG_EXCLUSIVE | WQ_FLAG_PRIORITY` 等 KVM eventfd 特殊逻辑移出核心；wakeup 函数返回 bitmask，真独占返回全部 bit、epoll 只返回自己的 bit 从而只唤醒一个 epoll 而不阻挡其它等待者。Oleg 仍认为 Mani 的 patch 应先行合入（`do_wait_intr*()` 本身确有错、改动 trivial），但建议 changelog 别提 EPOLLEXCLUSIVE，并转而提出先清理 `__wake_up_common()`、或加 `WQ_FLAG_EPOLLEXCLUSIVE` 的方案。系列走向待定。

## 背景与问题

（承接 <a class="article-ref" href="/lkm/2026/11/12/sched-20261112-005-sched-wait-queue-non-exclusive-waiters-at-the-head-in-do-wai.html">sched-20261112-005</a>）`Fixes: 22c43c81a51e ("wait_event_interruptible_locked() interface")`，`Cc: stable`。eventfd/timerfd 用 `wait_event_interruptible_locked_irq()` 等待；`do_wait_intr_irq()` 把 reader 加到队列尾部，排在 `EPOLLEXCLUSIVE` 的 epoll 条目之后，而 `__wake_up_common()` 唤醒到独占条目即停。若被唤醒的 epoll 任务被杀掉或因故不读该文件，writer 的唤醒信号不会再被传递到排在其后的普通 reader——reader 永远睡眠，即使文件已可读；周期性 timerfd 也不会再唤它（timer 只在 read 时重启）。作者用确定性 hypervisor 确认，附 C reproducer（约 2 秒内命中）。

今日 Linus 的讨论把它放到更宏观的 waitqueue/epoll 设计层面：`WQ_FLAG_EXCLUSIVE` 本为解决 thundering herd，但早期在独占条目处停止遍历只是「premature optimization」，由此衍生出队列顺序敏感、`__add_wait_queue_entry_tail()` vs `__add_wait_queue()` 的微妙差异以及 `WQ_FLAG_PRIORITY` 这类丑陋设计。

## 技术方案

（承接 <a class="article-ref" href="/lkm/2026/11/12/sched-20261112-005-sched-wait-queue-non-exclusive-waiters-at-the-head-in-do-wai.html">sched-20261112-005</a>）单补丁：`do_wait_intr()` 与 `do_wait_intr_irq()` 里的非独占等待者改为插到队头——这正是 `__wake_up_common()` 依赖的顺序，`prepare_to_wait_event()`/`add_wait_queue()` 及 eventfd 切换 helper 前的旧实现都这么做。只改变非独占等待者的被唤醒顺序：每个等待者仍会收到每次唤醒。改动无性能影响。v2 已于 2026-11-22 发出（`<20261122-b4-sched-wait-intr-head-v2-1-4a764b64e8ce@columbia.edu>`，本日缓存未包含其正文）。

今日讨论提出的替代方向（尚无代码进入 sched 树）：

- **Linus**：停止 wait-queue 顺序游戏；新等待者一律加成队列尾部，唤醒时总是走完整列表但只唤醒一个 exclusive；把 KVM eventfd 的 `WQ_FLAG_EXCLUSIVE | WQ_FLAG_PRIORITY` 玩法从核心移到专用 helper；wakeup 函数改为返回 bitmask，`exclusive` 语义定义为「尚未见到该 bit 被返回」，真独占用户返回全部 bit、epoll 只返回自己的 bit，于是只唤醒一个 epoll 但仍会唤醒其它等待者（「epoll clearly is lying about its exclusivity」）。附一个未测试的 18 文件重命名 patch（`wait->func` → `wait->wake_up_fn`，+34/-45）以盘点谁在绕过通用 wake 函数（如 i915、memcontrol-v1）。
- **Oleg Nesterov**：仍主张先合 Mani 的这个 patch（「do_wait_intr*() are wrong regardless, and the change is trivial」），但 changelog 不应提 EPOLLEXCLUSIVE；同时提醒若把 `__wake_up_common()` 改成跳过无配额的 exclusive 而非提前 break，会改变 `ret < 0` 时的现有行为（`wake_page_function()` 依赖队列顺序）。他随后指出 bitmask 方案「I don't think this can work」——`ep_poll_callback()` 返回自己的 bit 后，调用下一个 waiter 前无法知道它会不会又唤醒另一个 epoll 等待者；并给出折中草案：由 `ep_ptable_queue_proc()`/`__io_queue_proc()` 设置 `WQ_FLAG_EPOLLEXCLUSIVE`，`__wake_up_common()` 记录 `seen_epoll`，跳过后续 `WQ_FLAG_EPOLLEXCLUSIVE` 条目，非 epoll 的 exclusive 仍按 `--nr_exclusive` 计数 break。

## 版本演进与当前进展

*current_version: v2（2026-11-22，`<20261122-b4-sched-wait-intr-head-v2-1-4a764b64e8ce@columbia.edu>`，单补丁）*。v1（2026-11-11，`<20261111-b4-sched-wait-intr-head-v1-1-17cf2af5b964@columbia.edu>`，11-12 收到）为插队头修法；v2 今日由 Linus 评审，讨论从「改补丁」转为「重构 waitqueue/epoll」。

## Maintainer 意见与讨论焦点

- **Linus Torvalds**：强烈反对当前思路——「because I wanted to see who plays games with the wake-up function...」；认为该修法是在别处 work around epoll bug，会让其他代码更脆弱复杂；提出重构整个 waitqueue 唤醒机制（总是遍历全队列、bitmask 返回、移出 WQ_FLAG_PRIORITY、`init_wait_func()` 普及化），并表示想把 wakeup 函数返回类型改 void（除 sbitmap 外无人用返回值）。
- **Oleg Nesterov**：同意方向但主张先合 Mani 补丁再重构；对重构本身提出两个技术障碍（`ret < 0` 依赖顺序、bitmask 无法避免多 epoll 唤醒），并给出 `WQ_FLAG_EPOLLEXCLUSIVE` 的可行性草图。
- 无正式 NAK 标签，但 Linus 的表态实质上否决了「只改 `do_wait_intr*()`」的修法；社区尚未就最终方案达成一致。

## 合入评估

*likelihood=low*。*blocking_issues*：Linus 明确反对当前 approach 并要求重构 waitqueue/epoll 核心，Oleg 的替代设计仍在讨论、尚无补丁；原补丁的 changelog 也被要求改写（不提 EPOLLEXCLUSIVE）。*next_action*：需等待社区就「先合 Mani 补丁（Oleg 主张）」还是「按 Linus 方向重做 waitqueue 唤醒机制」形成共识；作者可能需要重发仅修 `do_wait_intr*()` 的 patch 并改写 changelog。

## 效果评估

（承接 <a class="article-ref" href="/lkm/2026/11/12/sched-20261112-005-sched-wait-queue-non-exclusive-waiters-at-the-head-in-do-wai.html">sched-20261112-005</a>）作者给出确定性复现：eventfd/timerfd reader 在 `EPOLLEXCLUSIVE` 观察者不再读时永久睡眠；附 C reproducer 约 2 秒命中，补丁后 reader 被 write 正常唤醒。属正确性（hang 类）修复，无性能数据。Linus 的未测试 patch 仅编译通过（x86-64 allmodconfig），未做性能测量。

## 我可以参与的点

- **review**：评估 Oleg 提出的 `WQ_FLAG_EPOLLEXCLUSIVE` + `seen_epoll` 改动对 `__wake_up_common()` 各调用方（尤其 `wake_page_function()` 的 `ret < 0` 语义）的影响。
- **discussion**：盘点除 i915/memcontrol-v1 外还有哪些手写 `wait->func` / 自定义 wakeup 路径的代码，为 Linus 想做的全局清理提供清单。
- **testing**：在 epoll + eventfd/timerfd + `EPOLLEXCLUSIVE` 场景跑原 reproducer，并验证任何新方案不会破坏 `WQ_FLAG_EXCLUSIVE` 独占等待者语义。

## 参考链接

- v2: https://lore.kernel.org/all/20261122-b4-sched-wait-intr-head-v2-1-4a764b64e8ce@columbia.edu/
- v1: https://lore.kernel.org/all/20261111-b4-sched-wait-intr-head-v1-1-17cf2af5b964@columbia.edu/
- Linus 反对意见: https://lore.kernel.org/all/CAHk-=wj_eqNh+gNhCQh3exrL5Pmo5hbZBcL0W-4Ah_Nw0Kegzw@mail.gmail.com/
- Oleg 第一回复: https://lore.kernel.org/all/awV66PQWrBOKcZCE@redhat.com/
- Oleg 的 WQ_FLAG_EPOLLEXCLUSIVE 方案: https://lore.kernel.org/all/awWSwmvaTwBxfU-r@redhat.com/
