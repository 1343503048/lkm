---
id: sched-20261211-002
date: '2026-12-11'
subject: 'sched/topology: Preserve shared claims for single-CPU domains'
subsystem: sched
type: fix
status: under_review
severity: medium
thread_root_msgid: <20261203125235.180354-1-keisuke.nishimura@inria.fr>
lore_url: https://lore.kernel.org/all/20261203125235.180354-1-keisuke.nishimura@inria.fr/
authors:
- Keisuke Nishimura
maintainers_involved:
- Valentin Schneider
current_version: v1
patch_series:
- version: v1
  msgid: <20261203125235.180354-1-keisuke.nishimura@inria.fr>
  date: '2026-12-03'
  summary: 2 补丁：patch 1 单 CPU 域复用 sched_domain_shared 时不覆盖 alloc_flags；patch 2 以 span
    weight 取代 SD flag 作为 claim key（alloc_flags 改名 alloc_weight）
  review_outcome: 12-03 发出时无 review；12-11 Valentin 要求 patch 1 补 hotplug 拓扑示例、patch
    2 保留 transient 注释；Keisuke 将在 v2 处理，无 NAK
upstream_commit: null
fixes_commit: 9e005ed21152
merged_branch: null
merge_assessment:
  likelihood: medium
  blocking_issues:
  - v2 尚未发出（patch 1 补 hotplug/LLC 示例，patch 2 保留 transient 注释）
  - 缺少 sched 维护者 review/收取
  - 需与已合入的 40fddc398878 及在途 topology 修复协调顺序
  next_action: Keisuke 发出 v2；等待 sched/topology 维护者评审收取
contribution_opportunities:
- kind: testing
  description: arm64 非对称 capacity + 多 LLC 拓扑下做 hotplug/domain rebuild，构造 LLC 只剩一个
    CPU 场景检查 sds 对象数量、sd->shared span 与 kmemleak
- kind: review
  description: 核对 alloc_weight/nr_idle_scan union transient 读与单 CPU 复用后的 claim/refcount
    守恒
- kind: discussion
  description: 验证非 NUMA 嵌套域 weight 唯一性论证是否覆盖所有 init_sched_domain_shared 调用路径
generated_at: '2026-12-11T23:59:00+08:00'
source_email_count: 4
related_articles:
- sched-20261203-011
tags:
- topology
- load_balance
title: 'sched/topology: Preserve shared claims for single-CPU domains'
layout: article
---

## TL;DR

本文为增量更新，完整脉络见下。

- <a class="article-ref" href="/lkm/2026/12/03/sched-20261203-011-sched-topology-preserve-shared-claims-for-single-cpu-domains.html">sched-20261203-011</a>：Keisuke Nishimura 发两补丁系列修复 `init_sched_domain_shared()` 的 `sched_domain_shared` 分配/复用逻辑（两者都标 `Fixes: 9e005ed21152 ("sched/topology: Allow multiple domains to claim sched_domain_shared")`）：① 单 CPU 域因后续会退化而临时复用已 claim 的 `sched_domain_shared` 时，原代码会把 `alloc_flags` 覆盖成自己的 flags，导致原域 span 内后续 CPU 跳过该对象、为同一 span 再 claim 一个；patch 1 改为复用时不改写已有 claim。② 原逻辑以 SD flag（`SD_ASYM_CPUCAPACITY`/`SD_SHARE_LLC`）为 claim key，使不同 span 的嵌套 `SD_ASYM_CPUCAPACITY_FULL` 域误共享同一个 `sched_domain_shared`；patch 2 改用 span weight（union 中 `alloc_flags` 改名 `alloc_weight`）作为 claim key，并把 `flags` 参数从 `init_sched_domain_shared()` 去掉。v1 刚发出，暂无 review 意见。
- sched-20261211（今天）：**Valentin Schneider 对两个补丁给出 review**。patch 1：他指出原以为只是重新编号（renumbering scheme），但理解后确认会修一些真实拓扑（「I think only through hotplug but maybe some cases exist out there」），建议在 changelog 中给出一个具体拓扑例子；Keisuke 回应「Yes, this fixes an issue that can occur when hotplug leaves only one CPU in an LLC. I will include such an example/explanation in the commit message in v2.」。patch 2：Valentin 确认 union 中 `nr_idle_scan` 的 transient 读仍只持续一个窗口、首个 tick 自愈，要求把这一点保留在注释中；Keisuke 同意并在 v2 保留/微调注释。两补丁都将进入 v2，无 NAK。

