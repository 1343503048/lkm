# sched/core: Core scheduling beyond SMT siblings

## TL;DR

Ahmed Abdelraoof（补丁作者含 Anselm Busse，Amazon）发 4 补丁系列，把 core scheduling 的隔离单元从写死的 `cpu_smt_mask()` 泛化为可配置的 `sched_core_isolation_mask()`，并新增 `cluster` 单元（x86 上是共享 L2 的那组 CPU），以覆盖「两个 core 共享 L2 但无 SMT」处理器上 core scheduling 目前无事可做的空白。系列包含骨架重构（patch 1）、超过 8 个 CPU 的锁子类绕行（patch 2）、`sched_core_unit_present` 静态键门控 `prctl(PR_SCHED_CORE)`（patch 3）与 `sched_core_unit={smt|cluster}` 启动参数（patch 4）。无 benchmark、无 review，刚发出。

## 背景与问题

core scheduling 通过「绝不让互不信任的任务同时运行于共享微架构状态的 CPU」来隔离任务，但目前隔离单元硬编码为 SMT sibling 集合（`cpu_smt_mask()`）。新处理器可以在两个 core 之间共享 L2 而完全不提供 SMT；在那类机器上 SMT sibling 集合退化为单个 CPU，core scheduling 失去隔离对象，而共享 L2 暴露了同一类侧信道，只是高了一层。

系列动机覆盖两类侧信道：

- **缓存类信道（Prime+Probe 等）**：若攻击者与受害者能以少量 core 共享 L2 并发运行，就存在可用的跨核信道；把每个 cluster 限制为同 cookie 共驻即可消除该并发前提。跨上下文切换的攻击仍不在范围内（与 SMT core scheduling 一致）。
- **频域信道**：一个 core 的活动会调制整个 cluster 看到的时钟，无需任何缓存流量即可泄漏信息；本系列**不**尝试缓解该类，列为未来工作。

系列基于 `base-commit: 74ce3843347b0fe192e9bf29f46e1a266515defa`。

## 技术方案

4 个补丁（kernel/sched/core.c、kernel/sched/sched.h、kernel/sched/core_sched.c、Documentation/admin-guide/kernel-parameters.txt）：

1. **`sched/core: Decouple the core scheduling unit from cpu_smt_mask`**（作者 Anselm Busse）：新增单一入口 `static inline const struct cpumask *sched_core_isolation_mask(int cpu)`（此刻直接返回 `cpu_smt_mask(cpu)`，无功能变化），并把所有 core scheduling 使用者改成它：`sched_core_lock()`/`sched_core_unlock()` 的加解锁遍历、`__sched_core_flip()` 的 `sched_core_mask` 剔除逻辑、`sched_core_cpu_starting()`/`sched_core_cpu_deactivate()` 的 leader 选举与校验、`for_each_core_cpu()`/`for_each_core_cpu_wrap()` 宏、`sched_core_cookie_match()` 的空闲判定。同时更新 `sched.h` 中「上线 CPU 在进入 `sched_core_cpu_starting()` 之前不能当作 core 一部分」的注释。
2. **`sched/core: Nest the isolation unit rq locks under one lock for lockdep`**：lockdep 对同类锁的 subclass 只有 `MAX_LOCKDEP_SUBCLASSES`（8）个，单元宽于 8 个 CPU 时会超限（作者在 QEMU 自定义拓扑上测 L2 策略时遇到）。改为把单元中第一个 CPU 的 rq lock 以 `SCHED_CORE_NEST_SUBCLASS`（`SINGLE_DEPTH_NESTING + 1`）单独取，其余 rq lock 用 `raw_spin_lock_nest_lock(&cpu_rq(t)->__lock, &first->__lock)` 嵌在其下：`sched_core_lock()` 用 `raw_spin_lock_irqsave_nested()` 取 first、再嵌套其余；`sched_core_unlock()` 对称释放。作者注明思路来自 KVM `e4a454ced74c`（kvm_lock_all_vcpus，用已有锁做 nest lock）与 raid5 `566c09c53455`（把第一个锁拆成自己的 subclass）。
3. **`sched/core: Gate core scheduling on the isolation unit`**（作者 Anselm Busse）：`prctl(PR_SCHED_CORE)` 在没有 `sched_smt_present` 时返回 `-ENODEV`；隔离单元可比 SMT 更宽后，无 SMT 的机器也应能用 core scheduling。新增静态键 `sched_core_unit_present`，在单元里第二个 CPU 上线（`cpumask_weight(sched_core_isolation_mask(cpu)) == 2`）时加计数、缩回两个时减计数，使任意宽度的单元都保持引用计数平衡（当单元等于 SMT 时与 `sched_smt_present` 精确一致）；`sched_core_share_pid()` 改用 `sched_core_unit_active()` 判断。`sched_smt_present` 保留，因为它仍用于报告 SMT 相关漏洞（TAA、L1TF 等）。`sched_cpu_activate()`/`sched_cpu_deactivate()` 分别调用 `sched_core_unit_present_inc/dec()`。
4. **`sched/core: Support L2 cache isolation`**（作者 Anselm Busse）：新增 `early_param("sched_core_unit", ...)`，取值 `smt`（默认）或 `cluster`（使用 `topology_cluster_cpumask()`；x86 上是共享 L2 的 CPU 集合），非法值 `pr_warn` 后回退 smt；`sched_core_isolation_mask()` 在 cluster 模式下返回 `topology_cluster_cpumask(cpu)`。`late_initcall(sched_core_unit_check)` 在选了 `cluster` 但没有任何单元宽于 1 个 CPU 时告警「no clusters reported, core scheduling unavailable」。文档在 `kernel-parameters.txt` 增加 `sched_core_unit=`（`[KNL,EARLY]`，并指向 `Documentation/admin-guide/hw-vuln/core-scheduling.rst`）。注释说明 x86 的 `topology_cluster_cpumask()` 即 `cpu_l2c_shared_mask()`，由 CPUID leaf 4 的 L2 描述符构造（只要每 package 多于一个 core 即可用），因此 cluster 单元不依赖 `CONFIG_SCHED_CLUSTER` 或实际存在 cluster sched domain。

