---
id: sched-20261125-001
date: '2026-11-25'
subject: 'sched/wait: Queue non-exclusive waiters at the head in do_wait_intr*()'
subsystem: sched
type: bug
status: under_review
severity: high
thread_root_msgid: <20261122-b4-sched-wait-intr-head-v2-0-4a764b64e8ce@columbia.edu>
lore_url: https://lore.kernel.org/all/20261122-b4-sched-wait-intr-head-v2-1-4a764b64e8ce@columbia.edu/
authors:
- Mani Tofigh
- Linus Torvalds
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
  summary: v2 系列（缓存中仅作引用出现）；Linus 回复并提出 WQ_FLAG_POLL_EXCLUSIVE 方案
  review_outcome: Linus 发出 7 补丁替代系列；Oleg 指出 wake-all 与 ret<0 两处问题
upstream_commit: null
fixes_commit: 22c43c81a51e
merged_branch: null
merge_assessment:
  likelihood: medium
  blocking_issues:
  - WQ_FLAG_POLL_EXCLUSIVE 在 nr_exclusive == 0 的 wake-all 语义需修正（Oleg：需 bool all =
    !nr_exclusive）
  - 5/7 改变 wake_page_function() 返回 -1 时非独占 waiter 的唤醒保证，待 Oleg 确认
  - epoll/io_uring/sctp 改动需对应子系统维护者 review
  next_action: Linus 修正 2/7 wake-all 处理，Oleg 完成系列审阅，Jens 等确认 io_uring/poll 改动
contribution_opportunities:
- kind: review
  description: 核对 WQ_FLAG_POLL_EXCLUSIVE 在 nr_exclusive==0 与 ret<0 路径的语义，验证 bool all
    修正
- kind: testing
  description: 复跑 eventfd/timerfd+EPOLLEXCLUSIVE hang reproducer 并测 epoll/io_uring
    poll 唤醒
- kind: discussion
  description: 就 ret<0 提前终止 walk 时非独占 waiter 的保证给出语义判断
generated_at: '2026-11-25T23:50:00+08:00'
source_email_count: 9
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
- <a class="article-ref" href="/lkm/2026/11/25/sched-20261125-001-sched-wait-queue-non-exclusive-waiters-at-the-head-in-do-wai.html">sched-20261125-001</a>（今天）：Linus Torvalds 接管该问题，提出并发出替代的 7 补丁系列（git 分支 `review/wait-tail-only`）：新增 `WQ_FLAG_POLL_EXCLUSIVE` 标志给 epoll/io_uring 这类用户态 poll 等待者，让它们不占用 `nr_exclusive`、不终止唤醒遍历；并把所有新 waiter 统一改为 FIFO 队尾入队、删除不再需要的 `__add_wait_queue_*` 辅助函数，同时修 `sctp`、`eventpoll`、`io_uring/poll` 的独占唤醒误用。Oleg Nesterov 当日评审指出 `wake_up_all*()` 用 `nr_exclusive == 0` 时 `poll_woken = nr_exclusive > 0` 不正确、需要 `bool all = !nr_exclusive`，并担忧 `wake_page_function()` 返回 -1 时的行为变化。

## 背景与问题

（承接 <a class="article-ref" href="/lkm/2026/11/12/sched-20261112-005-sched-wait-queue-non-exclusive-waiters-at-the-head-in-do-wai.html">sched-20261112-005</a>）`wait_event_interruptible_locked_irq()`（eventfd/timerfd 用）等待时，`do_wait_intr_irq()` 把 reader 加到队列尾部，排在 `EPOLLEXCLUSIVE` 的 epoll 条目之后，而 `__wake_up_common()` 唤醒到独占条目即停。若被唤醒的 epoll 任务被杀掉或因故不读该文件，writer 的唤醒信号不会再被传递到排在其后的普通 reader——reader 永远睡眠，即使文件已可读；周期性 timerfd 也不会再唤它（timer 只在 read 时重启）。作者用确定性 hypervisor 确认，附 C reproducer（约 2 秒内命中）。

Linus 在今天的系列说明中进一步指出：用户态消费者（eventpoll/io_uring）用 exclusive wait 只是为避免 thundering herd，却没有任何「会真正处理事件」的保证，因此独占唤醒可能被「吞掉」，真正的 waiter 被留 pending；同时非独占/独占的队头/队尾排序规则对所有人都是特殊负担，而且一直没被一致遵守（如 `do_wait_intr()`/`do_wait_intr_irq()`），与其给 waitqueue 增加更多复杂度，不如修正这些误用并统一 FIFO 顺序。

## 技术方案

（承接 <a class="article-ref" href="/lkm/2026/11/12/sched-20261112-005-sched-wait-queue-non-exclusive-waiters-at-the-head-in-do-wai.html">sched-20261112-005</a>）原 v1 单补丁：`do_wait_intr()` 与 `do_wait_intr_irq()` 里的非独占等待者改为插到队头——这是 `__wake_up_common()` 依赖的顺序，`prepare_to_wait_event()`/`add_wait_queue()` 及 eventfd 切换 helper 前的旧实现都这么做。只改变非独占等待者的被唤醒顺序：每个等待者仍会收到每次唤醒。改动无性能影响。

