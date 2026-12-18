---
id: sched-20261203-008
date: '2026-12-03'
subject: 'sched/core: keep offline cpus out of core-wide selections'
subsystem: sched
type: fix
status: under_review
severity: high
thread_root_msgid: <20261101221219.118052-1-araoof@amazon.de>
lore_url: https://lore.kernel.org/all/20261203132936.146998-1-araoof@amazon.de/
authors:
- Ahmed Abdelraoof
maintainers_involved:
- Peter Zijlstra
current_version: v1
patch_series:
- version: v1
  msgid: <20261101221219.118052-1-araoof@amazon.de>
  date: '2026-11-01'
  summary: 首轮 core-wide pick 跳过离线 CPU，后续轮以非 NULL core_pick 识别参与者；单轮 forced-idle 排除离线
    CPU
  review_outcome: Peter 建议三处迭代统一一种写法；12-03 作者解释因缺 for_each_cpu_wrap_and()、stable 目标与
    onlining NULL 窗口而暂不统一，等 Peter 意见
upstream_commit: null
fixes_commit: 539f65125d20
merged_branch: null
merge_assessment:
  likelihood: medium
  blocking_issues:
  - Peter 是否接受保持三处不同写法（或要求在 stable 补丁新增 for_each_cpu_wrap_and()/重构）未获答复
  - 作者对第二处 onlining NULL 指针窗口的论述待验证
  - 尚无新版本补丁
  next_action: Peter 回复是否接受折中方案；若接受 Ahmed 重发 v2 走 stable 回合，否则按统一写法重构并验证 hotplug 时序
contribution_opportunities:
- kind: testing
  description: SMT 机上反复 hotplug 并启用 sched_core，用 KASAN/lockdep 验证无 crash，专测 CPU online
    但 task 指针为 NULL 窗口
- kind: review
  description: 核对 sched_core_cpu_starting/set_cpu_online 顺序，判断统一写法是否真会在 onlining 窗口崩溃
- kind: discussion
  description: 推进 Peter 对折中方案回应，并评估独立提交 for_each_cpu_wrap_and() 清理系列
generated_at: '2026-12-03T23:59:00+08:00'
source_email_count: 1
related_articles:
- sched-20261102-005
tags:
- core_sched
- topology
- x86
title: 'sched/core: keep offline cpus out of core-wide selections'
layout: article
---

## TL;DR

本文为增量更新，完整脉络见下。

- <a class="article-ref" href="/lkm/2026/11/02/sched-20261102-005-sched-core-keep-offline-cpus-out-of-core-wide-selections.html">sched-20261102-005</a>：Ahmed Abdelraoof（Amazon）修复 hotplug 期间 core scheduling 的窄竞态：新进 CPU 已加入 sibling 集但尚未把 `rq->core` 指向组 leader 期间，在线 CPU 的 `pick_next_task()` 会错误地读写这个离线 CPU 的 runqueue，导致静默数据破坏乃至 `cookie_equals()` 解引用 NULL 崩溃。方案是在首轮 core-wide pick 中加 `if (!cpu_online(i)) continue;` 跳过离线 CPU，并用得到的非 NULL `rq->core_pick` 标识后续各轮参与 CPU；顺手从单轮 forced-idle 记账里排除离线 CPU。`Fixes: 539f65125d20`（core wide task selection）、`Fixes: bc9ffef31bf5`（simplify core-wide task selection），Cc stable。Peter Zijlstra 已回复，建议三处迭代统一用一种写法、避免一个补丁三种风格。
- sched-20261203（今天）：**Ahmed Abdelraoof 回复 Peter 的「统一三处写法」建议并解释为何维持现状**。对第一处（首轮 `for_each_cpu_wrap` 跳过离线 CPU），他认为可以改成与最后一处一致，但需要新增 `for_each_cpu_wrap_and()` 之类的 helper，而该补丁目标是 `stable@`，因此倾向不引入新 helper；对第二处（后续轮 `for_each_cpu`），他认为改用「依赖 `rq_i->core_pick` 非 NULL」的写法不可行——onlining 新 CPU 时存在一个短窗口：CPU 已 online 但其 task 指针（`rq->core`/对应指针）仍为 NULL，会直接崩溃；若反过来先设置 task 指针再标 online，则会出现「CPU 能运行任务但 group leader 看不见它」的情况（他自己的直觉，未确认）。结尾「Let me know what you think.」等待 Peter 进一步意见；本日无新版本补丁发出。

