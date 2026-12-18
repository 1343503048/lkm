# sched_ext: Fix stale fair load weight after renice under SCX

## TL;DR
Steven Rostedt 的 `[RANT][PATCH] sched_ext: Fix stale fair load weight after renice under SCX` 修复 `reweight_task_scx()` 只更新 `p->scx.weight` 而不更新 `p->se.load` 的缺陷：任务在 sched_ext 下被 renice（或同一 `sched_setattr()` 中从 SCHED_EXT 切到 SCHED_NORMAL 并改 nice）后，`se.load` 保留旧权重，回到 fair 类仍按旧权重运行且 fork 会继承。补丁在 `reweight_task_scx()` 开头提前写入 `p->se.load = *lw;`，避过其后的 early return，覆盖两种触发路径。作者给出 QEMU 复现数据：nice 10 任务在 SCX 下被 renice 后权重与 nice 0 相同（ratio 1.00，而非预期的 9.33），打补丁后恢复 9.29。补丁标注 `Fixes: f0e1a0643a59`、`Cc: stable`。今天（12-06）缓存中只有 Laurent Pinchart 的一条回复，内容是针对作者「AI 生成补丁」的 `<RANT>` 所作的 AI/开源讨论，**没有任何针对补丁本身的技术 review**，因此合入前景暂无法判断。

## 背景与问题
`set_load_weight()` 在任务策略类提供 `->reweight_task` 时把新权重交给该钩子，只有类没有该钩子时才自己写 `p->se.load`：

```
	if (update_load && p->sched_class->reweight_task)
		p->sched_class->reweight_task(task_rq(p), p, &lw);
	else
		p->se.load = lw;
```

`reweight_task_fair()` 会在重算权重时更新 `se.load`，但 `reweight_task_scx()` 只更新 `p->scx.weight`。因此，任务在 ext 类下 nice 值变化时，`p->se.load` 仍保留变化前的 fair load weight；任务回到 fair 类时没有任何路径刷新它——`switched_from_scx()` 与 `scx_disable_task()` 都不刷新，fair 在任务切回时也不会重算权重；fork 出来的子任务同样复制这份过期权重。过期权重会跨唤醒保留，直到之后某个 `set_load_weight()`（例如在 fair 类下再次 renice）才被纠正。

两条触发路径：

- 在 BPF 调度器运行某任务期间对其进行 renice，然后卸载调度器（或把任务移出 SCHED_EXT）；
- 在同一次 `sched_setattr()` 中把任务从 SCHED_EXT 切到 SCHED_NORMAL 并改 nice：`set_load_weight()` 在任务仍属 ext 类但已 disabled 时被调用，而 `reweight_task_scx()` 在其 early return 之前就返回。

补丁 `Fixes: f0e1a0643a59 ("sched_ext: Implement BPF extensible scheduler class")`，并带 `Cc: stable@vger.kernel.org`。

## 技术方案
单补丁（`kernel/sched/ext/ext.c` +9 行），在 `reweight_task_scx()` 的 `lockdep_assert_rq_held(task_rq(p));` 之后、`if (task_dead_and_done(p)) return;` 等 early return 之前加入：

```
+	/*
+	 * set_load_weight() leaves se.load to the class when it has
+	 * ->reweight_task. Keep it current: it is the weight the task takes
+	 * back to the fair class. This must come before the early returns
+	 * below, as a task switching from SCX to fair through
+	 * sched_setscheduler() is reweighted here after scx_disable_task().
+	 */
+	p->se.load = *lw;
+
 	if (task_dead_and_done(p))
 		return;
```

设计要点与取舍：

- 放在 `reweight_task_scx()` 最顶部而非与 `p->scx.weight` 更新放在一起：这样 `sched_setattr()` 路径（任务已 disabled、`reweight_task_scx()` 提前返回）也被覆盖。
- 任务身处 ext 类时不在任何 `cfs_rq` 上，因此直接写 `p->se.load` 与 `set_load_weight()` 对 rt、dl、idle policy 任务所做的事情相同，不需要 rq lock 之外的特殊保护。
- 作者自述初版修改了 core scheduler 代码、较为侵入（invasive），随后改为只改 sched_ext 侧的一行补丁。
- 赋值的是 `*lw`（`struct load_weight` 整体拷贝），而不是只改权重数值。

