# sched_ext: Keep the PM bypass balanced across root replacement

## TL;DR
Andrea Righi 修 sched_ext 在电源管理（PM）周期中 root 被替换时 PM bypass 计数失衡的问题：`scx_pm_handler()` 在 `PM_*_PREPARE` 和 `PM_POST_*` 各自查找 `scx_root`，但自 `5c8d98a1b4de` 之后 `bypass_depth` 是 per-`scx_sched` 的，而 PREPARE/POST 之间 userspace 可以运行，调度器服务可能在 PM 周期中卸载旧 root、加载新 root；新 root 以 `bypass_depth == 0` 启动，POST 把其打到 -1 触发 `dec_bypass_depth()` WARN，下一次 PREPARE 又触发 `inc_bypass_depth()` WARN，此后 root 偏移一格、PM 周期无 bypass，disable 时失去 `scx_root_disable()` 依赖的 forward progress 保证。作者当日发出 v1 后很快发出 v2（用 `scx_pm_depth` 计数可嵌套 PM 周期、`sch->pm_bypassed` 记录持有者），带确定性复现步骤与 `Fixes:`/`Cc: stable`。

## 背景与问题
`scx_pm_handler()` 在 `PM_HIBERNATION_PREPARE`/`PM_SUSPEND_PREPARE`/`PM_RESTORE_PREPARE` 时 bypass `scx_root`，在对应的 `PM_POST_*` 时 unbypass。每次事件都当前查找 `scx_root`。自 commit `5c8d98a1b4de`（"sched_ext: Move bypass state into scx_sched"）把 bypass 状态移到 per-`scx_sched` 后，两次调用不再保证命中同一个实例：

- 用户态在 PREPARE 与 freeze 之间、thaw 与 POST 之间仍可运行；
- 调度器服务（如 systemd 管理的 scx_cosmos）可在 PM 周期中卸载 root 并加载新 root；
- 新 root 初始 `bypass_depth == 0`，POST 的 unbypass 把它驱动到 -1，触发 `dec_bypass_depth()` 的 WARN：

```
WARNING: kernel/sched/ext/ext.c:7123 at dec_bypass_depth+0x8b/0xa0, CPU#2: bash/113
  ...
  scx_bypass+0x4d/0x740
  scx_pm_handler+0x114/0x180
  notifier_call_chain+0x7a/0x130
  snapshot_release+0x74/0x90
```

- 下一次 PREPARE 触发 `inc_bypass_depth()` WARN（`ext.c:7108`）；此后 root 偏移一格：下一次 PREPARE 只把它拉回 0，于是该 PM 周期没有 bypass，最终 root disable 时 `scx_root_disable()` 失去依赖的 forward progress 保证。

作者首先在一台笔记本 suspend/resume 循环（systemd 服务在 suspend 期间重启 scx_cosmos）命中；并给出 virtme-ng（`CONFIG_HIBERNATION_SNAPSHOT_DEV=y`）确定性复现：只读打开 `/dev/snapshot` 发 PREPARE、关闭发 POST，期间 userspace 继续运行：

```
scx_cosmos 3<&- &                    # root A
exec 3</dev/snapshot                 # PREPARE: bypass A
kill -INT %1; wait                   # unload A
scx_cosmos 3<&- &                    # root B, not bypassed
exec 3<&-                            # POST: unbypass B, WARN
exec 3</dev/snapshot                 # PREPARE: B -1 -> 0, WARN
```

（调度器不能继承 snapshot fd，否则 shell 关闭它不会释放文件、不发送 POST。）

## 技术方案
- **v1**：用 `scx_pm_bypassing` 跟踪 PM 周期，并用受 `scx_pm_mutex` 保护的 `sch->pm_bypassed` 标记持有 PM bypass 的 root；POST 仅从确实持有 bypass 的 root 释放；PM 周期内新 enable 的 root 在发布后立即取 PM bypass（除非 `scx_pm_handler()` 已做过）。
- **v2（今日最终版本）**：
  - 新增 `scx_pm_depth` 统计打开的 PM 周期数——PM 周期可嵌套（suspend 可在 `/dev/snapshot` 打开 hibernation 周期时发生）；
  - `struct scx_sched` 新增 `bool pm_bypassed`（受 `scx_pm_mutex` 保护）；
  - `scx_pm_handler()` 先在 `scx_pm_mutex` 下对事件计数（即使当前没有 root 也计数），再在 RCU 下取 `scx_root`：若 `sch->pm_bypassed == (scx_pm_depth > 0)` 直接返回；否则更新 `pm_bypassed` 并调用 `scx_bypass(sch, bypass)`；
  - root 在 PM 周期内启用时，在 `scx_root_enable_workfn()` 中（发布后、任务被切到它之前，且仅当 `!sch->pm_bypassed`）获取 PM bypass，使其保持 bypass 直到最后一个 POST；
  - PM 周期内被 disable 的 root 也由其持有标记对应处理（v2 cover 说明该路径）；
  - 修复 `Fixes: 5c8d98a1b4de`（"sched_ext: Move bypass state into scx_sched"），`Cc: stable@vger.kernel.org # v7.1+`。

## 版本演进与当前进展
*current_version: v2（2026-12-16 发出、2026-12-17 入缓存，`<20261216232109.2625703-1-arighi@nvidia.com>`，单补丁）*。

