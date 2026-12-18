---
id: sched-20261202-008
date: '2026-12-02'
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
  summary: 4 补丁：switching_to() 决定 retained donor、SCX_OPS_ENQ_BLOCKED hierarchy 一致、删
    sched_proxy_block_task、selftest
  review_outcome: Peter/Tejun 评审收敛，Andrea 接受断言与 static key 待发 v2；今日 Tao Cui 给 Tested-by
upstream_commit: null
fixes_commit: be8be8acb268
merged_branch: null
merge_assessment:
  likelihood: medium
  blocking_issues:
  - v2 未发出（DEQUEUE_SAVE 断言、static key、去 pr_warn/sysfs）
  - 3/4、4/4 尚无维护者评审
  - behavior change（继承 retained donor）需双方确认
  - patch 4/4 counter 存在基线检测盲区
  next_action: Andrea 发 v2 并考虑修正 selftest 计数；Peter/Tejun 评审剩余补丁并表态收取
contribution_opportunities:
- kind: testing
  description: 在真实 sched_ext 调度器与 proxy exec 组合测试 PI boost/deboost、sub-sched 迁移与四种
    flag 组合
- kind: review
  description: 复核 DEQUEUE_SAVE 断言、switching_to 返回 false 的 block 路径与 selftest 检测点
- kind: discussion
  description: 就 behavior change 征询 BPF 调度器作者意见，跟进子调度器 flag 被忽略的用户态提示
generated_at: '2026-12-02T23:59:00+08:00'
source_email_count: 2
related_articles:
- sched-20261126-010
- sched-20261127-001
- sched-20261128-005
- sched-20261129-001
tags:
- proxy_execution
- sched_ext
title: 'sched: Let switching_to() decide whether to keep a retained proxy donor'
layout: article
---

## TL;DR

本文为增量更新，完整脉络见下。

- <a class="article-ref" href="/lkm/2026/11/26/sched-20261126-010-sched-proxy-handle-retained-donors-on-scheduling-class-trans.html">sched-20261126-010</a>：Andrea Righi 按 Peter Zijlstra 的方向发出 4 补丁系列（`sched_ext/for-7.5`）——让 `switching_to()` 返回是否保留 retained proxy donor，由 `sched_change_end()` 在不接受时直接 block 任务，覆盖所有进入 sched_ext 的类迁移（含 PI deboost）；把 `SCX_OPS_ENQ_BLOCKED` 变为整个 hierarchy 一致的设置，删掉 `scx_prepare_task_sched_change()`、`scx_block_proxy_donor()`、`SCX_RQ_PROXY_BLOCKING` 特例及 `sched_proxy_block_task()`；更新 selftest 校验 blocked donor 绝不未经准入被 enqueue。明确 behavior change；当日无 review。
- <a class="article-ref" href="/lkm/2026/11/27/sched-20261127-001-sched-let-switching-to-decide-whether-to-keep-a-retained-pro.html">sched-20261127-001</a>：Peter Zijlstra 对 1/4 整体「looks good」，但质疑是否应在 `DEQUEUE_SAVE` 未设置时加 assertion，并称会继续读后续补丁。
- <a class="article-ref" href="/lkm/2026/11/28/sched-20261128-005-sched-ext-make-scx-ops-enq-blocked-a-hierarchy-wide-setting.html">sched-20261128-005</a>：Tejun Heo 对 2/4 提设计疑问：root 设 flag 则子调度器必须同样设置，但 root 未设置时不应阻止仅 sub-sched 设置 flag 的加载（proxy execution 保持禁用即可）；认为可由 root 决定接纳 blocked donor，并把 `scx_allow_proxy_exec()` 改为 root sched 决定的 static key。
- <a class="article-ref" href="/lkm/2026/11/29/sched-20261129-001-sched-let-switching-to-decide-whether-to-keep-a-retained-pro.html">sched-20261129-001</a>：Andrea 接受 Peter 的 `WARN_ON_ONCE(!(ctx->flags & DEQUEUE_SAVE))` 建议；与 Tejun 收敛 2/4 层次规则——root 不设 flag 时子调度器设 flag 也可加载，不加 `pr_warn`、不加新 sysfs，`scx_allow_proxy_exec()` 改 root enable 时设置的 static key；待发 v2。
- sched-20261202（今天）：**Tao Cui 给出测试结果并给 patch 1/4 `Tested-by`**（QEMU x86_64、4 vCPU、`CONFIG_SCHED_PROXY_EXEC=y`、scx-proxy-donors，base `cb31a095aab1` vs head `4e05843dbb48`）：baseline 下 PI deboost hand-back 与 RT donor 在全量接管下切 SCHED_NORMAL 两场景都把 queued blocked donor 未经 `SCX_ENQ_BLOCKED` 交给 sched_ext；打系列后 donor 在 class entry 被 block，带 `SCX_OPS_ENQ_BLOCKED` 时每次都带 flag 进 `ops.enqueue()`；`enq_blocked` 四种组合全过且 `nr_unadmitted_enqueues` 恒 0。同时提示 patch 4/4 的 counter 在 baseline 也会读到 0（`SCX_TASK_QUEUED` early-out 使 `ops.enqueue()` 只在约 1/3 次被调用且那时 `is_blocked` 已清），不影响系列结论。

