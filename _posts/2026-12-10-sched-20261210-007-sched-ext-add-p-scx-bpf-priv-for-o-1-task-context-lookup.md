---
id: sched-20261210-007
date: '2026-12-10'
subject: 'sched_ext: Add p->scx.bpf_priv for O(1) task context lookup'
subsystem: sched
type: feature
status: under_review
severity: none
thread_root_msgid: <20261201054850.780664-1-changwoo@igalia.com>
lore_url: https://lore.kernel.org/all/5e97c1884d63d5a7336cb1c2c3ef4a46@kernel.org/
authors:
- Changwoo Min
maintainers_involved:
- Tejun Heo
- Andrea Righi
current_version: v4
patch_series:
- version: v1
  msgid: <20261201054850.780664-1-changwoo@igalia.com>
  date: '2026-12-01'
  summary: 5 补丁：新增 scx_bpf_sched_id()/task_sched_id() 与 p->scx.bpf_data/scx_bpf_task_set_data()，转换
    scx_qmap 并加两个 selftest
  review_outcome: Andrea 提出改名 bpf_priv、ops.exit_task() 重填泄漏、ENABLED 转移移入 __scx_enable_task()；作者全部接受
- version: v2
  msgid: <20261203045618.982539-1-changwoo@igalia.com>
  date: '2026-12-03'
  summary: 8 补丁：改名 bpf_priv/set_priv/priv，重置 task fields 移到 ops.exit_task() 后，增加 enabled
    状态补丁与 sub-scheduler handoff selftest
  review_outcome: Tejun 指出 enabled 补丁冗余、并发写可泄漏、!CONFIG_EXT_SUB_SCHED root id 问题；Andrea
    建议 CO-RE helper；patch 1 后被收取合入
- version: v3
  msgid: <20261206053728.2026272-1-changwoo@igalia.com>
  date: '2026-12-06'
  summary: 6 补丁：值生命周期改为 init_task 后至 exit_task 前并内核清零；set_priv 锁下检查所有权/no_tracing；task_sched_id
    改 CO-RE helper；qmap 与 selftest 修正
  review_outcome: Andrea 给整系列 Reviewed-by（无 blocker），提 32 位限制与 rcu_read_lock 覆盖两条非阻塞意见；Tejun
    尚未对 v3 表态
- version: v4
  msgid: <20261209154450.1281432-1-changwoo@igalia.com>
  date: '2026-12-09'
  summary: 7 补丁：始终维护 p->scx.sched 使 task_sched_id 单次 load；ops.init_task() 可暂存设置 bpf_priv；set_priv
    锁/所有权/64 位限定；qmap 与 selftest 修正
  review_outcome: 作者逐点回复 v3 review；12-10 Tejun 转贴未核实的 AI review：4/7 staging/ownership
    竞态（已复现）、6/7 与 7/7 selftest 环境问题、1/7 dup_task_struct 可见性窗口
upstream_commit: null
fixes_commit: null
merged_branch: null
merge_assessment:
  likelihood: medium
  blocking_issues:
  - 4/7 scx_bpf_task_set_priv() staging 未区分所属 scheduler，root ops.stopping() 写入导致 sub-scheduler
    ops.enable() 读到 root 值（已复现）
  - 6/7 task_bpf_priv 在 runner 本身 SCHED_EXT 时失败；7/7 sub_handoff 在 PID namespace 失败
  - 1/7 dup_task_struct() 复制父 p->scx.sched/bpf_priv 到 init_scx_entity() 的可见性窗口
  - Andrea 的 32 位 bpf_priv 撕裂与 scx_task_sched_id rcu 覆盖意见是否已在 v4 处理未获取到
  - Tejun 未对 v4 给出明确 Ack
  next_action: Changwoo 逐条回应 Tejun 转贴 review，修 staging 竞态与 selftest 环境问题并说明 32 位处理；Tejun
    复核后进入 sched_ext/for-next
contribution_opportunities:
- kind: testing
  description: 构建 Tejun 描述的 ops.stopping/ops.init_task 300ms 竞态复现器，并在 runner 为 SCHED_EXT、PID
    namespace 下跑 task_bpf_priv/sub_handoff
- kind: review
  description: 审阅 staging/ownership 修法与锁序，核对 dup_task_struct 到 init_scx_entity 之间清零/隔离
    scx.sched 与 bpf_priv 的必要性
- kind: discussion
  description: 协助收口 Andrea 32 位意见与 Tejun v4 意见，明确 selftest 特殊环境预期
