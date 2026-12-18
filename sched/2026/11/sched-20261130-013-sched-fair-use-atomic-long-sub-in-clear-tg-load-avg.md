# sched/fair: Use atomic_long_sub() in clear_tg_load_avg()

## TL;DR

Li kunyu 发单补丁做 `clear_tg_load_avg()` 的风格清理：原实现用临时变量 `dl`/`dr` 取负后再 `atomic_long_add()` 扣减任务组的 `load_avg`/`runnable_avg`，作者提议改为直接调用 `atomic_long_sub()` 并删除临时变量。Peter Zijlstra 明确拒绝——「Yeah, no. This way the code has the same form as the function above.」即原写法与邻近函数 `update_tg_load_avg()` 保持同一形式，是刻意为之；本日无新版本。

## 背景与问题

`clear_tg_load_avg()`（`kernel/sched/fair.c`）在清空 cfs_rq 对 task group 共享负载的贡献时，现有实现是：

```c
	long dl, dr;
	...
	dl = 0 - cfs_rq->tg_load_avg_contrib;
	dr = 0 - cfs_rq->tg_runnable_avg_contrib;
	atomic_long_add(dl, &cfs_rq->tg->load_avg);
	atomic_long_add(dr, &cfs_rq->tg->runnable_avg);
	cfs_rq->tg_load_avg_contrib = 0;
	cfs_rq->tg_runnable_avg_contrib = 0;
```

作者认为用 `atomic_long_add()` 加负值来表达减法不够直观，可改为 `atomic_long_sub()` 让减法显式并减少临时变量——属纯代码风格/可读性改进，无行为变化。

## 技术方案

单补丁（`kernel/sched/fair.c`，+2/-5）：

```c
-	long dl, dr;
 	u64 now;
 	...
 	now = rq_clock(rq_of(cfs_rq));
-	dl = 0 - cfs_rq->tg_load_avg_contrib;
-	dr = 0 - cfs_rq->tg_runnable_avg_contrib;
-	atomic_long_add(dl, &cfs_rq->tg->load_avg);
-	atomic_long_add(dr, &cfs_rq->tg->runnable_avg);
+	atomic_long_sub(cfs_rq->tg_load_avg_contrib, &cfs_rq->tg->load_avg);
+	atomic_long_sub(cfs_rq->tg_runnable_avg_contrib, &cfs_rq->tg->runnable_avg);
 	cfs_rq->tg_load_avg_contrib = 0;
 	cfs_rq->tg_runnable_avg_contrib = 0;
```

语义与内存序等价（`atomic_long_sub` 与 `atomic_long_add` 对负值同义）；`base-commit: ca20d5a011d35fc25e328fe31ac47f7aae557c5a`。无备选方案。

## 版本演进与当前进展

*current_version: v1（2026-11-30，`<20261130083500.5131-1-likunyu@open-hieco.net>`，单补丁）*。

- 2026-11-30 16:34：v1 发出。
- 20:03：Peter Zijlstra 回复「Yeah, no. This way the code has the same form as the function above.」拒绝该形式改动；无 v2。

## Maintainer 意见与讨论焦点

- **Peter Zijlstra（sched 维护者）**：直接否定改动（「Yeah, no.」），理由是 `clear_tg_load_avg()` 采用 `atomic_long_add(dl/dr)` 与上方 `update_tg_load_avg()` 的函数形式保持一致，属于统一风格，不应仅为「显式减法」而打破一致性。
- 作者 Li kunyu 本日缓存中未见对拒绝的回应；无其他 reviewer；无 NAK 措辞但实质为 maintainer 拒绝。

## 合入评估

*likelihood=rejected*。维护者已明确否决该清理（要求保持与相邻函数相同的形式），且无功能/性能收益可论证，当前版本不可能合入。*blocking_issues*：① 维护者明确拒绝该形式改动；② 纯风格改动缺少收益动机。*next_action*：无（需放弃该改动）；若坚持，可在重写 `clear_tg_load_avg()`/`update_tg_load_avg()` 两者形式时统一提出，而非只改一处。

## 效果评估

暂无效果数据：纯代码风格改动，无性能、正确性或测试数据；改动为 +2/-5 行。

## 我可以参与的点

- 当前阶段暂无明显参与空间：维护者已拒绝，且改动无实际功能收益，不建议继续推动。
- **discussion**：若未来有函数级重构（同时统一 `clear_tg_load_avg()` 与 `update_tg_load_avg()` 的原子运算写法），可在该上下文中再提；单独提交同类微清理意义不大。

## 参考链接

- 补丁 v1: https://lore.kernel.org/all/20261130083500.5131-1-likunyu@open-hieco.net/
- Peter Zijlstra 拒绝: https://lore.kernel.org/all/20261130120350.GM2668804@noisy.programming.kicks-ass.net/
- tip-bot commit: 未获取到
- stable backport: 未获取到

---
id: sched-20261130-013
date: '2026-11-30'
subject: "sched/fair: Use atomic_long_sub() in clear_tg_load_avg()"
subsystem: sched
type: feature
status: stalled
severity: none
thread_root_msgid: "<20261130083500.5131-1-likunyu@open-hieco.net>"
lore_url: "https://lore.kernel.org/all/20261130083500.5131-1-likunyu@open-hieco.net/"
authors: [Li kunyu]
maintainers_involved: [Peter Zijlstra]
current_version: v1
patch_series:
  - version: v1
    msgid: "<20261130083500.5131-1-likunyu@open-hieco.net>"
    date: '2026-11-30'
    summary: "用 atomic_long_sub() 替换 dl/dr 取负后 atomic_long_add() 的写法并删临时变量"
    review_outcome: "Peter Zijlstra 拒绝：原写法与上方函数形式保持一致，是刻意风格"
upstream_commit: null
fixes_commit: null
merged_branch: null
merge_assessment:
  likelihood: rejected
  blocking_issues:
    - "维护者 Peter Zijlstra 明确拒绝该形式改动"
    - "纯风格改动缺少收益动机"
  next_action: "无（放弃该改动）；若重构需同时统一相邻函数形式再提"
contribution_opportunities:
  - kind: discussion
    description: "若未来函数级重构同时统一 clear_tg_load_avg 与 update_tg_load_avg 的原子写法，可在该上下文中再提"
generated_at: "2026-11-30T23:59:00+08:00"
source_email_count: 2
related_articles: []
tags: [cfs]
---
