---
id: sched-20261208-012
date: '2026-12-08'
subject: 'sched/isolation: Add runtime isolation helpers'
subsystem: sched
type: feature
status: rfc
severity: none
thread_root_msgid: <20261208064413.1613273-1-kris.pan@intel.com>
lore_url: https://lore.kernel.org/all/20261208064413.1613273-1-kris.pan@intel.com/
authors:
- Kris Pan
maintainers_involved: []
current_version: v1
patch_series:
- version: v1
  msgid: <20261208064413.1613273-1-kris.pan@intel.com>
  date: '2026-12-08'
  summary: RFC 8 补丁：1/8 三 helper + CONFIG_CPU_ISOLATION stubs；6/8 在 housekeeping_update()
    顶部调用 irq_isolation_update() 发布运行时隔离并扩写文档（缓存仅含 1/8、6/8）
  review_outcome: 本日无 review 回复
upstream_commit: null
fixes_commit: null
merged_branch: null
merge_assessment:
  likelihood: unknown
  blocking_issues:
  - 无任何 review
  - cover 与其余 6 个补丁未获取到，系列完整性不明
  - 需 sched/isolation、cpuset 与 genirq/x86 IRQ 维护者确认接口、static key 更新与锁序
  - GICv3/ITS 未启用，跨架构支持待定；预存中断/回退路径为 best-effort
  next_action: 收集 RFC 反馈，等待 sched/isolation、cpuset 与 genirq 维护者评审 API 与锁序，并补跨架构计划/测试
contribution_opportunities:
- kind: testing
  description: x86 上动态创建/删除 isolated 分区，观测 IRQ 亲和过滤与 debugfs isolation 输出，验证 PROVE_RCU
    漏锁告警
- kind: testing
  description: 覆盖文档列出的晚期 request_irq/ndo_open/SR-IOV/hotplug fallback/延迟硬件迁移与预存中断边界
- kind: review
  description: 核对 housekeeping_update 顶部调用 irq_isolation_update 的锁序与首次启用窗口，审 stubs
    与 cpu_is_isolated 语义
- kind: discussion
  description: 建议 GICv3/ITS 计划、nohz_full 交互说明与 irqbalance 检查建议
generated_at: '2026-12-08T23:59:00+08:00'
source_email_count: 2
related_articles:
- sched-20261130-005
tags:
- cgroup
- affinity
- topology
title: 'sched/isolation: Add runtime isolation helpers'
layout: article
---

## TL;DR

本文为增量更新，完整脉络见下。

- <a class="article-ref" href="/lkm/2026/11/30/sched-20261130-005-sched-isolation-add-runtime-isolation-helpers.html">sched-20261130-005</a>：Kris Pan（Intel）的 10 补丁 RFC 系列（当日缓存仅收到 02/10 与 09/10）把 cpuset `cpuset.cpus.partition=isolated` 分区产生的**运行时隔离 CPU** 与启动期 `isolcpus=domain` 区分开：02/10 在 `isolation.h/isolation.c` 新增 `housekeeping_runtime_isolated()`、`housekeeping_runtime_isolated_cpu()`、`housekeeping_runtime_isolated_intersects()` 三个在 RCU read lock 下读取 `HK_TYPE_DOMAIN_BOOT` 与 `HK_TYPE_DOMAIN` 差集的 helper；09/10 在 `housekeeping_update()` 释放 cpuset_mutex/cpus_read_lock 后调用 `irq_isolation_update()`，把运行时隔离发布给 genirq 并新增 100 行文档。属 RFC，当日无任何评审回复。
- <a class="article-ref" href="/lkm/2026/12/08/sched-20261208-012-sched-isolation-add-runtime-isolation-helpers.html">sched-20261208-012</a>（今天）：**Kris Pan 发出精简后的 RFC v1（8 补丁；本日缓存仅含 1/8 与 6/8）**。1/8 `sched/isolation: Add runtime isolation helpers` 重发三 helper 并补上 `!CONFIG_CPU_ISOLATION` stub：`housekeeping_runtime_isolated_cpu()` 改为 `housekeeping_test_cpu(cpu, HK_TYPE_DOMAIN_BOOT) && cpu_is_isolated(cpu)`（注释 `cpu_is_isolated()` 仅看 DOMAIN、`nohz_full=` 会清 `KERNEL_NOISE`），仍要求调用者持 RCU read lock 并用 `RCU_LOCKDEP_WARN()` 在 `CONFIG_PROVE_RCU` 下抓漏锁。6/8 `sched/isolation, docs: Enable runtime IRQ isolation` 把 `irq_isolation_update()` 改为**在 `housekeeping_update()` 顶部、紧跟 `housekeeping_publish()` 提交新 mask 之后调用**（使首次启用窗口不跨越后续 `synchronize_rcu()`/workqueue flush；此时只持 `cpuset_top_mutex`，调用仅取 CPU hotplug read lock 包住 static key 更新；CPU hotplug 已通过 `hk_sd_workfn()` 走同一入口）；同时大幅扩写文档（`cpu-isolation.rst` +133 行）、更新 `cgroup-v2.rst` 与 `housekeeping.rst`。本日无 review、无回帖。

