---
id: sched-20261209-012
date: '2026-12-09'
subject: 'sched_ext: Add p->scx.bpf_priv for O(1) task context lookup'
subsystem: sched
type: feature
status: under_review
severity: none
thread_root_msgid: <20261209154450.1281432-1-changwoo@igalia.com>
lore_url: https://lore.kernel.org/all/20261209154450.1281432-1-changwoo@igalia.com/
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
  summary: 5 补丁：p->scx.bpf_data/scx_bpf_task_set_data() + sched_id kfunc + scx_qmap
    + 2 selftest；Andrea 提改名/生命周期/ENABLED 提前
  review_outcome: Andrea 肯定方向并提出 3 点修改，作者全部接受
- version: v2
  msgid: <20261203045618.982539-1-changwoo@igalia.com>
  date: '2026-12-03'
  summary: 8 补丁：改名 bpf_priv/set_priv/priv，新增 exit_task 后重置与 enable 前 ENABLED、sub_handoff
    selftest
  review_outcome: Andrea 给 patch 1/2 R-b，要求 patch 3 改 CO-RE helper；Tejun review patch
    2/3/5 并转贴 selftest 缺陷
- version: v3
  msgid: <20261206053728.2026272-1-changwoo@igalia.com>
  date: '2026-12-06'
  summary: 6 补丁：值归属 ops.init_task() 后至 ops.exit_task() 前并在其后清零；helper 改 scx_task_sched_id()；所有权锁检查
  review_outcome: Andrea 整系列 R-b 但提 32 位 u64 撕裂；Tejun 逐补丁评审提出 init_task 设置/锁/64 位等；作者
    v4 全部落实
- version: v4
  msgid: <20261209154450.1281432-1-changwoo@igalia.com>
  date: '2026-12-09'
  summary: 7 补丁：始终维护 p->scx.sched 使 task_sched_id 单次 load；ops.init_task() 可暂存设置 bpf_priv；scx_bpf_task_set_priv
    锁/所有权/64 位限定；qmap 与 selftest 修正
  review_outcome: 作者逐点回复 v3 review 并请 Andrea 复查 patch 1/4；保留 Andrea 的 R-b（新 patch
    2 除外）；今日无 v4 新 review
upstream_commit: null
fixes_commit: null
merged_branch: null
merge_assessment:
  likelihood: high
  blocking_issues:
  - 等待 Tejun/Andrea 对 v4 重做的 patch 1/4 重新 review
  - Andrea 是否保留重做补丁上的 Reviewed-by 待确认
  next_action: Tejun/Andrea 复审 v4 后由 sched_ext for-7.4-fixes/for-next 收取；若 Andrea
    要求可先暂时移除重做补丁上的 R-b
contribution_opportunities:
- kind: testing
  description: 运行 v4 sched_id/task_bpf_priv/sub_handoff selftest，覆盖 init_task 暂存、SCX_OPS_SWITCH_PARTIAL、非初始
    pid namespace 与 32 位回退
- kind: review
  description: 审阅 bpf_priv_oob 生命周期、scx_kf_pin_task 锁/pi_lock 规则、smp_store_release
    与 p->scx.sched 全配置维护的竞态/开销
- kind: extend
  description: 把 bpf_priv 用到更多 scx 调度器/tracing 场景并补充跨调度器 tag 与旧内核兼容测试
generated_at: '2026-12-09T23:59:00+08:00'
source_email_count: 16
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

