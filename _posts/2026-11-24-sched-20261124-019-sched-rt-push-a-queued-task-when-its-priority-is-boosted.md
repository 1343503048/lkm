---
id: sched-20261124-019
date: '2026-11-24'
subject: 'sched/rt: push a queued task when its priority is boosted'
subsystem: sched
type: fix
status: under_review
severity: medium
thread_root_msgid: <179526068763.97100.12205093734161349836@gmail.com>
lore_url: https://lore.kernel.org/all/20261124120829.53F8ppqc@linutronix.de/
authors:
- Chaosheng Qu
maintainers_involved:
- Sebastian Andrzej Siewior
current_version: v1
patch_series:
- version: v1
  msgid: <179526068763.97100.12205093734161349836@gmail.com>
  date: '2026-11-21'
  summary: 排队非当前 RT 任务优先级提升时入队 push，覆盖 pull 侧够不到的场景
  review_outcome: Sebastian 请 Martin 验证并质疑 RT_PUSH_IPI on/off 差异与 pushable_tasks 记账
upstream_commit: null
fixes_commit: null
merged_branch: null
merge_assessment:
  likelihood: medium
  blocking_issues:
  - RT_PUSH_IPI on/off 行为差异机理待确认
  - 是否需将阻塞任务加入 pushable_tasks 未定
  - 等 Martin 实测反馈
  next_action: 作者回应 Sebastian 疑问并说明 RT_PUSH_IPI 差异，必要时补真机基准
contribution_opportunities:
- kind: testing
  description: 真机 + RT_PUSH_IPI on/off 复测 PI boost 场景延迟与优先级反转回归
- kind: review
  description: 核对 push 回调触发条件覆盖所有存在迁移目标的提升路径及 pushable_tasks 记账
generated_at: '2026-11-25T09:00:00+08:00'
source_email_count: 1
related_articles:
- sched-20261121-004
tags:
- rt
- preempt
title: 'sched/rt: push a queued task when its priority is boosted'
layout: article
---

## TL;DR

本文为增量更新，完整脉络见下。

- <a class="article-ref" href="/lkm/2026/11/21/sched-20261121-004-sched-rt-push-a-queued-task-when-its-priority-is-boosted.html">sched-20261121-004</a>：Chaosheng Qu 修 sched/rt 的一个迁移延迟问题：PI boost 把排队 RT 任务提到高于其它 CPU 上所有任务，但它仍不能在自己的 rq 上跑（当前任务优先级相同或更高），`prio_changed_rt()` 只 `resched_curr()`，任务要等当前任务自己让出；pull 侧 `pull_rt_task()` 只挑亲和包含本 CPU 的任务，mask 不含刚 idle CPU 的任务不可达。作者补丁在排队非当前 RT 任务优先级提升时入队一个 push。作者在 4-vCPU QEMU 上给出基准（RT_PUSH_IPI off）：baseline 1/5 获救（约 802/1161/1312/30/1280 ms），打补丁 5/5 获救（约 14/1/0.2/0.2/0.8 ms）。
- <a class="article-ref" href="/lkm/2026/11/24/sched-20261124-019-sched-rt-push-a-queued-task-when-its-priority-is-boosted.html">sched-20261124-019</a>（今天）：**Sebastian Andrzej Siewior 首次正式介入**——请 Martin 验证该补丁是否能解决其问题，并复述补丁行为：仅当被 boost 任务优先级更高且未在运行时才 `resched_curr()` 强制调度事件，若其优先级低于当前运行任务则留在 CPU 等待；同时提出两点疑问：①任务的 PI boost 若未成为本地 CPU 最高优先级则「seems not to do anything」，而此时该任务在阻塞时应被加入 `pushable_tasks` 列表；②不理解为何开启 `RT_PUSH_IPI` 时问题本来就「work」——推测 `RT_PUSH_IPI` 的 IPI 会让 `pull_rt_task()` 遍历所有 CPU 找到匹配的 boosted 任务，而未开启时仅限某个可能因亲和性不合适的 CPU。仍待 Martin/作者回应。

## 背景与问题

（承接 <a class="article-ref" href="/lkm/2026/11/21/sched-20261121-004-sched-rt-push-a-queued-task-when-its-priority-is-boosted.html">sched-20261121-004</a>）PI boost 可把排队任务提到高于其它 CPU 上所有可运行任务的优先级，而它仍无法在自己 rq 上运行（当前任务优先级相同或更高）。`prio_changed_rt()` 此时只 `resched_curr()`，任务只能等当前任务调度出去。pull 侧也救不了它：`pull_rt_task()` 只挑亲和含 pulling CPU 的任务，因此 mask 不包含刚 idle CPU 的任务在运行任务自己让出前不可达。`RT_PUSH_IPI` off 时，这表现为毫秒级迁移 vs 等 hog 跑完。

