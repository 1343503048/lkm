---
id: sched-20261204-013
date: '2026-12-04'
subject: Hierarchical Constant Bandwidth Server
subsystem: sched
type: feature
status: rfc
severity: none
thread_root_msgid: <20261109163616.195264-1-yurand2000@gmail.com>
lore_url: https://lore.kernel.org/all/20261109163616.195264-1-yurand2000@gmail.com/
authors:
- Yuri Andriaccio
- Luca Abeni
maintainers_involved:
- Sebastian Andrzej Siewior
current_version: v7
patch_series:
- version: v7
  msgid: <20261109163616.195264-1-yurand2000@gmail.com>
  date: '2026-11-10'
  summary: 29 补丁：dl-server 化 rt-cgroup 带宽，集成 cpuset/hotplug/multi-cpu，非特权 FIFO/RR
  review_outcome: 11-10 当日无评审；12-04 Sebastian 质疑 RT_GROUP_SCHED 去留与命名/ABI 定位，Luca
    回应可改
upstream_commit: null
fixes_commit: null
merged_branch: null
merge_assessment:
  likelihood: unknown
  blocking_issues:
  - RT_GROUP_SCHED 是否保留、HCBS 是否另起名称与 sysfs 全局开关（维护者建议新机制显式声明）
  - 旧 RT_GROUP_SCHED 接口到 HCBS 的迁移/兼容性说明缺失
  - 需 RT + deadline 维护者逐条评审 29 个补丁，目前仅触及 patch 06/15
  next_action: 作者回应定位问题（改名/开关方案与兼容性表），继续请求逐补丁评审并发 v8
contribution_opportunities:
- kind: discussion
  description: 整理旧 RT_GROUP_SCHED 接口到 HCBS 的对照表，帮助收敛能否无缝切换的问题
- kind: review
  description: 审阅 patch 06/15 与 cgroup-v2 接口命名及 ABI 文档，提出满足显式声明要求的命名建议
- kind: testing
  description: 验证 cpu.rt.max per-cpu override、hotplug 带宽保持与非特权 FIFO/RR 隔离
generated_at: '2026-12-04T23:59:00+08:00'
source_email_count: 4
related_articles:
- sched-20261110-007
tags:
- rt
- deadline
- dl_server
- cgroup
- rt_bandwidth
title: Hierarchical Constant Bandwidth Server
layout: article
---

## TL;DR

本文为增量更新，完整脉络见下。

- <a class="article-ref" href="/lkm/2026/11/10/sched-20261110-007-hierarchical-constant-bandwidth-server.html">sched-20261110-007</a>：Yuri Andriaccio 发第 7 版 RFC（29 补丁），用层次化 Constant Bandwidth Server（HCBS）替换现有 `RT_GROUP_SCHED` 机制，为 rt-cgroup 提供理论上更稳健、且与 SCHED_DEADLINE/SCHED_EXT 一致的带宽隔离。v7 相对 v6 变化巨大：rebase 到 7.4-rc1、修掉 v6 评审与 sashiko 指出的大量 bug，并新增 dl_freq_invariant 标志、cgroup-v2 接口重构、cpuset/cpu 控制器集成、hotplug 集成、非特权 FIFO/RR 任务支持、HRTICK_DL、dl_server per-cpu override（multi-cpu）等。已在 OSPM25/26 报告。当日无评审回复，仍为 RFC。
- sched-20261204（今天）：**Sebastian Andrzej Siewior（RT/RT_GROUP_SCHED 侧维护者）首次公开质疑设计定位**——先问「series 之后 `RT_GROUP_SCHED` 还会保留吗」，再表示旧实现是坏的、他此前想彻底删掉但「got yelled at」，现在改为标 BROKEN 以便日后删除；他指出 HCBS 若本质上是新东西（名称/接口都变了、部分 sysfs 文件被删、且 cgroup-v1 被移除），应换个名字与全局开关、以 sysfs 形式明确标为 stable ABI，而不是继续披着 `RT_GROUP_SCHED` 的外衣。Luca Abeni 回应：最初是照 `Documentation/scheduler/sched-rt-group.rst` 改 `RT_GROUP_SCHED` 实现、保留配置项与兼容接口，后来被建议只做 cgroup-v2，于是计划变了但仍沿用 `RT_GROUP_SCHED` 配置项，「If this approach is wrong, we'll change it.」。系列仍为 RFC v7，无代码变更。

