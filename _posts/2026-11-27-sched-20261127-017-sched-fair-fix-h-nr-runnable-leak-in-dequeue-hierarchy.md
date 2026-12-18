---
id: sched-20261127-017
date: '2026-11-27'
subject: 'sched/fair: Fix h_nr_runnable leak in dequeue_hierarchy()'
subsystem: sched
type: fix
status: merged_tip
severity: critical
thread_root_msgid: <20261123001213.7609-1-prabhakar.mahadev-lad.rj@bp.renesas.com>
lore_url: https://lore.kernel.org/all/179571693246.92412.12803204239970804763.tip-bot2@tip-bot2/
authors:
- Lad Prabhakar
maintainers_involved:
- Peter Zijlstra
current_version: v1
patch_series:
- version: v1
  msgid: <20261123001213.7609-1-prabhakar.mahadev-lad.rj@bp.renesas.com>
  date: '2026-11-23'
  summary: dequeue_hierarchy() 的 h_nr_runnable initialiser 改回 1，修复 486c3d06b902 引入的计数泄漏
  review_outcome: 已合入 tip/sched/urgent，commit 029fd68a2633；附 R-b/T-b 与 Reported-by
upstream_commit: 029fd68a263364583b6f9b34d22761acf0a3940c
fixes_commit: 486c3d06b902
merged_branch: tip/sched/urgent
merge_assessment:
  likelihood: merged
  blocking_issues: []
  next_action: 关注推送 v7.4 与 stable 回合
contribution_opportunities:
- kind: testing
  description: 在 029fd68a2633 基线上跑多轮 stress-ng soak、hrtick 与 EAS 负载验证无泄漏/崩溃
- kind: review
  description: 核对合入版本与 v1 diff 一致并确认是否需 stable backport
- kind: testing
  description: 构造 tg->runnable_avg 接近 INT_MAX 的边界测试
generated_at: '2026-11-27T09:00:00+08:00'
source_email_count: 1
related_articles:
- sched-20261123-010
- sched-20261125-027
tags:
- cfs
- crash
title: 'sched/fair: Fix h_nr_runnable leak in dequeue_hierarchy()'
layout: article
---

## TL;DR

本文为增量更新，完整脉络见下。

- <a class="article-ref" href="/lkm/2026/11/23/sched-20261123-010-sched-fair-fix-h-nr-runnable-leak-in-dequeue-hierarchy.html">sched-20261123-010</a>：K Prateek Nayak 的 delayed-dequeue 记账修复合入 tip/sched/urgent（commit `486c3d06b902`）后出现回归——**Lad Prabhakar 报告合入版引入回归**：merge 时 `dequeue_hierarchy()` 里 `h_nr_runnable = 1;` 被漏掉（原补丁有、合入版丢了），在 Renesas SoC 上测试出现性能下降。当日补丁正式发出：`dequeue_hierarchy()` 的 initialiser 从 `int h_nr_runnable = 0;` 改为 `= 1`，使只有 delayed 任务（已由 `set_delayed()` 记账）跳过 decrement。获 K Prateek Nayak `Reviewed-by`，以及 Chen Yu、Christian Loehle、Alexey Charkov 的 `Tested-by`：Christian 报告 Pixel6 在 7.4-rc3→rc4 出现 **~3x 功耗回退**（EAS 开/关均中招），此补丁修复；Alexey 报告 RK3576 小核簇即使完全 idle 也被钉在最高频，补丁后恢复。kernel test robot 同日对 `486c3d06b9` 报出 stress-ng.switch.ops_per_sec 33.3% 回归，根因相同。
- <a class="article-ref" href="/lkm/2026/11/25/sched-20261125-027-sched-fair-fix-h-nr-runnable-leak-in-dequeue-hierarchy.html">sched-20261125-027</a>：Prabhakar Mahadev Lad 的补丁修 `dequeue_hierarchy()` 中 `h_nr_runnable` 计数泄漏。Vlad Poenaru 当日报告该泄漏在 Meta 的 v7.4-rc4 基线内核上可导致机器崩溃：176-CPU x86_64 机器跑 1 小时 stress-ng soak，16 台里 15 台触发 `Oops: divide error`（`RIP: update_load_avg+0x267/0x800`，调用链 `task_tick_fair → hrtick → __hrtimer_run_queues → hrtimer_interrupt`），v7.4-rc3 基线则 0 台崩溃；泄漏使 `tg->runnable_avg >> 10` 超过 `INT_MAX`、`tg_tasks()` 返回负值，最终令 `update_tg_cfs_load()` 的 u32 除数变成 0。Vlad 手动把同一处单行改动套到崩溃的 v7.4-rc4 内核上，一次 200 轮 soak 无崩溃，并认为应在 v7.4 发布前走 sched/urgent。作者回复感谢测试并向 Ingo 询问应 rebase 到哪个分支。
- <a class="article-ref" href="/lkm/2026/11/27/sched-20261127-017-sched-fair-fix-h-nr-runnable-leak-in-dequeue-hierarchy.html">sched-20261127-017</a>（今天）：**合入 tip/sched/urgent**——tip-bot2 通知 `sched/fair: Fix h_nr_runnable leak in dequeue_hierarchy()` 已合入 tip 的 `sched/urgent` 分支，Commit-ID `029fd68a263364583b6f9b34d22761acf0a3940c`，Author Lad Prabhakar，Committer Peter Zijlstra（2026-11-26 19:12:10 +01:00）；提交信息含 `Fixes: 486c3d06b902`、`Closes`（指向 https://lore.kernel.org/oe-lkp/202611230853.e2e6401-lkp@intel.com ）、`Reported-by: kernel test robot`，Reviewed-by K Prateek Nayak 与 Tested-by Chen Yu / Christian Loehle / Alexey Charkov / Vlad Poenaru。该 commit 也成为随后一日多个补丁的 base-commit。

