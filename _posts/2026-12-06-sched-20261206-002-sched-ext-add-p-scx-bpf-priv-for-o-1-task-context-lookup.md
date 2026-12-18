---
id: sched-20261206-002
date: '2026-12-06'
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
    改 CO-RE helper；qmap 与 selftest 按 Tejun 意见修正；数据未变
  review_outcome: Andrea 给整系列 Reviewed-by（无 blocker），提 32 位限制与 rcu_read_lock 覆盖两条非阻塞意见；Tejun
    尚未对 v3 表态
upstream_commit: null
fixes_commit: null
merged_branch: null
merge_assessment:
  likelihood: high
  blocking_issues:
  - 32 位架构上 p->scx.bpf_priv 的 u64 非原子读写（Andrea 建议限制 32 位值并检查 upper_32_bits）待作者处理或回应
  - scx_task_sched_id() 的 bpf_rcu_read_lock() 覆盖状态检查（Andrea 可选改进）
  - Tejun Heo 尚未对 v3 明确 Ack
  next_action: 作者发 v4 或追加补丁处理 32 位问题；Tejun 复核后可进入 sched_ext/for-next
contribution_opportunities:
- kind: testing
  description: 在 32 位架构/QEMU 验证 bpf_priv 32 位限制，并运行 sched_id/task_bpf_priv/sub_handoff
    三个 selftest 覆盖 handoff 清零断言
- kind: review
  description: 审 scx_bpf_task_set_priv() 锁获取路径的死锁风险、scx_task_sched_id() 的 rcu 锁覆盖与
    no_tracing kfunc 限制
- kind: extend
  description: 基于 bpf_priv 把 scx 共享 task data/lavd 缓存推广到更多调度器，复查 arena tag 在 32 位/多指针对齐边界
- kind: discussion
  description: 在列表回应 Andrea 的 32 位方案取舍，帮助形成 64 位值契约共识
generated_at: '2026-12-06T23:40:00+08:00'
source_email_count: 15
related_articles:
- sched-20261201-010
tags:
- sched_ext
- perf
title: 'sched_ext: Add p->scx.bpf_priv for O(1) task context lookup'
layout: article
---

## TL;DR
本文为增量更新，完整脉络见下。

- <a class="article-ref" href="/lkm/2026/12/01/sched-20261201-010-sched-ext-add-p-scx-bpf-data-for-o-1-task-context-lookup.html">sched-20261201-010</a>：Changwoo Min 的 5 补丁系列为 sched_ext 增加 `p->scx.bpf_data`（opaque u64，由任务所属调度器通过 `scx_bpf_task_set_data()` 设置，通常是 task context 的 arena 指针），任意 BPF 程序（含 tracing）可用一次普通 load 读取，替代每次回调中的 `bpf_task_storage_get()`；配合 `scx_bpf_sched_id()` / `scx_bpf_task_sched_id()` 在 sub-scheduler 场景识别自己的值。带 `scx_qmap` 示例、2 个 selftest 与 scx_lavd/共享库侧实现；作者给出 192-CPU AMD EPYC 上 sysbench/MariaDB 的 `bpf_stats` 改善数据（`ops.select_cpu()` 每次调用便宜 9%、`ops.running()` 便宜 12%，scx_lavd BPF 程序占用总 CPU 时间少 6%）。**Andrea Righi 当日评审肯定方向并提出 3 点修改**（改名为 bpf_priv、`ops.exit_task()` 可重新写入导致泄漏、把 ENABLED 状态转移移到 `__scx_enable_task()`），作者全部接受，v2 尚未发出。
- <a class="article-ref" href="/lkm/2026/12/06/sched-20261206-002-sched-ext-add-p-scx-bpf-priv-for-o-1-task-context-lookup.html">sched-20261206-002</a>（今天）：v3 发出（6 补丁，0/6 与 1/6–6/6 全入缓存），落实全部 v2 review 意见：改名 `bpf_priv`/`set_priv`/`priv`；值归任务所属调度器所有，从 `ops.init_task()` 之后到 `ops.exit_task()` 之前有效，内核在 `ops.exit_task()` 后清零（「Reset task fields after ops.exit_task()」已作为 `82cd5232be43` 合入，「Mark a task enabled before ops.enable()」按 Tejun 意见删除）；`scx_bpf_task_set_priv()` 像 `scx_bpf_cpuperf_set()` 一样在任务锁下检查所有权，其他 op 与 tracing 程序不能调用；`scx_bpf_task_sched_id()` 被替换为 CO-RE helper `scx_task_sched_id()`。今天 **Andrea Righi 给出整系列 Reviewed-by（无 blocker）**，但提出 32 位架构上 u64 非原子读写会撕裂、建议限制为 32 位值或检查高 32 位；Tejun 的 v2 意见已全部在 v3 落实。合入概率高，值得跟进 v4/32 位修正。

