---
id: sched-20261129-001
date: '2026-11-29'
subject: 'sched: Let switching_to() decide whether to keep a retained proxy donor'
subsystem: sched
type: fix
status: under_review
severity: medium
thread_root_msgid: <20261126111649.208476-1-arighi@nvidia.com>
lore_url: https://lore.kernel.org/all/20261126111649.208476-2-arighi@nvidia.com/
authors:
- Andrea Righi
maintainers_involved:
- Peter Zijlstra
- Tejun Heo
current_version: v1
patch_series:
- version: v1
  msgid: <20261126111649.208476-2-arighi@nvidia.com>
  date: '2026-11-26'
  summary: 4 补丁系列：1/4 switching_to() 决定是否保留 retained proxy donor；2/4 SCX_OPS_ENQ_BLOCKED
    hierarchy 一致；3/4 删 sched_proxy_block_task；4/4 selftest 校验 blocked donor 不未经准纳入队
  review_outcome: Peter 接受 1/4 并要求 DEQUEUE_SAVE 断言；Tejun 明确 2/4 无需 pr_warn/sysfs，root
    决定启用并 static key 化；作者均接受，待发 v2
upstream_commit: null
fixes_commit: be8be8acb268
merged_branch: null
merge_assessment:
  likelihood: medium
  blocking_issues:
  - v2 未发出：需加入 DEQUEUE_SAVE 断言、去掉 pr_warn/sysfs 计划并改 static key
  - 3/4、4/4 补丁尚未见评审
  - behavior change（继承 retained donor）需 sched_ext 与 proxy-exec 维护者确认
  next_action: Andrea 发 v2；Peter/Tejun 继续评审剩余补丁后决定是否收取
contribution_opportunities:
- kind: review
  description: 复核 sched_change_block_task() 的 DEQUEUE_SAVE 断言、switching_to 返回 false
    的 block 路径与 pi_lock 并发保证
- kind: testing
  description: 在 mutex 阻塞 + proxy execution + sched_ext 子调度器及 PI boost/deboost 场景验证加载规则与
    blocked donor 处理
- kind: discussion
  description: 讨论子调度器 flag 被 root 忽略的用户态提示，以及 behavior change 对 BPF 调度器影响
generated_at: '2026-11-29T23:59:00+08:00'
source_email_count: 5
related_articles:
- sched-20261126-010
- sched-20261127-001
- sched-20261128-005
tags:
- proxy_execution
- sched_ext
title: 'sched: Let switching_to() decide whether to keep a retained proxy donor'
layout: article
---

## TL;DR

本文为增量更新，完整脉络见下。

