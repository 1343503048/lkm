---
id: sched-20261217-013
date: '2026-12-17'
subject: 'sched_ext: Fix proxy donor blocking on class switches'
subsystem: sched
type: fix
status: under_review
severity: medium
thread_root_msgid: <cover.1797477291.git.penghuang@google.com>
lore_url: https://lore.kernel.org/all/cover.1797477291.git.penghuang@google.com/
authors:
- Peng Huang
maintainers_involved:
- Andrea Righi
current_version: v2
patch_series:
- version: v1
  msgid: <20261122042605.2996910-1-penghuang@google.com>
  date: '2026-11-22'
  summary: 在 rt_mutex_setprio() 切向 ext 类前经 scx_prepare_class_switch() 阻断 retained
    proxy donor
  review_outcome: 无 review；历史同路径曾被 Peter NAK
- version: v2
  msgid: <cover.1797477291.git.penghuang@google.com>
  date: '2026-12-17'
  summary: 3 补丁：guard proxy_reset_donor 对 p==rq->curr；把 DL donor blocking 推迟进 sched_change_begin()
    修 total_bw 泄漏；用 scx_prepare_class_switch() 覆盖全部切向 ext_sched_class 的路径
  review_outcome: Andrea Righi 指出与 switching_to() 系列重叠，多数补丁将被取代；建议另发 SCHED_FLAG_KEEP_PARAMS
    独立 fix
upstream_commit: null
fixes_commit: be8be8acb268
merged_branch: null
merge_assessment:
  likelihood: low
  blocking_issues:
  - 与 sched_ext 维护者 Andrea 的 switching_to() 系列重叠，patch 1/3 多数会被取代或无法应用
  - SCHED_FLAG_KEEP_PARAMS 的 spurious callback 应拆为独立 core fix
  - 缺 Peter/Tejun 对 v2 的直接表态，作者尚未回复 Andrea
  next_action: 作者回应 Andrea 并决定是否撤回/缩减系列；单独发 SCHED_FLAG_KEEP_PARAMS fix；在 switching_to()
    系列上验证两个 latent bug
contribution_opportunities:
- kind: testing
  description: 构造 retained SCHED_DEADLINE donor 0-lag 后切换类的场景，验证 total_bw 泄漏并在 switching_to()
    系列与 v2 上对照
- kind: review
  description: 评估 dequeue_dl_entity 的 DEQUEUE_CLASS+DEQUEUE_SLEEP 改动与 SCHED_FLAG_KEEP_PARAMS
    独立 fix 的形态
- kind: discussion
  description: 推动明确 switching_to() 与 core hook 方案分工，让作者决定撤回/拆分并促使 Peter/Tejun 表态
generated_at: '2026-12-17T23:59:00+08:00'
source_email_count: 5
related_articles:
- sched-20261122-007
tags:
- sched_ext
- proxy_execution
- deadline
title: 'sched_ext: Fix proxy donor blocking on class switches'
layout: article
---

## TL;DR
本文为增量更新，完整脉络见下。

- <a class="article-ref" href="/lkm/2026/11/22/sched-20261122-007-sched-ext-block-donor-on-rt-mutex-setprio-switch-to-scx.html">sched-20261122-007</a>：Peng Huang 补 sched_ext 代理 donor 清理的一处遗漏：`scx_prepare_setscheduler()` 和 `scx_root_enable_workfn()` 都会在进入 sched_ext 前阻断 retained proxy donor，但 `rt_mutex_setprio()` 在 PI deboost 把受阻 RT/DL donor 交回 `ext_sched_class` 时漏掉了这一步。修复把 `scx_block_proxy_donor()` 经 `scx_prepare_class_switch()` 暴露，并在 `rt_mutex_setprio()` 切向 ext 类时调用（`Fixes: be8be8acb268`）。当日无 review；历史上同路径曾被 Peter Zijlstra NAK（反对在 `rt_mutex_setprio()` 撒钩子），本补丁是否会被接受待观察。
- <a class="article-ref" href="/lkm/2026/12/17/sched-20261217-013-sched-ext-fix-proxy-donor-blocking-on-class-switches.html">sched-20261217-013</a>（今天）：**v2 发出（3 补丁）**——新增 patch 1（`sched_proxy_block_task()` 在 `p == rq->curr` 时不要 `proxy_reset_donor()`，避免 `WARN_ON_ONCE(rq->donor == rq->curr)`）、patch 2（把 retained SCHED_DEADLINE proxy donor 的 blocking 推迟进 `sched_change_begin()`，避免 `dequeue_dl_entity(DEQUEUE_SLEEP)` 过早清 `p->on_rq` 导致 `switched_from_dl()` 漏掉 `task_non_contending(..., false)`、永久泄漏 `dl_b->total_bw`）；patch 3 用 `scx_prepare_class_switch()` 替换 `scx_prepare_setscheduler()` 并覆盖 `__sched_setscheduler()`/`rt_mutex_setprio()` 的全部类切换路径。**Andrea Righi 回复指出该系列与自己基于 `switching_to()` 的系列重叠**（Peter 明确不希望在 core 加更多类入口钩子、建议让 incoming class 通过 `switching_to()` 决定）：patch 1 的 bug 真实但 Andrea 的方案已在 `sched_change_block_task()` 处理且会删除 `sched_proxy_block_task()`；patch 2 在 `sched_change_end()` 统一 block 后不需要 DEQUEUE_SLEEP 特例；patch 3 被 `switching_to()` 取代；另指出 `SCHED_FLAG_KEEP_PARAMS` 的同路径核心 bug，建议作者单独发 fix。作者当日未回复。

