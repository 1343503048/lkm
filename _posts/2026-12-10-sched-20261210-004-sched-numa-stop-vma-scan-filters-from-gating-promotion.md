---
id: sched-20261210-004
date: '2026-12-10'
subject: 'sched/numa: stop VMA scan filters from gating promotion'
subsystem: sched
type: fix
status: under_review
severity: high
thread_root_msgid: <20261110150446.2452975-1-gourry@gourry.net>
lore_url: https://lore.kernel.org/all/20261210022805.3519876-1-gourry@gourry.net/
authors:
- Gregory Price
maintainers_involved:
- David Hildenbrand
current_version: v6
patch_series:
- version: v5
  msgid: <20261110150446.2452975-1-gourry@gourry.net>
  date: '2026-11-10'
  summary: 七补丁：把扫描意图传入 prot_none 注入，promotion-only 扫描穿透放置过滤器；补丁 1-5 可 backport、4/5
    必须成对，6-7 清理
  review_outcome: patch 4 采纳 David 的格式化意见；sashiko east-west false positive 在 changelog
    记录
- version: v6
  msgid: <20261210022805.3519876-1-gourry@gourry.net>
  date: '2026-12-10'
  summary: 八补丁：新增 patch 4 修扫描预算在 VMA 最后一块耗尽时不更新 prev_scan_seq 的既存 bug；补全 backport
    依赖与测试数据
  review_outcome: Chris Down 给 patch 3 R-b+T-b（验证 promotion）、patch 4 R-b，并对 patch
    6 在 mode 3 下缺 force pass 提疑虑；David Hildenbrand 在 patch 3/5 Acked-by；作者称接近收敛
upstream_commit: null
fixes_commit: null
merged_branch: null
merge_assessment:
  likelihood: medium
  blocking_issues:
  - patch 6 在 combined mode（numa_balancing=3）下是否需保留 force pass 未与 Chris Down 达成共识
  - 跨 mm 与 sched 子系统，需双方维护者确认收取
  - patch 4/6 backport 依赖需 stable 维护者认可
  - 本日缓存未见 sched/numa 核心维护者表态
  next_action: Gregory 回应 Chris Down 的 mode 3 数据与 Sashiko 报告，决定 patch 6 是否调整；发 v7
    或回复结论；请求 sched/numa 与 mm 维护者确认
contribution_opportunities:
- kind: testing
  description: 在 CXL/分层内存平台复跑 shmem 大 VMA 与 Chris Down 的 mode 3 多线程场景，量化 patch 6 回访延迟与
    placement 影响
- kind: review
  description: 核对 patch 4 break/goto out 分支及 patch 5/6 promo_only 状态在续扫/跨线程/numab_state
    重建时的语义
- kind: discussion
  description: 参与 patch 6 在 numa_balancing=3 下 promotion-only 扫描与 placement 饥饿判定的取舍，以及
    patch 1-6 backport 打包
generated_at: '2026-12-10T23:59:00+08:00'
source_email_count: 9
related_articles:
- sched-20261110-002
tags:
- numa_balancing
title: 'sched/numa: stop VMA scan filters from gating promotion'
layout: article
---

## TL;DR

本文为增量更新，完整脉络见下。

- <a class="article-ref" href="/lkm/2026/11/10/sched-20261110-002-sched-numa-stop-vma-scan-filters-from-gating-promotion.html">sched-20261110-002</a>：Gregory Price（Meta）发 v5 七补丁系列，修复 NUMA balancing 的 fault-injection（PROT_NONE 喷涂）侧被「为 socket 放置设计的过滤器」误伤、导致内存 tier 升级（promotion）被完全卡死的问题：作者在测 fairness 控制时发现 numa balancing 在最近的 shmem 修复之后彻底失效，热内存长期滞留 CXL 慢层。系列把「扫描意图（placement vs promotion）」显式下传，保留放置扫描的过滤、但允许 promotion-only 扫描穿透这些过滤器。AMD Zen5（768GB DRAM + 256GB CXL）实测 DRAM 带宽 150-200→250+ GB/s、CXL 带宽 40-45→5-10 GB/s、请求延迟从 >5ms 降到 800us-2ms。补丁 1-5 是可 backport 的修复集，6-7 是独立清理。
- sched-20261210（今天）：**v6（8 补丁）发出**，新增 patch 4 修一个既存 bug（`task_numa_work()` 扫描预算恰好在 VMA 最后一块用完时跳过 `prev_scan_seq` 更新，导致 starvation 检查使 PID filter 失效）；patch 3/5/6 补上 backport 依赖说明（patch 1-6 为可 backport 修复集，5 与 6 必须一起 backport，6 还需 patch 4）；patch 7/8 为 `change_protection()` flags 用 `BIT()` 与 VMA flag helper 清理。**Chris Down 给出实测 review**：patch 3 `Reviewed-by` + `Tested-by`（「verified affected pages now get promoted」），patch 4 `Reviewed-by`，但在 patch 6 提出 combined mode（mode 3）下仍需 force pass 的疑虑——64 线程/100-200ms scan period 下受影响 VMA 要 16-23 秒才回来（对比无此改动或 mode 1 的几秒）。Gregory 回应会看，并在等 Sashiko 报告，称「I think we're close on this though」。

