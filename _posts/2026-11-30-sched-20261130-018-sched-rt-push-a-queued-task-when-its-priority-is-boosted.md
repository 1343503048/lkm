---
id: sched-20261130-018
date: '2026-11-30'
subject: 'sched/rt: push a queued task when its priority is boosted'
subsystem: sched
type: fix
status: under_review
severity: medium
thread_root_msgid: <179526068763.97100.12205093734161349836@gmail.com>
lore_url: https://lore.kernel.org/all/179526068763.97100.12205093734161349836@gmail.com/
authors:
- Chaosheng Qu
maintainers_involved:
- Sebastian Andrzej Siewior
- Steven Rostedt
current_version: v1
patch_series:
- version: v1
  msgid: <179526068763.97100.12205093734161349836@gmail.com>
  date: '2026-11-21'
  summary: 排队非当前 RT 任务优先级提升时入队 push，覆盖 pull 侧够不到的场景
  review_outcome: Sebastian 质疑 pushable_tasks 记账与 RT_PUSH_IPI 差异，作者 11-28 确认并给出 v2
    修正；11-30 Steven 给出 if/else 结构 nit；v2 尚未发出
upstream_commit: null
fixes_commit: null
merged_branch: null
merge_assessment:
  likelihood: medium
  blocking_issues:
  - v2 补丁尚未正式发出（需含 pushable 重挂与 Steven 的 if/else 结构）
  - 等 Martin 真机 + RT_PUSH_IPI on/off 验证
  - 需 Sebastian 对 v2 方案确认
  next_action: 作者按 Steven nit 与既有 v2 设计发出 v2；Martin/Sebastian 验证后由 RT 维护者收取
contribution_opportunities:
- kind: testing
  description: 真机 + RT_PUSH_IPI on/off 复测 boost 迁移场景，并帮 Martin 复跑 QEMU 复现程序
- kind: review
  description: 核对 v2 中 pushable 重挂与 if/else 条件互斥、覆盖完整且不重复入队
- kind: discussion
  description: 给出 RT_PUSH_IPI on/off 亲和过滤差异实测数据与 changelog 语义建议
generated_at: '2026-11-30T23:59:00+08:00'
source_email_count: 1
related_articles:
- sched-20261121-004
- sched-20261124-019
- sched-20261128-008
tags:
- rt
title: 'sched/rt: push a queued task when its priority is boosted'
layout: article
---

## TL;DR

本文为增量更新，完整脉络见下。

