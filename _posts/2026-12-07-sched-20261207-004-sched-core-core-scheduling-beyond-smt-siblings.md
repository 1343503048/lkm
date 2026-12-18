---
id: sched-20261207-004
date: '2026-12-07'
subject: 'sched/core: Core scheduling beyond SMT siblings'
subsystem: sched
type: feature
status: under_review
severity: low
thread_root_msgid: <20261203221307.86078-1-araoof@amazon.de>
lore_url: https://lore.kernel.org/all/20261203221307.86078-1-araoof@amazon.de/
authors:
- Ahmed Abdelraoof
- Anselm Busse
maintainers_involved:
- Peter Zijlstra
current_version: v1
patch_series:
- version: v1
  msgid: <20261203221307.86078-1-araoof@amazon.de>
  date: '2026-12-03'
  summary: 4 补丁：抽 sched_core_isolation_mask()、lockdep 嵌套 rq 锁、sched_core_unit_present
    门控 prctl、新增 sched_core_unit={smt|cluster} 启动参数
  review_outcome: 12-04 无 review；12-05 Peter 质疑 L2/L3 动机；12-07 Li kunyu 问性能与 L2/L3、Peter
    要求硬件/侧信道/开销数字并表示不愿 core sched 扩张
upstream_commit: null
fixes_commit: null
merged_branch: null
merge_assessment:
  likelihood: low
  blocking_issues:
  - 缺具体硬件、侧信道类别与带宽/开销量化数据（Peter 要求 sell with numbers）
  - 「无 SMT 共享 L2 是新场景」的动机被维护者否定，需重新论证
  - 未回答 SMT disabled/unsupported 机器上的性能影响与为何不覆盖 L3
  - 宽 cluster 的 rq lock 合并锁竞争未量化
  next_action: 作者补目标硬件、侧信道带宽与性能开销数据并回应 L2/L3 与性能质疑；否则系列难以推进
contribution_opportunities:
- kind: testing
  description: 在无 SMT 但共享 L2 的真实 x86/arm64 平台上测核心调度开销与跨核缓存侧信道带宽，补维护者要求的数字
- kind: review
  description: 审阅 isolation unit 抽象替换是否完整、lockdep nest lock 正确性与 sched_core_unit_present
    hotplug 对称性
- kind: discussion
  description: 回应性能/L3 问题并讨论 L2-only 威胁模型及与维护者对 core scheduling 价值的保留意见如何调和
generated_at: '2026-12-07T23:59:00+08:00'
source_email_count: 2
related_articles:
- sched-20261204-009
- sched-20261205-012
tags:
- core_sched
- hyperthreading
- x86
title: 'sched/core: Core scheduling beyond SMT siblings'
layout: article
---

## TL;DR

本文为增量更新，完整脉络见下。

