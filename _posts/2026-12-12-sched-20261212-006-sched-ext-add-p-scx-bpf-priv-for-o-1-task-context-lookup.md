---
id: sched-20261212-006
date: '2026-12-12'
subject: 'sched_ext: Add p->scx.bpf_priv for O(1) task context lookup'
subsystem: sched
type: feature
status: under_review
severity: none
thread_root_msgid: <20261212014406.2730744-1-changwoo@igalia.com>
lore_url: https://lore.kernel.org/all/20261212014406.2730744-1-changwoo@igalia.com/
authors:
- Changwoo Min
maintainers_involved:
- Andrea Righi
- Tejun Heo
current_version: v5
patch_series:
- version: v1
  msgid: <20261201054850.780664-1-changwoo@igalia.com>
  date: '2026-12-01'
  summary: 5 补丁：新增 scx_bpf_sched_id()/task_sched_id() 与 p->scx.bpf_data/scx_bpf_task_set_data()，转换
    scx_qmap 并加两个 selftest
  review_outcome: Andrea 提改名 bpf_priv、exit_task 重填泄漏、ENABLED 转移三点；作者全部接受
- version: v2
  msgid: <20261203045618.982539-1-changwoo@igalia.com>
  date: '2026-12-03'
  summary: 8 补丁：改名 bpf_priv/set_priv/priv，重置 task fields 移到 exit_task 后，增加 enabled
    补丁与 sub_handoff selftest
  review_outcome: Tejun 质疑 enabled 补丁、指出写竞争可泄漏、!CONFIG_EXT_SUB_SCHED 问题；Andrea 建议
    CO-RE helper
- version: v3
  msgid: <20261206053728.2026272-1-changwoo@igalia.com>
  date: '2026-12-06'
  summary: 6 补丁：生命周期 init_task 后至 exit_task 前并内核清零；set_priv 锁下检查所有权/no_tracing；task_sched_id
    改 CO-RE helper；qmap/selftest 修正
  review_outcome: Andrea 给整系列 R-b（32 位与 rcu_read_lock 两条非阻塞意见）；Tejun 尚未对 v3 表态
- version: v4
  msgid: <20261209154450.1281432-1-changwoo@igalia.com>
  date: '2026-12-09'
  summary: 无 CONFIG_EXT_SUB_SCHED 也维护 p->scx.sched；init_task 可设 staged 值；set_priv
    只查 sched 所有权并用 op 锁/pi_lock、smp_store_release、仅 64 位；qmap 从 init_task 缓存；selftest
    健壮性
  review_outcome: Tejun 指出 init_task 被抢占时其它 op 可错 stage、runner 需先离 SCHED_EXT、sub_handoff
    用 waitpid、fork 内部 tracing 问题
- version: v5
  msgid: <20261212014406.2730744-1-changwoo@igalia.com>
  date: '2026-12-12'
  summary: 7 补丁：scx_prog_is_init_task 精确识别 init_task 程序再 stage；selftest runner 先切
    SCHED_OTHER、waitpid(WUNTRACED)、util.o 构建顺序、无 kfunc skip；Andrea R-b patches 1/3/4/5
  review_outcome: 作者逐条回复 Tejun v4 意见；本日缓存未见 Tejun 对 v5 回复；fork 内部 tracing 问题保持现状并给出论证
upstream_commit: null
fixes_commit: null
merged_branch: null
merge_assessment:
  likelihood: high
  blocking_issues:
  - 等待 Tejun Heo 对 v5 的 Ack，尤其 fork 内部 tracing 是否接受 copy_process 发布前不可达的论证
  - patches 2/6/7 尚无明确 Reviewed-by
  - fork 内部 tracing 的边界目前仅作者论证，未见维护者明示接受
  next_action: Tejun 复核 v5；若无新意见可进 sched_ext/for-next，并凭 Andrea 的 R-b 收取 patches 1/3/4/5
