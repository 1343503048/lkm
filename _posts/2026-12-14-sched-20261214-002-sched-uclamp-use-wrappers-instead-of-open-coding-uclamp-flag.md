---
id: sched-20261214-002
date: '2026-12-14'
subject: 'sched/uclamp: Use wrappers instead of open coding UCLAMP_FLAG_IDLE'
subsystem: sched
type: bug
status: under_review
severity: medium
thread_root_msgid: <20261213084820.388080-2-qyousef@layalina.io>
lore_url: https://lore.kernel.org/all/20261213084820.388080-2-qyousef@layalina.io/
authors:
- Qais Yousef
maintainers_involved:
- Vincent Guittot
- Christian Loehle
current_version: v11
patch_series:
- version: v10
  msgid: <20261130135026.163835-2-qyousef@layalina.io>
  date: '2026-11-30'
  summary: 3 补丁：wrapper 化、uclamp_rq_inc/dec 移出 core.c 并与 nr_running 配对、static key
    竞态进 idle 校正；修 task_is_throttled 跨配置编译问题
  review_outcome: 1/3 获 Kayra/Vincent/Christian Reviewed-by；2/3、3/3 待调度维护者 review；lkp
    编译警告修复
- version: v11
  msgid: <20261213084820.388080-2-qyousef@layalina.io>
  date: '2026-12-13'
  summary: 3 补丁重发，设计同 v10；1/3 使用 uclamp_rq_set_idle/clear_idle wrapper
  review_outcome: 12-14 Li kunyu 在 Hygon 7447v 实测 1/3 通过并给 Tested-by；无维护者新回复
upstream_commit: null
fixes_commit: 46609ce22703
merged_branch: null
merge_assessment:
  likelihood: medium
  blocking_issues:
  - 2/3 把 uclamp_rq_inc/dec 移到各调度类 enqueue/dequeue 路径缺调度维护者 review
  - 3/3 接受 static key 竞态并在进 idle 校正的方案需维护者确认
  next_action: Qais 推动 Peter/Ingo/Vincent 评审 2/3、3/3，或先单独收取已具三枚 R-b 与 Tested-by 的
    1/3
contribution_opportunities:
- kind: review
  description: 评审 2/3 将 uclamp_rq_inc/dec 移入 fair/rt/ext enqueue/dequeue 的配平完整性（throttled/sched_delayed/delayed
    enqueue 路径）
- kind: testing
  description: 在 CONFIG_UCLAMP_TASK_GROUP=y、CONFIG_CGROUP_SCHED=n、CONFIG_CFS_BANDWIDTH=n
    组合及开关 sched_uclamp_used 竞态窗口复测 v11
- kind: testing
  description: 在 MeteorLake/Xeon/Orion 复跑 pipe-processes、tcp-stream-64、schbench 验证
    2/3 性能中性
- kind: discussion
  description: 推动把成熟的 1/3 与尚待评审的 2/3、3/3 分开收取
generated_at: '2026-12-14T23:59:00+08:00'
source_email_count: 1
related_articles:
- sched-20261102-021
- sched-20261103-016
- sched-20261121-009
- sched-20261123-005
- sched-20261124-007
- sched-20261125-019
- sched-20261126-002
- sched-20261127-006
- sched-20261129-006
- sched-20261130-001
tags:
- uclamp
- cfs
- rt
- perf
title: 'sched/uclamp: Use wrappers instead of open coding UCLAMP_FLAG_IDLE'
layout: article
---

## TL;DR

本文为增量更新，完整脉络见下。