## 背景与问题
（承接 <a class="article-ref" href="/lkm/2026/12/01/sched-20261201-010-sched-ext-add-p-scx-bpf-data-for-o-1-task-context-lookup.html">sched-20261201-010</a>）BPF 调度器把每任务上下文放在 task local storage，或放在通过它可达的 arena 分配中，并在几乎每个回调里查找。每次查找都是一次 `bpf_task_storage_get()` 调用，成为高频回调的开销。与此同时：

- 任意 BPF 程序（包括 tracing 程序）若想读取当前任务的调度器私有上下文，也需要先查询 task storage。
- 在 sub-scheduler（层级调度）场景下，一个调度器经 waker、tracing 程序或迭代触及的任务可能属于另一个调度器；某调度器存进任务的值对其它调度器没有意义，需要区分「谁的」值。
- 现有的 `p->scx.dsq_vtime` 等字段被某些调度器当私有 hack 使用（Andrea 提到「Then I can finally remove the ugly p->scx.dsq_vtime hack」）。

（v2/v3 补充）v1 还存在生命周期与所有权语义不清的问题：`ops.exit_task()` 可在内核清零后重新写入值，sub-scheduler handoff 时任务仍为 READY/ext 且关联旧调度器，现有检查会接受写入，导致旧调度器的值泄漏给下一个调度器的 `ops.enable()`；此外并发写可与任务在调度器间迁移竞争，写落在清零之后把值留给新所有者。v3 因此把所有权定义为「从 `ops.init_task()` 之后到 `ops.exit_task()` 之前属于任务所属调度器」，并在任务锁下做所有权检查；同时文档化读者如何判断值是谁的：持任务锁时比较 `scx_task_sched_id()` 与 `scx_bpf_sched_id()`，无锁读者则用 `scx_bpf_sched_id()` 给值打 tag。

## 技术方案
（承接 <a class="article-ref" href="/lkm/2026/12/01/sched-20261201-010-sched-ext-add-p-scx-bpf-data-for-o-1-task-context-lookup.html">sched-20261201-010</a>）v1 的 5 补丁（基于 `sched_ext/for-next`，`7c9543b954aa`）：

