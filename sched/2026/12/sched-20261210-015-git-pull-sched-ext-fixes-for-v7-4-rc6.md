# [GIT PULL] sched_ext: Fixes for v7.4-rc6

## TL;DR
Tejun Heo 向 Linus 发出 sched_ext 的 v7.4-rc6 修复 pull（tag `sched_ext-for-7.4-rc6-fixes`，基于 `82cd5232be43ff25236c47d7c9126b3f0777359d`，顶部 `c65f28c86c4b80643df67e5835c2f6fc3e9dbefa`），含 Hang Zhengyang 的 2 个提交（2 文件 +53/−22）：修复正在 fork 的任务在切换到/离开 sched_ext 或迁移到另一调度器的 cgroup 时被 enable 两次、或在未 enable 时被 disable 的问题。**pr-tracker-bot 确认已合入 torvalds/linux.git**（commit `1746acc780bfdb79d27e0dfbba66c6a737d89396`）。本轮 pull 为纯修复、无争议，无未决 blocking。

## 背景与问题
（据 Tejun pull 邮件摘要）在 fork 过程中，任务可能尚未完成 sched_ext 的初始化/状态设置就被：
- 切换到 sched_ext 或从 sched_ext 切走（class changes）；
- 迁移到由另一个调度器管理的 cgroup。

此时 sched_ext 侧可能对同一任务调用两次 enable，或对一个尚未被 enable 的任务调用 disable。此类 fork 与 class change / task migration 的竞态会在 sched_ext 任务生命周期状态机上留下破坏性影响（例如重复入队/重复统计或对未初始化状态执行 disable 清理）。修复通过 ext.c 与 sub.c 两处改动（共 2 文件 53 insertions, 22 deletions）保证 fork 期间不因 class change 或迁移错误地 enable/disable 任务，并避免迁移任务在 fork 中被 enable 两次。

pull 基于 `82cd5232be43ff25236c47d7c9126b3f0777359d`（`sched_ext: Reset task fields after ops.exit_task()`，2026-12-04 07:00:38 -1000），顶部提交为 `c65f28c86c4b80643df67e5835c2f6fc3e9dbefa`（`sched_ext: Don't enable a task twice when it migrates during fork`，2026-12-04 20:58:54 -1000），仓库 `https://git.kernel.org/pub/scm/linux/kernel/git/tj/sched_ext.git`，tag `sched_ext-for-7.4-rc6-fixes`。

## 技术方案
本轮 pull 为 Tejun 汇集 `sched_ext` 的 2 个修复提交（无新版本化补丁系列）：

```
Hang Zhengyang (2):
      sched_ext: Don't enable or disable a task being forked on class changes
      sched_ext: Don't enable a task twice when it migrates during fork
```

修改文件与规模：
- `kernel/sched/ext/ext.c`：48 行变动（依赖 fork 状态/ENABLED 检查，避免 fork 期间 class change 触发错误 enable/disable，以及迁移时重复 enable）
- `kernel/sched/ext/sub.c`：27 行变动（sub-scheduler/cgroup 侧迁移路径相应保护）
- 合计 2 files changed, 53 insertions(+), 22 deletions(-)

邮件未附具体 diff 内容，具体代码逻辑以上述 commit title 与 pull 摘要为准。

## 版本演进与当前进展
*current_version: null（GIT PULL，无版本化补丁）*。

- 2026-12-10 07:44（北京时间，邮件日期）：Tejun Heo 发出 `[GIT PULL] sched_ext: Fixes for v7.4-rc6`（`<6276fb7baf7a4ab50e0e717d781fa512@kernel.org>`），列出 2 个提交、diffstat 与背景。
- 2026-12-10 08:31：pr-tracker-bot 回复确认 pull 已合入 torvalds/linux.git（commit `1746acc780bfdb79d27e0dfbba66c6a737d89396`）。
- 本日无进一步讨论或后续 pull。

## Maintainer 意见与讨论焦点
- **Tejun Heo（sched_ext 维护者）**：发出 pull 并说明修复风险（fork 中的任务被 enable 两次/未 enable 即 disable）；本日无其他维护者异议。
- **Linus Torvalds（主线维护者）**：未在本日缓存中直接回帖；pr-tracker-bot 代表其已完成合并（torvalds/linux.git commit `1746acc780bfdb79d27e0dfbba66c6a737d89396`）。
- 无 NAK、无未决讨论；本 pull 是纯 fixes，且相对 rc5 那轮（Linus 已合入 rc5 pull，但要求以后 fixes 分支只放修复、selftests 尽量走开发分支，Tejun 也已主动询问是否把 selftests 移到开发分支），本轮未带 selftests（diffstat 仅 2 个内核文件），符合此前的流程要求。

