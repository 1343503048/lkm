---
id: sched-20261128-003
date: '2026-11-28'
subject: 'sched/fair: Fix h_nr_runnable leak in dequeue_hierarchy()'
subsystem: sched
type: fix
status: merged_tip
severity: critical
thread_root_msgid: <20261123001213.7609-1-prabhakar.mahadev-lad.rj@bp.renesas.com>
lore_url: https://lore.kernel.org/all/20261123001213.7609-1-prabhakar.mahadev-lad.rj@bp.renesas.com/
authors:
- Lad Prabhakar
maintainers_involved: []
current_version: v1
patch_series:
- version: v1
  msgid: <20261123001213.7609-1-prabhakar.mahadev-lad.rj@bp.renesas.com>
  date: '2026-11-23'
  summary: dequeue_hierarchy() 的 h_nr_runnable initialiser 改回 1，修复 486c3d06b902 引入的计数泄漏
  review_outcome: K Prateek Nayak Reviewed-by；Chen Yu/Christian Loehle/Alexey Charkov
    Tested-by；已合入 tip/sched/urgent
upstream_commit: 029fd68a263364583b6f9b34d22761acf0a3940c
fixes_commit: 486c3d06b902
merged_branch: tip/sched/urgent
merge_assessment:
  likelihood: merged
  blocking_issues: []
  next_action: 等待 tip/sched/urgent 推送至主线及后续 stable 回合
contribution_opportunities:
- kind: testing
  description: 在 v7.4-rc4/tip/sched/urgent 跑多轮 stress-ng soak 与 hrtick 负载，验证无除零崩溃与计数泄漏
- kind: review
  description: 核对 h_nr_runnable 各消费者语义与 rebase 后上下文一致性
- kind: discussion
  description: 跟踪 tip 推送与 stable 回合，验证 stable 树 backport 上下文差异
generated_at: '2026-11-29T09:00:00+08:00'
source_email_count: 1
related_articles:
- sched-20261123-010
- sched-20261125-027
tags:
- cfs
- crash
- regression
title: 'sched/fair: Fix h_nr_runnable leak in dequeue_hierarchy()'
layout: article
---

## TL;DR

本文为增量更新，完整脉络见下。

- <a class="article-ref" href="/lkm/2026/11/23/sched-20261123-010-sched-fair-fix-h-nr-runnable-leak-in-dequeue-hierarchy.html">sched-20261123-010</a>：**补丁正式发出**——`dequeue_hierarchy()` 的 initialiser 从 `int h_nr_runnable = 0;` 改为 `= 1`，使只有 delayed 任务（已由 `set_delayed()` 记账）跳过 decrement。获 K Prateek Nayak `Reviewed-by`，以及 Chen Yu、Christian Loehle、Alexey Charkov 的 `Tested-by`：Christian 报告 Pixel6 在 7.4-rc3→rc4 出现 **~3x 功耗回退**（EAS 开/关均中招，即 CAS），此补丁修复；Alexey 报告 RK3576 小核簇即使完全 idle 也被钉在最高频，补丁后恢复。kernel test robot 同日对 `486c3d06b9` 报出 stress-ng.switch.ops_per_sec 33.3% 回归，根因相同。
- <a class="article-ref" href="/lkm/2026/11/25/sched-20261125-027-sched-fair-fix-h-nr-runnable-leak-in-dequeue-hierarchy.html">sched-20261125-027</a>：Vlad Poenaru 当日报告该泄漏在 Meta 的 v7.4-rc4 基线内核上可导致机器崩溃：176-CPU x86_64 机器跑 1 小时 stress-ng soak，16 台里 15 台触发 `Oops: divide error`（`RIP: update_load_avg+0x267/0x800`，调用链 `task_tick_fair → hrtick → __hrtimer_run_queues → hrtimer_interrupt`），v7.4-rc3 基线则 0 台崩溃；泄漏使 `tg->runnable_avg >> 10` 超过 `INT_MAX`、`tg_tasks()` 返回负值，最终令 `update_tg_cfs_load()` 的 u32 除数变成 0。Vlad 手动把同一处单行改动套到崩溃的 v7.4-rc4 内核上，一次 200 轮 soak 无崩溃，并认为应在 v7.4 发布前走 sched/urgent。作者回复感谢测试并向 Ingo 询问应 rebase 到哪个分支。
- <a class="article-ref" href="/lkm/2026/11/28/sched-20261128-003-sched-fair-fix-h-nr-runnable-leak-in-dequeue-hierarchy.html">sched-20261128-003</a>（今天）：**该修复已进入 tip/sched/urgent**——kernel test robot 报告 `[tip:sched:urgent] BUILD SUCCESS 029fd68a263364583b6f9b34d22761acf0a3940c`，并标注 branch HEAD 为 `029fd68a263364583b6f9b34d22761acf0a3940c  sched/fair: Fix h_nr_runnable leak in dequeue_hierarchy()`；402 个配置构建通过、22 个跳过、耗时 2408 分钟。修复已完成合入，待 tip 向主线/发布推送。