- <a class="article-ref" href="/lkm/2026/11/02/sched-20261102-021-sched-uclamp-fix-race-condition-leading-to-imbalanced-uclamp.html">sched-20261102-021</a>：Qais 给出新方案——把 `uclamp_rq_{inc,dec}()` 与 `{add,sub}_nr_running()` 配对，确保增删即 uclamp 增删；RT 侧需部分 revert `f4ebcbc0d7e00`。
- <a class="article-ref" href="/lkm/2026/11/03/sched-20261103-016-sched-uclamp-fix-race-condition-leading-to-imbalanced-uclamp.html">sched-20261103-016</a>（v5）：扩为 4 补丁（含 RFC revert RT nr_running 越界管理），暂无外部 review。
- <a class="article-ref" href="/lkm/2026/11/21/sched-20261121-009-sched-uclamp-fix-race-condition-leading-to-imbalanced-uclamp.html">sched-20261121-009</a>：**v6 收敛为 3 补丁**——1/3 竞态修复（进 idle 时校正）、2/3 `UCLAMP_FLAG_IDLE` wrapper（已获 Kayra Cizmeci Reviewed-by）、3/3 把 `uclamp_rq_{inc,dec}()` 移出 core.c 并与 `{add,sub}_nr_running()` 配对；不再含 v5 的 RFC RT revert。仍无调度维护者 review。
- <a class="article-ref" href="/lkm/2026/11/23/sched-20261123-005-sched-uclamp-fix-race-condition-leading-to-imbalanced-uclamp.html">sched-20261123-005</a>：Christian Loehle 对 v6 1/3 给出设计反馈——可依赖 `p->uclamp_se.active` 无条件 decrement；提醒 `init_uclamp_rq()` 至少对 `.value` 用 `WRITE_ONCE()`。
- <a class="article-ref" href="/lkm/2026/11/24/sched-20261124-007-sched-uclamp-fix-race-condition-leading-to-imbalanced-uclamp.html">sched-20261124-007</a>：围绕「`sched_uclamp_used` static key 是否应移除」争论——Christian 认为 static key 检查几乎免费，Vincent Guittot 坚持 static key 为不启用 uclamp 的用户避免开销；Qais 给出 `init_uclamp_rq()` 改用 `memset(bucket, 0)` + `uclamp_rq_set()` 的示意，Vincent 回「Yes, this should be ok」。
- <a class="article-ref" href="/lkm/2026/11/25/sched-20261125-019-sched-uclamp-fix-race-condition-leading-to-imbalanced-uclamp.html">sched-20261125-019</a>：Christian Loehle 给出 MeteorLake / Xeon / Orion 三平台对比（mainline vs dequeue-only fix vs always-on `uclamp_is_used()`）：always-on 在 `pipe-processes` usec_per_op、`tcp-stream-64`、部分 schbench wakeup_p99 出现明确回退，dequeue-only fix 基本中性且 MeteorLake/Xeon 的 wakeup_p99 明显改善；提出把 active check 上移到 `uclamp_rq_dec()` 可消除回退。
- <a class="article-ref" href="/lkm/2026/11/26/sched-20261126-002-sched-uclamp-fix-race-condition-leading-to-imbalanced-uclamp.html">sched-20261126-002</a>：**v7 发出（3 补丁）**——1/3 `init_uclamp_rq()` 用 `memset(bucket,0)` + `uclamp_rq_set()` 并在 `set_next_task_idle()` 校正；2/3 wrapper 化；3/3 移出 core.c 并与 nr_running 配对、删 `sched_delayed` 守卫与 `flags` 参数。Vincent 给 dragonboard rb5 数据（-0.7% / -1.85% / -6.53%）；Christian 报告 `CONFIG_UCLAMP_TASK_GROUP=y` 下 `WARN_ON_ONCE(!bucket->tasks)`。
- <a class="article-ref" href="/lkm/2026/11/27/sched-20261127-006-sched-uclamp-move-uclamp-rq-inc-dec-from-core-c.html">sched-20261127-006</a>：v7 3/3 线程中 Christian 决定先只取 patch 2 并配自己的 dequeue-only 修复；Qais 回复「Sounds good」，方向被 Christian 的 `sched/uclamp: Fix dequeue accounting across static-key updates` 系列吸收。
- <a class="article-ref" href="/lkm/2026/11/29/sched-20261129-006-sched-uclamp-fix-race-condition-leading-to-imbalanced-uclamp.html">sched-20261129-006</a>：**v8 发出（3 补丁，重新排序）**——1/3 wrapper（Kayra Cizmeci、Vincent Guittot `Reviewed-by`）；2/3 `uclamp_rq_{inc, dec}()` 移出 core.c 并配对 fair/rt/ext enqueue/dequeue；3/3 竞态修复（`init_uclamp_rq()` 非 static、idle 路径校正、`uclamp_update_active()` 跳过未排队任务清 stale active flag，`Reported-by: Wei Wang`、`Fixes: 46609ce22703`）。
- <a class="article-ref" href="/lkm/2026/11/30/sched-20261130-001-sched-uclamp-fix-race-condition-leading-to-imbalanced-uclamp.html">sched-20261130-001</a>：**v9 发出后 44 分钟内又连发 v10**——v9 1/3 新增 Christian Loehle `Reviewed-by`；lkp 对 v9 3/3 报出两轮编译警告（`!CONFIG_CFS_BANDWIDTH` 下 `bool task_is_throttled()` 未声明为 `static`，s390-allnoconfig / nios2-allnoconfig）与 `CONFIG_CGROUP_SCHED=n` 下的编译错误（powerpc-randconfig-1001）；v10 把 `task_is_throttled()` 导出并补齐 `!CONFIG_CGROUP_SCHED` 的 inline stub，1/3 带上 Christian 的 `Reviewed-by`。
- sched-20261214（今天）：**v11（3 补丁，12-13 发出，cover 不在今日缓存）收到首个实测回复**——Li kunyu 在 Hygon 7447v（Model 7，384 逻辑核）上测试 patch 1/3《Use wrappers instead of open coding UCLAMP_FLAG_IDLE》，报告一切工作符合预期，给出 `Tested-by: Li kunyu <likunyu@open-hieco.net>`。系列版本 v11，1/3 已带 Kayra/Vincent/Christian 三枚 `Reviewed-by`；2/3、3/3 仍无调度维护者 review。

