---
id: sched-20261129-006
date: '2026-11-29'
subject: 'sched/uclamp: Fix race condition leading to imbalanced uclamp_rq'
subsystem: sched
type: fix
status: under_review
severity: medium
thread_root_msgid: <20261129021748.8707-1-qyousef@layalina.io>
lore_url: https://lore.kernel.org/all/20261129021748.8707-2-qyousef@layalina.io/
authors:
- Qais Yousef
maintainers_involved:
- Vincent Guittot
current_version: v8
patch_series:
- version: v5
  msgid: <20261103005953.56271-1-qyousef@layalina.io>
  date: '2026-11-03'
  summary: 4 补丁：竞态修复 + UCLAMP_FLAG_IDLE wrapper + RFC revert RT nr_running 越界 + 移出
    core.c 配对
  review_outcome: 无外部 review
- version: v6
  msgid: <20261121041507.39582-2-qyousef@layalina.io>
  date: '2026-11-21'
  summary: 3 补丁：进 idle 校正竞态、wrapper 化、uclamp_rq_{inc,dec} 移出 core.c 与 nr_running 配对；删
    RFC RT revert
  review_outcome: 2/3 获 Kayra Reviewed-by；Vincent 给 rb5 数据；Christian 复现 group 配置 WARN
    并预告 active-check 提案
- version: v7
  msgid: <20261126012836.15205-2-qyousef@layalina.io>
  date: '2026-11-26'
  summary: 3 补丁：init_uclamp_rq 改 memset+uclamp_rq_set 并在 set_next_task_idle 校正；wrapper
    化；移出 core.c 配对 nr_running
  review_outcome: Christian 决定只取 patch 2 配自己的 dequeue-only 修复；sashiko 发现待处理
- version: v8
  msgid: <20261129021748.8707-2-qyousef@layalina.io>
  date: '2026-11-29'
  summary: 3 补丁重排：1/3 wrapper（Kayra+Vincent Reviewed-by）、2/3 uclamp_rq_inc/dec 移出
    core.c 并配对各类 enqueue/dequeue、3/3 竞态修复 + active flag 清理（Fixes 46609ce22703）
  review_outcome: 1/3 获 Kayra Cizmeci 与 Vincent Guittot Reviewed-by；2/3、3/3 待维护者 review；作者同日同意先
    pick up Christian dequeue-only 系列
upstream_commit: null
fixes_commit: 46609ce22703
merged_branch: null
merge_assessment:
  likelihood: medium
  blocking_issues:
  - 2/3、3/3 尚无调度维护者 review
  - little 核性能回退与 CONFIG_UCLAMP_TASK_GROUP WARN 缺 v8 复测数据
  - 与 Christian dequeue-only 系列的路线取舍/顺序未定
  next_action: Peter/Christian 评审 v8 2/3、3/3 并给出路线取舍；作者补小核与 group 配置测试数据
contribution_opportunities:
- kind: testing
  description: 在 CONFIG_UCLAMP_TASK_GROUP=y 与 big.LITTLE 上复跑 v8，验证 WARN 消失与 little
    核回退收窄
- kind: review
  description: 审阅 2/3 各调度类 enqueue/dequeue 对称性与 uclamp_update_active 未排队任务处理
- kind: discussion
  description: 在 v8 与 Christian dequeue-only 系列间给路线建议，协调 stable 回合依赖
generated_at: '2026-11-29T23:59:00+08:00'
source_email_count: 3
related_articles:
- sched-20261102-021
- sched-20261103-016
- sched-20261121-009
- sched-20261123-005
- sched-20261124-007
- sched-20261125-019
- sched-20261126-002
- sched-20261127-006
tags:
- uclamp
- cfs
- rt
- perf
title: 'sched/uclamp: Fix race condition leading to imbalanced uclamp_rq'
layout: article
---

## TL;DR

本文为增量更新，完整脉络见下。