## 背景与问题

（承接 <a class="article-ref" href="/lkm/2026/11/10/sched-20261110-007-hierarchical-constant-bandwidth-server.html">sched-20261110-007</a>）现有 `RT_GROUP_SCHED` 实现早已腐坏（启用后 SCHED_FIFO/RR 因 cgroup 无 runtime 失败、cgroup v2 无法分配 runtime、SCHED_DEADLINE 准入卡死），社区此前已讨论到「删除它需要 HCBS 替代」（见 `sched: Remove CONFIG_RT_GROUP_SCHED` 线）。HCBS 用 deadline server 机制为 rt-cgroup 提供带宽隔离：管理员创建并管理 RT 带宽，给定 SCHED_DEADLINE 的隔离属性，普通用户在该带宽内执行 FIFO/RR 任务不会导致饥饿或偷时间。系列曾在 OSPM25/26 报告，LWN 有机制摘要 [1] 与最新进展 [2]。

今天讨论的核心背景是「命名与接口定位」：

- `RT_GROUP_SCHED` 在 Sebastian 看来已是 v1-only、坏掉的东西，且 PREEMPT_RT 对 cgroup-v1 支持也不完整；他在自己 2026-11-23 的 `sched_dl` v4 系列（`20261123-sched_dl-v4-0-d523e4d960d3@linutronix.de`）里曾试图彻底 rip it out，结果被反对，退而求其次准备把它标 BROKEN 以便后续删除。
- 因此当 v7 RFC 的第 06/29 补丁叫「sched/rt: Disable RT_GROUP_SCHED」、第 15/29 叫「sched/rt: Remove support for cgroups-v1」时，Sebastian 的疑问是：这个系列之后 `RT_GROUP_SCHED` 究竟保留还是不保留？既然后续补丁会删掉部分 sysfs 文件、接口已不完全兼容，那么「HCBS 到底是修 `RT_GROUP_SCHED` 还是一个新机制」必须先说清。

## 技术方案

（承接 <a class="article-ref" href="/lkm/2026/11/10/sched-20261110-007-hierarchical-constant-bandwidth-server.html">sched-20261110-007</a>）v7 的核心理念：把 RT_GROUP_SCHED 的记账替换为逐 cgroup 的 deadline server（dl_server），并做大量机制性铺陈。cover 列出的 v7 主要更新：rebase 到 7.4-rc1；修 v6 评审 + sashiko 发现的多数 bug；引入 `dl_freq_invariant` 标志（强制 fair/ext server 频率/容量不变、而 HCBS server 允许随执行时间伸缩，实现容量感知的带宽预留）；重构 cgroup-v2 接口（`cpu.rt.internal` 改名 `cpu.rt.effective.local`、修 internal runtime 舍入误差）；更新 balance callbacks 支持同时平衡多个 cgroup；允许 cgroup 内非特权 FIFO/RR 任务；允许 HRTICK_DL；集成 `cpu` 与 `cpuset` 控制器；集成 hotplug；引入 dl_server override（旧称 multi-runtime/multi-CPU，通过写 `cpu.rt.max` 对 CPU 子集设置 per-cpu runtime/period override）。

29 补丁从底层重构到特性：01-10 是 deadline/rt 内部结构改造（区分 dl_rq/my_q、hcbs 结构体、禁用 RT_GROUP_SCHED、移除旧结构、dl-server ops、cgroup 接口）；12-21 是记账/迁移/回调（把 rt-cgroup 带宽纳入 deadline 准入、HCBS 迁移、平衡回调）；23-25 是准入与 HRTICK；26 是文档；27-29 是 cpuset 集成与多 CPU 支持。补丁 21 出自 Luca Abeni。

**今天讨论涉及的补丁定位（作者与维护者的交锋点）**：