## 技术方案

（承接 <a class="article-ref" href="/lkm/2026/11/21/sched-20261121-004-sched-rt-push-a-queued-task-when-its-priority-is-boosted.html">sched-20261121-004</a>）排队非当前 RT 任务优先级提升时入队一个 push。`push_rt_task()` 已会拒绝迁移不可 push 的任务、且在任务优先级高于当前任务时跳过 reschedule 路径，所以新增回调只在存在迁移目标时生效。diff 一行 13 行的 `kernel/sched/rt.c` 改动。作者注明这是与 Steve（Steven Rostedt）在 10 月讨论过的修法，关键场景是「pull 侧因 mask 排除刚 idle CPU 而够不到」的排队任务。

今日 Sebastian 的解读（未见新代码）：补丁「only calls `resched_curr()` if the boosted task has a higher priority and is not running. Then it will force a scheduling event by calling `resched_curr()`. If it has a lower priority than the currently running task will remain on CPU and the boosted will remain waiting.」并提出可能的增强点：任务在阻塞时应当被加入 `pushable_tasks` 列表（PI boost 若未成为本地 CPU 最高优先级则似乎什么都不做），此时「A push as suggested below will try to move it to another CPU if possible」。

## 版本演进与当前进展

*current_version: v1（2026-11-21，`<179526068763.97100.12205093734161349836@gmail.com>`，单补丁）*。今日无新版本；进展为 Sebastian 的评审介入与向 Martin 征询实际场景验证。

## Maintainer 意见与讨论焦点

- **Sebastian Andrzej Siewior（PREEMPT_RT 维护者）**：请 Martin 确认该补丁是否解决其问题（「Martin, can you check if this solves your problem?」）；认可补丁基本逻辑（高优先级非运行任务才 `resched_curr()`）；质疑「A PI-boost seems not to do anything if it did not become highest priority on the local CPU」，提出应在任务阻塞时加入 `pushable_tasks` 列表并尝试 push；对「为何 RT_PUSH_IPI 开启时反而 work」给出假设（IPI 机制使 `pull_rt_task()` 遍历所有 CPU 找到匹配 CPU），询问作者「Did I get it right?」。
- **Steven Rostedt**：该修法源于其与作者 10 月的讨论（`<20261015084615.05957ae3@gandalf.local.home>` 为在案线索），本日缓存仍未见其对 v1 的正式回复。
- 无 NAK；核心待确认点：`RT_PUSH_IPI` on/off 下行为差异的机理、以及是否需补 `pushable_tasks` 列表的加入。

## 合入评估

*likelihood=medium*。方向有据（与 Steve 讨论的既成方案）、附量化数据，Sebastian 已开始评审并提出具体增强点，但尚未 ack；需要回答 `RT_PUSH_IPI` 路径差异与 pushable_tasks 记账问题后才能推进。*blocking_issues*：`RT_PUSH_IPI` on 路径行为机理待确认；是否需在阻塞时加入 `pushable_tasks` 待作者/维护者定；等 Martin 的实测反馈。*next_action*：作者回应 Sebastian 的两个问题并说明 RT_PUSH_IPI on/off 差异，必要时补充更大规模/真机 RT 基准。

## 效果评估

作者基准（2026-11-21，4-vCPU QEMU guest，TCG 非 KVM，非 RT 内核，RT_PUSH_IPI off；L=FIFO10 mask{cpu1,cpu3}、X=FIFO99 hog cpu1、W=FIFO90 在 cpu2 阻塞于 L 的 PI mutex、R=FIFO60 在 cpu3）：

- baseline：1/5 获救，802.8 / 1161.0 / 1311.8 / 30.2 / 1280.0 ms
- patched：5/5 获救，13.8 / 1.1 / 0.2 / 0.2 / 0.8 ms

为作者自测，未见第三方独立复现；今日 Sebastian 亦在等 Martin 的真实场景验证结果。

## 我可以参与的点

- **testing**：在真机（非 TCG）+ `RT_PUSH_IPI` on/off 两种配置下复测该场景，确认延迟改善与无优先级反转回归，并验证 Sebastian 假设的「RT_PUSH_IPI 下 pull_rt_task 遍历所有 CPU」机理。
- **review**：核对 push 回调触发条件是否覆盖所有「优先级提升且存在迁移目标」的路径、是否会与既有 push 逻辑重复入队；评估是否需补 blocked 任务进入 `pushable_tasks`。

## 参考链接

- lore thread: https://lore.kernel.org/all/179526068763.97100.12205093734161349836@gmail.com/
- Sebastian 评审与提问: https://lore.kernel.org/all/20261124120829.53F8ppqc@linutronix.de/
