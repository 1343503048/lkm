---
id: sched-20261208-008
date: '2026-12-08'
subject: 'sched_ext: Add p->scx.bpf_priv for O(1) task context lookup'
subsystem: sched
type: feature
status: under_review
severity: none
thread_root_msgid: <20261206053728.2026272-1-changwoo@igalia.com>
lore_url: https://lore.kernel.org/all/20261206053728.2026272-1-changwoo@igalia.com/
authors:
- Changwoo Min
maintainers_involved:
- Andrea Righi
- Tejun Heo
current_version: v3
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
  review_outcome: Tejun 质疑 enabled 补丁必要性、指出写竞争可泄漏给新调度器、!CONFIG_EXT_SUB_SCHED 返回 root
    id 问题；Andrea 建议 task_sched_id 改 CO-RE helper；Sashiko 报 32 位撕裂等
- version: v3
  msgid: <20261206053728.2026272-1-changwoo@igalia.com>
  date: '2026-12-06'
  summary: 6 补丁：值生命周期改为 init_task 后至 exit_task 前并内核清零；set_priv 锁下检查所有权/no_tracing；task_sched_id
    改 CO-RE helper；qmap 与 selftest 修正；数据未变
  review_outcome: Andrea 给整系列 Reviewed-by（无 blocker）；12-08 Tejun 要求无条件维护 p->scx.sched、支持
    ops.init_task() 暂存、共享锁 helper 与 scx_error、CONFIG_64BIT/store_release、加入 no_sub_caps、修正
    selftest 计数；无 v4
upstream_commit: null
fixes_commit: null
merged_branch: null
merge_assessment:
  likelihood: high
  blocking_issues:
  - Tejun 要求无条件维护 p->scx.sched 以单次 load 并去掉 scx_set_task_state() 改动
  - Tejun 要求 ops.init_task() 可设置 bpf_priv（暂存并在 scx_set_task_sched() 安装），并统一锁/上下文检查与
    scx_error() 规则
  - 32 位 u64 撕裂需用 smp_store_release() 或依赖 CONFIG_64BIT 处理；kfunc 需加入 scx_kfunc_ids_no_sub_caps
  - task_bpf_priv selftest 在 runner 有其它存活子进程时误判（3 != 2）需修正
  next_action: 作者按 Tejun 四封意见修订并发 v4；Tejun/Andrea 复核后进入 sched_ext/for-next
contribution_opportunities:
- kind: testing
  description: 在 32 位/QEMU 验证 bpf_priv 最终方案，运行 sched_id/task_bpf_priv/sub_handoff
    selftest 并复测 runner 子进程计数场景
- kind: testing
  description: 验证 ops.init_task() 暂存与 scx_set_task_sched() 安装/清旧值在 sub-scheduler handoff
    的时序
- kind: review
  description: 审 p->scx.sched 无条件维护对 CONFIG_EXT_SUB_SCHED=n 与 punt 任务的影响、共享锁 helper
    三分类规则与 no_sub_caps
- kind: discussion
  description: 回应 ops.init_task() 暂存语义与 CONFIG_64BIT 依赖取舍，协助形成 v4
generated_at: '2026-12-08T23:59:00+08:00'
source_email_count: 4
related_articles:
- sched-20261201-010
- sched-20261203-004
- sched-20261204-015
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