- **1/5 `sched_ext: Add scx_bpf_sched_id() and scx_bpf_task_sched_id()`**：每个 `scx_sched` 已有从 1 开始单调递增且永不复用的 id；新增两个 kfunc：`scx_bpf_sched_id()` 返回调用者调度器 id，`scx_bpf_task_sched_id(p)` 返回拥有 `@p` 的调度器 id，无则均为 0，任意上下文可调。`compat.bpf.h` 提供 `___new` 弱符号 + `bpf_ksym_exists()` 兼容 wrapper（旧内核返回 0）。
- **2/5 `selftests/sched_ext: Test scx_bpf_sched_id() and scx_bpf_task_sched_id()`**：加载 partial-switch 调度器并把测试任务移到其上；任务 owner id 须等于调度器 id 且非 0；卸载后两者均须读 0；第二个实例须得到更大的 id。
- **3/5 `sched_ext: Add p->scx.bpf_data for O(1) task context lookup`**：新增 `u64 p->scx.bpf_data` 与 `scx_bpf_task_set_data()`。值在 `@p` 于设置它的调度器上 enabled 期间有效；`scx_reset_task_fields()` 在 `ops.disable()` 后清零（涵盖离开 ext class、移动到另一个 sub-scheduler、退出），`@p` 回来时 `ops.enable()` 会再次运行。`scx_bpf_task_set_data()` 遵循 `scx_bpf_task_set_dsq_vtime()` 的规则：接受任意调用者，但拒绝不在调用调度器上的、或既未 enabled 且非 `ops.enable()` 正在 enable 的任务（`ops.enable()` 时 `@p` 仍为 `SCX_TASK_READY` 但已在 ext class 上）；写操作可与离开竞争并存活到清零之后，同步责任在 BPF 调度器（同 `dsq_vtime`）。`compat.bpf.h` 提供 `scx_bpf_task_set_data___new` wrapper 与 `scx_bpf_task_data(p)`（基于 `bpf_core_field_exists()`，旧内核返回 0）。
- **4/5 `sched_ext: scx_qmap: Cache task_ctx in p->scx.bpf_data`**：`lookup_task_ctx()` 出现在多数 qmap 回调里且每次都做 task storage 查询；`qmap_enable()` 现在把 task_ctx 的 arena 指针缓存进该字段，`lookup_task_ctx()` 用一次 load 取回，取不到时回退到 task storage。由于字段中保存的是拥有该任务的调度器存的值，而 qmap 调度器也会看到其 sub-sched 的任务（如 dump 时），缓存值用 `scx_bpf_sched_id()` 打 tag：高 32 位存 arena 指针共享的上半部分/带 bit 31 置位的 id，低 32 位存指针低部/id。id 永不复用，故其它调度器（含已卸载）的值永不匹配；指针高 32 位由 arena 所有指针共享而重建；arena 指针是用户态地址，最高位恒 0，tag 的 bit 31 作为缓存值的最高位置 1 使其成为无效用户态地址（foolproofing）。
- **5/5 `selftests/sched_ext: Test p->scx.bpf_data across class changes`**：partial-switch 调度器在 `ops.enable()` 设置 `p->scx.bpf_data`，测试任务在 SCHED_EXT → SCHED_FIFO → SCHED_EXT 之间切换后卸载；每步之后 syscall program 无 rq 锁读取并再次设置该值；任务在 SCHED_EXT 上时值须存在，否则须被清零且写入必须失败；任务在 SCHED_EXT 上 fork 时，`ops.enable()` 对每个它 enable 的任务（包括子任务）须看到值已清零。

（v2/v3 补充）v3 的 6 补丁（基于 `sched_ext/for-next` `31f4eeaf9b7b`，11 files +1276/-6）：

1. **`sched_ext: Add scx_bpf_sched_id() and scx_task_sched_id()`**：`scx_bpf_sched_id()` 保留为 kfunc（`KF_IMPLICIT_ARGS`）；`scx_task_sched_id(p)` 改为 `compat.bpf.h` 中的 CO-RE helper，仅在任务处于 INIT/READY/ENABLED 时读取 `p->scx.sched` 并返回拥有者 id，否则返回 0；无 `CONFIG_EXT_SUB_SCHED` 时 `p->scx.sched` 不被设置，直接返回 `scx_bpf_sched_id()`（root 唯一）；helper 内用 `bpf_rcu_read_lock()` 保护解引用以支持 sleepable 程序。`scx_set_task_state()` 改为单次 `WRITE_ONCE(p->scx.flags, ...)` 发布状态位，因为 helper 无锁读取状态。
2. **`selftests/sched_ext: Test scx_bpf_sched_id() and scx_task_sched_id()`**：partial-switch 调度器；probe() 与 struct_ops 关联，测试任务在切换 SCHED_EXT 前后都报告该调度器 id，卸载后两者读 0，第二个实例 id 更大。
3. **`sched_ext: Add p->scx.bpf_priv for O(1) task context lookup`**：`struct sched_ext_entity` 新增 `u64 bpf_priv`；内核在 `__scx_disable_and_exit_task()` 中 `scx_reset_task_fields()` 之后额外 `WRITE_ONCE(p->scx.bpf_priv, 0)`（不放 `scx_reset_task_fields()`，因为离开 ext class 时任务仍属该调度器，值要保留）。`scx_bpf_task_set_priv(p, priv)` 标为 `KF_IMPLICIT_ARGS | KF_RCU` 并同时加入 `scx_kfunc_ids_no_tracing`：从为 `@p` 调用的 op 中依赖其持有的 rq lock/pi_lock，无锁调用者则由 kfunc 取 `@p` 的锁，其他 op 返回 false，tracing 程序不能调用；在锁下重查所有者，写入用 `smp_wmb()` + `WRITE_ONCE()` 使无锁读者看到值所指向对象的初始化先于值发布。文档说明读者在持锁时比较 `scx_task_sched_id()` 与 `scx_bpf_sched_id()`，无锁时用 `scx_bpf_sched_id()` 打 tag。`compat.bpf.h` 提供 `scx_bpf_task_set_priv___new` wrapper 与 `scx_bpf_task_priv(p)`（`bpf_core_field_exists` 兼容旧内核返回 0）。
4. **`sched_ext: scx_qmap: Cache task_ctx in p->scx.bpf_priv`**：`qmap_enable()` 首次记录 `task_ctx_key`（高 32 位为 arena 指针上半部、bit 31 置位、低 31 位为 id），并把带 tag 的缓存值写入 `bpf_priv`；`lookup_task_ctx()` 一次 load + tag 比较，命中直接重建指针，否则回退 task storage；`qmap_exit_task()` 在释放 task_ctx 前用 `scx_bpf_task_set_priv(p, 0)` 清值；`qmap_dump_task()` 也改用 `lookup_task_ctx()`（回应 Tejun）。
5. **`selftests/sched_ext: Test p->scx.bpf_priv across class changes`**：逐步校验 `ops.enable()`/`ops.disable()`/`ops.exit_task()` 存储的值、fork 不继承、SCHED_OTHER 下值保留、卸载后被内核清零且写入失败，并校验各 op 计数与失败计数。
6. **`selftests/sched_ext: Test task field reset across sub-scheduler handoffs`**：root 与 sub-scheduler 双向 handoff；在接收者 `ops.init_task()` 中记录 `scx_task_sched_id()`（此时任务仍在旧调度器上）验证报告旧 id；root 的 `ops.exit_task()` 写 `bpf_priv`/`dsq_vtime` 后，接收者 `ops.enable()` 必须看到两个字段均为 0；仅统计测试自己的任务（PID namespace 内）并检查依赖写是否成功。