## 背景与问题

（承接 <a class="article-ref" href="/lkm/2026/11/02/sched-20261102-005-sched-core-keep-offline-cpus-out-of-core-wide-selections.html">sched-20261102-005</a>）CPU hotplug 时 `start_secondary()` 里 `set_cpu_sibling_map()`（ap_starting）先把新 CPU 加入 core-sched sibling 集，随后 `notify_cpu_starting()` 的 `sched_core_cpu_starting()` 才把它的 `rq->core` 指向组 leader，最后才 `set_cpu_online()`。窗口内：在线 CPU o 做 core-wide 选择时碰到「已入 sibling 集但 `rq->core` 未指向 leader」的新 CPU i，只在持有 o 的 rq lock 的情况下调用 `pick_task()` 并写 i 的 `rq->core_pick`（没有持有 i 的 rq lock）；另一种顺序则让 `set_cpu_sibling_map()` 先发布 i，o 第二轮 walk 读到 i 的 NULL `rq->core_pick` 并传进 `cookie_equals()` 解引用崩溃。

Peter 在 11-02 的 review 意见是：首轮、后续轮与单轮 forced-idle 三处分别用了不同的迭代/过滤方式，看起来「 unfortunate to have 3 different ways to iterate in one patch」，建议三处统一像最后一个 hunk 那样用 `rq_i->core_pick` 非 NULL 作为参与标识。今天 Ahmed 的回复就是在解释这两处为何各自保留自己的写法，尤其是 hotplug onlining 窗口的安全性问题。

## 技术方案

（承接 <a class="article-ref" href="/lkm/2026/11/02/sched-20261102-005-sched-core-keep-offline-cpus-out-of-core-wide-selections.html">sched-20261102-005</a>）v1 方案：首轮 core-wide pick 中加 `if (!cpu_online(i)) continue;` 跳过离线 CPU，并用得到的非 NULL `rq->core_pick` 标识后续各轮参与 CPU（online mask 在各轮之间会变）；顺手也从单轮 forced-idle 记账里排除离线 CPU。`Fixes: 539f65125d20` 与 `Fixes: bc9ffef31bf5`，Cc stable。

今日 Ahmed 对 Peter「统一三处写法」建议的逐点回应（无新代码）：

1. **第一处（首轮 `for_each_cpu_wrap` + `!cpu_online(i)` skip）**：理论上可以改成与最后一处一致的写法（统一用 `core_pick` 非 NULL 过滤），但主线没有 `for_each_cpu_wrap_and()`，需要新造迭代器 helper；同时该补丁要进 `stable@`，在 stable 范围引入新 helper 不理想，故不倾向改。
2. **第二处（后续轮 `for_each_cpu` 遍历 `smt_mask`，用非 NULL `rq_i->core_pick` 决定清理/记账）**：他认为不能用统一写法替代——onlining 新 CPU 时存在短暂窗口「CPU 已 online 但它的 task 指针仍为 NULL」，若直接按统一写法访问会崩溃；如果改为先设置 task 指针再标 online，则可能产生新的不一致——CPU 可运行任务但 group leader 看不到它（作者称这是他的直觉）。

## 版本演进与当前进展

*current_version: v1（2026-11-01，`<20261101221219.118052-1-araoof@amazon.de>`，单补丁）*。

