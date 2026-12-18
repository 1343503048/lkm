---
id: sched-20261126-003
date: '2026-11-26'
subject: 'sched/wait: Queue non-exclusive waiters at the head in do_wait_intr*()'
subsystem: sched
type: bug
status: under_review
severity: high
thread_root_msgid: <20261122-b4-sched-wait-intr-head-v2-0-4a764b64e8ce@columbia.edu>
lore_url: https://lore.kernel.org/all/CAHk-=whanFATRSwcW9TCa+4zR=k_QnNFtgxnFCg1d_vr6Ye=OA@mail.gmail.com/
authors:
- Mani Tofigh
- Linus Torvalds
maintainers_involved:
- Linus Torvalds
current_version: v2
patch_series:
- version: v1
  msgid: <20261111-b4-sched-wait-intr-head-v1-1-17cf2af5b964@columbia.edu>
  date: '2026-11-11'
  summary: 非独占等待者插队头，避免被 EPOLLEXCLUSIVE 条目挡住而永久睡眠
  review_outcome: Oleg 认可方向但建议更彻底重构；Linus 后来反对该方向
- version: v2
  msgid: <20261122-b4-sched-wait-intr-head-v2-1-4a764b64e8ce@columbia.edu>
  date: '2026-11-22'
  summary: 2 补丁：原修复 rebase + __wait_event_interruptible_locked() 收 wq_flags
  review_outcome: Oleg 对两补丁 Reviewed-by；Linus 11-24 反对并转向替代的 7 补丁系列
upstream_commit: null
fixes_commit: 22c43c81a51e
merged_branch: null
merge_assessment:
  likelihood: medium
  blocking_issues:
  - Oleg 对 -1 返回语义与 nr_exclusive==0 判定尚未 ACK
  - epoll/io_uring 改动缺少实际运行测试
  - Mani 原 2 补丁与 Linus 7 补丁的取舍未定
  next_action: 维护者确认新语义；对 epoll/io_uring 路径实测；决定 Mani 提交去留
contribution_opportunities:
- kind: testing
  description: 实测 epoll EPOLLEXCLUSIVE 与 io_uring/poll 在 WQ_FLAG_POLL_EXCLUSIVE 语义下的行为
- kind: testing
  description: 在 Linus 7 补丁系列下跑 Mani 的 reproducer，验证 do_wait_intr*() 永久睡眠消失
- kind: review
  description: 审阅 __wake_up_common() 中 poll_woken 与 nr_exclusive 在 wake-all/POLLFREE
    下的边界
- kind: discussion
  description: 就 -1 返回语义与 wake_page_function() 等特殊 waiter 的文档化给出意见
generated_at: '2026-11-26T23:55:00+08:00'
source_email_count: 1
related_articles:
- sched-20261123-003
- sched-20261124-011
- sched-20261125-001
tags:
- hang
title: 'sched/wait: Queue non-exclusive waiters at the head in do_wait_intr*()'
layout: article
---

## TL;DR

本文为增量更新，完整脉络见下。