- <a class="article-ref" href="/lkm/2026/11/02/sched-20261102-021-sched-uclamp-fix-race-condition-leading-to-imbalanced-uclamp.html">sched-20261102-021</a>：Qais 给出新方案——把 `uclamp_rq_{inc,dec}()` 与 `{add,sub}_nr_running()` 配对，确保增删即 uclamp 增删；RT 侧需部分 revert `f4ebcbc0d7e00`。
- <a class="article-ref" href="/lkm/2026/11/03/sched-20261103-016-sched-uclamp-fix-race-condition-leading-to-imbalanced-uclamp.html">sched-20261103-016</a>（v5）：扩为 4 补丁（含 RFC revert RT nr_running 越界管理），暂无外部 review。
- <a class="article-ref" href="/lkm/2026/11/21/sched-20261121-009-sched-uclamp-fix-race-condition-leading-to-imbalanced-uclamp.html">sched-20261121-009</a>：**v6 收敛为 3 补丁**——1/3 竞态修复（进 idle 时校正）、2/3 `UCLAMP_FLAG_IDLE` wrapper（已获 Kayra Cizmeci Reviewed-by）、3/3 把 `uclamp_rq_{inc,dec}()` 移出 core.c 并与 `{add,sub}_nr_running()` 配对；不再含 v5 的 RFC RT revert。仍无调度维护者 review。
- <a class="article-ref" href="/lkm/2026/11/23/sched-20261123-005-sched-uclamp-fix-race-condition-leading-to-imbalanced-uclamp.html">sched-20261123-005</a>：Christian Loehle 对 v6 1/3 给出设计反馈——若只需 decrement 正常工作，可依赖 `p->uclamp_se.active` 无条件 decrement；提醒 `init_uclamp_rq()` 至少对 `.value` 用 `WRITE_ONCE()`。
- <a class="article-ref" href="/lkm/2026/11/24/sched-20261124-007-sched-uclamp-fix-race-condition-leading-to-imbalanced-uclamp.html">sched-20261124-007</a>：围绕「`sched_uclamp_used` static key 是否应移除」争论——Christian 认为 static key 检查几乎免费，Vincent Guittot 坚持 static key 为不启用 uclamp 的用户避免开销；Qais 给出 `init_uclamp_rq()` 改用 `memset(bucket, 0)` + `uclamp_rq_set()` 的示意，Vincent 回「Yes, this should be ok」。
- <a class="article-ref" href="/lkm/2026/11/25/sched-20261125-019-sched-uclamp-fix-race-condition-leading-to-imbalanced-uclamp.html">sched-20261125-019</a>：Christian Loehle 给出 MeteorLake / Xeon / Orion 三平台对比（mainline vs dequeue-only fix vs always-on `uclamp_is_used()`）：always-on 在 `pipe-processes` usec_per_op、`tcp-stream-64`、部分 schbench wakeup_p99 出现明确回退，dequeue-only fix 基本中性且 MeteorLake/Xeon 的 wakeup_p99 明显改善；他提出把 active check 上移到 `uclamp_rq_dec()` 可消除回退。
- <a class="article-ref" href="/lkm/2026/11/26/sched-20261126-002-sched-uclamp-fix-race-condition-leading-to-imbalanced-uclamp.html">sched-20261126-002</a>：**v7 发出（3 补丁）**——1/3 采用 `init_uclamp_rq()` 的 `memset(bucket,0)` + `uclamp_rq_set()`，并在 `set_next_task_idle()` 里当 `uclamp_is_used() && !rq->nr_running && !uclamp_rq_is_idle(rq)` 时重置 rq uclamp；2/3 wrapper 化；3/3 移出 core.c 并与 nr_running 配对、删 `sched_delayed` 守卫与 `flags` 参数。Vincent 在 dragonboard rb5（big/medium/little）给出 v6 1/3 的 `perf sched pipe -T` 数据（-0.7% / -1.85% / -6.53%）；Christian 表示与 Orion 结果一致、贴出在 `uclamp_rq_dec()` 开头检查 `p->uclamp[UCLAMP_MIN].active` 的 diff，并报告在 `CONFIG_UCLAMP_TASK_GROUP=y` 下复现 `WARN_ON_ONCE(!bucket->tasks)`。
- <a class="article-ref" href="/lkm/2026/11/27/sched-20261127-006-sched-uclamp-move-uclamp-rq-inc-dec-from-core-c.html">sched-20261127-006</a>：v7 3/3（`sched/uclamp: Move uclamp_rq_{inc, dec}() from core.c`）线程中，Christian Loehle 表示 sashiko 两条发现与 patch 1 无关且是真实问题，决定先只取 patch 2 并配上自己的 dequeue-only 修复；Qais Yousef 回复「Sounds good」。该方向的分支随后被 Christian 新发的 `sched/uclamp: Fix dequeue accounting across static-key updates` 系列吸收（其 patch 2 即来自 v7 的 idle-flag wrapper 清理）。
- <a class="article-ref" href="/lkm/2026/11/29/sched-20261129-006-sched-uclamp-fix-race-condition-leading-to-imbalanced-uclamp.html">sched-20261129-006</a>（今天）：**v8 发出（3 补丁，重新排序）**——1/3 `Use wrappers instead of open coding UCLAMP_FLAG_IDLE`（获 Kayra Cizmeci、Vincent Guittot `Reviewed-by`）；2/3 `Move uclamp_rq_{inc, dec}() from core.c`（移到 fair/rt/ext 的 enqueue/dequeue，去掉 `uclamp_enabled`、`sched_delayed` 守卫与 `flags` 参数）；3/3 `Fix race condition leading to imbalanced uclamp_rq`（`init_uclamp_rq()` 非 static 供 idle 路径调用，`memset` buckets + `uclamp_rq_set()` 初始化，进 idle 校正；`uclamp_update_active()` 跳过未排队任务并清 stale active flag；`Reported-by: Wei Wang`、`Fixes: 46609ce22703`）。同日上午 Qais 在 Christian 的 RESEND 线程回复 Peter，同意先 pick up dequeue-only 方案、自己后续处理遗留问题。

