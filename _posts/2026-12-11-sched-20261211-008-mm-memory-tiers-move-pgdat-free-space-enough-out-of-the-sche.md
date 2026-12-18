---
id: sched-20261211-008
date: '2026-12-11'
subject: 'mm/memory-tiers: move pgdat_free_space_enough() out of the scheduler'
subsystem: sched
type: feature
status: rfc
severity: none
thread_root_msgid: <20261130215258.2202513-1-joshua.hahnjy@gmail.com>
lore_url: https://lore.kernel.org/all/20261130215258.2202513-2-joshua.hahnjy@gmail.com/
authors:
- Joshua Hahn
maintainers_involved:
- Huang Ying
current_version: v1
patch_series:
- version: v1
  msgid: <20261130215258.2202513-2-joshua.hahnjy@gmail.com>
  date: '2026-11-30'
  summary: 把 pgdat_free_space_enough() 从 kernel/sched/fair.c 移到 mm/memory-tiers.c
    并在 memory-tiers.h 导出（含 !CONFIG_NUMA_MIGRATION false stub），无功能变化
  review_outcome: 12-01 前无 review；12-11 Huang Ying 就 rate limit vs throttle 术语发表意见
upstream_commit: null
fixes_commit: null
merged_branch: null
merge_assessment:
  likelihood: unknown
  blocking_issues:
  - 12-10 更新版本内容与 2/2 未在缓存获取到
  - 无 mm/sched 维护者 review
  - 算法描述/术语（rate limit vs throttle）待作者确认是否修订
  next_action: 作者回应 Huang Ying 并修订描述；获取 12-10 邮件与 2/2；等待 mm/sched 维护者评审
contribution_opportunities:
- kind: review
  description: 核对调用点包含 memory-tiers.h 与各 CONFIG 组合构建，及注释中 rate limit/throttle 措辞准确性
- kind: testing
  description: 在 NUMA/NUMA_MIGRATION/MEMORY_TIERS 组合下编译并验证 promotion 行为不变
- kind: discussion
  description: 协助澄清 promotion 与 memcg limit reclaim 路径上 rate limit/throttle 的命名
generated_at: '2026-12-11T23:59:00+08:00'
source_email_count: 1
related_articles:
- sched-20261201-016
tags:
- numa_balancing
- cfs
title: 'mm/memory-tiers: move pgdat_free_space_enough() out of the scheduler'
layout: article
---

## TL;DR

本文为增量更新，完整脉络见下。

- <a class="article-ref" href="/lkm/2026/12/01/sched-20261201-016-mm-memory-tiers-move-pgdat-free-space-enough-out-of-the-sche.html">sched-20261201-016</a>：Joshua Hahn 发 RFC 系列（2 补丁，当日缓存收到 1/2）：把 `pgdat_free_space_enough()` 从 `kernel/sched/fair.c` 的静态 helper 移到 `mm/memory-tiers.c` 并在 `<linux/memory-tiers.h>` 声明，使 mm 侧也能使用这一「top tier 节点是否有足够空闲内存」的判定，后续 patch 2 将在 reclaim 中使用，让 memcg limit reclaim 与 NUMA balancing promotion 共享同一份定义。作者声明无功能变化。纯 RFC，当日无评审回复。
- sched-20261211（今天）：**Huang, Ying（Alibaba）参与讨论**，回复 Joshua Hahn 2026-12-10 的更新邮件（该邮件未在本日缓存中获取到）。讨论点是术语「rate limit」与「throttle」的区别：Huang Ying 自述非英语母语、专门查了两者定义——Rate Limiting 是在特定时间窗口内硬性限制请求数量、超出立即丢弃/拒绝（典型如 HTTP 429）；Throttling 则通过缓冲、刻意延迟或 shaping 调节处理速率以避免过载而不直接拒绝。他据此认为「It appears that the current algorithm is rate limit instead of throttle.」——即当前算法更准确地说应是 rate limit 而非 throttle。本日无新版本 patch 正文在缓存中。

## 背景与问题

（承接 <a class="article-ref" href="/lkm/2026/12/01/sched-20261201-016-mm-memory-tiers-move-pgdat-free-space-enough-out-of-the-sche.html">sched-20261201-016</a>）

`pgdat_free_space_enough()` 决定 top tier 节点何时有足够空闲内存，从而让 NUMA balancing 在 promote 慢速内存页面时不套用 hot threshold。它本质上是 **memory tiering 策略**，却以 static helper 形式放在 `kernel/sched/fair.c` 中，导致 mm 无法调用。后续补丁（2/2）希望在 reclaim 中使用它，使 memcg limit reclaim 与 promotion 共用同一「top tier 节点且有空间」的定义。

今天的讨论进一步落在该算法语义的命名/描述上：Huang Ying 回复 Joshua 12-10 的邮件，对「rate limit」与「throttle」做了区分，认为当前算法行为对应 rate limit 而不是 throttle。12-10 更新版 series 的完整内容与是否已改称该词，未在本日缓存中获取到。

## 技术方案

（承接 <a class="article-ref" href="/lkm/2026/12/01/sched-20261201-016-mm-memory-tiers-move-pgdat-free-space-enough-out-of-the-sche.html">sched-20261201-016</a>）RFC 2 补丁中，本日缓存此前收到 **1/2 `mm/memory-tiers: move pgdat_free_space_enough() out of the scheduler`**（3 文件，+39/-28）：