**作者在 scx 侧的使用**：该字段已用于 scx 共享 task data 库和 scx_lavd（`https://github.com/multics69/scx/tree/changwoo/taskc-caching`）。

## 版本演进与当前进展
*current_version: v3（2026-12-06，`<20261206053728.2026272-1-changwoo@igalia.com>`，6 补丁）*。

- v1（2026-12-01，5 补丁）：首发 `p->scx.bpf_data` + kfunc + selftest；Andrea 提出改名 bpf_priv、`ops.exit_task()` 重填泄漏、ENABLED 转移移入 `__scx_enable_task()` 三点（详见 <a class="article-ref" href="/lkm/2026/12/01/sched-20261201-010-sched-ext-add-p-scx-bpf-data-for-o-1-task-context-lookup.html">sched-20261201-010</a>）。
- v2（2026-12-03，8 补丁，`<20261203045618.982539-1-changwoo@igalia.com>`）：改名 `bpf_priv`/`scx_bpf_task_set_priv()`/`scx_bpf_task_priv()`；新增「Reset task fields after ops.exit_task()」修 `ops.exit_task()` 写值泄漏；新增「Mark a task enabled before ops.enable()」让 `set_priv()` 只接受 enabled 任务；新增 sub-scheduler handoff selftest。随后收到 Tejun（12-05）、Andrea（12-04）与 Sashiko 的 review。
- v3（2026-12-06，6 补丁）：落实全部 v2 意见——「Reset task fields after ops.exit_task()」已被合入为 `82cd5232be43` 并从系列移除；「Mark a task enabled before ops.enable()」按 Tejun 意见删除；生命周期改为「`ops.init_task()` 之后到 `ops.exit_task()` 之前」，`ops.exit_task()` 后内核清零；`scx_bpf_task_set_priv()` 改为在任务锁下检查所有权、按 `scx_bpf_cpuperf_set()` 风格可无锁调用、禁止 tracing 程序调用；写入用 `smp_wmb()` + `WRITE_ONCE()`；`scx_bpf_task_sched_id()` 替换为 CO-RE helper `scx_task_sched_id()`（返回 0 除非 INIT/READY/ENABLED，无 `CONFIG_EXT_SUB_SCHED` 返回 root id）；`scx_qmap` 在 `qmap_exit_task()` 清值、`qmap_dump_task()` 复用 `lookup_task_ctx()`、读取改用 `scx_bpf_task_priv()`；selftest 修正：probe 与 struct_ops 关联、用 SCHED_OTHER 替代 SCHED_FIFO、修复 skeleton 泄漏与 `SCX_EQ()` 双重求值、检查依赖 op 与写入确实执行、不支持 sub-scheduler 时 skip、仅统计测试任务并置于 PID namespace、`sub_handoff` 通过接收者 `ops.init_task()` 记录 `scx_task_sched_id()` 验证返回旧调度器 id。
- 今天（12-06）的 v2 评论回复与 v3 评审：Changwoo 逐条回复 Tejun 与 Andrea 的 v2 意见（`<12855448-ea4a-43d8-b653-b001c4d605e4@igalia.com>`、`<5eed9c65-ef2e-43d8-9c21-088e20a8c56d@igalia.com>`、`<0b34d5b7-356c-4877-918a-72edd270ec08@igalia.com>`、`<bbe94fcf-df94-433b-a1ab-fcabef627d19@igalia.com>`、`<2e52274d-a5cd-4bb9-847c-ca0236e592b6@igalia.com>`）；Andrea 对 v3 给出 2 条非阻塞意见与整系列 Reviewed-by（`<axUZhLr1U3X_tB5H@gpd4>`、`<axU-yNX826E2RNzX@gpd4>`、`<axU_jN4f4Ob8NVOt@gpd4>`）。