- <a class="article-ref" href="/lkm/2026/12/01/sched-20261201-010-sched-ext-add-p-scx-bpf-data-for-o-1-task-context-lookup.html">sched-20261201-010</a>：Changwoo Min 的 5 补丁系列为 sched_ext 增加 `p->scx.bpf_data`（opaque u64，由任务所属调度器通过 `scx_bpf_task_set_data()` 设置，通常是 task context 的 arena 指针），任意 BPF 程序（含 tracing）可用一次普通 load 读取，替代每次回调中的 `bpf_task_storage_get()`；配合 `scx_bpf_sched_id()` / `scx_bpf_task_sched_id()` 在 sub-scheduler 场景识别自己的值。带 `scx_qmap` 示例、2 个 selftest 与 scx_lavd/共享库侧实现；作者给出 192-CPU AMD EPYC 上 sysbench/MariaDB 的 `bpf_stats` 改善数据（`ops.select_cpu()` 每次调用便宜 9%、`ops.running()` 便宜 12%，scx_lavd BPF 程序占用总 CPU 时间少 6%）。**Andrea Righi 当日评审肯定方向并提出 3 点修改**（改名为 bpf_priv、`ops.exit_task()` 可重新写入导致泄漏、把 ENABLED 状态转移移到 `__scx_enable_task()`），作者全部接受。
- <a class="article-ref" href="/lkm/2026/12/03/sched-20261203-004-sched-ext-add-p-scx-bpf-priv-for-o-1-task-context-lookup.html">sched-20261203-004</a>：**v2 发出（8 补丁）**，落实 Andrea 的 v1 意见：字段与 kfunc 改名 `p->scx.bpf_priv`/`scx_bpf_task_set_priv()`/compat reader `scx_bpf_task_priv()`；新增 patch 1 把任务字段重置移到 `ops.exit_task()` 之后，修 `ops.exit_task()` 写入经 sub-scheduler handoff 泄漏；新增 patch 2 在 `ops.enable()` 前标记任务 ENABLED；新增 patch 8 `sub_handoff` selftest。性能数据沿用 v1（192-CPU 双路 AMD EPYC 9R45）。
- <a class="article-ref" href="/lkm/2026/12/04/sched-20261204-015-sched-ext-add-p-scx-bpf-data-for-o-1-task-context-lookup.html">sched-20261204-015</a>：Andrea Righi 对 v2 patch 1/2 给 `Reviewed-by`；对 patch 3（`scx_bpf_sched_id()`/`scx_bpf_task_sched_id()`）要求改设计——不做成 kfunc，改为 `compat.bpf.h` 中基于 `bpf_core_field_exists()`/`preserve_access_index` + `READ_ONCE` 的 CO-RE inline helper 并附完整代码；其余 patch 无回复。
- <a class="article-ref" href="/lkm/2026/12/05/sched-20261205-004-sched-ext-add-p-scx-bpf-priv-for-o-1-task-context-lookup.html">sched-20261205-004</a>：Tejun Heo 逐补丁 review v2：patch 1 已合入 `sched_ext/for-7.4-fixes`（带 Andrea R-b）；质疑 patch 2 enabled 检查必要性；指出 patch 3 在无 `CONFIG_EXT_SUB_SCHED` 时对 dead task 返回 root id；指出 patch 5 的 sub-sched 并发写可跨 scheduler 泄漏并建议参考 `scx_bpf_cpuperf_set()` 加锁风格；另转贴一份 AI 生成 review（指出 selftest 多处缺陷，其中 7/8 的失败已复现）。
- <a class="article-ref" href="/lkm/2026/12/06/sched-20261206-002-sched-ext-add-p-scx-bpf-priv-for-o-1-task-context-lookup.html">sched-20261206-002</a>：**v3 发出（6 补丁）**，落实全部 v2 意见：生命周期改为 `ops.init_task()` 之后到 `ops.exit_task()` 之前、内核在 `ops.exit_task()` 后清零；`scx_bpf_task_set_priv()` 在任务锁下检查所有权并禁止 tracing 调用；`scx_task_sched_id()` 改 CO-RE helper；`scx_qmap` 与 selftest 按 Tejun 意见修正（`Reset task fields after ops.exit_task()` 已合入 `82cd5232be43` 并从系列移除，「Mark a task enabled before ops.enable()」按 Tejun 意见删除）。**Andrea 给整系列 `Reviewed-by`（无 blocker）**，提出 32 位架构 u64 读写撕裂（建议限制 32 位值并检查）与 `scx_task_sched_id()` 的 `bpf_rcu_read_lock()` 覆盖两条非阻塞意见；Tejun 尚未对 v3 表态。
- <a class="article-ref" href="/lkm/2026/12/08/sched-20261208-008-sched-ext-add-p-scx-bpf-priv-for-o-1-task-context-lookup.html">sched-20261208-008</a>（今天）：**Tejun Heo 对 v3 的四封逐补丁回复（08:57–08:59）提出多处具体设计修订，作者尚未回复、尚无 v4**：① patch 1/6 质疑为何要测任务状态——sub-sched 下任务不在任何调度器时 `p->scx.sched` 本就为 NULL（例外是 `scx_fail_parent()` punt 的任务，但此时子/父调度器都在消失、报告什么都无所谓），而且分开读状态与指针正是 Sashiko 指出的竞态来源；建议「maintaining `p->scx.sched` regardless of `CONFIG_EXT_SUB_SCHED`」以便永远是一次 load，并因此可去掉 `scx_set_task_state()` 改动。② patch 3/6 要求 `ops.init_task()` 也能设置 `bpf_priv`——由于 `ops.init_task()` 运行时 `@p` 可能仍在另一个调度器上，值需暂存（stage）到所有权切换时安装：建议 `scx_bpf_task_set_priv()` 在 `ops.init_task()` 中暂存、`scx_set_task_sched()` 在切换时清旧值并安装暂存值，这也可删掉原注释；质疑所有权检查（「A scheduler isn't expected to call this on tasks that it doesn't own, so this only speeds up a cold path. Maybe drop it?」）；指出 `select_cpu_from_kfunc()` 有类似检查，两者可共享 helper，规则可定为「为 `@p` 调用的 op 所持锁覆盖 `@p`；无锁时取 `p->pi_lock` 即可固定所有权；其它上下文直接 `scx_error()` 而非静默失败」；`scx_set_task_sched()` 总会覆盖值时不需要状态检查；建议 `smp_store_release()`，或对 32 位直接让该特性依赖 `CONFIG_64BIT` 解决撕裂问题；另要求把该 kfunc 加入 `scx_kfunc_ids_no_sub_caps`。③ patch 5/6 指出 selftest 匹配 runner 的所有子进程而 `ops.exit_task()` 对所有任务运行，若 runner 另有存活子进程会失败，并给出复现：`sh -c 'sleep 30 & exec ./runner -t task_bpf_priv'` → `ERR: task_bpf_priv.c:141 Expected skel->bss->nr_exit == 2 (3 == 2)`、`not ok 1 task_bpf_priv`。本日无性能新数据。

