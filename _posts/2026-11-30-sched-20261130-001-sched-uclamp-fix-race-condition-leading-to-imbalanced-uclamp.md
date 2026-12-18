---
id: sched-20261130-001
date: '2026-11-30'
subject: 'sched/uclamp: Fix race condition leading to imbalanced uclamp_rq'
subsystem: sched
type: fix
status: under_review
severity: medium
thread_root_msgid: <20261130135026.163835-1-qyousef@layalina.io>
lore_url: https://lore.kernel.org/all/20261130135026.163835-2-qyousef@layalina.io/
authors:
- Qais Yousef
maintainers_involved:
- Vincent Guittot
current_version: v10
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
upstream_commit: null
fixes_commit: 46609ce22703
merged_branch: null
merge_assessment:
  likelihood: medium
  blocking_issues:
  - 2/3、3/3 尚无调度维护者 review
  - little 核性能回退与 CONFIG_UCLAMP_TASK_GROUP WARN 缺 v10 复测数据
  - v10 的 task_is_throttled 跨配置修复需 CI 确认
  - 与 Christian dequeue-only 系列的路线取舍/顺序未定
  next_action: Peter/Christian 评审 v10 2/3、3/3 并给出路线取舍；作者补小核与 group 配置测试数据
contribution_opportunities:
- kind: testing
  description: 在 CONFIG_CGROUP_SCHED=n、!CONFIG_CFS_BANDWIDTH、CONFIG_UCLAMP_TASK_GROUP=y
    与 big.LITTLE 上复跑 v10，验证 lkp 报错消失、WARN 消失与回退收窄
- kind: review
  description: 审阅 v10 3/3 中 task_is_throttled 的声明/定义矩阵及 uclamp_update_active 跳过 throttled/delayed
    任务后的 active 一致性
- kind: discussion
  description: 在 v10 与 Christian dequeue-only 系列间给合入顺序建议，协调 stable 回合依赖
generated_at: '2026-11-30T23:59:00+08:00'
source_email_count: 11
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
- <a class="article-ref" href="/lkm/2026/11/30/sched-20261130-001-sched-uclamp-fix-race-condition-leading-to-imbalanced-uclamp.html">sched-20261130-001</a>（今天）：**v9 发出后 44 分钟内又连发 v10**——v9 1/3 新增 Christian Loehle `Reviewed-by`；lkp 对 v9 3/3 报出两轮编译警告（`!CONFIG_CFS_BANDWIDTH` 下 `bool task_is_throttled()` 未声明为 `static`，s390-allnoconfig / nios2-allnoconfig，clang 24 与 gcc 11.5），Qais 贴出修正 diff（挪到 `#endif` 前并把 `!CONFIG_CGROUP_SCHED` 下的 stub 放进 `sched.h`），随后 lkp 又报 `CONFIG_CGROUP_SCHED=n` 下 `uclamp_update_active()` 找不到 `task_is_throttled` 的编译错误（powerpc-randconfig-1001）；最终 **v10** 把 `task_is_throttled()` 导出并补齐 `!CONFIG_CGROUP_SCHED` 的 inline stub，1/3 带上 Christian 的 `Reviewed-by`。2/3、3/3 仍待调度维护者 review。

## 背景与问题

