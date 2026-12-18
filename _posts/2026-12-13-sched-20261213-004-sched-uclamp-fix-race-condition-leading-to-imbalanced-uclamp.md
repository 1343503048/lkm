---
id: sched-20261213-004
date: '2026-12-13'
subject: 'sched/uclamp: Fix race condition leading to imbalanced uclamp_rq'
subsystem: sched
type: fix
status: under_review
severity: medium
thread_root_msgid: <20261213084820.388080-1-qyousef@layalina.io>
lore_url: https://lore.kernel.org/all/20261213084820.388080-4-qyousef@layalina.io/
authors:
- Qais Yousef
maintainers_involved:
- Vincent Guittot
- Christian Loehle
current_version: v11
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
- version: v7
  msgid: <20261126012836.15205-2-qyousef@layalina.io>
  date: '2026-11-26'
  summary: 3 补丁：init_uclamp_rq 改 memset+uclamp_rq_set 并在 set_next_task_idle 校正；wrapper
    化；移出 core.c 配对 nr_running
  review_outcome: Christian 决定只取 patch 2 配自己的 dequeue-only 修复
- version: v8
  msgid: <20261129021748.8707-2-qyousef@layalina.io>
  date: '2026-11-29'
  summary: 3 补丁重排：wrapper、移出 core.c 配对、竞态修复 + active flag 清理
  review_outcome: 1/3 获 Kayra/Vincent Reviewed-by；2/3、3/3 待维护者 review
- version: v9
  msgid: <20261129184052.15594-2-qyousef@layalina.io>
  date: '2026-11-30'
  summary: 3 补丁：v8 内容重发，1/3 新增 Christian Reviewed-by；3/3 导出 task_is_throttled 供 core.c
    调用
  review_outcome: lkp 报两轮 task_is_throttled 非 static 警告与一轮 !CONFIG_CGROUP_SCHED 编译错误；作者贴修正
    diff 后发 v10
- version: v10
  msgid: <20261130135026.163835-2-qyousef@layalina.io>
  date: '2026-11-30'
  summary: 3 补丁：修复 task_is_throttled 跨配置声明与 stub，1/3 带 Christian Reviewed-by
  review_outcome: 刚发出，尚无新 review 或 CI 结果
- version: v11
  msgid: <20261213084820.388080-2-qyousef@layalina.io>
  date: '2026-12-13'
  summary: 3 补丁：1/3 wrapper 带 Kayra/Vincent/Christian R-b；2/3 uclamp_rq_{inc,dec}
    移出 core.c 配对 fair/rt/ext；3/3 竞态修复新增 dl_task(p) stale active 跳过与 idle 路径注释
  review_outcome: 1/3 已获三人 Reviewed-by；2/3、3/3 今日缓存暂无新 human review 或 lkp 结果
upstream_commit: null
fixes_commit: 46609ce22703
merged_branch: null
merge_assessment:
  likelihood: medium
  blocking_issues:
  - 2/3、3/3 尚无调度维护者 review
  - little 核性能回退与 CONFIG_UCLAMP_TASK_GROUP WARN 缺 v11 复测数据
  - v11 的 task_is_throttled 跨配置修复与新增 dl_task(p) 分支需 CI/维护者确认
  - 与 Christian dequeue-only 系列的路线取舍/合入顺序未定
  next_action: Peter/Christian 评审 v11 2/3、3/3 并给出路线取舍；作者补小核与 group 配置复测数据；关注 lkp 对
    v11 构建结果
contribution_opportunities:
- kind: testing
  description: 在 CGROUP_SCHED=n、!CONFIG_CFS_BANDWIDTH、CONFIG_UCLAMP_TASK_GROUP=y 与
    big.LITTLE 上复跑 v11，并构造竞态后切 DL 的 dl_task(p) 场景
- kind: review
  description: 审阅 v11 3/3 中 task_is_throttled 声明/定义矩阵、uclamp_update_active 跳过四类任务后的
    active 一致性与强制 idle 路径重置
- kind: discussion
  description: 在 v11 与 Christian dequeue-only 系列间给合入顺序建议，协调 stable 回合依赖