## 背景与问题

static key `sched_uclamp_used` 非原子翻转使各 CPU/调用点对 `uclamp_is_used()` 返回不一致，`uclamp_rq_inc` 与 `dec` 不对称（inc 无 dec 会留下损坏的 uclamp_rq；dec 无 inc 按代码注释安全）；同时 CFS/RT 带宽节流绕开 core enqueue/dequeue 造成 partial-dequeue 计数错乱。v6 起方案收敛为 3 补丁：1/3 wrapper 化、2/3 把 uclamp 计数与 `nr_running` 结构性配对、3/3 接受 static key 竞态并在进入 idle 时校正；v7 后 Christian 在 `CONFIG_UCLAMP_TASK_GROUP=y` 下仍复现 `WARN_ON_ONCE(!bucket->tasks)`；v8 3/3 增补了 `uclamp_update_active()` 对未排队任务 stale active flag 的清理；v9/v10 只修 v9 引入的 `task_is_throttled()` 跨配置编译问题。v11 未改变设计，1/3 为纯可读性整理（用已有 `uclamp_rq_is_idle()` 与新 wrapper 取代直接操作 `UCLAMP_FLAG_IDLE` 位），收到 Hygon 7447v 上的实测确认。

## 技术方案

v11 共 3 补丁（与 v10 结构相同）：

