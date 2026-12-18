---
id: sched-20261216-010
date: '2026-12-16'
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
- Tejun Heo
- Andrea Righi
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
  review_outcome: 12-16 Tejun Heo 否定当前 kfunc staging 方案，认为任务未切到新 scheduler 时 exit_task
    会取到错误值并可能释放错误指针；提出 ops.init_task()/ops.exit_task() args 新字段方案；Andrea Righi 此前
    R-b 保留
upstream_commit: null
fixes_commit: null
merged_branch: null
merge_assessment:
  likelihood: medium
  blocking_issues:
  - Tejun Heo 否决当前 kfunc staging 方案，需按 init_task/exit_task args 新字段重构
  - bpf_scx_btf_struct_access_common 放开 args 字段写权限的 BPF 影响待确认
  - scx_bpf_task_set_priv() 是否保留未定
  - patches 2/6/7 仍缺明确 Reviewed-by
  next_action: 作者评估 Tejun 的 init_task/exit_task args 方案或提出更好设计，准备 v6 并重跑 selftests
contribution_opportunities:
- kind: review
  description: 审 init_task/exit_task args 传值在 sub-sched handoff/fork tracing/未 switch
    即 exit 场景的正确性
- kind: testing
  description: 在 init_task 睡眠/抢占、未 switch 到新 scheduler、sub_handoff selftest 下验证不误释放
- kind: discussion
  description: 分析 scx_bpf_task_set_priv 去留与 args 字段语义取舍
generated_at: '2026-12-16T23:59:00+08:00'
source_email_count: 1
related_articles:
- sched-20261201-010
- sched-20261203-004
- sched-20261205-004
- sched-20261206-002
- sched-20261212-006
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
- <a class="article-ref" href="/lkm/2026/12/16/sched-20261216-010-sched-ext-add-p-scx-bpf-priv-for-o-1-task-context-lookup.html">sched-20261216-010</a>（今天）：Tejun Heo 明确否定 v5 当前通过 kfunc staging 值的实现（并承认这原是他的建议）：若任务为新 scheduler 初始化但从未切过去，新 scheduler 在 `ops.exit_task()` 拿不到它 staged 的值，而 `p->scx.bpf_priv` 中仍是旧 scheduler 的值，可能释放错误指针。根因是 sub-sched 切换期间任务同时关联两个 scheduler 但只有一份值。Tejun 提出改为：`ops.init_task()` 把值写入 `struct scx_init_task_args` 新字段（需允许 BPF 写该字段，类似 `p->scx.disallow`）、内核保存并在任务真正切到该 scheduler 时安装、`ops.exit_task()` 通过 `struct scx_exit_task_args` 新字段收到本 scheduler 自己的值（无论任务是否切过去）；他不确定 `scx_bpf_task_set_priv()` 是否还需要，征求作者意见。

## 背景与问题
（承接 <a class="article-ref" href="/lkm/2026/12/01/sched-20261201-010-sched-ext-add-p-scx-bpf-data-for-o-1-task-context-lookup.html">sched-20261201-010</a> 至 <a class="article-ref" href="/lkm/2026/12/06/sched-20261206-002-sched-ext-add-p-scx-bpf-priv-for-o-1-task-context-lookup.html">sched-20261206-002</a>）BPF 调度器把每任务上下文放在 task local storage，或放在通过它可达的 arena 分配中，并在几乎每个回调里查找；每次查找都是一次 `bpf_task_storage_get()` 调用，成为高频回调开销。任意 BPF 程序（含 tracing）若想读取当前任务的调度器私有上下文也需先查询 task storage。在 sub-scheduler（层级调度）场景下，一个调度器经 waker、tracing 程序或迭代触及的任务可能属于另一个调度器，某调度器存进任务的值对其它调度器没有意义，需要区分「谁的」值。v1 还存在生命周期与所有权语义不清的问题（`ops.exit_task()` 可重填、并发写可跨 scheduler 泄漏），v2/v3 因此把所有权定义为「从 `ops.init_task()` 之后到 `ops.exit_task()` 之前属于任务所属调度器」并在任务锁下做所有权检查。v4 进一步按 Tejun 意见让 `ops.init_task()` 就能设置值（staged 于 `bpf_priv_oob`，随 `p->scx.sched` 切换安装/清除），并在无 `CONFIG_EXT_SUB_SCHED` 时也维护 `p->scx.sched`。v5 的问题来自 v4 的 review：ops.init_task() 可能睡眠或被抢占，期间运行的同一 current 上的其它 op 会看到 `kf_init_task == p` 并把值错误地 stage 给新调度器；因此 v5 用 struct_ops member offset 精确识别「调用程序是否就是 ops.init_task()」。另外 selftest 在 PID namespace、runner 调度类、头文件构建顺序等方面仍有 Tejun/Sashiko 指出的健壮性问题。