## Maintainer 意见与讨论焦点
- **Andrea Righi（sched_ext 维护者）**：
  - v1 评审（<a class="article-ref" href="/lkm/2026/12/01/sched-20261201-010-sched-ext-add-p-scx-bpf-data-for-o-1-task-context-lookup.html">sched-20261201-010</a>）：欢迎系列（「thanks for working at this! Then I can finally remove the ugly p->scx.dsq_vtime hack. :)」），提出改名 bpf_priv、`ops.exit_task()` 重填泄漏、ENABLED 转移移入 `__scx_enable_task()`；作者全部接受。
  - v2 评审（12-04，`<axJhXl4MIX8EGL8W@gpd4>` 被回复）：建议 `scx_bpf_task_sched_id()` 不要做 kfunc，改为 `compat.bpf.h` 的 CO-RE helper；作者 v3 采纳并保留 `scx_bpf_sched_id()` 为 kfunc（只有内核知道调用程序属于哪个调度器）。
  - v3 评审（今天）：
    1. 对 patch 3/6 指出：如 Sashiko 所报，32 位架构上 u64 的 store/load 不是 single-copy atomic，无锁读者可能看到撕裂值；arena 指针本来只存在于 32 位不支持的配置（arena 仅 `64BIT && MMU`），建议在 32 位把 `bpf_priv` 限制为 32 位值，并在 `scx_bpf_task_set_priv()` 加检查：`if (!IS_ENABLED(CONFIG_64BIT) && unlikely(upper_32_bits(priv))) { scx_error(sch, "bpf_priv 0x%llx exceeds 32 bits", priv); return false; }`。
    2. 对 patch 1/6 指出：Sashiko 关于 `scx_task_sched_id()` 的报告实践中基本无关——文档已说明结果仅在持 `@p` 的 rq lock 或 pi_lock 时稳定，无锁读者本应用 `scx_bpf_sched_id()` 给值打 tag；但 `!CONFIG_EXT_SUB_SCHED` 情形容易收口：把 `bpf_rcu_read_lock()` 上移包住状态检查，root disable 路径的 `synchronize_rcu()` 保证看到 active state 的读者不会看到下一个 root；`scx_punt_task()` 情形无法这样修（无 grace period），但无害（仅 punt 目标被误导且其已被绕过、正在消亡）。
    3. 总结：「I left a couple of comments, but none of them are blockers (same for the issues reported by sashiko I think), so for the whole series feel free to add my: Reviewed-by: Andrea Righi <arighi@nvidia.com>」。