generated_at: '2026-12-10T23:59:00+08:00'
source_email_count: 1
related_articles:
- sched-20261201-010
- sched-20261203-004
- sched-20261204-015
- sched-20261205-004
- sched-20261206-002
- sched-20261208-008
- sched-20261209-012
tags:
- sched_ext
- perf
title: 'sched_ext: Add p->scx.bpf_priv for O(1) task context lookup'
layout: article
---

## TL;DR

本文为增量更新，完整脉络见下。

- <a class="article-ref" href="/lkm/2026/12/01/sched-20261201-010-sched-ext-add-p-scx-bpf-data-for-o-1-task-context-lookup.html">sched-20261201-010</a>：Changwoo Min 的 5 补丁系列为 sched_ext 增加 `p->scx.bpf_data`（opaque u64，由任务所属调度器通过 `scx_bpf_task_set_data()` 设置，通常是 task context 的 arena 指针），任意 BPF 程序（含 tracing）可用一次普通 load 读取，替代每次回调中的 `bpf_task_storage_get()`；配合 `scx_bpf_sched_id()` / `scx_bpf_task_sched_id()` 在 sub-scheduler 场景识别自己的值。带 `scx_qmap` 示例、2 个 selftest 与 scx_lavd/共享库侧实现；作者给出 192-CPU AMD EPYC 上 sysbench/MariaDB 的 `bpf_stats` 改善数据（`ops.select_cpu()` 每次调用便宜 9%、`ops.running()` 便宜 12%，scx_lavd BPF 程序占用总 CPU 时间少 6%）。Andrea Righi 当日评审肯定方向并提出 3 点修改（改名 bpf_priv、`ops.exit_task()` 可重新写入导致泄漏、把 ENABLED 状态转移移到 `__scx_enable_task()`），作者全部接受。
- <a class="article-ref" href="/lkm/2026/12/03/sched-20261203-004-sched-ext-add-p-scx-bpf-priv-for-o-1-task-context-lookup.html">sched-20261203-004</a>：v2（8 补丁，基于 `sched_ext/for-next 05fb9c3599fa`）落实 Andrea 意见：改名 `p->scx.bpf_priv`/`scx_bpf_task_set_priv()`/`scx_bpf_task_priv()`；新增 patch 1 把任务字段重置移到 `ops.exit_task()` 之后（修 handoff 时 `dsq_vtime` 等泄漏），新增 patch 2 在 `ops.enable()` 前标记 ENABLED 让 `set_priv()` 只接受 enabled 任务，新增 patch 8 `sub_handoff` selftest；性能数据沿用 v1；当日无新 review。
- <a class="article-ref" href="/lkm/2026/12/05/sched-20261205-004-sched-ext-add-p-scx-bpf-priv-for-o-1-task-context-lookup.html">sched-20261205-004</a>：Tejun Heo 逐补丁 review v2：**patch 1（重置移到 ops.exit_task 后）带 Andrea 的 Reviewed-by 合入 `sched_ext/for-7.4-fixes`**；质疑 patch 2 的 enabled 检查是否仍必要；指出 patch 3 在无 `CONFIG_EXT_SUB_SCHED` 时对 dead task 也返回 root id；指出 patch 5 的 sub-sched 并发写可跨 scheduler 泄漏并建议参考 `scx_bpf_cpuperf_set()` 加锁；另转贴一份 Claude 生成的 4/6/7/8 review（未核实，指出 selftest 多处缺陷，其中 7/8 失败已复现）。
- <a class="article-ref" href="/lkm/2026/12/06/sched-20261206-002-sched-ext-add-p-scx-bpf-priv-for-o-1-task-context-lookup.html">sched-20261206-002</a>：v3 发出（6 补丁，基于 `sched_ext/for-next 31f4eeaf9b7b`）落实 v2 意见：`Reset task fields after ops.exit_task()` 已合入为 `82cd5232be43` 并从系列移除；`Mark a task enabled before ops.enable()` 按 Tejun 意见删除；值生命周期改为 `ops.init_task()` 之后到 `ops.exit_task()` 之前，`ops.exit_task()` 后内核清零；`scx_bpf_task_set_priv()` 锁下检查所有权、no_tracing；`scx_task_sched_id()` 改 CO-RE helper；qmap 与 selftest 修正。**Andrea 给整系列 `Reviewed-by`（无 blocker）**，但提 32 位架构 u64 撕裂和 `scx_task_sched_id()` 的 rcu 覆盖两条非阻塞意见；Tejun 未对 v3 表态。
- <a class="article-ref" href="/lkm/2026/12/08/sched-20261208-008-sched-ext-add-p-scx-bpf-priv-for-o-1-task-context-lookup.html">sched-20261208-008</a>：**Tejun Heo 对 v3 的四封逐补丁回复（08:57–08:59）提出多处具体设计修订，作者尚未回复、尚无 v4**：① patch 1/6 质疑为何要测任务状态——sub-sched 下任务不在任何调度器时 `p->scx.sched` 本就为 NULL（例外是 `scx_fail_parent()` punt 的任务，此时子/父调度器都在消失、报告什么都无所谓），分开读状态与指针正是 Sashiko 指出的竞态来源；建议「maintaining `p->scx.sched` regardless of `CONFIG_EXT_SUB_SCHED`」以便永远是一次 load，并因此去掉 `scx_set_task_state()` 改动。② patch 3/6 要求 `ops.init_task()` 也能设置 `bpf_priv`（此时 `@p` 可能仍在另一调度器上，值需暂存到所有权切换时安装）；质疑所有权检查（「Maybe drop it?」）；建议与 `select_cpu_from_kfunc()` 共享 helper，规则定为「为 `@p` 调用的 op 所持锁覆盖 `@p`；无锁时取 `p->pi_lock`；其它上下文直接 `scx_error()`」；`scx_set_task_sched()` 总覆盖值故不需要状态检查；建议 `smp_store_release()` 或让特性依赖 `CONFIG_64BIT`；要求加入 `scx_kfunc_ids_no_sub_caps`。③ patch 5/6 指出 selftest 匹配 runner 所有子进程而 `ops.exit_task()` 对所有任务运行，`sh -c 'sleep 30 & exec ./runner -t task_bpf_priv'` 复现 `Expected skel->bss->nr_exit == 2 (3 == 2)` 失败。
- <a class="article-ref" href="/lkm/2026/12/09/sched-20261209-012-sched-ext-add-p-scx-bpf-priv-for-o-1-task-context-lookup.html">sched-20261209-012</a>：**v4 发出（7 补丁，`<20261209154450.1281432-1-changwoo@igalia.com>`）**，按 Tejun/Andrea/Sashiko 的 v3 review 重做：① 无 `CONFIG_EXT_SUB_SCHED` 时也始终维护 `p->scx.sched`，`scx_task_sched_id()` 成为 RCU 下单次 load，删掉 task state 检查与 `scx_set_task_state()` 改动；② 支持 `ops.init_task()` 设置值（暂存到 `p->scx.bpf_priv_oob`，在任务切换到该调度器时安装、离开时清除）；③ `scx_bpf_task_set_priv()` 只用 `p->scx.sched` 检查所有权并去掉 fast path，用调用 op 的锁或（无锁时）任务 `pi_lock` 固定任务，并复用与 `select_cpu_from_kfunc()` 共享的 helper 触发 `scx_error()`；用 `smp_store_release()` 发布；仅 `CONFIG_64BIT` 提供 kfunc；拒绝 `ops.sub_caps_updated()` 调用；`scx_bpf_task_priv()` 接受 const 指针；④ 删除 `rq->scx.in_select_cpu`；⑤ `scx_qmap` 从 `qmap_init_task()` 缓存、去掉 `qmap_enable()`；⑥ selftest 修正（不匹配 runner 所有子进程、不在 `ops.exit_task()` 解引用 `p->real_parent`、覆盖 `ops.init_task()` 暂存、新增共享 util.c helper 等）。作者给出新性能数据：双路 AMD EPYC 9R45（192 CPU，SMT off，7.4-rc6 + 本系列）上 sysbench OLTP/MariaDB 到饱和吞吐 60% 时 `ops.select_cpu()` 每次调用便宜 12%、`ops.running()` 便宜 18%，scx_lavd BPF 程序占总 CPU 时间少 11%。
- sched-20261210（今天）：**v4（7 补丁）进入 Tejun 的 review 回帖**。Tejun 转贴一份 Claude 生成的 review（明确声明「It's fully AI-generated and I haven't vetted the points」），列出 4 个问题：① patch 4/7 `scx_bpf_task_set_priv()` 的 staging 分支只判 `current->scx.kf_init_task == p && in_task()` 而未判调用者属于哪个 scheduler，`ops.init_task()` 可被抢占、root 的 `ops.stopping()` 在同一 task context 调用 `set_priv()`，值落到 `p->scx.bpf_priv_oob` 并返回 true 但不改 `bpf_priv`，导致 `scx_rehome_task()` 安装 root 的值而 sub-scheduler 的 `ops.enable()` 看到错误值（已用 root/子调度器 + 300ms 自旋 init_task 复现；加 `!scx_locked_rq()` 后不再触发）；② patch 6/7 `task_bpf_priv` 在 runner 本身为 SCHED_EXT 时 `ops.enable()` 提前替换 staged 值导致失败；③ patch 7/7 `sub_handoff` 在 PID namespace 下 `/proc/<pid>/stat` 比较失败；④ patch 1/7 `dup_task_struct()` 复制父任务 `p->scx.sched` 与 `bpf_priv` 到 `init_scx_entity()` 之前，tracing 程序在 `copy_creds()` 等窗口可读到父任务 id（读代码发现未复现）。本日缓存为 Tejun 发帖，尚无作者回复。