关键取舍：一个单元的所有 CPU 共用一把 rq lock，因此更宽的单元是「以锁竞争换隔离」；`sched_smt_present` 不替换而另立键，避免影响漏洞报告路径；单元类型用 early_param 而非 sysfs，因为必须在 `sched_core_cpu_starting()` 选出 `rq->core` leader 之前确定。

## 版本演进与当前进展

*current_version: v1（2026-12-04 收到，`<20261203221307.86078-1-araoof@amazon.de>`，4 补丁）*。v1 刚发出，当日缓存中无任何 review 意见，也无 v2。

## Maintainer 意见与讨论焦点

暂无维护者/资深成员表态（本日缓存仅含 cover 与 4 封补丁，未见 Peter Zijlstra、Ingo Molnar、Joel Fernandes 等 core scheduling 相关维护者回复）。无 NAK，无已暴露的分歧。系列自述的待评审点包括：`sched_core_isolation_mask()` 这一抽象是否可接受、lockdep 嵌套锁的绕行方式、`sched_core_unit_present` 与 `sched_smt_present` 的分工，以及 `cluster` 名称与 `topology_cluster_cpumask()` 在无 `CONFIG_SCHED_CLUSTER` 时的可用性。

## 合入评估

*likelihood=unknown*。方向清晰、分 4 步递进（引入抽象→解 lockdep 限制→放开 prctl 门控→提供 cluster 单元与参数），且无行为变化的前两步可独立评审；但（a）完全无 review；（b）core scheduling 的用户态语义（`PR_SCHED_CORE` 在无 SMT 机器上突然可用）与 ABI/文档影响需维护者确认；（c）文档与安全口径（`Documentation/admin-guide/hw-vuln/core-scheduling.rst`、漏洞报告用的 `sched_smt_present`）需要 security 侧审阅；（d）无性能数据支撑「以锁竞争换隔离」的代价。*blocking_issues*：① 无 review；② 需澄清 `sched_core_unit_present` 与 `sched_smt_present` 的语义边界及对漏洞报告的影响；③ `cluster` 单元带来的锁竞争与调度延迟未量化；④ 需确认 `topology_cluster_cpumask()` 在各架构（非 x86）上的语义。*next_action*：等 sched/core 维护者评审；作者可补一份最坏情况（大 cluster、多任务）的锁竞争与延迟数据，并在 cover 中明确非 x86 上 `cluster` 的语义。

## 效果评估