今日 Linus 的 7 补丁替代系列（按其说明与缓存中的 2/7、5/7、6/7、7/7）核心如下：

- **1/7 `sctp: don't let a blocked reader take write-space wakeups`**（正文未在缓存中）：修 `net/sctp/socket.c` 的阻塞 reader 误吞 write-space 唤醒，Linus 称其「看起来像真正的 bug 修复」。
- **2/7 `sched/wait: add WQ_FLAG_POLL_EXCLUSIVE for user space waiters`**：新增 `WQ_FLAG_POLL_EXCLUSIVE`（0x20）。`__wake_up_common()` 中：带该标志且 `poll_woken` 已置位的条目直接跳过；回调返回 >0 时，普通 exclusive 仍按 `!--nr_exclusive` 计数并在减到 0 时终止遍历；poll-exclusive 则只把 `poll_woken = nr_exclusive > 0` 置起，不递减 `nr_exclusive`、不终止 walk；`nr_exclusive == 0`（wake-all，含 POLLFREE）仍调用每个条目。
- **3/7 `eventpoll: don't claim real exclusivity for EPOLLEXCLUSIVE`** 与 **4/7 `io_uring/poll: don't claim real exclusivity for EPOLLEXCLUSIVE`**（正文未在缓存中）：让这两处用户态 poll 改用 `WQ_FLAG_POLL_EXCLUSIVE` 语义，不再伪装成会消费事件的独占等待者。
- **5/7 `sched/wait: always queue new waiters at the tail`**：`__add_wait_queue()` 改为直接 `list_add_tail()`；`add_wait_queue_priority()` 吸收原优先级插队逻辑保持头部；`prepare_to_wait_event()` 不再区分 exclusive/non-exclusive，统一调用 `__add_wait_queue()`；为不破坏 epoll 自身唤醒顺序，`__add_wait_queue_exclusive()` 暂保留并在头部入队（仅作 epoll 内部 LIFO 用）。
- **6/7 `sched/wait: remove __add_wait_queue_entry_tail()`**：其实现已与 `__add_wait_queue()` 相同，删除并把 `blk-iocost`、`i915_sw_fence`、`orangefs`、`percpu-rwsem`、`filemap`、`wait.c` 的调用改为 `__add_wait_queue()`。
- **7/7 `sched/wait: remove the __add_wait_queue_*exclusive() helpers`**：删除 `__add_wait_queue_exclusive()` 与 `__add_wait_queue_entry_tail_exclusive()`，在 `eventpoll.c`、`orangefs-bufmap.c`、`ubifs/journal.c` 三处 open-code（设置 `WQ_FLAG_EXCLUSIVE` 后直接入队），并注明各自不需 `add_wait_queue_exclusive()` 的原因。

整个系列 11 文件 +69/-69；Linus 说明已在自己运行的内核上「测试」（allmodconfig 与本机配置均编译通过，仅运行观察），但明确未测 epoll/io_uring 侧。

## 版本演进与当前进展

*current_version: v2（Mani Tofigh 的 [PATCH v2 1/2]，2026-11-22，`<20261122-b4-sched-wait-intr-head-v2-1-4a764b64e8ce@columbia.edu>`；随后 Linus 于 2026-11-23 发出 7 补丁替代系列）*。

- v1（2026-11-11，`<20261111-b4-sched-wait-intr-head-v1-1-17cf2af5b964@columbia.edu>`）：非独占等待者插队头。
- v2（2026-11-22）：线程中推进到 v2（[PATCH v2 1/2] 在缓存中仅作为引用出现）；Linus 回复认可思路并命名 `WQ_FLAG_POLL_EXCLUSIVE`。
- Linus 7 补丁系列（2026-11-23/25 收到，引导邮件 `<CAHk-=wgYc9vFEmyV0Ch_e49j6GOhUCMQMnMV4f1FLLvumZOmRw@mail.gmail.com>`）：以 `/review/wait-tail-only` 分支发布，共 11 文件 +69/-69；同时删掉「重命名」补丁（称太大、会分散注意力，但长期应做）。
- 当日讨论聚焦该系列：Oleg 对 2/7 与 5/7 提出两处需修正的点。

## Maintainer 意见与讨论焦点