- patch 06/29 `sched/rt: Disable RT_GROUP_SCHED`：系列内先禁用旧机制；Sebastian 问最终是否还会保留 `RT_GROUP_SCHED`。
- patch 15/29 `sched/rt: Remove support for cgroups-v1`：移除 v1 相关配置文件；Sebastian 表态「I fully support the removal, I am just confused.」——因为此前他试图删整个机制时被告知「可能还有用户（本质上是 cgroup-v1）」。
- 计划中的方向（Sebastian 提出、尚未成补丁）：若 HCBS 是「新东西」，应换一个自己的名字（不要套 `RT_GROUP_SCHED` 外衣），把需要的全局开关放到 sysfs 并明确标为 stable ABI；原 `sched_rt_period_us`/`sched_rt_runtime_us` 之类的全局配置他在自己的系列里本就计划从 `/proc` 迁出并与 RT throttling 解耦（那套 throttling 现在只对 RT-GROUPs 生效）。
- Luca 的实际改动边界：代码与接口按 v2-only 重构、保留 `RT_GROUP_SCHED` 配置项与尽量兼容的接口；是否改名/换开关待维护者定调后调整。

## 版本演进与当前进展

*current_version: v7（2026-11-10 收到，`<20261109163616.195264-1-yurand2000@gmail.com>`，29 补丁）*。v1-v6 未在本 digest 缓存中出现；v7 发出后直到 2026-12-03 本日之前无维护者评审，本日（12-04）首次出现维护者（Sebastian）的实质讨论，仍无 v8。

- 2026-11-10：v7 发出（29 补丁）；当日无评审回复（<a class="article-ref" href="/lkm/2026/11/10/sched-20261110-007-hierarchical-constant-bandwidth-server.html">sched-20261110-007</a>）。
- 2026-12-04 18:26 Sebastian Andrzej Siewior（回复 patch 06/29）：「What is not obvious to me, will RT_GROUP_SCHED remain after this series?」
- 2026-12-04 19:10 Sebastian（回复 patch 15/29）：说明自己曾试图删除整个机制但被告知有 cgroup-v1 用户；现在作者却删配置文件；「I fully support the removal, I am just confused.」
- 2026-12-04 19:46 luca abeni 回复 patch 06/29：解释起点是 `Documentation/scheduler/sched-rt-group.rst` 里提到的 rt-cgroup deadline scheduling；原计划是改实现、保留配置项与兼容接口；后来被建议 go v2-only，于是计划变了但仍保留 `RT_GROUP_SCHED` 配置项；「If this approach is wrong, we'll change it.」
- 2026-12-04 20:19 Sebastian 详细回复（见「背景与问题」与下节）：旧实现坏了、只支持 v1；建议新机制用自己的名字与 sysfs 全局开关。
- 本日缓存未见 Peter Zijlstra、Tejun Heo 等对 v7 其他补丁的评审，也无 v8。

## Maintainer 意见与讨论焦点

- **Sebastian Andrzej Siewior（RT/实时调度维护者，本日主要评述者）**：
  - 对 `RT_GROUP_SCHED` 旧实现的判断：「The old is broken in my opinion. I tried to get rid of it because people trying to use it were always complaining it is not working right. It is v1 only, too. We don't do cgroup-v1 these days and PREEMPT_RT support lacks some of v1 as far as I recall.」
  - 背景经历：在 `20261123-sched_dl-v4-0-d523e4d960d3@linutronix.de` 试图 rip it out，「then I got yelled at and now I try to mark it BROKEN so it can be removed later.」
  - 对 HCBS 定位的核心质疑：「If this HCBS is a new thing, it might get its own name and there is no need to put it in RT_GROUP_SCHED clothes. After a few patches later (in this series) a few of those sysfs files were removed. So the interface is not the same or missing something. I can't tell if an application/ setup using RT_GROUP_SCHED can seamlessly switch to this HCBS replacement or not. Therefore, if HSBC is just fixing RT_GROUP_SCHED and replacing it piece by piece maybe name it as such.」
  - 对全局开关的期望：他原打算把 global DL config 移出 `/proc` 并与 RT throttling 解耦；若作者需要全局开关，「I would suggest to have it sysfs and part of stable ABI and identified as such. So that it is more or less obvious that it is a new thing maybe with new/ different global switches if any at all.」
  - 对删除 cgroups-v1 支持明确支持（「I fully support the removal」），但因前后矛盾而困惑（此前被告知有 v1 用户不能删）。
