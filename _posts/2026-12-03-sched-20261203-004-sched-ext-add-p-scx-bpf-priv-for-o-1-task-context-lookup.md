---
id: sched-20261203-004
date: '2026-12-03'
subject: 'sched_ext: Add p->scx.bpf_priv for O(1) task context lookup'
subsystem: sched
type: feature
status: under_review
severity: none
thread_root_msgid: <20261203045618.982539-1-changwoo@igalia.com>
lore_url: https://lore.kernel.org/all/20261203045618.982539-1-changwoo@igalia.com/
authors:
- Changwoo Min
maintainers_involved:
- Andrea Righi
current_version: v2
patch_series:
- version: v1
  msgid: <20261201054850.780664-1-changwoo@igalia.com>
  date: '2026-12-01'
  summary: 5 补丁：新增 scx_bpf_sched_id()/task_sched_id() 与 p->scx.bpf_data/scx_bpf_task_set_data()，转换
    scx_qmap 并加两个 selftest
  review_outcome: Andrea 提出改名 bpf_priv、ops.exit_task() 重填泄漏、ENABLED 转移移入 __scx_enable_task()；作者全部接受，v2
    待发
- version: v2
  msgid: <20261203045618.982539-1-changwoo@igalia.com>
  date: '2026-12-03'
  summary: 8 补丁（+944/-8）：改名 bpf_priv/set_priv/priv；新增 patch 1 把字段重置移到 ops.exit_task()
    之后、patch 2 在 ops.enable() 前标 ENABLED、patch 8 sub_handoff selftest
  review_outcome: 落实 Andrea 全部意见；本日缓存未见新 review 回复
upstream_commit: null
fixes_commit: 5771e79e461e
merged_branch: null
merge_assessment:
  likelihood: high
  blocking_issues:
  - v2 尚未收到 Andrea/Tejun 的 review 回复
  - 新 patch 1 对 dsq_vtime/slice 等字段语义影响待确认
  - 外部/ tracing 写入 bpf_priv 可与离开竞合并存活过清零的语义待确认
  next_action: Andrea Righi 与 Tejun Heo 复审 v2（重点 patch 1/2 与 sub_handoff selftest）；确认后由
    sched_ext 树收取
contribution_opportunities:
- kind: review
  description: 审阅 v2 patch 1/2 对 dsq_vtime/slice/re-enqueue 计数语义与 ops.init_task 预置值的影响
- kind: testing
  description: 运行 sched_id/task_bpf_priv/sub_handoff selftest（CONFIG_EXT_SUB_SCHED=y/n）并复现作者
    benchmark 数据
- kind: extend
  description: 基于 bpf_priv 扩展 scx 调度器减少 task storage 查找，并检查 arena tag 与 compat wrapper
    边界
generated_at: '2026-12-03T23:59:00+08:00'
source_email_count: 9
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
- sched-20261203（今天）：**v2 发出（8 补丁，+944/-8，基于 sched_ext/for-next `05fb9c3599fa`）**。按 Andrea Righi 的 v1 评审全部落实：字段与 kfunc 改名为 `p->scx.bpf_priv` / `scx_bpf_task_set_priv()` / compat reader `scx_bpf_task_priv()`；新增 patch 1（把任务字段重置移到 `ops.exit_task()` 之后，修 `ops.exit_task()` 写入的值经 sub-scheduler handoff 泄漏给下一个调度器，同时修 `dsq_vtime`）；新增 patch 2（在 `ops.enable()` 前标记任务为 ENABLED，`scx_bpf_task_set_priv()` 仅接受 enabled 任务，取消 v1 对 `ops.enable()` 的例外）；新增 patch 8 selftest 覆盖 sub-scheduler handoff 与 `ops.exit_task()` 写入失败。性能数据沿用 v1 测试（192-CPU 双路 AMD EPYC 9R45，7.4-rc4）：sysbench OLTP/MariaDB 下 `ops.select_cpu()` 便宜 9%、`ops.running()` 便宜 12%、scx_lavd BPF 程序 CPU 占用少 6%，stress-ng futex 吞吐 +10%、memtier p99 延迟 +12%，其它 workload 无变差。本日缓存未见新的 review 回复。