- **Linus Torvalds**：认为根因是 epoll/io_uring 之类的用户态等待者「滥用」exclusive waiter；主张用 `WQ_FLAG_POLL_EXCLUSIVE` 把「只唤醒一个、但不承诺消费事件」与真正的 exclusive 区分开，并统一 FIFO 入队。明确表示更愿意把这一系列用于 backport，而不是继续给 waitqueue 加更多复杂度；点名 io_uring 的改动请 Jens Axboe 看，说自己未测试 epoll/io_uring 侧。
- **Oleg Nesterov**：认可 2/7 方向（「I obviously like this change」），但指出 `wake_up_all*()` 使用 `nr_exclusive == 0`，因此 `poll_woken = nr_exclusive > 0` 不正确，建议把这些 helper 改为 `nr_exclusive = -1`；随后又补充说那样也不行，`__wake_up_common()` 需要在主循环前算 `bool all = !nr_exclusive`。对 5/7，他仍担忧 `__wake_up_common()` 里 `ret < 0` 的语义变化：`wake_page_function()` 返回 -1（已置位/已设置 bit）时，补丁前所有非独占等待者都已被唤醒；补丁后不会——他说「也许可以接受」，但要仔细读完整系列。
- 无 NAK；当前未决点是 wake-all 场景 `nr_exclusive == 0` 与 `poll_woken` 的组合语义，以及 `ret < 0` 路径与非独占 waiter 的唤醒保证。

## 合入评估

*likelihood=medium*。方向获核心维护者（Linus 亲自实现、Oleg 认可）推动，覆盖面比原 v1 更彻底且删除代码多于新增；但 2/7 的 wake-all 逻辑已被 Oleg 指出需改（引入 `bool all` 语义），5/7 的 `ret < 0` 行为变化仍待 Oleg 完整审阅，epoll/io_uring 改动尚未经相应子系统维护者确认，且 Linus 自述仅编译/自机运行验证。*blocking_issues*：① `wake_up_all*()` 与 `nr_exclusive == 0` 在 `WQ_FLAG_POLL_EXCLUSIVE` 下的语义需修正；② `wake_page_function()` 返回 -1 时非独占 waiter 不再全被唤醒的行为变化需确认可接受；③ epoll/io_uring/SCTP 等改动需对应维护者 review。*next_action*：Linus 修正 2/7 的 wake-all 处理，Oleg 完成整体系列审阅，Jens Axboe 等确认 io_uring/poll 改动。

## 效果评估

原 v1 有确定性 C reproducer（约 2 秒命中 reader 永久睡眠），修复后 reader 被 write 正常唤醒；属正确性（hang 类）修复，无性能数据。Linus 的系列未给出性能/回归数据，仅称 allmodconfig 与本机配置编译干净、正在运行该内核；作者主观判断（未见测试数据）。Oleg 指出的 `ret < 0` 场景暂无复现数据。

## 我可以参与的点

- **review**：核对 2/7 在 `nr_exclusive == 0`（wake-all / POLLFREE）与 `WQ_FLAG_POLL_EXCLUSIVE` 共存时的语义，验证 Oleg 提议的 `bool all = !nr_exclusive` 是否能同时保留 wake-all 与 poll-exclusive 只唤醒一个的意图。
- **testing**：跑原 eventfd/timerfd + `EPOLLEXCLUSIVE` reproducer 验证 hang 修复；在 epoll/io_uring poll 场景验证 `WQ_FLAG_POLL_EXCLUSIVE` 不丢唤醒、也不产生 thundering herd；复现 Oleg 提及的 `wake_page_function()` 返回 -1 路径检查非独占 waiter 是否被遗漏。
- **discussion**：就 `ret < 0` 时「提前终止 walk 是否还应保证所有非独占 waiter 已被扫过」给出语义判断并回帖。

## 参考链接

- lore thread（v2 1/2）: https://lore.kernel.org/all/20261122-b4-sched-wait-intr-head-v2-1-4a764b64e8ce@columbia.edu/
- Linus 系列引导: https://lore.kernel.org/all/CAHk-=wgYc9vFEmyV0Ch_e49j6GOhUCMQMnMV4f1FLLvumZOmRw@mail.gmail.com/
- Linus 2/7: https://lore.kernel.org/all/CAHk-=wjbK0xyhwvWP1uNiYR6i-X9MpCn8bnm_akxq0MsrYOL+w@mail.gmail.com/
- Linus 5/7: https://lore.kernel.org/all/CAHk-=wgNZfCN5qW-0pOK_TFBscqTu6an7fK5pEkxewg-Aif1Fg@mail.gmail.com/
- Linus 6/7: https://lore.kernel.org/all/CAHk-=wi4z0tv+1KLCec4xmctgzK8TzDOBDfPUo7cm7ixbGzdfA@mail.gmail.com/
- Linus 7/7: https://lore.kernel.org/all/CAHk-=wgvd5odMS8560FgZUnVLKmSwfBZRbX074S1a3xr02RBGQ@mail.gmail.com/
- Oleg 对 2/7 的评审: https://lore.kernel.org/all/awbJz9stwx_JzZFX@redhat.com/
- Oleg 对 2/7 的补充: https://lore.kernel.org/all/awbRbH35xP3KEEOF@redhat.com/
- Oleg 对 5/7 的评审: https://lore.kernel.org/all/awbThHt5dm3UKBL0@redhat.com/
- 旧文 <a class="article-ref" href="/lkm/2026/11/12/sched-20261112-005-sched-wait-queue-non-exclusive-waiters-at-the-head-in-do-wai.html">sched-20261112-005</a> 参考: https://lore.kernel.org/all/20261111-b4-sched-wait-intr-head-v1-1-17cf2af5b964@columbia.edu/
