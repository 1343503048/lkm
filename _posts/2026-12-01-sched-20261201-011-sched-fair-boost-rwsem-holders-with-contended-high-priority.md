---
id: sched-20261201-011
date: '2026-12-01'
subject: 'sched/fair: Boost rwsem holders with contended high-priority waiters'
subsystem: sched
type: feature
status: rfc
severity: none
thread_root_msgid: <20261201062738.1047159-1-penghuang@google.com>
lore_url: https://lore.kernel.org/all/20261201062738.1047159-5-penghuang@google.com/
authors:
- Peng Huang
maintainers_involved: []
current_version: v2
patch_series:
- version: v1
  msgid: <20261119224954.196990-3-penghuang@google.com>
  date: '2026-11-19'
  summary: RFC 3 补丁：跟踪 task 持有的 rwsem 与 waiter 优先级，对 fair 持锁者临时提升 effective priority/EEVDF
    weight，带 KUnit
  review_outcome: 无反馈
- version: v2
  msgid: <20261201062738.1047159-1-penghuang@google.com>
  date: '2026-12-01'
  summary: RFC 6 补丁：boost 仅提升 fair load weight（封顶 nice -20）、per-CPU rwsem_holders
    + tick 最多 16 个、Proxy Execution 适配、KUnit 16 cases/20 tests
  review_outcome: 当日无评审回复
upstream_commit: null
fixes_commit: null
merged_branch: null
merge_assessment:
  likelihood: unknown
  blocking_issues:
  - 无任何调度或 locking 维护者表态
  - cover 与 1/6–3/6 未在缓存中，前半部分改动无法确认
  - 无真实硬件端到端 benchmark（仅 UML KUnit A/B）
  - 与 proxy execution/rt_mutex PI 的语义分工仍需论证
  next_action: 等维护者表态；作者在真实 rwsem 争用 workload 补数据并回应设计取舍
contribution_opportunities:
- kind: testing
  description: 在真实硬件 rwsem 争用 workload（sched-messaging/rt-app/读写混合）测反转延迟与 fastpath
    开销
- kind: review
  description: 审阅 set_load_weight 接入与 tick 扫描/链表摘除在 delayed dequeue、throttling、class
    switch、Proxy Execution 下的完整性
- kind: discussion
  description: 与 rwsem 引入真正 PI 及 rt_mutex PI/proxy execution 分工对照，推动 Peter/Waiman
    表态
generated_at: '2026-12-01T23:59:00+08:00'
source_email_count: 3
related_articles:
- sched-20261120-013
tags:
- cfs
- eevdf
title: 'sched/fair: Boost rwsem holders with contended high-priority waiters'
layout: article
---

## TL;DR
本文为增量更新，完整脉络见下。

- <a class="article-ref" href="/lkm/2026/11/20/sched-20261120-013-sched-boost-rwsem-holders-with-contended-high-priority-waite.html">sched-20261120-013</a>：Peng Huang（Google）发 RFC 3 补丁系列：跟踪每个任务持有的 rw_semaphore 与每把 rwsem 上的最高优先级 waiter，对「持锁且被高优先级 waiter 竞争」的 fair 任务临时提升其 effective priority 与 EEVDF weight，以缓解读/写 rwsem 上的优先级反转。带 KUnit 自测与可选的 `rwsem_sched_boost=` 开关。纯 RFC、无 cover、无维护者表态。
- sched-20261201（今天）：系列扩为 **RFC v2（6 补丁）**，当日缓存收到 4/6、5/6、6/6（cover 与 1/3 等前序补丁未在缓存中）。v2 把 boost 明确限定在 fair 类：新增 `p->rwsem_boost.prio`（无竞争时为 `MAX_PRIO`）喂给 `set_load_weight()`，只提升 fair load weight（封顶 nice -20），不碰 `p->prio`/`static_prio`/rt_mutex PI；在 `rq->rwsem_holders` 上追踪可运行的 fair 持锁者，tick 时扫描最多 16 个（轮转）刷新 boost，并在持锁者得 boost 后高于 current 且可抢占时触发 resched；KUnit 测试扩到 16 个 case（20 个测试），新增 pinned-CPU A/B 反转测试（nice -10 writer 从约 2 s 降到约 40 ms on UML）。v2 当日无任何评审回复。

