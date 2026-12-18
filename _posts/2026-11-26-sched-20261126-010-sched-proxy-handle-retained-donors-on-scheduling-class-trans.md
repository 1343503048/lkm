---
id: sched-20261126-010
date: '2026-11-26'
subject: 'sched/proxy: Handle retained donors on scheduling class transitions'
subsystem: sched
type: fix
status: under_review
severity: medium
thread_root_msgid: <20261126111649.208476-1-arighi@nvidia.com>
lore_url: https://lore.kernel.org/all/20261126111649.208476-1-arighi@nvidia.com/
authors:
- Andrea Righi
maintainers_involved: []
current_version: v1
patch_series:
- version: v1
  msgid: <20261126111649.208476-1-arighi@nvidia.com>
  date: '2026-11-26'
  summary: 4 补丁：switching_to() 返回是否保留 retained donor；SCX_OPS_ENQ_BLOCKED hierarchy
    一致；删 sched_proxy_block_task() 与各显式 hook；扩展 enq_blocked selftest
  review_outcome: v1 刚发出，暂无回复
upstream_commit: null
fixes_commit: be8be8acb268
merged_branch: null
merge_assessment:
  likelihood: medium
  blocking_issues:
  - v1 刚发出，尚无任何 review
  - behavior change（SCX_OPS_ENQ_BLOCKED 调度器继承 retained donor）需维护者确认
  - switching_to() 返回 bool 波及所有调度类
  next_action: 维护者评审 1-4（尤其 sched_change_end() block 路径与 hierarchy 约束），作者据反馈发 v2
contribution_opportunities:
- kind: review
  description: 审阅 switching_to() 返回 false 时『不再次 dequeue 的 block』路径与 pi_lock 并发保证
- kind: testing
  description: 在 proxy-exec + sched_ext 下跑 enq_blocked selftest 及 rt_mutex_setprio()
    boost/deboost 复现
- kind: testing
  description: 验证 sub-scheduler 与 root 的 SCX_OPS_ENQ_BLOCKED 不一致时加载失败、现有调度器不受影响
- kind: discussion
  description: 就继承 vs 阻断 retained donor 的行为变化征询 BPF 调度器作者意见
generated_at: '2026-11-26T23:55:00+08:00'
source_email_count: 5
related_articles:
- sched-20261113-015
- sched-20261122-007
tags:
- sched_ext
- proxy_execution
title: 'sched/proxy: Handle retained donors on scheduling class transitions'
layout: article
---

## TL;DR

本文为增量更新，完整脉络见下。

- <a class="article-ref" href="/lkm/2026/11/13/sched-20261113-015-sched-ext-block-a-retained-donor-before-pi-deboost-routes-it.html">sched-20261113-015</a>：Tao Cui 的两补丁尝试修复 sched_ext「进入路径契约」破坏（`rt_mutex_setprio()` 是唯一不先 `sched_proxy_block_task()` 就进入 sched_ext 的路径，PI deboost 会把 ext 任务以「queued+blocked」非法状态交回 BPF 调度器）；Peter Zijlstra 对这类「到处撒 hook」的做法明确 NAK（「sprinkling magic hooks... So no」），提议让 `switching_to()` 回调返回 bool 表示新类是否接受 blocked 任务（并给出 `sched_change_end()` 示意 diff）；Andrea Righi 同意该方向并接手梳理 ext 边缘 case，bpf-ci bot 提出三点疑虑。
- <a class="article-ref" href="/lkm/2026/11/22/sched-20261122-007-sched-ext-block-donor-on-rt-mutex-setprio-switch-to-scx.html">sched-20261122-007</a>：Peng Huang 补了其中一处遗漏——在 `rt_mutex_setprio()` 切向 ext 类时调 `scx_block_proxy_donor()`（`Fixes: be8be8acb268`），仍是显式 hook 路线。
- sched-20261126（今天）：**Andrea Righi 按 Peter 的方向发出 4 补丁系列（`sched_ext/for-7.5`）**——让 `switching_to()` 返回是否保留 retained proxy donor，由 `sched_change_end()` 在不接受时直接 block 任务，覆盖所有进入 sched_ext 的类迁移（含 PI deboost）；把 `SCX_OPS_ENQ_BLOCKED` 变为整个 hierarchy 一致的设置（sub-scheduler 必须与 root 匹配否则加载失败），从而删掉 `scx_prepare_task_sched_change()`、`scx_block_proxy_donor()`、`SCX_RQ_PROXY_BLOCKING` 特例以及 `sched_proxy_block_task()`；并更新 selftest 校验「blocked donor 绝不会未经准入被 enqueue」。明确标记 behavior change：带 `SCX_OPS_ENQ_BLOCKED` 的 BPF 调度器在进类时会继承 retained donor，而不是让它被 block。当日无 review。

## 背景与问题

