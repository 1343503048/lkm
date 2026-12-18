---
id: sched-20261205-004
date: '2026-12-05'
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
- Tejun Heo
- Andrea Righi
current_version: v2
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
  summary: 8 补丁：改名 bpf_priv/set_priv/priv，新增 patch 1 重置移到 ops.exit_task() 后、patch
    2 enabled 提前到 ops.enable() 前、patch 8 sub_handoff selftest
  review_outcome: Tejun 合入 patch 1/8（Andrea R-b）；质疑 patch 2/3/5；转贴 Claude review 指出
    4/6/7/8 selftest 问题（7/8 已复现）
upstream_commit: null
fixes_commit: null
merged_branch: null
merge_assessment:
  likelihood: medium
  blocking_issues:
  - patch 2/8 的 enabled 检查可能多余，需回应 Tejun 是否简化为 scx_task_on_sched()
  - patch 3/8 无 CONFIG_EXT_SUB_SCHED 时对 dead task 也返回 root id，语义待修正
  - patch 5/8 与 sub-sched 任务迁移并发写泄漏，需按 scx_bpf_cpuperf_set() 风格加锁
  - selftest 4/6/7/8 多项缺陷（pid namespace、nr_enable 计数、丢弃返回值、注释与调用者不符）
  - 仅 patch 1/8 合入 for-7.4-fixes，2-8 尚未合入
  next_action: Changwoo 回复 Tejun 三点并发出 v3 修复 selftest 与并发写锁定；Tejun/Andrea 复审后收取余下补丁
contribution_opportunities:
- kind: review
  description: 分析 patch 5/8 sub-sched 并发写窗口与 scx_bpf_cpuperf_set() 加锁风格是否闭合，以及 patch
    3/8 dead task 返回 root id 的修正
- kind: testing
  description: 在 virtme-ng/QEMU 运行 sched_id/task_bpf_priv/sub_handoff，复现 7/8 nr_enable
    失败并覆盖非初始 pid namespace
- kind: extend
  description: 修正 4/6/7/8 selftest（sub-scheduler 区分 task_sched_id、检查返回值、对齐真实调用者）并扩展
    bpf_priv 使用场景
generated_at: '2026-12-05T23:59:00+08:00'
source_email_count: 5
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
- <a class="article-ref" href="/lkm/2026/12/05/sched-20261205-004-sched-ext-add-p-scx-bpf-priv-for-o-1-task-context-lookup.html">sched-20261205-004</a>（今天）：**v2 已发出（8 补丁）**，落实 Andrea 的全部意见：改名 `p->scx.bpf_priv`/`scx_bpf_task_set_priv()`/`scx_bpf_task_priv()`；新增 patch 1 把 task 字段重置移到 `ops.exit_task()` 之后；新增 patch 2 把任务 marked enabled 提前到 `ops.enable()` 之前；新增 patch 8 `sub_handoff` selftest。**Tejun Heo 今日逐补丁 review**：**patch 1 已合入 `sched_ext/for-7.4-fixes`（带 Andrea 的 Reviewed-by）**；对 patch 2 质疑 enabled 检查是否仍必要、对 patch 3 指出无 `CONFIG_EXT_SUB_SCHED` 时对 dead task 也会返回 root id、对 patch 5 指出 sub-sched 并发写可跨 scheduler 泄漏并建议参考 `scx_bpf_cpuperf_set()` 加锁风格；另转贴一份 Claude 生成的 4/6/7/8 review（未核实，指出 selftest 多处缺陷，其中 7/8 的失败已被复现）。

## 背景与问题

（承接 <a class="article-ref" href="/lkm/2026/12/01/sched-20261201-010-sched-ext-add-p-scx-bpf-data-for-o-1-task-context-lookup.html">sched-20261201-010</a>）BPF 调度器把每任务上下文放在 task local storage，或放在通过它可达的 arena 分配中，并在几乎每个回调里查找。每次查找都是一次 `bpf_task_storage_get()` 调用，成为高频回调的开销。与此同时：

- 任意 BPF 程序（包括 tracing 程序）若想读取当前任务的调度器私有上下文，也需要先查询 task storage。
- 在 sub-scheduler（层级调度）场景下，一个调度器经 waker、tracing 程序或迭代触及的任务可能属于另一个调度器；某调度器存进任务的值对其它调度器没有意义，需要区分「谁的」值。
- 现有的 `p->scx.dsq_vtime` 等字段被某些调度器当私有 hack 使用（Andrea 提到「Then I can finally remove the ugly p->scx.dsq_vtime hack」）。