## 背景与问题

（承接 <a class="article-ref" href="/lkm/2026/12/03/sched-20261203-011-sched-topology-preserve-shared-claims-for-single-cpu-domains.html">sched-20261203-011</a>）

`build_sched_domains()` 中 `sched_domain_shared` 对象按 CPU 存放于 `d->sds`，由 `init_sched_domain_shared()` 在域 span 内寻找「尚未 claim（`!alloc_flags`）或已用相同 SD flag claim」的第一个对象复用；域分配完对象后通过 `sd->shared` 引用，工具函数 `claim_asym_sched_domain_shared()` 与 LLC 域的 claim 都走这里（LLC 路径带 `if (!sd->shared)` 判断，该判重由 Breno Leitao 的提交 `9e005ed21152` 之后的修复系列引入）。

该设计有两个缺陷（本系列 patch 1/patch 2 分别对应）：

1. **单 CPU 域覆盖已有 claim**：单 CPU 域（`sd->span_weight == 1`）因稍后会退化，允许临时复用 span 中已 claim 的 `sched_domain_shared`。但原条件 `if (!sds->alloc_flags || sd->span_weight == 1 || sds->alloc_flags == flags)` 会走同一个分支并执行 `sds->alloc_flags = flags;`——把已 claim 对象（原本属于较大 span 的原域）的 claim flags 改成单 CPU 域的 flags。之后原域 span 内其余 CPU 再来 claim 时，看到 `alloc_flags` 不再匹配、又不是 unclaimed，于是跳过该对象，为同一 span 再新建一个 `sched_domain_shared`，破坏「同一 span 共享同一对象」的约定（与 `9e005ed21152` 允许多域 claim 后引入的问题）。
2. **claim key 用 SD flag 太粗**：用 flag 作 key 时，嵌套但 span 不同的两个 `SD_ASYM_CPUCAPACITY_FULL` 域（例如 CPU 0 capacity 512、CPU 1-3 capacity 1024，inner 域 span {0,1} weight 2、outer 域 span {0,1,2,3} weight 4）都会用 `SD_ASYM_CPUCAPACITY` 匹配到同一个 `SDS[0]`，尽管它们覆盖不同 CPU 集合，本应各自拥有独立对象。patch 2 的图示：

```
CPU                                 0     1     2     3
Capacity                           512   1024  1024  1024
SD_ASYM_CPUCAPACITY_FULL (inner)   [---------]
SD_ASYM_CPUCAPACITY_FULL (outer)   [---------------------]

          Current                         This patch
Domain    alloc_flags         SDS         Span weight  SDS
Inner     SD_ASYM_CPUCAPACITY  SDS[0]      2            SDS[0]
Outer     SD_ASYM_CPUCAPACITY  SDS[0]      4            SDS[1]
```

今天 Valentin 的追问进一步明确了 patch 1 的实际触发场景：主要是 CPU hotplug 后一个 LLC 里只剩一个 CPU 时（hotplug leaves only one CPU in an LLC）会出现的拓扑；Keisuke 承诺在 v2 提交信息中给出这样的具体例子。

## 技术方案

（承接 <a class="article-ref" href="/lkm/2026/12/03/sched-20261203-011-sched-topology-preserve-shared-claims-for-single-cpu-domains.html">sched-20261203-011</a>）

两补丁（均基于 `kernel/sched/topology.c`）：