（承接 <a class="article-ref" href="/lkm/2026/11/02/sched-20261102-021-sched-uclamp-fix-race-condition-leading-to-imbalanced-uclamp.html">sched-20261102-021</a> → <a class="article-ref" href="/lkm/2026/11/03/sched-20261103-016-sched-uclamp-fix-race-condition-leading-to-imbalanced-uclamp.html">sched-20261103-016</a> → <a class="article-ref" href="/lkm/2026/11/21/sched-20261121-009-sched-uclamp-fix-race-condition-leading-to-imbalanced-uclamp.html">sched-20261121-009</a> → <a class="article-ref" href="/lkm/2026/11/26/sched-20261126-002-sched-uclamp-fix-race-condition-leading-to-imbalanced-uclamp.html">sched-20261126-002</a> → <a class="article-ref" href="/lkm/2026/11/29/sched-20261129-006-sched-uclamp-fix-race-condition-leading-to-imbalanced-uclamp.html">sched-20261129-006</a>）static key `sched_uclamp_used` 非原子翻转使各 CPU/调用点对 `uclamp_is_used()` 返回不一致，`uclamp_rq_inc` 与 `dec` 不对称（inc 无 dec 会留下损坏的 uclamp_rq；dec 无 inc 按代码注释安全）；同时 CFS/RT 带宽节流绕开 core enqueue/dequeue 造成 partial-dequeue 计数错乱。v6 起方案收敛为 3 补丁：1/3 wrapper 化、2/3 把 uclamp 计数与 `nr_running` 结构性配对、3/3 接受 static key 竞态并在进入 idle 时校正。v7/page 之后 Christian 在 `CONFIG_UCLAMP_TASK_GROUP=y` 下仍复现 `WARN_ON_ONCE(!bucket->tasks)`；v8 3/3 增补了 `uclamp_update_active()` 对未排队任务 stale active flag 的清理。v9/v10 未改变设计，只修 v9 引入的 `task_is_throttled()` 跨配置编译问题：v9 3/3 把 `task_is_throttled()` 从 `static` 改为外部可见以便 `core.c` 的 `uclamp_update_active()` 调用，但在 `!CONFIG_CFS_BANDWIDTH` 分支留下无 `static` 定义、在 `!CONFIG_CGROUP_SCHED` 下完全没有声明，分别触发 `-Wmissing-prototypes`-类警告与编译错误。

## 技术方案

v10 共 3 补丁，与 v9 相比 3/3 把 `task_is_throttled()` 的声明/定义跨配置补全（`kernel/sched/{core,idle,fair,rt,sched.h}`、`ext/ext.c`）：

- **1/3 `sched/uclamp: Use wrappers instead of open coding UCLAMP_FLAG_IDLE`**：新增 `uclamp_rq_set_idle()` / `uclamp_rq_clear_idle()` 并在 `uclamp_idle_value()`、`uclamp_idle_reset()`、`uclamp_rq_inc()`、`uclamp_rq_reinc_id()`、`init_uclamp_rq()` 使用。v10 保留 `Reviewed-by: Kayra Cizmeci`、`Reviewed-by: Vincent Guittot`，并新增 `Reviewed-by: Christian Loehle`。
- **2/3 `sched/uclamp: Move uclamp_rq_{inc, dec}() from core.c`**：`uclamp_rq_inc/dec()` 改为非 inline 并在 fair/rt/ext 的 enqueue/dequeue 路径调用（fair 在 `!p->se.sched_delayed || (flags & ENQUEUE_DELAYED)` 分支、rt 在 `inc_rt_tasks()/dec_rt_tasks()` 仅对 task entity、ext 在 `enqueue_task_scx()/dequeue_task_scx()`），删除 `sched_class->uclamp_enabled`、`uclamp_is_used()` 之外的守卫、`sched_delayed` 守卫与 `flags` 参数。
- **3/3 `sched/uclamp: Fix race condition leading to imbalanced uclamp_rq`**：
  - `init_uclamp_rq()` 改为非 static，初始化改为 `memset(uc_rq[clamp_id].bucket, 0, ...)` + `uclamp_rq_set(rq, clamp_id, uclamp_none(clamp_id))`（保证 `WRITE_ONCE()`，满足 KCSAN）；
  - `set_next_task_idle()` 中 `if (uclamp_is_used() && !rq->nr_running && unlikely(!uclamp_rq_is_idle(rq))) init_uclamp_rq(rq);`；
  - `uclamp_update_active()` 若 `!task_on_rq_queued(p) || p->se.sched_delayed || task_is_throttled(p)`，清 `p->uclamp[clamp_id].active` 后 `goto unlock`；
  - v10 新增：在 `sched.h` 的 `!CONFIG_CGROUP_SCHED` 段增加 `static inline bool task_is_throttled(struct task_struct *p) { return false; }`（与 `extern bool task_is_throttled(struct task_struct *p);` 配对），`task_is_throttled()` 的 `!CONFIG_CFS_BANDWIDTH` 定义从 `dequeue_throttled_task()` 附近移到 `cfs_task_bw_constrained()` 之后并去掉误放的未声明 `bool task_is_throttled(...)`，从而修复 lkp 的警告与错误。
  - `Reported-by: Wei Wang`、`Fixes: 46609ce22703 ("sched/uclamp: Protect uclamp fast path code with static key")`。