- **1/3 `sched/uclamp: Use wrappers instead of open coding UCLAMP_FLAG_IDLE`**：新增 `uclamp_rq_set_idle()` / `uclamp_rq_clear_idle()`（位于 `kernel/sched/sched.h`），并在 `uclamp_idle_value()`、`uclamp_idle_reset()`、`uclamp_rq_inc()`、`uclamp_rq_reinc_id()`、`init_uclamp_rq()` 中用 `uclamp_rq_set_idle()`/`uclamp_rq_clear_idle()` 取代直接读写 `UCLAMP_FLAG_IDLE` 位，同时使用已有 `uclamp_rq_is_idle()`，提升可读性且不改变行为（`kernel/sched/core.c` +14/−7 与 `sched.h` +10）。带 `Reviewed-by: Kayra Cizmeci`、`Reviewed-by: Vincent Guittot`、`Reviewed-by: Christian Loehle`。
- **2/3 `sched/uclamp: Move uclamp_rq_{inc, dec}() from core.c`**：`uclamp_rq_inc/dec()` 改为非 inline 并在 fair/rt/ext 的 enqueue/dequeue 路径调用（fair 在 `!p->se.sched_delayed || (flags & ENQUEUE_DELAYED)` 分支、rt 在 `inc_rt_tasks()/dec_rt_tasks()` 仅对 task entity、ext 在 `enqueue_task_scx()/dequeue_task_scx()`），删除 `sched_class->uclamp_enabled`、`uclamp_is_used()` 之外的守卫、`sched_delayed` 守卫与 `flags` 参数；修复 CFS 带宽节流绕开 core 导致的 partial dequeue 计数错乱。
- **3/3 `sched/uclamp: Fix race condition leading to imbalanced uclamp_rq`**：
  - `init_uclamp_rq()` 改为非 static，初始化改为 `memset(uc_rq[clamp_id].bucket, 0, ...)` + `uclamp_rq_set(rq, clamp_id, uclamp_none(clamp_id))`（保证 `WRITE_ONCE()`，满足 KCSAN）；
  - `set_next_task_idle()` 中 `if (uclamp_is_used() && !rq->nr_running && unlikely(!uclamp_rq_is_idle(rq))) init_uclamp_rq(rq);`；
  - `uclamp_update_active()` 若 `!task_on_rq_queued(p) || p->se.sched_delayed || task_is_throttled(p)`，清 `p->uclamp[clamp_id].active` 后 `goto unlock`；
  - `sched.h` 的 `!CONFIG_CGROUP_SCHED` 段增加 `static inline bool task_is_throttled(struct task_struct *p) { return false; }`（与 `extern bool task_is_throttled(struct task_struct *p);` 配对），修复 lkp 的警告与错误。
  - `Reported-by: Wei Wang`、`Fixes: 46609ce22703 ("sched/uclamp: Protect uclamp fast path code with static key")`。

## 版本演进与当前进展

*current_version: v11（2026-12-13，`<20261213084820.388080-2-qyousef@layalina.io>` 等 3 补丁；v11 cover 不在今日缓存）*。

- v5（2026-11-03，4 补丁）→ v6（2026-11-21，3 补丁）→ v7（2026-11-26，3 补丁）→ v8（2026-11-29，3 补丁）→ v9/v10（2026-11-30，3 补丁，修 `task_is_throttled()` 跨配置编译问题并导出手柄与 stub）。
- **2026-12-13（v11）**：3 补丁重发，1/3 带 Kayra Cizmeci、Vincent Guittot、Christian Loehle 的 `Reviewed-by`；2/3 把 `uclamp_rq_{inc, dec}()` 移出 core.c、3/3 竞态修复。
- **2026-12-14（今天）**：Li kunyu 在 Hygon 7447v（Model 7，384 逻辑核）上实测 patch 1/3 通过并给 `Tested-by`；无新版本、无维护者新回复。

## Maintainer 意见与讨论焦点

- **Vincent Guittot（sched/fair 维护者）**：v8/v11 对 1/3 wrapper 补丁给 `Reviewed-by`；此前坚持保留 `sched_uclamp_used` static key 以避免对未启用 uclamp 的用户引入开销，并就 `init_uclamp_rq()` 的 `memset` + `uclamp_rq_set()` 示意回「Yes, this should be ok」。今日无新发言。
- **Christian Loehle（Arm，社区 reviewer）**：早期对设计给出关键反馈（依赖 `p->uclamp_se.active`、`WRITE_ONCE`），并给出 MeteorLake/Xeon/Orion 三平台对比数据；v9/v11 为 1/3 给 `Reviewed-by`；此前决定先取 patch 2 并配自己的 dequeue-only 修复，随后方向被其 `sched/uclamp: Fix dequeue accounting across static-key updates` 系列吸收。今日无新发言。
- **Li kunyu（测试者）**：今天在 Hygon 7447v（Model 7，384 逻辑核）上测试 patch 1/3，报告「everything worked as expected」，给 `Tested-by`。非维护者。
- **Qais Yousef（作者）**：v11 未改设计，仅重发并收集 test tag；2/3、3/3 仍待调度维护者评审。
- 无 NAK、无新争议；未决焦点是 2/3（把 uclamp 计数移到各调度类 enqueue/dequeue 路径）与 3/3（接受 static key 竞态并在进 idle 时校正的取舍）尚未获得维护者明确 ack。