## 背景与问题

（承接 <a class="article-ref" href="/lkm/2026/12/01/sched-20261201-010-sched-ext-add-p-scx-bpf-data-for-o-1-task-context-lookup.html">sched-20261201-010</a> / <a class="article-ref" href="/lkm/2026/12/03/sched-20261203-004-sched-ext-add-p-scx-bpf-priv-for-o-1-task-context-lookup.html">sched-20261203-004</a> / <a class="article-ref" href="/lkm/2026/12/05/sched-20261205-004-sched-ext-add-p-scx-bpf-priv-for-o-1-task-context-lookup.html">sched-20261205-004</a> / <a class="article-ref" href="/lkm/2026/12/06/sched-20261206-002-sched-ext-add-p-scx-bpf-priv-for-o-1-task-context-lookup.html">sched-20261206-002</a>）BPF 调度器把每任务上下文放在 task local storage，或放在通过它可达的 arena 分配中，并在几乎每个回调里查找。每次查找都是一次 `bpf_task_storage_get()` 调用，成为高频回调的开销。与此同时：

- 任意 BPF 程序（包括 tracing 程序）若想读取当前任务的调度器私有上下文，也需要先查询 task storage。
- 在 sub-scheduler（层级调度）场景下，一个调度器经 waker、tracing 程序或迭代触及的任务可能属于另一个调度器；某调度器存进任务的值对其它调度器没有意义，需要区分「谁的」值。
- 现有的 `p->scx.dsq_vtime` 等字段被某些调度器当私有 hack 使用（Andrea 提到「Then I can finally remove the ugly p->scx.dsq_vtime hack」）。