## 背景与问题
（承接 <a class="article-ref" href="/lkm/2026/11/20/sched-20261120-013-sched-boost-rwsem-holders-with-contended-high-priority-waite.html">sched-20261120-013</a>）读写信号量是内核里常见的优先级反转源：一个低优先级任务持有 rwsem，被高优先级（RT/DL，或更高 nice 的 fair）任务竞相等待时，持锁者不会因 waiter 而得到调度优先级提升（mutex 有 rt_mutex PI 机制，rwsem 没有）。结果高优先级 waiter 被低优先级持锁者长时间阻塞。系列试图用「调度侧 boost」而非「锁侧 PI」来缓解：不修改用户可见的 `static_prio`/`nice`，仅在调度路径临时提升持锁者。

v2 进一步面对并发与语义责任：持锁者的 `held[]` 在别的任务看来必须安全可读（只有该任务自己在运行时才能释放 rwsem），boost 必须在所有 dequeue 路径（含 delayed dequeue、throttling、class switch）清理，且要覆盖 queued waiter 之间的传递链（holder 也是 waiter）与 Proxy Execution 下的 donor 语义；所有刷新必须限制在 `rq->lock` 下每次 tick 的工作量。

## 技术方案
（承接 <a class="article-ref" href="/lkm/2026/11/20/sched-20261120-013-sched-boost-rwsem-holders-with-contended-high-priority-waite.html">sched-20261120-013</a>，v1 三补丁）

- **1/3** `locking/rwsem, sched: track held rwsems and waiter priorities`：每个任务用定长 slot 数组（`CONFIG_RWSEM_SCHED_BOOST_SLOTS`）记录持有的 `rw_semaphore` 指针，每把 rwsem 用 `max_waiter_prio`（封顶 `MAX_RT_PRIO`）记录最高优先级竞争 waiter；阻塞加锁路径跳过 irq/atomic 守卫避免 fastpath pushf，trylock 保留 IRQ/atomic 过滤；slot 在 `preempt_disable()` 下、释放 `sem->count` 之前清空，防止其它 CPU 先获取并 free 该 sem 后 tick/preempt 仍看到它。加 `rwsem_sched_boost=` 内核参数。
- **2/3** `sched: boost rwsem holders with contended high-priority waiters`：把持 rwsem 的排队 fair 任务挂到 `rq->held_rwsem_tasks`，在 wakeup/preempt/tick/idle 负载均衡 `pull` 路径检查 waiter 需求；当 `max_waiter_prio < 任务 prio` 时临时提升 effective priority 与 EEVDF weight，unlock 时恢复、tick 上惰性断开无竞争任务。无竞争 lock/unlock 路径完全不碰 `rq->held_rwsem_tasks`。
- **3/3** `locking/rwsem: add KUnit tests for scheduler priority boost`：KUnit 覆盖 slot 跟踪、乱序解锁、slot 溢出回退、写锁降级、读写持锁者唤醒 boost、AB 优先级反转延迟、误提升检查与 fastpath 开销。

**今日 v2 接收到的补丁（4/6、5/6、6/6，cover 与前 3 枚未在缓存中）**：

