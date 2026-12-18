---
id: sched-20261204-015
date: '2026-12-04'
subject: 'sched_ext: Add p->scx.bpf_data for O(1) task context lookup'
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
  review_outcome: Andrea 提出改名 bpf_priv、ops.exit_task() 重填泄漏、ENABLED 转移移入 __scx_enable_task()；作者全部接受
- version: v2
  msgid: <20261203045618.982539-1-changwoo@igalia.com>
  date: '2026-12-03'
  summary: 8 补丁：落实 v1 的两项修改（Reset task fields after ops.exit_task、Mark a task enabled
    before ops.enable），cover 不在当日缓存
  review_outcome: patch 1、2 获 Andrea Reviewed-by；patch 3 被建议改用 compat.bpf.h 的 CO-RE
    helper 替代 kfunc
upstream_commit: null
fixes_commit: null
merged_branch: null
merge_assessment:
  likelihood: medium
  blocking_issues:
  - patch 3 被要求改用 compat.bpf.h CO-RE helper（替代 kfunc），并同步调整 patch 4/5 与 selftest
  - v2 是否已按 v1 建议改名 bpf_priv 未确认（v2 cover 不在缓存）
  - patch 4–8 尚无 review
  - Tejun Heo 尚未表态
  next_action: 作者回复 patch 3 的意见并发 v3 重写 patch 3–5，再请 Tejun 复核
contribution_opportunities:
- kind: review
  description: 评估 CO-RE helper 在旧内核 BTF 缺失字段与 sch 被 RCU 释放时的安全性
- kind: testing
  description: 跑 sched_id/task_bpf_data selftest 与 sub-sched handoff 用例，复现并对比 v1 的
    benchmark 数据
- kind: extend
  description: 基于该字段扩展 scx 调度器减少 task storage 查找并检查 arena tag 边界
generated_at: '2026-12-04T23:59:00+08:00'
source_email_count: 3
related_articles:
- sched-20261201-010
tags:
- sched_ext
- perf
title: 'sched_ext: Add p->scx.bpf_data for O(1) task context lookup'
layout: article
---

## TL;DR

本文为增量更新，完整脉络见下。

- <a class="article-ref" href="/lkm/2026/12/01/sched-20261201-010-sched-ext-add-p-scx-bpf-data-for-o-1-task-context-lookup.html">sched-20261201-010</a>：Changwoo Min 的 5 补丁系列为 sched_ext 增加 `p->scx.bpf_data`（opaque u64，由任务所属调度器通过 `scx_bpf_task_set_data()` 设置，通常是 task context 的 arena 指针），任意 BPF 程序（含 tracing）可用一次普通 load 读取，替代每次回调中的 `bpf_task_storage_get()`；配合 `scx_bpf_sched_id()` / `scx_bpf_task_sched_id()` 在 sub-scheduler 场景识别自己的值。带 `scx_qmap` 示例、2 个 selftest 与 scx_lavd/共享库侧实现；作者给出 192-CPU AMD EPYC 上 sysbench/MariaDB 的 `bpf_stats` 改善数据（`ops.select_cpu()` 每次调用便宜 9%、`ops.running()` 便宜 12%，scx_lavd BPF 程序占用总 CPU 时间少 6%）。**Andrea Righi 当日评审肯定方向并提出 3 点修改**（改名为 bpf_priv、`ops.exit_task()` 可重新写入导致泄漏、把 ENABLED 状态转移移到 `__scx_enable_task()`），作者全部接受，v2 尚未发出。设计简洁且有数据，值得跟进 v2。
- sched-20261204（今天）：**v2（8 补丁，cover `<20261203045618.982539-1-changwoo@igalia.com>`）已发出数日**，本日缓存收到 Andrea Righi 对 patch 1–3 的三封回复：patch 1（`sched_ext: Reset task fields after ops.exit_task()`）与 patch 2（`sched_ext: Mark a task enabled before ops.enable()`）均给 **Reviewed-by**（对应 v1 提出的两点修改已落实）；patch 3（`sched_ext: Add scx_bpf_sched_id() and scx_bpf_task_sched_id()`）**被要求改设计**——Andrea 建议不要把它做成 kfunc，而是在 `compat.bpf.h` 里给一个基于 `bpf_core_field_exists()`/`preserve_access_index` + `READ_ONCE` 的 inline helper（附完整代码）。其余 5 个补丁（patch 4–8）本日无回复。

