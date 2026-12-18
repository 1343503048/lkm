---
id: sched-20261210-014
date: '2026-12-10'
subject: 'mm/memory-tiers: move pgdat_free_space_enough() out of the scheduler'
subsystem: sched
type: discussion
status: superseded
severity: none
thread_root_msgid: <20261130215258.2202513-1-joshua.hahnjy@gmail.com>
lore_url: https://lore.kernel.org/all/20261130215258.2202513-2-joshua.hahnjy@gmail.com/
authors:
- Joshua Hahn
maintainers_involved: []
current_version: v1
patch_series:
- version: v1
  msgid: <20261130215258.2202513-2-joshua.hahnjy@gmail.com>
  date: '2026-11-30'
  summary: 把 pgdat_free_space_enough() 从 kernel/sched/fair.c 移到 mm/memory-tiers.c
    并在 memory-tiers.h 导出，无功能变化；12-08 作者在新版本中 drop
  review_outcome: 12-01 无评审；12-10 Gregory Price/Huang Ying/Joshua 讨论重命名候选（node_above_promo_wmark/should_skip_rate_limit/pgdat_has_promo_headroom），未定论
upstream_commit: null
fixes_commit: null
merged_branch: null
merge_assessment:
  likelihood: unknown
  blocking_issues:
  - 原搬移补丁已在 12-08 新版本中 drop，是否推进/形式未定
  - 最终命名未收敛
  - 缺 mm/sched 维护者意见与 2/2 reclaim 用法说明
  next_action: 作者汇总命名建议并确认 helper 归属，决定是否发独立改名/重新搬移补丁并补全 2/2
contribution_opportunities:
- kind: discussion
  description: 对命名候选表态，帮助作者确定最终名称与 API 归属
- kind: review
  description: 若有后续改名/搬移补丁，核对各 CONFIG stub、调用点与注释一致性且无功能变化
- kind: testing
  description: 在 NUMA/NUMA_MIGRATION/MEMORY_TIERS 组合下编译并验证 promotion 行为不变
generated_at: '2026-12-10T23:59:00+08:00'
source_email_count: 3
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
- sched-20261210（今天）：**原 RFC 补丁在 2026-12-08 的新版本中已被丢弃**（作者引用 `20261208121446.2571154-1-joshua.hahnjy@gmail.com`），但讨论转为命名问题：Gregory Price 提出可以把 helper 改名为类似 `node_above_promo_wmark()`（认为「free space enough」描述性不足）；Huang, Ying 建议 `should_skip_rate_limit()`；Joshua Hahn 认同原名不具描述性，但认为 `node_above_promo_wmark()` 略欠具体（因为还要加 promo watermark 的「enough」magic number），`should_skip_rate_limit()` 不错但希望能体现是基于 free memory 做决定，于是提议 `pgdat_has_promo_headroom()` 并打趣也喜欢 `should_promote_unthrottled()`；他表示虽然补丁已在新版本中被丢，但愿意单独发一个重命名补丁。

## 背景与问题

（承接 <a class="article-ref" href="/lkm/2026/12/01/sched-20261201-016-mm-memory-tiers-move-pgdat-free-space-enough-out-of-the-sche.html">sched-20261201-016</a>）`pgdat_free_space_enough()` 决定 top tier 节点何时有足够空闲内存，从而让 NUMA balancing 在 promote 慢速内存页面时不套用 hot threshold。它本质上是 **memory tiering 策略**，却以 static helper 形式放在 `kernel/sched/fair.c` 中，导致 mm 无法调用。后续补丁（2/2）希望在 reclaim 中使用它，使 memcg limit reclaim 与 promotion 共用同一「top tier 节点且有空间」的定义。

今天的讨论焦点从「是否搬出 scheduler」转为「搬到 mm 后这个跨 sched/mm 的 helper 应叫什么」：原函数名 `pgdat_free_space_enough()` 没有体现 watermark/promotion 语义；但作者提到原 RFC 补丁未在新版本中继续携带（被 drop），所以重命名可能需要以独立补丁形式发送。命名争论本身反映跨子系统 helper 的 API 归属与可读性问题，而原 2/2（reclaim 使用）在 20261210 缓存中仍未获取到。

## 技术方案

（承接 <a class="article-ref" href="/lkm/2026/12/01/sched-20261201-016-mm-memory-tiers-move-pgdat-free-space-enough-out-of-the-sche.html">sched-20261201-016</a>）RFC 2 补丁，20261210 缓存未含 1/2 新版，原 1/2 方案：`include/linux/memory-tiers.h` 紧邻 `node_is_toptier()` 声明 `bool pgdat_free_space_enough(pg_data_t *pgdat);`，在 `!CONFIG_NUMA_MIGRATION` 与 `!CONFIG_NUMA` 分支提供 `static inline bool pgdat_free_space_enough(pg_data_t *pgdat) { return false; }` stub；`kernel/sched/fair.c` 删除原 static 实现（含 `enough_wmark`、逆序遍历 `nr_zones`、`zone_watermark_ok(zone, 0, promo_wmark_pages(zone) + enough_wmark, ZONE_MOVABLE, 0)`）；`mm/memory-tiers.c` 原样移入并改为对外可见；声明「No functional changes intended」。

**今天的方案讨论（重命名备选）**：