- 2026-11-01：Ahmed Abdelraoof 发出 v1；Peter Zijlstra 回复建议三处迭代统一一种写法（<a class="article-ref" href="/lkm/2026/11/02/sched-20261102-005-sched-core-keep-offline-cpus-out-of-core-wide-selections.html">sched-20261102-005</a>）。
- **2026-12-03（今天）**：Ahmed 回复 Peter（In-Reply-To 为 Peter 11-02 的消息 `20261102130728.GI1813469@noisy.programming.kicks-ass.net`），逐点说明三处写法难以统一的原因（缺 `for_each_cpu_wrap_and()`、stable 目标限制、hotplug onlining 的 NULL 指针窗口），等待 Peter 进一步意见；未发新版本。

## Maintainer 意见与讨论焦点

- **Peter Zijlstra（sched 维护者，前日发言）**：要求把首轮、后续轮与 forced-idle 三处迭代统一成一种写法（以 `rq_i->core_pick` 非 NULL 识别参与者），认为一个补丁里三种迭代方式不理想；今日缓存未见其对 Ahmed 解释的回复。
- **Ahmed Abdelraoof（作者）**：今天给出两点技术理由说明为何暂不统一——第一处需新增 `for_each_cpu_wrap_and()` 而补丁针对 stable；第二处若改用 `core_pick` 判断会遇到 onlining 时「CPU 已 online 但 task 指针仍 NULL」的崩溃窗口，反向调整顺序又会造成 group leader 看不到可运行 CPU 的不一致；未收到 Peter 反馈前不再改动。
- 无 NAK。核心未决是 Peter 是否接受「stable 补丁保持三处不同写法、新 helper/重构留作后续」的折中，或坚持要求重构后再合入。

## 合入评估

*likelihood=medium*。竞态真实且在 hotplug 下可导致静默数据破坏或 `cookie_equals()` 崩溃，方向（首轮跳过离线 CPU、后续轮以非 NULL `core_pick` 参与）已被 Peter 认可（他的意见是风格统一而非否定修复）；作者今天的解释也有具体依据（stable 限制与 hotplug 窗口），但尚未获 Peter 确认，补丁仍未进入 tip/sched。

*blocking_issues*：
- Peter 是否接受保持三处不同写法（或接受在 stable 补丁中新增 `for_each_cpu_wrap_and()`/改重构）未获答复；
- 作者对第二处 onlining NULL 指针窗口的论述需被验证（例如在 `sched_core_cpu_starting()`/`set_cpu_online()` 顺序下是否确实无法用统一写法）；
- 尚无新版本补丁。

*next_action*：Peter 回复是否接受折中方案（或指定统一写法的具体要求）；若接受，Ahmed 重发 v2（带 update 说明）并走 stable 回合；若不接受，作者需按 Peter 要求改造三处迭代并补 hotplug 时序验证。

## 效果评估

作者在正文给出竞态时序描述（静默破坏 + `cookie_equals()` NULL 解引用崩溃），未附独立测试数据；今日回复为代码路径/时序分析（onlining 窗口），亦无新增实测数据或性能数字。

## 我可以参与的点

- **testing**：在 SMT 机器上反复 hotplug CPU（含 `sched_core` 启用、多个 core-wide pick 并发），用 KASAN/lockdep 验证 v1 与后续版本无 crash/无数据破坏，并专门测试「CPU online 但 task 指针为 NULL」窗口是否可被触发。
- **review**：审阅「第二处改用 `rq_i->core_pick` 非 NULL 过滤」是否真的会因 onlining 窗口崩溃——核对 `sched_core_cpu_starting()` 与 `set_cpu_online()` 的先后顺序及 `rq->core` 的发布点，给出明确时序图。
- **discussion**：在列表上推进 Peter 对折中方案的回应，并评估是否值得提交一个独立的 `for_each_cpu_wrap_and()` 系列作为后续清理（与 stable 修复解耦）。

## 参考链接

- Ahmed 今日回复（解释三处写法）: https://lore.kernel.org/all/20261203132936.146998-1-araoof@amazon.de/
- Peter Zijlstra 前日 review（被回复消息）: https://lore.kernel.org/all/20261102130728.GI1813469@noisy.programming.kicks-ass.net/
- 原 v1 补丁: https://lore.kernel.org/all/20261101221219.118052-1-araoof@amazon.de/