- **Tejun Heo（sched_ext 维护者）**：v2 评审（通过 Changwoo 回复引用）：
  - 质疑 patch 2/8「Mark a task enabled before ops.enable()」：既然字段已在 `ops.exit_task()` 之后重置，`scx_task_on_sched()` 检查应已足够，无需关心任务是否 enabled；作者同意并在 v3 删除该补丁。
  - 指出 patch 5/8 的写可与任务迁移竞争、在清零之后落地并把值留给新调度器，sub-sched 可能借此让父调度器出错；建议像 `scx_bpf_cpuperf_set()` 一样在需要时取 rq lock；作者 v3 改为在任务锁下检查所有权，其他 op 失败、tracing 程序不可调用。
  - 指出 patch 3/8 在无 `CONFIG_EXT_SUB_SCHED` 时对已死/不在任何调度器上的任务也返回 root id；作者 v3 改为 CO-RE helper 并仅在 INIT/READY/ENABLED 返回非 0。
  - 转述一份 AI 生成的 qmap/selftest review（Tejun 声明未逐条核实、仅 7/8 失败已复现）：probe 未关联 struct_ops、无法区分两个 kfunc；`qmap_dump_task()` 未用 `bpf_priv`；`ops.enable()` 计数会被无关 SCHED_EXT 任务干扰；`set_priv()`/`dsq_vtime()` 返回值被丢弃；非初始 pid namespace 下 pid 比较不成立；作者逐条在 v3 修正。
- **Sashiko（自动 review bot）**：报告 32 位 u64 撕裂与 `scx_task_sched_id()` 状态检查竞态；Andrea 认为前者需处理、后者实践无关但可顺手收口。
- 未决点：32 位架构 `bpf_priv` 语义（限制 32 位并加检查，还是接受撕裂读）；`scx_task_sched_id()` 的 `bpf_rcu_read_lock()` 覆盖状态检查是否照 Andrea 建议调整；Tejun 尚未对 v3 明确 Ack。

## 合入评估
*likelihood=high*。v1→v3 的三轮 review 意见基本全部落实，设计已稳定：所有权与生命周期清晰、锁规则与既有 `scx_bpf_cpuperf_set()` 一致、selftest 覆盖 class 切换与 sub-scheduler handoff；Andrea Righi 已给整系列 Reviewed-by 并明确表示没有 blocker。*blocking_issues*：① 32 位架构上 `p->scx.bpf_priv` 的 u64 非原子读写（Andrea 建议限制为 32 位值并检查 `upper_32_bits()`，需作者在 v4/后续补丁落实或回应）；② `scx_task_sched_id()` 的 `bpf_rcu_read_lock()` 覆盖状态检查（可选改进）；③ Tejun Heo 尚未对 v3 明确表态/Ack。*next_action*：作者发 v4 或追加补丁处理 32 位问题；Tejun 复核后即可进入 sched_ext/for-next。

## 效果评估
承 <a class="article-ref" href="/lkm/2026/12/01/sched-20261201-010-sched-ext-add-p-scx-bpf-data-for-o-1-task-context-lookup.html">sched-20261201-010</a>，作者给出基准（2-socket AMD EPYC 9R45，192 CPUs，SMT off，7.4-rc4 + 本系列；对比 scx 侧分支有无）：

- sysbench OLTP 对 MariaDB、固定请求率为饱和吞吐的 60%：`bpf_stats` 显示 `ops.select_cpu()` 每次调用便宜 9%、`ops.running()` 每次调用便宜 12%；scx_lavd 的 BPF 程序占用总 CPU 时间少 6%。
- 其它 workload：MariaDB（固定 80%、每 CPU 一个闭环连接）、memcached under memtier、schbench、stress-ng futex/fork/exec、kernel builds、rt-app 均未变差；stress-ng futex 吞吐改善 10%、memtier p99 延迟改善 12%。

v3 cover 原样重复上述数据，未新增 benchmark；Andrea 的 v3 评审为代码与并发语义审查（指出 32 位撕裂风险），无新的性能数据。作者回复中给出的 `smp_wmb()` + `WRITE_ONCE()` 属于并发正确性论证，不是量化效果。