## 背景与问题

（承接 <a class="article-ref" href="/lkm/2026/12/01/sched-20261201-010-sched-ext-add-p-scx-bpf-data-for-o-1-task-context-lookup.html">sched-20261201-010</a>）BPF 调度器把每任务上下文放在 task local storage，或放在通过它可达的 arena 分配中，并在几乎每个回调里查找。每次查找都是一次 `bpf_task_storage_get()` 调用，成为高频回调的开销。与此同时：

- 任意 BPF 程序（包括 tracing 程序）若想读取当前任务的调度器私有上下文，也需要先查询 task storage。
- 在 sub-scheduler（层级调度）场景下，一个调度器经 waker、tracing 程序或迭代触及的任务可能属于另一个调度器；某调度器存进任务的值对其它调度器没有意义，需要区分「谁的」值。
- 现有的 `p->scx.dsq_vtime` 等字段被某些调度器当私有 hack 使用（Andrea 提到「Then I can finally remove the ugly p->scx.dsq_vtime hack」）。

v2 阶段的新背景：v1 评审中 Andrea 提出的 3 点修改中，前两点（`scx_reset_task_fields()` 必须在 `ops.exit_task()` 之后执行以防泄漏；ENABLED 状态转移移入 `__scx_enable_task()` 并简化检查）已在 v2 的 patch 1、2 落实并获 Reviewed-by；第三点（命名改 `bpf_priv`）以及 kfunc 的对外接口形态仍是讨论焦点——今天 Andrea 对 patch 3 给出的意见实质上把 `scx_bpf_sched_id()`/`scx_bpf_task_sched_id()` 从「新增 kfunc」改为「libbpf 侧 compat helper」。

## 技术方案

（承接 <a class="article-ref" href="/lkm/2026/12/01/sched-20261201-010-sched-ext-add-p-scx-bpf-data-for-o-1-task-context-lookup.html">sched-20261201-010</a>）v1 的 5 补丁（基于 `sched_ext/for-next`，`7c9543b954aa`）：

- **1/5 `sched_ext: Add scx_bpf_sched_id() and scx_bpf_task_sched_id()`**：每个 `scx_sched` 已有从 1 开始单调递增且永不复用的 id；新增两个 kfunc：`scx_bpf_sched_id()` 返回调用者调度器 id，`scx_bpf_task_sched_id(p)` 返回拥有 `@p` 的调度器 id，无则均为 0，任意上下文可调。`compat.bpf.h` 提供 `___new` 弱符号 + `bpf_ksym_exists()` 兼容 wrapper（旧内核返回 0）。
- **2/5 `selftests/sched_ext: Test scx_bpf_sched_id() and scx_bpf_task_sched_id()`**：加载 partial-switch 调度器并把测试任务移到其上；任务 owner id 须等于调度器 id 且非 0；卸载后两者均须读 0；第二个实例须得到更大的 id。
- **3/5 `sched_ext: Add p->scx.bpf_data for O(1) task context lookup`**：新增 `u64 p->scx.bpf_data` 与 `scx_bpf_task_set_data()`。值在 `@p` 于设置它的调度器上 enabled 期间有效；`scx_reset_task_fields()` 在 `ops.disable()` 后清零（涵盖离开 ext class、移动到另一个 sub-scheduler、退出），`@p` 回来时 `ops.enable()` 会再次运行。`scx_bpf_task_set_data()` 遵循 `scx_bpf_task_set_dsq_vtime()` 的规则：接受任意调用者，但拒绝不在调用调度器上的、或既未 enabled 且非 `ops.enable()` 正在 enable 的任务（`ops.enable()` 时 `@p` 仍为 `SCX_TASK_READY` 但已在 ext class 上）；写操作可与离开竞争并存活到清零之后，同步责任在 BPF 调度器（同 `dsq_vtime`）。`compat.bpf.h` 提供 `scx_bpf_task_set_data___new` wrapper 与 `scx_bpf_task_data(p)`（基于 `bpf_core_field_exists()`，旧内核返回 0）。
- **4/5 `sched_ext: scx_qmap: Cache task_ctx in p->scx.bpf_data`**：`lookup_task_ctx()` 出现在多数 qmap 回调里且每次都做 task storage 查询；`qmap_enable()` 现在把 task_ctx 的 arena 指针缓存进该字段，`lookup_task_ctx()` 用一次 load 取回，取不到时回退到 task storage。由于字段中保存的是拥有该任务的调度器存的值，而 qmap 调度器也会看到其 sub-sched 的任务（如 dump 时），缓存值用 `scx_bpf_sched_id()` 打 tag：高 32 位存 arena 指针共享的上半部分/带 bit 31 置位的 id，低 32 位存指针低部/id。id 永不复用，故其它调度器（含已卸载）的值永不匹配；指针高 32 位由 arena 所有指针共享而重建；arena 指针是用户态地址，最高位恒 0，tag 的 bit 31 作为缓存值的最高位置 1 使其成为无效用户态地址（foolproofing）。
- **5/5 `selftests/sched_ext: Test p->scx.bpf_data across class changes`**：partial-switch 调度器在 `ops.enable()` 设置 `p->scx.bpf_data`，测试任务在 SCHED_EXT → SCHED_FIFO → SCHED_EXT 之间切换后卸载；每步之后 syscall program 无 rq 锁读取并再次设置该值；任务在 SCHED_EXT 上时值须存在，否则须被清零且写入必须失败；任务在 SCHED_EXT 上 fork 时，`ops.enable()` 对每个它 enable 的任务（包括子任务）须看到值已清零。