## 背景与问题

（承接 <a class="article-ref" href="/lkm/2026/11/23/sched-20261123-010-sched-fair-fix-h-nr-runnable-leak-in-dequeue-hierarchy.html">sched-20261123-010</a> / <a class="article-ref" href="/lkm/2026/11/25/sched-20261125-027-sched-fair-fix-h-nr-runnable-leak-in-dequeue-hierarchy.html">sched-20261125-027</a>）commit `486c3d06b902 ("sched/fair: Avoid transient double accounting for delayed tasks")` 把 `dequeue_hierarchy()` 的 `h_nr_runnable` 逻辑从「除非 delayed 否则设为 1」改成「若 delayed 则设 0」，但把 initialiser 留在 0：

```c
	int h_nr_runnable = 0;
	...
	if (se->sched_delayed)
		h_nr_runnable = 0;
```

于是 `h_nr_runnable` 恒为 0，dequeue 一个非 delayed 任务时不再递减 `cfs_rq->h_nr_runnable`。计数只增不减，进而充大 `se->runnable_weight`，扭曲 PELT `runnable_avg` 与负载均衡；在部分负载下还会使 `tg->runnable_avg >> 10` 越过 `INT_MAX`、`tg_tasks()` 返回负值，`calc_concur_shares()` 把负值传给 `clamp_t()` 变成 group entity 的 weight，最终 `update_tg_cfs_load()` 的 u32 除数（`scale_load_down(gcfs_rq->load.weight)` 截断为 0）导致除零 `Oops`。

## 技术方案

补丁仅恢复合入时丢失的一行（`kernel/sched/fair.c`，1 行）：

```diff
@@ -8294,7 +8294,7 @@ static void dequeue_hierarchy(struct task_struct *p, int flags)
 	struct sched_entity *se = &p->se;
 	bool task_throttled = flags & DEQUEUE_THROTTLE;
 	int h_nr_idle = task_has_idle_policy(p);
-	int h_nr_runnable = 0;
+	int h_nr_runnable = 1;
 	struct cfs_rq *cfs_rq;
 	bool dequeue = true;
```

设计语义：保留 `486c3d06b902` 对 delayed 任务的记账语义，但 `h_nr_runnable` 初始化为 1，只有 `se->sched_delayed` 的任务才置 0 以跳过递减。`Fixes: 486c3d06b902 ("sched/fair: Avoid transient double accounting for delayed tasks")`。合入 tip 时还附有 `Reported-by: kernel test robot`、`Closes`（lkp 报告）、Reviewed-by 与 4 个 Tested-by。

## 版本演进与当前进展

*current_version: v1（2026-11-23，`<20261123001213.7609-1-prabhakar.mahadev-lad.rj@bp.renesas.com>`，单补丁）*。

