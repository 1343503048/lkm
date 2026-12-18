# mm/memory-tiers: move pgdat_free_space_enough() out of the scheduler

## TL;DR
Joshua Hahn 发 RFC 系列（2 补丁，当日缓存收到 1/2）：把 `pgdat_free_space_enough()` 从 `kernel/sched/fair.c` 的静态 helper 移到 `mm/memory-tiers.c` 并在 `<linux/memory-tiers.h>` 声明，使 mm 侧也能使用这一「top tier 节点是否有足够空闲内存」的判定，后续 patch 2 将在 reclaim 中使用，让 memcg limit reclaim 与 NUMA balancing promotion 共享同一份定义。作者声明无功能变化。纯 RFC，当日无评审回复。

## 背景与问题
`pgdat_free_space_enough()` 决定 top tier 节点何时有足够空闲内存，从而让 NUMA balancing 在 promote 慢速内存页面时不套用 hot threshold。它本质上是 **memory tiering 策略**，却以 static helper 形式放在 `kernel/sched/fair.c` 中，导致 mm 无法调用。后续补丁（2/2，未在缓存中）希望在 reclaim 中使用它，使 memcg limit reclaim 与 promotion 共用同一「top tier 节点且有空间」的定义。

## 技术方案
RFC 2 补丁，本日缓存收到 **1/2 `mm/memory-tiers: move pgdat_free_space_enough() out of the scheduler`**（3 文件，+39/-28）：

- **`include/linux/memory-tiers.h`**（+11）：紧邻 `node_is_toptier()` 声明 `bool pgdat_free_space_enough(pg_data_t *pgdat);`；在 `!CONFIG_NUMA_MIGRATION` 分支与更早的 `!CONFIG_NUMA` 分支各提供 `static inline bool pgdat_free_space_enough(pg_data_t *pgdat) { return false; }` stub。作者说明 NUMA balancing 依赖 `CONFIG_NUMA_MIGRATION`，因此其调用者总能拿到真实函数。
- **`kernel/sched/fair.c`**（-28）：删除原 static `pgdat_free_space_enough()` 实现（含原注释与 `enough_wmark` 计算、对 `nr_zones` 逆序遍历并在 `zone_watermark_ok(zone, 0, promo_wmark_pages(zone) + enough_wmark, ZONE_MOVABLE, 0)` 时返回 true 的逻辑）。
- **`mm/memory-tiers.c`**（+28）：把同一实现原样移入，放在 `node_is_toptier()` 之后，签名改为 `bool pgdat_free_space_enough(pg_data_t *pgdat)`（对外可见）。
- 作者声明「No functional changes intended」。

**2/2（未在缓存中获取到）**：作者称将在 reclaim 中使用该函数，使 memcg limit reclaim 与 promotion 共享一个「top tier node with room」的定义；具体改动未获取到。

## 版本演进与当前进展
*current_version: v1（RFC，2026-11-30，cover `<20261130215258.2202513-1-joshua.hahnjy@gmail.com>`，1/2 `<20261130215258.2202513-2-joshua.hahnjy@gmail.com>`）*。

- 2026-11-30：RFC 2 补丁发出（仅 1/2 在缓存中获取到）。
- 2026-12-01（今天）：缓存中收到 1/2 邮件，暂无任何评审回复或新版本。

## Maintainer 意见与讨论焦点
- 当日缓存无维护者或 reviewer 回复（mm 与 sched 维护者均未表态）。
- 潜在讨论点：cross-subsystem 改动同时涉及 `mm/memory-tiers`、`mm/reclaim` 与 `kernel/sched/fair.c`，需要 mm（memory tiering/NUMA）与 sched 两侧维护者确认归属与 API 位置；`!CONFIG_NUMA_MIGRATION` stub 返回 false 的语义对 NUMA balancing 调用者不可达（作者已论证）。无 NAK。

