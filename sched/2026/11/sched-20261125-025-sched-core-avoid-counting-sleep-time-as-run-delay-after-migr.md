# sched/core: Avoid counting sleep time as run delay after migration

## TL;DR

Wenwu Hou 修 `run_delay` 在 DELAY_DEQUEUE 迁移场景下的高估：带 `sched_delayed` 的任务仍在 rq 上但实际处于睡眠，迁移时在目标 CPU 调 `enqueue_task()` 会经 `sched_info_enqueue()` 置 `last_queued`，之后唤醒未清除该时间戳，`sched_info_arrive()` 就把中间整段睡眠算进 `run_delay`；此外 `pick_next_entity()` 完成的最终 delayed dequeue 直接调 `__dequeue_task()` 绕过 `sched_info_dequeue()`，同样残留时间戳。补丁在 `enqueue_task()` 中跳过 `p->se.sched_delayed` 任务的 `sched_info_enqueue()`。作者给出 4 vCPU KVM guest 的 Python reproducer：迁移组 `run_delay` 增量从 40.167–40.259ms 降到 0.005–0.624ms。Kayra Cizmeci 回帖指出 Wei Yang 已在处理同一问题并给出链接，建议直接弃掉该补丁或至少协同处理。

## 背景与问题

带 `sched_delayed` 的任务虽然仍在 runqueue 上，但实际处于睡眠状态。将此类任务迁移到新 CPU 时会在目标 CPU 上调用 `enqueue_task()`，其中 `sched_info_enqueue()` 会启动 `last_queued` 计时——尽管任务仍在睡眠。后续唤醒不会替换这个非零时间戳，于是 `sched_info_arrive()` 把这段睡眠期间也计入 `run_delay`，导致 /proc/<tid>/schedstat 的 run-queue wait 统计被高估。

第二个漏洞：时间戳也可能在最终 delayed dequeue 时存活——`pick_next_entity()` 直接调用 `__dequeue_task()`，绕过了 `sched_info_dequeue()`，之后普通唤醒仍保留迁移时的时间戳。

`Fixes: 152e11f6df29 ("sched/fair: Implement delayed dequeue")`，`Cc: stable@vger.kernel.org`。

## 技术方案

`kernel/sched/core.c` 的 `enqueue_task()` 中：

```c
-	if (!(flags & ENQUEUE_RESTORE))
+	/* Delayed tasks remain asleep across migration requeues. */
+	if (!(flags & ENQUEUE_RESTORE) && !p->se.sched_delayed)
 		sched_info_enqueue(rq, p);
```

即对 `sched_delayed` 的任务在迁移重入队时不武装 `sched_info` 的 `last_queued` 时间戳，避免把睡眠时间算入 run delay。改动单文件 +2/-1。未在邮件中讨论被放弃的备选方案（如同时处理 `__dequeue_task()` 路径或复用 `is_blocked`）。

## 版本演进与当前进展

*current_version: v1（2026-11-25，`<20261125115519.2373653-1-hwenwur@gmail.com>`）*。当日刚发出，Kayra Cizmeci 回复指出与 Wei Yang 的既有工作重复；无新版本。

## Maintainer 意见与讨论焦点

- **Kayra Cizmeci（reviewer）**：指出 Wei Yang 已在处理同一问题（给出两个链接：`20261122121823.2572209-1-albin_yang@163.com` 与 `20261024042753.2276779-1-albin_yang@163.com`），建议「dropping this patch」或至少把两者协调成一个方案，并把 Wei Yang 加进 Cc。
- 当日缓存无 sched 维护者表态；无 NAK。分歧主要是重复工作——Wei Yang 的 `sched/stats: Fix run_delay over-count for tasks parked on the runqueue while blocked`（v3）也覆盖 DELAY_DEQUEUE 迁移场景，且已有 Review-by；本补丁只处理 `enqueue_task()` 的 `sched_delayed` 守卫，未涉及 `pick_next_entity()` 绕过 `sched_info_dequeue()` 的路径。

## 合入评估

