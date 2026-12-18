# sched/uclamp: Move uclamp_rq_{inc, dec}() from core.c

## TL;DR

Qais Yousef 的 v7 系列（3/3）尝试把 `uclamp_rq_{inc, dec}()` 从 core.c 移出并与各类的 `nr_running` 记账配对（RT/Fair 节流时也能正确更新 rq uclamp 状态、去掉 `sched_delayed` 守卫）。当日 Christian Loehle 回复称 sashiko 的两条发现与 patch 1 无关且在他看来是真实问题，表示先只取 patch 2 并配上自己的 dequeue-only 修复；Qais Yousef 回「Sounds good」。本方向的分支已被 Christian 新发的 `sched/uclamp: Fix dequeue accounting across static-key updates` 系列吸收（patch 2 即来自本 v7 的 idle-flag wrapper 清理）。

## 背景与问题

Fair 和 RT 的 throttling 会在不经过 core 的情况下 dequeue 任务，导致「部分 dequeue」并破坏 rq 的 uclamp 状态。Qais 的 v7 patch 3/3 提出把 `uclamp_rq_{inc, dec}()` 与 `{add, sub}_nr_running()` 配对：每个关心 uclamp 的调度类在更新 `nr_running` 的同时更新 rq uclamp 状态；RT 使用 `{inc, dec}_tasks()`（因为其 `nr_running` 管理更复杂）。RT group throttling 只 throttle 组而不真正 dequeue 任务、且谎报 `nr_running`，属于更复杂的修复（社区已有把它标记为 broken 的提议），本系列不处理。同时移除 `uclamp_rq_{inc, dec}()` 的 `sched_delayed` 守卫——既然改为在合适时机响应，就不再需要关心这个细节，`flags` 参数也随之可以去掉。

## 技术方案

v7 3/3（标题 `Move uclamp_rq_{inc, dec}() from core.c`）的改动要点（来自 Christian 回复中引用的补丁内容）：

- 将 `uclamp_rq_inc()`/`uclamp_rq_dec()` 从 core.c 的 static inline 移出（在 core.c 中改为非 inline 函数或声明于头文件），由 fair/RT/ext 各调度类在增减 `nr_running` 处调用；
- 删除 `uclamp_rq_inc()` 中的 `if (unlikely(!p->sched_class->uclamp_enabled)) return;`、`if (p->se.sched_delayed && !(flags & ENQUEUE_DELAYED)) return;` 以及 `uclamp_rq_dec()` 中的对应检查，并去掉 `flags` 参数；
- fair/rt/ext 相应调用点调整（core.c、ext/ext.c、fair.c、rt.c、sched.h 共 5 文件，23 增 40 删）。

当日讨论没有新版本；Christian 表示只取 patch 2（`sched/uclamp: Use wrappers instead of open coding UCLAMP_FLAG_IDLE`）并配自己的 dequeue-only 修复（即今日的新系列 `sched/uclamp: Fix dequeue accounting across static-key updates`），Qais 同意。

## 版本演进与当前进展

*current_version: v7（2026-11-26，patch 3/3，`<20261126012836.15205-4-qyousef@layalina.io>`）*。

- v7 系列 3 补丁于 2026-11-26 发出；sashiko-bot 对 v7 逐补丁复审，在 patch 1 上给出两条发现。
- 2026-11-27（今天）：Christian Loehle 表示其中两条 sashiko 发现与 patch 1 无关且是真实问题，决定先取 patch 2 并搭配 dequeue-only 修复；Qais 回复「Sounds good」，未发新版本。

## Maintainer 意见与讨论焦点

