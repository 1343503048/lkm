# sched/psi: add a tracepoint to psi_avgs_work()

## TL;DR

Roman Gushchin / Ben Gardon 的 bpf-next v4 系列中与 PSI 有关的两枚补丁（06/17、07/17）：① 在 `psi_avgs_work()` 加一个 bare tracepoint（`DECLARE_TRACE(psi_avgs_work_tp, TP_PROTO(struct psi_group *group))`），让 BPF 程序可监控内存压力；新文件 `include/trace/events/psi.h` 并加入 MAINTAINERS 的 PSI 条目。② 在 `struct psi_group` 中加 `cgroup_id` 字段（`CONFIG_CGROUPS` 下），让挂在 PSI tracepoint 上的 BPF 程序能识别对应 memory cgroup，root cgroup 与 `psi_system` 别名共用且 `cgroup_id == 0`。v3→v4 改动：tracepoint 从 `TRACE_EVENT()` 改为 bare `DECLARE_TRACE()` 以避免导出仅含指针的 tracefs 事件 ABI，`cgroup_id` 用 `#ifdef CONFIG_CGROUPS` 包裹并注明 root 语义。v4 当日发出，缓存内未见针对这两个 PSI 补丁的 review 回复。

## 背景与问题

PSI（Pressure Stall Information）在 `kernel/sched/psi.c` 中按 cgroup 维护 memory/CPU/IO 压力平均值，`psi_avgs_work()` 是周期性更新 `psi_group` 平均值的 work。BPF 生态希望基于 PSI 数据（尤其是 memory pressure）做更精细的监控与策略，但需要一个稳定的内核内触发点以及从事件识别对应 memory cgroup 的手段：

- 没有 tracepoint 时，BPF 程序无法在 `psi_avgs_work()` 完成一次平均值更新时被触发，只能轮询；
- 即使有 tracepoint，直接暴露 `struct psi_group *` 指针对 BPF 也有局限：需要额外信息才能关联到 memory cgroup（cgroup id），而且只看一个裸指针无法判断 root/非 root 归属。

因此该 bpf-next 系列（17 补丁系列的一部分）在 PSI 侧补上两件事：一个 bare tracepoint 与 `psi_group` 中的 `cgroup_id` 字段。v4 的演进重点在 ABI 与配置健壮性：v3 用 `TRACE_EVENT()` 会产生只有指针字段的 tracefs 事件 ABI，v4 改用 bare `DECLARE_TRACE()`（`psi_avgs_work_tp`）从而不导出 tracefs 事件格式 ABI；`cgroup_id` 则加 `#ifdef CONFIG_CGROUPS` 保护并明确 root 别名语义。

## 技术方案

两枚相关补丁（属于 `[PATCH bpf-next v4 17 补丁]` 系列）：

- **patch 06/17 `sched/psi: add a tracepoint to psi_avgs_work()`**（`From: Roman Gushchin`，`Signed-off-by` Roman + Ben，+26/-0，`MAINTAINERS`、`include/trace/events/psi.h` 新建、`kernel/sched/psi.c`）：
  - 新建 `include/trace/events/psi.h`：`#define TRACE_SYSTEM psi`，`#include <linux/tracepoint.h>`，前置声明 `struct psi_group;`，用 `DECLARE_TRACE(psi_avgs_work, TP_PROTO(struct psi_group *group), TP_ARGS(group));` 定义 bare tracepoint，文件末尾 `#include <trace/define_trace.h>`；
  - `kernel/sched/psi.c` 定义 `CREATE_TRACE_POINTS` 并 include `<trace/events/psi.h>`，在 `psi_avgs_work()` 末尾、`mutex_unlock(&group->avgs_lock)` 之前调用 `trace_psi_avgs_work_tp(group);`；
  - `MAINTAINERS` 的 PSI 条目（`include/linux/psi*`、`kernel/sched/psi.c`）增加 `F: include/trace/events/psi.h`；
  - v3→v4：从 `TRACE_EVENT()` 改为 bare `DECLARE_TRACE()`（`psi_avgs_work_tp`），明确说明「so no pointer-only tracefs event ABI is exported」——避免只含指针参数的 tracefs 事件成为长期 ABI。
- **patch 07/17 `sched/psi: add cgroup_id field to psi_group structure`**（`From: Roman Gushchin`，`Signed-off-by` Roman + Ben，+7/-0，`include/linux/psi_types.h`、`kernel/sched/psi.c`）：
  - `struct psi_group`（`include/linux/psi_types.h`）在 `struct psi_group *parent;` 之后加：