v2 继续沿用同一动机与 benchmark（v1 数据，见「效果评估」）。v1 评审暴露的两个语义问题在 v2 通过新增 patch 1/2 处理：`ops.exit_task()` 在内核清零之后可以再次写该字段，导致 sub-scheduler handoff 时旧调度器的值泄漏给新调度器（Andrea 复现）；以及任务状态检查需要与 `ops.enable()` 的 ENABLED 状态转移配合。

## 技术方案

（承接 <a class="article-ref" href="/lkm/2026/12/01/sched-20261201-010-sched-ext-add-p-scx-bpf-data-for-o-1-task-context-lookup.html">sched-20261201-010</a> 的 v1 方案）v1 为 5 补丁：`scx_bpf_sched_id()`/`scx_bpf_task_sched_id()` 与对应 selftest、`p->scx.bpf_data` + `scx_bpf_task_set_data()`（配 `compat.bpf.h` wrapper `scx_bpf_task_data(p)`）、`scx_qmap` 示例（用 `scx_bpf_sched_id()` 给 arena 指针打 tag，高 32 位放指针高位、bit 31 置位防伪造用户态地址、低 31 位放 id / 指针低位）、以及跨 class changes 的 selftest。

v2（8 补丁，基于 `sched_ext/for-next` `05fb9c3599fa`，11 文件 +944/-8）相对 v1 的改动（cover「ChangeLog v1 -> v2」）：

- **改名**：`p->scx.bpf_data` → `p->scx.bpf_priv`，`scx_bpf_task_set_data()` → `scx_bpf_task_set_priv()`，compat reader `scx_bpf_task_data()` → `scx_bpf_task_priv()`（Andrea）。
- **patch 1/8 `sched_ext: Reset task fields after ops.exit_task()`**（新补丁）：把 `scx_reset_task_fields()` 移到 `ops.exit_task()` 之后执行，使 `ops.exit_task()` 写入的值不会在 sub-scheduler handoff 时到达下一个 scheduler；该补丁同时修复了当前 `dsq_vtime` 的同类漏洞。
- **patch 2/8 `sched_ext: Mark a task enabled before ops.enable()`**（新补丁，Andrea 建议）：在 `__scx_enable_task()` 内、`ops.enable()` 之前完成 ENABLED 状态转移，从而 `scx_bpf_task_set_priv()` 只接受 enabled 的任务（删掉 v1 对 `ops.enable()` 的特例）。
- **patch 3/8**：`scx_bpf_sched_id()` 与 `scx_bpf_task_sched_id()`；**patch 4/8** 是其 selftest。
- **patch 5/8**：`p->scx.bpf_priv` 与 `scx_bpf_task_set_priv()`（含 `include/linux/sched/ext.h` 字段注释、`scx_reset_task_fields()` 清零、`compat.bpf.h` compat wrapper）。值在 @p 于所属调度器 enabled 期间有效，离开 ext 类/移动到另一 sub-scheduler/退出时清零；`ops.enable()` 在任务回来时重跑。
- **patch 6/8**：`scx_qmap` 在 `qmap_enable()` 缓存 task_ctx 到 `p->scx.bpf_priv`，`lookup_task_ctx()` 一次 load 读取并保持 task storage 回退，缓存值用 `scx_bpf_sched_id()` 打 tag。
- **patch 7/8**：`task_bpf_priv` selftest（SCHED_EXT → SCHED_FIFO → SCHED_EXT 后卸载，每步由 syscall program 无 rq lock 读/写，并测 fork 子任务）。
- **patch 8/8**：`sub_handoff` selftest（新增，覆盖 sub-scheduler handoff 时 task 字段被重置）。

## 版本演进与当前进展

*current_version: v2（2026-12-03，`<20261203045618.982539-1-changwoo@igalia.com>`，8 补丁）*。