generated_at: '2026-12-13T23:59:00+08:00'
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
- sched-20261129-006
- sched-20261130-001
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
- <a class="article-ref" href="/lkm/2026/11/23/sched-20261123-005-sched-uclamp-fix-race-condition-leading-to-imbalanced-uclamp.html">sched-20261123-005</a>：Christian Loehle 对 v6 1/3 给出设计反馈——可依赖 `p->uclamp_se.active` 无条件 decrement；提醒 `init_uclamp_rq()` 至少对 `.value` 用 `WRITE_ONCE()`。
- <a class="article-ref" href="/lkm/2026/11/24/sched-20261124-007-sched-uclamp-fix-race-condition-leading-to-imbalanced-uclamp.html">sched-20261124-007</a>：围绕「`sched_uclamp_used` static key 是否应移除」争论——Christian 认为 static key 检查几乎免费，Vincent Guittot 坚持 static key 为不启用 uclamp 的用户避免开销；Qais 给出 `init_uclamp_rq()` 改用 `memset(bucket, 0)` + `uclamp_rq_set()` 的示意，Vincent 回「Yes, this should be ok」。
- <a class="article-ref" href="/lkm/2026/11/25/sched-20261125-019-sched-uclamp-fix-race-condition-leading-to-imbalanced-uclamp.html">sched-20261125-019</a>：Christian Loehle 给出 MeteorLake / Xeon / Orion 三平台对比（mainline vs dequeue-only fix vs always-on `uclamp_is_used()`）：always-on 在 `pipe-processes` usec_per_op、`tcp-stream-64`、部分 schbench wakeup_p99 出现明确回退，dequeue-only fix 基本中性且 MeteorLake/Xeon 的 wakeup_p99 明显改善；提出把 active check 上移到 `uclamp_rq_dec()` 可消除回退。
- <a class="article-ref" href="/lkm/2026/11/26/sched-20261126-002-sched-uclamp-fix-race-condition-leading-to-imbalanced-uclamp.html">sched-20261126-002</a>：**v7 发出（3 补丁）**——1/3 `init_uclamp_rq()` 用 `memset(bucket,0)` + `uclamp_rq_set()` 并在 `set_next_task_idle()` 校正；2/3 wrapper 化；3/3 移出 core.c 并与 nr_running 配对、删 `sched_delayed` 守卫与 `flags` 参数。Vincent 给 dragonboard rb5 数据（-0.7% / -1.85% / -6.53%）；Christian 报告 `CONFIG_UCLAMP_TASK_GROUP=y` 下 `WARN_ON_ONCE(!bucket->tasks)`。
- <a class="article-ref" href="/lkm/2026/11/27/sched-20261127-006-sched-uclamp-move-uclamp-rq-inc-dec-from-core-c.html">sched-20261127-006</a>：v7 3/3 线程中 Christian 决定先只取 patch 2 并配自己的 dequeue-only 修复；Qais 回复「Sounds good」，方向被 Christian 的 `sched/uclamp: Fix dequeue accounting across static-key updates` 系列吸收。
- <a class="article-ref" href="/lkm/2026/11/29/sched-20261129-006-sched-uclamp-fix-race-condition-leading-to-imbalanced-uclamp.html">sched-20261129-006</a>：**v8 发出（3 补丁，重新排序）**——1/3 wrapper（Kayra Cizmeci、Vincent Guittot `Reviewed-by`）；2/3 `uclamp_rq_{inc, dec}()` 移出 core.c 并配对 fair/rt/ext enqueue/dequeue；3/3 竞态修复（`init_uclamp_rq()` 非 static、idle 路径校正、`uclamp_update_active()` 跳过未排队任务清 stale active flag，`Reported-by: Wei Wang`、`Fixes: 46609ce22703`）。
- <a class="article-ref" href="/lkm/2026/11/30/sched-20261130-001-sched-uclamp-fix-race-condition-leading-to-imbalanced-uclamp.html">sched-20261130-001</a>：**v9 发出后 44 分钟内又连发 v10**——v9 1/3 新增 Christian Loehle `Reviewed-by`；lkp 对 v9 3/3 报出两轮编译警告与一轮 `!CONFIG_CGROUP_SCHED` 编译错误；最终 v10 把 `task_is_throttled()` 导出并补齐 `!CONFIG_CGROUP_SCHED` 的 inline stub，1/3 带上 Christian 的 `Reviewed-by`。2/3、3/3 仍待调度维护者 review。
- <a class="article-ref" href="/lkm/2026/12/13/sched-20261213-004-sched-uclamp-fix-race-condition-leading-to-imbalanced-uclamp.html">sched-20261213-004</a>（今天）：**v11 发出（3 补丁）**——1/3 wrapper（保留 Kayra Cizmeci、Vincent Guittot、Christian Loehle 三人的 `Reviewed-by`）；2/3 把 `uclamp_rq_{inc, dec}()` 移出 core.c 并配对 fair/rt/ext；3/3 竞态修复，相对 v10 在 `uclamp_update_active()` 的跳过条件中新增 `dl_task(p)`（DL 任务不更新 rq uclamp，清 stale active flag 而不 decrement 可能已复位的 rq），并在 `set_next_task_idle()` 补充对强制 idle 路径的注释。无 cover/修改说明在今日缓存（未获取到），无新 review/CI 回复。