## 背景与问题
sched_ext 既有约定是不把 blocked task 未经 sched_ext 准入就跨调度类携带。commit `be8be8acb268`（"sched_ext: Block proxy donors before taking control"）在进入 sched_ext 前阻断 retained proxy donors，但仍有两处进入 `ext_sched_class` 的类切换路径遗漏：

1. `rt_mutex_setprio()` 在 PI deboost 把 retained RT/DL proxy donor 交回 `ext_sched_class` 时未阻断；
2. `__sched_setscheduler()` 调用的 `scx_prepare_setscheduler()` 检查 `policy == SCHED_EXT` 而非 `next_class == &ext_sched_class`：在 `scx_switched_all()` 下，把 blocked RT/DL donor 切到 `SCHED_NORMAL`/`SCHED_BATCH`/`SCHED_IDLE` 会进入 `ext_sched_class` 却未阻断；反过来给 PI-boosted RT/DL donor 设置 `SCHED_EXT` 时 `next_class` 仍是 RT/DL 却被误阻断。

在修这些路径时又暴露出两个潜在问题（v2 patch 1、2）：

- `sched_proxy_block_task()` 在 `p == rq->curr` 时（如 `__schedule()` 中 `try_to_block_task()` 置 `p->is_blocked = 1` 后 `pick_next_task()` 放弃 rq lock 的窗口）会调用 `proxy_reset_donor()` 并命中 `WARN_ON_ONCE(rq->donor == rq->curr)`；
- retained SCHED_DEADLINE proxy donor 切换类时，若先调用 `sched_proxy_block_task()` 再进入 `sched_change_begin()`，`dequeue_dl_entity(DEQUEUE_SLEEP)` 会调用 `task_non_contending(&p->dl, true)` 并清掉 `p->on_rq`；如果 donor 的 0-lag point 已过、`inactive_timer` 未装载，随后 `switched_from_dl()` 因 `!task_on_rq_queued(p)` 跳过 `task_non_contending(&p->dl, false)`，于是 `dl_b->total_bw` 永久泄漏、非 deadline 任务残留陈旧 `p->dl` 参数。

## 技术方案
**v1（<a class="article-ref" href="/lkm/2026/11/22/sched-20261122-007-sched-ext-block-donor-on-rt-mutex-setprio-switch-to-scx.html">sched-20261122-007</a>）**：在 ext.h 中通过 `scx_prepare_class_switch()` 暴露 `scx_block_proxy_donor()`，并在 `rt_mutex_setprio()` 中切换到 `ext_sched_class` 之前（`sched_change` 之前）调用；因 `rt_mutex_setprio()` 已更新 `rq->clock`，直接调 `scx_block_proxy_donor()` 与 `scx_prepare_setscheduler()` 对齐；补 `lockdep_assert_held(&p->pi_lock)` / `lockdep_assert_rq_held(rq)`。

**v2（今天，3 补丁 +112/−31，base `c65f28c86c4b` on sched_ext/for-7.4-fixes）**：