## 背景与问题

（承接 <a class="article-ref" href="/lkm/2026/12/01/sched-20261201-010-sched-ext-add-p-scx-bpf-data-for-o-1-task-context-lookup.html">sched-20261201-010</a>）BPF 调度器把每任务上下文放在 task local storage，或放在通过它可达的 arena 分配中，并在几乎每个回调里查找。每次查找都是一次 `bpf_task_storage_get()` 调用，成为高频回调的开销。与此同时：

- 任意 BPF 程序（包括 tracing 程序）若想读取当前任务的调度器私有上下文，也需要先查询 task storage。
- 在 sub-scheduler（层级调度）场景下，一个调度器经 waker、tracing 程序或迭代触及的任务可能属于另一个调度器；某调度器存进任务的值对其它调度器没有意义，需要区分「谁的」值。
- 现有的 `p->scx.dsq_vtime` 等字段被某些调度器当私有 hack 使用（Andrea 提到「Then I can finally remove the ugly p->scx.dsq_vtime hack」）。

v2 在 v1 基础上进一步处理两个隐患：① v1 的 `scx_reset_task_fields()` 在 `ops.disable()` 与 `ops.exit_task()` 之前调用，而 `ops.exit_task()` 运行时任务仍属该调度器且仍为 ENABLED，`scx_bpf_task_set_dsq_vtime()` 等写入会存活过重置；在 sub-scheduler handoff 时，下一个调度器的 `ops.enable()` 会读到上一个调度器留下的值（`dsq_vtime` 今天就存在该问题）。② v1 中 `scx_bpf_task_set_data()` 在 `ops.enable()` 期间需要特判 `SCX_TASK_READY`，因为 ENABLED 状态在 `ops.enable()` 返回后才设置；把状态转移前移可以取消该例外并让语义更干净。

## 技术方案

（承接 <a class="article-ref" href="/lkm/2026/12/01/sched-20261201-010-sched-ext-add-p-scx-bpf-data-for-o-1-task-context-lookup.html">sched-20261201-010</a> 的 v1 方案）v1 共 5 补丁（基于 `sched_ext/for-next`，`7c9543b954aa`）：

- **1/5 `scx_bpf_sched_id()` / `scx_bpf_task_sched_id()`**：每个 `scx_sched` 已有从 1 开始单调递增且永不复用的 id；新增两个 kfunc（无则返回 0，任意上下文可调），`compat.bpf.h` 提供 `___new` 弱符号 + `bpf_ksym_exists()` 兼容 wrapper（旧内核返回 0）。
- **2/5 selftest `sched_id`**：加载 partial-switch 调度器，验证任务 owner id 等于调度器 id、卸载后读 0、第二实例 id 更大。
- **3/5 `p->scx.bpf_data` 与 `scx_bpf_task_set_data()`**：opaque u64，值在 `@p` 于设置它的调度器上 enabled 期间有效；`scx_reset_task_fields()` 在 `ops.disable()` 后清零；写入遵循 `scx_bpf_task_set_dsq_vtime()` 规则（接受任意调用者、拒绝不在调用调度器上的、或未 enabled 且非 `ops.enable()` 正在 enable 的任务）；同步竞争写由 BPF 调度器负责；`compat.bpf.h` 提供 `___new` wrapper 与 `scx_bpf_task_data(p)`。
- **4/5 `scx_qmap` 示例**：`qmap_enable()` 把 task_ctx 的 arena 指针缓存进该字段，`lookup_task_ctx()` 单次 load 取回、取不到回退 task storage；因 qmap 也会看到 sub-sched 的任务，缓存值高 32 位用 `scx_bpf_sched_id()` 打 tag（bit 31 置位使整体成为无效用户态地址作 foolproofing），低 32 位存指针低部；id 永不复用故其它调度器（含已卸载）的值永不匹配。
- **5/5 selftest `task_bpf_data`**：在 SCHED_EXT / SCHED_FIFO / SCHED_EXT 切换、卸载、fork 场景验证值的存在、清零与写入失败。