- <a class="article-ref" href="/lkm/2026/11/21/sched-20261121-004-sched-rt-push-a-queued-task-when-its-priority-is-boosted.html">sched-20261121-004</a>：Chaosheng Qu 修 sched/rt 的一个迁移延迟问题：PI boost 把排队 RT 任务提到高于其它 CPU 上所有任务，但它仍不能在自己的 rq 上跑（当前任务优先级相同或更高），`prio_changed_rt()` 只 `resched_curr()`，任务要等当前任务自己让出；pull 侧 `pull_rt_task()` 只挑亲和包含本 CPU 的任务，mask 不含刚 idle CPU 的任务不可达。作者补丁在排队非当前 RT 任务优先级提升时入队一个 push。作者在 4-vCPU QEMU 上给出基准（RT_PUSH_IPI off）：baseline 1/5 获救（约 802/1161/1312/30/1280 ms），打补丁 5/5 获救（约 14/1/0.2/0.2/0.8 ms）。
- <a class="article-ref" href="/lkm/2026/11/24/sched-20261124-019-sched-rt-push-a-queued-task-when-its-priority-is-boosted.html">sched-20261124-019</a>：**Sebastian Andrzej Siewior 首次正式介入**——请 Martin 验证该补丁是否能解决其问题，并复述补丁行为：仅当被 boost 任务优先级更高且未在运行时才 `resched_curr()` 强制调度事件，若其优先级低于当前运行任务则留在 CPU 等待；同时提出两点疑问：①任务的 PI boost 若未成为本地 CPU 最高优先级则「seems not to do anything」，而此时该任务在阻塞时应被加入 `pushable_tasks` 列表；②不理解为何开启 `RT_PUSH_IPI` 时问题本来就「work」——推测 `RT_PUSH_IPI` 的 IPI 会让 `pull_rt_task()` 遍历所有 CPU 找到匹配的 boosted 任务，而未开启时仅限某个可能因亲和性不合适的 CPU。仍待 Martin/作者回应。
- <a class="article-ref" href="/lkm/2026/11/28/sched-20261128-008-sched-rt-push-a-queued-task-when-its-priority-is-boosted.html">sched-20261128-008</a>：**作者 Chaosheng Qu 回复 Sebastian，承认两点均说对了**——① `prio_changed_rt()` 只在被 boost 任务压过 donor 时才到达 `resched_curr()`，原 changelog 写得太简略；② pushable entry 才是真正问题：`@p` 早已在 `rq->rt.pushable_tasks` 上（`enqueue_task_rt()` 入队时加入、排队期间无人移除），但 plist node 与 `rq->rt.highest_prio.next` 仍保存入队时优先级，boost 后 `pick_next_pushable_task()` 可能返回别的任务，过期 `highest_prio.next` 也会把 `@p` 挡在 pull 路径过滤之后。**v2 将在 `rt_queue_push_tasks()` 前先 `dequeue_pushable_task()` 再 `enqueue_pushable_task()` 以新优先级重挂 entry**，并以 `p->prio >= rq->donor->prio` 跳过 `resched_curr()` 已处理的场景；同时解释 `RT_PUSH_IPI` on 时 `pull_rt_task()` 改走 `tell_cpu_to_push()`/`find_lowest_rq()` 按任务自身 `cpus_mask` 选目标 CPU。复现基于 4-vCPU QEMU（TCG、无 KVM）、非 RT 内核、RT_PUSH_IPI off。
- <a class="article-ref" href="/lkm/2026/11/30/sched-20261130-018-sched-rt-push-a-queued-task-when-its-priority-is-boosted.html">sched-20261130-018</a>（今天）：**Steven Rostedt 正式回帖给实现 nit**——针对 v1 `prio_changed_rt()` 的改动，建议写成 if/else 结构：当 `p->prio < rq->donor->prio` 时只 `resched_curr(rq)`；否则（`else if`）在 `oldprio > p->prio && p->nr_cpus_allowed > 1` 时调用 `rt_queue_push_tasks(rq)`，并附注释「任务优先级提升了但没超过当前运行任务，可能有其它 CPU 可以跑它」。作者尚未回复/发 v2；Sebastian 与 Martin 对 v2 的确认仍未见。

## 背景与问题

（承接 <a class="article-ref" href="/lkm/2026/11/21/sched-20261121-004-sched-rt-push-a-queued-task-when-its-priority-is-boosted.html">sched-20261121-004</a> / <a class="article-ref" href="/lkm/2026/11/24/sched-20261124-019-sched-rt-push-a-queued-task-when-its-priority-is-boosted.html">sched-20261124-019</a> / <a class="article-ref" href="/lkm/2026/11/28/sched-20261128-008-sched-rt-push-a-queued-task-when-its-priority-is-boosted.html">sched-20261128-008</a>）PI boost 可把排队任务提到高于其它 CPU 上所有可运行任务的优先级，而它仍无法在自己 rq 上运行（当前任务优先级相同或更高）。`prio_changed_rt()` 此时只 `resched_curr()`，任务只能等当前任务调度出去。pull 侧也救不了它：`pull_rt_task()` 只挑亲和含 pulling CPU 的任务，因此 mask 不包含刚 idle CPU 的任务在运行任务自己让出前不可达。`RT_PUSH_IPI` off 时，这表现为毫秒级迁移 vs 等 hog 跑完。

Sebastian Andrzej Siewior 指出：按补丁行为，被 boost 任务若未成为本地 CPU 最高优先级，则本地 `resched_curr()` 不会帮助它；此时若任务在阻塞时被加入 `pushable_tasks` 列表，push 才有机会把它移到别的 CPU。同时他质疑为何 `RT_PUSH_IPI` 开启时问题「本来就能 work」。作者确认原补丁 posted 版本确实存在漏洞：排队的 RT 任务 `@p` 已经在 `rq->rt.pushable_tasks` 上，但其 plist 排序键与 `rq->rt.highest_prio.next` 缓存仍是入队时优先级，boost 后两者都不会更新，push 路径与 pull 路径的过滤都会使用过期优先级。

