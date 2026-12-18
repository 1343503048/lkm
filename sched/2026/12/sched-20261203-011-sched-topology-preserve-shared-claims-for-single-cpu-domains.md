# sched/topology: Preserve shared claims for single-CPU domains

## TL;DR

Keisuke Nishimura 发两补丁系列修复 `init_sched_domain_shared()` 的 `sched_domain_shared` 分配/复用逻辑（两者都标 `Fixes: 9e005ed21152 ("sched/topology: Allow multiple domains to claim sched_domain_shared")`）：① 单 CPU 域因后续会退化而临时复用已 claim 的 `sched_domain_shared` 时，原代码会把 `alloc_flags` 覆盖成自己的 flags，导致原域 span 内后续 CPU 跳过该对象、为同一 span 再 claim 一个；patch 1 改为复用时不改写已有 claim。② 原逻辑以 SD flag（`SD_ASYM_CPUCAPACITY`/`SD_SHARE_LLC`）为 claim key，使不同 span 的嵌套 `SD_ASYM_CPUCAPACITY_FULL` 域误共享同一个 `sched_domain_shared`；patch 2 改用 span weight（union 中 `alloc_flags` 改名 `alloc_weight`）作为 claim key，并把 `flags` 参数从 `init_sched_domain_shared()` 去掉。v1 刚发出，暂无 review 意见。

## 背景与问题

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

## 技术方案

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

## 版本演进与当前进展

*current_version: v1（2026-12-03，patch 1 `<20261203125235.180354-1-keisuke.nishimura@inria.fr>`、patch 2 `<20261203125235.180354-2-keisuke.nishimura@inria.fr>`，2 补丁）*。

- 2026-12-03（今天）：两补丁同时发出（无独立 cover letter 的缓存记录，patch 2 以 reply 形式挂在 patch 1 线程下）；本日缓存无 review 意见、无维护者回复。

## Maintainer 意见与讨论焦点

本日缓存暂无任何 review 或维护者意见。背景上同属 `9e005ed21152` 引入的 `sched_domain_shared` 多域 claim 问题：此前 Breno Leitao 的修复（`sched-20261130-010` 记录，已合入 tip/sched/urgent，commit `40fddc398878c2cf661b7f16d783bfc5b0000642`）处理的是「同一域被 asym 与 LLC 两条路径 claim 两次导致泄漏」，而本系列处理的是 claim key（flag vs span weight）与单 CPU 域复用覆盖 flags 导致「同一 span 出现重复对象」；两者互补、作者不同。评审潜在关注点：`alloc_weight` 与 `nr_idle_scan` 共用 union 的 transient 读语义（periodic LB tick 前读者可能看到 weight 值作为 `nr_idle_scan` 上界）是否可接受、以及单 CPU 域复用已 claim 对象的临时窗口是否仍有其它路径覆盖 claim。

## 合入评估

*likelihood=medium*。修复针对 `9e005ed21152` 引入的真实拓扑对象复用缺陷，两个问题（单 CPU 域覆盖 flags、不同 span 共享同对象）描述清晰并带图示与最小化 diff，且同一子系统近期已有相关修复被接受（`40fddc398878` 已进 tip/sched/urgent）；但本系列 v1 刚发出、尚无 review，union 中 `alloc_weight` 的可读性与单 CPU 临时复用语义需维护者确认，且该区域近期已多次修改，可能需与已有修复系列协调顺序。

*blocking_issues*：
- 尚无维护者/reviewer 回复；
- `alloc_weight` 与 `nr_idle_scan` 共用 union 的 transient 读行为及注释是否令拓扑维护者满意；
- 需与已合入的 `40fddc398878c2cf661b7f16d783bfc5b0000642`（同 commit 的前一修复）以及其它在途 topology 修复协调、避免冲突。

*next_action*：等待 sched/topology 维护者（Peter Zijlstra 等）或资深 reviewer 评审两补丁；依意见补充提交信息/覆盖更多嵌套拓扑用例后由维护者收取。

## 效果评估