v2/v3 继续处理生命周期与所有权语义：`ops.exit_task()` 可在内核清零后重新写入导致 sub-scheduler handoff 泄漏；并发写可与任务在调度器间迁移竞争，写落在清零之后把值留给新所有者。v3 因此把所有权定义为「从 `ops.init_task()` 之后到 `ops.exit_task()` 之前属于任务所属调度器」，并在任务锁下做所有权检查；同时文档化读者如何判断值是谁的：持任务锁时比较 `scx_task_sched_id()` 与 `scx_bpf_sched_id()`，无锁读者则用 `scx_bpf_sched_id()` 给值打 tag。

<a class="article-ref" href="/lkm/2026/12/08/sched-20261208-008-sched-ext-add-p-scx-bpf-priv-for-o-1-task-context-lookup.html">sched-20261208-008</a> 中 Tejun 给出统一设计方向后，v4 落实了无条件维护 `p->scx.sched`、`ops.init_task()` 暂存机制、锁/上下文规则、64 位依赖及 selftest 修正。今天 Tejun 对 v4 转贴一份未核实的 AI review，review focus 转到同步与测试边界：`ops.init_task()` 的 staging 语义与并发写入/所有权、`p->scx.bpf_priv_oob` 状态、selftest 在特殊环境（runner 本身 SCHED_EXT、PID namespace）下的健壮性，以及 `dup_task_struct()` 到 `init_scx_entity()` 之间的可见性窗口。

## 技术方案