contribution_opportunities:
- kind: testing
  description: 跑 sched_id/task_bpf_priv/sub_handoff selftest，并在 ops.init_task 人为睡眠/抢占下验证
    scx_prog_is_init_task staging 隔离
- kind: testing
  description: 在 32 位内核验证 kfunc 缺失时 compat wrapper 与 selftest skip，以及 scx_qmap 读取回退
- kind: review
  description: 审 scx_bpf_task_set_priv 锁获取死锁风险、scx_sub_init_cancel_task 清 bpf_priv_oob
    竞态、p->scx.sched 无 sub_sched 时 RCU 读路径
- kind: discussion
  description: 补充 fork 内部 tracing（copy_creds 等）可达性与 p->scx 字段值实测，帮助判断是否需额外守卫
generated_at: '2026-12-12T23:59:00+08:00'
source_email_count: 9
related_articles:
- sched-20261201-010
- sched-20261203-004
- sched-20261205-004
- sched-20261206-002
tags:
- sched_ext
- perf
title: 'sched_ext: Add p->scx.bpf_priv for O(1) task context lookup'
layout: article
---

## TL;DR

本文为增量更新，完整脉络见下。

- <a class="article-ref" href="/lkm/2026/12/01/sched-20261201-010-sched-ext-add-p-scx-bpf-data-for-o-1-task-context-lookup.html">sched-20261201-010</a>：Changwoo Min 的 5 补丁系列为 sched_ext 增加 `p->scx.bpf_data`（opaque u64，由任务所属调度器通过 `scx_bpf_task_set_data()` 设置，通常是 task context 的 arena 指针），任意 BPF 程序（含 tracing）可用一次普通 load 读取，替代每次回调中的 `bpf_task_storage_get()`；配合 `scx_bpf_sched_id()` / `scx_bpf_task_sched_id()` 在 sub-scheduler 场景识别自己的值；带 `scx_qmap` 示例、2 个 selftest；作者给出 192-CPU AMD EPYC 上 sysbench/MariaDB 的 `bpf_stats` 改善数据（`ops.select_cpu()` 每次调用便宜 9%、`ops.running()` 便宜 12%，scx_lavd BPF 程序占用总 CPU 时间少 6%）。Andrea Righi 当日评审肯定方向并提出改名 bpf_priv、`ops.exit_task()` 重填泄漏、ENABLED 状态转移三点，作者全部接受。
- <a class="article-ref" href="/lkm/2026/12/03/sched-20261203-004-sched-ext-add-p-scx-bpf-priv-for-o-1-task-context-lookup.html">sched-20261203-004</a>：v2 发出（8 补丁），按 Andrea 意见全部落实：字段与 kfunc 改名 `bpf_priv`/`scx_bpf_task_set_priv()`/`scx_bpf_task_priv()`；新增把 task 字段重置移到 `ops.exit_task()` 之后的补丁与提前标 ENABLED 的补丁；新增 sub-scheduler handoff selftest；沿用 v1 性能数据；当日无新 review。
- <a class="article-ref" href="/lkm/2026/12/05/sched-20261205-004-sched-ext-add-p-scx-bpf-priv-for-o-1-task-context-lookup.html">sched-20261205-004</a>：v2 收到 Tejun Heo 逐补丁 review——patch 1（字段重置）已合入 `sched_ext/for-7.4-fixes`（`82cd5232be43`）；Tejun 质疑 patch 2 enabled 检查必要性、指出 patch 3 无 `CONFIG_EXT_SUB_SCHED` 对 dead task 返回 root id、patch 5 sub-sched 并发写可跨 scheduler 泄漏并建议参考 `scx_bpf_cpuperf_set()` 加锁；另转贴一份 AI 生成的 selftest review（未核实）。
- <a class="article-ref" href="/lkm/2026/12/06/sched-20261206-002-sched-ext-add-p-scx-bpf-priv-for-o-1-task-context-lookup.html">sched-20261206-002</a>：v3 发出（6 补丁），落实全部 v2 意见：字段重置补丁合入后移除、删除 enabled 补丁；值生命周期改为 `ops.init_task()` 之后到 `ops.exit_task()` 之前，`ops.exit_task()` 后内核清零；`scx_bpf_task_set_priv()` 在任务锁下检查所有权、禁止 tracing 调用；`scx_bpf_task_sched_id()` 改为 CO-RE helper `scx_task_sched_id()`；qmap 与 selftest 按 Tejun 意见修正；Andrea 给整系列 `Reviewed-by`（提 32 位 u64 撕裂与 rcu_read_lock 覆盖两条非阻塞意见）；Tejun 尚未对 v3 表态。
- sched-20261212（今天）：**v5 发出（7 补丁，基于 `sched_ext/for-next 31f4eeaf9b7b`）**。相对 v4→v5 的关键改动：① `scx_bpf_task_set_priv()` 仅当调用程序本身就是 `ops.init_task()` 的 struct_ops member 时才把值 staged 到 `bpf_priv_oob`（用 `scx_prog_is_init_task()` 检查 `aux->st_ops && aux->attach_st_ops_member_off == offsetof(struct sched_ext_ops, init_task)`），避免 `ops.init_task()` 睡眠/被抢占期间运行的其它 op 把值 stage 给新调度器（回应 Tejun 与 Sashiko）；② selftest 在 `task_bpf_priv` 加载调度器前先把 runner 从 `SCHED_EXT` 切回 `SCHED_OTHER`（Tejun）；③ `sub_handoff` 目标用 `waitpid(WUNTRACED)` 等待而不再读 `/proc`（Tejun，避免跨 PID namespace 读错）；④ `util.o` 在 libbpf 安装头文件之后再 build（Sashiko）；⑤ 在不含 `scx_bpf_task_set_priv()` 的内核上跳过 `task_bpf_priv`。Changwoo 同时在回复 Tejun 的邮件中逐条确认修复，并对「tracing 程序在 `copy_creds()` 等 fork 内部函数看到未发布子任务」的意见回应：子任务在 `copy_process()` 发布前不可通过 pid/task 迭代器到达，调度 op 也只在 `sched_fork()` 重置 `p->scx` 后看到它，所有调度字段都还是父任务副本，故维持现状。Andrea Righi 已对 patches 1/3/4/5 给出 `Reviewed-by`；**本日缓存未见 Tejun 对 v5 的回复**。