**作者在 scx 侧的使用**：该字段已用于 scx 共享 task data 库和 scx_lavd（`https://github.com/multics69/scx/tree/changwoo/taskc-caching`）。

**Andrea Righi 在 v1 的评审意见（作者已全部接受）**：

1. 建议改名为 `p->scx.bpf_priv`，配 `scx_bpf_task_set_priv()` / `scx_bpf_task_priv()`，更清楚表达调度器私有所有权。
2. `ops.exit_task()` 可用该 kfunc 在内核清零后重新填充 `bpf_data`：sub-scheduler handoff 时任务仍是 READY/ext 且关联旧调度器，现有检查会接受该写入，于是新调度器的 `ops.enable()` 会收到旧调度器的值而非 0；他在没有并发写者的情况下复现。作者同意：`scx_reset_task_fields()` 应改在 `ops.exit_task()` 之后调用，以防泄漏 `bpf_priv`（以及 `dsq_vtime` 和 slice）给另一个 scx 调度器。
3. 把 ENABLED 状态转移移入 `__scx_enable_task()`、紧接在 enable 回调前并去掉 wrapper，则 `scx_bpf_task_set_data()` 的检查可简化为 `if (scx_get_task_state(p) != SCX_TASK_ENABLED) return false;`；Andrea 在 virtme-ng 复现并验证该改法修复问题（附 +7/-17 diff）。作者同意，v2 将照改。

**v2 补丁结构**（v2 cover 不在当日缓存，仅由本日回复的补丁标题与 msgid 前缀可知）：共 8 个补丁，其中 patch 1 为 `sched_ext: Reset task fields after ops.exit_task()`（落实上面第 2 点）、patch 2 为 `sched_ext: Mark a task enabled before ops.enable()`（落实上面第 3 点）、patch 3/8 仍为 `sched_ext: Add scx_bpf_sched_id() and scx_bpf_task_sched_id()`；v2 的 cover 与完整 changelog 不在缓存（未获取到），因此改名 `bpf_priv` 是否已落实、以及 patch 4–8 的具体变化无法从本日邮件确认。

**今天 Andrea 对 v2 patch 3 的新建议（替代 kfunc 方案）**：

```c
struct scx_sched___id {
	u64 id;
} __attribute__((preserve_access_index));

struct sched_ext_entity___sched {
	struct scx_sched___id *sched;
} __attribute__((preserve_access_index));

static __always_inline u64 scx_task_sched_id(struct task_struct *p)
{
	struct sched_ext_entity___sched *scx = (void *)&p->scx;
	struct scx_sched___id *sch;

	if (!bpf_core_field_exists(scx->sched) ||
	    !bpf_core_field_exists(struct scx_sched___id, id))
		return 0;

	sch = READ_ONCE(scx->sched);
	return sch ? READ_ONCE(sch->id) : 0;
}
```

