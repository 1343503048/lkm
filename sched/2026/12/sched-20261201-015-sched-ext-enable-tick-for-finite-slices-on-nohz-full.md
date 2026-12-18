# sched_ext: Enable tick for finite slices on nohz_full

## TL;DR
Kuba Piecuch 将 Andrea Righi 的上游修复（`4ec10f38ff901dc10503d57cbdcf941248419ac1`）回移植到 **6.18.y stable**：修复 nohz_full CPU 上 sched_ext 有限 slice 任务可能不启用调度 tick、导致 slice 无法到期的问题。根因是 `set_next_task_scx()` 在 `__schedule()` 更新 `rq->curr` 之前检查 tick 依赖（看到 outgoing 的 non-EXT/idle 任务而允许停 tick），以及 enqueue/dequeue 路径在 `rq->curr` 切换前更新依赖造成依赖丢失或残留。修复是在 nohz_full CPU 上选中有限 slice 的 EXT 任务时无条件设置 `TICK_DEP_BIT_SCHED`，并在最后一个可运行 EXT 任务离开时忽略 outgoing EXT slice 状态。作者给出 v6.18.65 上 custom BPF reproducer 5/5 失败→10/10 通过、runner 23/23 通过的数据。暂无维护者回复。

## 背景与问题
`set_next_task_scx()` 在 `__schedule()` 更新 `rq->curr` 之前刷新 tick 依赖。存在三种不一致：

1. 从非 EXT 任务（如 idle）切换到有有限 slice 的 EXT 任务时，`sched_update_tick_dependency()` 检查的是 outgoing 任务，可能允许 tick 继续停着。
2. 没有 slice 类型迁移也会丢失依赖：有限 slice 任务离开 CPU 进入 idle 后，enqueue 路径可能针对 idle 的 `rq->curr` 清除依赖，但 `SCX_RQ_CAN_STOP_TICK` 仍记录有限 slice，于是下一个有限 slice 任务跳过 transition block，在没有 tick 的情况下运行，无法让 slice 到期。
3. 反向不匹配：最后一个有限 slice EXT 任务被 dequeue 时，`sub_nr_running()` 在 `rq->curr` 改变前更新依赖，outgoing 任务状态可能让依赖在 CPU 进入 idle 后仍然置位。

此外，`scx_can_stop_tick()` 在 `@rq->curr` 仍指向已 dequeue 的 outgoing EXT 任务时，可能依据其 stale slice 状态判断。

## 技术方案
单补丁回移植，`kernel/sched/ext.c`（+38/-15），等价于上游 commit `4ec10f38ff901dc10503d57cbdcf941248419ac1`，带 `Fixes: 22a920209ab6 ("sched_ext: Implement tickless support")`：

- **`set_next_task_scx()`**：改为按 slice 类型分两支：
  - 若 `p->scx.slice == SCX_SLICE_INF` 且未置 `SCX_RQ_CAN_STOP_TICK`：置位 `SCX_RQ_CAN_STOP_TICK`，调用 `sched_update_tick_dependency(rq)`，并 `update_other_load_avgs(rq)`（注释解释 bypass 模式总是分配有限 slice，故此分支下 outgoing 任务可安全评估）。
  - 否则（有限 slice）：若已置 `SCX_RQ_CAN_STOP_TICK` 则清位并 `update_other_load_avgs(rq)`；随后**若 `tick_nohz_full_cpu(cpu_of(rq))` 则无条件 `tick_nohz_dep_set_cpu(cpu_of(rq), TICK_DEP_BIT_SCHED)`**（注释：`@rq` 仍引用 outgoing 调度上下文；有限 slice 本身已足以要求 tick）。
- **`scx_can_stop_tick()`**：将 `scx_rq_bypassing()` 检查移到 `p->sched_class != &ext_sched_class` 与 `!rq->scx.nr_running` 之后；新增：若 `!rq->scx.nr_running` 则直接返回 true（`@rq->curr` 可能是已 dequeue 的 outgoing EXT 任务，若 rq 上没有计入的 EXT 任务则忽略其 stale slice 状态；若从 DSQ dispatch 新任务，`set_next_task_scx()` 会为 incoming 任务更新依赖）。
- 作者说明：回移植路径适配到 6.18 的 `kernel/sched/ext.c`，并把 `scx_rq_bypassing()` 移到 `!rq->scx.nr_running` 检查之后；补丁在 AI 助手协助下准备，作者已 review 并验证工具所跑测试。

## 版本演进与当前进展
*current_version: v1（2026-12-01，`<20261201100626.3602852-1-jpiecuch@google.com>`，单补丁 stable backport）*。

- 2026-12-01：Kuba Piecuch 发出面向 6.18.y 的回移植（原作者 Andrea Righi，`Signed-off-by: Andrea Righi`、`Signed-off-by: Tejun Heo`，Kuba 追加适配说明），并附 v6.18.65 上的测试结果。暂无 review 回复或新版本。

## Maintainer 意见与讨论焦点
- 当日缓存无维护者或 reviewer 回复。补丁保留了上游 `Signed-off-by: Andrea Righi`、`Signed-off-by: Tejun Heo`，Kuba 负责适配并测试；6.18.y stable 维护者尚未表态。
- 邮件中作者自述关注点：回移植与上游的差异（路径适配与 `scx_rq_bypassing()` 位置调整）是否保持语义等价；v6.18.65 上 `select_cpu_vtime.bpf.c` 存在无关的构建失败，跑 runner 时需本地绕过（非本补丁问题）。
- 无分歧/NAK 记录。