- **Luca Abeni（系列作者之一）**：解释历史计划变更——最初照文档改 `RT_GROUP_SCHED` 实现、保留配置项与兼容接口；后因被建议做 v2-only 而改变方案但仍沿用 `RT_GROUP_SCHED` 开关；明确表态若方向不对可以改（「If this approach is wrong, we'll change it.」）。
- **Yuri Andriaccio（系列发起人）**：本日缓存未见发言（回复由 Luca 发出）。
- **Peter Zijlstra、Tejun Heo**：本日缓存未见发言。
- 未决分歧：① `RT_GROUP_SCHED` 配置项与名称是保留、还是 HCBS 另起名并改用 sysfs 全局开关标识为新 ABI；② 应用/部署从旧 `RT_GROUP_SCHED` 迁移到 HCBS 是否「无缝」，接口删改的边界需说明；③ 是否把该系列定位为「修旧机制」还是「新机制替换」。无 NAK。

## 合入评估

*likelihood=unknown*。本日首次得到维护者实质评审，且意见集中在定位/命名/ABI 这些必须在合入前定调的问题；系列仍是 29 补丁的 RFC v7，cgroup-v1 删除与 `RT_GROUP_SCHED` 去留需与 Sebastian 自己的 `sched_dl` 系列和「Remove CONFIG_RT_GROUP_SCHED」讨论闭环。*blocking_issues*：① `RT_GROUP_SCHED` 是否保留、HCBS 是否另起名称与开关（维护者明确建议新机制用自己名字 + sysfs stable ABI 开关）；② 与旧 `RT_GROUP_SCHED` 接口/部署的兼容性说明（哪些 sysfs 被删、迁移路径）；③ 需 RT + deadline 维护者（Sebastian、Peter、Juri 等）逐条评审 29 个补丁，本日仅触及 patch 06/15。*next_action*：作者回应 Sebastian 的定位问题（明确 HCBS 与 `RT_GROUP_SCHED` 的关系、给出改名/开关方案与兼容性说明），并继续请求逐补丁评审、发 v8。

## 效果评估

无性能数据。v7 以理论稳健性与隔离正确性立论，未给 benchmark；非特权 FIFO/RR 的论证是安全论证（管理员控带宽 + SCHED_DEADLINE 隔离 ⇒ 用户无法饥饿他人），非量化效果。本日讨论亦无新增数据；Sebastian 关于「旧实现 broken」与「接口不兼容」为经验性判断（未见数据）。

## 我可以参与的点

- **discussion**：在邮件列表给出一份「旧 `RT_GROUP_SCHED` 接口 → HCBS 接口」对照表（哪些 sysfs 文件保留/改名/删除、`sched_rt_*` 全局开关的迁移去向），帮助收敛 Sebastian 提出的「能否无缝切换」问题。
- **review**：审阅 v7 的 patch 06/15 与 cgroup-v2 接口（`cpu.rt.effective.local`、`cpu.rt.max`）的命名与 ABI 文档，提出满足「新机制请显式声明」要求的具体命名建议。
- **testing**：在真实 rt-cgroup 场景验证 `cpu.rt.max` per-cpu override、hotplug 下带宽保持与非特权 FIFO/RR 的隔离；若团队仍依赖 `RT_GROUP_SCHED`，反馈真实配置作为兼容性证据。

## 参考链接

- lore thread（v7 cover）: https://lore.kernel.org/all/20261109163616.195264-1-yurand2000@gmail.com/
- Sebastian 本日 patch 06/29 提问（RT_GROUP_SCHED 是否保留）: https://lore.kernel.org/all/20261204102641.fTr_vKKg@linutronix.de/
- Sebastian 本日 patch 15/29 回复（支持删除 v1、但困惑）: https://lore.kernel.org/all/20261204111054.KSCmkOFO@linutronix.de/
- Luca Abeni 本日回复（原计划与改动）: https://lore.kernel.org/all/20261204124609.1c423198@linux.fritz.box/
- Sebastian 本日详细回复（旧实现 broken、建议另起名与 sysfs 开关）: https://lore.kernel.org/all/20261204121931.USF6yN22@linutronix.de/
- Sebastian 引用的自己 2026-11-23 系列: https://lore.kernel.org/all/20261123-sched_dl-v4-0-d523e4d960d3@linutronix.de/
- tip-bot commit: 未获取到
- stable backport: 未获取到