## 背景与问题

（承接 <a class="article-ref" href="/lkm/2026/11/26/sched-20261126-010-sched-proxy-handle-retained-donors-on-scheduling-class-trans.html">sched-20261126-010</a> … <a class="article-ref" href="/lkm/2026/11/29/sched-20261129-001-sched-let-switching-to-decide-whether-to-keep-a-retained-pro.html">sched-20261129-001</a>）Proxy execution 会把因 mutex 阻塞的 donor 保留在 runqueue 上。带 `SCX_OPS_ENQ_BLOCKED` 的 BPF 调度器允许在其拥有任务时接纳自行阻塞的 donor，但 sched_ext 当前并不被设计为接收别处保留后交入的 donor（无论是否设置 `SCX_OPS_ENQ_BLOCKED`）。系列动机来自两类遗漏路径：

- `rt_mutex_setprio()` 没有像 `__sched_setscheduler()`/root enable 那样的显式 hook：EXT 任务被 PI boost 到 RT/DL 后又在另一个 mutex 上阻塞，被 RT/DL 保留；boost 消失后被交回 sched_ext，成为 BPF 调度器从未接纳过的 queued blocked donor。
- `__sched_setscheduler()` 仅在请求 policy 为 `SCHED_EXT` 时调用 `scx_prepare_setscheduler()` 阻挡 retained donor；当 BPF 调度器接管全部任务（无 `SCX_OPS_SWITCH_PARTIAL`）时，把 RT/DL 任务切到 `SCHED_NORMAL`（`sched_setscheduler(2)` 或 sysrq-n）也会把它移入 EXT 而未阻挡 donor。

两种情况下，未声明 `SCX_OPS_ENQ_BLOCKED` 的 BPF 调度器会收到一个未携带 `SCX_ENQ_BLOCKED` 入队的 blocked donor，一旦被 pick，proxy execution 会在其未同意的情况下运行 mutex owner。系列让目标类通过 `switching_to()` 决定是否接受 retained proxy donor；任务在多个 BPF 调度器之间移动（sub-sched enable、rehome、punt）不改变 `sched_class`、`switching_to()` 不会运行，由 patch 2 的 hierarchy 规则覆盖。

## 技术方案

（承接 <a class="article-ref" href="/lkm/2026/11/26/sched-20261126-010-sched-proxy-handle-retained-donors-on-scheduling-class-trans.html">sched-20261126-010</a> 的 4 补丁设计，11-29 收敛后的最终语义）

- **1/4 `sched: Let switching_to() decide whether to keep a retained proxy donor`**：`switching_to()` 改返回 bool 表示该类是否接受 retained proxy donor；`sched_change_end()` 在「不接受」时直接 block 该任务而不是入队（`sched_change_begin()` 已从旧类 dequeued，走「不再次 dequeue 的 block」路径，必要时把 donor 角色交回 `rq->curr`、记账睡眠并清 `p->on_rq`）；`switching_to_scx()` 除非 BPF 调度器准入（`SCX_OPS_ENQ_BLOCKED`）否则拒绝 retained donor，覆盖所有进入 sched_ext 的类迁移（含 PI deboost、`__sched_setscheduler()`、root enable），删除显式 hook 与 root enable 路径的 `DEQUEUE_NOCLOCK`。计划在 `sched_change_block_task()` 顶部加 `WARN_ON_ONCE(!(ctx->flags & DEQUEUE_SAVE));`（否则 `sched_info_dequeue()`/`psi_dequeue()` 会跑两次）。
- **2/4 `sched_ext: Make SCX_OPS_ENQ_BLOCKED a hierarchy-wide setting`**（`Suggested-by: Peter Zijlstra`）：BPF 调度器间移动任务（sub-sched enable、rehome、punt）不切换调度类，`switching_to()` 不会运行；让整个 hierarchy 的 `SCX_OPS_ENQ_BLOCKED` 一致并删除 `scx_prepare_task_sched_change()`、`scx_block_proxy_donor()`、`SCX_RQ_PROXY_BLOCKING` 特例，更新 `scx_qmap -X` 帮助与 autogen enum 头。最终规则：① root 设 flag 时子调度器也必须设，否则拒绝加载；② root 未设而子调度器设时接受加载但该子调度器永远看不到 `SCX_ENQ_BLOCKED`（不加 `pr_warn()`、不新增 sysfs）；③ `scx_allow_proxy_exec()` 改为 root enable 时设置的 static key。
- **3/4 `sched: Remove sched_proxy_block_task()`**（`Suggested-by: Peter Zijlstra`）：sched_ext 是唯一用户，现改依赖 `switching_to()`，删除该函数与声明。
- **4/4 `selftests/sched_ext: Check that blocked donors are never enqueued unadmitted`**：`enq_blocked` 增 `nr_unadmitted_enqueues` 计数，若 `ops.enqueue()` 看到 retained donor 未带 `SCX_ENQ_BLOCKED`（且非 `SCX_ENQ_WAKEUP`）就计数；断言整个运行期（含 root enable 的 `switching_to_scx()` 迁移）计数为 0。
- Behavior change：带 `SCX_OPS_ENQ_BLOCKED` 的 BPF 调度器进类时改为**继承** retained donor（queued donor 会在调度器不 bypass 时以 `SCX_ENQ_BLOCKED` 进 `ops.enqueue()`；当前 donor 像其它进入 sched_ext 的运行任务一样继续运行、下次入队时拿 `SCX_ENQ_BLOCKED`），并同步更新 `enq_blocked` selftest。Git 树：`git://git.kernel.org/pub/scm/linux/kernel/git/arighi/linux.git`。