### 2026-12-16 更新
v5 的核心争议在 sub-sched 切换期间一个任务同时处于新旧 scheduler 而只有一份 bpf_priv：Tejun 认为 staging 方案无法保证 exit_task 看到正确值，存在释放错误指针风险，要求重新设计值的传递与生命周期。

## 技术方案
v5 为 7 补丁（`include/linux/sched/ext.h`、`kernel/sched/ext/{ext,idle,internal,sub}.[ch]`、`kernel/sched/sched.h`、`tools/sched_ext/...`、`tools/testing/selftests/sched_ext/...`，共 20 文件 +1425/−128）：

1. **`sched_ext: Add scx_bpf_sched_id() and scx_task_sched_id()`**：`scx_bpf_sched_id()` 为 kfunc（`KF_IMPLICIT_ARGS`，返回调用调度器 id，0 表示无）；`compat.bpf.h` 的 CO-RE helper `scx_task_sched_id(p)` 读 `p->scx.sched` 返回拥有者 id（0 表示无），用 `bpf_rcu_read_lock()` 兼容 sleepable 程序；`p->scx.sched` 不再受 `CONFIG_CGROUPS`/`CONFIG_EXT_SUB_SCHED` 保护而始终维护，`scx_set_task_sched()` 移为 `sub.h` 内联 `rcu_assign_pointer()`。含 Andrea 的 `Reviewed-by`。
2. **`selftests/sched_ext: Share common test helpers in util.c`**：把通用 test helper 抽到 `util.c`/`util.h`。
3. **`selftests/sched_ext: Test scx_bpf_sched_id() and scx_task_sched_id()`**：partial-switch 调度器；probe() 与 struct_ops 关联，测试任务在切 SCHED_EXT 前后都报告该调度器 id，卸载后两者读 0，第二个实例 id 更大。含 Andrea `Reviewed-by`。
4. **`sched_ext: Add p->scx.bpf_priv for O(1) task context lookup`**：`struct sched_ext_entity` 增 `u64 bpf_priv`、`u64 bpf_priv_oob` 与 `struct task_struct *kf_init_task`；`scx_reset_task_fields()` 之后/切离调度器时按所有权清除；`__scx_init_task()` 在调用 `ops.init_task()` 前后设置/清除 `current->scx.kf_init_task`，失败或 `scx_sub_init_cancel_task()` 时清 `bpf_priv_oob`；`scx_bpf_task_set_priv()`（仅 `CONFIG_64BIT` 提供，`KF_IMPLICIT_ARGS`）在持任务 rq lock/pi_lock 下检查 `p->scx.sched` 所有权，`smp_store_release()` 发布值，从 `ops.init_task()` 自身调用则 staged 到 `bpf_priv_oob`，安装 `bpf_priv` 时切换 `p->scx.sched` 并清旧调度器值；拒绝 tracing 程序与 `ops.sub_caps_updated()` 调用；`select_cpu_from_kfunc()` 共享同一 helper，`ops.enqueue()` 不能再为其它任务选 CPU；`compat.bpf.h` 提供 `scx_bpf_task_set_priv___new` 与 `scx_bpf_task_priv()`。**v5 新增的关键点**：`scx_prog_is_init_task(aux)` 只对 `aux->st_ops && aux->attach_st_ops_member_off == offsetof(struct sched_ext_ops, init_task)` 的调用程序允许 stage（`static_assert` 确认 cid 形式共享偏移），回应 Tejun/Sashiko。含 Andrea `Reviewed-by`。
5. **`sched_ext: scx_qmap: Cache task_ctx in p->scx.bpf_priv`**：`qmap_init_task()` 把 task_ctx arena 指针以 `scx_bpf_sched_id()` 打 tag 后存入字段（高 32 位带 bit 31 置位的 id、低 32 位指针低位；id 永不复用、指针高 32 位由 arena 共享），`lookup_task_ctx()` 一次 load + tag 比较命中直接重建指针否则回退 task storage，`qmap_exit_task()` 释放前清值；`qmap_dump_task()` 也使用 `lookup_task_ctx()`。含 Andrea `Reviewed-by`。
6. **`selftests/sched_ext: Test p->scx.bpf_priv across class changes`**：验证 `ops.enable/disable/exit_task` 存取、fork 不继承、SCHED_OTHER 下值保留、卸载后内核清零且写入失败等；v5 增加「先把 runner 切离 `SCHED_EXT` 再加载调度器」、在不支持 kfunc 的内核上 skip。
7. **`selftests/sched_ext: Test task field reset across sub-scheduler handoffs`**：root/sub-scheduler 双向 handoff 测试 staging、`scx_task_sched_id()` 在接收者 `ops.init_task()` 中报告旧 id、`ops.exit_task()` 写入后在接收者 `ops.enable()` 清零等；v5 改用 `waitpid(WUNTRACED)` 等待 sub_handoff 目标，不再读 `/proc`，并构建 `util.o` 于 libbpf 头文件安装之后。

