# sched/rt: Fix lost RT group entity on ENQUEUE_RESTORE

## TL;DR

Karl Mehltretter 发单补丁修复 `CONFIG_RT_GROUP_SCHED` 下一个导致 `pick_next_rt_entity()` 命中 `BUG_ON` 的缺陷：当 PI-boosted 任务在 throttled 的 RT group 中被 requeue 且没有 `DEQUEUE_MOVE` 时，dequeue 会把 `rt_nr_boosted` 降为 0 并把 throttled group 从父优先级链表摘除；enqueue 再提升 `rt_nr_boosted`，但 `ENQUEUE_RESTORE` 且无 `ENQUEUE_MOVE` 时不会重新入链，使 group entity 处于已排队但不在父链表的状态，下一次 pick 可能遇到空 bitmap 触发 `pick_next_rt_entity()` 的 `BUG_ON`。`set_user_nice()`、`migrate_disable_switch()`、`__sched_setscheduler()` 都可触发。修法（`kernel/sched/rt.c` 1 行）：在 `__enqueue_rt_entity()` 中把 `if (move_entity(flags))` 改为 `if (move_entity(flags) || !rt_se->on_list)`。带 `Fixes: ff77e4685359 ("sched/rt: Fix PI handling vs. sched_setscheduler()")`。作者在 arm64 QEMU TCG 上实测 5/5 启动 crash，打补丁后 5/5 通过（覆盖 v7.4-rc6 与 sched/core `af472be82873`、PREEMPT 与 PREEMPT_RT）；Sebastian Andrzej Siewior 在列表上关注该补丁是否意味着仍有 RT_GROUP_SCHED 用户（他正尝试移除该功能），澄清后无 NAK。

## 背景与问题

在 `CONFIG_RT_GROUP_SCHED` 下，requeue 一个 PI-boosted 任务、且该任务位于 throttled 的 RT group 中、又没有 `DEQUEUE_MOVE` 时，会出现 group entity 仍处于 queued 但脱离父优先级链表的状态：

- dequeue 把 `rt_nr_boosted` 降到 0，并把 throttled group 从父列表删除（delist）；
- enqueue 再把 `rt_nr_boosted` 提高，但 `ENQUEUE_RESTORE` 且没有 `ENQUEUE_MOVE` 时不会执行重新入链（relist）；
- 下一次 pick 可能找到空 bitmap 并命中 `pick_next_rt_entity()` 中的 `BUG_ON`。

触发路径包括 `set_user_nice()`、`migrate_disable_switch()` 与 `__sched_setscheduler()`。

作者补充的背景（review notes）：

- 「Found during locking analysis, not from a production report.」——问题来自锁定分析，而非生产现场报告；作者使用了 LLM 辅助（「Assisted by an LLM.」）；
- `RT_GROUP_SCHED` 可能很快被标记为 BROKEN（链接 `20261209-sched_dl-v5-1-2a3fa8558f35@linutronix.de`），HCBS 系列会移除这段代码（链接 `20261109163616.195264-1-yurand2000@gmail.com`，即 Hierarchical Constant Bandwidth Server 方向）；作者认为在代码被移除前，该修复对现有用户仍可能有价值；
- 提供了独立复现器（github.com 链接，见参考链接）：在 arm64 QEMU TCG 上，每个测试的触发路径在打补丁前 5/5 次启动均 crash，打补丁后 5/5 通过；覆盖 v7.4-rc6 与 sched/core `af472be82873`，配置覆盖 PREEMPT 与 PREEMPT_RT；其中 `migrate_disable_switch()` 仅在 PREEMPT_RT 上测试。作者指出只对 `DEQUEUE_MOVE` 做 delist 的对照补丁在 9/10 次 `sched_setscheduler()` 启动中仍 crash。

## 技术方案

`kernel/sched/rt.c` 中 1 行改动（+1/-1）：

```c
@@ -1354,7 +1354,7 @@ static void __enqueue_rt_entity(struct sched_rt_entity *rt_se, unsigned int flag
 		return;
 	}
 
-	if (move_entity(flags)) {
+	if (move_entity(flags) || !rt_se->on_list) {
 		WARN_ON_ONCE(rt_se->on_list);
 		if (flags & ENQUEUE_HEAD)
```