- **v1**（2026-12-01，`<20261201054850.780664-1-changwoo@igalia.com>`，5 补丁）：发出；Andrea 提出改名、`ops.exit_task()` 重填泄漏、ENABLED 转移移入 `__scx_enable_task()` 三点，作者全部接受（详见 <a class="article-ref" href="/lkm/2026/12/01/sched-20261201-010-sched-ext-add-p-scx-bpf-data-for-o-1-task-context-lookup.html">sched-20261201-010</a>）。
- **v2**（2026-12-03）：8 补丁发出，落实 v1 全部评审意见并新增 patch 1/2/8；附与 v1 相同的 benchmark 与 `sched_ext/for-next` 基线；作者提醒 Andrea Righi 的在途 `switching_to()` 系列会影响状态检查上下文。
- **2026-12-05（今天）**：Tejun 逐封回复——**patch 1/8 已合入 `sched_ext/for-7.4-fixes`**（追加 `Reviewed-by: Andrea Righi <arighi@nvidia.com>`）；对 patch 2/8、3/8、5/8 提出疑问/问题；对 4/6/7/8 转贴 Claude 生成的 review 清单。作者尚未在缓存中回复，v3 未发出。

## Maintainer 意见与讨论焦点

- **Tejun Heo（sched_ext 维护者）**：
  - **patch 1/8**：合入 for-7.4-fixes，并加 Andrea 的 `Reviewed-by`。
  - **patch 2/8**：质疑 `scx_bpf_task_set_priv()` 为何要检查任务是否 enabled——既然字段已在 `ops.exit_task()` 之后重置，`scx_task_on_sched()` 测试应当足够；只要任务归该 scheduler 所有就允许写，这样就不需要这个改动。
  - **patch 3/8**：指出没有 `CONFIG_EXT_SUB_SCHED` 时 `scx_task_sched_rcu()` 无论 @p 是什么都返回 `scx_root`，因此对不在任何 scheduler 上的任务（例如已死任务）也会返回 root 的 id。
  - **patch 5/8**：指出与 sub-sched 配合有问题——写操作与 @p 迁移到另一个 scheduler 竞争时，写入可落在清零之后，把值留在新 scheduler 拥有的任务上，对方会当作自己的值处理，导致 sub-sched 能让 parent 出错；建议 `scx_bpf_task_set_priv()` 参考可带/不带 rq lock 调用的 `scx_bpf_cpuperf_set()` 风格按需取锁。
  - **0/8 附带 Claude 生成的 review（Tejun 声明完全 AI 生成、未核实）**：4/8 `probe()` 是 syscall program，不与 struct_ops 关联，只能走 unassociated fallback；且加载期间所有任务都在 root 上，`task_sched_id == sched_id` 恒成立，无法区分两个 kfunc，需 sub-scheduler 才能测出来。6/8 注释称 tag 在 `qmap_dump_task()` 有用，但该函数直接读 task storage 从不读 `bpf_priv`，真正可能拿到别的 scheduler 任务的调用者是 `qmap_core_sched_before()`。7/8 `ops.enable()` 统计所有任务，attach 时若有无关 SCHED_EXT 任务存活测试会失败（`Expected skel->bss->nr_enable == 3 (4 == 3)`），`sub_handoff` 按目标 pid 过滤且 setup 相同。8/8 丢弃 `scx_bpf_task_set_priv()`（`ops.enable()` 中）与 `scx_bpf_task_set_dsq_vtime()`（`ops.exit_task()` 中）的返回值，若写入被拒，stale 值检查会空过。4/8、7/8、8/8 用 `getpid()`/`fork()` 返回值与 `p->pid` 比较，在非初始 pid namespace 不成立。只有 7/8 的失败被复现，其余来自读码。
- **Andrea Righi（sched_ext 维护者）**：v1 的三点意见已全部进入 v2；今日通过 Tejun 给 patch 1/8 的 `Reviewed-by` 表过态。
- 未决焦点：patch 2/8 是否仍需 enabled 检查、patch 3/8 对 dead task 返回 root id 的语义、patch 5/8 并发写跨 scheduler 泄漏的加锁方案，以及 selftest 4/6/7/8 的多项缺陷。

## 合入评估

*likelihood=medium*。v2 方向被维护者认可且 patch 1/8 已合入 for-7.4-fixes（带 Andrea R-b），benchmark 有说服力；但 Tejun 对 patch 2/3/5 的核心语义提出实质质疑，并附带一份未核实的 AI review 指出 3 个 selftest 存在问题（7/8 已复现失败）。*blocking_issues*：① patch 2/8 的 enabled 检查可能简化/删除，需作者回应；② patch 3/8 在无 `CONFIG_EXT_SUB_SCHED` 时对 dead task 返回 root id，语义待修正；③ patch 5/8 与 sub-sched 任务迁移的并发写泄漏需按 `scx_bpf_cpuperf_set()` 风格加锁；④ selftest 4/6/7/8 多项问题（pid namespace、无关任务计数、丢弃返回值、注释与调用者不符）待修；⑤ 其余补丁尚未合入。*next_action*：Changwoo 回复 Tejun 三点并发出 v3，修复 selftest 与并发写锁定；Tejun/Andrea 复审后收取余下 2–8。