- <a class="article-ref" href="/lkm/2026/11/26/sched-20261126-010-sched-proxy-handle-retained-donors-on-scheduling-class-trans.html">sched-20261126-010</a>：**Andrea Righi 按 Peter 的方向发出 4 补丁系列（`sched_ext/for-7.5`）**——让 `switching_to()` 返回是否保留 retained proxy donor，由 `sched_change_end()` 在不接受时直接 block 任务，覆盖所有进入 sched_ext 的类迁移（含 PI deboost）；把 `SCX_OPS_ENQ_BLOCKED` 变为整个 hierarchy 一致的设置（sub-scheduler 必须与 root 匹配否则加载失败），从而删掉 `scx_prepare_task_sched_change()`、`scx_block_proxy_donor()`、`SCX_RQ_PROXY_BLOCKING` 特例以及 `sched_proxy_block_task()`；并更新 selftest 校验「blocked donor 绝不会未经准入被 enqueue」。明确标记 behavior change：带 `SCX_OPS_ENQ_BLOCKED` 的 BPF 调度器在进类时会继承 retained donor，而不是让它被 block。当日无 review。
- <a class="article-ref" href="/lkm/2026/11/27/sched-20261127-001-sched-let-switching-to-decide-whether-to-keep-a-retained-pro.html">sched-20261127-001</a>：Andrea Righi 的 proxy execution 系列（[PATCH 1/4]）尝试让 `switching_to()` 决定是否保留「retained proxy donor」，Peter Zijlstra 对该 1/4 补丁给出正面但带一条要求的评审：整体「looks good」，但质疑是否应在 `DEQUEUE_SAVE` 未设置时加 assertion（否则在这些改动生效后会「go a bit funny」），并称会继续读后续补丁。补丁正文未在当日缓存中，具体 diff 与复现条件未获取到；系列仍需看完其余 3 个补丁后才能判断合入可能。
- <a class="article-ref" href="/lkm/2026/11/28/sched-20261128-005-sched-ext-make-scx-ops-enq-blocked-a-hierarchy-wide-setting.html">sched-20261128-005</a>：2026-11-28 Tejun Heo 对 patch 2/4（`sched_ext: Make SCX_OPS_ENQ_BLOCKED a hierarchy-wide setting`）提出设计质疑：若 root 设置该标志则子调度器确实必须同样设置，但 root 未设置时不应阻止「仅 sub-sched 设置该标志」的加载（proxy execution 保持禁用即可）；认为可只由 root 决定是否接纳 blocked donor，并把 `scx_allow_proxy_exec()` 改为由 root sched 决定的 static key。作者尚未回复。
- <a class="article-ref" href="/lkm/2026/11/29/sched-20261129-001-sched-let-switching-to-decide-whether-to-keep-a-retained-pro.html">sched-20261129-001</a>（今天）：Andrea 回应 Peter，同意在 `sched_change_block_task()` 顶部加 `WARN_ON_ONCE(!(ctx->flags & DEQUEUE_SAVE))`（否则 `sched_info_dequeue()`/`psi_dequeue()` 会跑两次）；同时就 2/4 与 Tejun Heo 讨论层次化规则：Tejun 认为 root 不设 flag 时子调度器设 flag 也可加载（proxy execution 保持关闭），不需要 warning、也不必暴露 sysfs；Andrea 最终接受不加 `pr_warn`、不加新 sysfs，并确认 `scx_allow_proxy_exec()` 改为 root enable 时设置的 static key。

## 背景与问题

（承接 <a class="article-ref" href="/lkm/2026/11/26/sched-20261126-010-sched-proxy-handle-retained-donors-on-scheduling-class-trans.html">sched-20261126-010</a>）proxy execution 会把因 mutex 阻塞的 donor 保留在 runqueue 上。带 `SCX_OPS_ENQ_BLOCKED` 的 BPF 调度器允许在其拥有任务时接纳自行阻塞的 donor，但 sched_ext 当前并不被设计为接收别处保留后交入的 donor（无论是否设置 `SCX_OPS_ENQ_BLOCKED`）。系列动机来自两类遗漏路径：

- `rt_mutex_setprio()` 没有像 `__sched_setscheduler()`/root enable 那样的显式 hook：一个 EXT 任务被 PI boost 到 RT/DL 后又在另一个 mutex 上阻塞，被 RT/DL 保留；boost 消失后被交回 sched_ext，成为 BPF 调度器从未接纳过的 queued blocked donor。
- `__sched_setscheduler()` 仅在请求 policy 为 `SCHED_EXT` 时调用 `scx_prepare_setscheduler()` 阻挡 retained donor；当 BPF 调度器接管全部任务（无 `SCX_OPS_SWITCH_PARTIAL`）时，把 RT/DL 任务切到 `SCHED_NORMAL`（如 `sched_setscheduler(2)` 或 sysrq-n）也会把它移入 EXT 而未阻挡 donor。

两种情况下，未声明 `SCX_OPS_ENQ_BLOCKED` 的 BPF 调度器会收到一个未携带 `SCX_ENQ_BLOCKED` 入队的 blocked donor，一旦被 pick，proxy execution 会在其未同意的情况下运行 mutex owner。系列 patch 1 按 Peter Zijlstra 的建议让目标类通过 `switching_to()` 决定是否接受 retained proxy donor；但任务在多个 BPF 调度器之间移动（sub-sched enable、rehome、punt）不改变 `sched_class`，`switching_to()` 不会运行，这正是 patch 2 要覆盖的缺口。

1/4 的细节问题（<a class="article-ref" href="/lkm/2026/11/27/sched-20261127-001-sched-let-switching-to-decide-whether-to-keep-a-retained-pro.html">sched-20261127-001</a>）：`sched_change_begin()` 已经从旧 class dequeue 并 `put_prev_task`，新路径需补上 sleeping dequeue 应有的动作；Peter 的顾虑是 `DEQUEUE_SAVE` 是否设置目前没有强制手段，一旦调用方遗漏，后面的 `sched_info_dequeue()`/`psi_dequeue()` 会执行两次。