- <a class="article-ref" href="/lkm/2026/12/01/sched-20261201-010-sched-ext-add-p-scx-bpf-data-for-o-1-task-context-lookup.html">sched-20261201-010</a>：Changwoo Min 的 5 补丁系列为 sched_ext 增加 `p->scx.bpf_data`（opaque u64，由任务所属调度器通过 `scx_bpf_task_set_data()` 设置，通常是 task context 的 arena 指针），任意 BPF 程序（含 tracing）可用一次普通 load 读取，替代每次回调中的 `bpf_task_storage_get()`；配合 `scx_bpf_sched_id()` / `scx_bpf_task_sched_id()` 在 sub-scheduler 场景识别自己的值。带 `scx_qmap` 示例、2 个 selftest 与 scx_lavd/共享库侧实现；作者给出 192-CPU AMD EPYC 上 sysbench/MariaDB 的 `bpf_stats` 改善数据（`ops.select_cpu()` 每次调用便宜 9%、`ops.running()` 便宜 12%，scx_lavd BPF 程序占用总 CPU 时间少 6%）。Andrea Righi 当日评审肯定方向并提出 3 点修改（改名 bpf_priv、`ops.exit_task()` 可重新写入导致泄漏、把 ENABLED 状态转移移到 `__scx_enable_task()`），作者全部接受。
- <a class="article-ref" href="/lkm/2026/12/03/sched-20261203-004-sched-ext-add-p-scx-bpf-priv-for-o-1-task-context-lookup.html">sched-20261203-004</a>：**v2 发出（8 补丁）**，落实 Andrea Righi 的 v1 评审：字段/kfunc 改名为 `p->scx.bpf_priv` / `scx_bpf_task_set_priv()` / compat reader `scx_bpf_task_priv()`；新增 patch 1 把任务字段重置移到 `ops.exit_task()` 之后（修 `ops.exit_task()` 写入值经 sub-scheduler handoff 泄漏，同时修 `dsq_vtime`）；新增 patch 2 在 `ops.enable()` 前标记任务 ENABLED，`scx_bpf_task_set_priv()` 仅接受 enabled 任务；新增 patch 8 `sub_handoff` selftest。性能沿用 v1 数据；当日无新 review。
- <a class="article-ref" href="/lkm/2026/12/04/sched-20261204-015-sched-ext-add-p-scx-bpf-data-for-o-1-task-context-lookup.html">sched-20261204-015</a>：Andrea Righi 给 patch 1（Reset task fields after ops.exit_task）与 patch 2（Mark a task enabled before ops.enable）`Reviewed-by`；对 patch 3 要求改设计——不要做成 kfunc，而在 `compat.bpf.h` 提供基于 `bpf_core_field_exists()`/`preserve_access_index` + `READ_ONCE` 的 inline helper（附代码）。
- <a class="article-ref" href="/lkm/2026/12/05/sched-20261205-004-sched-ext-add-p-scx-bpf-priv-for-o-1-task-context-lookup.html">sched-20261205-004</a>：**Tejun Heo 逐补丁 review**——patch 1 已合入 `sched_ext/for-7.4-fixes`（带 Andrea R-b）；质疑 patch 2 enabled 检查是否多余；指出 patch 3 无 `CONFIG_EXT_SUB_SCHED` 时对 dead task 也返回 root id；指出 patch 5 sub-sched 并发写可跨 scheduler 泄漏并建议照 `scx_bpf_cpuperf_set()` 加锁；转贴一份未经核实的 Claude 生成 review（指出 selftest 多处缺陷，部分已复现）。
- <a class="article-ref" href="/lkm/2026/12/06/sched-20261206-002-sched-ext-add-p-scx-bpf-priv-for-o-1-task-context-lookup.html">sched-20261206-002</a>：**v3 发出（6 补丁）**，落实 v2 review：`p->scx.bpf_priv` 归任务所属调度器所有，从 `ops.init_task()` 后到 `ops.exit_task()` 前有效、内核在 `ops.exit_task()` 后清零；`scx_bpf_task_set_priv()` 在任务锁下检查所有权，tracing 不能调用；`scx_bpf_task_sched_id()` 改为 CO-RE helper `scx_task_sched_id()`（仅 INIT/READY/ENABLED 时读 `p->scx.sched`，否则 0；无 CONFIG_EXT_SUB_SCHED 时返回 root id）；`scx_set_task_state()` 改为单次 `WRITE_ONCE(p->scx.flags, ...)`。**Andrea Righi 给整系列 `Reviewed-by`**，但提出 32 位架构上 u64 非原子读写会撕裂、建议限制 32 位值或检查高 32 位。
- sched-20261209（今天）：**v4 发出（7 补丁）**，按 Tejun/Andrea/Sashiko 的 v3 review 重做：① 无 `CONFIG_EXT_SUB_SCHED` 时也始终维护 `p->scx.sched`，`scx_task_sched_id()` 成为 RCU 下单次 load，删掉 task state 检查与 `scx_set_task_state()` 改动（Tejun、Andrea）；② 让 **`ops.init_task()` 就能设置值**：值先暂存到 `p->scx.bpf_priv_oob`，在任务切换到该调度器时安装、离开时清除（Tejun）；③ `scx_bpf_task_set_priv()` 只用 `p->scx.sched` 检查所有权并去掉 fast path，用调用 op 的锁或（无锁时）任务 `pi_lock` 固定任务，并复用与 `select_cpu_from_kfunc()` 共享的 helper 触发 scx_error；用 `smp_store_release()` 发布；**仅 CONFIG_64BIT 提供 kfunc**；拒绝 `ops.sub_caps_updated()` 调用；`scx_bpf_task_priv()` 接受 const 指针；④ 删除 `rq->scx.in_select_cpu`；⑤ `scx_qmap` 从 `qmap_init_task()` 缓存、去掉 `qmap_enable()`；⑥ selftest 修正：不匹配 runner 的所有子进程、不在 `ops.exit_task()` 解引用 `p->real_parent`、覆盖 `ops.init_task()` 暂存（scheduler load、fork、sub-scheduler handoff）、新增 patch 2 共享 util.c helper、避免 `SCX_EQ()` 重复求值等。作者给出新性能数据：双路 AMD EPYC 9R45（192 CPU，SMT off，7.4-rc6 + 本系列）上 sysbench OLTP/MariaDB 固定 60% 饱和吞吐时 `ops.select_cpu()` 每次调用便宜 12%、`ops.running()` 便宜 18%，scx_lavd BPF 程序占总 CPU 时间少 11%，其它 workload 无变差。v4 保留了 Andrea 在已评审补丁上的 R-b（新 patch 2 除外），并请 Andrea 重新看 patch 1/4；当日缓存暂无 v4 的新 review。