## 背景与问题

（承接 <a class="article-ref" href="/lkm/2026/11/02/sched-20261102-021-sched-uclamp-fix-race-condition-leading-to-imbalanced-uclamp.html">sched-20261102-021</a> → <a class="article-ref" href="/lkm/2026/11/03/sched-20261103-016-sched-uclamp-fix-race-condition-leading-to-imbalanced-uclamp.html">sched-20261103-016</a> → <a class="article-ref" href="/lkm/2026/11/21/sched-20261121-009-sched-uclamp-fix-race-condition-leading-to-imbalanced-uclamp.html">sched-20261121-009</a>）static key `sched_uclamp_used` 非原子翻转使各 CPU/调用点对 `uclamp_is_used()` 返回不一致，`uclamp_rq_inc` 与 `dec` 不对称（inc 无 dec 会留下损坏的 uclamp_rq；dec 无 inc 按代码注释是安全的）；同时 CFS/RT 带宽节流绕开 core enqueue/dequeue 造成 partial-dequeue 计数错乱。v6 起方案收敛为 3 补丁：1/3 接受 static key 翻转的竞态、在进入 idle 时校正；2/3 wrapper 化；3/3 把 uclamp 计数与 `nr_running` 结构性配对。v7 又按 Vincent/Christian 的反馈把 `init_uclamp_rq()` 改为 `memset(bucket,0)` + `uclamp_rq_set()` 并在 `set_next_task_idle()` 校正，但 Christian 在 `CONFIG_UCLAMP_TASK_GROUP=y` 下仍复现 `WARN_ON_ONCE(!bucket->tasks)`，并预告将发 active-check 提案。

本日 v8 3/3 补丁正文进一步阐明竞态根因：static keys 不保证跨 CPU 原子生效，甚至同一 CPU 上不同 callsite 之间也可能不同步；当 `sched_uclamp_used` 使能时，部分 CPU/callsite 的 `uclamp_is_used()` 返回 true、另一些返回 false，造成 `uclamp_rq_{inc,dec}_id` 不对称——decrement without increment 按注释是安全的，但 increment without decrement 会留下损坏的 uclamp_rq。报告的场景是同一 CPU 上的 callsite 没看到翻转后的状态。此外，若 `uclamp_update_active()` 对一个处于睡眠状态、但 `uclamp[].active` 标志 stale 的任务调用，也可能出现只 enqueue 不 dequeue 的任务并触发 `uclamp_rq_dec_id()` 中的 `WARN_ON_ONCE(!bucket->tasks)`。