## 合入评估
*likelihood=high*。有明确上游 commit（`4ec10f38ff901dc10503d57cbdcf941248419ac1`）与 `Fixes:` 标签，针对 stable 6.18.y；作者给出 custom reproducer 5/5 失败→10/10 通过、sched_ext selftest runner 23/23 通过且无 warning/lockdep splat 的验证数据。*blocking_issues*：① 6.18.y stable 维护者尚未 review/收取；② 需确认回移植对 6.18 路径的适配（`scx_rq_bypassing()` 位置调整、无 `SCX_RQ_IN_DISPATCH` 等 v7.4 新语义差异）语义等价；③ v6.18.65 上无关的 `select_cpu_vtime.bpf.c` 构建失败不影响本补丁但需在说明中澄清。*next_action*：stable 6.18.y 维护者评审并合入；若有反馈，作者按 6.18 树调整。

## 效果评估
作者在 v6.18.65（`CONFIG_NO_HZ_FULL=y`、`CONFIG_SCHED_CORE=y`、`CONFIG_PROVE_LOCKING=y`、`nohz_full=1-3` 启动）上测试：
- 自定义 BPF reproducer（在 nohz_full CPU 上走 `SCX_SLICE_INF -> idle -> finite` 与 `finite -> idle -> finite` slice 转换）：无回移植失败 5/5，有回移植通过 10/10。
- `tools/testing/selftests/sched_ext/runner`：23/23 通过（本地绕开 v6.18.65 上无关的 `select_cpu_vtime.bpf.c` 构建失败后），无 kernel warning 或 lockdep splat。
属正确性修复，无性能数据。

## 我可以参与的点
- **testing**：在 6.18.y 候选内核 + `CONFIG_NO_HZ_FULL=y`、`CONFIG_SCHED_CORE=y` 上复跑作者的 custom BPF reproducer 与 `tools/testing/selftests/sched_ext/runner`，并覆盖 `SCX_SLICE_INF`/finite 及 dequeue 到 idle 的转换。
- **review**：核对 6.18 回移植中 `set_next_task_scx()`/`scx_can_stop_tick()` 与上游 `4ec10f38ff901dc10503d57cbdcf941248419ac1` 的差异，确认 `scx_rq_bypassing()` 位置调整与 `!rq->scx.nr_running` 提前返回语义等价。
- **discussion**：在列表中确认 6.18.y stable 是否也需同步 v6.12 等更早 stable 分支（若该上游修复同样适用）。

## 参考链接
- 6.18.y 回移植补丁: https://lore.kernel.org/all/20261201100626.3602852-1-jpiecuch@google.com/
- 上游 commit（引用）: 未获取到 lore 链接（补丁正文给出 `4ec10f38ff901dc10503d57cbdcf941248419ac1`）
- tip-bot commit: 未获取到
- stable backport: 本邮件即为 6.18.y 回移植，尚未获取到合入确认

---
id: sched-20261201-015
date: '2026-12-01'
subject: "sched_ext: Enable tick for finite slices on nohz_full"
subsystem: sched
type: fix
status: under_review
severity: medium
thread_root_msgid: "<20261201100626.3602852-1-jpiecuch@google.com>"
lore_url: "https://lore.kernel.org/all/20261201100626.3602852-1-jpiecuch@google.com/"
authors: [Andrea Righi, Kuba Piecuch]
maintainers_involved: []
current_version: v1
patch_series:
  - version: v1
    msgid: "<20261201100626.3602852-1-jpiecuch@google.com>"
    date: '2026-12-01'
    summary: "6.18.y 回移植：nohz_full 上有限 slice EXT 任务无条件置 TICK_DEP_BIT_SCHED；scx_can_stop_tick 在无 EXT 任务时忽略 stale slice"
    review_outcome: "暂无回复；作者给出 v6.18.65 reproducer 5/5 失败→10/10 通过、runner 23/23 通过"
upstream_commit: "4ec10f38ff901dc10503d57cbdcf941248419ac1"
fixes_commit: "22a920209ab6"
merged_branch: null
merge_assessment:
  likelihood: high
  blocking_issues:
    - "6.18.y stable 维护者尚未 review/收取"
    - "需确认 6.18 回移植中 scx_rq_bypassing() 位置与无 v7.4 新语义下的等价性"
    - "v6.18.65 上 select_cpu_vtime.bpf.c 构建失败为无关问题"
  next_action: "stable 6.18.y 维护者评审并合入；作者按需按 6.18 树调整"
contribution_opportunities:
  - kind: testing
    description: "在 6.18.y + NOHZ_FULL/CORE 内核复跑 custom reproducer 与 sched_ext runner"
  - kind: review
    description: "核对回移植与上游 commit 的差异及 scx_can_stop_tick 提前返回语义"
  - kind: discussion
    description: "确认更早 stable 分支（如 6.12）是否也需同步回移植"
generated_at: "2026-12-01T23:59:00+08:00"
source_email_count: 1
related_articles: []
tags: [sched_ext, nohz]
---