## 背景与问题

（承接 <a class="article-ref" href="/lkm/2026/12/01/sched-20261201-010-sched-ext-add-p-scx-bpf-data-for-o-1-task-context-lookup.html">sched-20261201-010</a> 至 <a class="article-ref" href="/lkm/2026/12/06/sched-20261206-002-sched-ext-add-p-scx-bpf-priv-for-o-1-task-context-lookup.html">sched-20261206-002</a>）BPF 调度器把每任务上下文放在 task local storage，或放在通过它可达的 arena 分配中，并在几乎每个回调里查找；每次查找都是一次 `bpf_task_storage_get()` 调用，成为高频回调开销。任意 BPF 程序（含 tracing）若想读取当前任务的调度器私有上下文也需先查询 task storage。在 sub-scheduler（层级调度）场景下，一个调度器经 waker、tracing 程序或迭代触及的任务可能属于另一个调度器，某调度器存进任务的值对其它调度器没有意义，需要区分「谁的」值。v1 还存在生命周期与所有权语义不清的问题（`ops.exit_task()` 可重填、并发写可跨 scheduler 泄漏），v2/v3 因此把所有权定义为「从 `ops.init_task()` 之后到 `ops.exit_task()` 之前属于任务所属调度器」并在任务锁下做所有权检查。v4 进一步按 Tejun 意见让 `ops.init_task()` 就能设置值（staged 于 `bpf_priv_oob`，随 `p->scx.sched` 切换安装/清除），并在无 `CONFIG_EXT_SUB_SCHED` 时也维护 `p->scx.sched`。v5 的问题来自 v4 的 review：ops.init_task() 可能睡眠或被抢占，期间运行的同一 current 上的其它 op 会看到 `kf_init_task == p` 并把值错误地 stage 给新调度器；因此 v5 用 struct_ops member offset 精确识别「调用程序是否就是 ops.init_task()」。另外 selftest 在 PID namespace、runner 调度类、头文件构建顺序等方面仍有 Tejun/Sashiko 指出的健壮性问题。