- **patch 1/2 `sched/topology: Preserve shared claims for single-CPU domains`**（`kernel/sched/topology.c`，+5/-1）：把 `sd->span_weight == 1` 从「可复用并覆盖 flags」的首个条件中拆出为独立分支：

```c
 		if (!sds->alloc_flags ||
-		    sd->span_weight == 1 ||
 		    sds->alloc_flags == flags) {
 			sds->alloc_flags = flags;
 			sd->shared = sds;
 			break;
 		}
+
+		if (sd->span_weight == 1) {
+			sd->shared = sds;
+			break;
+		}
```

即单 CPU 域仍可临时复用已 claim 对象，但不再改写其 `alloc_flags`，保持原 span 的 claim 有效。

- **patch 2/2 `sched/topology: Claim sched_domain_shared by span weight`**（`include/linux/sched/topology.h` 与 `kernel/sched/topology.c`，+11/-15）：把 claim key 从 SD flag 换成域 span weight。`struct sched_domain_shared` 的 union 中 `int alloc_flags` 改名 `int alloc_weight`，注释更新为「Span weight used to claim this object during allocation. Distinct overlapping spans (non-NUMA) have different weights.」并简化 transient 读 `nr_idle_scan` 的说明（读者可能看到 span weight 作为扫描界限）。`init_sched_domain_shared(struct s_data *d, struct sched_domain *sd, int flags)` 去掉 `flags` 参数，比较 `!sds->alloc_weight || sds->alloc_weight == sd->span_weight` 并写入 `sds->alloc_weight = sd->span_weight`；两个调用点 `claim_asym_sched_domain_shared()` 与 LLC 域 claim 都去掉 flag 实参。作者论证：两个调用者都不 claim `SD_NUMA` 域，且包含同一 CPU 的非 NUMA 域必然嵌套，因此 span 不同时 weight 必不同，足以区分不同 span。

两处改动都带 `Fixes: 9e005ed21152 ("sched/topology: Allow multiple domains to claim sched_domain_shared")`；没有提及被放弃的备选方案（如保留 flag key 额外加 span 比较）。

**今天的 review 后改动计划（v2）**：patch 1 的 commit message 增补「hotplug 后 LLC 只剩一个 CPU」的拓扑示例；patch 2 保留并调整 union 注释中「transient 观察到 span weight 作为扫描界限只影响一个窗口、首个 periodic tick 自愈」的说明。

## 版本演进与当前进展

*current_version: v1（2026-12-03，patch 1 `<20261203125235.180354-1-keisuke.nishimura@inria.fr>`、patch 2 `<20261203125235.180354-2-keisuke.nishimura@inria.fr>`，2 补丁）*。

- 2026-12-03：两补丁同时发出（无独立 cover letter 的缓存记录，patch 2 以 reply 形式挂在 patch 1 线程下）；当日无 review。
- **2026-12-11（今天）**：Valentin Schneider 分别回复 patch 1（`<xhsmhfqw5nk42.mognet@vschneid-thinkpadt14sgen2i.remote.csb>`）与 patch 2（`<xhsmhcxr9nj92.mognet@vschneid-thinkpadt14sgen2i.remote.csb>`）；Keisuke 回复 patch 1 会补 hotplug/LLC 例子（`<1c85686c-f017-49a0-b6c9-feb76b51e1ab@inria.fr>`），回复 patch 2 确认注释会保留并微调（`<a2a6beab-94ac-42f3-9d0b-de83d9ca358c@inria.fr>`）。v2 尚未发出。

## Maintainer 意见与讨论焦点

- **Valentin Schneider（sched/topology reviewer）**：
  - patch 1：「I thought this was just a renumbering scheme but AIIUC this fixes some actual topologies (I think only through hotplug but maybe some cases exist out there). Showcasing one such topology in the changelog would be helpful.」——认可修复实际价值，要求补充具体拓扑到 changelog。
  - patch 2：「That's still for one window, and still self-heals on the first tick right? If so that should stay in the comment.」——确认 union transient 读行为仍是一个窗口且首个 tick 自愈，要求注释保留该说明。