## 背景与问题

（承接 <a class="article-ref" href="/lkm/2026/11/02/sched-20261102-021-sched-uclamp-fix-race-condition-leading-to-imbalanced-uclamp.html">sched-20261102-021</a> → <a class="article-ref" href="/lkm/2026/11/03/sched-20261103-016-sched-uclamp-fix-race-condition-leading-to-imbalanced-uclamp.html">sched-20261103-016</a> → <a class="article-ref" href="/lkm/2026/11/21/sched-20261121-009-sched-uclamp-fix-race-condition-leading-to-imbalanced-uclamp.html">sched-20261121-009</a> → <a class="article-ref" href="/lkm/2026/11/26/sched-20261126-002-sched-uclamp-fix-race-condition-leading-to-imbalanced-uclamp.html">sched-20261126-002</a> → <a class="article-ref" href="/lkm/2026/11/29/sched-20261129-006-sched-uclamp-fix-race-condition-leading-to-imbalanced-uclamp.html">sched-20261129-006</a> → <a class="article-ref" href="/lkm/2026/11/30/sched-20261130-001-sched-uclamp-fix-race-condition-leading-to-imbalanced-uclamp.html">sched-20261130-001</a>）static key `sched_uclamp_used` 非原子翻转使各 CPU/调用点对 `uclamp_is_used()` 返回不一致，`uclamp_rq_inc` 与 `dec` 不对称（inc 无 dec 会留下损坏的 uclamp_rq；dec 无 inc 按代码注释安全）；同时 CFS/RT 带宽节流绕开 core enqueue/dequeue 造成 partial-dequeue 计数错乱。v6 起方案收敛为 3 补丁：1/3 wrapper 化、2/3 把 uclamp 计数与 `nr_running` 结构性配对、3/3 接受 static key 竞态并在进入 idle 时校正。v7 之后 Christian 在 `CONFIG_UCLAMP_TASK_GROUP=y` 下仍复现 `WARN_ON_ONCE(!bucket->tasks)`；v8 3/3 增补了 `uclamp_update_active()` 对未排队任务 stale active flag 的清理；v9/v10 未改变设计，只修 v9 引入的 `task_is_throttled()` 跨配置编译问题。v11 延续同一设计，3/3 进一步把「漏掉 `uclamp_rq_dec()` 后 stale active flag 被提升/切换到 DL」的场景纳入 `uclamp_update_active()` 的跳过条件（新增 `dl_task(p)`），因为 DL 不更新 rq uclamp，只应清 active flag 而不应对可能已复位的 rq 做 decrement。

## 技术方案

v11 共 3 补丁（`kernel/sched/{core,idle,fair,rt,sched.h}`、`ext/ext.c`），与 v10 的差异主要在 3/3 的 DL task 处理及注释：