- <a class="article-ref" href="/lkm/2026/11/23/sched-20261123-003-sched-wait-queue-non-exclusive-waiters-at-the-head-in-do-wai.html">sched-20261123-003</a>：**v2 发出（2 补丁）**——Mani Tofigh 修「非独占等待者排在 `EPOLLEXCLUSIVE` 之后可永久睡眠」的缺陷（`do_wait_intr()/do_wait_intr_irq()` 的非独占加入改为插队头），1/2 是原修复 rebase 到 `cea5f91daa3a`，2/2 按 Oleg 建议让 `__wait_event_interruptible_locked()` 接收 `wq_flags` 而非 0/1 exclusive 参数；Oleg Nesterov 对两补丁都给了 `Reviewed-by`。
- <a class="article-ref" href="/lkm/2026/11/24/sched-20261124-011-sched-wait-queue-non-exclusive-waiters-at-the-head-in-do-wai.html">sched-20261124-011</a>：**Linus Torvalds 明确反对「把非独占等待者插队头」的方向**——「We need to fix the disaster area that is epoll, rather than work around more epoll bugs elsewhere」，主张停止 wait-queue 顺序游戏、唤醒总是遍历全队列，并给 `WQ_FLAG_EPOLLEXCLUSIVE` 之类的方案；Oleg 认为 Mani 的 patch 仍可先合入但 changelog 别提 EPOLLEXCLUSIVE。
- <a class="article-ref" href="/lkm/2026/11/25/sched-20261125-001-sched-wait-queue-non-exclusive-waiters-at-the-head-in-do-wai.html">sched-20261125-001</a>：**Linus 发出并合的替代 7 补丁系列**（git 分支 `review/wait-tail-only`）：2/7 新增 `WQ_FLAG_POLL_EXCLUSIVE` 给用户态 poll 等待者（不占 `nr_exclusive`、不终止遍历），3/7-5/7 让 eventpoll/io_uring 改用该语义，5/7 把所有新 waiter 统一改为 FIFO 队尾入队，6/7-7/7 删除不再需要的 `__add_wait_queue_*` helper 并修 `sctp`/`eventpoll`/`io_uring/poll` 的独占唤醒误用；Oleg 评审指出 `wake_up_all*()` 时 `poll_woken = nr_exclusive > 0` 不正确、需 `bool all = !nr_exclusive`，并担忧 `wake_page_function()` 返回 -1 的行为变化。
- sched-20261126（今天）：Linus 在该线程答复 Oleg 关于 `-1` 返回值的担忧——只有少数路径返回 -1 以跳出遍历，且这些路径没有其它等待者；`wake_page_function()` 在接管锁时返回 -1，因为唤醒的「理由」已消失、后面也无人可唤醒，属另一类情形，已在「always queue new waiters at the tail」提交里加入扩展注释。Linus 还说明已把 Oleg 的意见与若干 `Reviewed-by`/`Acked-by` 补进对应 commit（自嘲「Maybe I should have added it to the head, but I was lazy」）。

## 背景与问题

（承接 <a class="article-ref" href="/lkm/2026/11/12/sched-20261112-005-sched-wait-queue-non-exclusive-waiters-at-the-head-in-do-wai.html">sched-20261112-005</a> → <a class="article-ref" href="/lkm/2026/11/23/sched-20261123-003-sched-wait-queue-non-exclusive-waiters-at-the-head-in-do-wai.html">sched-20261123-003</a>）`wait_event_interruptible_locked_irq()`（eventfd/timerfd 用）等待时，`do_wait_intr_irq()` 把 reader 加到队列尾部，排在 `EPOLLEXCLUSIVE` 的 epoll 条目之后，而 `__wake_up_common()` 唤醒到独占条目即停；若被唤醒的 epoll 任务被杀掉或因故不读该文件，writer 的唤醒信号不会再被传递给排在其后的普通 reader——reader 永远睡眠。原 v2 修复把 `do_wait_intr*()` 的非独占加入改为插到队头。

Linus 在 11-24/11-25 把它提升为 waitqueue/epoll 的设计问题：`WQ_FLAG_EXCLUSIVE` 早期「在独占条目处停止遍历」只是 premature optimization，衍生出队列顺序敏感与一堆 `__add_wait_queue_*` 变体；用户态消费者（eventpoll/io_uring）用 exclusive wait 只是为避免 thundering herd，却不保证「会真正处理事件」，由此产生的占位/吞事件才是根因。今日的争议点收窄到 `__wake_up_common()` 新语义下一个细节：唤醒函数返回负值（-1）跳出循环的语义是否被改变。

## 技术方案

（承接 <a class="article-ref" href="/lkm/2026/11/12/sched-20261112-005-sched-wait-queue-non-exclusive-waiters-at-the-head-in-do-wai.html">sched-20261112-005</a> → <a class="article-ref" href="/lkm/2026/11/25/sched-20261125-001-sched-wait-queue-non-exclusive-waiters-at-the-head-in-do-wai.html">sched-20261125-001</a>）Linus 的 7 补丁替代系列（11-25 发出，缓存中有说明与各补丁要点）：