## 版本演进与当前进展

*current_version: v1（2026-11-26，`<20261126111649.208476-2-arighi@nvidia.com>`，4 补丁系列）*。

- 11-13：Tao Cui 提出进入路径契约问题，Peter NAK 显式 hook、提议 `switching_to()` 返回 bool；Andrea 接手。11-22：Peng Huang 补 `rt_mutex_setprio()` 显式 hook（`Fixes: be8be8acb268`）。
- v1（11-26）：4 补丁发出（<a class="article-ref" href="/lkm/2026/11/26/sched-20261126-010-sched-proxy-handle-retained-donors-on-scheduling-class-trans.html">sched-20261126-010</a>）；11-27 Peter 正面评审 1/4 并提 `DEQUEUE_SAVE` assertion；11-28 Tejun 对 2/4 提疑问与 static key 建议；11-29 Andrea 接受断言、收敛 2/4 规则并确认 static key，待发 v2（<a class="article-ref" href="/lkm/2026/11/29/sched-20261129-001-sched-let-switching-to-decide-whether-to-keep-a-retained-pro.html">sched-20261129-001</a>）。
- 2026-12-02（今天）：Tao Cui 在 QEMU 上测试系列（base `cb31a095aab1` vs head `4e05843dbb48`），给 patch 1/4 `Tested-by`，并指出 patch 4/4 计数器的局限（见效果评估）。尚 sched 维护者对本轮测试的新回复。

## Maintainer 意见与讨论焦点

- **Peter Zijlstra（sched 维护者）**：此前对 1/4 整体认可（「Other than that, this looks good. Let me go read the next patches.」），要求/询问是否断言 `DEQUEUE_SAVE` 已设置；Andrea 已接受并承诺加 `WARN_ON_ONCE`。对 2/4–4/4 的评审本日缓存未见更新。
- **Tejun Heo（sched_ext 维护者）**：对 2/4 明确「On a sub-sched, the flag indicates that the sched supports blocked donors. Whether the feature is enabled is determined by the root」，不需要 `pr_warn()` 或新 sysfs，`scx_allow_proxy_exec()` 收束为 root enable 时设置的 static key；root 设 flag 而子调度器无 flag 仍拒绝加载。
- **Andrea Righi（作者）**：接受 `DEQUEUE_SAVE` assertion，放弃 `pr_warn`/sysfs 提案，确认单向失败规则与 static key 方案。
- **Tao Cui（测试者）**：给出两场景实测与 `Tested-by`；指出 4/4 counter 在 baseline 也读 0 的原因并说明不影响结论。
- 无 NAK；1/4 与 2/4 分歧已收敛，3/4、4/4 仍待维护者评审，behavior change 仍需 sched_ext 与 proxy-exec 双方确认。

## 合入评估