## 背景与问题

（承接 <a class="article-ref" href="/lkm/2026/11/23/sched-20261123-010-sched-fair-fix-h-nr-runnable-leak-in-dequeue-hierarchy.html">sched-20261123-010</a>）commit `486c3d06b902 ("sched/fair: Avoid transient double accounting for delayed tasks")` 把 `dequeue_hierarchy()` 的 `h_nr_runnable` 逻辑从「除非 delayed 否则设为 1」改成「若 delayed 则设 0」，但把 initialiser 留在 0：

```c
	int h_nr_runnable = 0;
	...
	if (se->sched_delayed)
		h_nr_runnable = 0;
```

于是 `h_nr_runnable` 恒为 0，dequeue 一个非 delayed 任务时不再递减 `cfs_rq->h_nr_runnable`。计数只增不减，进而充大 `se->runnable_weight`，扭曲 PELT runnable_avg 与负载均衡。

（承接 <a class="article-ref" href="/lkm/2026/11/25/sched-20261125-027-sched-fair-fix-h-nr-runnable-leak-in-dequeue-hierarchy.html">sched-20261125-027</a>）该泄漏已在规模机器上造成崩溃：在 Meta 内部基于 v7.4-rc4 的内核上，176-CPU x86_64 机器跑 1 小时 stress-ng soak 时出现 `Oops: divide error: 0000 [#1] SMP NOPTI`，`RIP: 0010:update_load_avg+0x267/0x800`，调用栈为 `task_tick_fair` → `hrtick` → `__hrtimer_run_queues` → `hrtimer_interrupt`；16 台跑 soak 的机器中 15 台以此方式崩溃，基于 v7.4-rc3 的内核跑同样 soak 均未崩溃。机理：`update_tg_cfs_load()` 的除数是 `scale_load_down(gcfs_rq->load.weight)` 截断为 u32；当时该 weight 为 `0xfff8000000000000`，截断后 u32 除数为 0。泄漏的计数把 `tg->runnable_avg >> 10` 推过 `INT_MAX`，`tg_tasks()` 因此返回负 int，`calc_concur_shares()` 把负值传给 `clamp_t()` 作为 upper bound，进而变成 group entity 的 weight，最终在 `update_load_avg` 触发除零。

## 技术方案

（承接 <a class="article-ref" href="/lkm/2026/11/23/sched-20261123-010-sched-fair-fix-h-nr-runnable-leak-in-dequeue-hierarchy.html">sched-20261123-010</a>）提交的补丁（`kernel/sched/fair.c`，1 行）：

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

`Fixes: 486c3d06b902 ("sched/fair: Avoid transient double accounting for delayed tasks")`。保留 `486c3d06b902` 对 delayed 任务的记账语义，但 `dequeue_hierarchy()` 中 `h_nr_runnable` 应初始化为 1，只有 `se->sched_delayed` 的任务才置 0 以跳过递减。今日无新代码改动，仅 tip 构建成功状态确认。

## 版本演进与当前进展

*current_version: v1（2026-11-23，`<20261123001213.7609-1-prabhakar.mahadev-lad.rj@bp.renesas.com>`，单补丁）*。

- **2026-11-20**：回归被 Lad Prabhakar 报告，补丁未发出；原因是 cleanup/记账修改在 merge 时漏掉 `h_nr_runnable = 1;`，使只有 delayed 任务跳过递减的语义被破坏。
- **2026-11-23**：Lad Prabhakar 发出 `[PATCH] sched/fair: Fix h_nr_runnable leak in dequeue_hierarchy()`；同日获 K Prateek Nayak Reviewed-by、Chen Yu/Christian Loehle/Alexey Charkov Tested-by。
- **2026-11-25**：Vlad Poenaru 报告 15/16 机器除零崩溃并给出 v7.4-rc4 手工验证；作者询问 Ingo 应 rebase 的分支。
- **2026-11-28（今天）**：kernel test robot 报告 `[tip:sched:urgent] BUILD SUCCESS 029fd68a263364583b6f9b34d22761acf0a3940c`，branch HEAD 即本修复，确认补丁已进入 `tip/sched/urgent` 且构建通过。