## 背景与问题

（承接 <a class="article-ref" href="/lkm/2026/11/10/sched-20261110-002-sched-numa-stop-vma-scan-filters-from-gating-promotion.html">sched-20261110-002</a>）NUMA balancing 同时用 hinting fault 做两件事：任务放置（task placement）和内存层升级（memory-tier promotion）。为「避免无谓的 socket 放置 fault」而设计的一批过滤器，也一并拦掉了升级。作者在测 fairness 控制 [1] 时观察到层间带宽利用异常，追查到 numa balancing 已完全失效，起点是最近的 shmem 修复 [2]。这些测试负载不使用任何其他 NUMA 控制（无 numactl/mbind/mempolicy，无 cpuset.mems），所以问题出在 fault-injecting 侧（喷 PROT_NONE）而非 fault-handling 侧。

核心症结：全局 balancing mode 只表达了「哪些机制被启用」，没有表达某次 VMA/PTE 遍历的「意图」（是放置还是升级）。本系列把扫描意图传入 prot_none 注入逻辑，同时保留放置扫描原有的过滤。

v6 补充的问题与背景：
- 某 VMA 的 `prev_scan_seq` 在扫描预算于最后一块用完时被跳过更新，`vma_is_accessed()` 的 starvation 检查（`numa_scan_seq > prev_scan_seq + get_nr_threads()`）持续通过，PID filter 无法跳过该 VMA，造成大量无效扫描（patch 4）。
- 全局 `numa_balancing=2` 用于生产，但 `numa_balancing=3`（combined mode）存在 subtle interaction，本系列一并处理；patch 6 需在 mode 3 下对 PID-inactive VMA 做 promotion-only 扫描，同时不让 promotion-only scan 拖延 placement starvation horizon。

## 技术方案

（承接 <a class="article-ref" href="/lkm/2026/11/10/sched-20261110-002-sched-numa-stop-vma-scan-filters-from-gating-promotion.html">sched-20261110-002</a>）v5 的 10 文件 +140/−73 系列把扫描推理（reasoning）下沉进 prot_none 注入：① `mm: support promotion-only NUMA hinting scans`（在 folio eligibility 检查里派生私有 VMA 状态）；② `mm: allow shared folios to be promoted to a fast tier`（并把升级谓词改名为 `folio_numab_promotable()`）；③ `sched/numa: scan read-only file mappings in tiering mode`（用 promotion-only 扫描穿透 legacy file placement 过滤器）；④ `sched/numa: separate VMA placement from scan continuation`；⑤ `sched/numa: scan PID-inactive VMAs for promotion` 并单独记账 placement 扫描。补丁 4/5 同属一个修复、为便于 review 拆开，但必须一起 backport。补丁 6/7 是独立清理（`change_protection()` flags 用 `BIT()`、NUMA balancing 代码改用 VMA flag API）。

**v6 的 8 补丁（10 文件 +148/−73）**：

