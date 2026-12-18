# sched_ext: Make SCX_OPS_ENQ_BLOCKED a hierarchy-wide setting

## TL;DR

Andrea Righi 的 4 补丁系列「sched/proxy: Handle retained donors on scheduling class transitions」中的 patch 2/4：把 `SCX_OPS_ENQ_BLOCKED` 变成整个 sched_ext 层级（root + sub-sched）的一致性属性——sub-scheduler 必须与 root scheduler 设置一致，否则加载失败，从而去掉 sub-sched 迁移路径上的 donor 预留与 `sched_proxy_block_task()` 特判。2026-11-28 Tejun Heo 对此提出设计质疑：若 root 设置该标志则子调度器确实必须同样设置，但 root 未设置时不应阻止「仅 sub-sched 设置该标志」的加载（proxy execution 保持禁用即可）；认为可只由 root 决定是否接纳 blocked donor，并把 `scx_allow_proxy_exec()` 改为由 root sched 决定的 static key。作者尚未回复。

## 背景与问题

Proxy execution 会把因 mutex 阻塞的 donor 保留在 runqueue 上。带 `SCX_OPS_ENQ_BLOCKED` 的 BPF 调度器允许在其拥有任务时接纳自行阻塞的 donor，但 sched_ext 当前并不被设计为接收别处保留后交入的 donor（无论是否设置 `SCX_OPS_ENQ_BLOCKED`）。

系列动机来自两类遗漏路径：

- `rt_mutex_setprio()` 没有像 `__sched_setscheduler()`/root enable 那样的显式 hook：一个 EXT 任务被 PI boost 到 RT/DL 后又在另一个 mutex 上阻塞，被 RT/DL 保留；boost 消失后被交回 sched_ext，成为 BPF 调度器从未接纳过的 queued blocked donor。
- `__sched_setscheduler()` 仅在请求 policy 为 `SCHED_EXT` 时调用 `scx_prepare_setscheduler()` 阻挡 retained donor；当 BPF 调度器接管全部任务（无 `SCX_OPS_SWITCH_PARTIAL`）时，把 RT/DL 任务切到 `SCHED_NORMAL`（如 `sched_setscheduler(2)` 或 sysrq-n）也会把它移入 EXT 而未阻挡 donor。

两种情况下，未声明 `SCX_OPS_ENQ_BLOCKED` 的 BPF 调度器会收到一个未携带 `SCX_ENQ_BLOCKED` 入队的 blocked donor，一旦被 pick，proxy execution 会在其未同意的情况下运行 mutex owner。系列 patch 1 按 Peter Zijlstra 的建议让目标类通过 `switching_to()` 决定是否接受 retained proxy donor；但任务在多个 BPF 调度器之间移动（sub-sched enable、rehome、punt）不改变 `sched_class`，`switching_to()` 不会运行，这正是 patch 2 要覆盖的缺口。

## 技术方案

Patch 2/4 的核心改动（`kernel/sched/ext/ext.c`、`ext/internal.h`、`ext/sub.c` 等，+20/-45 量级）：

1. **层级一致性校验**：在 `scx_validate_ops()` 中检查 sub-sched 与 root 的 `SCX_OPS_ENQ_BLOCKED` 必须一致，否则报错并拒绝加载：

```c
	/*
	 * Proxy donor admission is a property of the whole hierarchy, so that
	 * moving a task between schedulers never changes whether a retained
	 * donor is admitted. Sub-scheds must follow the root scheduler.
	 */
	if (scx_parent(sch) &&
	    (ops->flags & SCX_OPS_ENQ_BLOCKED) !=
	    (sch->ancestors[0]->ops.flags & SCX_OPS_ENQ_BLOCKED)) {
		scx_error(sch, "SCX_OPS_ENQ_BLOCKED must match the root scheduler");
		return -EINVAL;
	}
```

2. **删除 donor 切换预留**：移除 `scx_prepare_task_sched_change()`、`scx_block_proxy_donor()`、`SCX_RQ_PROXY_BLOCKING` 及其在 `put_prev_task_scx()` 中的特判；`scx_rehome_task()`/`scx_punt_task()` 等路径不再传 `DEQUEUE_NOCLOCK`、不再手工阻挡 donor。既然任务在调度器间移动不会改变层级是否接纳 blocked donor，所有权变更就不能改变 donor 接纳语义。
3. **文档与自动生成枚举**：在 `SCX_OPS_ENQ_BLOCKED` 注释中说明「The root scheduler decides for the whole hierarchy. A sub-scheduler must match the root's setting or it fails to load.」；更新 `scx_qmap -X` 帮助文本并删除生成的 `SCX_RQ_PROXY_BLOCKING` 枚举。

设计取舍：原实现尝试在每次 ownership 变化前无论双方是否接纳都阻挡 retained donor；作者认为「在层级内混用 proxy donor admission 没有实际用途」，因此改为全层级统一，换取更少的 hook 与更简单的状态机。`Suggested-by: Peter Zijlstra`。

## 版本演进与当前进展

*current_version: v1（2026-11-26，`<20261126111649.208476-1-arighi@nvidia.com>`，patch 2/4，4 补丁系列）*。

- 2026-11-26：Andrea Righi 发出 `[PATCHSET sched_ext/for-7.5] sched/proxy: Handle retained donors on scheduling class transitions` 4 补丁，并在 cover 中询问 Peter 应走 sched_ext 树还是 rebase 到 tip/sched/core；patch 2/4 即本补丁。
- 2026-11-28（今天）：Tejun Heo 回帖提出反向匹配的设计疑问（见下节），尚无作者回复，也未合入。

## Maintainer 意见与讨论焦点