- **Keisuke Nishimura（作者）**：同意 patch 1 在 v2 的 commit message 中加入「hotplug 后 LLC 只剩一个 CPU」示例；确认 patch 2 的 transient 行为并会在 v2 保留/微调该注释。
- 本日无 NAK，无新的硬性反对；遗留焦点是 v2 文本更新与最终收取。

## 合入评估

*likelihood=medium*。Valentin 对两补丁的 review 均未提出设计性反对，意见集中在补上 changelog 拓扑示例与保留 union 注释，作者已明确接受并准备 v2；但尚无 sched 维护者（Peter Zijlstra 等）表态、v2 尚未 post，且该区域近期已有多个 patch（`40fddc398878` 等）需要协调。*blocking_issues*：① v2 尚未发出（patch 1 需补 hotplug/LLC 示例、patch 2 需保留 transient 注释）；② 缺少 sched 维护者 review/收取；③ 需与已合入的 `40fddc398878c2cf661b7f16d783bfc5b0000642` 及其它在途 topology 修复协调。*next_action*：Keisuke 发出 v2；等待 sched/topology 维护者评审收取。

## 效果评估

无性能或测试数据。补丁为拓扑构建期的对象复用正确性修复，作者以嵌套 `SD_ASYM_CPUCAPACITY_FULL` 域图示说明行为差异（inner/outer 从共享 SDS[0] 变为各自 SDS[0]/SDS[1]）；今天 Valentin/Keisuke 补充 patch 1 的实际触发拓扑为「CPU hotplug 后 LLC 仅剩一个 CPU」，仍为代码路径分析，未附机器实测或内存统计数字。

## 我可以参与的点

- **testing**：在 arm64 大小核 + 多 LLC 的 QEMU/virtme-ng 拓扑下做 CPU hotplug/domain rebuild，构造「LLC 只剩一个 CPU」场景，检查 `sched_domain_shared` 对象数量、每个域的 `sd->shared` 是否 span 一致、以及 kmemleak 无泄漏；对比 patch 前后（含与 `40fddc398878` 组合）。
- **review**：核对 `alloc_weight` 与 `nr_idle_scan` union 的 transient 读确实只影响一个窗口并在首个 periodic tick 自愈；核对单 CPU 域复用已 claim 对象时后续 claim/refcount 守恒。
- **discussion**：验证「非 NUMA 且包含同一 CPU 的域必然嵌套、span 不同则 weight 不同」的论证是否覆盖所有 `init_sched_domain_shared()` 调用路径，并在列表上回复确认或给出反例。

## 参考链接

- patch 1/2: https://lore.kernel.org/all/20261203125235.180354-1-keisuke.nishimura@inria.fr/
- patch 2/2: https://lore.kernel.org/all/20261203125235.180354-2-keisuke.nishimura@inria.fr/
- Valentin review patch 1（今天）: https://lore.kernel.org/all/xhsmhfqw5nk42.mognet@vschneid-thinkpadt14sgen2i.remote.csb/
- Valentin review patch 2（今天）: https://lore.kernel.org/all/xhsmhcxr9nj92.mognet@vschneid-thinkpadt14sgen2i.remote.csb/
- Keisuke 回复 patch 1（今天）: https://lore.kernel.org/all/1c85686c-f017-49a0-b6c9-feb76b51e1ab@inria.fr/
- Keisuke 回复 patch 2（今天）: https://lore.kernel.org/all/a2a6beab-94ac-42f3-9d0b-de83d9ca358c@inria.fr/
- 修复的引入提交（补丁正文 Fixes 指向）: 9e005ed21152（"sched/topology: Allow multiple domains to claim sched_domain_shared"，hash 取自补丁正文）
- tip-bot commit / stable backport: 未获取到