## 技术方案

v5 为 7 补丁（`include/linux/sched/ext.h`、`kernel/sched/ext/{ext,idle,internal,sub}.[ch]`、`kernel/sched/sched.h`、`tools/sched_ext/...`、`tools/testing/selftests/sched_ext/...`，共 20 文件 +1425/−128）：

1. **`sched_ext: Add scx_bpf_sched_id() and scx_task_sched_id()`**：`scx_bpf_sched_id()` 为 kfunc（`KF_IMPLICIT_ARGS`，返回调用调度器 id，0 表示无）；`compat.bpf.h` 的 CO-RE helper `scx_task_sched_id(p)` 读 `p->scx.sched` 返回拥有者 id（0 表示无），用 `bpf_rcu_read_lock()` 兼容 sleepable 程序；`p->scx.sched` 不再受 `CONFIG_CGROUPS`/`CONFIG_EXT_SUB_SCHED` 保护而始终维护，`scx_set_task_sched()` 移为 `sub.h` 内联 `rcu_assign_pointer()`。含 Andrea 的 `Reviewed-by`。
2. **`selftests/sched_ext: Share common test helpers in util.c`**：把通用 test helper 抽到 `util.c`/`util.h`。
3. **`selftests/sched_ext: Test scx_bpf_sched_id() and scx_task_sched_id()`**：partial-switch 调度器；probe() 与 struct_ops 关联，测试任务在切 SCHED_EXT 前后都报告该调度器 id，卸载后两者读 0，第二个实例 id 更大。含 Andrea `Reviewed-by`。
4. **`sched_ext: Add p->scx.bpf_priv for O(1) task context lookup`**：`struct sched_ext_entity` 增 `u64 bpf_priv`、`u64 bpf_priv_oob` 与 `struct task_struct *kf_init_task`；`scx_reset_task_fields()` 之后/切离调度器时按所有权清除；`__scx_init_task()` 在调用 `ops.init_task()` 前后设置/清除 `current->scx.kf_init_task`，失败或 `scx_sub_init_cancel_task()` 时清 `bpf_priv_oob`；`scx_bpf_task_set_priv()`（仅 `CONFIG_64BIT` 提供，`KF_IMPLICIT_ARGS`）在持任务 rq lock/pi_lock 下检查 `p->scx.sched` 所有权，`smp_store_release()` 发布值，从 `ops.init_task()` 自身调用则 staged 到 `bpf_priv_oob`，安装 `bpf_priv` 时切换 `p->scx.sched` 并清旧调度器值；拒绝 tracing 程序与 `ops.sub_caps_updated()` 调用；`select_cpu_from_kfunc()` 共享同一 helper，`ops.enqueue()` 不能再为其它任务选 CPU；`compat.bpf.h` 提供 `scx_bpf_task_set_priv___new` 与 `scx_bpf_task_priv()`。**v5 新增的关键点**：`scx_prog_is_init_task(aux)` 只对 `aux->st_ops && aux->attach_st_ops_member_off == offsetof(struct sched_ext_ops, init_task)` 的调用程序允许 stage（`static_assert` 确认 cid 形式共享偏移），回应 Tejun/Sashiko。含 Andrea `Reviewed-by`。
5. **`sched_ext: scx_qmap: Cache task_ctx in p->scx.bpf_priv`**：`qmap_init_task()` 把 task_ctx arena 指针以 `scx_bpf_sched_id()` 打 tag 后存入字段（高 32 位带 bit 31 置位的 id、低 32 位指针低位；id 永不复用、指针高 32 位由 arena 共享），`lookup_task_ctx()` 一次 load + tag 比较命中直接重建指针否则回退 task storage，`qmap_exit_task()` 释放前清值；`qmap_dump_task()` 也使用 `lookup_task_ctx()`。含 Andrea `Reviewed-by`。
6. **`selftests/sched_ext: Test p->scx.bpf_priv across class changes`**：验证 `ops.enable/disable/exit_task` 存取、fork 不继承、SCHED_OTHER 下值保留、卸载后内核清零且写入失败等；v5 增加「先把 runner 切离 `SCHED_EXT` 再加载调度器」、在不支持 kfunc 的内核上 skip。
7. **`selftests/sched_ext: Test task field reset across sub-scheduler handoffs`**：root/sub-scheduler 双向 handoff 测试 staging、`scx_task_sched_id()` 在接收者 `ops.init_task()` 中报告旧 id、`ops.exit_task()` 写入后在接收者 `ops.enable()` 清零等；v5 改用 `waitpid(WUNTRACED)` 等待 sub_handoff 目标，不再读 `/proc`，并构建 `util.o` 于 libbpf 头文件安装之后。