- **Tejun Heo（sched_ext 维护者）**：提出质疑——匹配是否需要双向？若 root 设置 `SCX_OPS_ENQ_BLOCKED`，则 proxy execution 开启、每个 sub-sched 都需要该标志；但当 root 不设置时，他不认为「某个设置该标志的 sub-sched 不能加载」，proxy execution 可以保持关闭。他建议由 root 单独决定 blocked donor 是否被接纳，`scx_allow_proxy_exec()` 可变为由 root sched 决定的 static key。
- 作者 Andrea Righi 尚未回复；系列中 Peter Zijlstra 此前对「让 incoming class 决定」与层级属性化给过 Suggested-by（邮件内注明），但未见 Peter 对本补丁当前方向的最新表态。
- 争议焦点：`SCX_OPS_ENQ_BLOCKED` 是「必须严格相等」还是「root 为总开关（sub 只能在 root 允许时跟随）」；这直接决定 `scx_validate_ops()` 的拒绝条件与 `scx_allow_proxy_exec()` 是否需要静态化。

## 合入评估

*likelihood=medium*。系列方向（让 incoming class / 层级统一管理 retained donor）有 Peter 的 Suggested-by 与 Tejun 的审阅关注，patch 2 的简化目标合理；但 Tejun 明确质疑当前双向相等校验过严，要求改为 root 主导并可能把 `scx_allow_proxy_exec()` 变为 static key，作者需要修改 `scx_validate_ops()` 逻辑后才能推进。*blocking_issues*：① `SCX_OPS_ENQ_BLOCKED` 的匹配语义（严格相等 vs root 主导）待作者/维护者达成一致；② 作者尚未回复 Tejun；③ cover 中对路由（sched_ext 树 vs tip/sched/core）的询问尚未见 Peter 回复。*next_action*：Andrea 按 Tejun 建议调整校验为「root 决定、sub 仅在 root 开启时需跟随」，并说明 `scx_allow_proxy_exec()` 的 static key 方案后重发。

## 效果评估

无性能数据；属正确性/一致性修复，目标是保证 BPF 调度器不会收到其从未接纳的 blocked donor，同时移除 sub-sched 迁移路径上的额外 hook。邮件未提供量化测试数据。

## 我可以参与的点

- **review**：评估 Tejun 提出的「root 单独决定 + `scx_allow_proxy_exec()` static key」与当前「层级严格相等」两种语义在 sub-sched enable/rehome/punt、root 切换开关时的边界行为，帮助作者确定 `scx_validate_ops()` 的最小校验条件。
- **testing**：在 sub-scheduler + proxy execution 场景下构造 RT/DL PI boost 再 deboost 回 EXT、以及 root 未设/仅 sub 设 `SCX_OPS_ENQ_BLOCKED` 的加载场景，验证没有 unadmitted blocked donor 被入队，且加载/卸载路径无回归。
- **discussion**：关注系列应路由 sched_ext/for-7.5 还是 tip/sched/core，以及其它 ownership 变更路径是否还有遗漏的 retained donor 入口。

## 参考链接

- cover letter（4 补丁系列）: https://lore.kernel.org/all/20261126111649.208476-1-arighi@nvidia.com/
- patch 2/4: https://lore.kernel.org/all/20261126111649.208476-3-arighi@nvidia.com/
- Tejun Heo 评审意见: https://lore.kernel.org/all/0e09857f3adcb5a83711458cd7d1b6f9@kernel.org/

---
id: sched-20261128-005
date: '2026-11-28'
subject: "sched_ext: Make SCX_OPS_ENQ_BLOCKED a hierarchy-wide setting"
subsystem: sched
type: fix
status: under_review
severity: medium
thread_root_msgid: "<20261126111649.208476-1-arighi@nvidia.com>"
lore_url: "https://lore.kernel.org/all/20261126111649.208476-1-arighi@nvidia.com/"
authors: [Andrea Righi]
maintainers_involved: [Tejun Heo]
current_version: v1
patch_series:
  - version: v1
    msgid: "<20261126111649.208476-3-arighi@nvidia.com>"
    date: '2026-11-26'
    summary: "SCX_OPS_ENQ_BLOCKED 改为层级一致性属性，sub-sched 与 root 设置不一致则拒绝加载；移除 scx_prepare_task_sched_change 与 SCX_RQ_PROXY_BLOCKING"
    review_outcome: "Tejun 2026-11-28 质疑需双向匹配：root 未设时不应阻止仅 sub-sched 设该标志，建议 root 单独决定并 static key 化 scx_allow_proxy_exec()"
upstream_commit: null
fixes_commit: null
merged_branch: null
merge_assessment:
  likelihood: medium
  blocking_issues:
    - "SCX_OPS_ENQ_BLOCKED 双向严格相等 vs root 主导语义未达成一致"
    - "作者尚未回复 Tejun 的评审意见"
    - "系列路由（sched_ext 树 vs tip/sched/core）未定"
  next_action: "Andrea 按 Tejun 建议调整校验为 root 决定并说明 static key 方案后重发"
contribution_opportunities:
  - kind: review
    description: "评估 root 主导 + static key 与层级严格相等两种语义在 sub-sched 迁移路径的边界行为"
  - kind: testing
    description: "构造 PI boost 回 EXT 与 root/sub 标志不一致的加载场景，验证无 unadmitted blocked donor"
  - kind: discussion
    description: "讨论系列路由及 ownership 变更路径是否还有遗漏的 retained donor 入口"
generated_at: "2026-11-29T09:00:00+08:00"
source_email_count: 1
related_articles: []
tags: [sched_ext, proxy_execution]
---