（承接 <a class="article-ref" href="/lkm/2026/12/01/sched-20261201-010-sched-ext-add-p-scx-bpf-data-for-o-1-task-context-lookup.html">sched-20261201-010</a> / <a class="article-ref" href="/lkm/2026/12/03/sched-20261203-004-sched-ext-add-p-scx-bpf-priv-for-o-1-task-context-lookup.html">sched-20261203-004</a> / <a class="article-ref" href="/lkm/2026/12/05/sched-20261205-004-sched-ext-add-p-scx-bpf-priv-for-o-1-task-context-lookup.html">sched-20261205-004</a> / <a class="article-ref" href="/lkm/2026/12/06/sched-20261206-002-sched-ext-add-p-scx-bpf-priv-for-o-1-task-context-lookup.html">sched-20261206-002</a>）

v1 的 5 补丁：`scx_bpf_sched_id()/task_sched_id()` 与 selftest、`p->scx.bpf_data`/`scx_bpf_task_set_data()`、`scx_qmap` 缓存 task_ctx（用 sched id 打 tag 防跨调度器误匹配）、跨 class changes selftest。

v2（8 补丁）：落实 Andrea 三点——改名为 `bpf_priv`/`set_priv`/`priv`；`Reset task fields after ops.exit_task()`；`Mark a task enabled before ops.enable()`；并新增 `sub_handoff` selftest。patch 1（重置顺序）后被 Tejun 收取合入。

v3（6 补丁，基于 `sched_ext/for-next 31f4eeaf9b7b`，11 files +1276/-6）：移除已合入的 reset 补丁与按 Tejun 意见删除 enabled 补丁；`struct sched_ext_entity` 新增 `u64 bpf_priv`；内核在 `__scx_disable_and_exit_task()` 中 `scx_reset_task_fields()` 之后额外 `WRITE_ONCE(p->scx.bpf_priv, 0)`（不放在 `scx_reset_task_fields()`，因离开 ext class 时任务仍属该调度器）；`scx_bpf_task_set_priv(p, priv)` 标 `KF_IMPLICIT_ARGS | KF_RCU` 并加入 `scx_kfunc_ids_no_tracing`，无锁调用者由 kfunc 取 `@p` 的锁，其他 op 返回 false，tracing 程序不可调用；锁下重查所有者，写入用 `smp_wmb()` + `WRITE_ONCE()`；`scx_task_sched_id()` 改为 CO-RE helper（仅 INIT/READY/ENABLED 返回拥有者 id，无 `CONFIG_EXT_SUB_SCHED` 返回 root id）；`scx_qmap` 在 `qmap_exit_task()` 清值、`qmap_dump_task()` 复用 `lookup_task_ctx()`；selftest 修正（probe 关联 struct_ops、SCHED_OTHER 替代 SCHED_FIFO、skeleton 泄漏、`SCX_EQ()` 双重求值、依赖 op/写入检查、PID namespace、sub_handoff 通过接收者 `ops.init_task()` 验证旧 id）。

**v4（2026-12-09，7 补丁，20 文件 +1395/−127，base `sched_ext/for-next 31f4eeaf9b7b`）**：

1. `sched_ext: Add scx_bpf_sched_id() and scx_task_sched_id()`：`p->scx.sched` 去掉 `#ifdef CONFIG_CGROUPS` 始终维护（`scx_set_task_sched()` 变为 `sub.h` 中始终存在的 inline，rcu_assign_pointer），内核在 `ops.init_task()` 之后设置指针、任务离开调度器时清除；`scx_bpf_sched_id()` 保持 kfunc；`scx_task_sched_id(p)` 在 compat.bpf.h 中于 `bpf_rcu_read_lock()` 下单次 `READ_ONCE(p->scx.sched)` 读 id。
2. `selftests/sched_ext: Share common test helpers in util.c`（Sashiko 建议）。
3. `selftests/sched_ext: Test scx_bpf_sched_id() and scx_task_sched_id()`。
4. `sched_ext: Add p->scx.bpf_priv for O(1) task context lookup`：`struct sched_ext_entity` 增 `u64 bpf_priv` 与暂存字段 `bpf_priv_oob`；`scx_bpf_task_set_priv(p, priv)` 可从该任务的 `ops.init_task()` 调用（用 current 上的 marker + `in_task()` 识别），暂存值在 `scx_set_task_sched()` 切换所有者时安装、离开时清除；非 init 上下文所有权只由 `p->scx.sched` 判定，任务用调用 op 所持的锁固定，无锁时取 `pi_lock`，共用 `scx_kf_pin_task()` 并在违规时 `scx_error()`；写入用 `smp_store_release()`；kfunc 仅在 `CONFIG_64BIT` 构建/注册；拒绝 `ops.sub_caps_updated()` 调用；`scx_bpf_task_priv()` 接受 const 指针；`ops.enqueue()` 对 `select_cpu_from_kfunc()` 不能再为别的任务选 CPU，`rq->scx.in_select_cpu` 删除。
5. `sched_ext: scx_qmap: Cache task_ctx in p->scx.bpf_priv`：从 `qmap_init_task()` 缓存 arena 指针（不再用 `qmap_enable()`），覆盖 `SCX_OPS_SWITCH_PARTIAL` 下从未 enable 的任务；tag 注释如实说明防护边界。
6. `selftests/sched_ext: Test p->scx.bpf_priv across class changes`：只匹配 `ops.enable()` fork 出的子进程 tgid，不再读可能在 `ops.exit_task()` 时已释放的 `p->real_parent`；覆盖 `ops.init_task()` 暂存值在 scheduler load、fork、sub-scheduler handoff 时到达新所有者。
7. `selftests/sched_ext: Test task field reset across sub-scheduler handoffs`。

