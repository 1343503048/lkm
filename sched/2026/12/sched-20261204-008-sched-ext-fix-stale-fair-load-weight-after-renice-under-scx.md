# sched_ext: Fix stale fair load weight after renice under SCX

## TL;DR

Steven Rostedt 以 AI 辅助（`From: Steven Rostedt (LLM)`）发出 1 行修复：`set_load_weight()` 在调度类有 `->reweight_task` 时把 `p->se.load` 的写入交给该回调，而 `reweight_task_scx()` 只更新 `p->scx.weight`，导致任务在 SCHED_EXT 下被 renice 后带着旧的 fair load weight，回到 fair（或 fork）时权重不刷新——实测 nice 0/nice 10 两任务的运行时间比从 9.33 退化为 1.00。补丁在 `reweight_task_scx()` 最前面写 `p->se.load = *lw;`。**Tejun Heo 当日晚间先将其合入 `sched_ext/for-7.4-fixes`（加 `# v6.12+`），随后因 Andrea Righi 指出该方向此前已与 Peter Zijlstra、Zicheng Qu 讨论并定为「在 `switching_to_fair()` 里重建权重 + 重算 `load_avg`」而撤回（「Oh, I missed that. Lemme back out the patch.」）**。作者本人也在附言的 [RANT] 中表达了对「AI 生成代码署名」的看法。

## 背景与问题

`set_load_weight()` 只在调度类**没有** `->reweight_task` 钩子时才自己写 `p->se.load`：

```c
	if (update_load && p->sched_class->reweight_task)
		p->sched_class->reweight_task(task_rq(p), p, &lw);
	else
		p->se.load = lw;
```

`reweight_task_fair()` 会在重算时更新 `se.load`，但 `reweight_task_scx()` 只更新 `p->scx.weight`。因此一个任务在 ext class 期间 nice 值变化后，会保留进入 ext class 之前的 fair load weight，且回到 fair 时没有任何路径刷新它：`switched_from_scx()` 不刷新、`scx_disable_task()` 不刷新，fair 在任务切回时也不重算权重；fork 还会复制这份陈旧的 `se.load`。

两条触发路径：

1. 任务在 BPF 调度器运行时被 renice，随后卸载调度器（或把任务移出 SCHED_EXT）；
2. 在同一个 `sched_setattr()` 里把任务从 SCHED_EXT 改为 SCHED_NORMAL **并**修改 nice：此时 `set_load_weight()` 在任务仍属于 ext class 但已 disabled 时运行，`reweight_task_scx()` 在其早退分支之前就返回了。

陈旧的权重会存活过多次唤醒，直到该任务在 fair 下再次被 `set_load_weight()`（例如又一次 renice）才被纠正。引入缺陷的提交：`Fixes: f0e1a0643a59 ("sched_ext: Implement BPF extensible scheduler class")`（并带 `Cc: stable@vger.kernel.org`）。

而 Andrea Righi 指出，这个问题的方向此前已与 Zicheng Qu、Peter Zijlstra 讨论过（[1] `20260527112624.GT3126523@noisy.programming.kicks-ass.net`），结论是**在 `switching_to_fair()` 里重建 load weight**，让 fair 在 enqueue 前准备好自己的状态，而不是让 sched_ext 去维护 fair 的非活跃状态；同时还有 PELT 状态问题——`se->avg.load_avg` 依赖 load weight，只更新 `se.load` 会让两者不一致。Zicheng 的 v4 系列（[2] `20260624091648.271891-1-quzicheng@huawei.com`）两部分都做了（在 `switching_to_fair()` 重建权重，并在把实体挂回 fair 前重算 `load_avg`），但该系列未落地。

## 技术方案

补丁为 `kernel/sched/ext/ext.c` 中 `reweight_task_scx()` 提前 9 行的单点修改：