## 技术方案

v8 共 3 补丁（`kernel/sched/{core,idle,fair,rt,sched.h}` 与 `ext/ext.c`）：

- **1/3 `sched/uclamp: Use wrappers instead of open coding UCLAMP_FLAG_IDLE`**：已有 `uclamp_rq_is_idle()`，把其余 open coding 全部改为函数；在 `sched.h` 新增 `uclamp_rq_set_idle()` / `uclamp_rq_clear_idle()` 并在 `uclamp_idle_value()`、`uclamp_idle_reset()`、`uclamp_rq_inc()`、`uclamp_rq_reinc_id()`、`init_uclamp_rq()` 使用，提升可读性。`Reviewed-by: Kayra Cizmeci <kayracizmeci@gmail.com>`、`Reviewed-by: Vincent Guittot <vincent.guittot@linaro.org>`。
- **2/3 `sched/uclamp: Move uclamp_rq_{inc, dec}() from core.c`**：Fair bandwidth control 可在不经过 core 的情况下 dequeue 任务，导致 partial dequeue 并破坏 rq uclamp 状态，因此把 uclamp 管理移到各调度类 enqueue/dequeue 路径，使记账像 `nr_running` 一样由 class 自己处理：
  - `uclamp_rq_inc()/dec()` 在 core.c 改为非 inline（`sched.h` 声明），删除 core.c `enqueue_task()`/`dequeue_task()` 中的调用；
  - `ext.c`：`enqueue_task_scx()` 在 `add_nr_running(rq, 1)` 后调用 `uclamp_rq_inc()`，`dequeue_task_scx()` 在 `ops_dequeue()` 前 `uclamp_rq_dec()`；
  - `fair.c`：`enqueue_task_fair()` 在 `!p->se.sched_delayed || (flags & ENQUEUE_DELAYED)` 分支中 `util_est_enqueue()` 后 `uclamp_rq_inc()`；`dequeue_task_fair()` 在 `!p->se.sched_delayed` 分支中 `util_est_dequeue()` 后 `uclamp_rq_dec()`；
  - `rt.c`：在 `inc_rt_tasks()`/`dec_rt_tasks()` 中，仅当 `rt_entity_is_task(rt_se)` 时对 `rt_task_of(rt_se)` 做 `uclamp_rq_inc/dec()`；
  - 删除 `sched_class->uclamp_enabled` 字段（`sched.h`、fair/rt/ext 的 `DEFINE_SCHED_CLASS`），删除 `uclamp_rq_inc/dec()` 中的 `!p->sched_class->uclamp_enabled` 检查、`sched_delayed` 守卫以及 `flags` 参数（现在在恰当时机操作，无需再关心该细节）。
- **3/3 `sched/uclamp: Fix race condition leading to imbalanced uclamp_rq`**：
  - `init_uclamp_rq()` 改为非 static（供 idle 路径调用），初始化改为 `memset(uc_rq[clamp_id].bucket, 0, ...)` + `uclamp_rq_set(rq, clamp_id, uclamp_none(clamp_id))`（保证 `WRITE_ONCE()` 更新 `.value`，满足 KCSAN）；
  - `set_next_task_idle()` 中：`if (uclamp_is_used() && !rq->nr_running && unlikely(!uclamp_rq_is_idle(rq))) init_uclamp_rq(rq);`——接受竞态无法彻底堵住，改在进入 idle 时校正，保证失衡状态只短暂存在；注释承认会丢掉 `uclamp_idle_value()` 的 `uclamp_max` 保留值，但失衡时无从判断，直接清理；
  - `uclamp_update_active()` 若 `!task_on_rq_queued(p)`，清掉 `p->uclamp[clamp_id].active` 后 `goto unlock`，不再对可能已重置的 rq 做 reinc，避免 sleeping 任务 stale active flag 导致的只 enqueue 不 dequeue；
  - `Reported-by: Wei Wang <wvw@google.com>`、`Fixes: 46609ce22703 ("sched/uclamp: Protect uclamp fast path code with static key")`；引用讨论链接 `https://lore.kernel.org/lkml/CANDhNCqyXsZ6G77z+9s=rTO6BZifRG9+hVxMTah+tAv6pB6h3w@mail.gmail.com/`。