## 版本演进与当前进展

*current_version: v5（2026-12-12，`<20261212014406.2730744-1-changwoo@igalia.com>`，7 补丁）*。

- v1（2026-12-01，`<20261201054850.780664-1-changwoo@igalia.com>`，5 补丁）：首发 `bpf_data` + kfunc + selftest；Andrea 提三点意见（改名 bpf_priv、`ops.exit_task()` 重填泄漏、ENABLED 状态转移移到 `__scx_enable_task()`）。
- v2（2026-12-03，`<20261203045618.982539-1-changwoo@igalia.com>`，8 补丁）：改名 bpf_priv/set_priv/priv，新增字段重置与 enabled 补丁、sub_handoff selftest；Tejun 逐补丁 review（<a class="article-ref" href="/lkm/2026/12/05/sched-20261205-004-sched-ext-add-p-scx-bpf-priv-for-o-1-task-context-lookup.html">sched-20261205-004</a>）。
- v3（2026-12-06，`<20261206053728.2026272-1-changwoo@igalia.com>`，6 补丁）：生命周期改 init_task 后至 exit_task 前、锁下所有权检查、CO-RE helper、qmap/selftest 修正；Andrea 给整系列 R-b（<a class="article-ref" href="/lkm/2026/12/06/sched-20261206-002-sched-ext-add-p-scx-bpf-priv-for-o-1-task-context-lookup.html">sched-20261206-002</a>）。
- v4（2026-12-09，`<20261209154450.1281432-1-changwoo@igalia.com>`）：按 Tejun/Andrea/Sashiko 意见——无 `CONFIG_EXT_SUB_SCHED` 也维护 `p->scx.sched`、`ops.init_task()` 可设置 staged 值、`scx_bpf_task_set_priv()` 只查 `p->scx.sched` 所有权并用 op 的锁/pi_lock、`smp_store_release()` 发布、仅 64 位提供 kfunc、拒绝 `ops.sub_caps_updated()` 调用、`scx_bpf_task_priv()` 取 const 指针；删 `rq->scx.in_select_cpu`；`scx_qmap` 从 `qmap_init_task()` 缓存并删 `qmap_enable()`；selftest 多项健壮性修正。Tejun 10-10 对 v4 的 review（本日 Changwoo 回复中被引用）指出 init_task 被抢占/睡眠时其它 op 可错误 stage、runner 需先离开 SCHED_EXT、`sub_handoff` 等待不要读 `/proc`、`copy_creds()` 等 fork 内部函数可见性问题。
- **2026-12-12（今天）**：v5 发出（7 补丁），逐条落实 Tejun 的 v4 意见（见上）并在回复中解释对 fork 内部 tracing 问题的立场；Andrea Righi 的 `Reviewed-by` 保留在 patches 1/3/4/5；**Tejun 尚未对 v5 回复**，无 v6。

## Maintainer 意见与讨论焦点