说明：重新入链（relist）任何 `on_list` 为 clear 的 entity；空 group 与 throttled group 已在此前返回。这样即使 `ENQUEUE_RESTORE` 不带 `ENQUEUE_MOVE`，只要 entity 已不在父链表中就会重新入链，修复 lost RT group entity。`Fixes: ff77e4685359 ("sched/rt: Fix PI handling vs. sched_setscheduler()")`。

## 版本演进与当前进展

*current_version: v1（2026-12-11，`<20261211093540.14512-1-kmehltretter@gmail.com>`，单补丁）*。

- **2026-12-11（今天）**：Karl Mehltretter 发出补丁（含复现器与测试说明）。Sebastian Andrzej Siewior 首次回复（`<20261211095218.1hXv66a-@linutronix.de>`）对复现方式好奇，并提到「然后我注意到了这一行」；作者回应（`<axvN9npmlPBKZJr1@gmail.com>`）以为该说明应写入 changelog 而非 review notes，并表示会在 HCBS 系列中寻找类似问题。Sebastian 再澄清（`<2026111348._omdW3mr@linutronix.de>`）：他本以为多年没人用 RT_GROUP_SCHED（自己正尝试移除），看到 subject 时反复确认此处「RT group」是否确是他要移除的同一个东西，担心还有真实用户；注意到补丁中的说明后才放心。本日无 v2、无正式 Reviewed-by/NAK。

## Maintainer 意见与讨论焦点

- **Sebastian Andrzej Siewior（RT 维护者）**：本日两封回复主要澄清对 `RT_GROUP_SCHED` 是否仍有真实用户的关切——他原本预期该功能多年无人使用且正在移除它，看到补丁 subject 后反复确认是否还有用户；注意到补丁说明（问题来自锁定分析而非生产报告、且该配置可能被标记 BROKEN/由 HCBS 移除）后放心。未对补丁正确性提出异议，也未给出 Reviewed-by/NAK。
- **Karl Mehltretter（作者）**：主动说明问题来源、复现器与测试矩阵；回应称会去 HCBS 系列查找类似问题；并说明 `RT_GROUP_SCHED may soon be marked BROKEN`、HCBS 会移除该代码，但修复对现有用户仍有价值。
- 讨论焦点：该配置是否还有真实用户/是否值得在移除前接受此修复；补丁本身（`!rt_se->on_list` 条件）未被质疑。

## 合入评估

*likelihood=medium*。修复针对明确的 `BUG_ON` crash 路径，1 行改动、机理清楚，并附 5/5 crash→5/5 pass 的 QEMU 测试与独立复现器；但 `CONFIG_RT_GROUP_SCHED` 面临被标记 BROKEN 与 HCBS 系列移除该代码的前景，维护者可能不愿再收该子系统修复，且本日 Sebastian 尚未给出 Reviewed-by，讨论重点在「是否还有用户」而非代码评审。*blocking_issues*：① 无 Reviewed-by/正式维护者接收；② `RT_GROUP_SCHED` 即将 BROKEN/移除，是否仍接受此修复待维护者定；③ 现场仅为 QEMU TCG 测试，未在真实硬件验证。*next_action*：等待 RT 维护者（Sebastian 等）明确是否接受该修复；作者可把「非生产报告、来自锁定分析」与复现器细节移入 changelog；若维护者决定随 HCBS 移除则不合并原有代码。

## 效果评估

作者给出的测试数据（arm64 QEMU TCG）：

- 打补丁前：每个测试的触发路径在 5/5 次启动均 crash；打补丁后：5/5 次通过；覆盖内核 v7.4-rc6 与 sched/core `af472be82873`，配置包含 PREEMPT 与 PREEMPT_RT；`migrate_disable_switch()` 仅在 PREEMPT_RT 测试。
- 对照实验：仅在 `DEQUEUE_MOVE` 时 delist 的方案仍在 9/10 次 `sched_setscheduler()` 启动中 crash，说明必须处理 `ENQUEUE_RESTORE` 下的重新入链。
- 复现器源码链接见下；未提供其它性能数字。

## 我可以参与的点

