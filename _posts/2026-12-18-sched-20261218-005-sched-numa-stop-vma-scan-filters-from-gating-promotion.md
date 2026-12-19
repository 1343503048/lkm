---
id: sched-20261218-005
date: 2026-12-18
subject: 'sched/numa: stop VMA scan filters from gating promotion'
subsystem: sched
type: fix
status: under_review
severity: high
thread_root_msgid: <20261217-sched-numa-stop-vma-scan-filters-from-ga-v7-0-73f0f321026d@gourry.net>
lore_url: https://lore.kernel.org/all/20261217-sched-numa-stop-vma-scan-filters-from-ga-v7-0-73f0f321026d@gourry.net/
authors:
- Gregory Price
maintainers_involved: []
current_version: v7
patch_series:
- version: v6
  msgid: <20261210022805.3519876-1-gourry@gourry.net>
  date: 2026-12-10
  summary: 新增扫描预算/prev_scan_seq bug 修复；backport 依赖矩阵
  review_outcome: Chris Down 给 3/4 Reviewed-by，对 6 的 combined mode forced pass 提出疑虑
- version: v7
  msgid: <20261217-sched-numa-stop-vma-scan-filters-from-ga-v7-0-73f0f321026d@gourry.net>
  date: 2026-12-18
  summary: v6 patch 6 拆为 6/7（tiering 跳过 filter；combined 保留 forced pass + 每序列一次 promo
    扫描）；rebase mm-new；多处 Sashiko 修正
  review_outcome: 发出当日无新 review
upstream_commit: null
fixes_commit: null
merged_branch: null
merge_assessment:
  likelihood: high
  blocking_issues:
  - v7 的 6/7 拆分需 Chris Down 确认
  - sched 侧 fair.c 改动的收取路径未明（base 为 akpm/mm）
  next_action: 等 Chris Down 确认 combined-mode 拆分方案后经 mm 树收取，1-7 可 backport
contribution_opportunities:
- kind: testing
  description: 在带 secondary MMU 的平台量化 tiering 空遍历与 change_pud_range 先失效的开销
- kind: extend
  description: 验证 runtime 切换 balancing mode 时 VMA promo_only 状态机的过渡行为
generated_at: '2026-12-19T15:30:00'
source_email_count: 10
related_articles:
- sched-20261210-004
tags:
- numa_balancing
title: 'sched/numa: stop VMA scan filters from gating promotion'
layout: article
---

## TL;DR

本文为增量更新，完整脉络见下。

- <a class="article-ref" href="/lkm/2026/11/10/sched-20261110-002-sched-numa-stop-vma-scan-filters-from-gating-promotion.html">sched-20261110-002</a>：Gregory Price（Meta）发 v5 七补丁系列，修 NUMA balancing 的 fault-injection（PROT_NONE 喷涂）侧被「为 socket 放置设计的过滤器」误伤、导致内存 tier 升级（promotion）被完全卡死的问题：AMD Zen5（768GB DRAM + 256GB CXL）实测 DRAM 带宽 150-200→250+ GB/s、CXL 带宽 40-45→5-10 GB/s、请求延迟从 >5ms 降到 800us-2ms。
- <a class="article-ref" href="/lkm/2026/12/10/sched-20261210-004-sched-numa-stop-vma-scan-filters-from-gating-promotion.html">sched-20261210-004</a>：v6（8 补丁）发出，新增 patch 4 修扫描预算恰好在 VMA 最后一块用完时 `prev_scan_seq` 不更新的既存 bug；**Chris Down 给 patch 3 `Reviewed-by`+`Tested-by`、patch 4 `Reviewed-by`**，但对 patch 6 提出 combined mode 下 force pass 的疑虑；作者回应会看。
- <a class="article-ref" href="/lkm/2026/12/18/sched-20261218-005-sched-numa-stop-vma-scan-filters-from-gating-promotion.html">sched-20261218-005</a>（今天）：**v7（9 补丁）发出**——把 v6 patch 6 按模式拆成两枚（tiering-only 跳过 PID filter；combined mode 保留 filter 与 forced pass、给被跳过的 VMA 每个序列一次 promotion-only 扫描），rebase 到 mm/mm-new；新增 patch 1 返回空模式时提前退出等修正。当天无新 review。

