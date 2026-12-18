# sched/topology: Fix sd_share_id of CPUs without a cluster domain

## TL;DR

Keisuke Nishimura（INRIA）修 `sd_share_id` 的两个分配错误：当某 CPU 没有 cluster domain 时，id 回退到 LLC 的第一个 CPU，导致 ① 与同 LLC 内某个 cluster 的 id 撞车（CPU 被 isolated/offline 时触发），② 在没有 cluster domain（cluster 退化为 SMT domain）的混合拓扑上让不共享 L2 的 CPU 判定为共享资源（如 Alder Lake）。修法是按「cluster 首 CPU → SMT 首 CPU → 自身 CPU」选 id。带 `Fixes: b95303e0aeaf ("sched: Add cpus_share_resources API")`；作者注明第二类改动可能影响 `select_idle_sibling()` 的选核结果但无 Alder Lake 机器、未测性能。

## 背景与问题

`sd_share_id` 的语义是：两个 CPU 若 `sd_share_id` 相同，则应共享资源（在 cluster 机器上是同一 L2/L2 tag，无 cluster 机器的对应语义由 `cpus_share_resources()` 定义）。该 id 只被 `cpus_share_resources()` 使用，而 `cpus_share_resources()` 的调用者都会先检查 `sched_cluster_active`。

当前实现 `update_top_cache_domain()` 在 `sd_llc` 分支里先取 `id = cpumask_first(sched_domain_span(sd))`（LLC 首 CPU），然后若有 `SD_CLUSTER` 域再用 cluster 首 CPU 覆盖。这造成两类错误：

1. **同 LLC 内有 cluster、但某 CPU 没有 cluster domain**（例如该 CPU 被 isolated/offline）时，`sd_share_id` 会撞上某个 cluster 的 id（图中 CPU 7）：

```
  CPU                    0   1   2   3   4   5   6   7
  L2 (hardware)         [------][------][------][------]
  cluster domain        [------][------][------]
  LLC domain            [--------------------------]
  sd_share_id (current)  0   0   2   2   4   4   0
  sd_share_id (patch)    0   0   2   2   4   4   6
```

2. **某 CPU 的 L2 只被 SMT 兄弟共享**时，cluster domain 退化为 SMT domain，该 CPU 仍以 LLC 首 CPU 作 `sd_share_id`，于是 `cpus_share_resources()` 对不共享 L2 的两个 CPU 返回 true（如 Alder Lake）：

```
  CPU                    0   1   2   3   4   5   6   7
  L2 (hardware)         [------][------][--------------]
  SMT domain            [------][------]
  cluster domain                        [--------------]
  LLC domain            [------------------------------]
  sd_share_id (current)  0   0   0   0   4   4   4   4
  sd_share_id (patch)    0   0   2   2   4   4   4   4
```

引入该 API 的提交：`Fixes: b95303e0aeaf ("sched: Add cpus_share_resources API")`。作者说明该问题是通过在 QEMU 上随机测试发现的，并使用了 coding agents 协助写补丁。

## 技术方案

2 个文件共 +7/-6（kernel/sched/topology.c 9 行、kernel/sched/core.c 4 行注释）：

- `update_top_cache_domain()`：
  - 删除 `sd_llc` 分支里 `id = cpumask_first(sched_domain_span(sd))` 的初值赋值（不再以 LLC 首 CPU 作为默认 id）；
  - 在选择 `SD_CLUSTER` 域时：`sd = lowest_flag_domain(cpu, SD_CLUSTER); if (!sd) sd = lowest_flag_domain(cpu, SD_SHARE_CPUCAPACITY);`（无 cluster domain 时退到 SMT domain）；
  - `if (sd) id = cpumask_first(sched_domain_span(sd));`，否则保留更早初始化的自身 CPU ID（即「cluster 首 CPU → SMT 首 CPU → 自身 CPU」三级回退）；
  - 注释改写为「The first CPU of the cluster domain, or of the SMT domain without one, or the CPU itself.」
- `cpus_share_resources()` 的注释更新为「Whether CPUs are in the same cluster or, without a cluster domain, the same SMT core.」（原注释为「LLC on non-cluster machines and LLC tag or L2 on machines with clusters」）。
- 设计取舍：不再用 LLC 首 CPU 作为保底 id（那是导致两类撞车的根源），改用 SMT 首 CPU（同 core 的兄弟显然共享资源，语义上强于同 LLC），最终以自身 CPU ID 保底保证每个无 cluster 的 CPU 有唯一 id。非 cluster 机器上的 id 也会变化，但作者认为不影响行为，因为那里不会调用 `cpus_share_resources()`。

## 版本演进与当前进展

*current_version: v1（2026-12-04，`<20261204145254.145557-1-keisuke.nishimura@inria.fr>`，单补丁）*。v1 刚发出，当日缓存无 review 意见。

## Maintainer 意见与讨论焦点

