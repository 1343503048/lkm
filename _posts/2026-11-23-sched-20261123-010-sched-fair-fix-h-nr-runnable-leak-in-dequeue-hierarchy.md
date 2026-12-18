---
id: sched-20261123-010
date: '2026-11-23'
subject: 'sched/fair: Fix h_nr_runnable leak in dequeue_hierarchy()'
subsystem: sched
type: fix
status: under_review
severity: high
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
  review_outcome: K Prateek Nayak Reviewed-by；Chen Yu、Christian Loehle、Alexey Charkov
    Tested-by
upstream_commit: null
fixes_commit: 486c3d06b902
merged_branch: null
merge_assessment:
  likelihood: high
  blocking_issues: []
  next_action: 维护者收取进 tip/sched/urgent 并回合 stable；可按 Chen Yu 建议补 Reported-by/Closes
contribution_opportunities:
- kind: testing
  description: 在其它 delayed-dequeue / CAS / EAS 平台回归 runnable_avg、功耗与频率行为并补 Tested-by
- kind: review
  description: 核对 h_nr_runnable 所有消费者语义与 set_delayed 记账无重复
- kind: new_patch
  description: 如需，审计 486c3d06b902 合入时是否还有其它丢失行
generated_at: '2026-11-24T09:00:00+08:00'
source_email_count: 5
related_articles:
- sched-20261112-004
- sched-20261118-023
- sched-20261120-021
tags:
- cfs
- regression
- load_balance
title: 'sched/fair: Fix h_nr_runnable leak in dequeue_hierarchy()'
layout: article
---

## TL;DR

本文为增量更新，完整脉络见下。

- <a class="article-ref" href="/lkm/2026/11/18/sched-20261118-023-sched-fair-avoid-transient-double-accounting-for-delayed-t.html">sched-20261118-023</a>：K Prateek Nayak 的 delayed-dequeue 记账修复合入 tip/sched/urgent（commit `486c3d06b902`）。
- <a class="article-ref" href="/lkm/2026/11/20/sched-20261120-021-sched-fair-avoid-transient-double-accounting-for-delayed-tas.html">sched-20261120-021</a>：**Lad Prabhakar 报告合入版引入回归**——merge 时 `dequeue_hierarchy()` 里 `h_nr_runnable = 1;` 被漏掉（原补丁有、合入版丢了），在 Renesas SoC 上测试出现性能下降。
- <a class="article-ref" href="/lkm/2026/11/23/sched-20261123-010-sched-fair-fix-h-nr-runnable-leak-in-dequeue-hierarchy.html">sched-20261123-010</a>（今天）：**补丁正式发出**——`dequeue_hierarchy()` 的 initialiser 从 `int h_nr_runnable = 0;` 改为 `= 1`，使只有 delayed 任务（已由 `set_delayed()` 记账）跳过 decrement。获 K Prateek Nayak `Reviewed-by`，以及 Chen Yu、Christian Loehle、Alexey Charkov 的 `Tested-by`：Christian 报告 Pixel6 在 7.4-rc3→rc4 出现 **~3x 功耗回退**（EAS 开/关均中招，即 CAS），此补丁修复；Alexey 报告 RK3576 小核簇即使完全 idle 也被钉在最高频，补丁后恢复。kernel test robot 同日对 `486c3d06b9` 报出 stress-ng.switch.ops_per_sec 33.3% 回归，根因相同。

## 背景与问题

（承接 <a class="article-ref" href="/lkm/2026/11/18/sched-20261118-023-sched-fair-avoid-transient-double-accounting-for-delayed-t.html">sched-20261118-023</a> / <a class="article-ref" href="/lkm/2026/11/20/sched-20261120-021-sched-fair-avoid-transient-double-accounting-for-delayed-tas.html">sched-20261120-021</a>）原补丁修 delayed-dequeue 的「先多减、再纠正」瞬时双记账。但 Lad 发现合入 commit `486c3d06b902` 与原补丁的 diff 差了一行：`dequeue_hierarchy()` 里本应 `h_nr_runnable = 1;`，合入版漏掉（变为 0），在 Renesas SoC 上运行测试时出现性能下降。属「合入时引入的回归」，原补丁作者（K Prateek Nayak）的版本是完整的。

今日补丁正文进一步说明影响链：commit `486c3d06b902 ("sched/fair: Avoid transient double accounting for delayed tasks")` 把 `dequeue_hierarchy()` 的 `h_nr_runnable` 逻辑从「除非 delayed 否则设为 1」改成「若 delayed 则设 0」，但把 initialiser 留在 0：

```c
	int h_nr_runnable = 0;
	...
	if (se->sched_delayed)
		h_nr_runnable = 0;
```

于是 `h_nr_runnable` 恒为 0，dequeue 一个非 delayed 任务时不再递减 `cfs_rq->h_nr_runnable`。计数只增不减，进而充大 `se->runnable_weight`，扭曲 PELT runnable_avg 与负载均衡。

## 技术方案

原补丁的完整修法（承接）：保留 `486c3d06b902` 对 delayed 任务的记账语义，但 `dequeue_hierarchy()` 中 `h_nr_runnable` 应初始化为 1，只有 `se->sched_delayed` 的任务才置 0 以跳过递减。

今日提交的补丁（`kernel/sched/fair.c`，1 行）：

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

`Fixes: 486c3d06b902 ("sched/fair: Avoid transient double accounting for delayed tasks")`。补丁带基线 `index 731d78155e65..2d9d3d686261`（kernel/sched/fair.c），只是恢复合入时丢失的这一行。