## 背景与问题

- <a class="article-ref" href="/lkm/2026/12/01/sched-20261201-010-sched-ext-add-p-scx-bpf-data-for-o-1-task-context-lookup.html">sched-20261201-010</a> / <a class="article-ref" href="/lkm/2026/12/03/sched-20261203-004-sched-ext-add-p-scx-bpf-priv-for-o-1-task-context-lookup.html">sched-20261203-004</a> / <a class="article-ref" href="/lkm/2026/12/04/sched-20261204-015-sched-ext-add-p-scx-bpf-data-for-o-1-task-context-lookup.html">sched-20261204-015</a> / <a class="article-ref" href="/lkm/2026/12/05/sched-20261205-004-sched-ext-add-p-scx-bpf-priv-for-o-1-task-context-lookup.html">sched-20261205-004</a> / <a class="article-ref" href="/lkm/2026/12/06/sched-20261206-002-sched-ext-add-p-scx-bpf-priv-for-o-1-task-context-lookup.html">sched-20261206-002</a>：BPF 调度器把每任务上下文放在 task local storage，或放在通过它可达的 arena 分配中，并在几乎每个回调里查找；每次查找都是一次 `bpf_task_storage_get()` 调用，成为高频回调的开销。任意 BPF 程序（包括 tracing）若想读取当前任务的调度器私有上下文也需先查 task storage；sub-scheduler（层级调度）下，一个调度器经 waker/tracing/迭代触及的任务可能属于另一个调度器，某调度器存的值对别家没有意义，需要区分「谁的」值；现有 `p->scx.dsq_vtime` 等字段被某些调度器当私有 hack 使用。v1/v2 还存在生命周期与所有权语义问题：`ops.exit_task()` 可在内核清零后重新写入并泄漏给下一个调度器；并发写可与任务跨调度器迁移竞争，写落在清零之后把值留给新所有者。v3 把值归属定为「任务所属调度器，从 `ops.init_task()` 后到 `ops.exit_task()` 前」，并让持锁读者比较 `scx_task_sched_id()` 与 `scx_bpf_sched_id()`、无锁读者用 `scx_bpf_sched_id()` 打 tag。
- sched-20261209（今天）：v4 进一步解决 v3 的遗留设计问题——`scx_task_sched_id()` 原先依赖 `p->scx.sched` 与 task state 分两步读取（无 CONFIG_EXT_SUB_SCHED 时甚至直接返回 root id），存在状态竞态且 sub-sched 关闭时语义不完整；现在始终维护 `p->scx.sched` 使其单次 load 即可判断所有者。其次，v3 只能从 `ops.enable()` 之后设置值，导致 `SCX_OPS_SWITCH_PARTIAL` 下永不被 enable 的任务无法获益；v4 改为允许 `ops.init_task()` 设置（暂存至切换时安装）。另外 32 位架构上 u64 非原子读写可能撕裂，v4 按 Tejun 建议直接让该功能依赖 `CONFIG_64BIT`（BPF 调度器与 BPF arena 本来就需要 64 位内核），32 位 compat wrapper 找不到 kfunc 时返回 false、读者读 0 回退 task storage。