## 版本演进与当前进展
*current_version: v1（2026-12-04，`<20261204093507.424049cf@gandalf.local.home>`，单补丁）*。

- 2026-12-04：Steven Rostedt 以 `From: Steven Rostedt (LLM)` 身份发出补丁，说明 bug、QEMU 复现、补丁与 changelog 由其使用的编码 agent 生成，作者本人做监督并坚持保留 `Assisted-by` 标签；邮件后半部分是大段 `<RANT>`，讨论 AI agent 参与内核开发的署名与工程经验问题。
- 2026-12-06（今天）：Laurent Pinchart 回复（`<20261206072525.GA1047183@killaraus.ideasonboard.com>`），内容是对 AI 议题的附和与对作者动机的好奇，未对补丁逻辑、位置或测试做任何技术评审。缓存内无 v2 或其他回复。

## Maintainer 意见与讨论焦点
- 本日缓存内**未获取到任何技术性维护者意见**：没有 sched_ext 维护者（Tejun Heo、Andrea Righi）对 `p->se.load = *lw` 方案、放置位置或 `Fixes`/`stable` 标签的评审。
- Laurent Pinchart（非 sched 维护者）的回复仅围绕 AI 编码代理与开源协作的伦理讨论（「Amen. This is a well documented issue...」），并询问作者为何把自己置于如此负面体验中；不构成对补丁的技术意见。
- 邮件本身暴露的非技术争议焦点：作者刻意在 `From:` 加 `(LLM)`、保留 `Assisted-by: Claude:claude-opus-5-5` 标签，并对 Maintainers Summit 移除 `Assisted-by` 要求的决定表达反对；这种署名方式与 AI 生成补丁的政策讨论可能影响维护者是否/如何接受该补丁，但缓存中未见维护者就此回应。
- 潜在技术审查点（邮件中未有人提出）：在 `reweight_task_scx()` 中写 `p->se.load` 是否需要考虑与 fair 侧并发读取、fork 复制时的可见性，以及是否应与 `p->scx.weight` 更新放在同一位置（补丁选择放在 early return 之前以覆盖 `sched_setattr()` 路径）。

## 合入评估
*likelihood=unknown*。补丁本身清晰、一行修复且带可复现数据与 `Fixes`/`Cc: stable`，但缓存内**没有任何 sched_ext 维护者的技术评审**，仅有一条离题回复；同时作者对 AI 署名/`Assisted-by` 的公开立场使该补丁带有非技术争议。因此无法从现有证据判断合入可能性。*blocking_issues*：① 缺少维护者技术 review（方案正确性、`p->se.load` 写位置、并发与 fork 语义）；② AI 署名与 `Assisted-by` 政策争议可能影响接受度；③ 缓存中无 `git`/维护者明确收下或拒绝的表态。*next_action*：等待 sched_ext 维护者对补丁本身给出技术意见；若维护者认可方向，需确认是否补充并发/边界测试并说明作者署名方式；作者需按 review 意见重发或调整 changelog。

## 效果评估
作者给出 QEMU on v7.4-rc5 的复现（scx_simple switch-all 对应第一种路径，`scx_qmap -p` 对应第二种路径）：两个 CPU-bound 任务 pin 在同一 CPU，nice 0 与 nice 10，在 nice-10 任务于 SCX 下被 renice 并卸载调度器后测量 3s：

| 场景 | nice 0 | nice 10 | ratio | nice-10 weight |
|---|---|---|---|---|
| 无 sched_ext（control） | 2711ms | 290ms | 9.33 | 112640 |
| renice under sched_ext（bug） | 1500ms | 1501ms | 1.00 | 1048576（nice 0） |
| ... with this patch | 2708ms | 292ms | 9.29 | 112640 |