即：「Instead of introducing this as a kfunc, can we provide a compat.bpf.h helper like this?」——把读取 sched id 变成纯 CO-RE helper，减少内核侧新增 kfunc 面。

## 版本演进与当前进展

*current_version: v2（2026-12-03 发出，`<20261203045618.982539-1-changwoo@igalia.com>`，8 补丁）*。

- 2026-12-01：Changwoo Min 发出 v1（5 补丁：kfunc/字段/示例/selftest），附 scx_lavd 与共享库侧实现、benchmark 数据；Andrea Righi 评审提出 3 点（改名为 bpf_priv；`ops.exit_task()` 可重填导致 sub-sched handoff 泄漏；ENABLED 转移移到 `__scx_enable_task()`），附复现与验证 diff；Changwoo 全部接受（<a class="article-ref" href="/lkm/2026/12/01/sched-20261201-010-sched-ext-add-p-scx-bpf-data-for-o-1-task-context-lookup.html">sched-20261201-010</a>）。
- 2026-12-03：v2 发出（8 补丁，cover `<20261203045618.982539-1-changwoo@igalia.com>`）。v1 只有 5 个补丁，v2 扩到 8，从本日回复的补丁标题看应是按 v1 意见把 reset/enable 逻辑拆成独立补丁（patch 1 `Reset task fields after ops.exit_task()`、patch 2 `Mark a task enabled before ops.enable()`）。
- 2026-12-04 14:10–14:45 Andrea Righi 对 v2 三封回复：
  - patch 1/8：`Reviewed-by: Andrea Righi <arighi@nvidia.com>`；
  - patch 2/8：`Reviewed-by: Andrea Righi <arighi@nvidia.com>`；
  - patch 3/8：要求在 `compat.bpf.h` 用 CO-RE helper 代替 kfunc（附代码，见「技术方案」）。
- 本日缓存未见对 patch 4–8 的回复，也无 v3。

## Maintainer 意见与讨论焦点

- **Andrea Righi（sched_ext 维护者）**：
  - v1 时肯定方向（「thanks for working at this! Then I can finally remove the ugly p->scx.dsq_vtime hack. :)」）并提出三点修改，作者全部接受。
  - 本日对 v2 **patch 1、2 给出 Reviewed-by**，说明 v1 的两项要求（`scx_reset_task_fields()` 移到 `ops.exit_task()` 之后、ENABLED 状态转移移入 `__scx_enable_task()` 并简化检查）已按预期落地。
  - 本日对 v2 **patch 3 提出替代设计**：不要新增 `scx_bpf_sched_id()`/`scx_bpf_task_sched_id()` kfunc，而是在 `compat.bpf.h` 提供 `scx_task_sched_id()` 之类的 inline helper，通过 `preserve_access_index` 结构 + `bpf_core_field_exists()` + `READ_ONCE` 读取 `p->scx.sched->id`（旧内核或不支持时返回 0）。这是接口形态/ABI 面的意见，不是对功能的反对。
- **Changwoo Min（作者）**：本日缓存未见其对 patch 3 意见的回复；其 v1 中已逐条同意 Andrea 的建议。
- **Tejun Heo（sched_ext 主维护者）**：本日缓存未见表态。
- 未决点：① patch 3 是否改为 CO-RE helper（若改，patch 4 的 qmap tag 方案与 selftest 2/5 的 kfunc 调用需要同步重写；`__scx_enable_task()` 与 `p->scx.sched` 的字段可见性/编译期要求需确认）；② 命名是否已按 v1 建议改为 `bpf_priv`（v2 cover 未在缓存，未获取到）；③ patch 4–8 尚无 review。

## 合入评估

*likelihood=medium*。进展明确：v2 已落实 v1 的两项核心技术意见并拿到 patch 1、2 的 `Reviewed-by`，且 v1 的 benchmark 数据完整；但 patch 3 的接口形态（kfunc vs CO-RE helper）被要求重做，会牵动 patch 4（qmap 用 `scx_bpf_sched_id()` 打 tag）与相关 selftest，需 v3 或至少一次重发；Tejun 仍未 review。*blocking_issues*：① patch 3 采纳 CO-RE helper 方案并同步调整 patch 4/5 与 selftest；② 命名是否已按 v1 建议改 `bpf_priv` 未确认（v2 cover 不在缓存）；③ patch 4–8 待评审；④ Tejun 尚未表态。*next_action*：Changwoo 回复 patch 3 的意见（接受/反驳并说明 CO-RE helper 对旧内核与 `p->scx.sched` 字段可见性的影响），发 v3 重写 patch 3–5，随后请 Tejun 复核。