1. `mm: support promotion-only NUMA hinting scans`：新增 promotion-only NUMA protection walk，在 folio eligibility 检查中派生私有 VMA 状态。
2. `mm: allow shared folios to be promoted to a fast tier`：允许合格 shared folio 升级到 fast tier，promotion 谓词改名 `folio_numab_promotable()`。
3. `sched/numa: scan read-only file mappings in tiering mode`：按 VMA 决定 walk 类型（`placement_scan = balancing`，只读 file mapping 时降为 promotion-only；未开 tiering 则照旧 skip），仅对只读 file mapping 保留原过滤；`Fixes: c574bbe91703`，`Acked-by: David Hildenbrand`。作者报告在 768GB DRAM + 256GB CXL 上两个约 430GB 数据库的 185MB 主二进制有 169MB 长期滞留在 CXL，改动后 tier residency 跟随 runtime hotness。
4. `sched/numa: record VMA scan completion when the budget ends with the VMA`（v6 新增，Sashiko 报告）：`task_numa_work()` 的 chunk 循环预算耗尽时用 `break` 退出而非 `goto out`，循环结束后若 `end != vma->vm_end` 才 `goto out`，否则更新 `prev_scan_seq`；在 completion 更新后再查一次 `pages <= 0 || virtpages <= 0` 并 `goto out`。`Fixes: f22cde4371f3`，`Cc: stable`。测试 64MB VMA + 64MB scan size（无任务 hint fault）：改前扫描 66 次仅 4 次被 pid_inactive 跳过，改后扫描 98 次、跳过 96 次。
5. `sched/numa: separate VMA placement from scan continuation`：将 `vma_is_accessed()` 重命名为 `vma_needs_placement_scan()`；在 `struct vma_numab_state` 新增 `bool promo_only`，在 `task_numa_work()` 中区分 `placement_due`、`scan_started` 与 `pid_scan_allowed`，继续扫描的 VMA 沿用开始时策略；`Fixes: fc137c0ddab2`，`Acked-by: David Hildenbrand`。
6. `sched/numa: scan PID-inactive VMAs for promotion`：`pid_scan_allowed = tiering || vma_pids_forced || placement_due`，让 tiering 绕过 PID 过滤；新增 `prev_placement_scan_seq`，promotion-only 扫描仍更新 `prev_scan_seq` 但不推进 placement starvation horizon；`Fixes: fc137c0ddab2`。作者报告 768GB DRAM + 256GB CXL 上 2,537 个覆盖 84GB 的 VMA 被当作 inactive 跳过、热 20GB hash table 全困在 CXL 使 CXL 带宽打满。
7. `mm: use BIT() for change_protection() flags`：独立清理。
8. `mm: use VMA flag helpers in NUMA balancing`：独立清理。

Backport 说明：patch 1-6 为稳定 backport 修复集；patch 5 与 6 技术上属同一修复、拆开仅为便于 review，必须一起 backport；patch 4 修既有 bug 可单独应用；patch 6 依赖 patch 4（`prev_placement_scan_seq` 与 patch 4 更新点配合）。

## 版本演进与当前进展

*current_version: v6（2026-12-10，`<20261210022805.3519876-1-gourry@gourry.net>`，8 补丁）*。

- v5（2026-11-10，`<20261110150446.2452975-1-gourry@gourry.net>`）：patch 4 一处格式化改动与 changelog 注释（回应 David 与 sashiko 的 east-west false positive 问题）；已相当成熟。
- **2026-12-10（今天）**：v6 发出，新增 patch 4（Sashiko 报告的 VMA scan completion bug），更新 backport 依赖与测试数据；当日 Chris Down 对 patch 3（R-b+T-b）、patch 4（R-b）给出正面评审，对 patch 6 提出 combined mode 性能疑虑；Gregory 回复会检查、等 Sashiko 队列报告并认为接近收敛。无 v7。

## Maintainer 意见与讨论焦点

- **Chris Down（reviewer，非 maintainer）**：
  - patch 3：确认受影响页现在会被 promotion，「Reviewed-by」+「Tested-by」。
  - patch 4：给 `Reviewed-by`。
  - patch 6：指出 combined mode（mode 3）可能仍需要 force pass，否则对非 `placement_due` 的 VMA 会漏掉 placement hinting faults、PID history 更新、starvation fallback 等工作；其 64 线程 + 100-200ms scan period 测试显示受影响 VMA 在 mode 3 下需 16-23 秒才回来，而 mode 1 或未加此改动时只要几秒。
- **David Hildenbrand（mm 维护者）**：在 patch 3 与 patch 5 中记录 `Acked-by`（历史/本轮补丁内 tag，具体评审邮件未在 20261210 缓存中）。
- **Gregory Price（作者）**：感谢测试，称「i'll give it a look. I see some sashiko reports in the queue as well so i'll wait for those to come in. I think we're close on this though.」
- **Sashiko（自动 review bot）**：v6 新增 patch 4 即回应 Sashiko 的 scan-completion 报告（`sashiko-outbox-207664@kernel.org`）；作者表示仍在等本轮 Sashiko 报告入队。
- 未决焦点：patch 6 在 combined mode 下是否需要一个 force pass 以维持 placement 处理与 PID history（Chris Down 的疑虑），以及由此带来的响应延迟；无 NAK。

## 合入评估

*likelihood=medium*。修复动机与 AMD Zen5 实测数据非常清晰，v6 补齐了 patch 4 的既存 bug、明确了 backport 边界，并获 Chris Down 对 patch 3/4 的 R-b/T-b 与 patch 3 的实际 promotion 验证；但 patch 6 在 combined mode 的语义存在未解决的 reviewer 疑虑（需作者回应或调整实现），且跨 mm/sched 两子系统仍需维护者收取。

