# sched/isolation: Add runtime isolation helpers

## TL;DR

Kris Pan（Intel）的 10 补丁 RFC 系列（本日缓存仅收到 02/10 与 09/10）把 cpuset `cpuset.cpus.partition=isolated` 分区产生的**运行时隔离 CPU** 与启动期 `isolcpus=domain` 区分开：02/10 在 `isolation.h/isolation.c` 新增 `housekeeping_runtime_isolated()`、`housekeeping_runtime_isolated_cpu()`、`housekeeping_runtime_isolated_intersects()` 三个在 RCU read lock 下读取 `HK_TYPE_DOMAIN_BOOT` 与 `HK_TYPE_DOMAIN` 差集的 helper；09/10 在 `housekeeping_update()` 释放 cpuset_mutex/cpus_read_lock 后调用 `irq_isolation_update()`，把运行时隔离发布给 genirq 并新增 100 行文档。属 RFC，本日无任何评审回复。

## 背景与问题

cpuset 的 isolated 分区会在运行时更新 `HK_TYPE_DOMAIN`，而 `HK_TYPE_DOMAIN_BOOT` 仍只反映启动期 `isolcpus=domain` 的 CPU，因此两者之差正好是**运行时被隔离**的 CPU 集合。系列要在不改变启动期 IRQ 语义的前提下，让 genirq 与其它子系统识别并避开这些运行时隔离 CPU：

- 现有 kernel 只有 boot-time housekeeping mask 的笼统查询，缺少「仅运行时隔离」的判定接口；
- 中断亲和性（unmanaged IRQ 的默认放置、affinity hint 等）目前只按 boot-time isolcpus 语义处理，运行时加入隔离分区的 CPU 仍可能收到中断；
- 需要保证查询路径无锁/RCU-safe、不改变 boot-time IRQ 行为，并在更新路径避免锁序反转。

RFC cover 与本日其余 8 个补丁未进入缓存，完整动机与系列全局拆分只能从 02/10、09/10 的正文推断。

## 技术方案

本日缓存可见的两个补丁：

- **02/10 `sched/isolation: Add runtime isolation helpers`**（`include/linux/sched/isolation.h` +32、`kernel/sched/isolation.c` +31）：
  - 新增 `void housekeeping_runtime_isolated(struct cpumask *out)`：`cpumask_andnot(out, housekeeping_cpumask(HK_TYPE_DOMAIN_BOOT), housekeeping_cpumask(HK_TYPE_DOMAIN))`；
  - 新增 `bool housekeeping_runtime_isolated_cpu(unsigned int cpu)`：CPU 在 `HK_TYPE_DOMAIN_BOOT` 中但不在 `HK_TYPE_DOMAIN` 中；
  - 新增 `bool housekeeping_runtime_isolated_intersects(const struct cpumask *mask)`：遍历 `mask & boot`，发现不在 `dom` 中的 CPU 即返回 true；
  - 三个 helper 均要求调用者持 RCU read lock，并用 `RCU_LOCKDEP_WARN(!rcu_read_lock_held(), ...)` 在 `CONFIG_PROVE_RCU` 下抓漏锁；`!CONFIG_CPU_ISOLATION` 提供恒 false/空实现。设计上只读现有 housekeeping masks，不引入新状态、不改 boot-time IRQ 语义。
- **09/10 `sched/isolation: Publish runtime isolation to genirq`**（`Documentation/admin-guide/cpu-isolation.rst` +102、`kernel/sched/isolation.c` +2）：
  - 在 `housekeeping_update()` 末尾、`cpuset_mutex` 与 `cpus_read_lock()` 均已释放、只剩 `cpuset_top_mutex` 时调用 `irq_isolation_update()`，完整锁序为 `cpuset_top_mutex -> irq_isolation_mutex -> cpus_read_lock -> sparse_irq_lock -> desc->lock`；
  - CPU hotplug 已通过 `hk_sd_workfn()` 汇聚到同一更新点，无需第二入口；`irq_isolation_update()` 断言未持 CPU hotplug 锁并自行取一次 read lock 包住 static key 更新与 reapply walk；
  - 文档明确：只有声明 `IRQCHIP_AFFINITY_FILTERABLE` 的 delivery chip 参与（当前仅 x86 APIC vector chip，GICv3/ITS 尚未启用），设备到 delivery chip 之间每一层需标记 FILTERABLE 或 PASSTHROUGH；per-CPU 与 managed IRQ 永不过滤；`IRQF_NOBALANCING` 分两步解析；默认放置/affinity hint 自动回退到在线 `HK_TYPE_DOMAIN` housekeeping CPU；`/proc/irq/N/smp_affinity` 显式请求保持权威（即使掩码全在隔离 CPU 上）；`irq_force_affinity()` 完全不过滤；`irq_set_affinity_and_hint()` 保持自动放置、`irq_set_affinity()` 为显式不重定向；要求创建隔离分区前禁用 irqbalance；`IRQCHIP_MOVE_DEFERRED` 与 x86 返回 `-EBUSY` 时由中断上下文编程 pending mask，通知在排队与完成各发一次；`CONFIG_PREEMPT_RT` 下 IRQ 线程通过 `IRQTF_AFFINITY` 自迁移，唤醒仍按旧亲和排队、可能先在隔离 CPU 上调度一次，已在运行的 handler 在旧 CPU 上跑完；并强调这是 best-effort，不保证中断绝不落到隔离 CPU。