暂无维护者/资深成员表态（本日缓存仅含该补丁，未见 Peter Zijlstra、Vincent Guittot、Ingo Molnar 回复）。无 NAK。作者自曝的潜在争议点：第二类修法会改变 `select_idle_sibling()` 的结果、可能影响性能，但「I don't have access to an Alder Lake machine, so I have not tested the performance on it.」。

## 合入评估

*likelihood=unknown*。修复目标明确（`sd_share_id` 撞车在两处拓扑下都可构造），改动范围小且有清晰示意；但缺少可合入所需的关键信息：① 正确性证明/影响面（作者认为非 cluster 机器不变，但未列出受影响拓扑）；② 第二类改动对 `select_idle_sibling()`/性能的影响未测且可能被维护者要求补数据（Alder Lake 类混合拓扑）；③ 无 review、无 selftest/复现脚本（作者提到随机测试于 QEMU 发现，但未附脚本）。*blocking_issues*：① 无 review；② Alder Lake（L2 只被 SMT 共享）场景缺性能数据；③ 需确认 `SD_SHARE_CPUCAPACITY` 域不存在时（无 SMT）回退到自身 CPU ID 对 `cpus_share_resources()` 的语义是否与现有调用者预期一致。*next_action*：等 sched/topology 维护者评审；作者应补充 QEMU 随机测试脚本与混合拓扑（Alder Lake 类）下的选核/性能数据。

## 效果评估

无性能数据（作者明确未在 Alder Lake 上测试）。正确性方面，补丁把两个错误 id 映射改成图中「patch」行：第一例 CPU 7 的 id 由 0 变为 6（避免与 CPU 0/1 所在 cluster 撞车）；第二例 CPU 2/3 的 id 由 0 变为 2（避免与 CPU 0/1 误判共享资源）。作者自述问题来源于 QEMU 上的随机测试，但未给出测试统计或失败计数。

## 我可以参与的点

- **testing**：在有 cluster domain 的高核数 arm64/x86 机器与 Alder Lake（L2 仅 SMT 共享）机器上分别测量补丁前后的 `select_idle_sibling()` 命中率与常见基准，补上作者缺失的性能数据；并在 QEMU 上搭出文中两种拓扑，验证 `sd_share_id` 数组与图示一致。
- **review**：审查 `SD_SHARE_CPUCAPACITY` 回退在无 SMT 拓扑下退到自身 CPU ID 是否会让 `cpus_share_resources()` 对自身之外的 CPU 恒为 false，并核对 `sched_cluster_active` 守卫是否覆盖所有调用点。
- **discussion**：在邮件列表确认 `cpus_share_resources()` 对「无 cluster 但同 LLC」机器的语义应是什么（当前 API 注释与实现已分叉），建议与 `sched_cluster_active` 的调用约定一并对齐文档。

## 参考链接

- lore thread（v1）: https://lore.kernel.org/all/20261204145254.145557-1-keisuke.nishimura@inria.fr/
- tip-bot commit: 未获取到
- stable backport: 未获取到

---
id: sched-20261204-012
date: '2026-12-04'
subject: "sched/topology: Fix sd_share_id of CPUs without a cluster domain"
subsystem: sched
type: fix
status: under_review
severity: low
thread_root_msgid: "<20261204145254.145557-1-keisuke.nishimura@inria.fr>"
lore_url: "https://lore.kernel.org/all/20261204145254.145557-1-keisuke.nishimura@inria.fr/"
authors: [Keisuke Nishimura]
maintainers_involved: []
current_version: v1
patch_series:
  - version: v1
    msgid: "<20261204145254.145557-1-keisuke.nishimura@inria.fr>"
    date: '2026-12-04'
    summary: "sd_share_id 改为 cluster 首 CPU → SMT 首 CPU → 自身 CPU 三级回退，不再用 LLC 首 CPU 作默认"
    review_outcome: "暂无 review"
upstream_commit: null
fixes_commit: "b95303e0aeaf"
merged_branch: null
merge_assessment:
  likelihood: unknown
  blocking_issues:
    - "尚无 review"
    - "Alder Lake（L2 仅被 SMT 共享）场景缺少性能数据"
    - "需确认无 SMT 时回退到自身 CPU ID 与 cpus_share_resources() 调用者语义一致"
  next_action: "等 sched/topology 维护者评审；作者补 QEMU 随机测试脚本与混合拓扑性能数据"
contribution_opportunities:
  - kind: testing
    description: "在 cluster 机器与 Alder Lake 类机器测补丁前后 select_idle_sibling() 命中率/基准，并在 QEMU 复现文中两种拓扑"
  - kind: review
    description: "核对 SD_SHARE_CPUCAPACITY 回退到自身 CPU ID 的语义与 sched_cluster_active 守卫覆盖"
  - kind: discussion
    description: "推动统一 cpus_share_resources() 对无 cluster 机器的语义与文档"
generated_at: "2026-12-04T23:59:00+08:00"
source_email_count: 1
related_articles: []
tags: [topology]
---