2/4 的动机（本日缓存引用补丁原文）：「Mixing proxy donor admission within a hierarchy has no real use, so don't allow it: a sub-scheduler must match the root scheduler's SCX_OPS_ENQ_BLOCKED setting or it fails to load.」——即同一 sched_ext 层次内混用 blocked donor 准入没有实际用途，原意是子调度器必须与 root 的 `SCX_OPS_ENQ_BLOCKED` 设置一致，否则加载失败。讨论焦点在于这种「一致」是否必须双向，以及子调度器设置了 flag 但 root 未设置时是否该静默忽略（<a class="article-ref" href="/lkm/2026/11/28/sched-20261128-005-sched-ext-make-scx-ops-enq-blocked-a-hierarchy-wide-setting.html">sched-20261128-005</a>）。

## 技术方案

（承接 <a class="article-ref" href="/lkm/2026/11/26/sched-20261126-010-sched-proxy-handle-retained-donors-on-scheduling-class-trans.html">sched-20261126-010</a> 的 4 补丁设计）

- **1/4 `sched: Let switching_to() decide whether to keep a retained proxy donor`**：`switching_to()` 改返回 bool，表示该类是否接受 retained proxy donor；`sched_change_end()` 在「不接受」时直接 block 该任务而不是入队——`sched_change_begin()` 已把它从旧类 dequeued，因此要走「不再次 dequeue 的 block」路径：必要时把 donor 角色交回 `rq->curr`、记账这次睡眠并清 `p->on_rq`（调用者持 `p->pi_lock`，任务不会被唤醒/迁移）。`switching_to_scx()` 除非 BPF 调度器准入（`SCX_OPS_ENQ_BLOCKED`），否则拒绝 retained donor——这覆盖所有进入 sched_ext 的类迁移（含 PI deboost、`__sched_setscheduler()`、root enable），于是显式 hook 可以删除；root enable 路径顺带去掉 `DEQUEUE_NOCLOCK`。**今日新增决定**：在 `sched_change_block_task()` 顶部加 `WARN_ON_ONCE(!(ctx->flags & DEQUEUE_SAVE));`——Andrea 原话：「All the current callers that change class pass DEQUEUE_SAVE, but nothing enforces it, and without it sched_info_dequeue() and psi_dequeue() would run twice.」
- **2/4 `sched_ext: Make SCX_OPS_ENQ_BLOCKED a hierarchy-wide setting`**（`Suggested-by: Peter Zijlstra`）：在 BPF 调度器之间移动任务（sub-sched enable、rehome、punt）不切换调度类，`switching_to()` 不会运行；与其保留单独 hook，不如让整个 hierarchy 的 `SCX_OPS_ENQ_BLOCKED` 一致——sub-scheduler 必须与 root 相同否则加载失败。于是 `scx_prepare_task_sched_change()` 及其 `DEQUEUE_NOCLOCK` 需求、`scx_block_proxy_donor()`、`put_prev_task_scx()` 里的 `SCX_RQ_PROXY_BLOCKING` 特例全部删除；更新 `scx_qmap -X` 帮助文本与 autogen enum 头。**今日讨论后的最终语义**：
  - root 设置了 `SCX_OPS_ENQ_BLOCKED` 时，子调度器也必须设置该 flag，否则仍拒绝加载——Andrea 明确补充：「A sub-sched without the flag under a root that sets it would still fail to load, otherwise it'd receive blocked donors it never opted into.」
  - root 未设置而子调度器设置时：安全但该子调度器永远看不到 `SCX_ENQ_BLOCKED`。Andrea 最初担心「静默」并提议接受加载但 `pr_warn()` 提示 flag 被忽略；Tejun 否决 warning：“On a sub-sched, the flag indicates that the sched supports blocked donors. Whether the feature is enabled is determined by the root, and I don't think that's all that confusing.” 并指出 root 的 flags 已可从用户态 `struct_ops` map（如 `bpftool struct_ops dump`）看到，子调度器 loader 可自行检查 root 是否接纳 blocked donors；Andrea 同意无需 `pr_warn()`，也无需新增 sysfs。
  - `scx_allow_proxy_exec()` 按 Tejun 建议改为 static key，在 root enable 时设置（Andrea 确认「Agreed, I'll convert scx_allow_proxy_exec() to a static key set at root enable.」）。