- Gregory Price：建议 `node_above_promo_wmark()`（或类似）——「"free space enough" is not very descriptive」。
- Huang, Ying：建议 `should_skip_rate_limit()`。
- Joshua Hahn：
  - 同意原名不具描述性；
  - `node_above_promo_wmark()` 有点 underspecific，因为函数还加了「enough」magic number 到 promo watermark；
  - `should_skip_rate_limit()` 不错，但希望体现决策基于 free memory；
  - 提议 `pgdat_has_promo_headroom()`，也开玩笑喜欢 `should_promote_unthrottled()`；
  - 声明该 patch 在新版本中已被 drop，但乐意发独立补丁改名。

## 版本演进与当前进展

*current_version: v1（RFC，2026-11-30，cover `<20261130215258.2202513-1-joshua.hahnjy@gmail.com>`，1/2 `<20261130215258.2202513-2-joshua.hahnjy@gmail.com>`；20261210 缓存未含新版本）*。

- 2026-11-30：RFC 2 补丁发出（仅 1/2 在 20261201 缓存中获取到），无功能变化。
- 2026-12-01：1/2 邮件进入缓存，无 review（<a class="article-ref" href="/lkm/2026/12/01/sched-20261201-016-mm-memory-tiers-move-pgdat-free-space-enough-out-of-the-sche.html">sched-20261201-016</a>）。
- 2026-12-08：作者在后续版本中 drop 了这个搬移补丁（引用 `20261208121446.2571154-1-joshua.hahnjy@gmail.com`）。
- **2026-12-10（今天）**：Gregory Price、Huang, Ying、Joshua Hahn 就重命名展开讨论（无定论），作者称愿意发独立改名补丁；本日无新版本/无代码补丁在缓存中。

## Maintainer 意见与讨论焦点

- **Gregory Price（Meta，社区 reviewer，非维护者）**：认为 `pgdat_free_space_enough` 名不副实，建议 `node_above_promo_wmark()`。
- **Huang, Ying（Alibaba，社区 reviewer，非维护者）**：建议 `should_skip_rate_limit()`（描述该 helper 用于是否跳过 rate limit/throttle 的语义）。
- **Joshua Hahn（作者）**：同意需要更描述性的命名；对两个备选提出分析，倾向 `pgdat_has_promo_headroom()`，并表示可发独立补丁改名；未明确是否恢复搬到 memory-tiers 的原 RFC。
- 本日缓存未见 mm/memory-tiers 或 sched 维护者表态；无 NAK。未决点是最终命名、以及该 helper 是否只改名留在 `kernel/sched/fair.c` 还是仍搬到 `mm/memory-tiers.c`（原 RFC 已被 drop，缓存中未说明新版本中 helper 的归属）。

## 合入评估

*likelihood=unknown*。原 RFC 已被作者在 12-08 的新版本中 drop，今天讨论仅是命名层面的脑暴，无维护者参与，也没有新补丁/新旧归属说明。*blocking_issues*：① 原搬移补丁已 drop，是否还有必要/以何种形式（独立改名 vs 重新搬移）推进未定；② 最终命名未收敛（已见 4 个候选）；③ 缺少 mm/sched 维护者意见与 2/2 reclaim 用法的完整说明。*next_action*：作者汇总命名建议决定候选并确认 helper 归属（留在 sched 还是 memory-tiers）；若推进则发独立/重新整理的补丁，并补全 2/2 与测试。

## 效果评估

作者此前声明无功能变化（纯代码搬迁/重命名）；邮件未给出性能数据或测试结果。今天讨论完全是命名/API 可读性，无新增效果数据；2/2 在 memcg limit reclaim 中的效果仍未在缓存中获取到。暂无效果数据。

## 我可以参与的点

- **discussion**：在列表上对各命名候选表态（例如从调用点语义出发比较 `pgdat_has_promo_headroom()`、`node_above_promo_wmark()`、`should_skip_rate_limit()` 与 README/文档的清晰度），帮助作者收敛最终名称。
- **review**：若作者发独立改名或重新搬移补丁，核对新名称在 `kernel/sched/fair.c` 调用点、`mm/memory-tiers.c`、`<linux/memory-tiers.h>` 各 CONFIG stub 与文档/注释中的一致性，以及是否仍无功能变化。
- **testing**：在 `CONFIG_NUMA=y`、`CONFIG_NUMA_MIGRATION=y/n`、`CONFIG_MEMORY_TIERS` 等组合下编译并运行 NUMA balancing promotion / memory tiering 场景，验证改名/搬移前后行为一致。

## 参考链接

- RFC cover（历史）: https://lore.kernel.org/all/20261130215258.2202513-1-joshua.hahnjy@gmail.com/
- RFC patch 1/2（历史）: https://lore.kernel.org/all/20261130215258.2202513-2-joshua.hahnjy@gmail.com/
- Gregory Price 命名建议（今天）: https://lore.kernel.org/all/179685702971.3270528.10469465011601788209.b4-reply@b4/
- Huang, Ying 命名建议（今天）: https://lore.kernel.org/all/87o6at7rli.fsf@DESKTOP-5N7EMDA/
- Joshua Hahn 回复（候选名与 drop 说明）: https://lore.kernel.org/all/20261210131124.3155944-12-joshua.hahnjy@gmail.com/
- 作者提到 drop 该 patch 的新版本: https://lore.kernel.org/all/20261208121446.2571154-1-joshua.hahnjy@gmail.com/
- tip-bot commit: 未获取到
- stable backport: 未获取到