- **1/3 `sched/uclamp: Use wrappers instead of open coding UCLAMP_FLAG_IDLE`**：新增 `uclamp_rq_set_idle()` / `uclamp_rq_clear_idle()` 并在 `uclamp_idle_value()`、`uclamp_idle_reset()`、`uclamp_rq_inc()`、`uclamp_rq_reinc_id()`、`init_uclamp_rq()` 使用，替换各处 `rq->uclamp_flags & UCLAMP_FLAG_IDLE` 开写。补丁带 `Reviewed-by: Kayra Cizmeci`、`Reviewed-by: Vincent Guittot`、`Reviewed-by: Christian Loehle`；diff 2 文件 +17/−7。
- **2/3 `sched/uclamp: Move uclamp_rq_{inc, dec}() from core.c`**：`uclamp_rq_inc/dec()` 改为非 inline 并在 fair/rt/ext 的 enqueue/dequeue 路径调用（fair 在 `!p->se.sched_delayed || (flags & ENQUEUE_DELAYED)` 分支、rt 在 `inc_rt_tasks()/dec_rt_tasks()` 仅对 task entity、ext 在 `enqueue_task_scx()/dequeue_task_scx()`），删除 `sched_class->uclamp_enabled`、`sched_delayed` 守卫与 `flags` 参数；core.c 的 enqueue/dequeue 路径移除原 `uclamp_rq_inc/dec` 调用并保留说明注释。diff 5 文件 +28/−42。
- **3/3 `sched/uclamp: Fix race condition leading to imbalanced uclamp_rq`**：
  - `init_uclamp_rq()` 改为非 static 导出，初始化改为 `memset(uc_rq[clamp_id].bucket, 0, ...)` + `uclamp_rq_set(rq, clamp_id, uclamp_none(clamp_id))`（确保 `WRITE_ONCE()`，满足 KCSAN）；
  - `set_next_task_idle()` 中 `if (uclamp_is_used() && !rq->nr_running && unlikely(!uclamp_rq_is_idle(rq))) init_uclamp_rq(rq);`，注释说明 static key 竞态导致 inc/dec 失衡时在每次进入 idle 校正为短暂状态，并提醒注意「仍有任务排队却被迫 idle」的路径；
  - `uclamp_update_active()` 若 `!task_on_rq_queued(p) || p->se.sched_delayed || task_is_throttled(p) || dl_task(p)`，清 `p->uclamp[clamp_id].active` 后 `goto unlock`；v11 新增的 `dl_task(p)` 对应注释：static key 竞态漏掉 `uclamp_rq_dec()` 的任务可能在 stale active flag 下被 boost/切换为 DL，而 DL 不更新 rq uclamp，因此只清 flag、不 decrement 可能已复位的 rq；
  - `task_is_throttled()` 导出（`sched.h` 加 `extern` 声明与 `!CONFIG_CGROUP_SCHED` 的 inline stub；`fair.c` 在 `CONFIG_CFS_BANDWIDTH` 分支去掉 `static`、在 `!CONFIG_CFS_BANDWIDTH` 分支提供返回 false 的非 static 定义），修复 v9 的 `-Wmissing-prototypes` 与 `!CONFIG_CGROUP_SCHED` 编译错误；
  - `Reported-by: Wei Wang`、`Fixes: 46609ce22703 ("sched/uclamp: Protect uclamp fast path code with static key")`；diff 4 文件 +47/−6。

## 版本演进与当前进展

*current_version: v11（2026-12-13，`<20261213084820.388080-2-qyousef@layalina.io>`、`<20261213084820.388080-3-qyousef@layalina.io>`、`<20261213084820.388080-4-qyousef@layalina.io>`，3 补丁）*。

- v5（2026-11-03，4 补丁）→ v6（2026-11-21，3 补丁）→ v7（2026-11-26，3 补丁）→ v8（2026-11-29，3 补丁）：结构收敛为 wrapper / 移出 core.c 配对 / idle 校正。
- 2026-11-30：v9 发出后 lkp 连报 `task_is_throttled` 非 static 警告与 `!CONFIG_CGROUP_SCHED` 编译错误；同日 v10 修复跨配置声明/stub，1/3 保留 Christian 的 `Reviewed-by`。
- **2026-12-13（今天）**：16:48 发出 v11 三补丁——1/3 仍为 wrapper 化并带 Kayra/Vincent/Christian 三人 `Reviewed-by`；2/3 为移出 core.c 配对 fair/rt/ext；3/3 竞态修复新增 `dl_task(p)` 跳过条件与 DL 说明、扩展 idle 路径注释。今日缓存中无 cover letter、无 lkp 构建报告、无人类 reviewer 对 2/3 或 3/3 的新回复。

## Maintainer 意见与讨论焦点

- **Vincent Guittot（sched/fair 维护者）**：在 v11 1/3 的 `Reviewed-by` 链中（`Reviewed-by: Vincent Guittot <vincent.guittot@linaro.org>`）；此前坚持保留 static key 并给出 dragonboard rb5 数据。今天未对 2/3、3/3 表态。
- **Christian Loehle（sched/uclamp 贡献者/维护者）**：在 v11 1/3 的 `Reviewed-by` 链中（`Reviewed-by: Christian Loehle <christian.loehle@arm.com>`）；此前决定先只取 patch 2 配自己的 dequeue-only 修复，并指出 `CONFIG_UCLAMP_TASK_GROUP=y` 下 WARN。今天未对 2/3、3/3 表态。
- **Kayra Cizmeci（reviewer）**：在 v11 1/3 的 `Reviewed-by` 链中（`Reviewed-by: Kayra Cizmeci <kayracizmeci@gmail.com>`）；此前建议删除冗余 active 检查等。
- **Peter Zijlstra（sched 维护者）**：本日缓存未见对 v11 的新回复；此前同意先 pick up Christian 的 dequeue-only 系列。
- 未决焦点：2/3（移出 core.c 配对 nr_running）与 3/3（idle 校正 + `uclamp_update_active()` 跳过 queued/delayed/throttled/DL 任务）仍缺调度维护者 review；新增的 `dl_task(p)` 分支是否覆盖所有 DL 切换路径、以及 `task_is_throttled()` 跨配置修复在 v11 上是否通过 CI 尚无新数据；与 Christian dequeue-only 系列的路线取舍/合入顺序仍未最终定。今日无 NAK。