## 版本演进与当前进展

*current_version: v10（2026-11-30，`<20261130135026.163835-2-qyousef@layalina.io>` 等，3 补丁）*。

- v5（2026-11-03，4 补丁）→ v6（2026-11-21，3 补丁）→ v7（2026-11-26，3 补丁）→ v8（2026-11-29，3 补丁）：结构收敛为 wrapper / 移出 core.c 配对 / idle 校正。
- **2026-11-30 02:40（v9，`<20261129184052.15594-2-qyousef@layalina.io>`）**：3 补丁发出；1/3 获 Christian Loehle `Reviewed-by`（`<ff6c2384-dafc-4b4e-accb-62088bf19f80@arm.com>`）。
- **2026-11-30 07:03 / 07:24 / 10:42**：lkp 连报两轮 `task_is_throttled` 非 static 警告（s390-allnoconfig、nios2-allnoconfig，`-Wmissing-prototypes` 类）与一轮 `!CONFIG_CGROUP_SCHED` 下 `uclamp_update_active()` 编译错误（powerpc-randconfig-1001）；Qais 07:42 贴出修正 diff（将 `bool task_is_throttled()` 移到 `cfs_task_bw_constrained()` 后、并在 `sched.h` `!CONFIG_CGROUP_SCHED` 段补 inline stub），称「This was also caught by Sashiko」。
- **2026-11-30 21:50（v10，`<20261130135026.163835-2-qyousef@layalina.io>`）**：发出 v10 三补丁，3/3 补上 `task_is_throttled()` 导出与两处配置 stub；1/3 增加 Christian 的 `Reviewed-by`。

## Maintainer 意见与讨论焦点

- **Christian Loehle（reviewer）**：对 v9 1/3 给出 `Reviewed-by`（`Signed-off-by` 链中带其标签）；此前对方案路线的顾虑（always-on 回退、group 配置 WARN）仍由 Qais 的 3/3 idle 校正与 active flag 清理回应。
- **Vincent Guittot（sched/fair 维护者）**：v8 起保留对 1/3 的 `Reviewed-by`；此前坚持保留 static key 并给出 rb5 数据。
- **Peter Zijlstra（sched 维护者）**：本日未见对 v9/v10 的新回复；此前在 RESEND 线程同意先 pick up Christian 的 dequeue-only 系列。
- **kernel test robot（lkp）**：本日四封构建报告（两封 warning、一封 error，以及 v10 前的 warning）均指向 `task_is_throttled()` 的跨配置声明，已由作者在回复与 v10 中修复；v10 刚发出，尚无新的 build 结果。
- 未决焦点：2/3（移出 core.c 配对 nr_running）与 3/3（idle 校正）仍缺调度维护者 review；v9 引入的 `task_is_throttled()` 跨配置问题是否在 v10 完全解决仍需 lkp/CI 验证。

## 合入评估

*likelihood=medium*。v10 修复了 v9 的构建阻塞并把 1/3 的 Reviewed-by 凑齐（Kayra、Vincent、Christian 三人），3/3 的竞态与 bucket 清理逻辑自 v8 起未再遭维护者反对；但 2/3、3/3 仍无调度核心维护者 review，此前 little 核 -6.53% 回退与 `CONFIG_UCLAMP_TASK_GROUP=y` WARN 的 v10 复测数据缺失，且与 Christian dequeue-only 系列的路线取舍尚未最终定。*blocking_issues*：① 2/3、3/3 无调度维护者 review；② 小核性能回退与 group 配置 WARN 缺 v10 复测；③ v9/v10 的 `task_is_throttled` 跨配置修复需 CI 确认；④ 与 dequeue-only 系列的合入顺序未定。*next_action*：Peter/Christian 评审 v10 2/3、3/3 并确认路线；作者补 big.LITTLE 与 `CONFIG_UCLAMP_TASK_GROUP=y` 数据。

