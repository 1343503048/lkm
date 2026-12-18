---
id: sched-20261126-004
date: '2026-11-26'
subject: 'sched/wait: add WQ_FLAG_POLL_EXCLUSIVE for user space waiters'
subsystem: sched
type: fix
status: under_review
severity: medium
thread_root_msgid: <20261122-b4-sched-wait-intr-head-v2-0-4a764b64e8ce@columbia.edu>
lore_url: https://lore.kernel.org/all/CAHk-=winCVsBKy0mGZK3mazNoTO73MrnmFHXNBw0UNK30Di7Fg@mail.gmail.com/
authors:
- Linus Torvalds
maintainers_involved:
- Linus Torvalds
- Oleg Nesterov
current_version: v1
patch_series:
- version: v1
  msgid: null
  date: null
  summary: 新增 WQ_FLAG_POLL_EXCLUSIVE(0x20)：用户态 poll 等待者不占 nr_exclusive、不终止唤醒遍历；wake-all
    不触发 poll_woken
  review_outcome: Oleg 质疑 nr_exclusive 变负，Linus 澄清『0 或负值为 wake-all』后 Oleg 给出 Reviewed-by
upstream_commit: null
fixes_commit: null
merged_branch: null
merge_assessment:
  likelihood: high
  blocking_issues:
  - epoll/io_uring 改动缺少实际运行测试
  - 与原 Mani 2 补丁的取舍未明确
  next_action: 补 epoll/io_uring 实测，Linus 推送更新后的分支
contribution_opportunities:
- kind: testing
  description: 编写并运行 epoll EPOLLEXCLUSIVE + 普通 reader 混合唤醒测试
- kind: review
  description: 检查 __wake_up_common() 中 poll_woken/nr_exclusive 在 wake-up-all、POLLFREE
    下的组合
- kind: discussion
  description: 建议把『zero or negative is wake-all』语义写入注释/文档
generated_at: '2026-11-26T23:55:00+08:00'
source_email_count: 2
related_articles:
- sched-20261125-001
tags:
- hang
title: 'sched/wait: add WQ_FLAG_POLL_EXCLUSIVE for user space waiters'
layout: article
---

## TL;DR

本文为增量更新，完整脉络见下。

- <a class="article-ref" href="/lkm/2026/11/25/sched-20261125-001-sched-wait-queue-non-exclusive-waiters-at-the-head-in-do-wai.html">sched-20261125-001</a>：Linus Torvalds 提出的 7 补丁替代系列（分支 `review/wait-tail-only`）中的 2/7——新增 `WQ_FLAG_POLL_EXCLUSIVE`（0x20）给 epoll/io_uring 这类用户态 poll 等待者，让它们不占 `nr_exclusive`、不终止唤醒遍历；同时把新 waiter 统一改为 FIFO 队尾入队、删除不再需要的 `__add_wait_queue_*` 辅助函数，并修 `sctp`、`eventpoll`、`io_uring/poll` 的独占唤醒误用。Oleg Nesterov 当日评审质疑 `wake_up_all*()` 时 `nr_exclusive == 0` 的 `poll_woken` 判定（认为 `nr_exclusive` 会变成负数），并对 `wake_page_function()` 返回 -1 的行为变化表示担忧。
- sched-20261126（今天）：Linus 答复「nr_exclusive 变成负数」的疑问——这在语义上就等于「原本是 0」，因为 `nr_exclusive` 从来不是「0 即 wake-all」，而是「0 或负值为 wake-all，只有正值递减到 0 才停止遍历」；wake-all 下根本不会触发 `poll_woken`，`WQ_FLAG_POLL_EXCLUSIVE` 只该唤醒其中一个带该标志的条目（wake-all 除外），`poll_woken` 逻辑只是上述规则的延伸。Oleg 承认自己误以为 `nr_exclusive` 是 unsigned，随即给出 **`Reviewed-by: Oleg Nesterov`**。

## 背景与问题

（承接 <a class="article-ref" href="/lkm/2026/11/25/sched-20261125-001-sched-wait-queue-non-exclusive-waiters-at-the-head-in-do-wai.html">sched-20261125-001</a>）waitqueue 的 `WQ_FLAG_EXCLUSIVE` 本为缓解 thundering herd，但早期「在独占条目处停止遍历」的实现带来一系列顺序敏感问题：用户态消费者（eventpoll、io_uring）并不保证「会真正处理事件」，却使用独占唤醒占住 `nr_exclusive`，被唤醒的任务若被杀或未消费事件，排在其后的真实等待者就收不到唤醒（eventfd/timerfd 场景下即永久睡眠）。Linus 的主张是停止 wait-queue 的顺序游戏、修正 epoll/io_uring 对独占语义的滥用，并给用户态 poll 等待者一个「不消费独占名额、也不终止遍历」的标志。

今日的焦点是该标志在 `__wake_up_common()` 里的计数语义：Oleg 担心 `poll_woken = nr_exclusive > 0` 与 `--nr_exclusive` 组合会让 `nr_exclusive` 变负、破坏 wake-all 的判断。

## 技术方案

（承接 Linus 的 7 补丁替代系列）2/7 在 `include/linux/wait.h` 新增 `WQ_FLAG_POLL_EXCLUSIVE`（0x20），并在 `__wake_up_common()` 中：