*likelihood=medium*。1/4 获 Peter 正面评价并满足其唯一要求，2/4 规则与实现取舍已和 Tejun 对齐，今日新增 Tao Cui 的 `Tested-by` 与场景验证；但 v2 尚未发出，3/4、4/4 仍无维护者评审，且 patch 4/4 selftest counter 的检测盲区被指出（虽不影响当前结论，但后续依赖它防回归时需修正）。*blocking_issues*：① v2 未发出（`DEQUEUE_SAVE` 断言、static key、去 `pr_warn`/sysfs）；② 3/4、4/4 尚无评审；③ behavior change（继承 retained donor）需双方确认；④ patch 4/4 counter 无法在 baseline 区分回归，需考虑更可靠的检测方式。*next_action*：Andrea 发 v2（可修正 selftest 计数逻辑）；Peter/Tejun 评审剩余补丁并给出收取表态。

## 效果评估

Tao Cui 的实测（QEMU x86_64，4 vCPU，`CONFIG_SCHED_PROXY_EXEC=y`，加载 scx-proxy-donors，base `cb31a095aab1` vs head `4e05843dbb48`）：

- 基线：PI deboost hand-back（donor 被 PI boost 到 RT、在 boost 期间阻塞于第二个 kernel mutex、waiter 超时）与 RT donor 在全量接管下切 `SCHED_NORMAL` 两场景，均把 queued blocked donor 未经 `SCX_ENQ_BLOCKED` 交给 sched_ext。
- 打系列后：donor 在 class entry 被 block；带 `SCX_OPS_ENQ_BLOCKED` 时每次都以 `SCX_ENQ_BLOCKED` 进 `ops.enqueue()`；`enq_blocked` 四种组合全过且 `nr_unadmitted_enqueues` 恒 0；其余 sched_ext 测试除 `dsp_local_on`（其 initramfs 中 libbpf 找不到 kernel config，与系列无关）外全过。
- 不足：patch 4/4 的计数器在 baseline 上也只会在少数情况下观测到（baseline 上 `ops.enqueue()` 对 PI-deboosted donor 仅约 1/3 次被调用：donor 在 RT excursion 期间保持 `SCX_TASK_QUEUED`，`enqueue_task_scx()` 走 early-out；少数进入 `ops.enqueue()` 时 `is_blocked` 已被清），因此该 counter 单独无法检测 deboost 回归；但测试中的 donor state checks 仍能验证进入路径，不影响系列结论。

## 我可以参与的点

- **testing**：在真实 sched_ext 调度器（scx_qmap 等）与 proxy execution 组合下复跑 PI boost/deboost、sub-sched enable/rehome/punt、root 有/无 `SCX_OPS_ENQ_BLOCKED` 与子有/无 flag 的四种组合，验证加载规则、`SCX_ENQ_BLOCKED` 入队与 behavior change。
- **review**：复核 `sched_change_block_task()` 的 `DEQUEUE_SAVE` 断言与 `switching_to()` 返回 false 的 block 路径（`p->pi_lock` 并发、donor 角色交还），以及 patch 4/4 能否改用不被 `SCX_TASK_QUEUED` early-out 掩盖的检测点（如记录 `switching_to_scx()`/block 路径）。
- **discussion**：就 behavior change 征询 BPF 调度器作者与 proxy-futex 相关工作意见；跟进是否需要在用户态 loader 侧提示子调度器 flag 被 root 忽略。

## 参考链接

- 1/4 补丁: https://lore.kernel.org/all/20261126111649.208476-2-arighi@nvidia.com/
- 2/4 补丁: https://lore.kernel.org/all/20261126111649.208476-3-arighi@nvidia.com/
- 3/4 补丁: https://lore.kernel.org/all/20261126111649.208476-4-arighi@nvidia.com/
- 4/4 补丁: https://lore.kernel.org/all/20261126111649.208476-5-arighi@nvidia.com/
- 系列 cover: https://lore.kernel.org/all/20261126111649.208476-1-arighi@nvidia.com/
- Peter Zijlstra 评审: https://lore.kernel.org/all/20261126160128.GL49833@noisy.programming.kicks-ass.net/
- Tejun Heo 对 2/4 的质疑: https://lore.kernel.org/all/0e09857f3adcb5a83711458cd7d1b6f9@kernel.org/
- Andrea 回应 Peter: https://lore.kernel.org/all/awsEWrroU0QGiyjD@gpd4/
- Andrea 回应 Tejun: https://lore.kernel.org/all/awsDxUgf18EsXz9J@gpd4/
- Tejun Heo 回复: https://lore.kernel.org/all/47778dd04d0aeaabaa610e4ca6158b83@kernel.org/
- Andrea 最终确认: https://lore.kernel.org/all/awvha-MRPiK13P9j@gpd4/
- Tao Cui Tested-by（patch 1/4）: https://lore.kernel.org/all/f9868976-cf57-446f-8ba8-3c8ff6ae1cae@linux.dev/
- Tao Cui 对 patch 4/4 的说明: https://lore.kernel.org/all/4b0a4f64-2bf1-4ed8-9bf3-55f7d6da69c5@linux.dev/