- 与 Christian Loehle 的 dequeue-only 系列（本日另有 `sched/uclamp: Fix dequeue accounting across static-key updates` 线程）的关系：v8 3/3 沿用 v7 的 idle 校正 + active flag 清理路线；Christian 的系列则取 v7 的 wrapper 清理并改用「dequeue 检查 effective `UCLAMP_MIN` active flag」的小改；两方案不互斥，Qais 本日已表示可先 pick up Christian 的系列。

## 版本演进与当前进展

*current_version: v8（2026-11-29，`<20261129021748.8707-2-qyousef@layalina.io>`，3 补丁）*。

- v5（2026-11-03，4 补丁）→ v6（2026-11-21，3 补丁）：删 RFC RT revert，1/3 改为 idle 校正，2/3 获 Reviewed-by。
- v7（2026-11-26，3 补丁）：`init_uclamp_rq()` 改 `memset` + `uclamp_rq_set()` 并在 `set_next_task_idle()` 校正；3/3 保持 nr_running 配对并移除 `sched_delayed` 守卫/flags 参数；Christian 在 group 配置复现 `WARN_ON_ONCE(!bucket->tasks)` 并表示将另发提案。
- 2026-11-27：v7 3/3 线程内 Christian 决定只取 patch 2 配自己的 dequeue-only 修复；Qais 同意；Christian 随后发出 `sched/uclamp: Fix dequeue accounting across static-key updates` 系列。
- **2026-11-29（今天）**：Qais 发出 v8（1/3 wrapper、2/3 move、3/3 race fix 重新排序）；1/3 新增 Vincent Guittot `Reviewed-by`；3/3 补 `uclamp_update_active()` 对未排队任务的 active flag 清理与 `Reported-by: Wei Wang`。同日上午 Qais 在 RESEND 线程回复 Peter，同意先 pick up dequeue-only 方案。

## Maintainer 意见与讨论焦点

- **Kayra Cizmeci（reviewer）**：对 1/3 wrapper 化给 `Reviewed-by`（此前 v6 2/3 亦有）。
- **Vincent Guittot（sched/fair 维护者）**：此前坚持保留 `sched_uclamp_used` static key 以免影响未启用 uclamp 的用户；在 dragonboard rb5 上测得 v6 1/3 的 `perf sched pipe -T` 回退（big -0.7%、medium -1.85%、little -6.53%）；认可 `init_uclamp_rq()` 的 `memset`+`uclamp_rq_set()` 写法；本日 v8 1/3 新增其 `Reviewed-by`。
- **Christian Loehle（reviewer）**：此前给出三平台 benchmark，认为 always-on 有回退、dequeue-only fix 基本中性并提 active check 上移；在 v7 报告 `CONFIG_UCLAMP_TASK_GROUP=y` 下的 `WARN_ON_ONCE(!bucket->tasks)`，随后在 RESEND 线程与 Peter/Qais 讨论路线；本日未在 v8 线程中表态。
- **Peter Zijlstra（sched 维护者）**：本日通过 RESEND 线程参与路线讨论（询问是否先做 Christian 的系列、Qais 再处理其方案遗留）；对 v8 本身尚未直接评审。
- 未决焦点：v8 的 2/3（移出 core.c 配对 nr_running）与 3/3（idle 校正）是否满足 Vincent/Christian 对性能与 group 配置 WARN 的要求；与 Christian dequeue-only 系列的先后/取舍。

## 合入评估