## 合入评估
*likelihood=merged*。pull 已被合入 torvalds/linux.git（merge commit `1746acc780bfdb79d27e0dfbba66c6a737d89396`，`*merged_branch=sched_ext-for-7.4-rc6-fixes*`），包含 Hang Zhengyang 的 2 个 fork 竞态修复。*blocking_issues*：无。*next_action*：跟踪这两个提交的 stable 回合（是否带 `Cc: stable`/`Fixes` 未在 pull 摘要中显示，未获取到）以及后续 sched_ext fixes pull；关注 fork/class-change 竞态是否还有遗漏的子路径。

## 效果评估
无新增量化/benchmark 数据；为正确性修复集（fork 期间 class change 与 migration 导致任务被 enable 两次或 disable 未 enable 任务）。pull 摘要只给出问题描述与 2 文件 53/−22 的改动规模，未提测试数据或复现器；行数规模显示修复局限在 ext.c 与 sub.c 的状态检查。

## 我可以参与的点
- **testing**：在 v7.4-rc6（含此 pull）上构造「fork 同时 `sched_setscheduler()` 到/从 SCHED_EXT」与「fork 同时把任务移入/移出带 sub-scheduler 的 cgroup」压测，验证无 double-enable / disable-before-enable、无 sched_ext 状态机告警，并检查与 `ops.init_task()`/`ops.enable()`/`ops.exit_task()` 计数一致性。
- **review**：审阅 `kernel/sched/ext/ext.c`（48 行改动）与 `kernel/sched/ext/sub.c`（27 行改动）在 fork 中 `p->scx` 状态、`SCX_TASK_ENABLED` 与 sub-scheduler cgroup 迁移路径上的保护是否完整，以及是否应补 selftest（本轮未带 selftest）。
- **discussion**：跟进这些修复是否需要 stable 回合、以及是否应在 sched_ext selftest 中增加 fork 与 class-change/cgroup-migration 并发用例。

## 参考链接
- pull 请求（`sched_ext-for-7.4-rc6-fixes`）: https://lore.kernel.org/all/6276fb7baf7a4ab50e0e717d781fa512@kernel.org/
- pr-tracker-bot 合并确认（torvalds commit `1746acc780bf`）: https://lore.kernel.org/all/179686270934.2720135.8357787732174535226.pr-tracker-bot@kernel.org/
- torvalds 合并 commit: https://git.kernel.org/torvalds/c/1746acc780bfdb79d27e0dfbba66c6a737d89396
- 上一轮 rc5 pull（流程背景）: https://lore.kernel.org/all/6d3898fd23bd2d67f573f5dc5018094c@kernel.org/
- tip-bot commit: 未获取到
- stable backport: 未获取到

---
id: sched-20261210-015
date: '2026-12-10'
subject: "[GIT PULL] sched_ext: Fixes for v7.4-rc6"
subsystem: sched
type: fix
status: merged_tip
severity: medium
thread_root_msgid: "<6276fb7baf7a4ab50e0e717d781fa512@kernel.org>"
lore_url: "https://lore.kernel.org/all/6276fb7baf7a4ab50e0e717d781fa512@kernel.org/"
authors: [Hang Zhengyang]
maintainers_involved: [Tejun Heo]
current_version: null
patch_series: []
upstream_commit: "1746acc780bfdb79d27e0dfbba66c6a737d89396"
fixes_commit: null
merged_branch: "sched_ext-for-7.4-rc6-fixes"
merge_assessment:
  likelihood: merged
  blocking_issues: []
  next_action: "跟踪两个修复的 stable 回合；关注 fork/class-change 竞态是否还有遗漏子路径与是否补 selftest"
contribution_opportunities:
  - kind: testing
    description: "在 v7.4-rc6 压测 fork 同时切换 SCHED_EXT 与 cgroup 迁移，验证无 double-enable/disable-before-enable"
  - kind: review
    description: "审 ext.c/sub.c 在 fork 状态与 sub-scheduler 迁移路径的保护完备性及是否需补 selftest"
  - kind: discussion
    description: "跟进 stable 回合与 selftest 覆盖"
generated_at: "2026-12-10T23:59:00+08:00"
source_email_count: 2
related_articles: []
tags: [sched_ext]
---