- **`include/linux/memory-tiers.h`**（+11）：紧邻 `node_is_toptier()` 声明 `bool pgdat_free_space_enough(pg_data_t *pgdat);`；在 `!CONFIG_NUMA_MIGRATION` 分支与更早的 `!CONFIG_NUMA` 分支各提供 `static inline bool pgdat_free_space_enough(pg_data_t *pgdat) { return false; }` stub。作者说明 NUMA balancing 依赖 `CONFIG_NUMA_MIGRATION`，因此其调用者总能拿到真实函数。
- **`kernel/sched/fair.c`**（-28）：删除原 static `pgdat_free_space_enough()` 实现（含原注释与 `enough_wmark` 计算、对 `nr_zones` 逆序遍历并在 `zone_watermark_ok(zone, 0, promo_wmark_pages(zone) + enough_wmark, ZONE_MOVABLE, 0)` 时返回 true 的逻辑）。
- **`mm/memory-tiers.c`**（+28）：把同一实现原样移入，放在 `node_is_toptier()` 之后，签名改为 `bool pgdat_free_space_enough(pg_data_t *pgdat)`（对外可见）。
- 作者声明「No functional changes intended」。

**2/2（后续版本内容未在本日缓存中获取到）**：作者称将在 reclaim 中使用该函数，使 memcg limit reclaim 与 promotion 共享一个「top tier node with room」的定义；12-10 的更新邮件与其中涉及 rate limit/throttle 描述的具体代码未获取到。今天 Huang Ying 的术语区分针对的应是该算法在描述/注释中的定性，邮件未给出具体 diff 修改位置。

## 版本演进与当前进展

*current_version: v1（RFC，2026-11-30，cover `<20261130215258.2202513-1-joshua.hahnjy@gmail.com>`，1/2 `<20261130215258.2202513-2-joshua.hahnjy@gmail.com>`；12-10 另有更新邮件 `<20261210131124.3155944-12-joshua.hahnjy@gmail.com>` 未在缓存中，版本号未获取到）*。

- 2026-11-30：RFC 2 补丁 v1 发出（<a class="article-ref" href="/lkm/2026/12/01/sched-20261201-016-mm-memory-tiers-move-pgdat-free-space-enough-out-of-the-sche.html">sched-20261201-016</a> 记录，仅 1/2 在缓存中获取到）。
- 2026-12-10：Joshua Hahn 发出更新邮件（由本日回复的 `in_reply_to` 得知，正文未在 2026-12-11 缓存中）。
- **2026-12-11（今天）**：Huang, Ying 回复该 12-10 邮件（`<87ld5w61s3.fsf@DESKTOP-5N7EMDA>`），就 rate limit vs throttle 的术语与算法定性给出意见；本日无新 patch 正文、无作者回复。

## Maintainer 意见与讨论焦点

- **Huang, Ying（mm/numa 方向资深成员，今天）**：自述非英语母语，专门查了「rate limit」与「throttle」的差别——Rate Limiting 是硬性上限、超限立即丢弃/拒绝（如 HTTP 429），Throttling 是缓冲/延迟/shaping 以避免过载而不直接拒绝；结论「It appears that the current algorithm is rate limit instead of throttle.」属于对算法定性/术语准确性的讨论，未明确表态是否反对补丁本身。
- **Joshua Hahn（作者）**：本日缓存未见对 Huang Ying 意见的回复；12-10 邮件正文未获取到。
- 本日无 NAK；mm 与 sched 维护者均未表态。

## 合入评估

*likelihood=unknown*。本日只有 Huang Ying 关于 rate limit/throttle 术语的讨论，且 12-10 更新版邮件与 2/2 的 reclaim 用法未在缓存中，无法判断 series 最新状态；该改动本身是无功能变化的代码搬迁与接口暴露，但属于跨 mm/sched 的 RFC，需要 mm 与 sched 维护者决定归属及 reclaim 侧语义。*blocking_issues*：① 12-10 更新版本内容与 2/2 未获取到；② 无 mm/sched 维护者 review；③ 算法描述/术语（rate limit vs throttle）是否需随讨论修订待作者确认。*next_action*：等待作者回应 Huang Ying 并更新补丁描述或代码注释；获取 12-10 更新邮件与 2/2；等待 mm/sched 维护者评审。

## 效果评估

作者声明无功能变化（纯代码搬迁）；本日讨论为术语辨析，未给出性能数据或测试结果。2/2 涉及 reclaim 后的效果未在缓存中获取到。暂无效果数据。

## 我可以参与的点

- **review**：确认搬移后 `pgdat_free_space_enough()` 的调用点包含 `<linux/memory-tiers.h>`，`!CONFIG_NUMA`/`!CONFIG_NUMA_MIGRATION` 构建组合无警告；并核对补丁注释中 rate limit/throttle 的措辞是否与实际「超阈值即拒绝/停止提升」的行为一致。
- **testing**：在 `CONFIG_NUMA=y`、`CONFIG_NUMA_MIGRATION=y/n`、`CONFIG_MEMORY_TIERS` 等组合下编译并运行 NUMA balancing promotion / memory tiering 场景，验证搬迁前后行为一致。
- **discussion**：在列表上协助澄清该算法在不同路径（promotion vs memcg limit reclaim）上究竟是 rate limit 还是 throttle，给出伪代码/时序示例帮助统一命名。

## 参考链接

- Huang, Ying 回复（今天）: https://lore.kernel.org/all/87ld5w61s3.fsf@DESKTOP-5N7EMDA/
- Joshua Hahn 12-10 更新邮件（由 `in_reply_to` 指向，正文未在缓存中）: https://lore.kernel.org/all/20261210131124.3155944-12-joshua.hahnjy@gmail.com/
- RFC cover（v1，2026-11-30）: https://lore.kernel.org/all/20261130215258.2202513-1-joshua.hahnjy@gmail.com/
- patch 1/2（搬移 pgdat_free_space_enough）: https://lore.kernel.org/all/20261130215258.2202513-2-joshua.hahnjy@gmail.com/
- patch 2/2: 未获取到
- tip-bot commit / stable backport: 未获取到