## 合入评估

*likelihood=medium*。系列已迭代到 v11，3 补丁结构稳定：1/3 纯整理已集齐三枚 `Reviewed-by` 并新增 Hygon 7447v 的 `Tested-by`，具备单独被收取的条件；2/3 与 3/3 是实质行为改动（把 uclamp 记账移入各调度类路径、在进入 idle 时纠正 static key 竞态），目前仅有社区 reviewer 意见，尚无调度维护者明确 review/ack，且 3/3 涉及曾出现 `WARN_ON_ONCE(!bucket->tasks)` 与跨配置编译问题的敏感路径。*blocking_issues*：① 2/3、3/3 缺调度维护者 review；② 3/3 依赖「接受 static key 竞态 + 进 idle 校正」的方案，需要维护者确认可接受。*next_action*：Qais 推动 Peter/Ingo/Vincent 评审 2/3、3/3（或先把 1/3 单独收取），并回应可能的新 review。

## 效果评估

今天无新增性能数据。Li kunyu 的反馈是功能性验证（Hygon 7447v 上 patch 1/3 行为符合预期），非数字基准。此前记录的数据仍为：Christian Loehle 的 MeteorLake/Xeon/Orion 对比（always-on `uclamp_is_used()` 在 `pipe-processes` usec_per_op、`tcp-stream-64`、部分 schbench wakeup_p99 回退；dequeue-only fix 基本中性且 MeteorLake/Xeon wakeup_p99 明显改善）；Vincent Guittot 的 dragonboard rb5 数据（-0.7% / -1.85% / -6.53%）。

## 我可以参与的点

- **review**：重点评审 2/3 把 `uclamp_rq_inc/dec()` 从 core.c 移到 fair/rt/ext enqueue/dequeue 路径的覆盖完整性（throttled/`sched_delayed`/delayed enqueue 等路径是否都配平），这是系列合入的主要未决点。
- **testing**：在 `CONFIG_UCLAMP_TASK_GROUP=y` 与 `CONFIG_CGROUP_SCHED=n`、`CONFIG_CFS_BANDWIDTH=n` 等组合下复测 v11 三补丁（含开关 `sched_uclamp_used` 的竞态窗口），补充除 Hygon 7447v 外的平台证据。
- **testing**：复跑 Christian 的 MeteorLake/Xeon/Orion 基准（pipe-processes、tcp-stream-64、schbench）验证 2/3 配对后的性能中性。
- **discussion**：在列表推动把已成熟的 1/3 与尚待评审的 2/3、3/3 分开收取。

## 参考链接

- Li kunyu 的 Tested-by（今天）: https://lore.kernel.org/all/6ff464a2-e7b7-4e2c-8063-ab893c59969c@open-hieco.net/
- v11 patch 1/3（被回复）: https://lore.kernel.org/all/20261213084820.388080-2-qyousef@layalina.io/
- v11 patch 2/3: https://lore.kernel.org/all/20261213084820.388080-3-qyousef@layalina.io/
- v11 patch 3/3: https://lore.kernel.org/all/20261213084820.388080-4-qyousef@layalina.io/
- v10 patch 1/3（前版）: https://lore.kernel.org/all/20261130135026.163835-2-qyousef@layalina.io/
- tip-bot commit / stable backport: 未获取到