## 技术方案

- <a class="article-ref" href="/lkm/2026/12/01/sched-20261201-010-sched-ext-add-p-scx-bpf-data-for-o-1-task-context-lookup.html">sched-20261201-010</a> / <a class="article-ref" href="/lkm/2026/12/03/sched-20261203-004-sched-ext-add-p-scx-bpf-priv-for-o-1-task-context-lookup.html">sched-20261203-004</a> / <a class="article-ref" href="/lkm/2026/12/04/sched-20261204-015-sched-ext-add-p-scx-bpf-data-for-o-1-task-context-lookup.html">sched-20261204-015</a> / <a class="article-ref" href="/lkm/2026/12/05/sched-20261205-004-sched-ext-add-p-scx-bpf-priv-for-o-1-task-context-lookup.html">sched-20261205-004</a> / <a class="article-ref" href="/lkm/2026/12/06/sched-20261206-002-sched-ext-add-p-scx-bpf-priv-for-o-1-task-context-lookup.html">sched-20261206-002</a>：v1/v2/v3 方案演进——新增 `p->scx.bpf_priv`（v1 名 bpf_data）与 `scx_bpf_task_set_priv()`，通常在 arena 中缓存 task context 指针；`scx_bpf_sched_id()` 为 kfunc（返回调用调度器 id，id 从 1 单调递增永不复用），`scx_task_sched_id()` 为 compat.bpf.h 的 CO-RE inline helper；v3 中 `p->scx.sched` 仅在 `CONFIG_EXT_SUB_SCHED` 维护，helper 需先读 task state 再读 sched 指针，无 sub-sched 时返回 root id；`scx_bpf_task_set_priv()` 标 `KF_IMPLICIT_ARGS | KF_RCU` 并加入 no_tracing 列表，在锁下重查所有者，写入用 `smp_wmb()`+`WRITE_ONCE()`；`scx_qmap` 以带 tag 的缓存值（高 32 位 = arena 指针上半部、bit31 置位、低 31 位 = 调度器 id）实现快速路径；selftest 覆盖类切换、fork、sub-scheduler handoff 等。
- sched-20261209（今天）：**v4 七补丁**（20 文件 +1395/-127，base `sched_ext/for-next 31f4eeaf9b7b`）：

1. `sched_ext: Add scx_bpf_sched_id() and scx_task_sched_id()`：`p->scx.sched` 去掉 `#ifdef CONFIG_CGROUPS`，始终维护（`scx_set_task_sched()` 变为 `sub.h` 中始终存在的 inline，rcu_assign_pointer），内核在 `ops.init_task()` 之后设置指针、任务离开调度器时清除；`scx_bpf_sched_id()` 仍是 kfunc（`KF_IMPLICIT_ARGS`，`guard(rcu)()` 下经 `scx_prog_sched(aux)` 返回 `sch->id` 或 0）；`scx_task_sched_id(p)` 在 compat.bpf.h 中单次 `READ_ONCE(p->scx.sched)` 读 id（在 `bpf_rcu_read_lock()` 内），旧内核读 0。
2. `selftests/sched_ext: Share common test helpers in util.c`（新 patch，Sashiko 建议）。
3. `selftests/sched_ext: Test scx_bpf_sched_id() and scx_task_sched_id()`：partial-switch 调度器；任务在切到 SCHED_EXT 前后 owner id 均等于 scheduler id 且非 0；卸载后两者读 0；第二实例 id 更大。
4. `sched_ext: Add p->scx.bpf_priv for O(1) task context lookup`：`struct sched_ext_entity` 增 `u64 bpf_priv` 与暂存字段 `bpf_priv_oob`；`scx_bpf_task_set_priv(p, priv)` 可从该任务的 `ops.init_task()` 调用（用 current 上的 marker + `in_task()` 识别，避免中断上下文误判），暂存值在 `scx_set_task_sched()` 切换所有者时安装、离开时清除，失败的 init 丢弃暂存值；非 init 上下文调用时所有权只由 `p->scx.sched` 判定，任务用调用 op 所持的锁固定，无锁时取 `pi_lock`，两者共用 `scx_kf_pin_task()` 并在违规时经 `scx_error()` 报错；写入用 `smp_store_release()`；kfunc 仅在 CONFIG_64BIT 构建/注册；拒绝 `ops.sub_caps_updated()` 调用；`scx_bpf_task_priv()` 接口接受 const 指针；`ops.enqueue()` 对 `select_cpu_from_kfunc()` 的行为变化是不能再为别的任务选 CPU（与 `ops.select_cpu()` 一致），`rq->scx.in_select_cpu` 被删除。
5. `sched_ext: scx_qmap: Cache task_ctx in p->scx.bpf_priv`：从 `qmap_init_task()` 缓存 arena 指针（不再用 `qmap_enable()`），覆盖 SCX_OPS_SWITCH_PARTIAL 下从未 enable 的任务；`scx_qmap` 与 scx task data library 同步更新；tag 注释如实说明其防护边界（Sashiko）。
6. `selftests/sched_ext: Test p->scx.bpf_priv across class changes`：测试记录 `ops.enable()` fork 出的子进程 tgid 并仅匹配它，不再读取可能在 `ops.exit_task()` 时已释放的 `p->real_parent`；覆盖 `ops.init_task()` 暂存值在 scheduler load、fork、sub-scheduler handoff 时到达新所有者。
7. `selftests/sched_ext: Test task field reset across sub-scheduler handoffs`：验证 root/sub-scheduler 双向 handoff 与字段清零。