无性能数据、无 benchmark。作者给出的是安全论证：缓存类侧信道在「每 cluster 同 cookie 共驻」后失去并发前提；频域信道明确不在本系列范围内（未来工作）。`sched_core_unit_check()` 的告警与 `sched_core_unit=` 参数均为静态/启动期行为。lockdep 相关的收益是修复 QEMU 自定义拓扑下宽于 8 CPU 单元的 `MAX_LOCKDEP_SUBCLASSES` 溢出（作者称在 QEMU 自定义拓扑测试 L2 策略时观察到），但未给出具体 lockdep 输出。

## 我可以参与的点

- **testing**：在真机（如共享 L2 的双核无 SMT 处理器、以及常规 SMT 机器）上验证 `sched_core_unit=smt|cluster` 的启动日志、`prctl(PR_SCHED_CORE)` 返回值变化；并在 >8 CPU 的 cluster 上确认 lockdep 不再报 subclass 溢出。
- **review**：审阅 `sched_core_isolation_mask()` 替换点是否完整（`sched_core` 之外是否还有直接用 `cpu_smt_mask()` 做 cookie 隔离的地方），以及 `sched_core_unit_present` 在 CPU hotplug 反复上线/下线时的引用计数对称性。
- **discussion**：在邮件列表提出两个问题——`cluster` 模式下共用一把 rq lock 的锁竞争代价（尤其大 L2 共享的处理器）、非 x86 架构上 `topology_cluster_cpumask()` 与 `sched_core_unit=cluster` 的含义；并建议补一份 `make htmldocs`/security 文档更新。
- **extend**：频域信道被列为未来工作，可在现有抽象上讨论是否需要额外的拓扑约束接口（例如只做物理 CPU 配对限制）。

## 参考链接

- cover (0/4): https://lore.kernel.org/all/20261203221307.86078-1-araoof@amazon.de/
- patch 1/4: https://lore.kernel.org/all/20261203221307.86078-2-araoof@amazon.de/
- patch 2/4: https://lore.kernel.org/all/20261203221307.86078-3-araoof@amazon.de/
- patch 3/4: https://lore.kernel.org/all/20261203221307.86078-4-araoof@amazon.de/
- patch 4/4: https://lore.kernel.org/all/20261203221307.86078-5-araoof@amazon.de/
- tip-bot commit: 未获取到
- stable backport: 未获取到

---
id: sched-20261204-009
date: '2026-12-04'
subject: "sched/core: Core scheduling beyond SMT siblings"
subsystem: sched
type: feature
status: under_review
severity: none
thread_root_msgid: "<20261203221307.86078-1-araoof@amazon.de>"
lore_url: "https://lore.kernel.org/all/20261203221307.86078-1-araoof@amazon.de/"
authors: [Ahmed Abdelraoof, Anselm Busse]
maintainers_involved: []
current_version: v1
patch_series:
  - version: v1
    msgid: "<20261203221307.86078-1-araoof@amazon.de>"
    date: '2026-12-04'
    summary: "4 补丁：抽 sched_core_isolation_mask()、lockdep 嵌套 rq 锁、sched_core_unit_present 门控 prctl、新增 sched_core_unit={smt|cluster} 启动参数"
    review_outcome: "暂无 review"
upstream_commit: null
fixes_commit: null
merged_branch: null
merge_assessment:
  likelihood: unknown
  blocking_issues:
    - "无任何 review"
    - "sched_core_unit_present 与 sched_smt_present 的语义边界及对漏洞报告的影响待确认"
    - "cluster 单元共用 rq lock 的锁竞争与延迟未量化"
    - "非 x86 架构上 topology_cluster_cpumask() 的语义需确认"
  next_action: "等 sched/core 维护者评审；作者补锁竞争/延迟数据并明确非 x86 语义"
contribution_opportunities:
  - kind: testing
    description: "在共享 L2 无 SMT 真机与常规 SMT 机器上验证 sched_core_unit=smt|cluster 与 prctl 返回值，>8 CPU cluster 上确认无 lockdep 溢出"
  - kind: review
    description: "核查 sched_core_isolation_mask() 替换是否完整及 sched_core_unit_present 的 hotplug 对称性"
  - kind: discussion
    description: "提出 cluster 模式 rq 锁竞争代价与非 x86 语义问题"
  - kind: extend
    description: "在现有抽象上讨论频域信道所需的额外拓扑约束接口"
generated_at: "2026-12-04T23:59:00+08:00"
source_email_count: 5
related_articles: []
tags: [core_sched, topology, x86]
---