（承接 <a class="article-ref" href="/lkm/2026/11/13/sched-20261113-015-sched-ext-block-a-retained-donor-before-pi-deboost-routes-it.html">sched-20261113-015</a> / <a class="article-ref" href="/lkm/2026/11/22/sched-20261122-007-sched-ext-block-donor-on-rt-mutex-setprio-switch-to-scx.html">sched-20261122-007</a>）proxy execution 会把 mutex-blocked 的 donor 留在 runqueue 上。带 `SCX_OPS_ENQ_BLOCKED` 的 BPF 调度器会接纳「在它持有期间阻塞」的 donor，但 sched_ext 并没有设计成接收在别处被 retained 的 donor——无论 `SCX_OPS_ENQ_BLOCKED` 如何设置。为此现有实现用显式 hook 在进入 sched_ext 的入口前阻断 retained donor（`__sched_setscheduler()` 的 `scx_prepare_setscheduler()` 仅在请求策略为 `SCHED_EXT` 时阻断；root enable 路径 `scx_root_enable_workfn()` 也有一处；Peng 11-22 又补了 `rt_mutex_setprio()`）。

这些 hook 覆盖不全：Tao Cui 报告（cover 引用 [1]）`rt_mutex_setprio()` 没有 hook——一个 EXT 任务被 PI boost 进 RT/DL、在 boost 期间阻塞在第二把 mutex 上，此后被 RT/DL retained，deboost 时作为「queued blocked donor」交回 sched_ext，而 BPF 调度器从未准入它；`__sched_setscheduler()` 的 hook 只在请求策略为 `SCHED_EXT` 时触发，当 BPF 调度器接管全部任务（无 `SCX_OPS_SWITCH_PARTIAL`）时，把 RT/DL 任务切到 `SCHED_NORMAL`（如 `sched_setscheduler(2)` 或 sysrq-n）同样把它移进 EXT 而不阻断 donor。两种情形下，未设 `SCX_OPS_ENQ_BLOCKED` 的 BPF 调度器收到一个从未准入的 queued blocked donor：donor 未带 `SCX_ENQ_BLOCKED` 被入队，一旦被 pick，proxy execution 就会替它运行 mutex owner，而 BPF 调度器已明确选择不这么做。Peter 在 11-13 的 NAK 意见是：不要加更多 hook，让进入的类自己决定。

## 技术方案

4 补丁（`sched_ext/for-7.5`）：

- **1/4 `sched: Let switching_to() decide whether to keep a retained proxy donor`**（`Fixes: be8be8acb268`）：
  - `switching_to()` 改返回 bool，表示该类是否接受 retained proxy donor；`sched_change_end()` 在「不接受」时直接 block 该任务而不是入队——`sched_change_begin()` 已把它从旧类 dequeued，因此要走「不再次 dequeue 的 block」路径：必要时把 donor 角色交回 `rq->curr`、记账这次睡眠并清 `p->on_rq`（调用者持 `p->pi_lock`，任务不会被唤醒/迁移）。
  - `switching_to_scx()` 除非 BPF 调度器准入（`SCX_OPS_ENQ_BLOCKED`），否则拒绝 retained donor——这覆盖所有进入 sched_ext 的类迁移（含 PI deboost、`__sched_setscheduler()`、root enable），于是显式 hook 可以删除；root enable 路径顺带去掉 `DEQUEUE_NOCLOCK`（原先由 hook 更新 rq clock）。
  - Behavior change：带 `SCX_OPS_ENQ_BLOCKED` 的 BPF 调度器在进类时改为**继承** retained donor（queued donor 会在调度器不 bypass 时以 `SCX_ENQ_BLOCKED` 进 `ops.enqueue()`；当前 donor 像其它进入 sched_ext 的运行任务一样继续运行、下次入队时拿到 `SCX_ENQ_BLOCKED`），并同步更新 `enq_blocked` selftest。
- **2/4 `sched_ext: Make SCX_OPS_ENQ_BLOCKED a hierarchy-wide setting`**（`Suggested-by: Peter Zijlstra`）：在 BPF 调度器之间移动任务（sub-sched enable、rehome、punt）不切换调度类，`switching_to()` 不会运行；与其保留单独 hook，不如让整个 hierarchy 的 `SCX_OPS_ENQ_BLOCKED` 一致——sub-scheduler 必须与 root 相同否则加载失败。于是 `scx_prepare_task_sched_change()` 及其 `DEQUEUE_NOCLOCK` 需求、`scx_block_proxy_donor()`、`put_prev_task_scx()` 里的 `SCX_RQ_PROXY_BLOCKING` 特例全部删除；更新 `scx_qmap -X` 帮助文本与 autogen enum 头。
- **3/4 `sched: Remove sched_proxy_block_task()`**（`Suggested-by: Peter Zijlstra`）：sched_ext 是唯一用户，现改依赖 `switching_to()` 拒绝 retained donor，删除 `sched_proxy_block_task()`（`kernel/sched/core.c` 34 行、`sched.h` 声明）。
- **4/4 `selftests/sched_ext: Check that blocked donors are never enqueued unadmitted`**：在 `enq_blocked` 中新增 `nr_unadmitted_enqueues` 计数器——若 `ops.enqueue()` 看到 retained donor 未带 `SCX_ENQ_BLOCKED`（且非 `SCX_ENQ_WAKEUP`）就计数；测试断言整个运行期（含 root enable 的 `switching_to_scx()` 迁移）计数为 0。