```c
 	lockdep_assert_rq_held(task_rq(p));
 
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

设计要点：放在函数最前面（在所有早退分支之前），以覆盖 `sched_setattr()` 那条路径（若放到 `p->scx.weight` 更新旁边，就只能修第一条路径）；任务在 ext class 时不挂在任何 `cfs_rq` 上，因此这只是与 `set_load_weight()` 对 rt/dl/idle 任务所做的相同的普通 store。

被讨论的替代方案（Andrea Righi 在回复中重申、未出新补丁）：在 `switching_to_fair()` 中重建权重并在挂回前重算 `load_avg`（Zicheng Qu 的 v4 系列方向），而不是让 `reweight_task_scx()` 替 fair 维护 `se.load`。

## 版本演进与当前进展

*current_version: v1（2026-12-04，`<20261204093507.424049cf@gandalf.local.home>`，单补丁）*。

- 2026-12-04 22:35 Steven Rostedt 发出 v1（`From: Steven Rostedt (LLM)`，`Assisted-by: Claude:claude-opus-5-5`，`Cc: stable@vger.kernel.org`，`Fixes: f0e1a0643a59`），附 QEMU 复现与数据，以及一段关于 AI 生成代码署名的 [RANT]。
- 2026-12-04 23:19 Tejun Heo：**Applied to sched_ext/for-7.4-fixes**，仅把 stable 标签改成 `# v6.12+`。
- 2026-12-04 23:40 Andrea Righi 回复：指出该问题早有既有结论（[1]），方向应是在 `switching_to_fair()` 里重建权重并处理 PELT `load_avg`，并引用 Zicheng Qu 的 v4 系列（[2]）追问为何未落地，请求在改动 `reweight_task_scx()` 之前重新评估该方案。
- 2026-12-04 23:44 Tejun Heo：**「Oh, I missed that. Lemme back out the patch.」**（撤回已合入的补丁）。
- 2026-12-04 23:59 Steven Rostedt 回复 Andrea：接受结论（调侃「I'll go back and tell my junior AI agent that its patch is not going to be accepted, and let it cry over its wasted tokens ;-)」）。

## Maintainer 意见与讨论焦点

- **Tejun Heo（sched_ext 主维护者）**：先合入（加 `# v6.12+`），在看到 Andrea 的引用后立即撤回（「Oh, I missed that. Lemme back out the patch.」），说明合入决定被既有设计结论推翻——sched_ext 不应替 fair 维护其非活跃状态（`se.load`）。
- **Andrea Righi（sched_ext 维护者）**：反对在 `reweight_task_scx()` 里补 `se.load`。核心理由两条：① 该方法此前已由 Zicheng Qu、Peter Zijlstra 与他讨论并定为在 `switching_to_fair()` 中重建 load weight（[1]），使 fair 在 enqueue 前准备好自身状态；② 还有 PELT 一致性问题——`se->avg.load_avg` 依赖 load weight，只改 `se.load` 会让二者不一致。他并向 Peter、Zicheng 发问：「do you remember why that series did not land upstream? Was there any open issue to address, or did the series simply fall through the cracks?」请求先重访该方案。
- **Steven Rostedt（作者）**：接受结论；并在 [RANT] 中明确自己不愿为 AI 生成的代码署名（把 `From:` 写成 `Steven Rostedt (LLM)`、保留 `Assisted-by` 标签），认为补丁本身工作机制正确，但「vibe coded」的工程判断需要经验把关；强调自己会继续署名来区分来源。
- **Peter Zijlstra、Zicheng Qu**：本日缓存未见其对 Andrea 追问的回复。
- 未决点：Zicheng v4 系列为何未落地、是否需要重启该系列（而非采用本补丁）。

## 合入评估

*likelihood=low*。补丁虽一度被 Tejun 合入，但随即被要求撤回，且维护者明确指出正确落点在 `switching_to_fair()` + PELT 重算（既有设计结论）。*blocking_issues*：① 维护者不同意在 `reweight_task_scx()` 里维护 fair 的 `se.load`；② 只更新 `se.load` 会留下 `se->avg.load_avg` 与权重不一致的 PELT 问题，本补丁未处理；③ 既有「在 `switching_to_fair()` 重建权重并重算 `load_avg`」的 Zicheng v4 系列未落地，原因未明（Peter/Zicheng 未回复）。*next_action*：由 Andrea/Peter/Zicheng 确认 Zicheng v4 系列是否有未解问题，若有则作为本 bug 的正式修复重新提交；本补丁按 Tejun 的决定保持撤回。

## 效果评估

作者在 commit message 附的复现数据（QEMU、v7.4-rc5、`scx_simple` switch-all 与 `scx_qmap -p`；两个 CPU-bound 任务固定在同一 CPU、nice 0 与 nice 10，在 nice-10 任务于 SCX 下被 renice 并卸载调度器后测量 3 秒）：

| 场景 | nice 0 | nice 10 | 比值 | nice-10 权重 |
|---|---|---|---|---|
| 无 sched_ext（对照） | 2711ms | 290ms | 9.33 | 112640 |
| 在 sched_ext 下 renice | 1500ms | 1501ms | 1.00 | 1048576（等于 nice 0） |
| 加本补丁 | 2708ms | 292ms | 9.29 | 112640 |