## 背景与问题

（承接 <a class="article-ref" href="/lkm/2026/11/30/sched-20261130-005-sched-isolation-add-runtime-isolation-helpers.html">sched-20261130-005</a>）cpuset 的 isolated 分区会在运行时更新 `HK_TYPE_DOMAIN`，而 `HK_TYPE_DOMAIN_BOOT` 仍只反映启动期 `isolcpus=domain` 的 CPU，因此两者之差正好是**运行时被隔离**的 CPU 集合。系列要在不改变启动期 IRQ 语义的前提下，让 genirq 与其它子系统识别并避开这些运行时隔离 CPU：现有内核只有 boot-time housekeeping mask 的笼统查询，缺少「仅运行时隔离」的判定接口；中断亲和性（unmanaged IRQ 的默认放置、affinity hint 等）目前只按 boot-time isolcpus 语义处理，运行时加入隔离分区的 CPU 仍可能收到中断；查询路径需无锁/RCU-safe，更新路径需避免锁序反转。

相比 11-30 的 10 补丁 RFC，今天的 8 补丁版本保留了同样的核心理由（运行时隔离集合 = `HK_TYPE_DOMAIN_BOOT − HK_TYPE_DOMAIN`、不改变 boot-time IRQ 语义），但精简了补丁数、补齐了跨配置 stub，并把运行时隔离向 genirq 的发布时机提前到 `housekeeping_update()` 顶部以关闭首次启用窗口。今天可见的 6/8 文档进一步强调边界：该机制是 best-effort avoidance，不会驱逐分区创建前已放置的中断，用户态需在启动延迟敏感负载前用 `/proc/irq/N/smp_affinity` 迁移并用后重设；CPU hotplug 后同样要重新确认亲和性。

## 技术方案

本日缓存可见的两个补丁（另 6 个补丁与 cover 未入缓存）：

- **1/8 `sched/isolation: Add runtime isolation helpers`**（`include/linux/sched/isolation.h` +27、`kernel/sched/isolation.c` +32）：
  - `void housekeeping_runtime_isolated(struct cpumask *out)`：`cpumask_andnot(out, housekeeping_cpumask(HK_TYPE_DOMAIN_BOOT), housekeeping_cpumask(HK_TYPE_DOMAIN))`；
  - `bool housekeeping_runtime_isolated_cpu(int cpu)`：`housekeeping_test_cpu(cpu, HK_TYPE_DOMAIN_BOOT) && cpu_is_isolated(cpu)`（注释说明 `cpu_is_isolated()` 是 DOMAIN-only，`nohz_full=` 会清 `KERNEL_NOISE`，故不能混用）；
  - `bool housekeeping_runtime_isolated_intersects(const struct cpumask *mask)`：遍历 `mask & boot`，发现不在 `dom` 中的 CPU 即返回 true；
  - 三者均要求 RCU read lock，用 `RCU_LOCKDEP_WARN(!rcu_read_lock_held(), ...)` 在 `CONFIG_PROVE_RCU` 下告警；`!CONFIG_CPU_ISOLATION` 提供清空/恒 false 的 inline stub。设计上只读现有 housekeeping masks，不引入新状态、不改 boot-time IRQ 语义。