- **1/3 `sched/proxy: Don't reset donor when blocking current task`**（`Fixes: 57c75e3ae38c`）：`sched_proxy_block_task()` 中把 `if (task_current_donor(rq, p))` 改为 `if (task_current_donor(rq, p) && !task_current(rq, p))`，只有 `p` 为别的 `rq->curr` 代理时才 `proxy_reset_donor()`；`p == rq->curr` 时由 `block_task()` 像普通睡眠一样离队。
- **2/3 `sched/proxy: Defer DL donor blocking into sched_change_begin()`**（`Fixes: 57c75e3ae38c`）：新增 `sched_proxy_block_class_switch()`，对 `dl_sched_class` donor 返回 `DEQUEUE_SLEEP`，使 `sched_change_begin()` 以 `DEQUEUE_CLASS` + `DEQUEUE_SLEEP` dequeue、在 `p->on_rq` 仍置位时跑 `put_prev_task()` 与 `switched_from_dl()`，随后 `__block_task()` 抑制 re-enqueue；同时更新 `dequeue_dl_entity()` 在 `DEQUEUE_CLASS`+`DEQUEUE_SLEEP` 时释放 rq 带宽并把 `task_non_contending()` 推迟到 `switched_from_dl()`；把 `dequeue_block_task()` 重构出 `__dequeue_block_task(..., int flags)`。
- **3/3 `sched_ext: Block proxy donor on all class switches to SCX`**（`Fixes: be8be8acb268`）：用 `scx_prepare_class_switch()` 替换 `scx_prepare_setscheduler()`（删除 ext.c 原函数），以 `prev_class != next_class && next_class == &ext_sched_class` 为条件，在 `rt_mutex_setprio()` 的 `prev_class != next_class` 分支及 `__sched_setscheduler()` 的 `!(sched_flags & SCHED_FLAG_KEEP_PARAMS) && prev_class != next_class` 分支调用，返回额外 `DEQUEUE_*` flag 给 `sched_change_begin()`。
- **变更说明（v2）**：新增 patch 1、patch 2；用 `scx_prepare_class_switch()` 替换 `scx_prepare_setscheduler()` 并修复 `scx_switched_all()` 缺口、PI-boosted `SCHED_EXT` false positive、未保护的 `SCHED_FLAG_KEEP_PARAMS` 路径；rebase 到 `sched_ext/for-7.4-fixes`（`c65f28c86c4b`）。作者披露使用 Gemini 辅助 review/识别边界情况/起草部分补丁，所有改动已人工验证并承担责任。

**Andrea Righi 今日提出的替代方向（对照评审）**：基于 Peter 在 Tao Cui 报告线程中的意见（不希望在 core 加更多类入口钩子，建议由 incoming class 的 `switching_to()` 决定），Andrea 已发系列 `20261126111649.208476-1-arighi@nvidia.com`：`switching_to()` 返回该类是否接受 retained donor，`sched_change_end()` 在不接受时阻断任务——覆盖 setscheduler、PI deboost、`scx_switched_all()`、root enable 所有进入 sched_ext 的路径且 core.c/syscalls.c 无 scx 专用代码，`sched_proxy_block_task()` 整体删除。Andrea 逐项评价：1/3 的 `curr == donor` 问题真实，但他的 `sched_change_block_task()` 已在 `p == rq->curr` 时按 prev 阻塞处理、仅在 `rq->curr != p` 时归还 donor，且 `sched_proxy_block_task()` 删除后本补丁无法应用；2/3 在 `sched_change_end()` block 后用常规 `DEQUEUE_SAVE | DEQUEUE_CLASS` 路径 dequeue DL donor，`switched_from_dl()` 仍能看到 queued 并释放带宽，不需要 DEQUEUE_SLEEP 特例，`dequeue_dl_entity()` 无需改动（若有 total_bw 泄漏 reproducer 可在他的系列上验证）；3/3 被 `switching_to()` 取代。Andrea 还指出 `SCHED_FLAG_KEEP_PARAMS` 下 `__sched_setscheduler()` 即使类不变也置 `DEQUEUE_CLASS`，会触发多余的 `switching_from()`/`switched_from()`/`switched_to()` 回调，建议 Peng 作为独立 core fix 发送。

## 版本演进与当前进展
*current_version: v2（2026-12-17，`<cover.1797477291.git.penghuang@google.com>`，3 补丁）*。

- v1（2026-11-22，`<20261122042605.2996910-1-penghuang@google.com>`，单补丁）：`rt_mutex_setprio()` 切向 ext 类前经 `scx_prepare_class_switch()` 阻断 retained donor；无 review（<a class="article-ref" href="/lkm/2026/11/22/sched-20261122-007-sched-ext-block-donor-on-rt-mutex-setprio-switch-to-scx.html">sched-20261122-007</a>）。
- v2（今天）：3 补丁，新增 patch 1/2 并改写 patch 3，补 `Fixes:` 与完整 cover；当日 Andrea Righi 给出详细对照 review，指出与 `switching_to()` 系列重叠、多数补丁将被取代。
- 作者尚未回复 Andrea；无 v3。