- <a class="article-ref" href="/lkm/2026/12/04/sched-20261204-009-sched-core-core-scheduling-beyond-smt-siblings.html">sched-20261204-009</a>：Ahmed Abdelraoof（补丁作者含 Anselm Busse，Amazon）发 4 补丁系列，把 core scheduling 的隔离单元从写死的 `cpu_smt_mask()` 泛化为可配置的 `sched_core_isolation_mask()`，并新增 `cluster` 单元（x86 上是共享 L2 的那组 CPU），以覆盖「两个 core 共享 L2 但无 SMT」处理器上 core scheduling 目前无事可做的空白。系列包含骨架重构（patch 1）、超过 8 个 CPU 的锁子类绕行（patch 2）、`sched_core_unit_present` 静态键门控 `prctl(PR_SCHED_CORE)`（patch 3）与 `sched_core_unit={smt|cluster}` 启动参数（patch 4）。无 benchmark、无 review，刚发出。
- <a class="article-ref" href="/lkm/2026/12/05/sched-20261205-012-sched-core-core-scheduling-beyond-smt-siblings.html">sched-20261205-012</a>：Ahmed Abdelraoof 发 4 补丁 RFC（base `74ce3843347b`），把 core scheduling 的隔离单位从硬编码的 SMT sibling 集合泛化为可配置隔离单元，并新增 x86 上的 cluster 单元（共享同一 L2 的 CPU 集合），以缓解无 SMT 但多核共享 L2 处理器上的跨核缓存侧信道。**Peter Zijlstra 回复质疑动机**：「And next you want L3? :-( Why are we worried about this L2 thing?」，尚未进入技术细节讨论；合入前景取决于能否说服维护者该威胁模型值得内核支持。
- sched-20261207（今天）：缓存中两条新回复——Li kunyu 审阅后提问：① 该系列在 SMT disabled/unsupported 机器上的性能影响多大；② 如 Peter 所说，是否只关心 L2 安全而不考虑 L3。**Peter Zijlstra 进一步质疑**：指出共享 L2 并非新硬件特性（Intel Atom Silvermont 十余年前就有，Core 2 Quad Kentsfield 2006 为 2×2 共享 L2，Gemini 称 Power4 约 2001 年即共享 L2），要求作者给出「what actual hardware you care about and what exact side-channels and why we suddenly care」、「what side-channel bandwidth you are talking about vs what observed overheads on what hardware」，并明确表示「Please, sell me this thing with numbers, because as you might well know, I don't particularly like core sched very much and would rather see it go than grow.」无新版本补丁，无作者答复。

## 背景与问题

（承接 <a class="article-ref" href="/lkm/2026/12/04/sched-20261204-009-sched-core-core-scheduling-beyond-smt-siblings.html">sched-20261204-009</a> / <a class="article-ref" href="/lkm/2026/12/05/sched-20261205-012-sched-core-core-scheduling-beyond-smt-siblings.html">sched-20261205-012</a>）core scheduling 通过「绝不让互不信任的任务同时运行于共享微架构状态的 CPU」来隔离任务，但目前隔离单元硬编码为 SMT sibling 集合（`cpu_smt_mask()`）。作者指出新处理器可以在两个 core 之间共享 L2 而完全不提供 SMT；在那类机器上 SMT sibling 集合退化为单个 CPU，core scheduling 失去隔离对象，而共享 L2 在上了一层暴露同类侧信道。

系列动机覆盖两类侧信道（cover 原文引用）：

- **缓存类信道（Prime+Probe 等）**：若攻击者与受害者能以少量 core 共享 L2 并发运行，就存在可用的跨核信道；把每个 cluster 限制为同 cookie 共驻即可消除该并发前提。跨上下文切换的攻击仍不在范围内（与 SMT core scheduling 一致）。
- **频域信道**：一个 core 的活动会调制整个 cluster 看到的时钟，无需任何缓存流量即可泄漏信息；本系列**不**尝试缓解该类，列为未来工作。

系列基于 `base-commit: 74ce3843347b0fe192e9bf29f46e1a266515defa`。此前 12-04 发出时完全无 review；12-05 Peter Zijlstra 已质疑「And next you want L3? :-( Why are we worried about this L2 thing?」，认为需要说明为什么内核调度器要解决共享 L2 的跨核侧信道（而非由用户/云平台/虚拟化层或进程放置策略处理）。今日 Peter 更进一步指出共享 L2 的硬件（Atom Silvermont、Core 2 Quad Kentsfield、Power4）已存在多年，要求量化威胁与开销；Li kunyu 则从性能与 L2/L3 范围提出问题。

## 技术方案

（承接 <a class="article-ref" href="/lkm/2026/12/04/sched-20261204-009-sched-core-core-scheduling-beyond-smt-siblings.html">sched-20261204-009</a> / <a class="article-ref" href="/lkm/2026/12/05/sched-20261205-012-sched-core-core-scheduling-beyond-smt-siblings.html">sched-20261205-012</a>）4 个补丁（`kernel/sched/core.c`、`kernel/sched/sched.h`、`kernel/sched/core_sched.c`、`Documentation/admin-guide/kernel-parameters.txt`）：

1. **`sched/core: Decouple the core scheduling unit from cpu_smt_mask`**（Anselm Busse）：新增单一入口 `static inline const struct cpumask *sched_core_isolation_mask(int cpu)`（初期直接返回 `cpu_smt_mask(cpu)`，无功能变化），把所有 core scheduling 使用者改为调用它：`sched_core_lock()`/`sched_core_unlock()` 的加解锁遍历、`__sched_core_flip()` 的 `sched_core_mask` 剔除逻辑、`sched_core_cpu_starting()`/`sched_core_cpu_deactivate()` 的 leader 选举与校验、`for_each_core_cpu()`/`for_each_core_cpu_wrap()` 宏、`sched_core_cookie_match()` 的空闲判定；并更新 `sched.h` 中「上线 CPU 在进入 `sched_core_cpu_starting()` 之前不能当作 core 一部分」的注释。
2. **`sched/core: Nest the isolation unit rq locks under one lock for lockdep`**：lockdep 对同类锁的 subclass 只有 `MAX_LOCKDEP_SUBCLASSES`（8）个，单元宽于 8 个 CPU 时会超限（作者在 QEMU 自定义拓扑上测 L2 策略时遇到）。改为把单元中第一个 CPU 的 rq lock 以 `SCHED_CORE_NEST_SUBCLASS`（`SINGLE_DEPTH_NESTING + 1`）单独取，其余 rq lock 用 `raw_spin_lock_nest_lock(&cpu_rq(t)->__lock, &first->__lock)` 嵌在其下：`sched_core_lock()` 用 `raw_spin_lock_irqsave_nested()` 取 first、再嵌套其余；`sched_core_unlock()` 对称释放。思路来自 KVM `e4a454ced74c` 与 raid5 `566c09c53455`。
3. **`sched/core: Gate core scheduling on the isolation unit`**（Anselm Busse）：`prctl(PR_SCHED_CORE)` 在没有 `sched_smt_present` 时返回 `-ENODEV`；隔离单元可比 SMT 更宽后，无 SMT 的机器也应能用 core scheduling。新增静态键 `sched_core_unit_present`，在单元里第二个 CPU 上线（`cpumask_weight(sched_core_isolation_mask(cpu)) == 2`）时加计数、缩回两个时减计数，使任意宽度单元保持引用计数平衡（单元等于 SMT 时与 `sched_smt_present` 精确一致）；`sched_core_share_pid()` 改用 `sched_core_unit_active()` 判断。`sched_smt_present` 保留用于报告 SMT 相关漏洞（TAA、L1TF 等）；`sched_cpu_activate()`/`sched_cpu_deactivate()` 分别调用 `sched_core_unit_present_inc/dec()`。
4. **`sched/core: Support L2 cache isolation`**（Anselm Busse）：新增 `early_param("sched_core_unit", ...)`，取值 `smt`（默认）或 `cluster`（使用 `topology_cluster_cpumask()`；x86 上是共享 L2 的 CPU 集合），非法值 `pr_warn` 后回退 smt；`sched_core_isolation_mask()` 在 cluster 模式下返回 `topology_cluster_cpumask(cpu)`。`late_initcall(sched_core_unit_check)` 在选了 `cluster` 但没有任何单元宽于 1 个 CPU 时告警「no clusters reported, core scheduling unavailable」；文档在 `kernel-parameters.txt` 增加 `sched_core_unit=`（`[KNL,EARLY]`，指向 `Documentation/admin-guide/hw-vuln/core-scheduling.rst`）。注释说明 x86 的 `topology_cluster_cpumask()` 即 `cpu_l2c_shared_mask()`，由 CPUID leaf 4 的 L2 描述符构造，因此 cluster 单元不依赖 `CONFIG_SCHED_CLUSTER` 或实际存在 cluster sched domain。

关键取舍：一个单元的所有 CPU 共用一把 rq lock，因此更宽的单元是「以锁竞争换隔离」；`sched_smt_present` 不替换而另立键，避免影响漏洞报告路径；单元类型用 early_param 而非 sysfs，因为必须在 `sched_core_cpu_starting()` 选出 `rq->core` leader 之前确定。

## 版本演进与当前进展

*current_version: v1（2026-12-03，`<20261203221307.86078-1-araoof@amazon.de>`，4 补丁；base-commit `74ce3843347b0fe192e9bf29f46e1a266515defa`）*。

- 2026-12-03/04：Ahmed Abdelraoof（与 Anselm Busse）发出 v1；12-04 缓存含 cover 与 4 封补丁，当日无 review（<a class="article-ref" href="/lkm/2026/12/04/sched-20261204-009-sched-core-core-scheduling-beyond-smt-siblings.html">sched-20261204-009</a>）。
- 2026-12-05：Peter Zijlstra 回复质疑 L2/L3 动机（「And next you want L3? :-( Why are we worried about this L2 thing?」），无其他评审，作者未回复（<a class="article-ref" href="/lkm/2026/12/05/sched-20261205-012-sched-core-core-scheduling-beyond-smt-siblings.html">sched-20261205-012</a>）。
- **2026-12-07（今天）**：Li kunyu 提出性能影响与 L2/L3 范围两个问题；Peter Zijlstra 进一步要求具体硬件、侧信道、带宽与开销数字，并重申不喜欢 core scheduling、宁愿它消失而非扩张。无新版本、无作者回复。

## Maintainer 意见与讨论焦点

- **Peter Zijlstra（sched 维护者）**：12-05 质疑「And next you want L3? :-( Why are we worried about this L2 thing?」；今天进一步反驳「共享 L2 是新处理器特性」的前提（Intel Atom Silvermont 十余年前、Core 2 Quad Kentsfield 2006、Power4 ~2001），要求「details about what actual hardware you care about and what exact side-channels and why we suddenly care」，并问「what side-channel bandwidth are you talking about vs what observed overheads on what hardware」；明确表示「Please, sell me this thing with numbers, because as you might well know, I don't particularly like core sched very much and would rather see it go than grow.」— 强烈怀疑/反对扩张方向，尚无正式 NAK。
- **Li kunyu（社区 reviewer）**：审阅 cover 与 patch 后认可理解其 approach，但提出性能是主要担忧：① SMT 关闭或不支持的机器上实际性能影响多大；② 如 Peter 所说，是否只关心 L2 安全而不考虑 L3。
- **Ahmed Abdelraoof / Anselm Busse（作者）**：本日未回复此前与今日的质疑；无其他维护者表态。
- 争议焦点：L2 共享跨核侧信道是否应由 core scheduling 处理（是否无限扩展到 L3）、目标硬件/威胁模型/带宽与开销量化、无 SMT 机器上 cluster 级同 cookie 共驻的性能代价、lockdep 绕行与 ABI/文档/安全口径影响。

## 合入评估

*likelihood=low*。系列动机被核心维护者连续质疑，Peter 明确要求用具体硬件与量化数字证明价值并表露出对 core scheduling 扩张的强烈保留；目前无性能数据、无威胁模型量化、无作者对质疑的回应，且 L2 共享 vs L3 的边界未澄清。*blocking_issues*：① 缺具体硬件、侧信道类别与带宽/开销量化数据（Peter 明确提出「sell me this thing with numbers」）；② 「共享 L2 无 SMT 是新场景」的动机被维护者否定，需重新论证；③ Li kunyu 的性能影响问题未答（尤其 SMT disabled/unsupported 机器）与 L3 范围未说明；④ patch 2 的 rq lock 合并在宽 cluster 上的锁竞争未量化。*next_action*：作者给出目标硬件、侧信道带宽与观测开销的对比数据并回应性能与 L3 问题；若无法给出有说服力的数字，系列很可能不会被推进。

## 效果评估

暂无效果数据。系列只有定性的侧信道论证（Prime+Probe 类跨核信道、频域信道不缓解）；作者未提供性能/吞吐/侧信道带宽数字，也未给 benchmark；lockdep 相关只提到在 QEMU 自定义拓扑测试 L2 策略时观察到宽于 8 CPU 单元的 `MAX_LOCKDEP_SUBCLASSES` 超限，但未给出具体 lockdep 输出。Peter 今日明确要求数字而当前邮件未提供；此前 12-04-012 文章也指出无性能数据。

## 我可以参与的点

- **testing**：在无 SMT 但多核共享 L2 的实际硬件（如共享 L2 cluster 的 x86 或 arm64 平台）上测量 `sched_core_unit=cluster` 开启前后的锁竞争/调度延迟/吞吐开销，以及同 cookie/异 cookie 共驻时的缓存侧信道带宽，回帖补齐维护者要求的数字。
- **review**：审阅 4 个补丁的 `sched_core_isolation_mask()` 替换是否完整（是否还有直接用 `cpu_smt_mask()` 做 cookie 隔离的位置）、lockdep nest lock 方案在宽 cluster 上的正确性、以及 `sched_core_unit_present` 引用计数在 hotplug 下的对称性。
- **discussion**：回应 Li kunyu 的性能/L3 问题与 Peter 的威胁模型质疑，讨论只保护 L2 不保护 L3 是否自洽，以及该扩展与维护者对 core scheduling 整体价值的保留意见如何调和。

## 参考链接

- v1 cover: https://lore.kernel.org/all/20261203221307.86078-1-araoof@amazon.de/
- patch 1/4: https://lore.kernel.org/all/20261203221307.86078-2-araoof@amazon.de/
- patch 2/4: https://lore.kernel.org/all/20261203221307.86078-3-araoof@amazon.de/
- patch 3/4: https://lore.kernel.org/all/20261203221307.86078-4-araoof@amazon.de/
- patch 4/4: https://lore.kernel.org/all/20261203221307.86078-5-araoof@amazon.de/
- Li kunyu 回复（今天）: https://lore.kernel.org/all/1a76a86c-a0c1-c733-a419-e155278a7a16@open-hieco.net/
- Peter Zijlstra 回复（今天）: https://lore.kernel.org/all/20261207143823.GR2669272@noisy.programming.kicks-ass.net/
- Peter Zijlstra 12-05 回复（被引用）: https://lore.kernel.org/all/20261205000348.GR2883950@noisy.programming.kicks-ass.net/
- tip-bot commit / stable backport: 未获取到
