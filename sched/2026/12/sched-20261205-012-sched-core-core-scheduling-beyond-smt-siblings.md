# sched/core: Core scheduling beyond SMT siblings

## TL;DR
Ahmed Abdelraoof 发 4 补丁 RFC（base `74ce3843347b`），把 core scheduling 的隔离单位从硬编码的 SMT sibling 集合泛化为可配置隔离单元，并新增 x86 上的 cluster 单元（共享同一 L2 的 CPU 集合），以缓解无 SMT 但多核共享 L2 处理器上的跨核缓存侧信道。**Peter Zijlstra 回复质疑动机**：「And next you want L3? :-( Why are we worried about this L2 thing?」，尚未进入技术细节讨论；合入前景取决于能否说服维护者该威胁模型值得内核支持。

## 背景与问题
按 cover letter（Ahmed Abdelraoof，From 行 `araoof@amazon.com`）：core scheduling 通过「从不把互不信任的任务同时运行在共享微架构状态的 CPU 上」来实现隔离，目前隔离单位硬编码为 SMT sibling 集合。新的处理器可以在两个 core 之间共享 L2 cache 而完全没有 SMT：此时 SMT sibling 集合退化为单个 CPU，core scheduling 无从隔离，但共享 L2 在上层暴露出同类侧信道。

作者提出两类侧信道动机：

- **基于 cache 的通道**（Prime+Probe 等）：若攻击者与受害者可以在少量共享 L2 的 core 上共跑，就存在可靠的跨核通道；把每个 cluster 限制为同 cookie 共驻即可去掉并发前提。跨越上下文切换的攻击仍不在范围内（与 SMT core scheduling 相同）。
- **频域通道**：一个 core 的活动会调制整个 cluster 观察到的时钟，从而在无 cache 流量下泄露信息；本系列不试图缓解该类，列为未来工作。

4 补丁的具体内容在当前缓存中未获取到（仅收到 cover 与 Peter 回复），因此各 patch 的详细实现与 diffstat 未获取到。

## 技术方案
根据 cover letter：系列把 core scheduling 泛化为可配置的隔离单元（configurable isolation unit），并新增对 cluster 单元的支持；在 x86 上 cluster 定义为共享一个 L2 的 CPU 集合。将每个 cluster 约束为 only same-cookie co-residency，以消除无 SMT 但共享 L2 处理器上的跨核 cache 侧信道并发前提。频域类侧信道明确不在本系列缓解范围内（future work）。

各补丁（0/4 封面之外）的实现细节、数据结构与配置接口在当前邮件缓存中未获取到，需待后续版本或列表讨论补充。

## 版本演进与当前进展
*current_version: v1（2026-12-03，`<20261203221307.86078-1-araoof@amazon.de>`，4 补丁 cover）*。

- 2026-12-03：Ahmed Abdelraoof 发出 v1（4 补丁，base-commit `74ce3843347b0fe192e9bf29f46e1a266515defa`）。
- 2026-12-05：Peter Zijlstra 回复质疑其威胁模型与边界（L2 之后是否要 L3、为何要担心 L2），无其他评审意见，作者尚未在缓存中回复。

## Maintainer 意见与讨论焦点
- **Peter Zijlstra（sched 维护者）**：对把 core scheduling 扩展到 SMT sibling 之外持怀疑态度——「And next you want L3? :-( Why are we worried about this L2 thing?」，要求作者说明为什么内核调度器需要解决共享 L2 的跨核侧信道（而非由用户/云平台/虚拟化层或进程放置策略处理）。
- 本日缓存无其他维护者/reviewer 表态，无 NAK 但方向尚未被认可；作者尚未回应。
- 争议焦点：威胁模型是否成立/是否属于调度器职责、隔离单元泛化后的可配置性复杂度与性能开销（这些在缓存中未讨论）。

## 合入评估
*likelihood=low*。仅 4 补丁 cover 与维护者一句质疑可见，维护者明显对该方向是否应进入 core scheduler 持保留态度，且无任何 reviewer 支持；作者尚未回复 Peter 的问题。*blocking_issues*：① 需说服维护者共享 L2 跨核侧信道是否应由 core scheduling 解决（而非 L3 无限扩展问题、由上层策略处理）；② 4 补丁实现细节未在缓存中获取到，无法评估实现复杂度与开销；③ 无 Reviewed-by/Tested-by。*next_action*：作者回复 Peter 的问题并给出威胁模型、适用范围（x86 cluster/L2）、性能开销与配置接口设计，争取维护者先认可方向再迭代。

## 效果评估
暂无效果数据。cover 未给出性能或侧信道量化数据；本日邮件也未提及测试结果。属安全/隔离特性提案，需作者补充攻击模型验证与调度开销数据。

## 我可以参与的点
- **discussion**：在列表协助阐述/质疑「共享 L2 跨核侧信道是否值得由 core scheduling 覆盖」的边界（与 L3、内存侧信道、VM/容器放置策略的分工），并询问作者 cluster 单元在现有拓扑/调度域上的表示方式。
- **review**：向作者索取或审阅 4 补丁的具体实现（隔离单元抽象、x86 L2 cluster 发现、cookie 共驻约束）及其对非 SMT 机器 core scheduling 进出的性能开销。
- **testing**：若有可运行版本，在无 SMT、多核共享 L2 的 x86 硬件上测试 cluster 隔离是否生效以及调度吞吐/延迟开销，并回帖结果。

## 参考链接
- v1 cover: https://lore.kernel.org/all/20261203221307.86078-1-araoof@amazon.de/
- Peter Zijlstra 质疑回复（今天）: https://lore.kernel.org/all/20261205000348.GR2883950@noisy.programming.kicks-ass.net/
- tip-bot commit: 未获取到
- stable backport: 未获取到

---
id: sched-20261205-012
date: '2026-12-05'
subject: "sched/core: Core scheduling beyond SMT siblings"
subsystem: sched
type: feature
status: rfc
severity: none
thread_root_msgid: "<20261203221307.86078-1-araoof@amazon.de>"
lore_url: "https://lore.kernel.org/all/20261203221307.86078-1-araoof@amazon.de/"
authors: [Ahmed Abdelraoof]
maintainers_involved: [Peter Zijlstra]
current_version: v1
patch_series:
  - version: v1
    msgid: "<20261203221307.86078-1-araoof@amazon.de>"
    date: '2026-12-03'
    summary: "4 补丁：core scheduling 隔离单元可配置化，x86 新增共享 L2 的 cluster 单元，缓解无 SMT 机器的跨核 cache 侧信道；频域通道不在范围"
    review_outcome: "Peter Zijlstra 质疑动机（Why are we worried about this L2 thing?），无其他评审"
upstream_commit: null
fixes_commit: null
merged_branch: null
merge_assessment:
  likelihood: low
  blocking_issues:
    - "需说服维护者共享 L2 跨核侧信道是否应由 core scheduling 解决（而非 L3 追逐或上层策略）"
    - "4 补丁实现细节在当前缓存未获取到，复杂度与开销无法评估"
    - "无任何 Reviewed-by/Tested-by"
  next_action: "作者回复 Peter 对威胁模型/适用范围的质疑，补充实现细节、性能开销与安全验证后争取方向认可"
contribution_opportunities:
  - kind: discussion
    description: "在列表讨论共享 L2 跨核侧信道与 L3/内存侧信道/上层放置策略的边界，以及 cluster 在现有拓扑/调度域的表示"
  - kind: review
    description: "索取并审阅 4 补丁的隔离单元抽象、x86 L2 cluster 发现与 cookie 共驻约束及调度开销"
  - kind: testing
    description: "在无 SMT、多核共享 L2 的 x86 硬件测试 cluster 隔离生效与性能开销"
generated_at: "2026-12-05T23:59:00+08:00"
source_email_count: 1
related_articles: []
tags: [core_sched, topology, x86]
---