- **6/8 `sched/isolation, docs: Enable runtime IRQ isolation`**（`Documentation/admin-guide/cgroup-v2.rst` 11 行、`Documentation/admin-guide/cpu-isolation.rst` +133、`Documentation/core-api/housekeeping.rst` 14 行、`include/linux/sched/isolation.h` 9 行、`kernel/irq/isolation.c` 39 行、`kernel/sched/isolation.c` 8 行；合计 +209/-5）：
  - 在 `housekeeping_update()` 顶部、`housekeeping_publish()` 提交新 mask 后立即调用 `irq_isolation_update()`，使首次启用窗口不跨越 `housekeeping_update()` 里的 `synchronize_rcu()` 与 workqueue flush；调用只取 CPU hotplug read lock 包住 static key 更新，不持其它锁（此时只有 `cpuset_top_mutex`）；CPU hotplug 路径已由 `hk_sd_workfn()` 汇聚到 `housekeeping_update()`，无需第二入口。
  - 不存储运行时隔离集合本身：过滤路径读 live housekeeping masks，更新只测试 live difference 并刷新 static key，不分配 mask；用 mutex 串行化 read-compute-write。没有运行时分区时过滤路径只多一个分支；写分区时打开过滤。接口声明在 `<sched/isolation.h>` 以免 housekeeping 代码包含 `<linux/irq.h>`；`!CONFIG_CPU_ISOLATION` 给空 stub。
  - 文档明确运行时 IRQ 隔离策略：哪些中断会被过滤与 `FILTERABLE`/`PASSTHROUGH` 链、显式 pin 与自动放置的区别、内核关闭的放置窗口（晚期 `request_irq()`、`ndo_open()`/`pci_alloc_irq_vectors()`、ring reset、x86 初始 APIC vector、SR-IOV VF spawn、多 CPU affinity mask、CPU hotplug fallback）、CPU hotplug 行为与线程化中断行为。同时更新 cpuset 分区描述与 housekeeping 锁说明。
  - **边界声明**：只有声明 `IRQCHIP_AFFINITY_FILTERABLE` 的 delivery chip 参与（当前仅 x86 APIC vector chip，GICv3/ITS 尚未启用）；设备到 delivery chip 之间每层需 `IRQCHIP_AFFINITY_FILTERABLE` 或 `IRQCHIP_AFFINITY_PASSTHROUGH`（经通用 `irq_chip_set_affinity_parent()` 转发者无需标记），未标记层会使整条链不参与过滤；per-interrupt debugfs `/sys/kernel/debug/irq/irqs/<number>` 打印 `isolation: filterable` 或 `unfiltered`。内核**不驱逐**分区创建前已放置的中断：用户态需在启动负载前用 `/proc/irq/N/smp_affinity` 迁移，并在 CPU 上线进入分区后重新施加亲和性；自动放置记录 programmed mask，显式请求保持请求不变。属 best-effort，不是硬保证：显式请求、`-ENOSPC` 紧急回退、激活回退及 deferred hardware move（`IRQCHIP_MOVE_DEFERRED`）仍可能把中断投递到隔离 CPU 直到下一次中断完成迁移。
- 与 11-30 版本的主要变化：补丁数 10 → 8；1/8 的 CPU 判定改用 `cpu_is_isolated()` 并补齐 stub；6/8 的 `irq_isolation_update()` 调用点从「释放 cpuset_mutex/cpus_read_lock 后的 `housekeeping_update()` 末尾」移到「`housekeeping_publish()` 之后、`housekeeping_update()` 顶部」，同时把首次启用窗口与锁序说明写清；文档从 102 行扩到 133 行并涵盖过滤链/debugfs/预存中断/回退等更多边界。

## 版本演进与当前进展

*current_version: v1（RFC，2026-12-08，cover `<20261208064413.1613273-1-kris.pan@intel.com>`，8 补丁；本日缓存仅含 1/8 与 6/8）*。

- 2026-11-30：10 补丁 RFC（cover `<20261130033709.2704805-1-kris.pan@intel.com>`），缓存含 02/10 与 09/10；无 review（<a class="article-ref" href="/lkm/2026/11/30/sched-20261130-005-sched-isolation-add-runtime-isolation-helpers.html">sched-20261130-005</a>）。
- **2026-12-08（今天）**：精简为 8 补丁 RFC 重发，缓存收到 1/8（helpers + stub）与 6/8（`irq_isolation_update()` 调用点上移 + 文档扩写）；cover 与另外 6 个补丁未获取到；无 review 回复、无 v2。

## Maintainer 意见与讨论焦点