**v2 的 8 补丁（今天）**：

- **patch 1 `sched_ext: Reset task fields after ops.exit_task()`**：`__scx_disable_and_exit_task()` 把 `scx_reset_task_fields()` 从 `ops.disable()` 前移到 `ops.exit_task()` 之后，注释「after ops.disable() and ops.exit_task() have seen the final values. ops.exit_task() can still write them while @p is on @sch.」；`Fixes: 5771e79e461e`，`Reported-by: Andrea Righi`，带 Andrea 的复现 Link。修复 sub-scheduler handoff 时 `dsq_vtime`（以及新字段 `bpf_priv`、slice）经 `ops.exit_task()` 写入后泄漏给下一个调度器。
- **patch 2 `sched_ext: Mark a task enabled before ops.enable()`**：`scx_enable_task()` 把 `scx_set_task_state(p, SCX_TASK_ENABLED)` 移到 `__scx_enable_task()` 之前、`ops.enable()` 之前；理由：`ops.enable()` 不会失败，任务不会在未 enable 时被标 ENABLED；`set_cpus_allowed_scx()` 与 `reweight_task_scx()` 的 ENABLED 检查都在 ops.enable() 同样持有的 rq lock 下，看不到提前的转移；`Suggested-by: Andrea Righi`。由此 `scx_bpf_task_set_priv()` 简化为只接受 enabled 任务。
- **patch 3 `scx_bpf_sched_id()` / `scx_bpf_task_sched_id()`**：沿用 v1，`scx_bpf_sched_id()` 在 `guard(rcu)` 下取 `scx_prog_sched(aux)->id`；`scx_bpf_task_sched_id()` 返回拥有任务的调度器 id（无 rq lock 时读后任务可能迁移）。
- **patch 4 selftest `sched_id`**：同 v1。
- **patch 5 `p->scx.bpf_priv` 与 `scx_bpf_task_set_priv()`**：在 `struct sched_ext_entity` 新增 `u64 bpf_priv`（内核绝不 dereference）；`scx_reset_task_fields()` 清零它；`scx_bpf_task_set_priv()` 接受任意调用者、拒绝不在调用调度器上的任务、并拒绝未 enabled 的任务（取消 v1 的 `ops.enable()` 例外）；文档说明非自身 ops 的写入可与离开竞合并存活过清零，同步由调度器负责；`compat.bpf.h` 提供 `scx_bpf_task_set_priv___new` 与 `scx_bpf_task_priv(p)`。
- **patch 6 `scx_qmap` 示例**：缓存 task_ctx 进 `p->scx.bpf_priv`，tag 方案同 v1（高 32 位 id + bit 31 置位、低 32 位指针低部、由 arena 共享高 32 位重建指针）。
- **patch 7 selftest `task_bpf_priv`**：partial-switch 调度器在 `ops.enable()` 设置值，任务经 SCHED_EXT → SCHED_FIFO → SCHED_EXT 后卸载；每步由 syscall 程序无 rq lock 读取并再次写入：在 SCHED_EXT 上必须可读可写，否则必须清零且写入失败；在 SCHED_EXT 上 fork 的子任务也必须由 `ops.enable()` 看到清零。
- **patch 8 selftest `sub_handoff`**：同一调度器以 root 与 cgroup sub-scheduler 两次加载，任务在 attach/detach 时往返；两个调度器在 `ops.enable()` 设 `bpf_priv`、在 `ops.exit_task()` 尝试设 `bpf_priv` 与 `dsq_vtime`；要求 `ops.exit_task()` 设 `bpf_priv` 必须失败，且每个 `ops.enable()` 都看到两字段已清零；无 `CONFIG_EXT_SUB_SCHED` 时跳过。