- 带 `WQ_FLAG_POLL_EXCLUSIVE` 且 `poll_woken` 已置位的条目直接跳过；
- 回调返回 >0 时，普通 exclusive 条目仍按 `!--nr_exclusive` 计数并在减到 0 时终止遍历；
- poll-exclusive 条目只把 `poll_woken = nr_exclusive > 0` 置起，不递减 `nr_exclusive`、也不终止遍历；
- `nr_exclusive == 0`（wake-all，含 `POLLFREE`）仍调用每个条目，此时不会置 `poll_woken`。

今日 Linus 对语义的澄清（原文要点）：

> No, I think it is correct. I agree that this logic is a bit messy, but the intent was to keep the patch minimal and the code as close to the old code as possible. … The logic in the new code is that `WQ_FLAG_POLL_EXCLUSIVE` should only wake up one of the entries that have it, *except* if it's a wake-all. For wake_all, the `poll_woken` is never triggered. And notice that "`nr_exclusive` goes negative" is exactly the *same* as "`nr_exclusive` was originally zero". So maybe it's a bit subtle, but "`nr_exclusive`" has never really had "zero is wake-all". The logic has always actually been "zero or negative is wake-all". Only positive values (that then go *down* to zero) stop the walk.

相关上下文：3/7 `eventpoll` 与 4/7 `io_uring/poll` 改用该标志（不再伪装成会消费事件的独占等待者），5/7 把所有新 waiter 改为队尾入队，6/7-7/7 删除 `__add_wait_queue_entry_tail()` 与 `__add_wait_queue_*exclusive()` helper（改 open-code 或改调 `__add_wait_queue()`）。

## 版本演进与当前进展

*current_version: v1（补丁正文未在当日邮件缓存中；系列说明见 20261125-001）*。

- 11-25：Linus 发出 7 补丁系列并说明 2/7 的语义；`WQ_FLAG_POLL_EXCLUSIVE` 的计数语义被 Oleg 质疑。
- 11-26（今天）：Linus 澄清「zero or negative is wake-all」的既有语义与 `poll_woken` 的扩展关系；Oleg 认错（「somehow I thought that that nr_exclusive is unsigned」）并给 `Reviewed-by`。
- 作者同日说明已将意见与 Reviewer 标签更新进分支提交。

## Maintainer 意见与讨论焦点

- **Linus Torvalds**：承认新判定「a bit messy」是有意把补丁做小、贴近旧代码；明确 `nr_exclusive` 语义一直是「0 或负值为 wake-all」，`poll_woken` 只是延伸；对 `wake_all` 不触发 `poll_woken`。
- **Oleg Nesterov**：此前质疑 `nr_exclusive` 会变负；今日在 Linus 解释后表示「It is, sorry for the noise. Yes, yes, this is clear」，承认自己误记其为 unsigned，给出 `Reviewed-by: Oleg Nesterov <oleg@redhat.com>`。另在前一日线程中担忧的 `wake_page_function()` 返回 -1 语义，Linus 已在 5/7「always queue new waiters at the tail」提交里补充注释说明（大多数返回 -1 的等待者没有其它 waiter，`wake_page_function()` 接管锁后唤醒理由消失属另一类），并在今日原线程回帖确认。
- 无 NAK；无核心维护者反对意见。

## 合入评估

*likelihood=high*。补丁出自 Linus 本人的 wait 分支 `review/wait-tail-only`，2/7 今天拿到 Oleg Nesterov 的 `Reviewed-by` 并澄清了唯一被质疑的计数语义；剩余风险在于 epoll/io_uring 侧改动缺少实际运行测试、以及原 Mani Tofigh 补丁与 Linus 系列的取舍。

*blocking_issues*：① epoll/io_uring 改动未实际运行测试（Linus 自述只做了编译与本机配置运行观察）；② 与 Mani 的 v2 补丁如何取舍未明确。

*next_action*：合入前补 epoll/io_uring 实测；Linus 推送更新后的分支。

## 效果评估

- 暂无性能数据；本补丁是语义/正确性改动（避免独占唤醒误吞事件）。Linus 明确未测试 epoll/io_uring 侧行为。

## 我可以参与的点

- **testing**：编写/运行 epoll + `EPOLLEXCLUSIVE` 混合唤醒测试（多个 epoll 观察者 + 普通 reader），验证 `WQ_FLAG_POLL_EXCLUSIVE` 下普通等待者不再被挡。
- **review**：检查 `__wake_up_common()` 中 `poll_woken`、`nr_exclusive` 与 `WQ_FLAG_EXCLUSIVE` 组合在所有调用者（尤其 `wake_up_all`、POLLFREE）下的行为。
- **discussion**：建议把「zero or negative is wake-all」的语义写入 `wait.h` 注释或文档，减少后续误解。

## 参考链接

- Linus 今日回复（2/7 语义澄清）: https://lore.kernel.org/all/CAHk-=winCVsBKy0mGZK3mazNoTO73MrnmFHXNBw0UNK30Di7Fg@mail.gmail.com/
- Oleg 的 Reviewed-by: https://lore.kernel.org/all/awcjSc-84AgPPdj8@redhat.com/
- v2 线程根（Mani 系列，被 2/7 承接）: https://lore.kernel.org/all/20261122-b4-sched-wait-intr-head-v2-0-4a764b64e8ce@columbia.edu/
- 前一日文章: <a class="article-ref" href="/lkm/2026/11/25/sched-20261125-001-sched-wait-queue-non-exclusive-waiters-at-the-head-in-do-wai.html">sched-20261125-001</a>