*likelihood=medium*。v8 结构收敛、1/3 有 Kayra 与 Vincent 的 `Reviewed-by`、3/3 吸收了对 sleeping 任务 stale active flag 的修复；但 2/3 与 3/3 仍缺调度核心维护者 review，此前 v6 1/3 在 little 核上有 -6.53% 回退、group 配置的 `WARN_ON_ONCE(!bucket->tasks)` 是否在 v8 完全解决未见复测，且与 Christian dequeue-only 系列的路线重叠尚未定。*blocking_issues*：① 2/3、3/3 无维护者 review；② 小核性能回退与 group 配置 WARN 缺 v8 复测数据；③ 与 dequeue-only 系列取舍/顺序未定（Qais 已同意先 pick up 后者）。*next_action*：Peter/Christian 评审 v8 2/3、3/3 并给出取舍；作者在 little 核与 `CONFIG_UCLAMP_TASK_GROUP=y` 下补测。

## 效果评估

此前数据（承接前几篇）：

- **Vincent Guittot（dragonboard rb5，`perf sched pipe -T`，仅 WFI，v6 1/3 相对基线）**：big -0.7%（±0.30%）、medium -1.85%（±0.20%）、little -6.53%（±0.15%）。
- **Christian Loehle（MeteorLake / Xeon / Orion，相对 mainline）**：always-on 在 `pipe-processes / usec_per_op` +1.42%/+1.86%/+1.68%、`tcp-stream-64 / Mbps` +10.86%/+15.31%/+2.96%、Xeon/Orion 的 `schbench-256k / wakeup_p99_us` +11.06%/+9.45%；dequeue-only fix 基本中性，MeteorLake/Xeon 的 schbench wakeup_p99 改善 -18.72%/-19.12% 与 -11.03%。Christian 表示把 active check 上移 `uclamp_rq_dec()` 可消除回退。
- **功能层面**：Christian 在 `CONFIG_UCLAMP_TASK_GROUP=y` 下复现 `WARN_ON_ONCE(!bucket->tasks)`（v7 1/3 仍存在，未给频次/负载细节）。

本日 v8 未附带新的性能或复测数据。

## 我可以参与的点

- **testing**：在 `CONFIG_UCLAMP_TASK_GROUP=y` 与 big.LITTLE（rb5/Orion）上复跑 v8，确认 `WARN_ON_ONCE(!bucket->tasks)` 是否消失、little 核回退是否收窄。
- **review**：审阅 2/3 各调度类 enqueue/dequeue（fair 的 `sched_delayed`/bandwidth throttling、rt 的 `inc_rt_tasks`、ext 的 enqueue/dequeue）是否与 `nr_running` 对称，以及 `uclamp_update_active()` 跳过未排队任务后是否遗留 active 状态不一致。
- **discussion**：在 v8 与 Christian dequeue-only 系列之间给出路线建议，帮助维护者决定先合入哪一套及如何保证 stable 回合依赖一致。

## 参考链接

- v8 1/3: https://lore.kernel.org/all/20261129021748.8707-2-qyousef@layalina.io/
- v8 2/3: https://lore.kernel.org/all/20261129021748.8707-3-qyousef@layalina.io/
- v8 3/3: https://lore.kernel.org/all/20261129021748.8707-4-qyousef@layalina.io/
- v8 cover: https://lore.kernel.org/all/20261129021748.8707-1-qyousef@layalina.io/
- v7 1/3: https://lore.kernel.org/all/20261126012836.15205-2-qyousef@layalina.io/
- v6 1/3: https://lore.kernel.org/all/20261121041507.39582-2-qyousef@layalina.io/
- Christian 三平台数据: https://lore.kernel.org/all/f607fd0e-64ff-4b1e-92b0-88cd04fd6ffb@arm.com/
- Vincent rb5 数据: https://lore.kernel.org/all/CAKfTPtAxbSMg2NkNP4t5Edsb2DUkpEOKntno90rPvPwkphpETQ@mail.gmail.com/
- Qais 在 RESEND 线程回复（今天）: https://lore.kernel.org/all/44C2CD05-F61F-4529-9705-5EAC382F2A58@layalina.io/