- **1/7 `sctp: don't let a blocked reader take write-space wakeups`**：修 `net/sctp/socket.c` 阻塞 reader 误吞 write-space 唤醒。
- **2/7 `sched/wait: add WQ_FLAG_POLL_EXCLUSIVE for user space waiters`**：新增 `WQ_FLAG_POLL_EXCLUSIVE`（0x20）。`__wake_up_common()` 中带该标志且 `poll_woken` 已置位的条目直接跳过；回调返回 >0 时，普通 exclusive 仍按 `!--nr_exclusive` 计数并在减到 0 时终止遍历，poll-exclusive 只置起 `poll_woken = nr_exclusive > 0`、不递减 `nr_exclusive`、不终止 walk；`nr_exclusive == 0`（wake-all/POLLFREE）仍调用每个条目。
- **3/7 `eventpoll: don't claim real exclusivity for EPOLLEXCLUSIVE`**、**4/7 `io_uring/poll: don't claim real exclusivity for EPOLLEXCLUSIVE`**：让用户态 poll 改用 `WQ_FLAG_POLL_EXCLUSIVE`。
- **5/7 `sched/wait: always queue new waiters at the tail`**：`__add_wait_queue()` 改为直接 `list_add_tail()`；`add_wait_queue_priority()` 吸收原优先级插队逻辑保持头部；`prepare_to_wait_event()` 不再区分 exclusive/non-exclusive，统一调用 `__add_wait_queue()`；`__add_wait_queue_exclusive()` 暂保留（epoll 内部 LIFO 用）。
- **6/7 `sched/wait: remove __add_wait_queue_entry_tail()`**、**7/7 `sched/wait: remove the __add_wait_queue_*exclusive() helpers`**：删除与 `__add_wait_queue()` 重复或不再需要的 helper，调用点（`blk-iocost`、`i915_sw_fence`、`orangefs`、`percpu-rwsem`、`filemap`、`wait.c`、`eventpoll.c`、`ubifs/journal.c`）改为 `__add_wait_queue()` 或 open-code。

今日 Linus 的补充（无新代码）：

- 回应 Oleg 对 `wake_page_function()` 返回 -1 会改变行为的担忧：只有很少几处 waiter 返回负值以跳出循环，而「返回 -1 意味着你让其它唤醒都变得无意义」，因此这些情形下本就没有其它 waiter；`wake_page_function()` 接管锁后返回 -1 是因为页不再解锁、唤醒理由消失，属不同类别。已在 5/7「always queue new waiters at the tail」的提交信息里补了更详细的注释。
- 说明已把 Oleg 提的意见以及若干 `Reviewed-by`/`Acked-by` 更新进分支（包括本应加在队头/队尾的说明，自嘲偷懒）。

## 版本演进与当前进展

*current_version: v2（2026-11-22，`<20261122-b4-sched-wait-intr-head-v2-1-4a764b64e8ce@columbia.edu>`，Mani 的原 2 补丁系列；审核方向已被 Linus 的 7 补丁替代系列取代）*。

- v1（Mani，单补丁）→ v2（2 补丁）：修 `do_wait_intr*()` 的非独占等待者插队头；Oleg 给 `Reviewed-by`。
- 11-24：Linus 反对该方向，提出「停止顺序依赖、改 epoll 侧」。
- 11-25：Linus 发出 7 补丁替代系列（`review/wait-tail-only`），Oleg 评审两处细节（`nr_exclusive == 0` 判定、返回 -1 语义）。
- 11-26（今天）：Linus 在原 `sched/wait: Queue non-exclusive waiters at the head` 线程回应 Oleg 的 -1 担忧并说明已按意见更新提交；未发出新版本号。

## Maintainer 意见与讨论焦点

- **Linus Torvalds（维护者/该替代系列作者）**：
  - 已就返回 -1 的语义作答（只有少数 waiter 返回负值以跳出遍历、且这些路径没有其它 waiter；`wake_page_function()` 接管锁后唤醒理由消失属另一类），并在「always queue new waiters at the tail」提交中补充了更详细的注释；
  - 承认 `__wake_up_common()` 的新判定「a bit messy」，但主张逻辑与旧代码一致：`nr_exclusive` 从来不是「0 等于 wake-all」，而是「0 或负值等于 wake-all，只有正值下降到 0 才停止遍历」，poll_woken 逻辑只是该规则的延伸（11-25 回复中表态）；
  - 已把 Oleg 的意见与 `Reviewed-by`/`Acked-by` 修进提交。