`sched_setattr()` 路径：一个 SCHED_EXT 任务切换到 SCHED_NORMAL 并设 nice 5 时，保留 weight 1048576（nice 0）而不是 343040。数据来自作者（由 agent 编写的 reproducer），邮件中未提供其他硬件/负载的第三方复现。

## 我可以参与的点
- **testing**：在本地 v7.4-rc5 或更高内核上独立复跑两条触发路径（renice+卸载/移出 SCX；`sched_setattr()` 同时改 policy 与 nice），并扩展到 SCHED_EXT↔SCHED_FIFO/DEADLINE 切换、fork 子任务继承、以及反复 renice 后唤醒的权重一致性，把结果回帖。
- **review**：核对 `reweight_task_scx()` 顶部写 `p->se.load` 的位置是否覆盖所有 early return 与 `scx_disable_task()` 调用顺序，检查 `se.load` 在 ext 类期间被 fair 侧读取的路径（fork、switch 记账）是否有并发问题，以及 `lockdep_assert_rq_held()` 与锁规则的兼容性。
- **discussion**：在邮件列表把讨论拉回技术问题，补一句对 `p->se.load` 写法的确认，避免整个 thread 只剩 AI 议题；同时可对作者提出的 AI 署名/`Assisted-by` 议题表达工程层面的看法（非技术卡点）。

## 参考链接
- 补丁原件（今天 Laurent 回复中完整引用）: https://lore.kernel.org/all/20261204093507.424049cf@gandalf.local.home/
- Laurent Pinchart 回复（今天，非技术讨论）: https://lore.kernel.org/all/20261206072525.GA1047183@killaraus.ideasonboard.com/
- 补丁中引用的引入 commit `f0e1a0643a59`: 未获取到（邮件仅给出 hash 与 subject，未给出链接）
- tip-bot commit: 未获取到
- stable backport: 未获取到

---
id: sched-20261206-003
date: '2026-12-06'
subject: "sched_ext: Fix stale fair load weight after renice under SCX"
subsystem: sched
type: bug
status: under_review
severity: medium
thread_root_msgid: "<20261204093507.424049cf@gandalf.local.home>"
lore_url: "https://lore.kernel.org/all/20261204093507.424049cf@gandalf.local.home/"
authors: ["Steven Rostedt (LLM)"]
maintainers_involved: []
current_version: v1
patch_series:
  - version: v1
    msgid: "<20261204093507.424049cf@gandalf.local.home>"
    date: '2026-12-04'
    summary: "在 reweight_task_scx() 顶部（early return 之前）写入 p->se.load = *lw，修复 renice 或 sched_setattr 切换后返回 fair 时 se.load 保持旧权重；附 QEMU 复现数据，Cc stable"
    review_outcome: "12-06 仅 Laurent Pinchart 非技术回复（讨论 AI 生成补丁），无维护者技术 review"
upstream_commit: null
fixes_commit: "f0e1a0643a59"
merged_branch: null
merge_assessment:
  likelihood: unknown
  blocking_issues:
    - "缺少 sched_ext 维护者对补丁本身的技术 review（se.load 写位置、并发与 fork 语义）"
    - "AI 生成署名与 Assisted-by 政策争议可能影响接受度"
    - "缓存中无维护者收下或拒绝的表态"
  next_action: "等待 sched_ext 维护者技术评审；作者按意见调整并补充边界测试"
contribution_opportunities:
  - kind: testing
    description: "独立复跑两条触发路径，并扩展 SCHED_EXT 与其他策略切换、fork 继承、反复 renice 后的权重一致性测试"
  - kind: review
    description: "核对 reweight_task_scx() 顶部写 p->se.load 的 early-return 覆盖、与 scx_disable_task 顺序及并发/fork 可见性"
  - kind: discussion
    description: "在 thread 中把讨论拉回技术细节并回应 AI 署名/Assisted-by 议题"
generated_at: "2026-12-06T23:45:00+08:00"
source_email_count: 1
related_articles: []
tags: [sched_ext, cfs]
---