## 背景与问题

（承接 <a class="article-ref" href="/lkm/2026/12/01/sched-20261201-010-sched-ext-add-p-scx-bpf-data-for-o-1-task-context-lookup.html">sched-20261201-010</a> … <a class="article-ref" href="/lkm/2026/12/06/sched-20261206-002-sched-ext-add-p-scx-bpf-priv-for-o-1-task-context-lookup.html">sched-20261206-002</a>）BPF 调度器把每任务上下文放在 task local storage，或放在通过它可达的 arena 分配中，并在几乎每个回调里查找。每次查找都是一次 `bpf_task_storage_get()` 调用，成为高频回调的开销；任意 BPF 程序（含 tracing）读取调度器私有上下文也需先查 task storage；sub-scheduler 场景下一个调度器可能触及属于另一个调度器的任务，需要区分「谁的」值；`p->scx.dsq_vtime` 等字段还被某些调度器当私有 hack 使用。

v1 评审暴露了 `ops.exit_task()` 写入经 sub-scheduler handoff 泄漏、ENABLED 状态转移与检查配合等问题；v2 又暴露无 `CONFIG_EXT_SUB_SCHED` 时的返回值、跨调度器并发写、32 位 u64 撕裂及 selftest 计数缺陷。v3 把值生命周期定义为「从 `ops.init_task()` 之后到 `ops.exit_task()` 之前属于任务所属调度器」，内核在 `ops.exit_task()` 后清零，并在任务锁下检查所有权、用 CO-RE helper 判断 `scx_task_sched_id()`；Andrea 已给整系列 `Reviewed-by` 并说明两条非阻塞意见。