- **Tejun Heo（sched_ext 维护者）**：v4 阶段的 review（本日通过 Changwoo 的逐条回复与 cover changelog 体现）：① `scx_bpf_task_set_priv()` 从 `ops.init_task()` stage 值的方式有漏洞——`ops.init_task()` 可能睡眠/被抢占，期间同一 current 上运行的其它 op 也会被当成 init_task 而 stage 错值给新调度器；Changwoo 在 v5 用 `scx_prog_is_init_task()`（`aux->st_ops` 与 `attach_st_ops_member_off` 匹配 `offsetof(init_task)`）修复。② `task_bpf_priv` selftest 的 runner 需在加载调度器前先切到 `SCHED_OTHER`；v5 已改。③ `sub_handoff` 目标不应读 `/proc`（可能属于别的 PID namespace），应用 `waitpid(WUNTRACED)`；v5 已改。④ 对 tracing 程序在 `copy_creds()` 等 fork 内部函数看到未发布子任务的担忧：Changwoo 回复认为子任务在 `copy_process()` 发布前不可通过 pid 查找或 task 迭代器到达，调度 op 仅在 `sched_fork()` 重置 `p->scx` 后可见，所有调度字段此时都是父任务副本，故保留现状；Tejun 尚未就此再回。
- **Andrea Righi（sched_ext 维护者）**：对 v5 的 patch 1（`scx_bpf_sched_id`/`scx_task_sched_id`）、patch 3（sched_id selftest）、patch 4（`p->scx.bpf_priv`）、patch 5（`scx_qmap`）给 `Reviewed-by`；此前 v3 整系列 R-b 的 32 位 u64 撕裂与 `bpf_rcu_read_lock()` 意见已在 v4 通过「仅 64 位提供 kfunc」「单次 load under RCU」等收敛。
- **Sashiko（AI review，非维护者）**：v4 阶段提出 selftest 构建顺序（`util.o` 应在 libbpf 安装头文件后再 build）与 32 位等意见；v5 cover 说明已采纳构建顺序修正与「无 kfunc 内核 skip task_bpf_priv」。
- 无 NAK；未决焦点：① Tejun 对 v5 的最终 Ack（尤其 `scx_prog_is_init_task()` 的 struct_ops member offset 方案与对 tracing/fork 问题的坚持）；② patches 2/6/7 未列 Andrea `Reviewed-by`，是否还需 review；③ 32 位内核上 `bpf_priv` 缺 kfunc 的用户态兼容（selftest skip 策略）已被接受但未在其它 BPF 调度器侧验证。

## 合入评估

*likelihood=high*。v1→v5 五轮迭代后设计已稳定：所有权/生命周期（`ops.init_task()` 后至 `ops.exit_task()` 前，离开时内核清零）、锁规则（与 `scx_bpf_cpuperf_set()` 一致的 op 锁/pi_lock 模式）、64 位限制与无锁读者打 tag 均清晰；Tejun v4 指出的三个可操作问题在 v5 全部落地，Andrea 对关键 patches 1/3/4/5 给 `Reviewed-by`，系列有 `scx_qmap` 示例、三个新 selftest 与既有 scx_lavd 数据。剩余是 Tejun 对 v5 的复核和 patches 2/6/7 的次要 review。*blocking_issues*：① 等待 Tejun Heo 对 v5 的 Ack/进一步意见（含 fork 内部 tracing 问题是否接受「copy_process 发布前不可达」的解释）；② patches 2/6/7 尚无明确 Reviewed-by；③ fork 内部 tracing 的边界仍由作者论证，未见维护者明示接受。*next_action*：Tejun 复核 v5；若无新意见，系列可进 `sched_ext/for-next`，并由 Andrea 的 R-b 支持 patches 1/3/4/5 收取。

## 效果评估