## 效果评估

（承接 v1，cover 在 v2 重新列出）2-socket AMD EPYC 9R45（192 CPUs，SMT off），7.4-rc4 + v1 系列对比 scx 侧分支：sysbench OLTP 对 MariaDB（固定请求率为饱和吞吐 60%）的 `bpf_stats` 显示 `ops.select_cpu()` 每次调用便宜 9%、`ops.running()` 每次调用便宜 12%；scx_lavd 的 BPF 程序占用总 CPU 时间少 6%。其它 workload（MariaDB 80% 固定速率与每 CPU 单连接、memcached under memtier、schbench、stress-ng futex/fork/exec、kernel builds、rt-app）均未变差；stress-ng futex 吞吐改善 10%、memtier p99 延迟改善 12%。v2 未提供新的数字；Claude review 中 7/8 的测试失败（`nr_enable` 计数 4 vs 3）为复现的测试缺陷而非性能数据。

## 我可以参与的点

- **review**：针对 Tejun 的三个问题给出分析或验证补丁——特别是 patch 5/8 的 sub-sched 并发写路径（按 `scx_bpf_cpuperf_set()` 在无 rq lock 调用时取锁是否能闭合「写落在 clear 之后」窗口）以及 patch 3/8 无 `CONFIG_EXT_SUB_SCHED` 时 dead task 返回 root id 的修正。
- **testing**：在 virtme-ng/QEMU 上运行 `sched_id`、`task_bpf_priv` 与 `sub_handoff` selftest，复现 7/8 的 `nr_enable == 3 (4 == 3)` 失败并验证修复；补充在非初始 pid namespace 下的运行结果。
- **extend**：修正 4/6/7/8 selftest（改用 sub-scheduler 区分 `scx_bpf_task_sched_id()` 与 `scx_bpf_sched_id()`、检查 patch 6/8 注释所指的真实调用者 `qmap_core_sched_before()`、检查 `scx_bpf_task_set_priv()`/`scx_bpf_task_set_dsq_vtime()` 返回值），并扩展 scx 调度器使用 `bpf_priv` 的更多场景。

## 参考链接

- v1 cover: https://lore.kernel.org/all/20261201054850.780664-1-changwoo@igalia.com/
- v2 cover（含 ChangeLog v1 -> v2 与 benchmark）: https://lore.kernel.org/all/20261203045618.982539-1-changwoo@igalia.com/
- v2 patch 1/8: https://lore.kernel.org/all/20261203045618.982539-2-changwoo@igalia.com/
- v2 patch 2/8: https://lore.kernel.org/all/20261203045618.982539-3-changwoo@igalia.com/
- v2 patch 3/8: https://lore.kernel.org/all/20261203045618.982539-4-changwoo@igalia.com/
- v2 patch 5/8: https://lore.kernel.org/all/20261203045618.982539-6-changwoo@igalia.com/
- Andrea v1 评审: https://lore.kernel.org/all/aw57uMvkiKrLBBBI@gpd4/
- Changwoo v1 回复: https://lore.kernel.org/all/915123d2-d173-4a1a-974e-7474ef523203@igalia.com/
- Tejun 合入 patch 1/8: https://lore.kernel.org/all/34231a88a948bd4a17f8bac7738f4cef@kernel.org/
- Tejun 对 patch 2/8 的质疑: https://lore.kernel.org/all/6e38c0f79c19c05a2821c4b609fbe4ac@kernel.org/
- Tejun 对 patch 3/8 的意见: https://lore.kernel.org/all/19cdfb6abd7a81ad42e57cdff168db38@kernel.org/
- Tejun 对 patch 5/8 的意见: https://lore.kernel.org/all/03643694988c245d0cf8da3f7ee61680@kernel.org/
- Tejun 转贴 Claude review（4/6/7/8）: https://lore.kernel.org/all/fb2d2c90159dd35e8795219a60142f41@kernel.org/
- tip-bot commit: 未获取到
- stable backport: 未获取到