## 技术方案

（承接 <a class="article-ref" href="/lkm/2026/11/21/sched-20261121-004-sched-rt-push-a-queued-task-when-its-priority-is-boosted.html">sched-20261121-004</a>）排队非当前 RT 任务优先级提升时入队一个 push。`push_rt_task()` 已会拒绝迁移不可 push 的任务、且在任务优先级高于当前任务时跳过 reschedule 路径，所以新增回调只在存在迁移目标时生效。原 diff 为 `kernel/sched/rt.c` 的 13 行改动；作者注明这是与 Steve（Steven Rostedt）在 10 月讨论过的修法。

**作者给出的 v2 修正设计（针对 Sebastian 两点，承接 <a class="article-ref" href="/lkm/2026/11/28/sched-20261128-008-sched-rt-push-a-queued-task-when-its-priority-is-boosted.html">sched-20261128-008</a>）**：

```c
	if (oldprio > p->prio && p->nr_cpus_allowed > 1) {
		dequeue_pushable_task(rq, p);
		enqueue_pushable_task(rq, p);
		if (p->prio >= rq->donor->prio)
			rt_queue_push_tasks(rq);
	}
```

- `prio_changed_rt()` 侧：只有 boosted task 压过 donor 时才走到 `resched_curr()`。
- pushable entry 侧：boost 后、入队 push 前先 `dequeue_pushable_task()` 再 `enqueue_pushable_task()` 以新优先级重挂 entry，更新 plist node 与 `rq->rt.highest_prio.next`。
- `p->prio >= rq->donor->prio` 守卫只为跳过 `resched_curr()` 已处理的场景：若 boost 让 `@p` 压过当前 donor，本地 reschedule 会直接运行它，push 是浪费。
- **`RT_PUSH_IPI` 路径解释**：`pull_rt_task()` 遍历 `rq->rd->rto_mask`，`pick_highest_pushable_task(src_rq, this_cpu)` 只接受 `cpus_mask` 包含 pulling CPU 的任务；开启 `RT_PUSH_IPI` 后 `pull_rt_task()` 不做 pull，而是调用 `tell_cpu_to_push()`，由过载 CPU 通过 `find_lowest_rq()` 用任务自身 `cpus_mask` 选目标 CPU。因此同一负载 RT_PUSH_IPI on 能迁移、off 会被 hog 挡住。

**今日 Steven Rostedt 的 nit（对 v1 diff 结构）**：

```c
	if (p->prio < rq->donor->prio) {
		resched_curr(rq);
	} else if (oldprio > p->prio && p->nr_cpus_allowed > 1) {
		/*
		 * The task priority increased but not more than the
		 * current running task. There may be other CPUs that this
		 * task can now run on. Let's check for that.
		 */
		rt_queue_push_tasks(rq);
	}
```

该建议把「压过 donor 则本地重调度」与「未压过但优先级提高且有迁移目标则 push」表达为互斥的 if/else，并指出应在 else 分支补注释；与作者 v2 计划的 `p->prio >= rq->donor->prio` 守卫方向一致（等价于「不高于 donor 时才 push」），但更直观且明确说明两分支互斥。

## 版本演进与当前进展

*current_version: v1（2026-11-21，`<179526068763.97100.12205093734161349836@gmail.com>`，单补丁）*。

- 2026-11-21：v1 发出，附 4-vCPU QEMU 基准与复现描述，当日无 review。
- 2026-11-24：Sebastian Andrzej Siewior 评审，提出 `pushable_tasks` 记账与 `RT_PUSH_IPI` 差异两点疑问并请 Martin 验证实际场景。
- 2026-11-28：作者回复确认 Sebastian 两点均成立，给出 v2 的 `dequeue_pushable_task()`/`enqueue_pushable_task()` 修正代码与 `RT_PUSH_IPI` path 解释；v2 尚未正式发出。
- **2026-11-30（今天）**：Steven Rostedt 回复 v1 线程给出 if/else 结构 nit 与注释建议（`<20261130091603.51ee966b@gandalf.local.home>`）；v2 仍未发出，作者尚未回应。

## Maintainer 意见与讨论焦点