Git 树：`git://git.kernel.org/pub/scm/linux/kernel/git/arighi/linux.git`（cover 列出，分支标签细节在邮件里未全量展开）。

## 版本演进与当前进展

*current_version: v1（2026-11-26，`<20261126111649.208476-1-arighi@nvidia.com>`，4 补丁）*。

- 11-12/11-13：Tao Cui 提出「进入路径契约」问题，Peter NAK 显式 hook、提议 `switching_to()` 返回 bool；Andrea 接手。
- 11-22：Peng Huang 补 `rt_mutex_setprio()` 处的显式 hook（`Fixes: be8be8acb268`）。
- 11-26（今天）：Andrea 发出 1-4，完全按 Peter 方向重写；v1 刚发出，暂无 review 回复（缓存中仅 patchset 本体 5 封邮件）。

## Maintainer 意见与讨论焦点

- 今日无维护者/评审者在缓存中回帖；无 NAK。
- 历史立场（由补丁 cover 与 `Suggested-by`/`Fixes` 继承）：**Peter Zijlstra** 反对在 `rt_mutex_setprio()` 等调用点加 hook，主张由进入的类通过 `switching_to()` 决定是否保留 donor，并建议 `SCX_OPS_ENQ_BLOCKED` 作为 hierarchy 范围设置——本系列正是据此实现。
- 需要关注的分歧/未决点：behavior change（启用 `SCX_OPS_ENQ_BLOCKED` 的调度器改为继承 retained donor）是否会破坏现有 BPF 调度器预期；`sched_proxy_block_task()` 删除后对 proxy-exec 非 sched_ext 路径有无影响（补丁称 sched_ext 是唯一用户）。

## 合入评估

*likelihood=medium*。设计完全遵循 Peter 的方向（`switching_to()` 决策 + hierarchy 级 `SCX_OPS_ENQ_BLOCKED` + 删除所有特例 hook），且带 selftest；但系列刚发出无 review、引入明确的 behavior change，涉及 `switching_to()` 签名变化与 `sched_change_end()` 的 block 路径，需要 sched_ext 与 proxy-exec 双方维护者确认。

*blocking_issues*：① 无任何 review 回复；② behavior change 需 Tejun/Peter 确认对现有 BPF 调度器（含 sub-scheduler）的影响；③ `switching_to()` 返回 bool 改动波及所有调度类。

*next_action*：维护者评审 1-4（尤其 1/4 的 `sched_change_end()` block 路径与 2/4 的 hierarchy 约束）；作者根据反馈发 v2。

## 效果评估

- 无性能数据。selftest（4/4）通过统计 `nr_unadmitted_enqueues` 证明 retained donor 在 root enable 等迁移路径上不再未经 `SCX_ENQ_BLOCKED` 入队；`enq_blocked` 现有用例检查 donor 状态。作者的主观描述为该变更使所有进入 sched_ext 的路径行为一致（未见量化数据）。

## 我可以参与的点

- **review**：审阅 1/4 中 `switching_to()` 返回 false 时「不再次 dequeue 的 block」路径——`sched_change_begin()` 已 dequeue 后如何交回 donor 角色、记账睡眠并清 `p->on_rq`，以及 `p->pi_lock` 下的并发保证。
- **testing**：在 sched_ext + proxy execution 启用（`CONFIG_SCHED_PROXY_EXEC`）下跑 `tools/testing/selftests/sched_ext` 的 `enq_blocked` 用例，以及 `rt_mutex_setprio()` PI boost/deboost 的复现场景。
- **testing**：验证 sub-scheduler 与 root 的 `SCX_OPS_ENQ_BLOCKED` 不一致时确实加载失败、现有 `scx_qmap`/`scx_central` 等不受影响。
- **discussion**：就 behavior change（继承 vs 阻断 retained donor）征询 BPF 调度器作者意见。

## 参考链接

- 1/4: https://lore.kernel.org/all/20261126111649.208476-2-arighi@nvidia.com/
- 4/4: https://lore.kernel.org/all/20261126111649.208476-5-arighi@nvidia.com/
- 前几篇文章: <a class="article-ref" href="/lkm/2026/11/13/sched-20261113-015-sched-ext-block-a-retained-donor-before-pi-deboost-routes-it.html">sched-20261113-015</a>、<a class="article-ref" href="/lkm/2026/11/22/sched-20261122-007-sched-ext-block-donor-on-rt-mutex-setprio-switch-to-scx.html">sched-20261122-007</a>
