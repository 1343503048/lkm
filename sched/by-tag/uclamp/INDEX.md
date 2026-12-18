# tag: uclamp

共 22 篇

- [sched-20261216-015](../../2026/12/sched-20261216-015-sched-uclamp-use-wrappers-instead-of-open-coding-uclamp-flag.md) `feature/under_review` — Qais Yousef 的 [PATCH v11 1/3] 用已有的 `uclamp_rq_is_idle()` 与新增的 set/clear wrapper 替换对 `rq->uclamp_flags` 中 `UCLAMP_FLAG_IDLE` 的直接位操作，属可读性清理、无行为变化。patch 1/3 已带 Kayra Cizmeci、Vincent Guittot、Christian Loe
- [sched-20261214-002](../../2026/12/sched-20261214-002-sched-uclamp-use-wrappers-instead-of-open-coding-uclamp-flag.md) `bug/medium/under_review` — 本文为增量更新，完整脉络见下。
- [sched-20261213-004](../../2026/12/sched-20261213-004-sched-uclamp-fix-race-condition-leading-to-imbalanced-uclamp.md) `fix/medium/under_review` — 本文为增量更新，完整脉络见下。
- [sched-20261130-001](../../2026/11/sched-20261130-001-sched-uclamp-fix-race-condition-leading-to-imbalanced-uclamp.md) `fix/medium/under_review` — 本文为增量更新，完整脉络见下。
- [sched-20261129-006](../../2026/11/sched-20261129-006-sched-uclamp-fix-race-condition-leading-to-imbalanced-uclamp.md) `fix/medium/under_review` — 本文为增量更新，完整脉络见下。
- [sched-20261129-005](../../2026/11/sched-20261129-005-sched-uclamp-fix-dequeue-accounting-across-static-key-update.md) `fix/medium/under_review` — 本文为增量更新，完整脉络见下。
- [sched-20261127-009](../../2026/11/sched-20261127-009-sched-uclamp-fix-dequeue-accounting-across-static-key-update.md) `fix/medium/under_review` — Christian Loehle 的 2 补丁系列修 uclamp static key 更新竞态导致的 rq uclamp 记账泄漏：enqueue 观察到 `sched_uclamp_used` 已启用并增加任务 uclamp bucket，而紧随其后的 dequeue 仍观察到 key 禁用而跳过减计数，留下 stale bucket 引用与 active bit，使任务睡眠/迁移后 rq 
- [sched-20261127-006](../../2026/11/sched-20261127-006-sched-uclamp-move-uclamp-rq-inc-dec-from-core-c.md) `fix/medium/under_review` — Qais Yousef 的 v7 系列（3/3）尝试把 `uclamp_rq_{inc, dec}()` 从 core.c 移出并与各类的 `nr_running` 记账配对（RT/Fair 节流时也能正确更新 rq uclamp 状态、去掉 `sched_delayed` 守卫）。当日 Christian Loehle 回复称 sashiko 的两条发现与 patch 1 无关且在他看来是真实问
- [sched-20261126-002](../../2026/11/sched-20261126-002-sched-uclamp-fix-race-condition-leading-to-imbalanced-uclamp.md) `fix/medium/under_review` — 本文为增量更新，完整脉络见下。
- [sched-20261125-019](../../2026/11/sched-20261125-019-sched-uclamp-fix-race-condition-leading-to-imbalanced-uclamp.md) `fix/medium/under_review` — 本文为增量更新，完整脉络见下。
- [sched-20261124-007](../../2026/11/sched-20261124-007-sched-uclamp-fix-race-condition-leading-to-imbalanced-uclamp.md) `fix/medium/under_review` — 本文为增量更新，完整脉络见下。
- [sched-20261123-005](../../2026/11/sched-20261123-005-sched-uclamp-fix-race-condition-leading-to-imbalanced-uclamp.md) `fix/medium/under_review` — 本文为增量更新，完整脉络见下。
- [sched-20261121-009](../../2026/11/sched-20261121-009-sched-uclamp-fix-race-condition-leading-to-imbalanced-uclamp.md) `fix/medium/under_review` — 本文为增量更新，完整脉络见下。
- [sched-20261115-004](../../2026/11/sched-20261115-004-git-pull-scheduler-fixes.md) `fix/high/merged_tip` — Ingo Molnar 向 Linus 发 sched/urgent 修复 pull request（tip 树 `sched-urgent-2026-11-15`，顶部 commit ec6f6731538e），含五枚此前各自补丁系列已过 review 的正确性修复：deadline 迁移禁用任务假 -EPERM、uclamp 拒绝超 SCHED_CAPACITY_SCALE 的 clamp、_
- [sched-20261103-016](../../2026/11/sched-20261103-016-sched-uclamp-fix-race-condition-leading-to-imbalanced-uclamp.md) `fix/medium/under_review` — 本文为增量更新，完整脉络见 related_articles。
- [sched-20261102-021](../../2026/11/sched-20261102-021-sched-uclamp-fix-race-condition-leading-to-imbalanced-uclamp.md) `fix/medium/under_review` — 本文为增量更新，完整脉络见 related_articles。
- [sched-20261102-002](../../2026/11/sched-20261102-002-sched-uclamp-reject-clamp-values-above-sched-capacity-scale.md) `fix/medium/under_review` — Andrea Parri 修复 uclamp 的 `sched_util_min/max` 取值校验漏洞：由于 `util_min/util_max` 被声明为 `int` 而 `SCHED_CAPACITY_SCALE` 为 `long`，负值与 `INT_MAX` 都能绕过 `uclamp_validate()` 的 `+1 wrap` 检查，随后被截断到 11 位但仍按完整值计算 bucke
- [sched-20261030-004](../../2026/10/sched-20261030-004-sched-uclamp-fix-race-condition-leading-to-imbalanced-uclamp.md) `fix/medium/under_review` — 本文为增量更新，完整脉络见 related_articles。
- [sched-20261029-001](../../2026/10/sched-20261029-001-sched-uclamp-fix-race-condition-leading-to-imbalanced-uclamp.md) `fix/medium/under_review` — 本文为增量更新，完整脉络见 related_articles。
- [sched-20261026-002](../../2026/10/sched-20261026-002-sched-uclamp-fix-race-condition-leading-to-imbalanced-uclamp.md) `fix/medium/under_review` — 本文为增量更新，完整脉络见 related_articles。
- [sched-20261025-001](../../2026/10/sched-20261025-001-sched-uclamp-fix-race-condition-leading-to-imbalanced-uclamp.md) `fix/medium/under_review` — Qais Yousef 发单补丁修 uclamp 的 static key 非原子翻转导致的 runqueue 计数失衡竞态：`sched_uclamp_used` 使能瞬间部分 CPU 走 uclamp 快路径、部分不走，跨 CPU 的 enqueue/dequeue 不对称会使 `uclamp_rq` 计数永久错位。方案不试图堵住竞态，改为「视为既成事实 + idle 入口纠错」。kernel
- [sched-20261016-010](../../2026/10/sched-20261016-010-sched-uclamp-validate-min-max-pair-under-task-rq-lock.md) `fix/medium/under_review` — Hui Su 修复 `sched_setattr()` 中 UCLAMP_MIN/MAX 的校验竞态：两次不同的 `sched_setattr()` 调用可以在拿锁前各自基于同一份旧值通过校验，最终留下 `min > max` 的非法 `uclamp_req`。补丁把「任务相关」的 min/max 配对校验移到 `task_rq_lock()` 之后（更新已串行化），并拒绝一起提交的反向对。作者用