- **Oleg Nesterov**：此前（11-25）坚持认为 `wake_up_all*()` 下 `poll_woken = nr_exclusive > 0` 不对、需 `bool all = !nr_exclusive`，并担忧 `wake_page_function()` 返回 -1；今天 Linus 回应后本线程暂无 Oleg 新回复（缓存中未见）。
- 方向上的分歧仍未完全消弭：Mani 摘要提交被 Linus 的替代方案吸收，但 Oleg 仍偏好「先合入 Mani 的 `do_wait_intr*()` trivial 修复」；无 NAK。

## 合入评估

*likelihood=medium*。Linus 亲自发并合的 7 补丁系列走在主干线上（11-25 已更新提交、补 Reviewer 标签），方向基本已定；剩下的是个别语义细节（`-1` 返回值、`nr_exclusive == 0` 的判定）与 Oleg 是否满意，以及 epoll/io_uring 侧 Linus 自述未实际测试。

*blocking_issues*：① Oleg 对 `-1` 返回语义和 `nr_exclusive == 0` 判定尚未明确 ACK；② epoll/io_uring 改动缺少实测验证（Linus 仅做了 allmodconfig/本机配置编译与运行观察）；③ 原 Mani 2 补丁与 Linus 7 补丁如何取舍（是否先合 Mani 的 `do_wait_intr*()`）未定。

*next_action*：Oleg/维护者确认新语义；对 epoll/io_uring 路径做实际运行测试；决定 Mani 提交的去留。

## 效果评估

- 无性能数字。原缺陷有确定性 hypervisor 复现与 C reproducer（约 2 秒内命中，作者在 v2 阶段给出）；今日无新增测试数据。Linus 自述其 7 补丁只做了编译与本机运行观察，明确未测 epoll/io_uring 侧。

## 我可以参与的点

- **testing**：实际运行 epoll + `EPOLLEXCLUSIVE` 与 io_uring/poll 场景，验证 `WQ_FLAG_POLL_EXCLUSIVE` 语义下不再有「吞唤醒」且无 thundering herd 回退。
- **testing**：跑 Mani 的 reproducer 在 Linus 7 补丁系列下验证 `do_wait_intr*()` 的永久睡眠问题确实消失。
- **review**：审阅 2/7 `__wake_up_common()` 中 `poll_woken` 与 `nr_exclusive` 在新旧策略交织下的边界（wake-all、POLLFREE、独占计数为 0）。
- **discussion**：就 `-1` 返回语义与 `wake_page_function()` 这类特殊 waiter 是否需要在注释/文档中固化给出意见。

## 参考链接

- Linus 今日回复: https://lore.kernel.org/all/CAHk-=whanFATRSwcW9TCa+4zR=k_QnNFtgxnFCg1d_vr6Ye=OA@mail.gmail.com/
- v2 1/2: https://lore.kernel.org/all/20261122-b4-sched-wait-intr-head-v2-1-4a764b64e8ce@columbia.edu/
- v2 cover: https://lore.kernel.org/all/20261122-b4-sched-wait-intr-head-v2-0-4a764b64e8ce@columbia.edu/
- topic 分支 commit 线程（引用）: https://lore.kernel.org/all/CAHk-=wgNZfCN5qW-0pOK_TFBscqTu6an7fK5pEkxewg-Aif1Fg@mail.gmail.com/
- 前几日文章: <a class="article-ref" href="/lkm/2026/11/23/sched-20261123-003-sched-wait-queue-non-exclusive-waiters-at-the-head-in-do-wai.html">sched-20261123-003</a>、<a class="article-ref" href="/lkm/2026/11/24/sched-20261124-011-sched-wait-queue-non-exclusive-waiters-at-the-head-in-do-wai.html">sched-20261124-011</a>、<a class="article-ref" href="/lkm/2026/11/25/sched-20261125-001-sched-wait-queue-non-exclusive-waiters-at-the-head-in-do-wai.html">sched-20261125-001</a>