- 本日缓存中没有维护者或社区成员回帖，未获取到评审意见、无 NAK、无明确反对；sched/isolation、genirq/x86 IRQ 与 cpuset 维护者的态度未知。
- 潜在讨论点（从前两版正文可推断）：`housekeeping_update()` 顶部调用 `irq_isolation_update()` 的锁序（只持 `cpuset_top_mutex` + 内部取 CPU hotplug read lock）与 `housekeeping_publish()`/`synchronize_rcu()`/workqueue flush 的相对位置是否被 genirq 接受；`housekeeping_runtime_isolated_cpu()` 使用 `cpu_is_isolated()`（DOMAIN-only）与 `nohz_full=` 清 `KERNEL_NOISE` 的语义是否与调用者预期一致；仅 x86 APIC vector chip 启用而 GICv3/ITS 未启用的跨架构计划；预存中断不驱逐、`IRQCHIP_MOVE_DEFERRED`、`-ENOSPC` 回退等 best-effort 边界是否满足隔离用户需求。

## 合入评估

*likelihood=unknown*。系列涉及 sched/isolation 与 genirq 两个子系统，改动面较大（发布路径含 static key、IRQ affinity 过滤与大量文档），属 RFC 且本日仅见 8 个补丁中的 2 个、没有任何 review；相比 11-30 版本在 stub 完整性、发布时机与文档边界上更成熟，但 cover 与其余 6 个补丁未获取到，完整性与依赖关系仍不明。*blocking_issues*：① 无任何 review；② cover 与其余 6 个补丁未获取到，系列完整性不明；③ 需 sched/isolation、cpuset 与 genirq/x86 IRQ 维护者确认过滤接口、static key 更新与锁序；④ GICv3/ITS 等平台未启用，跨架构支持待定；⑤ 预存中断与各类回退路径的 best-effort 边界需维护者/用户确认。*next_action*：作者收集 RFC 反馈；等待 sched/isolation、cpuset 与 genirq 维护者评审 API 设计与锁序；补全文档所述的 opt-in 芯片链测试与跨架构计划说明。

## 效果评估

暂无性能或功能测试数据：1/8 只提供 helper（含 `RCU_LOCKDEP_WARN` 防呆与 stub），6/8 改文档与 `housekeeping_update()` 调用点/接口，无 benchmark、无中断迁移实测数字。文档明确该机制为 best-effort avoidance，不构成硬保证；11-30 与今天均无实测数据。

## 我可以参与的点

- **testing**：在 x86（APIC vector chip）上创建/删除 `cpuset.cpus.partition=isolated` 分区，观测 unmanaged IRQ 的有效亲和是否随运行时隔离剔除/恢复，并检查 `/sys/kernel/debug/irq/irqs/<number>` 的 `isolation: filterable`/`unfiltered` 输出；验证 `PROVE_RCU` 下 helper 漏锁告警。
- **testing**：覆盖文档列出的放置窗口（晚期 `request_irq()`、`ndo_open()`/`pci_alloc_irq_vectors()`、SR-IOV VF spawn、CPU hotplug fallback、`IRQCHIP_MOVE_DEFERRED`）以及预存中断不驱逐/需用户态迁移的边界，并记录实际观察结果。
- **review**：核对 `housekeeping_update()` 顶部调用 `irq_isolation_update()` 的锁序与首次启用窗口是否确实不被 `synchronize_rcu()`/workqueue flush 拉长；审 `!CONFIG_CPU_ISOLATION` stub、`RCU_LOCKDEP_WARN` 条件与 `housekeeping_runtime_isolated_cpu()` 用 `cpu_is_isolated()` 的语义边界。
- **discussion**：在 RFC 线程中提出 GICv3/ITS 启用的后续计划、`nohz_full=` 与 `KERNEL_NOISE` 交互的文档说明建议，以及对「不驱逐预存中断、要求 irqbalance 在创建分区前禁用」给出更可操作的检查建议。

## 参考链接

- 本日 RFC cover（未入缓存，msgid 取自回复头）: https://lore.kernel.org/all/20261208064413.1613273-1-kris.pan@intel.com/
- 本日 RFC 1/8: https://lore.kernel.org/all/20261208064413.1613273-2-kris.pan@intel.com/
- 本日 RFC 6/8: https://lore.kernel.org/all/20261208064413.1613273-7-kris.pan@intel.com/
- 前日 RFC cover（未入缓存，msgid 取自回复头）: https://lore.kernel.org/all/20261130033709.2704805-1-kris.pan@intel.com/
- 前日 RFC 02/10: https://lore.kernel.org/all/20261130033709.2704805-3-kris.pan@intel.com/
- 前日 RFC 09/10: https://lore.kernel.org/all/20261130033709.2704805-10-kris.pan@intel.com/
- 其余 6 个补丁与任何 review: 未获取到