### 2026-12-16 更新
Tejun Heo 提出的替代设计：
- `ops.init_task()` 将值写入 `struct scx_init_task_args` 的新字段；为此 `bpf_scx_btf_struct_access_common()` 需像允许 `p->scx.disallow` 一样允许 BPF 写该字段；
- 内核保存该值，并在任务切换到该 scheduler 时安装；
- `ops.exit_task()` 在 `struct scx_exit_task_args` 新字段收到该 scheduler 自己的值，无论任务是否真正运行在该 scheduler 上；
- 不再需要明确 `scx_bpf_task_set_priv()` 的定位（Tejun 表示不确定它还有没有位置）。
作者被问 "What do you think?"，尚未回复。

## 版本演进与当前进展
*current_version: v5（2026-12-12，<20261212014406.2730744-1-changwoo@igalia.com>）*。

- v1→v5 演进见前文；v5 为 7 补丁，含 `scx_prog_is_init_task` 精确识别 init_task 程序并 stage 等改动。
- 2026-12-16（今天）：Tejun Heo 在 patch v5 4/7 上回复，明确当前 staging 方案不成立并给出 init_task/exit_task args 的新设计方向；尚未形成 v6。

## Maintainer 意见与讨论焦点
- **Tejun Heo（sched_ext 维护者）**：为之前的 runaround 致歉，表示 "now that it's implemented, I don't think it works"；指出任务初始化给新 scheduler 但未切过去时，旧 scheduler 会在 exit_task 看到不属于自己的值并可能 free 错指针；认为一份值不够、两副本方案过于复杂，提出 init_task/exit_task args 传值方案并询问作者意见。
- **Andrea Righi**：此前对系列给过 Reviewed-by，本日未直接回应 Tejun 的新设计。
- 无 NAK 式否定，但维护者明确否决当前实现路径，需要重构。

## 合入评估
*likelihood=medium*（较此前 high 下调）。维护者认为当前 staging 方案存在错误释放风险，必须换成新生命周期设计，合入路径被重置为设计讨论。*blocking_issues*：① Tejun 否决当前 kfunc staging 方案，需按 `ops.init_task()`/`ops.exit_task()` args 新字段重构；② `bpf_scx_btf_struct_access_common()` 放开 args 字段写权限的 BPF 安全影响待确认；③ `scx_bpf_task_set_priv()` 是否保留未定；④ patches 2/6/7 仍缺明确 R-b。*next_action*：作者评估 Tejun 方案（或提出更好方案）并准备 v6，重跑 selftests。

## 效果评估
本日无新性能数据；v1–v5 的 benchmark（192-CPU AMD EPYC 上 ops.select_cpu/running 开销、scx_lavd 总 CPU 时间等）仍为历史数据，未因本轮设计讨论改变；当前问题是生命周期正确性而非性能。

## 我可以参与的点
- **review**：审 `ops.init_task()`/`ops.exit_task()` args 传值方案在 sub-sched handoff、fork 内部 tracing、未 switch 即 exit 场景下的正确性，以及允许 BPF 写 args 字段的安全边界。
- **testing**：在 ops.init_task 人为睡眠/抢占、任务始终未 switch 到新 scheduler、sub_handoff selftest 等场景验证不会释放错误指针。
- **discussion**：就 scx_bpf_task_set_priv() 是否还需要、p->scx 字段与 args 字段的语义取舍提供分析。

## 参考链接
- 系列 v5: https://lore.kernel.org/all/20261212014406.2730744-1-changwoo@igalia.com/
- patch v5 4/7: https://lore.kernel.org/all/20261212014406.2730744-5-changwoo@igalia.com/
- Tejun Heo 今日回复: https://lore.kernel.org/all/69558be1a148aa3c82bea8bd25fa3dc3@kernel.org/