- **testing**：在真实 arm64/x86 硬件（PREEMPT 与 PREEMPT_RT，`CONFIG_RT_GROUP_SCHED=y`）上运行作者复现器，验证 `set_user_nice()`、`migrate_disable_switch()`、`__sched_setscheduler()` 三条触发路径在打补丁后不再命中 `BUG_ON`，并补上非 QEMU 环境的结果。
- **review**：核对 `__enqueue_rt_entity()` 中 `!rt_se->on_list` 条件在空 group、throttled group、`ENQUEUE_HEAD`、`ENQUEUE_REPLENISH` 等标志组合下不会重复入链或破坏 `WARN_ON_ONCE(rt_se->on_list)` 的前提；确认 `on_list` 与 `rt_nr_boosted`/父链表的生命周期在所有 dequeue 路径一致。
- **discussion**：在列表上帮助确认是否仍有生产环境使用 `RT_GROUP_SCHED`（若确认无用户，支持维护者随 HCBS 移除该代码的决定；若有，则推动此修复进入 stable）。

## 参考链接

- 补丁（今天）: https://lore.kernel.org/all/20261211093540.14512-1-kmehltretter@gmail.com/
- Sebastian 首次回复（今天）: https://lore.kernel.org/all/20261211095218.1hXv66a-@linutronix.de/
- 作者回应（今天）: https://lore.kernel.org/all/axvN9npmlPBKZJr1@gmail.com/
- Sebastian 再澄清（今天）: https://lore.kernel.org/all/20261211111348._omdW3mr@linutronix.de/
- 复现器（作者提供）: https://github.com/kmehltretter82/linux-locking-formal/blob/rtg-pick-repro-20261211/kernel/sched/rt-group-pick/repro/rtg_pi_requeue.c
- RT_GROUP_SCHED 可能被标记 BROKEN（作者引用）: https://lore.kernel.org/all/20261209-sched_dl-v5-1-2a3fa8558f35@linutronix.de/
- HCBS 移除该代码（作者引用）: https://lore.kernel.org/all/20261109163616.195264-1-yurand2000@gmail.com/
- Fixes 指向提交（hash 取自补丁正文）: ff77e4685359（"sched/rt: Fix PI handling vs. sched_setscheduler()"）
- tip-bot commit / stable backport: 未获取到

---
id: sched-20261211-012
date: '2026-12-11'
subject: "sched/rt: Fix lost RT group entity on ENQUEUE_RESTORE"
subsystem: sched
type: fix
status: under_review
severity: high
thread_root_msgid: "<20261211093540.14512-1-kmehltretter@gmail.com>"
lore_url: "https://lore.kernel.org/all/20261211093540.14512-1-kmehltretter@gmail.com/"
authors: [Karl Mehltretter]
maintainers_involved: [Sebastian Andrzej Siewior]
current_version: v1
patch_series:
  - version: v1
    msgid: "<20261211093540.14512-1-kmehltretter@gmail.com>"
    date: '2026-12-11'
    summary: "__enqueue_rt_entity() 在 ENQUEUE_RESTORE 且 !rt_se->on_list 时重新入链，修复 throttled RT group 的 PI-boosted 任务 requeue 后丢 entity"
    review_outcome: "Sebastian 询问并澄清对 RT_GROUP_SCHED 是否仍有用户的关切；无代码反对/NAK，无 Reviewed-by"
upstream_commit: null
fixes_commit: "ff77e4685359"
merged_branch: null
merge_assessment:
  likelihood: medium
  blocking_issues:
    - "无 Reviewed-by/正式维护者接收"
    - "RT_GROUP_SCHED 即将 BROKEN/被 HCBS 移除，是否仍接受修复待定"
    - "仅 QEMU TCG 测试，缺少真实硬件结果"
  next_action: "等待 RT 维护者明确是否接受；作者将来源/复现细节移入 changelog；若决定随 HCBS 移除则不合并"
contribution_opportunities:
  - kind: testing
    description: "真实 arm64/x86 硬件 PREEMPT/PREEMPT_RT 下运行复现器验证三条触发路径"
  - kind: review
    description: "核对 __enqueue_rt_entity 的 !on_list 条件与各种 flags/group 状态的一致性"
  - kind: discussion
    description: "确认是否仍有生产用户使用 RT_GROUP_SCHED，决定修复或随 HCBS 移除"
generated_at: "2026-12-11T23:59:00+08:00"
source_email_count: 4
related_articles: []
tags: [rt, crash]
---