## 效果评估

v1 时作者给出的基准（2-socket AMD EPYC 9R45，192 CPUs，SMT off，7.4-rc4 + 本系列；对比 scx 侧分支有无）：

- sysbench OLTP 对 MariaDB、固定请求率为饱和吞吐的 60%：`bpf_stats` 显示 `ops.select_cpu()` 每次调用便宜 9%、`ops.running()` 每次调用便宜 12%；scx_lavd 的 BPF 程序占用总 CPU 时间少 6%。
- 其它 workload：MariaDB（固定 80%、每 CPU 一个闭环连接）、memcached under memtier、schbench、stress-ng futex/fork/exec、kernel builds、rt-app 均未变差；stress-ng futex 吞吐改善 10%、memtier p99 延迟改善 12%。
- Andrea 的复现（非 benchmark）：无并发写者时可复现 `ops.exit_task()` 重填导致新调度器 `ops.enable()` 读到旧值；在 virtme-ng 验证其 ENABLED 转移改法修复该问题。

本日无新增数据；v2 的基准结果不在当日缓存（未获取到）。patch 3 若改为 CO-RE helper，从功能上仍是一次字段读取（`READ_ONCE(sch->id)`），性能影响预计与 kfunc 版本一致，但属推断、未见数据。

## 我可以参与的点

- **review**：评估 Andrea 的 CO-RE helper 方案——`preserve_access_index` 访问 `p->scx.sched` 与 `struct scx_sched { u64 id; }` 在 BTF 缺失这些字段的旧内核上（`bpf_core_field_exists()` 返回 false）的行为、以及 `READ_ONCE(sch->id)` 在 `sch` 被 RCU 释放时的安全性（是否需要 `bpf_rcu_read_lock()` 或无锁可容忍）。
- **testing**：在 virtme-ng/QEMU 上运行 `sched_id` 与 `task_bpf_data` selftest，并补 sub-scheduler handoff 时 `ops.exit_task()` 重填 `bpf_priv` 的用例；在更多 workload（MariaDB、memtier、stress-ng）上复现 v1 数据，并对比 v2 是否一致。
- **extend**：基于该字段扩展 scx 调度器（例如 lavd/shared task data）进一步减少 task storage 查找，并检查 arena 指针 tag 方案在 32/64 位地址与 arena 多指针高 32 位不一致时的边界。
- **testing**：复跑 v2 patch 1、2 获 Reviewed-by 的两个场景（`ops.exit_task()` 顺序与 READY→ENABLED 转移），确认在 KASAN 下无漏值。

## 参考链接

- v1 cover（含数据与 scx 分支链接）: https://lore.kernel.org/all/20261201054850.780664-1-changwoo@igalia.com/
- v2 cover: https://lore.kernel.org/all/20261203045618.982539-1-changwoo@igalia.com/
- v2 patch 1/8（Reset task fields after ops.exit_task）: https://lore.kernel.org/all/20261203045618.982539-2-changwoo@igalia.com/
- v2 patch 2/8（Mark a task enabled before ops.enable）: https://lore.kernel.org/all/20261203045618.982539-3-changwoo@igalia.com/
- v2 patch 3/8（Add scx_bpf_sched_id/任务 sched id）: https://lore.kernel.org/all/20261203045618.982539-4-changwoo@igalia.com/
- Andrea Righi 对 patch 1/8 的 Reviewed-by: https://lore.kernel.org/all/axJZPM1_l-dJRqId@gpd4/
- Andrea Righi 对 patch 2/8 的 Reviewed-by: https://lore.kernel.org/all/axJZZUtd5tVYhpn8@gpd4/
- Andrea Righi 对 patch 3/8 的 CO-RE helper 建议: https://lore.kernel.org/all/axJhXl4MIX8EGL8W@gpd4/
- tip-bot commit: 未获取到
- stable backport: 未获取到