```c
#ifdef CONFIG_CGROUPS
	/* Cgroup id for non-root cgroups; 0 for root (aliases psi_system) */
	u64 cgroup_id;
#endif
```

  - `psi_cgroup_alloc()`（`kernel/sched/psi.c`）在 `alloc_percpu()` 之前设置 `cgroup->psi->cgroup_id = cgroup_id(cgroup);`；
  - root cgroup 与 `psi_system` 别名，保持 `cgroup_id == 0`；覆盖范围仅 non-root cgroups；
  - v3→v4：`cgroup_id` 以 `#ifdef CONFIG_CGROUPS` 保护（无 cgroup 配置时不占字段），并注明 root/`psi_system` 别名语义。

设计取舍：tracepoint 采用 bare tracepoint 而非 `TRACE_EVENT()`，以 BPF 可用性换「不把仅含指针的事件暴露为稳定 tracefs ABI」；`cgroup_id` 只在 `CONFIG_CGROUPS` 下存在，且 root 统一用 0 表示，BPF 消费者需自行把 0 当作系统级 `psi_system`；未提供在 tracepoint 中直接读取压力数值的字段（BPF 程序可经 `psi_group` 与 BPF 侧逻辑获取），亦未直接改造 `psi_trigger`/用户接口。

## 版本演进与当前进展

*current_version: v4（bpf-next 系列 v4，2026-12-03，patch 06 `<20261202210415.517651-7-bgardon@google.com>`、patch 07 `<20261202210415.517651-8-bgardon@google.com>`）*。

- v3（`<20260127024421.494929-14-roman.gushchin@linux.dev>`、`<20260127024421.494929-15-roman.gushchin@linux.dev>`，2026-01-27，取自补丁正文引用链接）：使用 `TRACE_EVENT()`；`cgroup_id` 未按 CONFIG_CGROUPS 条件化。
- v4（2026-12-03）：改为 bare `DECLARE_TRACE()`（`psi_avgs_work_tp`）并加 `MAINTAINERS` 条目；`cgroup_id` 加 `#ifdef CONFIG_CGROUPS` 与 root 别名注释；本日缓存仅收到该 bpf-next 系列 17 补丁中的 06/17 与 07/17 两枚 PSI 补丁，cover、其它补丁及 review 未获取到。

## Maintainer 意见与讨论焦点

本日缓存没有针对这两个 PSI 补丁的 review 或维护者表态（系列 cover 与完整 17 补丁上下文未在缓存中）。从补丁正文可见的讨论遗留点：v3→v4 的变化表明此前讨论中已要求去掉指针型 tracefs 事件 ABI（改用 bare tracepoint）并为 `cgroup_id` 做 CONFIG_CGROUPS 条件化与 root 语义说明；BPF 侧如何从 tracepoint 的 `psi_group *` 安全读取 `cgroup_id`（指针生命周期/并发可读性）与 root==0 的约定是否满足 BPF 程序需求，仍需 BPF/PSI 维护者确认。

## 合入评估

*likelihood=medium*。补丁范围小（新增 bare tracepoint 与一个条件编译字段），动机清晰（BPF 监控 PSI/memory pressure），v4 已针对 ABI 与配置问题调整；但当前仅能看到系列中的两枚 PSI 补丁，缺少 PSI 维护者（Suren Baghdasaryan/Johannes Weiner 等）与 BPF 维护者的 review 记录，且 tracepoint 命名/参数形状与 `cgroup_id` 暴露方式是否被接受未知。

*blocking_issues*：
- 无 review 记录（系列 cover、其余 15 枚补丁与 reviewer 意见未获取到）；
- bare tracepoint `psi_avgs_work_tp` 的参数与 bpftrace/BPF 侧访问 `psi_group *` 内 `cgroup_id` 的安全性/生命周期约定待确认；
- root cgroup `cgroup_id == 0` 与 `psi_system` 别名语义是否足够清晰、是否需要额外文档。

*next_action*：等待 bpf-next 系列维护者（BPF 与 PSI 侧）review 06/17、07/17；如需，补充 BPF 侧示例或文档说明 root==0 语义；随整个 17 补丁系列推进收取。

## 效果评估

暂无效果数据。两枚补丁为观测/基础设施功能，无性能 benchmark 或测试数据出现在缓存中；v4 的改动为 ABI 与配置条件化（避免 tracefs 事件 ABI、`#ifdef CONFIG_CGROUPS`），非性能改动。

## 我可以参与的点