## 合入评估

*likelihood=medium*。v11 1/3 已有 Kayra Cizmeci、Vincent Guittot、Christian Loehle 三人 `Reviewed-by`，3/3 沿用 v10 的 idle 校正与跨配置 `task_is_throttled()` 修复并增补 `dl_task(p)` stale active 处理，设计方向自 v8 起未再遭维护者反对；但 2/3、3/3 仍无调度核心维护者 review，此前小核性能回退与 `CONFIG_UCLAMP_TASK_GROUP=y` WARN 缺 v11 复测数据，且与 Christian dequeue-only 系列的合入顺序/路线取舍尚未最终定。

*blocking_issues*：
- 2/3、3/3 尚无调度维护者 review；
- 小核性能回退（rb5 little 约 −6.53% 等）与 `CONFIG_UCLAMP_TASK_GROUP=y` WARN 缺 v11 复测数据；
- v11 的 `task_is_throttled()` 跨配置修复与新 `dl_task(p)` 分支需 CI/维护者确认；
- 与 Christian dequeue-only 系列的路线取舍/合入顺序未定。

*next_action*：Peter/Christian 评审 v11 2/3、3/3 并确认路线；作者补 big.LITTLE 与 `CONFIG_UCLAMP_TASK_GROUP=y` 复测数据；关注 lkp 对 v11 的构建结果。

## 效果评估

本日无新性能或构建数据。沿用此前量化记录：Vincent Guittot 在 dragonboard rb5 上测得 v6 1/3 的 `perf sched pipe -T` 回退（big −0.7%、medium −1.85%、little −6.53%）；Christian Loehle 的三平台对比显示 always-on `uclamp_is_used()` 在 `pipe-processes` usec_per_op、`tcp-stream-64`、部分 schbench wakeup_p99 有 1.42%–15.31% 量级回退，dequeue-only 修复基本中性并改善部分 MeteorLake/Xeon schbench wakeup_p99。今天 v11 补丁只更新设计/类型处理，未随附新的 benchmark 或 WARN 复测结果。

## 我可以参与的点

- **testing**：在 `CONFIG_CGROUP_SCHED=n`、`!CONFIG_CFS_BANDWIDTH`、`CONFIG_UCLAMP_TASK_GROUP=y` 与 big.LITTLE（rb5/Orion）上编译并运行 v11，确认 lkp 的 warning/error 消失、WARN_ON_ONCE 不再复现、little 核回退是否收窄；并构造「static key 竞态漏 dec 的任务被 boost/切换为 DL」场景验证新增 `dl_task(p)` 分支。
- **review**：核对 v11 3/3 中 `task_is_throttled()` 的声明/定义矩阵（CGROUP_SCHED/CFS_BANDWIDTH 四种组合）、`uclamp_update_active()` 跳过 queued/delayed/throttled/DL 任务后的 active 一致性，以及 `set_next_task_idle()` 强制 idle（仍有任务排队）路径下 `init_uclamp_rq()` 重置是否安全。
- **discussion**：在 v11 与 Christian dequeue-only 系列之间给出合入顺序建议，推动确认 2/3、3/3 的路线与 stable 依赖。

## 参考链接

- v11 1/3（今天）: https://lore.kernel.org/all/20261213084820.388080-2-qyousef@layalina.io/
- v11 2/3（今天）: https://lore.kernel.org/all/20261213084820.388080-3-qyousef@layalina.io/
- v11 3/3（今天）: https://lore.kernel.org/all/20261213084820.388080-4-qyousef@layalina.io/
- v11 cover（re: 引用中，正文未在缓存）: https://lore.kernel.org/all/20261213084820.388080-1-qyousef@layalina.io/
- v11 3/3 引用的竞态讨论 [1]: https://lore.kernel.org/all/CANDhNCqyXsZ6G77z+9s=rTO6BZifRG9+hVxMTah+tAv6pB6h3w@mail.gmail.com/
- v10 cover: https://lore.kernel.org/all/20261130135026.163835-1-qyousef@layalina.io/
- v10 1/3: https://lore.kernel.org/all/20261130135026.163835-2-qyousef@layalina.io/
- v10 3/3: https://lore.kernel.org/all/20261130135026.163835-4-qyousef@layalina.io/
- v9 1/3: https://lore.kernel.org/all/20261129184052.15594-2-qyousef@layalina.io/
- tip-bot commit / stable backport: 未获取到