## 合入评估
*likelihood=unknown*。纯 RFC、无任何 review；改动本身为无功能变化的代码搬迁与接口暴露，方向简单，但属于跨 mm/sched 的 RFC，需 mm 与 sched 维护者决定是否接受函数搬迁及 2/2 的 reclaim 用法。*blocking_issues*：① 无维护者 review；② 2/2（reclaim 侧使用）未在缓存中，无法评估完整意图；③ 跨子系统归属（memory-tiers 与 sched/fair）需双方 ack。*next_action*：等待 mm/sched 维护者评审；作者补全 2/2 说明与可能的 Benchmark/行为验证。

## 效果评估
作者声明无功能变化（纯代码搬迁）。邮件未给出性能数据或测试结果；2/2 涉及 reclaim 后的效果未在缓存中获取到。暂无效果数据。

## 我可以参与的点
- **review**：确认搬移后 `pgdat_free_space_enough()` 的调用点（`kernel/sched/fair.c` 的 NUMA balancing promotion 路径）包含 `<linux/memory-tiers.h>` 且 `!CONFIG_NUMA`/`!CONFIG_NUMA_MIGRATION` 构建组合无警告；核对声明位置与命名与 `node_is_toptier()` 的一致性。
- **testing**：在 `CONFIG_NUMA=y`、`CONFIG_NUMA_MIGRATION=y/n`、`CONFIG_MEMORY_TIERS` 等组合下编译并运行 NUMA balancing promotion / memory tiering 场景，验证搬迁前后行为一致。
- **discussion**：在列表讨论该 helper 归属 memory-tiers 是否合适、是否还有其他 scheduler 侧的 memory tiering 策略应立即一同搬出，以及 2/2 在 memcg limit reclaim 中的语义。

## 参考链接
- RFC cover（由 References 指向）: https://lore.kernel.org/all/20261130215258.2202513-1-joshua.hahnjy@gmail.com/
- patch 1/2（搬移 pgdat_free_space_enough）: https://lore.kernel.org/all/20261130215258.2202513-2-joshua.hahnjy@gmail.com/
- patch 2/2: 未获取到
- tip-bot commit: 未获取到
- stable backport: 未获取到

---
id: sched-20261201-016
date: '2026-12-01'
subject: "mm/memory-tiers: move pgdat_free_space_enough() out of the scheduler"
subsystem: sched
type: feature
status: rfc
severity: none
thread_root_msgid: "<20261130215258.2202513-1-joshua.hahnjy@gmail.com>"
lore_url: "https://lore.kernel.org/all/20261130215258.2202513-2-joshua.hahnjy@gmail.com/"
authors: [Joshua Hahn]
maintainers_involved: []
current_version: v1
patch_series:
  - version: v1
    msgid: "<20261130215258.2202513-2-joshua.hahnjy@gmail.com>"
    date: '2026-11-30'
    summary: "把 pgdat_free_space_enough() 从 kernel/sched/fair.c 移到 mm/memory-tiers.c 并在 memory-tiers.h 导出（含 !CONFIG_NUMA_MIGRATION false stub），无功能变化"
    review_outcome: "当日无评审回复"
upstream_commit: null
fixes_commit: null
merged_branch: null
merge_assessment:
  likelihood: unknown
  blocking_issues:
    - "无维护者 review"
    - "2/2（reclaim 侧使用）未在缓存中获取到"
    - "跨 mm/sched 子系统归属需双方 ack"
  next_action: "等待 mm/sched 维护者评审；作者补全 2/2 与行为验证"
contribution_opportunities:
  - kind: review
    description: "核对调用点包含 memory-tiers.h 与各 CONFIG 组合构建无警告，声明位置/命名一致"
  - kind: testing
    description: "在 NUMA/NUMA_MIGRATION/MEMORY_TIERS 组合下编译并验证 promotion 行为不变"
  - kind: discussion
    description: "讨论 helper 归属 memory-tiers 与 2/2 在 memcg limit reclaim 的语义"
generated_at: "2026-12-01T23:59:00+08:00"
source_email_count: 1
related_articles: []
tags: [numa_balancing, cfs]
---