承 <a class="article-ref" href="/lkm/2026/12/01/sched-20261201-010-sched-ext-add-p-scx-bpf-data-for-o-1-task-context-lookup.html">sched-20261201-010</a>，作者给出基准（2-socket AMD EPYC 9R45，192 CPUs，SMT off，7.4-rc6 + 本系列；对比 scx 侧 `changwoo/taskc-caching` 分支有无）：sysbench OLTP 对 MariaDB、固定请求率为饱和吞吐 60% 时，`bpf_stats` 显示 `ops.select_cpu()` 每次调用便宜 12%、`ops.running()` 便宜 18%；scx_lavd 的 BPF 程序使用总 CPU 时间少 11%。其它 workload（MariaDB 80% 与每 CPU 一闭环连接、memcached under memtier、schbench、stress-ng futex/fork/exec、rt-app）均未变差。v5 cover 原样重复上述数据，未新增 benchmark；v5 的改动是正确性与 selftest 健壮性（staging 精确识别、runner 调度类、waitpid、构建顺序），无性能影响数据。`scx_qmap` 侧仅作为示例说明用例，未给单独数字。

## 我可以参与的点

- **testing**：在 QEMU/virtme-ng 上跑 `sched_id`、`task_bpf_priv`、`sub_handoff` 三个 selftest（含无 `scx_bpf_task_set_priv()` 旧内核的 skip 路径），并在 `ops.init_task()` 人为睡眠/被抢占（如加 `bpf_loop`/cond_resched）压力测试 `scx_prog_is_init_task()` 的 staging 隔离是否真的阻止其它 op 错 stage。
- **testing**：在 32 位内核或 `!CONFIG_64BIT` 配置编译、加载 `task_bpf_priv`，确认 kfunc 不存在时兼容 wrapper 与 selftest skip 正常，并检查 `scx_qmap` 读取 `scx_bpf_task_priv()` 返回 0 时的回退。
- **review**：审 patch 4 的 `scx_bpf_task_set_priv()` 锁获取路径（无锁调用者取 pi_lock 与调用点已持锁的死锁风险）、`scx_sub_init_cancel_task()` 清 `bpf_priv_oob` 与并发切调度器的交错，以及 `p->scx.sched` 在无 `CONFIG_EXT_SUB_SCHED` 时的 `rcu_assign_pointer` 读路径。
- **discussion**：在列表补充「fork 内部 tracing 程序（copy_creds 等）看到未发布子任务」的可达性论证与实测（用 fentry/kprobe 检查 `p->scx` 字段值），帮助 Tejun 判断是否接受现状或需额外守卫。

## 参考链接

- v5 cover（今天）: https://lore.kernel.org/all/20261212014406.2730744-1-changwoo@igalia.com/
- v5 patch 1/7（sched_id/helper）: https://lore.kernel.org/all/20261212014406.2730744-2-changwoo@igalia.com/
- v5 patch 3/7（sched_id selftest）: https://lore.kernel.org/all/20261212014406.2730744-4-changwoo@igalia.com/
- v5 patch 4/7（bpf_priv）: https://lore.kernel.org/all/20261212014406.2730744-5-changwoo@igalia.com/
- v5 patch 5/7（scx_qmap）: https://lore.kernel.org/all/20261212014406.2730744-6-changwoo@igalia.com/
- v5 patch 6/7（class changes selftest）: https://lore.kernel.org/all/20261212014406.2730744-7-changwoo@igalia.com/
- v5 patch 7/7（sub_handoff selftest）: https://lore.kernel.org/all/20261212014406.2730744-8-changwoo@igalia.com/
- Changwoo 回复 Tejun 逐条说明 v5 修复（今天）: https://lore.kernel.org/all/0dfeb730-4c9a-4bda-89ee-449e9ee597a9@igalia.com/
- v4 cover: https://lore.kernel.org/all/20261209154450.1281432-1-changwoo@igalia.com/
- v3 cover: https://lore.kernel.org/all/20261206053728.2026272-1-changwoo@igalia.com/
- v2 cover: https://lore.kernel.org/all/20261203045618.982539-1-changwoo@igalia.com/
- v1 cover: https://lore.kernel.org/all/20261201054850.780664-1-changwoo@igalia.com/
- tip-bot commit / stable backport: 未获取到