**v2 ChangeLog（cover，v1 → v2）**：按 Andrea 意见改名（`bpf_data`→`bpf_priv`、`set_data`→`set_priv`、compat reader `task_data`→`task_priv`）；新增 patch 1 将字段重置移到 `ops.exit_task()` 之后；新增 patch 2 在 `ops.enable()` 前标记 ENABLED 并让 `scx_bpf_task_set_priv()` 只接受 enabled 任务（去掉 v1 对 `ops.enable()` 的例外）；新增 patch 8 sub-scheduler handoff selftest。

## 版本演进与当前进展

*current_version: v2（2026-12-03，`<20261203045618.982539-1-changwoo@igalia.com>`，8 补丁）*。

- 2026-12-01：v1（5 补丁，`<20261201054850.780664-1-changwoo@igalia.com>`）发出，附 scx_lavd/共享库分支与 benchmark；Andrea Righi 评审提出 3 点（改名 bpf_priv；`ops.exit_task()` 可重填导致 sub-sched handoff 泄漏；ENABLED 转移移到 `__scx_enable_task()`），作者全部接受（<a class="article-ref" href="/lkm/2026/12/01/sched-20261201-010-sched-ext-add-p-scx-bpf-data-for-o-1-task-context-lookup.html">sched-20261201-010</a>）。
- 2026-12-03（今天）：v2（8 补丁）发出：新增 patch 1（重置移到 `ops.exit_task()` 后，`Fixes: 5771e79e461e`、`Reported-by: Andrea Righi`）与 patch 2（ENABLED 状态前移，`Suggested-by: Andrea Righi`），改名完成，`scx_bpf_task_set_priv()` 只接受 enabled 任务，新增 `sub_handoff` selftest；本日缓存未见新的 review 回复。

## Maintainer 意见与讨论焦点

- **Andrea Righi（sched_ext 维护者，前日发言）**：欢迎该系列（「thanks for working at this! Then I can finally remove the ugly p->scx.dsq_vtime hack. :)」）；提出三点修改：命名改为 `bpf_priv`/`set_priv`/`priv`；指出 `ops.exit_task()` 可在清零后重新写入导致 sub-scheduler handoff 旧值泄漏（已复现）；建议把 ENABLED 转移放入 `__scx_enable_task()` 并简化检查（已用 virtme-ng 验证）。v2 已全部落实。今日缓存中 Andrea 尚未对 v2 回复。
- **Changwoo Min（作者）**：v2 cover 逐条标注 ChangeLog 与 `Reported-by`/`Suggested-by: Andrea Righi`；说明该字段已在 scx 共享 task data 库与 scx_lavd 中使用，并保留实验分支链接。
- **Tejun Heo**：当日缓存未见其表态。
- 未决点：v2 新 patch 1/2 与 `sub_handoff` selftest 待 Andrea/Tejun 复核；命名与 compat wrapper 策略、tracing 程序任意读取 `bpf_priv` 的语义、`ops.exit_task()` 之外写入（如 timer/tracing）的竞态责任划分仍有待确认；无原则分歧、无 NAK。

## 合入评估

*likelihood=high*。方向与设计已获维护者 Andrea Righi 明确认可（并亲自复现/验证修改方案），v2 已把其 3 点要求全部落地，新增的 patch 1/2 直接消除 v1 的 handoff 泄漏与状态机例外，并有 `sched_id`/`task_bpf_priv`/`sub_handoff` 三个 selftest 覆盖；性能数据完整（192-CPU EPYC 上真实 workload 改善、其它 workload 无变差）。剩余仅需 Andrea/Tejun 对 v2 的复核以及可能的 API 细节讨论。

*blocking_issues*：
- v2 尚未收到 Andrea/Tejun 的 review 回复；
- 新 patch 1（`ops.exit_task()` 后重置）对 `dsq_vtime`/slice 等其它字段的语义影响需评审确认；
- tracing/外部程序写入 `bpf_priv` 可与离开竞合并存活过清零，该已知语义需 BPF 调度器侧配合同步（文档已说明，但是否足够待确认）。

*next_action*：Andrea Righi 与 Tejun Heo 复审 v2（重点 patch 1/2 与 `sub_handoff` selftest）；确认无异议后由 sched_ext 树收取。