今天 Tejun 转贴的 AI review 指出的潜在修法方向：在 staging 分支加 `!scx_locked_rq()` 检查或记录/比较正在执行的 `ops.init_task()` 所属 scheduler；selftest 处理 runner 本身 SCHED_EXT、PID namespace、`/proc` mount 归属等；`dup_task_struct()` 在拷贝 `p->scx` 后更早清零/隔离 `scx.sched` 与 `bpf_priv` 或文档说明可见性窗口。

## 版本演进与当前进展

*current_version: v4（2026-12-09，`<20261209154450.1281432-1-changwoo@igalia.com>`，7 补丁）*。

- v1（2026-12-01，5 补丁）：首发 `p->scx.bpf_data` + kfunc + selftest；Andrea 提出三点修改。
- v2（2026-12-03，8 补丁）：改名 bpf_priv、新增 reset-after-exit_task 与 enabled-before-ops.enable、sub_handoff selftest；Tejun 逐补丁 review，patch 1 被合入 `sched_ext/for-7.4-fixes`。
- v3（2026-12-06，6 补丁）：生命周期与锁规则重做、CO-RE helper、qmap/selftest 修正；Andrea 给整系列 `Reviewed-by`（无 blocker）并提 32 位与 rcu 两条非阻塞意见；Tejun 未表态。
- 2026-12-08：Tejun 逐补丁回复 v3，要求无条件维护 `p->scx.sched`、支持 `ops.init_task()` 设置并暂存、统一锁/上下文规则与 `scx_error()`、`smp_store_release()`/`CONFIG_64BIT`、加入 `scx_kfunc_ids_no_sub_caps`、修正 selftest 子进程计数（<a class="article-ref" href="/lkm/2026/12/08/sched-20261208-008-sched-ext-add-p-scx-bpf-priv-for-o-1-task-context-lookup.html">sched-20261208-008</a>）。
- 2026-12-09：v4 发出（7 补丁），落实全部 v3 review 意见并给出新 benchmark 数据；作者逐点回复 Tejun/Andrea/Sashiko 并请 Andrea 复查重做后的 patch 1/4（<a class="article-ref" href="/lkm/2026/12/09/sched-20261209-012-sched-ext-add-p-scx-bpf-priv-for-o-1-task-context-lookup.html">sched-20261209-012</a>）。
- **2026-12-10（今天）**：Tejun Heo 回复 v4 cover 并转贴 AI 生成 review（未逐条核实，但 4/7 的竞态已复现），指出 4/7 staging/ownership 竞态、6/7 与 7/7 selftest 环境问题、1/7 `dup_task_struct()` 可见性窗口。作者尚未回复，无 v5。

## Maintainer 意见与讨论焦点