## 背景与问题

NUMA balancing 同时用 hinting fault 做任务放置（placement）与内存分层升级（promotion）。为避免无益的 socket 间放置抖动而设计的过滤器（只读文件 VMA、PID-inactive VMA 等）同时把 promotion 也卡死：全局 balancing mode 描述的是启用了哪些机制，而不描述单次 VMA/PTE 遍历的**意图**（placement vs promotion）。作者在测 fairness 控制时发现 numa balancing 在最近一个 shmem 修复后完全失效——热内存永久滞留 CXL 慢层（无 numactl/mbind/cpuset.mems 干预）。生产环境用 `kernel.numa_balancing=2`（tiering），与 mode 3（combined）的交互也由本系列处理。

## 技术方案

v7 九补丁（10 文件 +170/−76，base `mm-stable`，git tree akpm/mm）：

- 1/9 `mm: support promotion-only NUMA hinting scans`：新增 `MM_CP_PROT_NUMA_PROMO_ONLY`，`task_numa_work()` 从一次 balancing mode 读数决定每 VMA 的遍历类型，`folio_can_map_prot_numa()` 在使用点取单线程私有状态（代价：每 folio 一次 `mm_users` 原子读）。
- 2/9 `mm: allow shared folios to be promoted to a fast tier`：允许 COW 共享/多进程可执行文件 folio 参与**仅限慢层→顶层**的 promotion（阻止东西向与北→南迁移）；`folio_use_access_time()` 改名 `folio_numab_promotable()`。已带 Acked-by David Hildenbrand、Reviewed-by Bharata B Rao / Chris Down / Zi Yan、Tested-by Chris Down。
- 3/9 `sched/numa: scan read-only file mappings in tiering mode`：只读文件 VMA 在 tiering 下做 promotion-only 扫描（保留 placement 限制）；两模式都未设时提前 return（避免误导性 NUMAB_SKIP_SHARED_RO trace）。
- 4/9 `sched/numa: record VMA scan completion when the budget ends with the VMA`：修既存 bug（预算在 VMA 末块耗尽时跳过 completion 更新，starvation 检查使 PID filter 无法跳过该 VMA）。
- 5/9 `sched/numa: separate VMA placement from scan continuation`：`vma_is_accessed()` 拆成 `vma_needs_placement_scan()` + 显式 continuation 跟踪（`vma_numab_state->promo_only` 标记恢复的扫描保持原策略）；用窗口本地游标而非 `mm->numa_scan_offset` 测 continuation（mmap_lock 只读持有时其它线程可能移共享 offset）。
- 6/9 `sched/numa: scan PID-inactive VMAs for promotion in tiering mode`：tiering-only 模式直接跳过 PID filter（附已知代价说明：顶层内存遍历不改 PTE 的开销、`change_pud_range()` 先失效二级 MMU）。
- 7/9 `sched/numa: scan PID-inactive VMAs for promotion in combined mode`：combined 模式保留 PID filter 与 forced pass，被跳过的 VMA 每序列获得一次 promotion-only 扫描（记 `prev_promo_scan_seq`），placement 仍等 forced pass。
- 8-9/9：`change_protection()` flags 用 `BIT()`、NUMA balancing 代码改用 `vma_test()` flag helper（David/Lorenzo 要求的独立清理）。

backport 结构：patches 1-7 是可 backport 修复集（5 是 6/7 的地基，应一起；7 backport 需带 4）；8-9 独立清理。

## 版本演进与当前进展

*current_version: v7（2026-12-18，`<20261217-sched-numa-stop-vma-scan-filters-from-ga-v7-0-73f0f321026d@gourry.net>`）*