- **2026-11-20**：回归被 Lad Prabhakar 报告（<a class="article-ref" href="/lkm/2026/11/20/sched-20261120-021-sched-fair-avoid-transient-double-accounting-for-delayed-tas.html">sched-20261120-021</a>）。
- **2026-11-23**：补丁发出，获 K Prateek Nayak Reviewed-by 与 Chen Yu/Christian Loehle/Alexey Charkov Tested-by（<a class="article-ref" href="/lkm/2026/11/23/sched-20261123-010-sched-fair-fix-h-nr-runnable-leak-in-dequeue-hierarchy.html">sched-20261123-010</a>）。
- **2026-11-25**：Vlad Poenaru 报告 v7.4-rc4 上 15/16 台除零崩溃与手工验证（<a class="article-ref" href="/lkm/2026/11/25/sched-20261125-027-sched-fair-fix-h-nr-runnable-leak-in-dequeue-hierarchy.html">sched-20261125-027</a>）；作者向 Ingo 询问 rebase 分支。
- **2026-11-27（今天）**：tip-bot2 通知已合入 tip `sched/urgent`，commit `029fd68a263364583b6f9b34d22761acf0a3940c`；合入版本带有 Reported-by/Closes 与全部 R-b/T-b。

## Maintainer 意见与讨论焦点

- **K Prateek Nayak（原补丁作者，reviewer）**：此前为未能在 tip 上提前发现致歉并给 `Reviewed-by`（合入 commit 保留）。
- **Chen Yu / Christian Loehle / Alexey Charkov / Vlad Poenaru（测试者）**：Tested-by 均进入合入 commit；Christian 报告 Pixel6 ~3x 功耗回退被修，Alexey 报告 RK3576 小核簇被钉最高频被修，Vlad 报告 176-CPU 机器除零崩溃被修。
- **Peter Zijlstra（committer）/ Ingo Molnar**：由 Peter Zijlstra 作为 committer 将补丁合入 tip/sched/urgent（2026-11-26 19:12:10 +01:00）；无 NAK、无未决分歧。

## 合入评估

*likelihood=merged*。补丁已合入 tip `sched/urgent`（commit `029fd68a263364583b6f9b34d22761acf0a3940c`，`merged_branch=tip/sched/urgent`），带 Fixes 与完整 R-b/T-b。*blocking_issues*：无。*next_action*：关注 Ingo 是否将该 urgent 修复推送至 v7.4 及后续 stable 回合（本次合入 commit 本身已含 Cc/Closes 语境，但缓存中未见 stable-commit bot 通知）。

## 效果评估

- **Pixel6（Christian Loehle）**：7.4-rc3 → 7.4-rc4 约 **3x 功耗回退**（EAS 开与关均中招），由 `486c3d06b902` 引起；本补丁修复。
- **RK3576（Alexey Charkov）**：小核簇在完全 idle 时仍被钉在最高频；本补丁后恢复正常。
- **kernel test robot（Sapphire Rapids 224 threads 2 sockets，x86_64-rhel-9.4，gcc-14，stress-ng switch pipe，60s）**：`486c3d06b9` 相对 `75545668ae` 导致 `ops_per_sec` **-33.3%**（54451715→36327730）、`nanosecs_per_context_switch_pipe_method` +49.9%（4113→6165）、involuntary_context_switches +63.2%。合入 commit 的 `Closes` 指向该报告。
- **Vlad Poenaru（Meta，176-CPU x86_64，1 小时 stress-ng soak）**：v7.4-rc4 16 台中 15 台 `Oops: divide error`（`update_load_avg+0x267/0x800`）；v7.4-rc3 0 台；手工套用单行修复后 200 轮 soak 无崩溃。

## 我可以参与的点

- **testing**：在合入 commit `029fd68a2633` 基础上跑多轮 stress-ng soak、hrtick 与 EAS/CAS 负载，确认 `h_nr_runnable`/`tg->runnable_avg` 不再泄漏、无除零崩溃与功耗回退。
- **review**：核对 tip/sched/urgent 合入版本与 v1 补丁及原 `486c3d06b902` 上下文一致（合入 diff 只改 initialiser 一行），并确认是否需要 stable backport。
- **testing**：构造 `tg->runnable_avg` 接近 `INT_MAX` 的边界测试，验证 `tg_tasks()`/`calc_concur_shares()` 不会返回负值。

## 参考链接

- 补丁（原作者）: https://lore.kernel.org/all/20261123001213.7609-1-prabhakar.mahadev-lad.rj@bp.renesas.com/
- tip-bot2 合入通知（sched/urgent）: https://lore.kernel.org/all/179571693246.92412.12803204239970804763.tip-bot2@tip-bot2/
- kernel test robot 33.3% 回归报告: https://lore.kernel.org/all/202611230853.e2e6401-lkp@intel.com/