*likelihood=low*。问题真实、reproducer 数据清晰，但已有 Wei Yang 的更完整方案在推进（覆盖 proxy donor 与 DELAY_DEQUEUE，今日已获 Kayra Reviewed-by），社区 reviewer 直接建议弃用或合并协调；本补丁还需处理 `pick_next_entity()` 绕过 `sched_info_dequeue()` 的第二个残留时间戳来源。*blocking_issues*：① 与 Wei Yang 既有补丁重复，需合并/协调；② 未覆盖最终 delayed dequeue 绕过 `sched_info_dequeue()` 的路径；③ 无维护者表态。*next_action*：作者与 Wei Yang/Kayra 协调——要么把本修复并入既有 `is_blocked` 方案，要么补充第二路径并说明为何需独立修复。

## 效果评估

作者在 4 vCPU KVM guest（开启 DELAY_DEQUEUE）上用 Python reproducer 测试：CPU0/CPU1 有竞争负载，worker 在 CPU0 运行 8ms、睡眠 40ms，交替试验中在睡眠时把它迁到 CPU1，对比迁移与不迁移的 `run_delay`（脚本见 gist）：

- 补丁前（摘录）：migrate=True 的 `run_delay_delta_ms` = 40.259 / 40.194 / 40.202；migrate=False = 0.223 / 0.229 / 0.230。
- 补丁后（摘录）：migrate=True = 0.005 / 0.620 / 0.236；migrate=False = 0.225 / 0.232 / 0.234。
- 汇总：每组 15 次试验，迁移任务 `run_delay` 增量从 40.167–40.259 ms 降至 0.005–0.624 ms；对照组补丁前 0.223–0.234 ms、补丁后 0.201–0.620 ms。

## 我可以参与的点

- **testing**：运行作者 KVM reproducer 与 Wei Yang 的 reproducer，对比两方案在 proxy donor、DELAY_DEQUEUE 睡眠迁移、`pick_next_entity()` 最终 delayed dequeue 三类路径下的 `run_delay` 统计，确认哪套更完整。
- **discussion**：在列表上协调两个方案的合并——例如在 Wei Yang 的 `is_blocked` 方案上评估是否仍需 `!p->se.sched_delayed` 守卫以覆盖 `pick_next_entity()` 绕过 `sched_info_dequeue()` 的残留时间戳。

## 参考链接

- v1 补丁: https://lore.kernel.org/all/20261125115519.2373653-1-hwenwur@gmail.com/
- Kayra 回复: https://lore.kernel.org/all/awbNyJl7j4z4wZ5H@scheduler.schedules/
- Wei Yang 的 v3 补丁: https://lore.kernel.org/all/20261122121823.2572209-1-albin_yang@163.com/
- Wei Yang 更早版本: https://lore.kernel.org/all/20261024042753.2276779-1-albin_yang@163.com/

---
id: sched-20261125-025
date: '2026-11-25'
subject: "sched/core: Avoid counting sleep time as run delay after migration"
subsystem: sched
type: fix
status: under_review
severity: medium
thread_root_msgid: "<20261125115519.2373653-1-hwenwur@gmail.com>"
lore_url: "https://lore.kernel.org/all/20261125115519.2373653-1-hwenwur@gmail.com/"
authors: [Wenwu Hou]
maintainers_involved: []
current_version: v1
patch_series:
  - version: v1
    msgid: "<20261125115519.2373653-1-hwenwur@gmail.com>"
    date: '2026-11-25'
    summary: "enqueue_task() 对 sched_delayed 任务跳过 sched_info_enqueue，避免迁移后睡眠计入 run_delay"
    review_outcome: "Kayra 指出与 Wei Yang 既有补丁重复，建议弃用或协调"
upstream_commit: null
fixes_commit: "152e11f6df29"
merged_branch: null
merge_assessment:
  likelihood: low
  blocking_issues:
    - "与 Wei Yang 已有的 is_blocked 方案重复，被建议弃用或合并协调"
    - "未覆盖 pick_next_entity() 最终 delayed dequeue 绕过 sched_info_dequeue() 的路径"
    - "无维护者表态"
  next_action: "与 Wei Yang/Kayra 协调并入既有方案或补全第二路径并说明理由"
contribution_opportunities:
  - kind: testing
    description: "对比本补丁与 Wei Yang 方案在三类 remap 路径下的 run_delay 统计"
  - kind: discussion
    description: "协调两方案合并，评估是否仍需 !sched_delayed 守卫覆盖 pick_next_entity 路径"
generated_at: "2026-11-26T00:54:00+08:00"
source_email_count: 2
related_articles: []
tags: [eevdf, cfs]
---