该系列的替代方案/取舍在可见补丁中体现为：只对 opt-in 的 filterable 芯片链生效、保持 boot-time `isolcpus=domain` 行为不变、显式 `irq_force_affinity()` 绕过过滤。

## 版本演进与当前进展

*current_version: v1（RFC，2026-11-30，cover `<20261130033709.2704805-1-kris.pan@intel.com>`，10 补丁；本日缓存仅含 02/10 与 09/10）*。

- 2026-11-30 11:37：RFC 02/10 与 09/10 进入缓存，均以 cover 为 `In-Reply-To`；本日无 review、无新版本、cover 与其余 8 个补丁未获取到。

## Maintainer 意见与讨论焦点

本日缓存中没有维护者或社区成员回帖，未获取到评审意见、无 NAK、无明确反对；genirq/x86 侧维护者的态度未知。潜在讨论点（从补丁正文可推断）：`housekeeping_update()` 中调用 `irq_isolation_update()` 的锁序是否被 irq/genirq 维护者接受；仅 x86 启用而 GICv3/ITS 未启用、以及 `IRQF_NOBALANCING`/`/proc` 显式 pin 的边界语义是否符合预期。

## 合入评估

*likelihood=unknown*。系列涉及 sched/isolation 与 genirq 两个子系统，改动面较大（发布路径含 static key、IRQ affinity 过滤与文档），而且本日仅见 10 个补丁中的 2 个、没有任何 review；方向合理但距离合入仍早，无法判断维护者态度。*blocking_issues*：① 无任何 review；② cover 与其余 8 个补丁未获取到，系列完整性与依赖关系不明；③ 需 genirq/x86 IRQ 维护者确认过滤接口与锁序；④ GICv3/ITS 等平台未启用，跨架构支持待定。*next_action*：作者收集 RFC 反馈；等待 sched/isolation 与 genirq 维护者评审 lock ordering 与 API 设计；补全文档所述的 opt-in 芯片链测试。

## 效果评估

暂无性能或功能测试数据：02/10 只提供 helper（含 `RCU_LOCKDEP_WARN` 防呆），09/10 只改文档与调用点，无 benchmark、无中断迁移实测数字。文档明确该机制为 best-effort avoidance，不构成硬 guarantee。

## 我可以参与的点

- **testing**：在 x86（APIC vector chip）上创建/删除 `cpuset.cpus.partition=isolated` 分区，观测 unmanaged IRQ 的有效亲和是否随运行时隔离剔除/恢复，并验证 `PROVE_RCU` 下 helper 的漏锁告警。
- **review**：核对 `housekeeping_update()` 调用 `irq_isolation_update()` 的锁序（`cpuset_top_mutex -> irq_isolation_mutex -> cpus_read_lock -> sparse_irq_lock -> desc->lock`）与 CPU hotplug 路径复用是否成立；审阅 `IRQF_NOBALANCING`、`/proc` pin、`irq_force_affinity()` 的语义边界。
- **discussion**：在 RFC 线程中提出 GICv3/ITS 启用的后续计划，以及是否应在文档层面对「irqbalance 必须在创建分区前禁用」给出更可操作的检查建议。

## 参考链接

- RFC 02/10: https://lore.kernel.org/all/20261130033709.2704805-3-kris.pan@intel.com/
- RFC 09/10: https://lore.kernel.org/all/20261130033709.2704805-10-kris.pan@intel.com/
- RFC cover（未入缓存，msgid 取自回复头）: https://lore.kernel.org/all/20261130033709.2704805-1-kris.pan@intel.com/
- 其余 8 个补丁与任何 review: 未获取到

---
id: sched-20261130-005
date: '2026-11-30'
subject: "sched/isolation: Add runtime isolation helpers"
subsystem: sched
type: feature
status: rfc
severity: none
thread_root_msgid: "<20261130033709.2704805-1-kris.pan@intel.com>"
lore_url: "https://lore.kernel.org/all/20261130033709.2704805-1-kris.pan@intel.com/"
authors: [Kris Pan]
maintainers_involved: []
current_version: v1
patch_series:
  - version: v1
    msgid: "<20261130033709.2704805-1-kris.pan@intel.com>"
    date: '2026-11-30'
    summary: "RFC 10 补丁：新增运行时隔离 helper，并在 housekeeping_update 后发布运行时隔离到 genirq（缓存仅含 02/10、09/10）"
    review_outcome: "本日无 review 回复"
upstream_commit: null
fixes_commit: null
merged_branch: null
merge_assessment:
  likelihood: unknown
  blocking_issues:
    - "无任何 review"
    - "cover 与其余 8 个补丁未获取到，系列完整性不明"
    - "需 genirq/x86 IRQ 维护者确认过滤接口与锁序"
    - "GICv3/ITS 未启用，跨架构支持待定"
  next_action: "收集 RFC 反馈，等待 sched/isolation 与 genirq 维护者评审 API 与锁序"
contribution_opportunities:
  - kind: testing
    description: "x86 上创建/删除 cpuset isolated 分区，观测 unmanaged IRQ 亲和过滤与恢复，并在 PROVE_RCU 下验证漏锁告警"
  - kind: review
    description: "核对 housekeeping_update 调用 irq_isolation_update 的锁序与 hotplug 复用"
  - kind: discussion
    description: "推动明确 GICv3/ITS 启用计划与 irqbalance 禁用检查建议"
generated_at: "2026-11-30T23:59:00+08:00"
source_email_count: 2
related_articles: []
tags: [cgroup, affinity, topology]
---