*blocking_issues*：
- patch 6 在 mode 3/combined mode 下是否需保留 force pass，未与 Chris Down 达成共识；
- 跨 mm（memory tiering）与 sched（numa balancing）两子系统，需双方维护者确认归属与收取；
- patch 4/6 的 backport 依赖关系需 stable 维护者认可；
- 本日缓存未见 sched/numa 核心维护者（如 Peter Zijlstra / Ingo Molnar）表态。

*next_action*：Gregory 审阅 Chris Down 的 mode 3 时序数据与 Sashiko 报告，决定 patch 6 是否调整（例如保留 placement 必需路径的 force pass）；等待 Sashiko 全部报告后发 v7 或回应；请求 sched/numa 与 mm 维护者确认后推进。

## 效果评估

- **作者 AMD Zen5（768GB DRAM + 256GB CXL，两个约 430GB shmem 数据库 VMA，numa_balancing=2）**：打补丁前 DRAM 带宽 150-200 GB/s、CXL 40-45 GB/s 饱和、请求延迟 >5ms 且长尾、大量热内存滞留 CXL；打补丁后 DRAM 250+ GB/s 持续、CXL 约 5-10 GB/s、延迟 800us-2ms、热内存正确迁移到本地节点。
- **patch 3 二进制驻留**：185MB 主二进制中 169MB 曾永久滞留 CXL，改动后 tier residency 跟随 runtime hotness（定性+量级）。
- **patch 4 测试**：64MB VMA、64MB scan size、无任务 hint fault：改前扫描 66 次仅 4 次 pid_inactive 跳过；改后扫描 98 次、96 次跳过。
- **patch 6 数据**：768GB DRAM + 256GB CXL 上 2,537 个覆盖 84GB 的 VMA 被跳过；20GB 热 hash table 全在 CXL，CXL 带宽 45GB/s（maxed）→5-10GB/s、DRAM ~200→250+ GB/s，数据库吞吐显著改善。另提到此前热内存被正确迁移回本地节点。
- **Chris Down review 数据**：64 线程、100-200ms scan period 下 mode 3 受影响 VMA 需 16-23 秒回访，mode 1 或原行为约数秒（用于质疑 patch 6 在 combined mode 的行为）。
- 以上为主观测试数字，未给出置信区间或标准 benchmark 名称之外的统计。

## 我可以参与的点

- **testing**：在 CXL/NUMA tiering 平台（或 QEMU 模拟分层内存）复跑作者的 shmem 大 VMA 负载与 Chris Down 的 mode 3 多线程场景，量化 patch 6 下 VMA 回访延迟与 placement fault/PID history 是否受影响，把数据回帖帮助确定是否需要 force pass。
- **review**：核对 patch 4 的 `break`/`goto out` 分支在 VMA 最后一块、`pages <= 0`、`vma_pids_forced` 与 `mm->numa_scan_offset` 交互上的完备性；检查 patch 5/6 的 `promo_only` 状态在跨线程续扫、重新分配 `numab_state` 时的初始值与回退策略。
- **discussion**：在列表参与 patch 6 在 `numa_balancing=3` 下的语义取舍（promotion-only 扫描是否应计入 placement 饥饿判定），以及 patch 1-6 backport 打包方式。

## 参考链接

- v6 cover（今天）: https://lore.kernel.org/all/20261210022805.3519876-1-gourry@gourry.net/
- v6 patch 3/8: https://lore.kernel.org/all/20261210022805.3519876-4-gourry@gourry.net/
- v6 patch 4/8: https://lore.kernel.org/all/20261210022805.3519876-5-gourry@gourry.net/
- v6 patch 5/8: https://lore.kernel.org/all/20261210022805.3519876-6-gourry@gourry.net/
- v6 patch 6/8: https://lore.kernel.org/all/20261210022805.3519876-7-gourry@gourry.net/
- Chris Down review patch 3: https://lore.kernel.org/all/axovfphyWRymoKu_@chrisdown.name/
- Chris Down review patch 4: https://lore.kernel.org/all/axovgiJNOOrftQxA@chrisdown.name/
- Chris Down review patch 6（mode 3 疑虑）: https://lore.kernel.org/all/axovhvtE9jShNrCm@chrisdown.name/
- Gregory Price 回复 Chris Down: https://lore.kernel.org/all/179687847168.3270528.4918267433895287192.b4-reply@b4/
- v5 cover（历史）: https://lore.kernel.org/all/20261110150446.2452975-1-gourry@gourry.net/
- fairness 控制背景 [1]: https://lore.kernel.org/all/20260807202059.2620949-1-joshua.hahnjy@gmail.com/
- shmem 修复背景 [2]: https://lore.kernel.org/all/20260629163337.1264881-1-hannes@cmpxchg.org/
- tip-bot commit: 未获取到
- stable backport: 未获取到