- **Christian Loehle（sched/uclamp 贡献者）**：认为 sashiko 的两条发现与 patch 1 无关且「seem like genuine concerns to me」；对 patch 3 的重构路线暂不采纳，选择只取 patch 2（idle flag wrapper 清理）并配自己的 dequeue-only 修复（只改 dequeue 路径、保留 enqueue 的 static key）。
- **Qais Yousef（作者）**：回复「Sounds good」，接受该拆分/取舍。
- 无 NAK；讨论焦点是 RT/Fair throttling 的 uclamp 记账修复路线：Qais 的「与 nr_running 配对」大改 vs Christian 的「仅修 dequeue static-key 竞态」小修。

## 合入评估

*likelihood=medium*。系列仍在 v7 审查阶段，sashiko 发现的问题需处理；但核心的 dequeue 记账修复已被 Christian 的独立小系列承接并获 Reviewer 支持，本 v7 3/3 大改（把 uclamp 记账分散到各调度类）短期不太可能直接合入。*blocking_issues*：① sashiko 对 v7 patch 1/2 的发现需作者处理；② 重构方案与 Christian 的 dequeue-only 修复存在重叠，需要合并路线；③ 无维护者最终表态。*next_action*：等待作者回应 sashiko 发现并决定是否基于 Christian 系列重整 v7；由 uclamp 维护者定路线。

## 效果评估

邮件未给出 v7 3/3 的性能或正确性测试数字；sashiko 发现的问题仅被 Christian 定性描述为「genuine concerns」，未见复现数据。

## 我可以参与的点

- **testing**：在 RT group throttling、CFS bandwidth throttling、`sched_delayed`（EEVDF delayed dequeue）与 uclamp 组合下验证 dequeue 后 rq uclamp 状态是否一致，比较 Qais v7 方案与 Christian dequeue-only 方案。
- **discussion**：在列表上确认 RT group throttling 是否应继续单列为 known limitation，并协调 v7 重构与 Christian 系列的重叠部分。

## 参考链接

- v7 3/3 补丁: https://lore.kernel.org/all/20261126012836.15205-4-qyousef@layalina.io/
- Christian Loehle 回复: https://lore.kernel.org/all/8472ef10-7793-4c3b-99e8-d72983b1e064@arm.com/
- Qais Yousef 回复: https://lore.kernel.org/all/490A8382-07C9-4FE2-8750-F5A273C92EF2@layalina.io/

---
id: sched-20261127-006
date: '2026-11-27'
subject: "sched/uclamp: Move uclamp_rq_{inc, dec}() from core.c"
subsystem: sched
type: fix
status: under_review
severity: medium
thread_root_msgid: "<20261126012836.15205-1-qyousef@layalina.io>"
lore_url: "https://lore.kernel.org/all/20261126012836.15205-4-qyousef@layalina.io/"
authors: [Qais Yousef]
maintainers_involved: [Christian Loehle]
current_version: v7
patch_series:
  - version: v7
    msgid: "<20261126012836.15205-4-qyousef@layalina.io>"
    date: '2026-11-26'
    summary: "3 补丁系列 3/3：uclamp_rq_inc/dec 移出 core.c 并与各类 nr_running 记账配对，去掉 sched_delayed 守卫与 flags 参数"
    review_outcome: "sashiko 对 patch 1 提出两条发现；Christian 决定只取 patch 2 配自己的 dequeue-only 修复，Qais 同意"
upstream_commit: null
fixes_commit: null
merged_branch: null
merge_assessment:
  likelihood: medium
  blocking_issues: ["sashiko 对 v7 patch 1/2 的发现待处理", "v7 重构与 Christian dequeue-only 修复路线重叠", "无维护者最终表态"]
  next_action: "作者回应 sashiko 发现并决定是否基于 Christian 系列重整 v7"
contribution_opportunities:
  - kind: testing
    description: "RT/CFS 带宽节流与 sched_delayed 组合下验证 dequeue 后 rq uclamp 状态一致性"
  - kind: discussion
    description: "协调 v7 重构与 dequeue-only 修复的重叠，确认 RT group throttling 限制"
generated_at: "2026-11-27T09:00:00+08:00"
source_email_count: 2
related_articles: []
tags: [uclamp, rt]
---
