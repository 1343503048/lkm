---
id: sched-20261218-003
date: 2026-12-18
subject: 'sched/proxy: Handle retained donors on scheduling class transitions'
subsystem: sched
type: fix
status: under_review
severity: medium
thread_root_msgid: <20261217165341.2976299-1-arighi@nvidia.com>
lore_url: https://lore.kernel.org/all/20261217165341.2976299-1-arighi@nvidia.com/
authors:
- Andrea Righi
maintainers_involved:
- Peter Zijlstra
- John Stultz
current_version: v2
patch_series:
- version: v1
  msgid: <20261126111649.208476-1-arighi@nvidia.com>
  date: 2026-11-26
  summary: switching_to() 拒绝 retained donor 的初版
  review_outcome: Peter/Tejun 建议 root 决定层级语义、简化回调处理
- version: v2
  msgid: <20261217165341.2976299-1-arighi@nvidia.com>
  date: 2026-12-18
  summary: 层级 ENQ_BLOCKED（static key）+ 删除 sched_proxy_block_task() + selftest 断言；取代
    Peng Huang 系列
  review_outcome: John Stultz 指出 donor 交回方式与 proxy_reset_donor() 同源问题；Andrea 计划 v3
    改切 idle；Peter 认可简化方向但休假
upstream_commit: null
fixes_commit: be8be8acb268
merged_branch: null
merge_assessment:
  likelihood: medium
  blocking_issues:
  - v3 需把 donor 替换改为切 idle 并删除 callback zap
  - Peter Zijlstra 休假至明年 1 月才能 review
  next_action: Andrea 发布 v3 后等 Peter 审查，目标 sched_ext 分支
contribution_opportunities:
- kind: testing
  description: 验证 v3 donor 切 idle 窗口对 ops.update_idle()/update_idle_core() 的影响
- kind: review
  description: 专审删除 callback zap 后 rt_mutex_setprio() 在 pi_lock 下运行 balance callback
    的场景
generated_at: '2026-12-19T15:30:00'
source_email_count: 13
related_articles:
- sched-20261217-013
tags:
- sched_ext
- proxy_execution
- deadline
title: 'sched/proxy: Handle retained donors on scheduling class transitions'
layout: article
---

## TL;DR

本文为增量更新，完整脉络见下。

- <a class="article-ref" href="/lkm/2026/11/22/sched-20261122-007-sched-ext-block-donor-on-rt-mutex-setprio-switch-to-scx.html">sched-20261122-007</a>：Peng Huang 补 sched_ext 代理 donor 清理的遗漏——`rt_mutex_setprio()` 在 PI deboost 把受阻 RT/DL donor 交回 `ext_sched_class` 时漏掉阻断（`Fixes: be8be8acb268`）；历史上 Peter 曾 NAK 在 `rt_mutex_setprio()` 撒钩子。
- <a class="article-ref" href="/lkm/2026/12/17/sched-20261217-013-sched-ext-fix-proxy-donor-blocking-on-class-switches.html">sched-20261217-013</a>：Peng Huang 的 v2 0/3 系列修同类问题；**Andrea Righi 回复指出与自己基于 `switching_to()` 的系列重叠**（Peter 建议让 incoming class 决定，不在 core 加更多钩子）。
- <a class="article-ref" href="/lkm/2026/12/18/sched-20261218-003-sched-proxy-handle-retained-donors-on-scheduling-class-tran.html">sched-20261218-003</a>（今天）：**Andrea Righi 发出 v2 0/4 完整系列**：`switching_to()` 返回是否接受 retained proxy donor、SCX_OPS_ENQ_BLOCKED 升级为 root 调度器决定的层级语义（static key）、删除 `sched_proxy_block_task()` 及全部 scx 专用钩子，并取代 Peng Huang 的系列；**John Stultz 提出改用「donor 切到 idle」替代 `proxy_reset_donor()` 的换回方式**，Andrea 采纳并计划 v3（同时消除 balance callback zap）；Peter Zijlstra 认可「zapping is getting out of hand … less complexity more good」但休假两周、明年再审；**Peng Huang 宣布 drop 自己的系列**。

## 背景与问题

Proxy execution 把 mutex-blocked donor 保留在 runqueue。设了 `SCX_OPS_ENQ_BLOCKED` 的 BPF 调度器可以接纳自己拥有的 blocked donor，但 sched_ext 并不为「别处保留的 donor」设计。Tao Cui 报告 `rt_mutex_setprio()` 没有钩子：EXT 任务被 PI boost 成 RT/DL 后又在第二个 mutex 上阻塞，deboost 时被当作 queued blocked donor 交回 sched_ext——BPF 调度器从未接纳它。`__sched_setscheduler()` 的钩子也只在请求策略为 SCHED_EXT 时触发（全局接管下把 RT/DL 切成 SCHED_NORMAL 同样中招）。后果：未设 `SCX_OPS_ENQ_BLOCKED` 的 BPF 调度器收到未接纳的 queued blocked donor，被 pick 后 proxy execution 替 mutex owner 执行，即使调度器明确 opt-out。`Fixes: be8be8acb268`；Tao Cui 与 Peng Huang 分别报告。

## 技术方案

v2 0/4（12 文件 +222/−150，git tree `scx-proxy-donors`）：