- v1（2026-12-16 22:32，`<20261216223259.2578255-1-arighi@nvidia.com>`）：用 `scx_pm_bypassing` 布尔值跟踪 PM 周期；未处理 PM 周期嵌套。
- v2（2026-12-16 23:21，`<20261216232109.2625703-1-arighi@nvidia.com>`）：改用 `scx_pm_depth` 计数支持嵌套周期，并明确 root 在 enable/disable 期间对 `pm_bypassed` 的处理。
- 今日缓存无 review 回复。

## Maintainer 意见与讨论焦点
今日缓存无 sched_ext 维护者（Tejun Heo / Andrea Righi 本人即提交者）或社区 review 回复；无 NAK。潜在关注点：`scx_pm_mutex` 在 PM 热路径（notifier 与 root enable work）上的持锁范围/顺序、以及 `scx_bypass()` 在 `scx_root_enable_workfn()` 内获取 bypass 时与任务切换的并发关系。

## 合入评估
*likelihood=medium*。问题真实（suspend/resume 且调度器服务在 PM 期间重启可稳定触发 WARN 与 bypass 偏移），修复带确定性 virtme-ng 复现、`Fixes:` 与 `Cc: stable`（v7.1+），v2 还处理了嵌套 PM 周期；但今日无维护者 review，且 v1→v2 变化快、未在真实 suspend/resume 机器上给出回归测试结果。*blocking_issues*：缺 sched_ext 维护者 review；需确认 `scx_pm_depth`/`pm_bypassed` 在 root enable/disable 与 PM 通知并发下的锁顺序与 bypass 获取时机；需验证真实 suspend/hibernate/resume 场景。*next_action*：等待 sched_ext 维护者评审；在真实与 virtme-ng 环境回归 suspend/hibernate/restore 与 scx 服务重启组合。

## 效果评估
作者给出确定性复现：virtme-ng（`CONFIG_HIBERNATION_SNAPSHOT_DEV=y`）下按上述命令可复现两次 WARN 与后续 bypass 偏移；v1/v2 修复后未给出完整测试统计或性能数据。问题为正确性/警告类，无性能基准数字。

## 我可以参与的点
- **testing**：在真实笔记本/服务器上做 suspend/resume、hibernate/restore 循环，同时让 systemd 服务重启 scx 调度器（如 scx_cosmos），验证无 WARN 且 PM 期间 bypass 状态正确。
- **review**：审阅 `scx_pm_mutex` 保护下的嵌套计数与 `scx_bypass()` 调用，确认 root enable/disable 与 PM 通知的并发路径（特别是发布前/后时序）无竞态。
- **testing**：在 virtme-ng 上用作者步骤做回归，并补充嵌套 PM 周期（suspend 与 `/dev/snapshot` 同时打开）场景。

## 参考链接
- v1 补丁: https://lore.kernel.org/all/20261216223259.2578255-1-arighi@nvidia.com/
- v2 补丁（当前版本）: https://lore.kernel.org/all/20261216232109.2625703-1-arighi@nvidia.com/
- tip-bot commit: 未获取到
- stable backport: 未获取到

---
id: sched-20261217-009
date: '2026-12-17'
subject: "sched_ext: Keep the PM bypass balanced across root replacement"
subsystem: sched
type: fix
status: under_review
severity: medium
thread_root_msgid: "<20261216223259.2578255-1-arighi@nvidia.com>"
lore_url: "https://lore.kernel.org/all/20261216232109.2625703-1-arighi@nvidia.com/"
authors: [Andrea Righi]
maintainers_involved: []
current_version: v2
patch_series:
  - version: v1
    msgid: "<20261216223259.2578255-1-arighi@nvidia.com>"
    date: '2026-12-16'
    summary: "用 scx_pm_bypassing 与 sch->pm_bypassed 追踪 PM 周期与持有 bypass 的 root，POST 仅从持有者释放，周期内新 root 立即取 bypass"
    review_outcome: "当日很快由作者自己更新为 v2，无他人 review"
  - version: v2
    msgid: "<20261216232109.2625703-1-arighi@nvidia.com>"
    date: '2026-12-16'
    summary: "改用 scx_pm_depth 计数支持嵌套 PM 周期，明确 root enable/disable 与 PM notifier 并发下的 pm_bypassed 处理"
    review_outcome: "今日缓存无 review 回复"
upstream_commit: null
fixes_commit: "5c8d98a1b4de"
merged_branch: null
merge_assessment:
  likelihood: medium
  blocking_issues:
    - "缺 sched_ext 维护者 review"
    - "需确认 scx_pm_depth/pm_bypassed 在 root enable/disable 与 PM 通知并发下的锁顺序与 bypass 获取时机"
    - "缺真实 suspend/hibernate/resume 场景回归数据"
  next_action: "等待 sched_ext 维护者评审并在真实与 virtme-ng 环境回归 suspend/hibernate/resume + scx 服务重启"
contribution_opportunities:
  - kind: testing
    description: "在真实机器上做 suspend/resume、hibernate/restore 并让服务重启 scx 调度器，验证无 WARN 与 bypass 正确"
  - kind: review
    description: "审阅 scx_pm_mutex 下嵌套计数与 scx_bypass() 在 root enable/disable 并发路径的正确性"
  - kind: testing
    description: "用 virtme-ng 复现步骤回归并补充嵌套 PM 周期场景"
generated_at: "2026-12-17T23:59:00+08:00"
source_email_count: 2
related_articles: []
tags: [sched_ext, regression]
---