- **4/6 `sched/fair: Apply rwsem holder boost to the fair load weight`**：新增 `p->rwsem_boost.prio`（无竞争为 `MAX_PRIO`）并输入 `set_load_weight()`；**不触碰** `p->prio`、`static_prio` 与 rt_mutex PI：boost 只提高 fair load weight（封顶 nice -20），从不离开 fair class。`rwsem_boost_calc_prio()` 经 `rwsem_top_waiter_prio()` 扫描持有的 slot，只在 waiter 优先级高于持锁者时 boost。unlock、`downgrade_write()` 或被信号打断的读等待后，被 boost 任务无锁重算，仅在 boost 降低时才取 `rq->lock`，并在同 CPU 有其他可运行 fair 任务时重新调度。离开 fair class 会清 boost；queued waiter 也采样自己的 boost，使 boost 可沿 rwsem 链传递。涉及 `include/linux/rwsem.h`、`include/linux/sched.h`、`init/init_task.c`、`kernel/locking/rwsem.c`、`kernel/sched/core.c`、`kernel/sched/fair.c`、`kernel/sched/sched.h`，+272/-5。
- **5/6 `sched/fair: Boost rwsem holders with contended high-priority waiters`**：在 `enqueue` 或 preemption 时把可运行的 fair 持锁者挂到 per-CPU `rq->rwsem_holders`，并在此时及每个 tick 刷新其 boost，全部在 `fair.c` 内完成，未竞争的 lock 路径完全不碰该链表。tick 中若某排队持锁者 boost 被抬高且现在高于 current 并可抢占，则重新调度 current。对别的任务 `held[]` 的读取仅在其未在别处运行时、持其 `rq->lock` 进行，故其 rwsem 在此期间不会被释放。持锁者在任何 dequeue（含 delayed dequeue、throttling、class switch）时从链表摘除。进入 fair 的任务、mutex-blocked 的 Proxy Execution donor、以及在远程运行的任务以不带 reweight 的方式挂入，使其可在 tick 时被 boost；Proxy Execution 下 `put_prev_task()` 也会在 donor 为 fair 时挂入 fair 执行上下文，非 fair donor 则等下一次 enqueue/preemption。每个 tick 最多扫描 16 个排队持锁者（轮转链表保证公平）以限制 `rq->lock` 工作量，故排队持锁者通常最多等待一个 tick。涉及 `include/linux/sched.h`、`init/init_task.c`、`kernel/sched/core.c`、`kernel/sched/fair.c`、`kernel/sched/sched.h`，+255/-2。
- **6/6 `locking/rwsem: Add KUnit tests for scheduler priority boost`**：新增 KUnit suite（16 cases、20 tests）覆盖 per-task slot 跟踪与 `sem->count` 优先级打包（解锁顺序、溢出、untrack、runtime disable、被杀的排队 reader）、fair boost 状态转换（wakeup、`downgrade_write`、SCHED_IDLE、renice、fair/RT class switch、传递链、reweight 时 PELT 同步、Proxy Execution blocked donors、无竞争不 boost）、以及 pinned-CPU A/B 反转测试（UML 上 nice -10 writer 约 40 ms 而非约 2 s）。在 UML、x86_64 QEMU（`-smp 4`、`PREEMPT_LAZY`）与 `CONFIG_SCHED_PROXY_EXEC=y` 均通过。计时用例使用 `KUNIT_CASE_SLOW`；fastpath benchmark 仅在 `rwsem_sched_boost_test.benchmark=1` 时运行。文件 `kernel/locking/rwsem_sched_boost_test.c`（1468 行）、`kernel/locking/Makefile`、`lib/Kconfig.debug`，+1486。

## 版本演进与当前进展
*current_version: v2（2026-12-01，`<20261201062738.1047159-1-penghuang@google.com>` 为 cover/首封，补丁 4/6 `<20261201062738.1047159-5-penghuang@google.com>`、5/6 `<...-6-...>`、6/6 `<...-7-...>`；共 6 补丁）*。

- v1（RFC，2026-11-19 发出、11-20 收件，3 补丁，`<20261119224954.196990-3-penghuang@google.com>` 为 2/3）：跟踪 held rwsems/waiter prio、对 fair 持锁者临时提升 effective priority 与 EEVDF weight、KUnit 三补丁；无 review（<a class="article-ref" href="/lkm/2026/11/20/sched-20261120-013-sched-boost-rwsem-holders-with-contended-high-priority-waite.html">sched-20261120-013</a>）。
- v2（RFC，2026-12-01，6 补丁）：当日缓存收到 4/6–6/6；boost 收窄为仅修改 fair load weight（永不离开 fair class、不碰 rt_mutex PI），增加 `rq->rwsem_holders` 追踪、tick 扫描上限 16 与 Proxy Execution 适配；KUnit 扩为 16 cases/20 tests 并加入 pinned-CPU A/B 与 UML/QEMU 验证结果。cover 与 1/6–3/6 未在当日缓存中获取到，无法确认相对 v1 在前半部分的具体改动。当日无评审回复。