今天的讨论焦点是 Tejun 对 v3 剩余的语义/接口简化意见：一是 `p->scx.sched` 的维护与 `scx_task_sched_id()` 的状态测试（分开测状态与指针正是竞态来源，建议无条件维护 `p->scx.sched` 以单次 load）；二是 `ops.init_task()` 阶段设置 `bpf_priv` 的暂存与所有权切换安装语义，以及把锁/上下文规则统一为共享 helper、错误处理改为 `scx_error()`；三是 32 位撕裂可用 `CONFIG_64BIT` 依赖或 `smp_store_release()` 处理；四是补 `scx_kfunc_ids_no_sub_caps`；五是 selftest 不应受 runner 其它子进程干扰。

## 技术方案

（承接 <a class="article-ref" href="/lkm/2026/12/06/sched-20261206-002-sched-ext-add-p-scx-bpf-priv-for-o-1-task-context-lookup.html">sched-20261206-002</a>）v3 为 6 补丁（基于 `sched_ext/for-next` `31f4eeaf9b7b`，11 files +1276/-6）：

1. **`sched_ext: Add scx_bpf_sched_id() and scx_task_sched_id()`**：`scx_bpf_sched_id()` 保留为 kfunc；`scx_task_sched_id(p)` 为 `compat.bpf.h` 中 CO-RE helper，仅在任务处于 INIT/READY/ENABLED 时读取 `p->scx.sched` 并返回拥有者 id，否则返回 0；无 `CONFIG_EXT_SUB_SCHED` 时 `p->scx.sched` 不被设置，直接返回 `scx_bpf_sched_id()`（root 唯一）；helper 内用 `bpf_rcu_read_lock()` 保护解引用。`scx_set_task_state()` 改为单次 `WRITE_ONCE(p->scx.flags, ...)`。
2. **`selftests/sched_ext: Test scx_bpf_sched_id() and scx_task_sched_id()`**：partial-switch 调度器，测试任务切换 SCHED_EXT 前后都报告调度器 id，卸载后两者读 0，第二个实例 id 更大。
3. **`sched_ext: Add p->scx.bpf_priv for O(1) task context lookup`**：`struct sched_ext_entity` 新增 `u64 bpf_priv`；内核在 `__scx_disable_and_exit_task()` 的 `scx_reset_task_fields()` 之后 `WRITE_ONCE(p->scx.bpf_priv, 0)`。`scx_bpf_task_set_priv(p, priv)` 标为 `KF_IMPLICIT_ARGS | KF_RCU` 并加入 `scx_kfunc_ids_no_tracing`：从为 `@p` 调用的 op 中依赖其持有的 rq lock/pi_lock，无锁调用者由 kfunc 取 `@p` 的锁，其他 op 返回 false，tracing 程序不能调用；在锁下重查所有者，写入用 `smp_wmb()` + `WRITE_ONCE()`。`compat.bpf.h` 提供 `scx_bpf_task_set_priv___new` wrapper 与 `scx_bpf_task_priv(p)`（`bpf_core_field_exists` 兼容旧内核返回 0）。
4. **`sched_ext: scx_qmap: Cache task_ctx in p->scx.bpf_priv`**：`qmap_enable()` 首次记录 `task_ctx_key`（高 32 位为 arena 指针上半部、bit 31 置位、低 31 位为 id），把带 tag 的缓存值写入 `bpf_priv`；`lookup_task_ctx()` 一次 load + tag 比较，失败回退 task storage；`qmap_exit_task()` 释放前用 `scx_bpf_task_set_priv(p, 0)` 清值；`qmap_dump_task()` 也改用 `lookup_task_ctx()`。
5. **`selftests/sched_ext: Test p->scx.bpf_priv across class changes`**：逐步校验 `ops.enable()`/`ops.disable()`/`ops.exit_task()` 存储的值、fork 不继承、SCHED_OTHER 下值保留、卸载后被内核清零且写入失败，并校验各 op 计数与失败计数。
6. **`selftests/sched_ext: Test task field reset across sub-scheduler handoffs`**：root 与 sub-scheduler 双向 handoff；接收者 `ops.init_task()` 记录 `scx_task_sched_id()`（此时任务仍在旧调度器上）验证报告旧 id；root 的 `ops.exit_task()` 写 `bpf_priv`/`dsq_vtime` 后，接收者 `ops.enable()` 必须看到两个字段均为 0。