`sched_setattr()` 路径：SCHED_EXT 任务切到 SCHED_NORMAL 且 nice 为 5 时，权重保持 1048576（nice 0）而不是 343040。修复后这两条路径的权重都恢复正确；未给出性能整体回退数据。作者的复现脚本与修复均由 AI 代理生成，作者本人复述了数据但未独立给出更多测量。

## 我可以参与的点

- **discussion**：回复 Andrea 在邮件中向 Peter/Zicheng 提的问题——梳理 Zicheng v4 系列（`20260624091648.271891-1-quzicheng@huawei.com`）未落地的原因（可以先读该系列线程与 `switching_to_fair()` 现状，列出未解决的问题），推动其重启。
- **review**：评估「在 `switching_to_fair()` 重建权重 + 重算 `load_avg`」与本文补丁在 `sched_setattr()` 同调改 nice 场景下的覆盖差异，确认前者是否同时覆盖 `fork` 复制陈旧 `se.load` 的情况。
- **testing**：在 v7.4-rc5 + `scx_simple`/`scx_qmap` 上复现表中数据，并补测 SCHED_EXT→SCHED_NORMAL 同调改 nice 的权重（期望 343040）；在 Andrea/Peter 决定方向后验证 PELT `load_avg` 一致性。

## 参考链接

- v1 补丁（含 [RANT] 与数据）: https://lore.kernel.org/all/20261204093507.424049cf@gandalf.local.home/
- Tejun Heo 合入: https://lore.kernel.org/all/549599e5e57cf1dd1ba47338c52261f2@kernel.org/
- Andrea Righi 回复（指向既有方案与 Zicheng v4）: https://lore.kernel.org/all/axLe54vTUeRzDJdk@gpd4/
- Tejun Heo 撤回: https://lore.kernel.org/all/axLf17tZOpX-0c48@slm.duckdns.org/
- Steven Rostedt 后续回复: https://lore.kernel.org/all/20261204105914.51a4c499@gandalf.local.home/
- Andrea 引用的既有讨论: https://lore.kernel.org/all/20260527112624.GT3126523@noisy.programming.kicks-ass.net/
- Andrea 引用的 Zicheng v4 系列: https://lore.kernel.org/all/20260624091648.271891-1-quzicheng@huawei.com/
- tip-bot commit: 未获取到
- stable backport: 未获取到（合入时曾加 `Cc: stable@vger.kernel.org # v6.12+`，随后补丁被撤回）

---
id: sched-20261204-008
date: '2026-12-04'
subject: "sched_ext: Fix stale fair load weight after renice under SCX"
subsystem: sched
type: fix
status: stalled
severity: medium
thread_root_msgid: "<20261204093507.424049cf@gandalf.local.home>"
lore_url: "https://lore.kernel.org/all/20261204093507.424049cf@gandalf.local.home/"
authors: [Steven Rostedt]
maintainers_involved: [Tejun Heo, Andrea Righi]
current_version: v1
patch_series:
  - version: v1
    msgid: "<20261204093507.424049cf@gandalf.local.home>"
    date: '2026-12-04'
    summary: "在 reweight_task_scx() 最前面写 p->se.load = *lw，覆盖 renice 与 sched_setattr() 同调改 nice 两条路径"
    review_outcome: "Tejun 先合入 for-7.4-fixes，Andrea 指出应改为 switching_to_fair() 重建权重并处理 PELT，Tejun 随即撤回"
upstream_commit: null
fixes_commit: "f0e1a0643a59"
merged_branch: null
merge_assessment:
  likelihood: low
  blocking_issues:
    - "维护者不同意在 reweight_task_scx() 里维护 fair 的 se.load（既有结论是在 switching_to_fair() 重建权重）"
    - "只更新 se.load 会令 se->avg.load_avg 与权重不一致（PELT 问题未处理）"
    - "Zicheng Qu v4 系列未落地原因未明（Peter/Zicheng 当日未回复）"
  next_action: "由 Andrea/Peter/Zicheng 确认 Zicheng v4 系列是否有未解问题并重启该方案；本补丁保持撤回"
contribution_opportunities:
  - kind: discussion
    description: "梳理 Zicheng v4 系列未落地的原因并回复 Andrea 的追问，推动重启该方向"
  - kind: review
    description: "评估 switching_to_fair() 重建权重 + 重算 load_avg 方案对 sched_setattr() 与 fork 场景的覆盖"
  - kind: testing
    description: "复现表中 nice 0/nice 10 数据与 SCHED_EXT→SCHED_NORMAL 权重用例，验证 PELT 一致性"
generated_at: "2026-12-04T23:59:00+08:00"
source_email_count: 5
related_articles: []
tags: [sched_ext, cfs]
---