- **3/4 `sched: Remove sched_proxy_block_task()`**（`Suggested-by: Peter Zijlstra`）：sched_ext 是唯一用户，现改依赖 `switching_to()` 拒绝 retained donor，删除 `sched_proxy_block_task()`（`kernel/sched/core.c` 34 行、`sched.h` 声明）。
- **4/4 `selftests/sched_ext: Check that blocked donors are never enqueued unadmitted`**：在 `enq_blocked` 中新增 `nr_unadmitted_enqueues` 计数器——若 `ops.enqueue()` 看到 retained donor 未带 `SCX_ENQ_BLOCKED`（且非 `SCX_ENQ_WAKEUP`）就计数；测试断言整个运行期（含 root enable 的 `switching_to_scx()` 迁移）计数为 0。
- Behavior change：带 `SCX_OPS_ENQ_BLOCKED` 的 BPF 调度器在进类时改为**继承** retained donor（queued donor 会在调度器不 bypass 时以 `SCX_ENQ_BLOCKED` 进 `ops.enqueue()`；当前 donor 像其它进入 sched_ext 的运行任务一样继续运行、下次入队时拿到 `SCX_ENQ_BLOCKED`），并同步更新 `enq_blocked` selftest。Git 树：`git://git.kernel.org/pub/scm/linux/kernel/git/arighi/linux.git`。

## 版本演进与当前进展

*current_version: v1（2026-11-26，`<20261126111649.208476-2-arighi@nvidia.com>`，4 补丁系列）*。

- 11-13：Tao Cui 提出进入路径契约问题，Peter NAK 显式 hook、提议 `switching_to()` 返回 bool；Andrea 接手。11-22：Peng Huang 补 `rt_mutex_setprio()` 处显式 hook（`Fixes: be8be8acb268`）。
- v1（2026-11-26）：4 补丁系列发出（<a class="article-ref" href="/lkm/2026/11/26/sched-20261126-010-sched-proxy-handle-retained-donors-on-scheduling-class-trans.html">sched-20261126-010</a>）。
- 2026-11-27：Peter 对 1/4 给正面评审并提 `DEQUEUE_SAVE` assertion 建议（<a class="article-ref" href="/lkm/2026/11/27/sched-20261127-001-sched-let-switching-to-decide-whether-to-keep-a-retained-pro.html">sched-20261127-001</a>）。
- 2026-11-28：Tejun 对 2/4 提双向匹配疑问并建议 root 主导 + static key（<a class="article-ref" href="/lkm/2026/11/28/sched-20261128-005-sched-ext-make-scx-ops-enq-blocked-a-hierarchy-wide-setting.html">sched-20261128-005</a>）。
- 2026-11-29（今天）：Andrea 在 1/4 线程接受 `WARN_ON_ONCE(!(ctx->flags & DEQUEUE_SAVE))`；在 2/4 线程澄清层次规则并接受「不加 `pr_warn`、不加新 sysfs、`scx_allow_proxy_exec()` 改 static key」。尚未发出 v2。

## Maintainer 意见与讨论焦点

- **Peter Zijlstra（sched 维护者）**：此前对 1/4 整体认可（「Other than that, this looks good. Let me go read the next patches.」），要求/询问是否断言 `DEQUEUE_SAVE` 已被设置；今日 Andrea 已接受并承诺加 `WARN_ON_ONCE`。Peter 对 2/4–4/4 的评审结果本日缓存未见更新。
- **Tejun Heo（sched_ext 维护者）**：11-28 对 2/4 提出双向匹配的疑问——root 设置 flag 时子调度器必须也有，但 root 未设置时子调度器设置 flag 没有理由不能加载（proxy execution 保持 disabled）。今日明确不需要 `pr_warn()`：「the flag indicates that the sched supports blocked donors. Whether the feature is enabled is determined by the root」；也认为不必新增 sysfs，root 的 struct_ops map 已可见；并把 `scx_allow_proxy_exec()` 收束为 root enable 时设置的 static key。
- **Andrea Righi（作者）**：接受 Peter 的 `DEQUEUE_SAVE` assertion；关于 2/4 最终放弃 `pr_warn()` 与 sysfs 提案，并确认单向失败规则（root 有 flag 而子调度器无 flag 仍加载失败）。
- 历史未决点（behavior change 是否破坏现有 BPF 调度器预期、`sched_proxy_block_task()` 删除影响）今日未见新评论；系列讨论无 NAK，1/4 与 2/4 的分歧点均已收敛，3/4、4/4 尚未见评审。