## 我可以参与的点
- **testing**：在 32 位架构（或 `COMPILE_TEST`/QEMU 32 位）编译并运行 `task_bpf_priv` selftest，验证 Andrea 建议的 `upper_32_bits()` 限制是否覆盖所有 arena 指针被截断的场景；并在 virtme-ng/QEMU 上跑 `sched_id`、`task_bpf_priv`、`sub_handoff` 三个新 selftest，检查 sub-scheduler 双向 handoff 的字段清零与计数断言。
- **review**：重点审 `scx_bpf_task_set_priv()` 的锁获取路径（无锁调用时取 pi_lock/rq lock 与调用点持锁是否存在死锁）、`scx_task_sched_id()` 中 `bpf_rcu_read_lock()` 覆盖状态检查的改法，以及 `NO_TRACING` kfunc 集合对 tracing 程序的实际限制。
- **extend**：基于 `p->scx.bpf_priv` 把 scx 侧共享 task data 库/lavd 的缓存方式推广到更多调度器，或复查 arena tag 方案在 32 位/多指针高 32 位不一致时的边界。
- **discussion**：在邮件列表回应 Andrea 的 32 位方案取舍（强制 32 位值 vs. 文档化 64 位仅限 64 位架构），帮助形成共识。

## 参考链接
- v3 cover: https://lore.kernel.org/all/20261206053728.2026272-1-changwoo@igalia.com/
- v3 1/6（sched_id/helper）: https://lore.kernel.org/all/20261206053728.2026272-2-changwoo@igalia.com/
- v3 2/6（sched_id selftest）: https://lore.kernel.org/all/20261206053728.2026272-3-changwoo@igalia.com/
- v3 3/6（bpf_priv）: https://lore.kernel.org/all/20261206053728.2026272-4-changwoo@igalia.com/
- v3 4/6（scx_qmap）: https://lore.kernel.org/all/20261206053728.2026272-5-changwoo@igalia.com/
- v3 5/6（task_bpf_priv selftest）: https://lore.kernel.org/all/20261206053728.2026272-6-changwoo@igalia.com/
- v3 6/6（sub_handoff selftest）: https://lore.kernel.org/all/20261206053728.2026272-7-changwoo@igalia.com/
- v2 cover（作者 cover 中给出）: https://lore.kernel.org/r/20261203045618.982539-1-changwoo@igalia.com
- v1 cover（作者 cover 中给出）: https://lore.kernel.org/r/20261201054850.780664-1-changwoo@igalia.com
- Andrea Righi v3 评审（patch 3/6，32 位问题）: https://lore.kernel.org/all/axUZhLr1U3X_tB5H@gpd4/
- Andrea Righi v3 评审（patch 1/6）: https://lore.kernel.org/all/axU-yNX826E2RNzX@gpd4/
- Andrea Righi v3 整系列 Reviewed-by: https://lore.kernel.org/all/axU_jN4f4Ob8NVOt@gpd4/
- Andrea Righi v2 评审（compat helper 建议）: https://lore.kernel.org/all/axJhXl4MIX8EGL8W@gpd4/
- Tejun Heo v2 评审（patch 3/8）: https://lore.kernel.org/all/19cdfb6abd7a81ad42e57cdff168db38@kernel.org/
- Tejun Heo v2 评审（patch 5/8）: https://lore.kernel.org/all/03643694988c245d0cf8da3f7ee61680@kernel.org/
- Tejun Heo v2 评审（patch 2/8）: https://lore.kernel.org/all/6e38c0f79c19c05a2821c4b609fbe4ac@kernel.org/
- Tejun Heo v2 评审（cover/qmap/selftest）: https://lore.kernel.org/all/fb2d2c90159dd35e8795219a60142f41@kernel.org/
- Changwoo Min 回复 Tejun（drop patch 2）: https://lore.kernel.org/all/12855448-ea4a-43d8-b653-b001c4d605e4@igalia.com/
- Changwoo Min 回复 Tejun（锁与发布语义）: https://lore.kernel.org/all/5eed9c65-ef2e-43d8-9c21-088e20a8c56d@igalia.com/
- Changwoo Min 回复 Tejun（CONFIG_EXT_SUB_SCHED）: https://lore.kernel.org/all/0b34d5b7-356c-4877-918a-72edd270ec08@igalia.com/
- Changwoo Min 回复 Andrea（CO-RE helper）: https://lore.kernel.org/all/bbe94fcf-df94-433b-a1ab-fcabef627d19@igalia.com/
- Changwoo Min 回复 Tejun（AI review 逐条）: https://lore.kernel.org/all/2e52274d-a5cd-4bb9-847c-ca0236e592b6@igalia.com/
- tip-bot commit: 未获取到
- stable backport: 未获取到