- **testing**：编译并加载挂在 `psi_avgs_work` tracepoint 上的 BPF 程序（`CONFIG_PSI=y` 且 `CONFIG_CGROUPS=y/n` 两种配置），验证事件仅在 `psi_avgs_work()` 触发、`cgroup_id` 能区分非 root cgroup（0 为 root/psi_system），并做 `CONFIG_PSI=n`/`CONFIG_CGROUPS=n` 构建检查，把结果回帖。
- **review**：检查 bare `DECLARE_TRACE` 在新 `include/trace/events/psi.h` 中的头文件依赖（`struct psi_group` 前向声明、`define_trace.h` 位置）与 `CREATE_TRACE_POINTS` 放置是否符合 tracepoint 惯例，以及 `psi_group` 结构体加字段对缓存行/内存占用的影响。
- **discussion**：在 thread 中确认 BPF 消费者从 tracepoint 拿到 `psi_group *` 后读取 `cgroup_id` 的并发语义（`psi_cgroup_alloc` 设置后不再变化、group 释放时事件是否可能已排队），以及是否需要为 root==0 提供显式文档或 helper。

## 参考链接

- v4 patch 06/17（psi_avgs_work tracepoint）: https://lore.kernel.org/all/20261202210415.517651-7-bgardon@google.com/
- v4 patch 07/17（cgroup_id 字段）: https://lore.kernel.org/all/20261202210415.517651-8-bgardon@google.com/
- v4 系列 cover（引用关系见 In-Reply-To）: https://lore.kernel.org/all/20261202210415.517651-1-bgardon@google.com/
- v3 patch 06/17（补丁正文引用）: https://lore.kernel.org/all/20260127024421.494929-14-roman.gushchin@linux.dev/
- v3 patch 07/17（补丁正文引用）: https://lore.kernel.org/all/20260127024421.494929-15-roman.gushchin@linux.dev/

---
id: sched-20261203-012
date: '2026-12-03'
subject: "sched/psi: add a tracepoint to psi_avgs_work()"
subsystem: sched
type: feature
status: under_review
severity: none
thread_root_msgid: "<20261202210415.517651-1-bgardon@google.com>"
lore_url: "https://lore.kernel.org/all/20261202210415.517651-7-bgardon@google.com/"
authors: [Roman Gushchin, Ben Gardon]
maintainers_involved: []
current_version: v4
patch_series:
  - version: v3
    msgid: "<20260127024421.494929-14-roman.gushchin@linux.dev>"
    date: '2026-01-27'
    summary: "使用 TRACE_EVENT() 加 psi_avgs_work 事件；cgroup_id 未按 CONFIG_CGROUPS 条件化"
    review_outcome: "v4 改为 bare tracepoint 并加 CONFIG_CGROUPS 保护，表明需避免指针型 tracefs ABI"
  - version: v4
    msgid: "<20261202210415.517651-7-bgardon@google.com>"
    date: '2026-12-03'
    summary: "改 bare DECLARE_TRACE(psi_avgs_work_tp) 并加 MAINTAINERS 条目；新增 psi_group.cgroup_id（CONFIG_CGROUPS，root=0）"
    review_outcome: "本日缓存未见针对这两枚 PSI 补丁的 review"
upstream_commit: null
fixes_commit: null
merged_branch: null
merge_assessment:
  likelihood: medium
  blocking_issues:
    - "无 review 记录（系列 cover 与其余 15 枚补丁未获取到）"
    - "bare tracepoint 参数与 BPF 侧访问 psi_group->cgroup_id 的生命周期约定待确认"
    - "root cgroup cgroup_id==0 与 psi_system 别名语义需确认/文档"
  next_action: "等待 bpf-next 维护者（BPF 与 PSI 侧）review 06/17、07/17；必要时补 BPF 示例与 root 语义说明；随 17 补丁系列收取"
contribution_opportunities:
  - kind: testing
    description: "在 CONFIG_PSI=y 且 CONFIG_CGROUPS=y/n、CONFIG_PSI=n 下编译并挂 BPF 程序验证 tracepoint 触发与 cgroup_id 区分/root==0"
  - kind: review
    description: "检查 bare DECLARE_TRACE 头文件依赖/CREATE_TRACE_POINTS 位置及 psi_group 加字段的内存影响"
  - kind: discussion
    description: "确认 BPF 从 psi_group* 读 cgroup_id 的并发语义与是否需要显式文档/helper"
generated_at: "2026-12-03T23:59:00+08:00"
source_email_count: 2
related_articles: []
tags: [psi, cgroup]
---
