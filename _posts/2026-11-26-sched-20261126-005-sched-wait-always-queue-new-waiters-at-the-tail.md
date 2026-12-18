---
id: sched-20261126-005
date: '2026-11-26'
subject: 'sched/wait: always queue new waiters at the tail'
subsystem: sched
type: fix
status: under_review
severity: low
thread_root_msgid: <20261122-b4-sched-wait-intr-head-v2-0-4a764b64e8ce@columbia.edu>
lore_url: https://lore.kernel.org/all/20261126154804.GK49833@noisy.programming.kicks-ass.net/
authors:
- Linus Torvalds
maintainers_involved:
- Peter Zijlstra
- Linus Torvalds
current_version: v1
patch_series:
- version: v1
  msgid: null
  date: null
  summary: __add_wait_queue() 统一 list_add_tail()；prepare_to_wait_event() 不再区分 exclusive；epoll
    内部暂留头部入队特例
  review_outcome: Peter Zijlstra 回『I like this :-)』；Linus 在提交里补入 wake_page_function()
    返回 -1 的说明
upstream_commit: null
fixes_commit: null
merged_branch: null
merge_assessment:
  likelihood: high
  blocking_issues:
  - epoll/io_uring 路径缺少实际运行测试
  - 与 Mani 原 2 补丁的取舍尚未定
  next_action: 补 epoll/io_uring 实测，Linus 推送更新后的分支
contribution_opportunities:
- kind: testing
  description: 跑嵌套 epoll / 多观察者唤醒顺序用例，确认保留头部入队特例不影响正确性
- kind: review
  description: 检查是否还有依赖『新 waiter 在队头』语义的调用者未被 6/7 清扫
- kind: discussion
  description: 对 add_wait_queue_priority() 保留头部语义的理由及后续清理发表意见
generated_at: '2026-11-26T23:55:00+08:00'
source_email_count: 1
related_articles:
- sched-20261125-001
tags: []
title: 'sched/wait: always queue new waiters at the tail'
layout: article
---

## TL;DR

本文为增量更新，完整脉络见下。

- <a class="article-ref" href="/lkm/2026/11/25/sched-20261125-001-sched-wait-queue-non-exclusive-waiters-at-the-head-in-do-wai.html">sched-20261125-001</a>：Linus Torvalds 的 7 补丁替代系列（分支 `review/wait-tail-only`）第 5/7 补丁——`__add_wait_queue()` 改为直接 `list_add_tail()`；`add_wait_queue_priority()` 吸收原优先级插队逻辑保持头部；`prepare_to_wait_event()` 不再区分 exclusive/non-exclusive，统一调用 `__add_wait_queue()`；为不破坏 epoll 自身唤醒顺序，`__add_wait_queue_exclusive()` 暂保留并仍在头部入队（仅作 epoll 内部 LIFO 用）。系列其余补丁（2/7 `WQ_FLAG_POLL_EXCLUSIVE` 等）同日发出。
- sched-20261126（今天）：**Peter Zijlstra 明确表态认可本补丁**——对 Linus 的 5/7 说明只回了一句「I like this :-)」；同一天 Linus 在另一线程（`sched/wait: Queue non-exclusive waiters at the head`）答复 Oleg 时说明，关于 `wake_page_function()` 返回 -1 属另一类情形的扩展注释已写进「always queue new waiters at the tail」这个提交。

## 背景与问题

（承接 <a class="article-ref" href="/lkm/2026/11/25/sched-20261125-001-sched-wait-queue-non-exclusive-waiters-at-the-head-in-do-wai.html">sched-20261125-001</a>）此前 waitqueue 的入队顺序对所有人都是特殊负担：非独占/独占等待者分别插头或插尾、带优先级的插队、`__add_wait_queue_entry_tail()` 与 `__add_wait_queue_exclusive()` 等多套 helper，而且各调用点的用法一直未被一致遵守（如 `do_wait_intr()`/`do_wait_intr_irq()` 的误用导致了可永久睡眠的 bug）。Linus 的思路是停止「靠队列顺序实现独占唤醒」的游戏：唤醒时统一遍历，靠 `WQ_FLAG_POLL_EXCLUSIVE` 等标志表达语义，入队则统一走 FIFO 队尾。

## 技术方案

（承接 <a class="article-ref" href="/lkm/2026/11/25/sched-20261125-001-sched-wait-queue-non-exclusive-waiters-at-the-head-in-do-wai.html">sched-20261125-001</a>）5/7 `sched/wait: always queue new waiters at the tail`：

