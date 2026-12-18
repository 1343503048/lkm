# sched/numa: Score alternate nodes with their own distance

## TL;DR

Liu Zhenlong 发单补丁修复 `task_numa_migrate()` 中候选节点评分使用错误 distance 的 bug：alternate-node 循环在把 `env.dst_nid` 更新为候选 nid 之前就用 `env.dst_nid` 计算 `dist`，且未通过 improvement 检查的候选也能更新缓存的 source weights 而不更新 `env.dist`；在 NUMA_BACKPLANE 拓扑上这会产生错误分数与迁移决策。补丁把 `dist` 改为按候选 `nid` 计算（`node_distance(env.src_nid, nid)`），并提前把 `env.dist = dist` 放到 improvement 检查之前，使其始终与缓存下的 source weights 一致。作者只做了 aarch64（arm64 defconfig，`CONFIG_NUMA_BALANCING=y`）编译测试，声明无 NUMA backplane 硬件可做运行时验证；带 `Fixes: 6c6b1193e71f ("sched/numa: Calculate node scores in complex NUMA topologies")`。v1 刚发出，本日无 review。

## 背景与问题

`sched/numa` 的任务迁移路径 `task_numa_migrate()` 会遍历 alternate nodes（`for_each_node`/候选节点循环）评估迁移收益。现有代码在算出 `dist` 之后、计算收益之前有一处状态缓存：

- 循环开始时 `dist = node_distance(env.src_nid, env.dst_nid);`——此时 `env.dst_nid` 仍是上一个候选（或初始目标）而非当前候选 `nid`，因此 `dist` 并不是当前候选节点相对源节点 `env.src_nid` 的距离；
- 若拓扑是 `NUMA_BACKPLANE` 且 `dist != env.dist`，代码会用这个 `dist` 重新计算 `taskweight`/`groupweight`（缓存的 source weights）；
- 随后若候选未通过收益检查（`taskimp < 0 && groupimp < 0`）会 `continue`，此时 source weights 已被新 `dist` 改写，但 `env.dist` 尚未更新；只有通过检查的候选才会 `env.dist = dist; env.dst_nid = nid;`。

这两处都会让候选评分/迁移判断出错：候选节点没有用自己的 distance 评分，且被拒绝的候选可能污染缓存权重而不更新 `env.dist`。作者指出这会影响 NUMA_BACKPLANE 系统（复杂 NUMA 拓扑，如多跳/背板互联）上的评分与迁移决策。

## 技术方案

单补丁 `kernel/sched/fair.c`（2 insertions / 2 deletions）：

```c
 			if (nid == env.src_nid || nid == p->numa_preferred_nid)
 				continue;
 
-			dist = node_distance(env.src_nid, env.dst_nid);
+			dist = node_distance(env.src_nid, nid);
 			if (sched_numa_topology_type == NUMA_BACKPLANE &&
 						dist != env.dist) {
 				taskweight = task_weight(p, env.src_nid, dist);
 				groupweight = group_weight(p, env.src_nid, dist);
 			}
+			env.dist = dist;
 
 			/* Only consider nodes where both task and groups benefit */
 			taskimp = task_weight(p, nid, dist) - taskweight;
@@ -3527,7 +3528,6 @@ static int task_numa_migrate(struct task_struct *p)
 			if (taskimp < 0 && groupimp < 0)
 				continue;
 
-			env.dist = dist;
 			env.dst_nid = nid;
 			update_numa_stats(&env, &env.dst_stats, env.dst_nid, true);
 			task_numa_find_cpu(&env, taskimp, groupimp);
```

- 用候选 `nid` 而非 `env.dst_nid` 计算 `dist`；
- 把 `env.dist = dist` 提前到 improvement 检查之前，使 cached source weights 与 `env.dist` 保持一致（即使候选被 `continue` 跳过）；
- 带 `Fixes: 6c6b1193e71f ("sched/numa: Calculate node scores in complex NUMA topologies")`；`Assisted-by: Claude:claude-opus-5`。
- 测试限制（作者明示）：仅 compile-tested（`aarch64-linux-gnu-gcc 13.3.0`，Ubuntu 24.04，arm64 defconfig with `CONFIG_NUMA_BALANCING=y`）；No NUMA backplane hardware was available for runtime testing。

## 版本演进与当前进展

*current_version: v1（2026-12-15，`<20261215034400.73866-1-dragonliu2018@gmail.com>`）*。

- v1（2026-12-15）：单补丁首次发出，含 diff、`Fixes:`、编译测试环境与「无硬件未做运行时测试」声明。本日无 review 回复、无新版本。

## Maintainer 意见与讨论焦点

- 本日缓存无维护者（sched/numa 方向维护者/评审者）回复。
- 潜在讨论点（尚无人在线程中提出，可预见的关注）：
  - `env.dist = dist` 提前更新后，`env.dist` 在候选被拒绝（`continue`）的循环迭代之间保持为上一个候选的 distance，而 `taskweight`/`groupweight` 只在 `NUMA_BACKPLANE && dist != env.dist` 时重算——需确认后续候选与循环结束后对 `env.dist` 的使用是否仍一致（尤其是 `continue` 后下一轮比较 `dist != env.dist` 的语义是否就是期望）；
  - 修改会影响 `NUMA_BACKPLANE` 以外拓扑吗？在非 backplane 拓扑下 `dist` 不再用 `env.dst_nid` 计算是否改变原有（可能本就有意的）递进行为，需作者/维护者确认；
  - 只有编译测试、无 NUMA backplane 硬件运行时验证；该路径的原始引入 commit `6c6b1193e71f` 的行为意图需核对。