## 版本演进与当前进展

*current_version: v4（2026-12-09，`<20261209154450.1281432-1-changwoo@igalia.com>`，7 补丁）*。

- **v1**（2026-12-01，`<20261201054850.780664-1-changwoo@igalia.com>`，5 补丁）→ **v2**（2026-12-03，`<20261203045618.982539-1-changwoo@igalia.com>`，8 补丁）→ **v3**（2026-12-06，`<20261206053728.2026272-1-changwoo@igalia.com>`，6 补丁）→ **v4**（2026-12-09，今天，7 补丁：patch 1 始终维护 `p->scx.sched`；新 patch 2 util.c；patch 4 支持 `ops.init_task()` 暂存、64 位限定、`scx_kf_pin_task()`；qmap/selftests 修正）。
- 今天同时出现作者对 v3 review 的 8 封逐点回复（致 Tejun/Andrea/Sashiko）：确认 `p->scx.sched` 全配置维护、`ops.init_task()` 暂存/安装/清除流程、锁与 `scx_error()` 规则、32 位限定方案、selftest 子进程匹配修正等，均标注「Done in v4」或解释；并请 Andrea 复查重做后的 patch 1 与 patch 4（说明保留其在已评审补丁上的 R-b、新 patch 2 不含其 R-b）。

## Maintainer 意见与讨论焦点

- **Tejun Heo（sched_ext 维护者）**：v2/v3 逐补丁 review 提出：`ops.init_task()` 即可设置值（暂存/安装/清除）、`scx_bpf_task_set_priv()` 只用 `p->scx.sched` 判所有权并去掉 fast path、以 op 的锁/`pi_lock` 固定任务并共享 helper 报错、`smp_store_release()`、仅 64 位提供 kfunc、拒绝 `ops.sub_caps_updated()`、`p->scx.sched` 始终维护以简化 `scx_task_sched_id()`、selftest 不要匹配 runner 所有子进程等。v4 已全部落实；今日无 Tejun 对 v4 的新回复。
- **Andrea Righi（sched_ext 维护者）**：v1 提出改名/生命周期/ENABLED 提前三点；v2 给 patch 1/2 R-b，要求 `scx_task_sched_id` 改为 CO-RE helper；v3 给整系列 `Reviewed-by` 但指出 32 位 u64 非原子撕裂风险（建议限制 32 位值或检查高 32 位）。v4 采用 Tejun 的 CONFIG_64BIT 方案（作者今日回帖说明），保留其在已评审补丁上的 R-b；作者请 Andrea 复查 patch 1 与 4，并询问是否希望先去掉重做补丁上的 R-b。
- **Sashiko（AI review 机器人，非维护者）**：v3 指出 `ops.sub_caps_updated()` 可调用、const 指针、tag 注释过度声明、selftest 解引用 `p->real_parent`/`SCX_EQ()` 重复求值/共享 helper 等问题；v4 changelog 表示均已处理。
- 未决/讨论点：Andrea 是否保留重做后 patch 1/4 上的 R-b（作者已询问）；`punted task reports punt target` 的语义（作者回复中确认该点仍存在）；v4 新 review 尚未到达。

## 合入评估