无性能或测试数据。补丁为拓扑构建期的对象复用正确性修复，作者以嵌套 `SD_ASYM_CPUCAPACITY_FULL` 域图示说明行为差异（inner/outer 从共享 SDS[0] 变为各自 SDS[0]/SDS[1]），未附机器实测或内存统计数字；单 CPU 域场景的后果（同一 span 重复对象）亦为代码路径分析。

## 我可以参与的点

- **testing**：在 arm64 大小核（非对称 capacity）+ 多 LLC 的 QEMU/virtme-ng 拓扑下启动并做 CPU hotplug/domain rebuild，检查 `sched_domain_shared` 对象数量、每个域的 `sd->shared` 是否 span 一致、以及 kmemleak 是否无泄漏；对比打补丁前后（含与 `40fddc398878` 组合）的拓扑 dump（`/proc/sched_debug`、debugfs sched_domain）。
- **review**：核对 `alloc_weight` 与 `nr_idle_scan` union 的 transient 读在 periodic LB tick 前是否只造成轻微放宽扫描界限（如注释所述），以及单 CPU 域复用已 claim 对象时后续 `claim_allocations()`/`__sds_free()` 的引用计数是否守恒。
- **discussion**：验证作者「非 NUMA 且包含同一 CPU 的域必然嵌套、span 不同则 weight 不同」的论证是否覆盖所有 `init_sched_domain_shared()` 调用路径（含 `SD_SHARE_LLC` 与 asym 路径及未来可能新增的 caller），并在列表上回复确认或给出反例。

## 参考链接

- patch 1/2: https://lore.kernel.org/all/20261203125235.180354-1-keisuke.nishimura@inria.fr/
- patch 2/2: https://lore.kernel.org/all/20261203125235.180354-2-keisuke.nishimura@inria.fr/
- 修复的引入提交（补丁正文 Fixes 指向）: 9e005ed21152（"sched/topology: Allow multiple domains to claim sched_domain_shared"，hash 取自补丁正文）
- lore thread: https://lore.kernel.org/all/20261203125235.180354-1-keisuke.nishimura@inria.fr/
- tip-bot commit: 未获取到
- stable backport: 未获取到

---
id: sched-20261203-011
date: '2026-12-03'
subject: "sched/topology: Preserve shared claims for single-CPU domains"
subsystem: sched
type: fix
status: under_review
severity: medium
thread_root_msgid: "<20261203125235.180354-1-keisuke.nishimura@inria.fr>"
lore_url: "https://lore.kernel.org/all/20261203125235.180354-1-keisuke.nishimura@inria.fr/"
authors: [Keisuke Nishimura]
maintainers_involved: []
current_version: v1
patch_series:
  - version: v1
    msgid: "<20261203125235.180354-1-keisuke.nishimura@inria.fr>"
    date: '2026-12-03'
    summary: "2 补丁：patch 1 单 CPU 域复用 sched_domain_shared 时不覆盖 alloc_flags；patch 2 以 span weight 取代 SD flag 作为 claim key（alloc_flags 改名 alloc_weight）"
    review_outcome: "v1 刚发出，暂无 review 意见"
upstream_commit: null
fixes_commit: "9e005ed21152"
merged_branch: null
merge_assessment:
  likelihood: medium
  blocking_issues:
    - "尚无维护者/reviewer 回复"
    - "alloc_weight 与 nr_idle_scan 共用 union 的 transient 读行为需确认"
    - "需与已合入的 40fddc398878 及其它在途 topology 修复协调顺序"
  next_action: "等待 sched/topology 维护者或资深 reviewer 评审两补丁；按意见补充拓扑用例后由维护者收取"
contribution_opportunities:
  - kind: testing
    description: "arm64 非对称 capacity + 多 LLC 拓扑下做 hotplug/domain rebuild，检查 sds 对象数量、sd->shared span 一致性与 kmemleak"
  - kind: review
    description: "核对 alloc_weight/nr_idle_scan union transient 读与单 CPU 复用后的 refcount/claim_allocations 守恒"
  - kind: discussion
    description: "验证非 NUMA 嵌套域 weight 唯一性论证是否覆盖所有 init_sched_domain_shared 调用路径"
generated_at: "2026-12-03T23:59:00+08:00"
source_email_count: 2
related_articles: []
tags: [topology, load_balance]
---