- **Tejun Heo（sched_ext 维护者）**：12-08 对 v3 提出六项修订（无条件维护 `p->scx.sched`、`ops.init_task()` 暂存、共享锁 helper 与 `scx_error()`、`smp_store_release()`/`CONFIG_64BIT`、no_sub_caps、selftest 计数），v4 已全部落实；今天回复 v4，明确说明所转 review「完全由 AI 生成，我还没核实过这些点」，但其中 4/7 的竞态已被复现（root scheduler 在 `ops.stopping()` 设值 + sub-scheduler `ops.init_task()` 自旋 300ms + 同 CPU 另一 SCHED_EXT 任务），并给出四种问题的细节：4/7 未区分 `ops.init_task()` 所属 scheduler（`current->scx.kf_init_task == p && in_task()` 不足，`!scx_locked_rq()` 可阻止复现）；6/7 `task_bpf_priv` 在 runner 本身 SCHED_EXT 时 `ops.enable()` 提前替换 staged 值；7/7 `sub_handoff` 在 PID namespace 与父 `/proc` 下 `scx_test_wait_pid_sleeping()` 失败；1/7 `dup_task_struct()` 复制父 `p->scx.sched` 与 `bpf_priv` 到 `sched_fork()` 的 `init_scx_entity()` 之间，tracing 可在 `copy_creds()` 等窗口读到父 id（未复现）。此前 v2 阶段 Tejun 已指出 patch 2/3/5 的 enabled、dead task root id、并发写泄漏问题，v3 已回应。
- **Andrea Righi（sched_ext 维护者）**：v1 提出三点修改；v3 给整系列 `Reviewed-by: Andrea Righi <arighi@nvidia.com>` 并明确「couple of comments, but none of them are blockers」，包括 32 位 `bpf_priv` 限制与 `bpf_rcu_read_lock()` 覆盖状态检查；v4 采用 Tejun 的 `CONFIG_64BIT` 方案后作者请其复查重做后的 patch 1/4 并保留其在已评审补丁上的 R-b。本日未见 Andrea 对 v4 review 的新回复。
- **Sashiko（自动 review bot）**：v3 报告 32 位撕裂与 `scx_task_sched_id()` 状态检查竞态；v4 review 中未单独出现其新报告（Tejun 转贴为 Claude review）。
- **Changwoo Min（作者）**：本日缓存未见对 v4 review 的回复；v3 阶段曾逐条回复 Tejun/Andrea 意见。
- 未决焦点：4/7 staging/ownership 竞态的正确修法（`!scx_locked_rq()` vs 记录 staging scheduler id vs 将 staging 状态与任务所属 scheduler 绑定）、6/7 与 7/7 selftest 环境适配、1/7 `dup_task_struct()` 可见性是否需修，以及此前 Andrea 的 32 位问题是否在 v4 中处理（v4 正文不在缓存，未获取到）。

## 合入评估

*likelihood=medium*。v3 已获 Andrea 整系列 Reviewed-by 且无明显阻塞，设计成熟、benchmark 有支撑；但 v4 仍处 review 阶段，Tejun 转贴（未核实）的 review 中至少一项（4/7 竞态）已被复现，且涉及 staging 语义与任务初始化可见性，需作者给出修法；v4 相对 v3 的具体改动也未在 20261210 缓存中获取到，无法确认是否已处理 Andrea 此前的 32 位意见。

*blocking_issues*：
- 4/7 `scx_bpf_task_set_priv()` 在 `ops.init_task()` 被抢占时无法区分 staging 所属 scheduler，root `ops.stopping()` 写入 `bpf_priv_oob` 并返回 true 却不改 `bpf_priv`，sub-scheduler `ops.enable()` 读到 root 值（已复现）；
- 6/7 `task_bpf_priv` 在 runner 为 SCHED_EXT 时失败；7/7 `sub_handoff` 在 PID namespace 下失败；
- 1/7 `dup_task_struct()` 复制父 `p->scx.sched`/`bpf_priv` 的可见性窗口（未复现但需处理或记录）；
- v4 已按 Tejun 要求以 `CONFIG_64BIT` 限定 kfunc、无条件维护 `p->scx.sched`；今天 new review 指出 staging 竞态与 selftest 环境问题，Andrea 重做 patch 1/4 的 R-b 尚有询问待确认；
- Tejun 尚未对 v4 给出明确 Ack。

*next_action*：Changwoo 逐条回应 Tejun 转贴的 review 并修 staging 竞态与测试问题（v5 或追加补丁），同时说明 32 位问题的处理；Tejun 复核后即可进入 sched_ext/for-next。

## 效果评估

承 <a class="article-ref" href="/lkm/2026/12/01/sched-20261201-010-sched-ext-add-p-scx-bpf-data-for-o-1-task-context-lookup.html">sched-20261201-010</a>，作者给出基准（2-socket AMD EPYC 9R45，192 CPUs，SMT off，7.4-rc4 + 本系列；对比 scx 侧分支有无）：

