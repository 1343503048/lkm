# sched_ext: Don't allow unlocked kfuncs from ops.dump() and ops.init_cids()

## TL;DR

Kuba Piecuch（Google）发 2 补丁收紧 sched_ext verifier 的 kfunc 权限：`scx_kf_allow_flags[]` 里 `ops.dump()` 与 `ops.init_cids()` 被授予 `SCX_KF_ALLOW_UNLOCKED`，使它们能调用会获取 rq/DSQ/pi 锁并可能嵌套触发 `ops.dequeue()` 的 kfunc（如 `scx_bpf_dsq_move*()`、`scx_bpf_dsq_reenq_task()`、`scx_bpf_select_cpu_*()`、`scx_bpf_create_dsq()`）。`scx_dump_state()` 在关中断、持 `scx_dump_lock` 下运行 `ops.dump()`（包括 hardirq 的 irq_work 与 SysRq-D），导致一次调试 dump 可能迁移任务并执行嵌套调度回调；`ops.init_cids()` 本只需在 cid 表发布前定稿 cid layout。Patch 1 移除 `ops.dump()` 的 UNLOCKED 权限并把 `ops.init_cids()` 限制为 `SCX_KF_ALLOW_INIT_CIDS`，Patch 2 新增 `unlocked_kfunc` selftest（含正反用例）。刚发出暂无 review。

## 背景与问题

`scx_kf_allow_flags[]` 给 `ops.dump()` 与 `ops.init_cids()` 授予了 `SCX_KF_ALLOW_UNLOCKED`。该组包含 `scx_bpf_create_dsq()`、`scx_bpf_dsq_move*()`、`scx_bpf_dsq_reenq_task()`、`scx_bpf_select_cpu_*()`。

1. `ops.dump()` 自 commit `07814a9439a3 ("sched_ext: Print debug dump after an error exit")` 起有 `SCX_KF_UNLOCKED`（因为调用者不持 rq lock）；commit `4c30f5ce4f7a ("sched_ext: Implement scx_bpf_dispatch[_vtime]_from_dsq()")` 让 DSQ move 可从 `SCX_KF_UNLOCKED` 上下文调用，commit `d1d3c1c6ae36 ("sched_ext: Add verifier-time kfunc context filter")` 把这个授权带入 `scx_kf_allow_flags[]`。但 `scx_dump_state()` 在关中断下持 `scx_dump_lock` 运行 `ops.dump()`，调用者包括 hardirq disable irq_work 和 SysRq-D。于是一次 live SysRq-D dump 里，`ops.dump()` 调用 `scx_bpf_dsq_move()` 会迁移任务并在 dump 内运行嵌套 SCX ops：

```
 sysrq_handle_sched_ext_dump()          /* may run in hardirq */
   scx_dump_state()
     raw_spin_lock_irqsave(&scx_dump_lock)
     ops_dump_init()                    /* arms scx_dump_data */
     ops.dump()
       scx_bpf_dsq_move()
         kf_switch_rq_lock(task_rq(p))
         raw_spin_lock(&dsq->lock)
         move_task_between_dsqs()
           move_remote_task_to_local_dsq()
             deactivate_task(src_rq)
             activate_task(dst_rq)
               ...
                 ops.dequeue()          /* nested SCX op */
```

嵌套 op 中任何 `scx_bpf_dump()` 也会把输出拼进正在进行的 dump（因为 `scx_dump_data` 已在该 CPU 上 armed）。`scx_bpf_dsq_reenq_task()` 同样获取 rq 与 DSQ 锁，`scx_bpf_select_cpu_*()` 会取 `p->pi_lock` 并运行 idle CPU 选择。`ops.dump_cpu()` 与 `ops.dump_task()` 已经禁止全部上下文敏感 kfunc。

2. `ops.init_cids()` 由 commit `874fdc0e86e4 ("sched_ext: Add ops.init_cids() to finalize the cid layout before init")` 在 `SCX_KF_ALLOW_INIT_CIDS` 之外一并给了 `SCX_KF_ALLOW_UNLOCKED`。`ops.init_cids()` 在 `scx_cid_publish_tables()`、`scx_arena_pool_init()`、`scx_alloc_pshards()` 之前运行，唯一职责是通过 `scx_bpf_cid_override()` 定稿 cid layout，没有理由创建 DSQ 或调用 DSQ move/requeue kfunc。

## 技术方案

Patch 1（`kernel/sched/ext/ext.c`，+6/-2）：

- 从 `scx_kf_allow_flags[]` 删除 `[SCX_OP_IDX(dump)] = SCX_KF_ALLOW_UNLOCKED`。
- 将 `[SCX_OP_IDX(init_cids)]` 从 `SCX_KF_ALLOW_UNLOCKED | SCX_KF_ALLOW_INIT_CIDS` 改为仅 `SCX_KF_ALLOW_INIT_CIDS`，并加注释说明 `ops.init_cids()` 运行时机与职责（其余放 `ops.init()`）。
- 保留的其余 `SCX_KF_ALLOW_UNLOCKED` ops 都在进程上下文、IRQs enabled 且不持 rq/DSQ/pi 锁。
- `Fixes: 4c30f5ce4f7a ("sched_ext: Implement scx_bpf_dispatch[_vtime]_from_dsq()")`、`Fixes: 874fdc0e86e4 ("sched_ext: Add ops.init_cids() to finalize the cid layout before init")`。