## Maintainer 意见与讨论焦点
- 当日缓存无任何维护者或 reviewer 回复；v1 亦无反馈。
- 作者在补丁说明中主动回应的潜在争议点：① boost 不修改 `p->prio`/`static_prio`/rt_mutex PI，也不离开 fair class，只影响 fair load weight（回应「是否破坏优先级语义」的疑虑）；② 把 tick 扫描限制在 16 个持锁者并轮转，限制 `rq->lock` 工作量（回应「tick 开销过大」的疑虑）；③ 与 Proxy Execution 的交互（blocked donors、donor 非 fair 时的处理）已在 5/6 说明并有测试覆盖；④ 无竞争 lock/unlock 路径不碰链表。
- 未决/分歧：无维护者表态，因此 CPU 开销、与 rt_mutex PI/proxy execution 的长期边界、以及是否应走「rwsem 自身 PI」而非「调度侧 boost」仍是开放问题。

## 合入评估
*likelihood=unknown*。RFC v2 设计更完整、测试更充分（UML/x86_64 QEMU/Proxy Execution 通过），但仍无任何调度或 locking 维护者（Peter/Ingo/Waiman）表态；临时改 fair load weight 是否被接受、与 rt_mutex PI/proxy execution 的分工、以及对 `rq->lock` 与 fastpath 的影响都未获评审。*blocking_issues*：① 无任何维护者反馈；② cover 与 1/6–3/6 未在缓存中（无法确认前半部分改动）；③ 缺少真实硬件上的端到端 benchmark（目前仅 KUnit 内的 UML A/B 延迟）；④ 与 proxy execution / rt_mutex PI 语义的交互仍需论证。*next_action*：等调度与 locking 维护者表态，作者在真实 workload（rwsem 争用场景）补数据并回应设计取舍。

## 效果评估
- **KUnit A/B 反转测试（pinned-CPU，UML）**：nice -10 writer 等待约 40 ms，对比约 2 s（即从约 2 s 改善到约 40 ms）；用例随 6/6 在 UML、x86_64 QEMU（`-smp 4`、`PREEMPT_LAZY`）与 `CONFIG_SCHED_PROXY_EXEC=y` 均通过。
- 其余为覆盖性测试（slot 跟踪、溢出、unlock 顺序、class switch、传递链、PELT sync、无竞争不 boost 等），无真实系统 benchmark 数字；v1 曾称「无竞争路径零开销，`rq->held_rwsem_tasks` 常空、tick/pull 立即退出」，为作者主观判断，v2 仍未提供量化 fastpath 开销数据（需 `rwsem_sched_boost_test.benchmark=1` 开启的 benchmark 结果未在邮件中给出）。

## 我可以参与的点
- **testing**：在真实硬件与 rwsem 争用 workload（sched-messaging / rt-app / 读写混合负载）上测量优先级反转延迟改善与 fastpath 开销，补充目前仅有的 UML KUnit 数据。
- **review**：审阅 4/6 的 `set_load_weight()` 接入（PELT 同步、`downgrade_write`/信号打断路径的 boost 撤销）与 5/6 的 tick 扫描上限/链表摘除在 delayed dequeue、throttling、class switch、Proxy Execution 下的完整性。
- **discussion**：与「rwsem 是否应引入真正 PI」以及 rt_mutex PI/proxy execution 的分工对照，给出「调度侧 boost」路线的取舍分析，推动 Peter/Waiman 表态。

## 参考链接
- v2 cover（由 References 指向）: https://lore.kernel.org/all/20261201062738.1047159-1-penghuang@google.com/
- v2 4/6（boost 接入 fair load weight）: https://lore.kernel.org/all/20261201062738.1047159-5-penghuang@google.com/
- v2 5/6（rq->rwsem_holders 与 tick 刷新）: https://lore.kernel.org/all/20261201062738.1047159-6-penghuang@google.com/
- v2 6/6（KUnit 测试）: https://lore.kernel.org/all/20261201062738.1047159-7-penghuang@google.com/
- v1 2/3: https://lore.kernel.org/all/20261119224954.196990-3-penghuang@google.com/
- tip-bot commit: 未获取到
- stable backport: 未获取到