**Tejun 今天对 v3 的具体修订要求**（尚待作者 v4 实现）：

- **`p->scx.sched` 无条件维护**：取消 `CONFIG_EXT_SUB_SCHED` 条件差异，始终维护 `p->scx.sched`，使 `scx_task_sched_id()` 只是一次 `p->scx.sched` load；这样无需分状态与指针两次读取（消除 Sashiko 报的竞态），`scx_set_task_state()` 的改动与状态测试也可删除。对 `scx_fail_parent()` punt 的任务，报告结果无关紧要，因为子/父调度器都在消失。
- **`ops.init_task()` 可设置 `bpf_priv`**：提议在 `ops.init_task()` 调用 `scx_bpf_task_set_priv()` 时暂存值（此时 `@p` 可能仍属旧调度器），由 `scx_set_task_sched()` 在所有权切换时清除旧值并安装暂存值；相应地可删除原补丁中令人困惑的注释。
- **锁/上下文检查统一**：不要期望调度器对非自己拥有的任务调用该 kfunc，这部分检查只让冷路径更快（「Maybe drop it?」）；`select_cpu_from_kfunc()` 有类似检查，可共享 helper。规则为：为 `@p` 调用的 op 所持的锁覆盖 `@p`；无锁时取 `p->pi_lock` 固定所有权即可；其它上下文直接 `scx_error()` 而非静默失败。若 `scx_set_task_sched()` 总会覆盖值，则不需要状态测试。
- **并发与 32 位**：建议写入用 `smp_store_release()`；或者直接让该特性依赖 `CONFIG_64BIT`，一并解决 32 位 u64 撕裂读取问题。
- **kfunc 集合**：按 Sashiko 提示，把该 kfunc 补进 `scx_kfunc_ids_no_sub_caps`。
- **selftest 健壮性**：`task_bpf_priv` 当前匹配 runner 的所有子进程而 `ops.exit_task()` 对每个任务都运行，runner 若另有存活子进程（如 `sh -c 'sleep 30 & exec ./runner -t task_bpf_priv'`）会得到 `Expected skel->bss->nr_exit == 2 (3 == 2)` 并失败，需要收窄计数对象或调整测试方式。

## 版本演进与当前进展

*current_version: v3（2026-12-06，`<20261206053728.2026272-1-changwoo@igalia.com>`，6 补丁）*。

- v1（2026-12-01，5 补丁，`<20261201054850.780664-1-changwoo@igalia.com>`）：首发 `p->scx.bpf_data` + kfunc + selftest；Andrea 提出改名 bpf_priv、`ops.exit_task()` 重填泄漏、ENABLED 状态转移三点（<a class="article-ref" href="/lkm/2026/12/01/sched-20261201-010-sched-ext-add-p-scx-bpf-data-for-o-1-task-context-lookup.html">sched-20261201-010</a>）。
- v2（2026-12-03，8 补丁，`<20261203045618.982539-1-changwoo@igalia.com>`）：改名并重构生命周期相关补丁；Andrea 给 patch 1/2 `Reviewed-by` 并要求 patch 3 改 CO-RE helper；Tejun 12-05 逐补丁 review（<a class="article-ref" href="/lkm/2026/12/03/sched-20261203-004-sched-ext-add-p-scx-bpf-priv-for-o-1-task-context-lookup.html">sched-20261203-004</a> / 12-04-015 / 12-05-004）。
- v3（2026-12-06，6 补丁，`<20261206053728.2026272-1-changwoo@igalia.com>`）：落实全部 v2 意见；Andrea 给整系列 `Reviewed-by`，提 32 位撕裂与 `bpf_rcu_read_lock()` 两点非阻塞意见；Tejun 尚未表态（<a class="article-ref" href="/lkm/2026/12/06/sched-20261206-002-sched-ext-add-p-scx-bpf-priv-for-o-1-task-context-lookup.html">sched-20261206-002</a>）。
- **2026-12-08（今天）**：Tejun 对 v3 patch 1/6、3/6（两封）、5/6 给出详细修订要求（见上），涉及 `p->scx.sched` 单次 load、`ops.init_task()` 暂存、共享锁/上下文 helper、`scx_error()` 语义、`CONFIG_64BIT` 依赖、`scx_kfunc_ids_no_sub_caps` 与 selftest 计数；作者无回复，无 v4。