## 合入评估

*likelihood=medium*。1/4 已获 Peter 正面评价且今日接受其唯一要求，2/4 的层次规则与实现取舍也已与 Tejun 对齐；但 v2 尚未发出，且 3/4、4/4 仍未见评审，整个系列还需维护者过完。*blocking_issues*：① v2 未发出（需加入 `DEQUEUE_SAVE` 断言、去掉 `pr_warn`/sysfs 计划并改 static key）；② 3/4、4/4 评审缺失；③ behavior change（继承 retained donor）需 sched_ext 与 proxy-exec 双方确认。*next_action*：Andrea 发 v2；Peter/Tejun 继续评审剩余补丁并给出最终表态。

## 效果评估

暂无效果数据。属 proxy execution 正确性/实现整理改动；本日缓存只有代码逻辑与锁/flag 语义讨论，无 benchmark 或复现数字。selftest（4/4）通过统计 `nr_unadmitted_enqueues` 证明 retained donor 在 root enable 等迁移路径上不再未经 `SCX_ENQ_BLOCKED` 入队（功能验证，无数值）。

## 我可以参与的点

- **review**：审阅 `sched_change_block_task()` 新增 `WARN_ON_ONCE(!(ctx->flags & DEQUEUE_SAVE))` 后的调用路径，以及 `switching_to()` 返回 false 时「不再次 dequeue 的 block」路径与 `p->pi_lock` 并发保证。
- **testing**：在 mutex 阻塞 + proxy execution + sched_ext 子调度器（root 有/无 `SCX_OPS_ENQ_BLOCKED`、子有/无 flag 的四种组合）与 PI boost/deboost 场景下验证加载行为与 blocked donor 处理，并跑 `enq_blocked` selftest。
- **discussion**：在列表上跟进 2/4 是否需要把「子调度器设 flag 但 root 未启用」的提示放到用户态工具（如 bpftool/scx loader）侧；就 behavior change 征询 BPF 调度器作者意见。

## 参考链接

- 1/4 补丁: https://lore.kernel.org/all/20261126111649.208476-2-arighi@nvidia.com/
- 2/4 补丁: https://lore.kernel.org/all/20261126111649.208476-3-arighi@nvidia.com/
- 3/4 补丁: https://lore.kernel.org/all/20261126111649.208476-4-arighi@nvidia.com/
- 4/4 补丁: https://lore.kernel.org/all/20261126111649.208476-5-arighi@nvidia.com/
- 系列 cover: https://lore.kernel.org/all/20261126111649.208476-1-arighi@nvidia.com/
- Peter Zijlstra 评审（被回复邮件）: https://lore.kernel.org/all/20261126160128.GL49833@noisy.programming.kicks-ass.net/
- Tejun Heo 对 2/4 的初始质疑: https://lore.kernel.org/all/0e09857f3adcb5a83711458cd7d1b6f9@kernel.org/
- Andrea 回应 Peter（今天）: https://lore.kernel.org/all/awsEWrroU0QGiyjD@gpd4/
- Andrea 回应 Tejun（今天）: https://lore.kernel.org/all/awsDxUgf18EsXz9J@gpd4/ 、 https://lore.kernel.org/all/awsHEWzbu7h8Tysr@gpd4/
- Tejun Heo 回复（今天）: https://lore.kernel.org/all/47778dd04d0aeaabaa610e4ca6158b83@kernel.org/
- Andrea 最终确认（今天）: https://lore.kernel.org/all/awvha-MRPiK13P9j@gpd4/