- **Steven Rostedt（sched/rt 维护者）**：今日正式给出代码结构 nit——建议 if/else 表达两分支互斥，并在 else 分支注释「优先级提升了但没超过当前运行任务，可能有其它 CPU 可运行它」。属实现风格意见，无反对方向。
- **Sebastian Andrzej Siewior（PREEMPT_RT 维护者）**：11-24 提出 `pushable_tasks` 记账与 `RT_PUSH_IPI` 差异两点疑问并请 Martin 验证；作者 11-28 已确认并采纳为 v2 修正；尚无 Sebastian 对 v2 方案的进一步确认。
- **Martin**：被 Sebastian 请验证实际场景，目前缓存未见其反馈（作者称可在 v2 前先提供复现程序）。
- 无 NAK；当前焦点：v2 是否合并 Steven 的 if/else 形式、`pushable_tasks` 重挂实现完整性与 Martin 真机验证结果。

## 合入评估

*likelihood=medium*。方向与根因已获 Sebastian 与 Steven 两位维护者层面的认可（Steven 甚至直接给出期望的代码结构与注释），作者也承诺了正确的 pushable 重挂方案；但 v2 尚未正式发出，尚无 Sebastian/Martin 对 v2 的确认，且 Steven 建议的 if/else 与作者拟用守卫需在 v2 中合并为一致实现。*blocking_issues*：① v2 补丁尚未正式发出（需包含 pushable 重挂与 Steven 的 if/else 结构）；② 等 Martin 真机（非 TCG）+ `RT_PUSH_IPI` on/off 验证；③ 需 Sebastian 对 v2 的 `dequeue/enqueue_pushable_task` 方案确认。*next_action*：作者按 Steven nit 与既有 v2 设计发出 v2（必要时附独立复现程序）；Martin/Sebastian 验证后由 RT 维护者收取。

## 效果评估

作者基准（承接 <a class="article-ref" href="/lkm/2026/11/21/sched-20261121-004-sched-rt-push-a-queued-task-when-its-priority-is-boosted.html">sched-20261121-004</a>，4-vCPU QEMU guest，TCG 非 KVM，非 RT 内核，RT_PUSH_IPI off；L=FIFO10 mask{cpu1,cpu3}、X=FIFO99 hog cpu1、W=FIFO90 在 cpu2 阻塞于 L 的 PI mutex、R=FIFO60 在 cpu3）：

- baseline：1/5 获救，802.8 / 1161.0 / 1311.8 / 30.2 / 1280.0 ms
- patched：5/5 获救，13.8 / 1.1 / 0.2 / 0.2 / 0.8 ms

为作者自测，未见第三方独立复现；复现为 4-vCPU QEMU（TCG，无 KVM）、非 RT 内核、RT_PUSH_IPI off。尚无 v2（含 pushable 重挂）的新基准数据；今日 Steven 无效果数据。

## 我可以参与的点

- **testing**：在真机（非 TCG）+ `RT_PUSH_IPI` on/off 两种配置下复测该场景，验证 v2 的 pushable_tasks 重挂在 boost 后确实能选中并迁移 `@p`；同时帮助 Martin 复跑作者提供的 4-vCPU QEMU 复现程序。
- **review**：核对 v2 中 `dequeue_pushable_task()`/`enqueue_pushable_task()` 与 Steven 的 if/else 结构合并后，`p->prio < rq->donor->prio` 与 `oldprio > p->prio && p->nr_cpus_allowed > 1` 两个条件互斥且覆盖所有 boost 情形、不与既有 push 逻辑重复入队。
- **discussion**：给出 `RT_PUSH_IPI` on/off 下亲和过滤差异的实测数据，并建议在 changelog 中补充 Steven 注释所表达的语义。

## 参考链接

- lore thread（v1）: https://lore.kernel.org/all/179526068763.97100.12205093734161349836@gmail.com/
- Sebastian 评审与提问: https://lore.kernel.org/all/20261124120829.53F8ppqc@linutronix.de/
- 作者 11-28 回复（v2 说明）: https://lore.kernel.org/all/1795844918.22303.56574936672463@163.com/
- Steven Rostedt 今日 if/else nit: https://lore.kernel.org/all/20261130091603.51ee966b@gandalf.local.home/