## Maintainer 意见与讨论焦点

- **Tejun Heo（sched_ext 维护者）**：今天四封回复集中在设计收口——① `scx_task_sched_id()` 不应分开读任务状态与 `p->scx.sched`，建议无条件维护 `p->scx.sched`（不受 `CONFIG_EXT_SUB_SCHED` 影响）即可单次 load 且去掉 `scx_set_task_state()` 改动；② `ops.init_task()` 应能设置 `bpf_priv`，通过 `scx_bpf_task_set_priv()` 暂存并在 `scx_set_task_sched()` 切换所有权时安装，旧值同时清除；③ 质疑所有者状态检查在冷路径的意义，建议与 `select_cpu_from_kfunc()` 共享 helper，把「为 `@p` 的 op 持锁覆盖 `@p` / 无锁取 `p->pi_lock` / 其它 `scx_error()`」作为统一规则；`scx_set_task_sched()` 总覆盖即可去掉状态测试；④ 并发用 `smp_store_release()`，或直接 `depends on CONFIG_64BIT` 排除撕裂；⑤ 补 `scx_kfunc_ids_no_sub_caps`；⑥ `task_bpf_priv` selftest 会在 runner 有其它子进程时误判（给出实际失败输出）。
- **Andrea Righi（sched_ext 维护者）**：前期给 v3 整系列 `Reviewed-by`，并明确「none of them are blockers」（32 位 u64 撕裂与 `bpf_rcu_read_lock()` 覆盖为建议性意见）；本日未见新回复。
- **Changwoo Min（作者）**：本日缓存未见对 Tejun 的回复；v4 尚未发出。
- 未决点：Tejun 的五项设计修订与 Andrea 的 32 位/rcu 意见如何落入 v4；selftest 计数修正；无明确 NAK。

## 合入评估

*likelihood=high*。v3 已获 Andrea Righi 整系列 `Reviewed-by` 且功能/生命周期设计清晰，性能数据充分；Tejun 今天的意见都是具体可执行的简化与边界修订（单次 load `p->scx.sched`、`ops.init_task()` 暂存、共享锁 helper、`CONFIG_64BIT` 或 store_release、kfunc id 集合、selftest 计数），未见方向性反对。*blocking_issues*：① 需发 v4 落实 Tejun 的六项修订（含 `p->scx.sched` 无条件维护、去掉 `scx_set_task_state()` 改动、`ops.init_task()` 暂存与 `scx_set_task_sched()` 安装、共享锁/上下文 helper 与 `scx_error()` 规则、`smp_store_release()`/`CONFIG_64BIT`、加入 `scx_kfunc_ids_no_sub_caps`）；② 修正 `task_bpf_priv` selftest 对 runner 其它子进程的计数；③ 32 位方案最终取舍；④ Tejun 尚未给最终 Ack。*next_action*：作者按 Tejun 四封意见修订并发 v4；Tejun 复核后进入 `sched_ext/for-next`。

## 效果评估