1. `sched: Let switching_to() decide whether to keep a retained proxy donor`：`switching_to()` 返回 bool；`sched_change_end()` 在新类拒绝且任务 `is_blocked` 时调 `sched_change_block_task()` 直接完成阻塞（不再二次 dequeue：把 donor 角色交回 `rq->curr`、记账 sleep、清 `p->on_rq`；调用方持 `p->pi_lock` 保证不会被并发唤醒迁移）。覆盖**所有**进入 sched_ext 的类切换（含 PI deboost、sysrq-n），替代 `__sched_setscheduler()` 与 root enable 的显式钩子。行为变化：设了 `SCX_OPS_ENQ_BLOCKED` 的调度器在类切换时**继承** retained donor 而非阻塞它。
2. `sched_ext: Make SCX_OPS_ENQ_BLOCKED a hierarchy-wide setting`：root 设了它则 sub-scheduler 必须也设（否则加载失败）；root 没设则 sub 的标志仅声明支持。`scx_allow_proxy_exec()` 变为 root enable 时设置的 static key（`__scx_enq_blocked`），per-scheduler 检查全删；BPF 调度器间移动任务（sub-sched enable/rehome/punt）不再需要阻断 donor。
3. `sched: Remove sched_proxy_block_task()`：sched_ext 是唯一用户，删除。
4. `selftests/sched_ext: Check that blocked donors are never enqueued unadmitted`：`enq_blocked` 增加「ops.enqueue() 永不收到无 SCX_ENQ_BLOCKED 的 retained donor」断言。

v2 相对 v1（2026-11-26）的改动：DEQUEUE_SAVE 断言（Peter）、root-only donor admission + static key（Tejun）、`sched_change_block_task()` 交回 donor 角色时 drop 该次 `set_next_task()` 排队的 balance callbacks（`rt_mutex_setprio()` 在 pi_lock 下跑 callbacks 会死等其它 CPU）、core-sched forced idle resched 补做。

## 版本演进与当前进展

*current_version: v2（2026-12-17 17:53 发出/12-18 收到，`<20261217165341.2976299-1-arighi@nvidia.com>`）*

- v1（2026-11-26）→ v2：见上。12-18 当天讨论直接指向 **v3**：John Stultz 指出 `sched_change_block_task()` 交回 donor 的方式与 `proxy_reset_donor()` 同源问题（可能运行刚阻塞/被 throttle 的任务 → list corruption、sched_ext 跳过 dispatch_one()）；Andrea 计划 v3 让 donor 切到 `rq->idle` 而非 `rq->curr`，删掉 callback zap、dl_server 拷贝与「rq->curr 是否 runnable」检查，与 John 的修复系列解耦。

## Maintainer 意见与讨论焦点

- **Peter Zijlstra**（12-18）：对 AI review 噪音吐槽（"if only those AI things could actually search LKML…"）；对 v3 方向表态「Right that zapping is getting out of hand … less complexity more good」；**休假两周（emperor penguin 强制），明年再审**。
- **John Stultz**：提出 `proxy_reset_donor()` 是大量 AI 报告问题的共同根源，考虑退回 `proxy_resched_idle()`；与 Andrea 达成 v3 共识（见上）。
- **Peng Huang**：宣布 drop 自己的 v2 0/3 系列（"your switching_to() approach is much cleaner"）；DL total_bw 泄漏是其代码检视发现、无可复现用例；`SCHED_FLAG_KEEP_PARAMS` 的问题已由 tip `9e86bd0f478d` 修复，无需单独补丁。
- 分歧/未解决：donor 替换方式（idle vs curr）待 v3 落地验证；Peter 明年才能 review。

## 合入评估

*likelihood=medium*。设计方向（`switching_to()` 决定 + 层级 ENQ_BLOCKED）来自 Peter/Tejun 的明确建议且竞争方案已退出；但 v2 的 `sched_change_block_task()` 实现被 John/Andrea 自己认定需要 v3 重构，Peter 的 review 推迟到明年。*blocking_issues*：v3 需改为 donor 切 idle 的简化实现并重过测试；Peter Zijlstra 休假至明年 1 月。*next_action*：Andrea 已在准备 v3（"The simpler version, without the zapping, is in progress"），发布后等 Peter 回来 review，目标 `sched_ext/for-7.5` 一类分支。*status=under_review*。

## 效果评估

- v2 自身无新 benchmark。enq_blocked selftest 扩展了未接纳 donor 的断言。
- 相关效果数据：Andrea 引用 Chris Down 的 AI-review 文档链接作为减少噪音的方向（无数字）。

## 我可以参与的点

- kind: testing — v3 的「donor 切 idle」会在 resched 前让 `set_next_task_idle()` 短暂报告 CPU idle（owner 仍在跑），Andrea 已分析对 sched_ext `ops.update_idle()` 与 fair `update_idle_core()` 的影响——用 sched_ext 自定义调度器 + proxy execution 开关跑 enq_blocked 与真实负载验证这一窗口，是 v3 发布前的现成测试点。
- kind: review — balance callback zap 被删后 `rt_mutex_setprio()` 在 pi_lock 下运行 callback 的场景（kick_sync 等待会 drop rq 锁自旋）值得专审，这是 v2 引入最复杂的部分。

## 参考链接

- lore thread: https://lore.kernel.org/all/20261217165341.2976299-1-arighi@nvidia.com/
- v1: https://lore.kernel.org/r/20261126111649.208476-1-arighi@nvidia.com
- John Stultz 的评论: https://lore.kernel.org/all/CANDhNCoscWBZeqS__jkJMysq6RLoPT7FLCd0V_vFFemY+SNPgA@mail.gmail.com/
- Peter 的回复: https://lore.kernel.org/all/20261218101648.GD1480904@noisy.programming.kicks-ass.net/
- Peng Huang drop 公告: https://lore.kernel.org/all/20261217174341.3069717-1-penghuang@google.com/
- 相关旧文: <a class="article-ref" href="/lkm/2026/12/17/sched-20261217-013-sched-ext-fix-proxy-donor-blocking-on-class-switches.html">sched-20261217-013</a>（被取代的 Peng Huang v2 0/3）
- tip-bot commit: 未获取到