- `__add_wait_queue()` 改为直接 `list_add_tail()`（统一 FIFO）；
- `add_wait_queue_priority()` 吸收原优先级插队逻辑，保持在头部插入；
- `prepare_to_wait_event()` 不再区分 exclusive/non-exclusive，统一调用 `__add_wait_queue()`；
- 为不破坏 epoll 自身的唤醒顺序，`__add_wait_queue_exclusive()` 暂保留并在头部入队——仅作 epoll 内部 LIFO 用。

配套改动在 6/7（删除与 `__add_wait_queue()` 重复的 `__add_wait_queue_entry_tail()` 并改调用点）与 7/7（删除 `__add_wait_queue_*exclusive()` 辅助函数，eventpoll/orangefs/ubifs 三处 open-code 并注明原因）。今日无代码变化。

## 版本演进与当前进展

*current_version: v1（补丁正文未在当日邮件缓存中；系列说明见 20261125-001）*。

- 11-25：Linus 发出 7 补丁系列，5/7 统一队尾入队。
- 11-26（今天）：Peter Zijlstra 回「I like this :-)」表示认可；Linus 同日补充说明已在 5/7 提交信息里加入一段扩展注释，解释「回调返回 -1 跳出遍历」与 `wake_page_function()` 这类情形的区别（绝大多数返回 -1 的等待者都没有其它 waiter，`wake_page_function()` 接管锁后唤醒理由已消失，属另一类）。

## Maintainer 意见与讨论焦点

- **Peter Zijlstra**：对 5/7 明确表示喜欢（「I like this :-)」），是该系列目前唯一的调度核心维护者正面表态。
- **Linus Torvalds**：作为作者，已在提交信息中补入 `wake_page_function()` 返回 -1 的注释，说明这类 waiter 与普通 waiter 的差异；同日在另一线程表示已把若干 `Reviewed-by`/`Acked-by` 更新进分支。
- **Oleg Nesterov**：此前对 `wake_page_function()` 返回 -1 的担忧由 Linus 上述注释/回复回应；对 5/7 本身无反对意见。

## 合入评估

*likelihood=high*。作者是 Linus 本人、方向已获 Peter Zijlstra 的正面反馈（「I like this」），补丁是纯重构/统一语义，未引入新机制；风险主要在 epoll/io_uring 侧实测不足与合并顺序依赖 2/7 的 `WQ_FLAG_POLL_EXCLUSIVE`。

*blocking_issues*：① epoll/io_uring 路径缺少实际运行测试；② 系列与 Mani Tofigh 原 2 补丁的取舍尚未定。

*next_action*：补 epoll/io_uring 实测，Linus 推送更新后的分支。

## 效果评估

- 暂无性能/测试数据；本补丁是语义统一与清理（把入队统一为队尾 FIFO，并保留 epoll 内部头部入队的特例）。Linus 自述系列只做了编译与本机运行观察。

## 我可以参与的点

- **testing**：跑 epoll 自身唤醒顺序相关用例（多 epoll 观察者、嵌套 epoll）确认「`__add_wait_queue_exclusive()` 暂留头部」不影响唤醒正确性。
- **review**：审阅 `prepare_to_wait_event()` 统一走 `__add_wait_queue()` 后，仍依赖「新 waiter 在队头」语义的调用者是否已全部覆盖（6/7 的调用点清扫是否完整）。
- **discussion**：对 `add_wait_queue_priority()` 保留头部语义的理由与后续是否可删除给出意见。

## 参考链接

- Peter 今日回复: https://lore.kernel.org/all/20261126154804.GK49833@noisy.programming.kicks-ass.net/
- Linus 的 5/7 说明（被 Peter 回复）: https://lore.kernel.org/all/CAHk-=wgNZfCN5qW-0pOK_TFBscqTu6an7fK5pEkxewg-Aif1Fg@mail.gmail.com/
- Linus 今日对 -1 语义的补充说明: https://lore.kernel.org/all/CAHk-=whanFATRSwcW9TCa+4zR=k_QnNFtgxnFCg1d_vr6Ye=OA@mail.gmail.com/
- 前一日文章: <a class="article-ref" href="/lkm/2026/11/25/sched-20261125-001-sched-wait-queue-non-exclusive-waiters-at-the-head-in-do-wai.html">sched-20261125-001</a>