## 版本演进与当前进展

*current_version: v1（2026-11-23，`<20261123001213.7609-1-prabhakar.mahadev-lad.rj@bp.renesas.com>`，单补丁）*。

- **2026-11-20**：回归被 Lad Prabhakar 报告，补丁未发出（`sched-20261120-021`）。
- **2026-11-23（今天）**：Lad Prabhakar 发出 `[PATCH] sched/fair: Fix h_nr_runnable leak in dequeue_hierarchy()`；同日收到 K Prateek Nayak Reviewed-by、Chen Yu/Christian Loehle/Alexey Charkov Tested-by。Chen Yu 另在 kernel test robot 的 33.3% 回归线程里给出同一修法的重复补丁，随后把署名让给更早发出的 Prabhakar 版本，并在此线程补 Tested-by 与 `Reported-by: kernel test robot`/`Closes` 建议。无新版本（仍 v1）。

## Maintainer 意见与讨论焦点

- **K Prateek Nayak（原补丁作者，reviewer）**：在回归线程中为未能在 tip 上提前发现致歉，给 `Reviewed-by: K Prateek Nayak`，并认可「Good catch!」。
- **Chen Yu（Intel，测试者）**：在回归线程中给出同一修法补丁，随后表示 Prabhakar 的补丁更早、把 credit 给 Prabhakar，并在此线程给 `Tested-by: Chen Yu`，建议补 `Reported-by: kernel test robot` 与 `Closes: https://lore.kernel.org/all/202611230853.e2e6401-lkp@intel.com/`。
- **Christian Loehle（Arm，测试者）**：给出 `Tested-by`，报告 Pixel6 从 7.4-rc3 到 7.4-rc4 在 EAS 开与关（CAS）下都有 ~3x 功耗回退，由 `486c3d06b902` 引起，此补丁修复。
- **Alexey Charkov（测试者）**：给出 `Tested-by`，报告其 RK3576 板小核簇在完全 idle 时也被钉在最高频，打补丁后恢复正常。
- **Vincent Guittot（sched 维护者）**：在 KTR 回归线程中指出邮件列表上已有同一修复（指向 Prabhakar 的补丁）。
- 无 NAK、无未决分歧。

## 合入评估

*likelihood=high*。回归根因明确（合入漏一行）、修复就是补回该行，且已有原补丁作者 Reviewed-by + 三方 Tested-by（含功耗与频率回退实测）；Vincent 也确认了该补丁。*blocking_issues*：无实质阻塞（仅需按 Chen Yu 建议补 Reported-by/Closes 标签）。*next_action*：维护者（Peter/Ingo）收取进 tip/sched/urgent（或直接作为 486c3d06b902 的 urgent fix），并考虑回合 stable。

## 效果评估

- **Pixel6（Christian Loehle）**：7.4-rc3 → 7.4-rc4 出现约 **3x 功耗回退**（EAS 开与关 / CAS 均中招），由 `486c3d06b902` 引起；本补丁修复。
- **RK3576（Alexey Charkov）**：小核簇在完全 idle 时仍被钉在最高频；本补丁后恢复正常。
- **kernel test robot（Sapphire Rapids 224 threads 2 sockets，x86_64-rhel-9.4，gcc-14，stress-ng switch pipe，60s）**：`486c3d06b9` 相对 `75545668ae` 导致 `ops_per_sec` **-33.3%**（54451715→36327730）、`ops` -33.3%、`nanosecs_per_context_switch_pipe_method` +49.9%（4113→6165）、involuntary_context_switches +63.2%（77740057→126900000 左右）等；同一根因。
- **Renesas SoC（Lad Prabhakar 原报告）**：性能下降（前序邮件未给具体数字）；本补丁修复。

## 我可以参与的点

- **testing**：在其它存在 delayed-dequeue / CAS / EAS 的平台（ARM big.LITTLE、RK3576 周边 SoC）回归 `486c3d06b902` 与修复后的 runnable_avg、功耗与频率行为，补充 Tested-by。
- **review**：核对 `dequeue_hierarchy()` 改动后所有 `h_nr_runnable` 消费者（PELT runnable_avg、负载均衡、`se->runnable_weight` 更新）是否回到 486c3d06b902 之前语义；确认 `set_delayed()` 对 delayed 任务的记账无重复。
- **new_patch**：若维护者要求，可顺手审计 `486c3d06b902` 合入时是否还丢失/改动了其它行（回归线程已确认无其它差异）。

## 参考链接

- lore thread（补丁）: https://lore.kernel.org/all/20261123001213.7609-1-prabhakar.mahadev-lad.rj@bp.renesas.com/
- K Prateek Nayak Reviewed-by: https://lore.kernel.org/all/b363ed8d-7caa-4de5-9ebe-15049bf72d06@amd.com/
- Chen Yu Tested-by: https://lore.kernel.org/all/awP1BtwYsj0lLDAk@chenyu-dev/
- Christian Loehle Tested-by: https://lore.kernel.org/all/a28c8238-788e-4f84-a7cf-ef130e92a2fe@arm.com/
- Alexey Charkov Tested-by: https://lore.kernel.org/all/CAKTNdwE9aqrpyZYdgATvn7twDe_e46HBD-ws3vq3Lh1zrYG0Xw@mail.gmail.com/
- kernel test robot 33.3% 回归报告: https://lore.kernel.org/all/202611230853.e2e6401-lkp@intel.com/