- v6→v7：rebase 到 mm/mm-new；patch 3 在两模式都未设时提前返回（Sashiko）；patch 5 用窗口本地游标测 continuation、`promo_only` 加 READ_ONCE/WRITE_ONCE（Sashiko）；**v6 patch 6 按模式拆为 6+7**（Chris Down + Sashiko 指出 v6 直接绕过 filter 会禁用 forced pass、把 placement 推迟 get_nr_threads() 个序列）；patch 6 changelog 补记已知代价（Sashiko）。

## Maintainer 意见与讨论焦点

- v7 发出当天（12-18）无新回复。此前关键意见均已落实：Chris Down 的 patch 6 combined-mode 疑虑 → 拆分方案；David Hildenbrand / Zi Yan / Lorenzo Stoakes 的 review/ack 已进各补丁 tag。
- 未解决：无公开分歧；系列横跨 mm 与 sched（kernel/sched/fair.c 136 行改动），最终经 akpm 还是 tip 收取未在邮件中明确（base-tree 为 akpm/mm）。

## 合入评估

*likelihood=high*。v5→v7 六轮迭代，核心补丁已带 David Hildenbrand（Acked-by）、Chris Down（Reviewed-by+Tested-by）、Bharata B Rao、Zi Yan、Lorenzo Stoakes 的 tag；v7 是对 Chris Down 最后一条 combined-mode 意见的结构性响应（拆分补丁）。*blocking_issues*：v7 的 6/7 拆分方案尚需 Chris Down 确认（其 v6 意见正是针对这枚）；sched 侧改动（fair.c）是否需要 sched 维护者另行表态未明。*next_action*：等 Chris Down 对 v7 7/9 的确认与 akpo mm 窗口收取；backport 依赖矩阵已在 cover 写明。*status=under_review*。

## 效果评估

- 生产数据（v7 前的版本，AMD Zen5、768GB DRAM + 256GB CXL、两个 ~430GB 数据库、大 shmem VMA）：DRAM 带宽 150-200 → 250+ GB/s；CXL 带宽 40-45 → 5-10 GB/s（不再打满设备）；请求延迟 >5ms → 800us-2ms；热内存正确回到本地节点。
- patch 7 的 corner case 数据（4-CPU VM、64 线程进程读 32MB，combined mode，3-4 次）：到达 90% 在 node0 的秒数——修复前 3.3-3.6s、PID filter 绕过 24.3-28.9s、本补丁 0.2-5.1s；40 个此类 VMA + 低层内存场景：combined 21-25s → 10-22s，tiering <0.7s。
- v7 本身（主要影响 corner case）只在双 DRAM 节点 + dax/kmem 低层的 VM 测试过。

## 我可以参与的点

- kind: testing — patch 6/7 的已知代价（tiering 模式下顶层内存的空遍历、`change_pud_range()` 对二级 MMU 的先失效）在作者环境未单独量化；在带 IOMMU/secondary MMU 的平台上量化这部分开销是现成的贡献点。
- kind: extend — `promo_only` 状态与 runtime SMT/亲和变化无耦合，但 runtime 切换 balancing mode（2↔3）时 VMA 状态机的过渡行为未讨论，可作为后续补丁验证。

## 参考链接

- lore thread: https://lore.kernel.org/all/20261217-sched-numa-stop-vma-scan-filters-from-ga-v7-0-73f0f321026d@gourry.net/
- v6: https://lore.kernel.org/linux-mm/20261210022805.3519876-1-gourry@gourry.net/
- v5: https://lore.kernel.org/linux-mm/20261110150446.2452975-1-gourry@gourry.net/
- 相关旧文: <a class="article-ref" href="/lkm/2026/12/10/sched-20261210-004-sched-numa-stop-vma-scan-filters-from-gating-promotion.html">sched-20261210-004</a>（v6 与 Chris Down 意见）
- tip-bot commit: 未获取到