## Maintainer 意见与讨论焦点

- **K Prateek Nayak（原补丁作者，reviewer）**：认为修复正确，给 `Reviewed-by: K Prateek Nayak`（历史，2026-11-23）。
- **Christian Loehle（Arm，测试者）**：Pixel6 在 7.4-rc3→rc4 出现约 3x 功耗回退（EAS 开/关均中招），此补丁修复（历史 Tested-by）。
- **Alexey Charkov（测试者）**：RK3576 小核簇完全 idle 时被钉在最高频，补丁后恢复（历史 Tested-by）。
- **Vlad Poenaru（报告/测试者）**：指出该泄漏会导致机器除零崩溃，认为应走 sched/urgent（历史，2026-11-25）。
- **Ingo Molnar（sched 维护者）**：作者曾询问 rebase 目标分支；今日邮件确认补丁已在 tip/sched/urgent 以 commit `029fd68a2633` 存在，构建成功。无 NAK、无未决分歧。

## 合入评估

*likelihood=merged*。修复已合入 `tip/sched/urgent`（*status=merged_tip*，*merged_branch=tip/sched/urgent*，commit `029fd68a263364583b6f9b34d22761acf0a3940c`），今日 kernel test robot 构建成功（402 配置通过、22 跳过）。*blocking_issues*：无。*next_action*：等待 tip/sched/urgent 推送至主线及后续 stable 回合；无需作者进一步动作。

## 效果评估

- **Meta 实测（Vlad Poenaru，历史 2026-11-25）**：v7.4-rc4 基线内核（176-CPU x86_64，1 小时 stress-ng soak）16 台中 15 台 `Oops: divide error`；v7.4-rc3 基线 0 台崩溃；手工套用单行改动后一次 soak 完成全部 200 轮无崩溃。
- **Pixel6（Christian Loehle）**：7.4-rc3→rc4 约 3x 功耗回退，修复后恢复。
- **RK3576（Alexey Charkov）**：小核簇 idle 被钉最高频，修复后恢复。
- **kernel test robot（历史）**：`486c3d06b9` 相对 `75545668ae` 导致 stress-ng switch pipe `ops_per_sec` -33.3%，同根因。
- **今日构建数据**：`tip/sched/urgent` HEAD `029fd68a2633` 构建成功，configs tested 402、skipped 22、elapsed 2408m。

## 我可以参与的点

- **testing**：在 v7.4-rc4 / tip/sched/urgent 基线上跑多轮 stress-ng soak 与 `hrtick` 相关负载，验证 `h_nr_runnable`/`tg->runnable_avg` 不再泄漏、无除零崩溃；在其它 delayed-dequeue / CAS / EAS 平台回归功耗与频率行为。
- **review**：核对 `dequeue_hierarchy()` 改动后所有 `h_nr_runnable` 消费者（PELT runnable_avg、负载均衡、`se->runnable_weight` 更新）语义，以及 rebase 后与 `486c3d06b902` 的上下文一致性。
- **discussion**：跟踪 tip/sched/urgent 推送与 stable 回合，若 stable 树存在上下文差异可协助验证 backport。

## 参考链接

- 原补丁: https://lore.kernel.org/all/20261123001213.7609-1-prabhakar.mahadev-lad.rj@bp.renesas.com/
- Vlad Poenaru 崩溃报告与 Tested-by: https://lore.kernel.org/all/20261125142729.3161777-1-vlad.wing@gmail.com/
- Prabhakar 回复: https://lore.kernel.org/all/TY4PR01MB4439291AF94A62433D8B56E932AA432@TY4PR01MB443929.jpnprd01.prod.outlook.com/
- tip/sched/urgent 构建成功报告: https://lore.kernel.org/all/20261128202558.q2T6ymWz-lkp@intel.com/
- K Prateek Nayak Reviewed-by: https://lore.kernel.org/all/b363ed8d-7caa-4de5-9ebe-15049bf72d06@amd.com/
- Christian Loehle Tested-by: https://lore.kernel.org/all/a28c8238-788e-4f84-a7cf-ef130e92a2fe@arm.com/
- Alexey Charkov Tested-by: https://lore.kernel.org/all/CAKTNdwE9aqrpyZYdgATvn7twDe_e46HBD-ws3vq3Lh1zrYG0Xw@mail.gmail.com/