（承接 <a class="article-ref" href="/lkm/2026/12/01/sched-20261201-010-sched-ext-add-p-scx-bpf-data-for-o-1-task-context-lookup.html">sched-20261201-010</a> … <a class="article-ref" href="/lkm/2026/12/06/sched-20261206-002-sched-ext-add-p-scx-bpf-priv-for-o-1-task-context-lookup.html">sched-20261206-002</a>）性能数据沿用作者基准（2-socket AMD EPYC 9R45，192 CPUs，SMT off，7.4-rc4 + 本系列；对比 scx 侧分支有无）：sysbench OLTP 对 MariaDB、固定请求率为饱和吞吐 60% 时，`bpf_stats` 显示 `ops.select_cpu()` 每次调用便宜 9%、`ops.running()` 每次调用便宜 12%，scx_lavd BPF 程序占用总 CPU 时间少 6%；其它 workload（MariaDB 固定 80%、memcached under memtier、schbench、stress-ng futex/fork/exec、kernel builds、rt-app）未变差；stress-ng futex 吞吐改善 10%、memtier p99 延迟改善 12%。v3 cover 原样重复上述数据；今天 Tejun 的 review 为代码/并发/自测正确性，未给出新性能数据；他复现了 `task_bpf_priv` selftest 的 `nr_exit` 计数误判（3 != 2）为功能测试结果。

## 我可以参与的点

- **testing**：在 32 位架构（或 QEMU 32 位/`COMPILE_TEST`）编译并按最终方案（`CONFIG_64BIT` 依赖或 `smp_store_release()`）验证 `bpf_priv` 语义；运行 `sched_id`、`task_bpf_priv`、`sub_handoff` 三个 selftest，并复测 `sh -c 'sleep 30 & exec ./runner -t task_bpf_priv'` 场景确认计数误判被修。
- **testing**：在 sub-scheduler handoff 中验证 `ops.init_task()` 暂存 `bpf_priv` 并由 `scx_set_task_sched()` 安装/清旧的路径，覆盖旧调度器值不泄漏、新调度器 `ops.enable()` 看到正确值与 `scx_task_sched_id()` 返回旧 id 的时序。
- **review**：审阅 v4 中 `p->scx.sched` 无条件维护对 `CONFIG_EXT_SUB_SCHED=n` 与 `scx_fail_parent()` punt 任务的影响，以及新的共享 helper 在「为 `@p` 的 op 锁内 / 无锁取 `pi_lock` / 其它上下文 `scx_error()`」三分类下与 `select_cpu_from_kfunc()` 的一致性；检查 `scx_kfunc_ids_no_sub_caps` 的权限集合。
- **discussion**：在列表回应 `ops.init_task()` 暂存语义与 32 位 `CONFIG_64BIT` 依赖取舍，帮助作者形成最终 v4 并收齐 Ack。

## 参考链接

- v3 cover: https://lore.kernel.org/all/20261206053728.2026272-1-changwoo@igalia.com/
- v2 cover: https://lore.kernel.org/all/20261203045618.982539-1-changwoo@igalia.com/
- v1 cover: https://lore.kernel.org/all/20261201054850.780664-1-changwoo@igalia.com/
- Tejun Heo 回复 patch 1/6（今天）: https://lore.kernel.org/all/84775a9809aa951d7a3f17063b3695a2@kernel.org/
- Tejun Heo 回复 patch 3/6（今天）: https://lore.kernel.org/all/de52814856da3287b353abc48ca64358@kernel.org/
- Tejun Heo 补发 patch 3/6（今天）: https://lore.kernel.org/all/71f9b91812cf1ad0ac1aa4068e921c48@kernel.org/
- Tejun Heo 回复 patch 5/6 selftest（今天）: https://lore.kernel.org/all/bf90ea5e40dde3f000ac399b0959d228@kernel.org/
- Andrea Righi v3 整系列 Reviewed-by: https://lore.kernel.org/all/axU_jN4f4Ob8NVOt@gpd4/
- tip-bot commit / stable backport: 未获取到