## 效果评估

本日无新性能数据；构建侧结果如下（均来自 lkp 邮件）：
- v9 3/3：s390-allnoconfig + clang 24.0.0git 报 `kernel/sched/fair.c:7948:1: warning: declare 'static' if the function is not intended to be used outside of this translation unit`（`bool task_is_throttled(...)`）；nios2-allnoconfig + nios2-linux-gcc 11.5.0 报同类警告。
- v9 3/3：powerpc-randconfig-1001-20261130 + powerpc-linux-gcc 12.5.0 报 `kernel/sched/core.c:1982: task_is_throttled` 未声明错误（`cc1: some warnings being treated as errors`）。
量化性能仍沿用此前记录：Vincent 在 dragonboard rb5 上测得 v6 1/3 的 `perf sched pipe -T` 回退（big -0.7%、medium -1.85%、little -6.53%）；Christian 三平台对比显示 always-on 有 1.42%–15.31% 量级回退、dequeue-only 基本中性并改善部分 schbench wakeup_p99；本日无 v9/v10 新数字。

## 我可以参与的点

- **testing**：在 `CONFIG_CGROUP_SCHED=n`、`!CONFIG_CFS_BANDWIDTH`、`CONFIG_UCLAMP_TASK_GROUP=y` 与 big.LITTLE（rb5/Orion）上编译并运行 v10，确认 lkp 的 warning/error 消失、WARN_ON_ONCE 不再复现、little 核回退是否收窄。
- **review**：核对 v10 3/3 中 `task_is_throttled()` 的声明/定义矩阵（CGROUP_SCHED/CFS_BANDWIDTH 四种组合）以及 `uclamp_update_active()` 跳过 throttled/delayed 任务后的 active 一致性。
- **discussion**：在 v10 与 Christian dequeue-only 系列之间给出合入顺序建议，帮助维护者决定先收哪套及 stable 依赖。

## 参考链接

- v8 1/3（前序）: https://lore.kernel.org/all/20261129021748.8707-2-qyousef@layalina.io/
- v9 1/3: https://lore.kernel.org/all/20261129184052.15594-2-qyousef@layalina.io/
- v9 2/3: https://lore.kernel.org/all/20261129184052.15594-3-qyousef@layalina.io/
- v9 3/3: https://lore.kernel.org/all/20261129184052.15594-4-qyousef@layalina.io/
- Christian Loehle Reviewed-by (v9 1/3): https://lore.kernel.org/all/ff6c2384-dafc-4b4e-accb-62088bf19f80@arm.com/
- lkp warning (s390-allnoconfig): https://lore.kernel.org/all/20261130065142.jL2yjqPL-lkp@intel.com/
- lkp warning (nios2-allnoconfig): https://lore.kernel.org/all/20261130072230.6mbHPGsN-lkp@intel.com/
- Qais 修复 diff: https://lore.kernel.org/all/awy2AZTSruULXO-e@aerith/
- lkp error (powerpc-randconfig): https://lore.kernel.org/all/20261130101002.Z9w2mfyr-lkp@intel.com/
- v10 1/3: https://lore.kernel.org/all/20261130135026.163835-2-qyousef@layalina.io/
- v10 2/3: https://lore.kernel.org/all/20261130135026.163835-3-qyousef@layalina.io/
- v10 3/3: https://lore.kernel.org/all/20261130135026.163835-4-qyousef@layalina.io/
- v10 cover: https://lore.kernel.org/all/20261130135026.163835-1-qyousef@layalina.io/