Patch 2（selftests）：新增 `unlocked_kfunc` 测试（`tools/testing/selftests/sched_ext/unlocked_kfunc.*`，+258 行）验证 verifier 行为：

- 正例：cpu-form 与 cid-form 调度器验证 `ops.init()`/`ops.exit()` 可调用 `scx_bpf_create_dsq()`、`scx_bpf_dsq_move()`、`scx_bpf_dsq_reenq_task()`、`scx_bpf_select_cpu_dfl()`；`ops.dump()` 可调用 `scx_bpf_dump()`；`ops.init_cids()` 可调用 `scx_bpf_cid_override()`。
- 反例：两个负向调度器验证 verifier 以 `-EACCES` 拒绝 `ops.dump()` 中的 `scx_bpf_dsq_move()` 与 `ops.init_cids()` 中的 `scx_bpf_create_dsq()`。

作者注明补丁用 AI 编码助手协助写成。

## 版本演进与当前进展

*current_version: v1（2026-11-23，`<20261123135343.4131146-1-jpiecuch@google.com>`，2 补丁）*。首版刚发出，暂无 review；作者给出未打 patch 1 时测试失败输出：

```
ERR: unlocked_kfunc.c:49
unlocked_kfunc_fail_dump loaded when it should have been rejected
not ok 1 unlocked_kfunc #
```

## Maintainer 意见与讨论焦点

当日缓存无维护者/社区回复。潜在争议点：`ops.dump()` 过去被允许调用部分 kfunc 是否是为调试便利而刻意设计，收紧后可能影响依赖 `ops.dump()` 创建 DSQ/移动任务的树外调度器（作者称所有 in-tree 调度器均未在 dump/init_cids 中调用这些 kfunc）。其余方向明确：`ops.dump_cpu()`/`ops.dump_task()` 已有同样限制，`ops.init_cids()` 职责单一。

## 合入评估

*likelihood=medium*。修复针对真实可触发的 hardirq/SysRq-D 下嵌套调度回调风险，带 Fixes 与 selftest；但刚发出无 review，且改动 verifier 权限需 sched_ext 维护者确认对树外调度器的兼容性。*blocking_issues*：等 Tejun Heo 等 sched_ext 维护者 review/ack；确认是否影响已知树外调度器。*next_action*：维护者 review 后收进 sched_ext/for-7.4-fixes。

## 效果评估

无性能数据。效果为 verifier 层面禁止从 `ops.dump()`/`ops.init_cids()` 调用 unlocked 组里的敏感 kfunc；selftest 在未修时失败、修复后应通过（作者未在邮件中给打补丁后的完整通过输出）。属正确性/健壮性修复。

## 我可以参与的点

- **testing**：在 `CONFIG_SCHED_CLASS_EXT` + BPF selftests 环境下运行新增 `unlocked_kfunc` 测试，并验证 `ops.dump()` 仍可调用 `scx_bpf_dump()`、`ops.init_cids()` 仍可调用 `scx_bpf_cid_override()`。
- **review**：审计 `scx_kf_allow_flags[]` 其余 `SCX_KF_ALLOW_UNLOCKED` 项的调用上下文（是否都保证进程上下文/IRQ enabled/无 rq/DSQ/pi 锁），并确认收紧是否影响树外调度器。

## 参考链接

- lore thread（cover）: https://lore.kernel.org/all/20261123135343.4131146-1-jpiecuch@google.com/
- patch 1/2: https://lore.kernel.org/all/20261123135343.4131146-2-jpiecuch@google.com/
- patch 2/2（selftest）: https://lore.kernel.org/all/20261123135343.4131146-3-jpiecuch@google.com/

---
id: sched-20261123-008
date: '2026-11-23'
subject: "sched_ext: Don't allow unlocked kfuncs from ops.dump() and ops.init_cids()"
subsystem: sched
type: fix
status: under_review
severity: medium
thread_root_msgid: "<20261123135343.4131146-1-jpiecuch@google.com>"
lore_url: "https://lore.kernel.org/all/20261123135343.4131146-1-jpiecuch@google.com/"
authors: [Kuba Piecuch]
maintainers_involved: []
current_version: v1
patch_series:
  - version: v1
    msgid: "<20261123135343.4131146-1-jpiecuch@google.com>"
    date: '2026-11-23'
    summary: "2 补丁：移除 ops.dump 的 ALLOW_UNLOCKED、限制 ops.init_cids 为 INIT_CIDS，并加 unlocked_kfunc selftest"
    review_outcome: "刚发出，暂无 review"
upstream_commit: null
fixes_commit: "4c30f5ce4f7a"
merged_branch: null
merge_assessment:
  likelihood: medium
  blocking_issues: ["等待 sched_ext 维护者 review/ack", "需确认对树外调度器的影响"]
  next_action: "维护者确认后收进 sched_ext/for-7.4-fixes"
contribution_opportunities:
  - kind: testing
    description: "运行 unlocked_kfunc selftest，验证正反例及 dump/init_cids 允许的 kfunc 仍可用"
  - kind: review
    description: "审计其余 SCX_KF_ALLOW_UNLOCKED op 的调用上下文及对树外调度器的兼容性"
generated_at: "2026-11-24T09:00:00+08:00"
source_email_count: 3
related_articles: []
tags: [sched_ext, sched_debug]
---