- 无 NAK；暂时无争议表态。

## 合入评估

*likelihood=medium*。补丁逻辑针对明确的错误（用错 distance 变量、source weights 与 `env.dist` 不一致），改动 2 行、带 `Fixes:` 指向引入该逻辑的 commit；但只有编译测试，无运行时复现/验证数据（作者无 NUMA backplane 硬件），且无维护者 review；`env.dist` 提前更新的副作用（对 `continue` 与后续迭代、非 backplane 拓扑）需要代码级确认。

*blocking_issues*：① 缺 sched/numa 维护者/评审者 review；② 无 NUMA backplane 硬件的运行时验证（连基本 NUMA 拓扑的回归测试也未提供）；③ `env.dist` 提前更新在与 `continue`/`dist != env.dist` 判断及非 NUMA_BACKPLANE 拓扑下的行为需确认；④ 需核对 `6c6b1193e71f` 原意与是否还有类似使用 `env.dst_nid` 计算 distance 的点。*next_action*：作者或评审者在 NUMA_BACKPLANE（或可用 QEMU 模拟的复杂 NUMA 拓扑）上补运行时验证；维护者 review 上述 `env.dist` 语义后决定是否收取。

## 效果评估

本日无性能数据。作者仅给出编译结果（aarch64-linux-gnu-gcc 13.3.0、Ubuntu 24.04、arm64 defconfig、`CONFIG_NUMA_BALANCING=y` 编译通过）；无运行时/性能/迁移决策变化数据；「在 NUMA_BACKPLANE 上会出错」属代码分析结论，未见复现数据。

## 我可以参与的点

- **testing**：在支持 NUMA_BACKPLANE 的拓扑或 QEMU 模拟的复杂 NUMA 拓扑（多节点、非统一距离）上运行 `numactl`/`perf sched`/NUMA balancing 触发迁移，记录 `task_numa_migrate()` 前后的 `dist`/score/迁移决策（可用 trace/dynamic debug），对比补丁前后是否修正错误迁移，并把数据回帖。
- **review**：逐迭代核对 `env.dist` 提前更新后的语义——候选被 `continue` 时 `env.dist` 已被改成被拒候选的 distance，下一轮 `dist != env.dist` 的比较与 `taskweight`/`groupweight` 缓存是否仍正确；非 NUMA_BACKPLANE 拓扑下 `dist` 源改变是否影响既有行为；检查 `task_numa_migrate()` 中其它使用 `env.dst_nid` 计算 distance 的位置（若有）是否需一并修。
- **testing**：在普通 2-node/4-node NUMA 虚拟机或裸机上做回归（不改变迁移行为、无性能回退），覆盖 `CONFIG_NUMA_BALANCING=y` 下的 `numa_balancing` 统计。
- **discussion**：请原作者/维护者说明 `6c6b1193e71f` 原本为何使用 `env.dst_nid` 以及是否期望 `env.dist` 在循环内的递进语义，避免修复引入新的 score 不一致。

## 参考链接

- patch: https://lore.kernel.org/all/20261215034400.73866-1-dragonliu2018@gmail.com/
- tip-bot commit / stable backport: 未获取到

---
id: sched-20261215-016
date: '2026-12-15'
subject: "sched/numa: Score alternate nodes with their own distance"
subsystem: sched
type: fix
status: under_review
severity: medium
thread_root_msgid: "<20261215034400.73866-1-dragonliu2018@gmail.com>"
lore_url: "https://lore.kernel.org/all/20261215034400.73866-1-dragonliu2018@gmail.com/"
authors: [Liu Zhenlong]
maintainers_involved: []
current_version: v1
patch_series:
  - version: v1
    msgid: "<20261215034400.73866-1-dragonliu2018@gmail.com>"
    date: '2026-12-15'
    summary: "task_numa_migrate() alternate-node 循环 dist 改用候选 nid 计算，并把 env.dist 更新提前到 improvement 检查前；Fixes 6c6b1193e71f；仅 aarch64 编译测试"
    review_outcome: "v1 刚发出，本日无 review 意见"
upstream_commit: null
fixes_commit: "6c6b1193e71f"
merged_branch: null
merge_assessment:
  likelihood: medium
  blocking_issues:
    - "缺 sched/numa 维护者/评审者 review"
    - "无 NUMA backplane 硬件运行时验证（也无普通 NUMA 拓扑回归数据）"
    - "env.dist 提前更新与 continue/dist!=env.dist 判断及非 NUMA_BACKPLANE 拓扑的行为需确认"
    - "需核对 6c6b1193e71f 原意与其它使用 env.dst_nid 计算 distance 的位置"
  next_action: "在 NUMA_BACKPLANE 或模拟复杂 NUMA 拓扑补运行时验证；维护者 review env.dist 语义后决定收取"
contribution_opportunities:
  - kind: testing
    description: "NUMA_BACKPLANE/模拟复杂 NUMA 拓扑上跑 numa balancing 迁移，记录 dist/score/迁移决策对比补丁前后并回帖"
  - kind: review
    description: "核对 env.dist 提前更新后各迭代与 continue 的 taskweight/groupweight 缓存、非 backplane 拓扑行为、其它 env.dst_nid distance 使用点"
  - kind: testing
    description: "普通 2/4-node NUMA 虚拟机回归 numa_balancing 统计与性能无回退"
  - kind: discussion
    description: "请作者/维护者说明 6c6b1193e71f 原意与 env.dist 在循环中的递进语义"
generated_at: "2026-12-15T23:59:00+08:00"
source_email_count: 1
related_articles: []
tags: [numa_balancing]
---