*likelihood=high*。系列方向明确、多轮 review 收敛，v4 落实全部 Tejun/Andrea/Sashiko 意见，保留 Andrea 对已评审补丁的 R-b，性能数据完整且 v4 未发现新争议；前序 patch 1（Reset task fields after ops.exit_task）已合入 `sched_ext/for-7.4-fixes`，余下补丁待收取。*blocking_issues*：① 等待 Tejun/Andrea 对 v4 重做的 patch 1/4 重新 review；② Andrea 对重做补丁是否保留 R-b 待确认。*next_action*：Tejun/Andrea 复审 v4 后由 `sched_ext/for-7.4-fixes`/for-next 收取；若 Andrea 要求，可先暂时移除其重做补丁上的 R-b。

## 效果评估

作者在 v4 cover 给出新数据（双路 AMD EPYC 9R45，192 CPU，SMT 关闭，7.4-rc6 + 本系列；scx_lavd 使用 `https://github.com/multics69/scx/tree/changwoo/taskc-caching` 分支）：
- sysbench OLTP vs MariaDB，固定请求率 = 饱和吞吐的 60%：`bpf_stats` 显示 `ops.select_cpu()` 每次调用便宜 **12%**、`ops.running()` 便宜 **18%**；scx_lavd 的 BPF 程序占用总 CPU 时间少 **11%**。
- 其它 workload：MariaDB 固定 80% 速率、每 CPU 一个 closed-loop 连接，memtier 下的 memcached，schbench，stress-ng futex/fork/exec，rt-app —— **均未变差**（「None got worse」）。
- 前序 v1/v2 数据（192-CPU AMD EPYC 9R45，7.4-rc4）：`ops.select_cpu()` 便宜 9%、`ops.running()` 便宜 12%、scx_lavd BPF 程序 CPU 占用少 6%，stress-ng futex 吞吐 +10%、memtier p99 延迟 +12%，其它无变差。

## 我可以参与的点

- **testing**：在 QEMU/virtme-ng 运行 v4 的 `sched_id`、`task_bpf_priv`、`sub_handoff` selftest，覆盖 `ops.init_task()` 暂存（scheduler load、fork、handoff）、SCX_OPS_SWITCH_PARTIAL 下未 enable 任务、非初始 pid namespace，以及 32 位内核下 kfunc 缺失/回退行为。
- **review**：审阅 patch 4 中 `ops.init_task()` 暂存字段 `bpf_priv_oob` 的生命周期、`scx_kf_pin_task()` 的锁/`pi_lock` 规则与 `scx_error()` 行为，以及 `p->scx.sched` 全配置维护对非 sub-sched 场景的开销/竞态影响。
- **extend**：把 `p->scx.bpf_priv` 用到更多 scx 调度器/tracing 程序场景，验证 tag 方案在跨调度器读取时的安全性，并补充兼容旧内核（bpf_ksym_exists/CO-RE）的测试。

## 参考链接

- v4 cover: https://lore.kernel.org/all/20261209154450.1281432-1-changwoo@igalia.com/
- v4 patch 1/7（sched_id 与 task_sched_id）: https://lore.kernel.org/all/20261209154450.1281432-2-changwoo@igalia.com/
- v4 patch 4/7（p->scx.bpf_priv）: https://lore.kernel.org/all/20261209154450.1281432-5-changwoo@igalia.com/
- 作者回复 Tejun（p->scx.sched/RCU 单次 load）: https://lore.kernel.org/all/2135ad0b-959d-487f-a72f-0abcd29cab75@igalia.com/
- 作者回复 Tejun（ops.init_task 暂存/安装/清除）: https://lore.kernel.org/all/03df7a4f-b2ad-47e9-b5a5-1a4ed50900eb@igalia.com/
- 作者回复（CONFIG_64BIT 限定）: https://lore.kernel.org/all/bd8bced0-c90b-4cff-94e4-8f369e4d3a3a@igalia.com/
- 作者回复 Andrea（请复查 patch 1/4）: https://lore.kernel.org/all/879d2cb4-42f4-4324-9302-994dbaf1f9f1@igalia.com/
- v3 线程: https://lore.kernel.org/all/20261206053728.2026272-1-changwoo@igalia.com/
- v2 线程: https://lore.kernel.org/all/20261203045618.982539-1-changwoo@igalia.com/
- v1 线程: https://lore.kernel.org/all/20261201054850.780664-1-changwoo@igalia.com/
- lore thread: https://lore.kernel.org/all/20261209154450.1281432-1-changwoo@igalia.com/
- tip-bot commit: 未获取到
- stable backport: 未获取到