## Maintainer 意见与讨论焦点
- **Andrea Righi（sched_ext 维护者）**：今日长篇回复（`<ayOTyR-jZ0G1RyCP@gpd4>`）既确认了 patch 1 发现的 `curr == donor` 真实 bug（感谢作者），也明确指出设计方向冲突：Peter 已对 Tao Cui 同路径补丁表态「不想要 core 里更多类入口钩子」，其 `switching_to()` 系列会删除 `sched_proxy_block_task()`；因此本 v2 的 patch 1/3/2 多数不再需要或无法应用；建议把 `SCHED_FLAG_KEEP_PARAMS` 的 spurious callback 作为独立 core fix 发 sched 列表；并表示自己将很快发 v2（回应 Peter 与 Tejun 的反馈）。
- **Tao Cui（此前报告者）**：其 11-12 的补丁（解决同一 `rt_mutex_setprio()` 遗漏）被 Peter Zijlstra NAK（见 Andrea 引用的链接），引发 `switching_to()` 方向。
- **Peter Zijlstra（sched 维护者）**：今日未直接发信；其「让 incoming class 决定」的意见由 Andrea 复述并给出原帖链接。
- **作者 Peng Huang**：今日发 v2 后尚未回应 Andrea 的对照意见。
- 分歧明确：Peng 倾向在 core/类切换点集中 hook 修正；Andrea/Peter 倾向 `switching_to()` 契约由目标调度类决定，二者在 patch 1/2/3 上功能重叠且互斥。

## 合入评估
*likelihood=low*。v2 修正了两个真实 latent bug 并补齐 `scx_switched_all()` 等类切换缺口，但 sched_ext 维护者 Andrea 已明确表示其 `switching_to()` 系列是 Peter 认可的方向、本系列多数补丁会被取代/无法应用；且作者尚未回应。*blocking_issues*：① 与 Andrea 的 `switching_to()` 系列重叠，需决定是放弃本系列转而在该系列验证 patch 1/2 的 bug；② `SCHED_FLAG_KEEP_PARAMS` 问题应拆成独立 core fix；③ 无 Peter/Tejun 对 v2 的直接表态。*next_action*：作者回应 Andrea——确认是否撤回/缩减本系列，并把 `SCHED_FLAG_KEEP_PARAMS` 单独发 fix；在 Andrea 的系列上验证 total_bw 泄漏与 curr==donor 场景。

## 效果评估
无性能数据。v2 属正确性修复与防御性检查：patch 1 以代码路径说明 `WARN_ON_ONCE(rq->donor == rq->curr)` 触发窗口（`balance_dl()`、`balance_rt()`、`dispatch_core_pick()` 放 rq lock）；patch 2 说明 `dl_b->total_bw` 永久泄漏与残留 `p->dl` 参数的条件；patch 3 列表覆盖 `scx_switched_all()`、PI-boosted `SCHED_EXT`、`SCHED_FLAG_KEEP_PARAMS` 三类路径。未附复现数据；Andrea 请作者提供 total_bw 泄漏 reproducer 以便在他的系列上验证。

## 我可以参与的点
- **testing**：构造 retained SCHED_DEADLINE proxy donor 在 0-lag 之后切换类的场景，验证 `dl_b->total_bw` 是否泄漏、并在 Andrea 的 `switching_to()` 系列与 Peng v2 上对照测试。
- **review**：评估 `dequeue_dl_entity()` 的 `DEQUEUE_CLASS`+`DEQUEUE_SLEEP` 改动与 `sched_change_begin()` 顺序；确认 `SCHED_FLAG_KEEP_PARAMS` 独立 fix 的最小补丁形态。
- **discussion**：协助明确 `switching_to()` 方案与 core hook 方案的分工，推动作者决定撤回/拆分并让 Peter/Tejun 给出最终取舍。

## 参考链接
- v2 cover（今天）: https://lore.kernel.org/all/cover.1797477291.git.penghuang@google.com/
- v2 patch 1/3: https://lore.kernel.org/all/f3118be4892e7aafe2865fb30af7a5b408add480.1797477291.git.penghuang@google.com/
- v2 patch 2/3: https://lore.kernel.org/all/0b41e4443811f962ecd1b81d96677d53b7a56233.1797477291.git.penghuang@google.com/
- v2 patch 3/3: https://lore.kernel.org/all/751621ad76de0774f2876bf86058cb4399757387.1797477291.git.penghuang@google.com/
- Andrea Righi 对照 review（今天）: https://lore.kernel.org/all/ayOTyR-jZ0G1RyCP@gpd4/
- v1 补丁: https://lore.kernel.org/all/20261122042605.2996910-1-penghuang@google.com/
- Andrea 的 switching_to() 系列: https://lore.kernel.org/all/20261126111649.208476-1-arighi@nvidia.com/
- Tao Cui 原报告: https://lore.kernel.org/all/20261112144935.583937-3-cui.tao@linux.dev/
- tip-bot commit: 未获取到
- stable backport: 未获取到