## 效果评估

作者给出基准（2-socket AMD EPYC 9R45，192 CPUs，SMT off，7.4-rc4 + 本系列；对比 scx 侧分支有无；v2 cover 沿用 v1 测试数据）：

- sysbench OLTP 对 MariaDB、固定请求率为饱和吞吐的 60%：`bpf_stats` 显示 `ops.select_cpu()` 每次调用便宜 9%、`ops.running()` 每次调用便宜 12%；scx_lavd 的 BPF 程序占用总 CPU 时间少 6%。
- 其它 workload：MariaDB（固定 80%、每 CPU 一个闭环连接）、memcached under memtier、schbench、stress-ng futex/fork/exec、kernel builds、rt-app 均未变差；stress-ng futex 吞吐改善 10%、memtier p99 延迟改善 12%。
- 正确性方面：Andrea Righi 在 v1 阶段用 virtme-ng 复现了 `ops.exit_task()` 重填导致 sub-sched handoff 读到旧值的问题，并验证 ENABLED 状态前移改法修复该问题；v2 新增的 `sub_handoff`/`task_bpf_priv`/`sched_id` selftest 覆盖这些路径，但本日缓存未给出 v2 测试运行结果（除补丁正文描述外）。未见性能回退数据。

## 我可以参与的点

- **review**：审阅 v2 patch 1/2（`ops.exit_task()` 后重置、ENABLED 前移）是否影响 `dsq_vtime`/slice/re-enqueue 计数等其它字段的语义，以及 `scx_bpf_task_set_priv()` 只接受 enabled 任务对现有 BPF 调度器（如在 `ops.init_task()` 预置值）的影响。
- **testing**：在 virtme-ng/QEMU 上运行 `sched_id`、`task_bpf_priv`、`sub_handoff` 三个 selftest（含 `CONFIG_EXT_SUB_SCHED=y/n`），验证 handoff 时 `ops.exit_task()` 写入失败与字段清零，并在更多 workload 上复现作者的 9%/12%/6%/10%/12% 数据。
- **extend**：基于该字段继续扩展 scx 调度器（lavd/shared task data）以减少 task storage 查找；检查 arena 指针 tag 方案在 32/64 位地址、arena 多指针高 32 位不一致及 bit 31 边界下的正确性，并评估 compat wrapper（`bpf_core_field_exists()`）在老内核上的退化行为。

## 参考链接

- v2 cover（含 ChangeLog 与数据）: https://lore.kernel.org/all/20261203045618.982539-1-changwoo@igalia.com/
- v2 patch 1（Reset task fields after ops.exit_task，修 sub-sched handoff 泄漏）: https://lore.kernel.org/all/20261203045618.982539-2-changwoo@igalia.com/
- v2 patch 2（Mark a task enabled before ops.enable）: https://lore.kernel.org/all/20261203045618.982539-3-changwoo@igalia.com/
- v2 patch 3（sched_id kfuncs）: https://lore.kernel.org/all/20261203045618.982539-4-changwoo@igalia.com/
- v2 patch 5（bpf_priv）: https://lore.kernel.org/all/20261203045618.982539-6-changwoo@igalia.com/
- v2 patch 6（scx_qmap 示例）: https://lore.kernel.org/all/20261203045618.982539-7-changwoo@igalia.com/
- v2 patch 8（sub_handoff selftest）: https://lore.kernel.org/all/20261203045618.982539-9-changwoo@igalia.com/
- v1 cover: https://lore.kernel.org/all/20261201054850.780664-1-changwoo@igalia.com/
- Andrea Righi v1 评审: https://lore.kernel.org/all/aw57uMvkiKrLBBBI@gpd4/
- Changwoo Min v1 回复（接受修改）: https://lore.kernel.org/all/915123d2-d173-4a1a-974e-7474ef523203@igalia.com/
- v1 patch 1（重置字段缺陷报告）: https://lore.kernel.org/all/20261203045618.982539-2-changwoo@igalia.com/