- sysbench OLTP 对 MariaDB、固定请求率为饱和吞吐的 60%：`bpf_stats` 显示 `ops.select_cpu()` 每次调用便宜 9%、`ops.running()` 便宜 12%；scx_lavd 的 BPF 程序占用总 CPU 时间少 6%。
- 其它 workload：MariaDB（固定 80%、每 CPU 一个闭环连接）、memcached under memtier、schbench、stress-ng futex/fork/exec、kernel builds、rt-app 均未变差；stress-ng futex 吞吐改善 10%、memtier p99 延迟改善 12%。

v3/v4 cover 未给新 benchmark。今天 Tejun 转贴的 review 给出的是可复现的失败日志（非性能）：patch 6/7 runner 为 SCHED_EXT 时 `Expected skel->bss->probe_priv == INIT_MAGIC (6664667330766546848 == 6664511711216474647)` 失败；patch 7/7 `unshare -p -f ... runner -t sub_handoff` 报 `ERR: sub_handoff.c:262 Target didn't go to sleep`；patch 4/7 竞态在 root `ops.stopping()` 设置值、sub-scheduler `ops.init_task()` 自旋 300ms 场景下复现，加 `!scx_locked_rq()` 后不再触发。

## 我可以参与的点

- **testing**：按 Tejun 描述的复现场景（root scheduler 在 `ops.stopping()` 调用 `scx_bpf_task_set_priv()`、sub-scheduler 的 `ops.init_task()` 自旋 300ms、同 CPU 另一 SCHED_EXT 任务）构建并运行复现器，验证作者修复后的 `bpf_priv`/`bpf_priv_oob` 归属；并在 `runner` 自身为 SCHED_EXT、PID namespace（`unshare -p -f`）与不同 `/proc` mount 下跑 `task_bpf_priv`/`sub_handoff`。
- **review**：审阅 4/7 staging/ownership 修法（`!scx_locked_rq()` vs 记录 staging 所属 scheduler/将 `bpf_priv_oob` 与任务 scheduler 绑定）的正确性与锁序；核对 1/7 `dup_task_struct()` 到 `init_scx_entity()` 之间是否应清零 `scx.sched`/`bpf_priv` 或 forbidding tracing reader，以及是否影响 `copy_creds()` 等 tracepoint。
- **discussion**：在列表上帮助梳理 v4/v5 对 Andrea 32 位意见与 Tejun v4 意见的收口，确认 selftest 对特殊运行环境的预期行为；在 32 位 QEMU 上验证 `upper_32_bits()` 限制。

## 参考链接

- Tejun Heo 今天回复 v4（含 AI review）: https://lore.kernel.org/all/5e97c1884d63d5a7336cb1c2c3ef4a46@kernel.org/
- v4 cover: https://lore.kernel.org/all/20261209154450.1281432-1-changwoo@igalia.com/
- v4 patch 4/7（p->scx.bpf_priv）: https://lore.kernel.org/all/20261209154450.1281432-5-changwoo@igalia.com/
- 作者回复 Tejun（ops.init_task 暂存/安装/清除）: https://lore.kernel.org/all/03df7a4f-b2ad-47e9-b5a5-1a4ed50900eb@igalia.com/
- 作者回复 Tejun（p->scx.sched/RCU 单次 load）: https://lore.kernel.org/all/2135ad0b-959d-487f-a72f-0abcd29cab75@igalia.com/
- 作者回复（CONFIG_64BIT 限定）: https://lore.kernel.org/all/bd8bced0-c90b-4cff-94e4-8f369e4d3a3a@igalia.com/
- v3 cover（历史）: https://lore.kernel.org/all/20261206053728.2026272-1-changwoo@igalia.com/
- v3 评审 Andrea 整系列 Reviewed-by: https://lore.kernel.org/all/axU_jN4f4Ob8NVOt@gpd4/
- v3 评审 Andrea patch 3/6（32 位问题）: https://lore.kernel.org/all/axUZhLr1U3X_tB5H@gpd4/
- v3 评审 Andrea patch 1/6: https://lore.kernel.org/all/axU-yNX826E2RNzX@gpd4/
- v2 cover（历史）: https://lore.kernel.org/r/20261203045618.982539-1-changwoo@igalia.com
- v1 cover（历史）: https://lore.kernel.org/r/20261201054850.780664-1-changwoo@igalia.com
- Tejun Heo v2 评审 patch 5/8（并发写）: https://lore.kernel.org/all/03643694988c245d0cf8da3f7ee61680@kernel.org/
- tip-bot commit: 未获取到
- stable backport: 未获取到
