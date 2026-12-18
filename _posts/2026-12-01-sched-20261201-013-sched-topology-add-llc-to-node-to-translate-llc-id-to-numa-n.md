---
id: sched-20261201-013
date: '2026-12-01'
subject: 'sched/topology: Add llc_to_node() to translate LLC ID to NUMA node'
subsystem: sched
type: feature
status: rfc
severity: none
thread_root_msgid: <20261029022036.4002331-1-wujianyong@hygon.cn>
lore_url: https://lore.kernel.org/all/20261029022036.4002331-2-wujianyong@hygon.cn/
authors:
- Jianyong Wu
maintainers_involved:
- Peter Zijlstra
current_version: v3
patch_series:
- version: v2
  msgid: <20260827122816.756234-1-wujianyong@hygon.cn>
  date: '2026-08-27'
  summary: 23 补丁：NUMA 距离矩阵行内去重 + LLC 距离公式 + preferred node 优先于 preferred LLC + sd->numa_counts，把
    CAS 扩成节点/LLC 两级
  review_outcome: Peter Zijlstra 6 条意见：贪心去重界更差、命名误导、应与 NUMA balancing preferred node
    一并考虑、numa_counts 疑似冗余、注释规范、可改 kfree_rcu_mightsleep
- version: v3
  msgid: <20261029022036.4002331-2-wujianyong@hygon.cn>
  date: '2026-10-29'
  summary: RFC 17 补丁，01/17 新增 llc_to_node() 与 llc_node_map（RCU + kfree_rcu_mightsleep）
  review_outcome: Chen Yu 11-29 提 5 点；12-01 作者全部接受并承诺 v4 预分配/分离逻辑/简化校验/去配置依赖
upstream_commit: null
fixes_commit: null
merged_branch: null
merge_assessment:
  likelihood: medium
  blocking_issues:
  - v2 阶段 Peter 的去重算法界、NUMA balancing preferred node 优先级、sd->numa_counts 必要性未回答
  - v4 尚未发出：预分配+增量更新、拆分映射与 rebuild 逻辑、简化 node 校验、去 CONFIG_SCHED_CACHE 依赖
  - RFC 17 补丁规模大，缺维护者总体 ack
  next_action: 作者发 v4 落实 Chen Yu 5 点；等待 Peter 对 v3/v4 其余补丁评审
contribution_opportunities:
- kind: review
  description: 评估 v4 一次分配+增量更新与映射/rebuild 分离在 hotplug/LLC 变化/nr_node_ids 变化下的正确性与
    RCU 安全
- kind: testing
  description: 在 CPU hotplug、SMT 重复 LLC 与不同 CONFIG_SCHED_CACHE/NUMA 配置下验证 llc_to_node
    与 RCU 安全
- kind: discussion
  description: 推动 Peter 对去重算法、preferred node 优先级、numa_counts 表态，确认 llc_to_node 可复用性
generated_at: '2026-12-01T23:59:00+08:00'
source_email_count: 1
related_articles:
- sched-20260831-005
- sched-20261129-013
tags:
- topology
- numa_balancing
- load_balance
- x86
title: 'sched/topology: Add llc_to_node() to translate LLC ID to NUMA node'
layout: article
---

## TL;DR
本文为增量更新，完整脉络见下。

- <a class="article-ref" href="/lkm/2026/08/31/sched-20260831-005-sched-topology-add-llc-to-node-to-translate-llc-id-to-numa-node.html">sched-20260831-005</a>：Jianyong Wu（Hygon）的 23 补丁 RFC v2 把 cache-aware scheduling（CAS）从"LLC 单层"扩成"NUMA 节点 + LLC 两级"偏好：先给 BIOS 的 NUMA 距离矩阵做**行内去重**得到唯一距离、再据此生成每节点/每 LLC 的亲和序列，让线程按序列跨节点、跨 LLC 聚拢。8/31 Peter Zijlstra 连发 6 帖，逐条质疑了 02/23 的去重算法界、04/23 的命名、07/23 与 NUMA balancing preferred node 的关系、08/23 新增计数器的必要性；作者已确认下一版把 `synchronize_rcu() + kfree()` 换成 `kfree_rcu_mightsleep()`。整体仍是 RFC，无 NAK 也无 ack，Peter 自称"还在往下读"。
- <a class="article-ref" href="/lkm/2026/11/29/sched-20261129-013-sched-topology-add-llc-to-node-to-translate-llc-id-to-numa-n.html">sched-20261129-013</a>：Chen Yu 对 RFC v3 的 `01/17` 补丁给出 5 点评审：① 建议在 `sched_init_domains()` 的 `sched_domains_llc_id_allocmask()` 附近一次性 `kmalloc_array` 分配 `llc_node`，避免每次重建整张 map，LLC domain 的 `llc_id` 变化时只更新对应映射值而非全部 entry；② 用 `new_map->node[llc] != NUMA_NO_NODE` 比 `>= 0` 更清楚；③ 为何还要检查 `node < nr_node_ids && node_possible(node)`，`node != NUMA_NO_NODE` 应已足够；④ `new_map` 分配失败时能否继续使用旧 `llc_to_node_map`；⑤ 为何 `llc_to_node()` 依赖 `CONFIG_SCHED_CACHE`——`llc_id` 已独立于 cache-aware scheduling，`llc_to_node` 也应独立。作者尚未回复。
- sched-20261201（今天）：**Jianyong Wu 逐条接受 Chen Yu 的全部 5 点意见并给出 v4 计划**：① 同意预分配 map 更好；由于后续补丁会扩展该 rebuild helper 去维护其它信息，会把 LLC-to-node 映射与那部分逻辑分开；② 同意（预分配后该检查不再需要）；③ 同意额外检查不必要，简化成 `node != NUMA_NO_NODE`；④ 预分配后运行时分配失败路径消失；⑤ 承认当前把它放在 `CONFIG_SCHED_CACHE` 是因为现有用户属于 cache-aware scheduling，但同意映射应属于 LLC ID 基础设施，下一版会去掉该依赖。v4 尚未发出，Peter 在 v2 阶段提出的问题仍未回答。

## 背景与问题
（承接 <a class="article-ref" href="/lkm/2026/08/31/sched-20260831-005-sched-topology-add-llc-to-node-to-translate-llc-id-to-numa-node.html">sched-20260831-005</a>）主线 CAS 目前只在 LLC 粒度上做聚合：`mm->sc_stat.cpu` 记录该线程组偏好 CPU，判据是"哪个 LLC 上本组跑的时间最长"。问题在跨 NUMA 的大机器上：

- 优先 LLC 的抖动——当负载铺满全系统、尤其单个 LLC 上 CPU 数很少时，"最忙 LLC"会频繁翻覆，导致无谓迁移（07/23 的 commit message 就是这个动机）。
- 距离不可区分——BIOS 给的 NUMA 距离矩阵每一行里有大量相同值（例如 4 节点里的 20/20/20），无法据此排出"第二近、第三近"的迁移次序，聚合决策就退化成平局。

作者的 v2 对策是先在拓扑层造出**每行严格唯一**的距离，再用它生成亲和序列，使"先跨节点、再节点内换 LLC"的两级决策有确定的排序依据。v3（`[RFC PATCH v3 01/17]`）继续保留 `llc_to_node()` 作为两级决策的地基：由「持有 LLC ID 的 possible CPU」推导 per-LLC-ID 的 NUMA node 映射，并通过 `llc_to_node()` 暴露给调度器；未分配的 ID 返回 `NUMA_NO_NODE`。Chen Yu 在 2026-11-29 的评审针对的正是 v3 这个 `01/17` 补丁的实现细节。

今日作者回复表示接受全部意见，并说明预分配方案会让运行时分配失败路径与多余检查一并消失。

## 技术方案
（承接 <a class="article-ref" href="/lkm/2026/08/31/sched-20260831-005-sched-topology-add-llc-to-node-to-translate-llc-id-to-numa-node.html">sched-20260831-005</a>）

- **01/23 `llc_to_node()`**：把 LLC id 翻译成所属 NUMA node，是后续两级决策的地基。
- **02/23 唯一距离矩阵**：以 BIOS 原始矩阵为输入，保持每行相对大小顺序不变、且保持主对角对称，把行内重复的距离值改成互不相同的值；每行升序排序后即为"该节点的亲和序列"。邮件里明确写这套 refined matrix **只服务 cache-aware scheduling，不影响调度域构建等既有 NUMA 拓扑逻辑**——这是该方案最重要的边界（也是它能作为 CAS 局部改动存在的前提）。
- **04/23 LLC 间距离**：`dist(LLC1, LLC2) = (rank1 + rank2) % k + 1`，rank 是 LLC 在**本节点内**的局部序号、k 是本节点 LLC 总数，要求两 LLC 同节点；公式永不产生 0，对角自距离硬编码为 0。
- **07/23 两级优先级**：先按"本组在该节点上的占用"选 preferred NUMA node，再在该节点内选 preferred LLC；切换判据是 2 倍阈值：

  ```
  if (m_a_n_occ > 2 * curr_m_a_occ)
      new_cpu = m_a_n_cpu;
  else if (pref_llc_cpu >= 0 && pref_llc_occ > 2 * curr_m_a_occ)
      new_cpu = pref_llc_cpu;
  if (new_cpu >= 0)
      WRITE_ONCE(mm->sc_stat.cpu, new_cpu);
  ```

  作者为 2X 给的三条理由：保持 preferred LLC 稳定比频繁改判更重要；2X 意味着新 preferred LLC 至少比旧的多一个忙 CPU（200% vs 100%）；2X 是"测试结果里目前最优"。
- **08/23 `sd->numa_counts`**：仿照已有 `sd->llc_counts`，记录每 rq 上偏好各 NUMA 节点的任务数。
- 备选方案：邮件里没有提出被放弃的第二套距离方案；争议是"用什么算法去重"与"要不要这个计数器"，而不是整条路线。

（承接 <a class="article-ref" href="/lkm/2026/11/29/sched-20261129-013-sched-topology-add-llc-to-node-to-translate-llc-id-to-numa-n.html">sched-20261129-013</a>）**v3 `01/17` 的实现**：

- `sched.h` 新增 `extern int llc_to_node(int llc);`；`topology.c` 增加 `#ifdef CONFIG_SCHED_CACHE` 下的：

```c
struct llc_node_map {
	int nr_llc;
	int node[];
};

static struct llc_node_map __rcu *llc_to_node_map;
static void rebuild_llc_node_map(int size);
```

- `llc_to_node(int llc)` 在 `rcu_read_lock()` 下取出 `llc_to_node_map`，若 `map && llc >= 0 && llc < map->nr_llc` 返回 `map->node[llc]`，否则返回 `-1`（`NUMA_NO_NODE`）；注释强调 `nr_llc` 放在 RCU 保护的分配内部，读者按所解引用 map 的长度做边界检查，`max_lid` 不能用作 bound。
- `rebuild_llc_node_map(int size)`：`lockdep_assert_held(&sched_domains_mutex)`；`size <= 0` 走 fail；`kzalloc(struct_size(new_map, node, size), GFP_KERNEL)`，失败走 fail；初始化 `new_map->nr_llc = size`、所有 entry 为 `NUMA_NO_NODE`；随后 `for_each_possible_cpu(cpu)` 读 `per_cpu(sd_llc_id, cpu)`，跳过 `llc < 0 || llc >= size || new_map->node[llc] >= 0`（注释解释 SMT 下同一 LLC 非连续重复出现，故按已填充 node entry 去重而非与前一 CPU 的 llc 比较），取 `node = cpu_to_node(cpu)`，在 `node >= 0 && node < nr_node_ids && node_possible(node)` 时写入；publish 阶段 `rcu_dereference_protected` 取旧 map、`rcu_assign_pointer(llc_to_node_map, new_map)`、`kfree_rcu_mightsleep(old_map)`；fail 路径把 `new_map = NULL` 后照常 publish（清空 map）。
- `__sched_domains_free_llc_id()` 改为返回 `bool`（仅当最后一个持有该 LLC ID 的 CPU 释放时返回 true），`sched_domains_free_llc_id()` 在 `CONFIG_SCHED_CACHE` 下据此调用 `rebuild_llc_node_map(max_lid + 1)`；`build_sched_domains()` 末尾同样在 `#ifdef CONFIG_SCHED_CACHE` 下调用 `rebuild_llc_node_map(max_lid + 1)`（注释：map 依赖已分配的 LLC IDs，而非 sd_llc 分配）。

**Chen Yu 的 5 点评审与作者今日回应（v4 计划）**：

1. 一次性在 `sched_init_domains()` 的 `sched_domains_llc_id_allocmask()` 附近 `kmalloc_array(n, sizeof(*llc_node), GFP_KERNEL)` 分配（作者：Agreed. Preallocating the map is better）；仅在某个 LLC domain 的 `llc_id` 变化时更新对应 CPU 的映射值（`NUMA_NO_NODE` 或新 `llc_id`），无需更新整个 `llc_to_node_map[]`。作者补充：由于后续补丁会扩展该 rebuild helper 维护其它信息，会把 LLC-to-node 映射与那部分逻辑分开。
2. `new_map->node[llc] != NUMA_NO_NODE ?` 比 `>= 0` 语义更清晰——作者：Agreed（预分配后该检查不再需要）。
3. 质疑 `node < nr_node_ids && node_possible(node)` 的必要性——作者：Agreed. The additional checks are unnecessary here. I'll simplify this to `node != NUMA_NO_NODE`.
4. 质疑 fail 路径把 map 置空（能否继续使用旧 map）——作者：With the preallocation approach, this runtime allocation failure path will go away.
5. 质疑 `llc_to_node()` 依赖 `CONFIG_SCHED_CACHE`——作者：当前用户属于 cache-aware scheduling 故放该配置下，但同意映射属于 LLC ID 基础设施，下一版会去掉该依赖。

## 版本演进与当前进展
*current_version: v3（2026-10-29，`<20261029022036.4002331-2-wujianyong@hygon.cn>`，RFC 17 补丁系列 patch 01/17）*。

- v2（2026-08-27，`<20260827122816.756234-1-wujianyong@hygon.cn>`，23 补丁）：Peter Zijlstra 逐 patch 评审（01/23 回复、02/23 去重算法界、04/23 命名、07/23 与 NUMA balancing 关系、08/23 计数器必要性、注释规范共 6 条）；作者确认 v3 将 `synchronize_rcu()+kfree()` 换成 `kfree_rcu_mightsleep()`。
- v3（2026-10-29，RFC 17 补丁）：`llc_to_node()` 成为 `01/17`，补丁正文含 `struct llc_node_map` 与 `rebuild_llc_node_map()`，publish 使用 `kfree_rcu_mightsleep()`。
- 2026-11-29：Chen Yu 对 `01/17` 给出 5 点评审（<a class="article-ref" href="/lkm/2026/11/29/sched-20261129-013-sched-topology-add-llc-to-node-to-translate-llc-id-to-numa-n.html">sched-20261129-013</a>）；作者尚未回复。
- 2026-12-01（今天）：Jianyong Wu 逐条回复接受全部 5 点并说明 v4 修改计划（预分配并拆分映射逻辑、简化 node 检查、去掉运行时分配失败路径、脱离 `CONFIG_SCHED_CACHE`）；v4 尚未发出；Peter 在 v2 阶段的问题仍待回答。

## Maintainer 意见与讨论焦点
- **Peter Zijlstra（sched 维护者，v2 阶段意见）**：
  1. 02/23 示例用 Node 而非 Cache 粒度，与代码定位不符；
  2. 贪心去重算法的界更差（「greedy has significant worse bounds than many other schemes」），既然都是慢路径，建议换界更好的算法——v2 阶段未答复；
  3. `sched_cache_node_distance` 命名误导（以为是 cache-to-cache distance）；
  4. 07/23 应否同时考虑 NUMA balancing 的 preferred node（「should we not also consider the numa balancing preferred node...」）；
  5. 注释不应引用已删除的代码；过深缩进提 helper；
  6. 08/23 `sd->numa_counts` 必要性（节点占用是否本可由 LLC 占用求和）与 `__counted_by_ptr()` 标注。
- **Chen Yu（Intel，11-29 评审 / 今日被回应）**：聚焦 v3 `01/17` 的实现简化与正确性——建议改为一次性分配并按 LLC-ID 变化增量更新映射；指出 `node != NUMA_NO_NODE` 应足够、无需再查 `nr_node_ids`/`node_possible`；质疑分配失败时清空 map 的必要性（能否保留旧 map）；并询问 `llc_to_node()` 为何依赖 `CONFIG_SCHED_CACHE`。
- **Jianyong Wu（作者，今日回复）**：全部接受 Chen Yu 意见，承诺 v4 预分配 map、把 LLC-to-node 映射与后续扩展逻辑分离、简化检查、消除分配失败路径、去掉 `CONFIG_SCHED_CACHE` 依赖。
- 未决点：v2 阶段 Peter 的去重算法、preferred node 与计数器问题仍无答复；Chen Yu 的 5 点在 v4 落地前尚未代码验证；无 NAK。

## 合入评估
*likelihood=medium*。方向（跨 NUMA/LLC 两级 CAS 偏好）在 v2 未遭 NAK，v3 已将 `01/17` 的 RCU 释放改为 `kfree_rcu_mightsleep()`；今日作者接受 Chen Yu 全部实现建议，v4 方向明确（预分配、增量更新、简化检查、解耦配置）。但系列仍是 17 补丁 RFC，v2 阶段 Peter 的去重算法界/与 NUMA balancing preferred node 的关系/计数器必要性仍未答复。*blocking_issues*：① v2 阶段 Peter 的实质技术问题（去重算法、preferred node 优先级、`sd->numa_counts` 是否冗余）未回答；② v4 尚未发出（需实现一次分配+增量更新、分离映射与 rebuild 逻辑、简化 node 校验、去除失败路径与 `CONFIG_SCHED_CACHE` 依赖）；③ RFC 17 补丁规模大，缺维护者总体 ack。*next_action*：作者发 v4 落实 Chen Yu 5 点；继续等待 Peter 对 v3/v4 其余补丁的评审。

## 效果评估
暂无效果数据。v2 线程里唯一与效果相关的是 07/23 注释中的「2X is chosen based on test results, as it delivers the optimal performance gain so far」——**作者主观判断，未见测试数据**；Chen Yu 的评审不含性能数据；今日作者回复亦未给数据。若其建议成立（去掉每次重建全 map 的分配/遍历），可降低跨域重建路径开销，但邮件未给出量化数据。

## 我可以参与的点
- **review**：评估 v4 的「一次性分配 + 按 llc_id 变化增量更新」与「把 LLC-to-node 映射与 rebuild helper 其它逻辑分离」在 CPU hotplug / 新 LLC 出现 / `nr_node_ids` 变化时的正确性与 RCU 安全性；确认 `node != NUMA_NO_NODE` 是否已隐含有效范围，以及去掉 `CONFIG_SCHED_CACHE` 后 `!CONFIG_SCHED_CACHE` 构建是否仍有 stub。
- **testing**：在 CPU hotplug（新增/移除 LLC、SMT 多线程记录重复 LLC）与不同 `CONFIG_SCHED_CACHE`/NUMA 配置下验证 `llc_to_node()` 返回值与 RCU 安全（KASAN/RCU 检查）。
- **discussion**：在列表上推动 Peter 对 v3/v4 其余补丁（距离去重算法、与 NUMA balancing preferred node 的关系、`sd->numa_counts`）表态，并确认 `llc_to_node()` 是否可被其它子系统复用。

## 参考链接
- v3 01/17 补丁: https://lore.kernel.org/all/20261029022036.4002331-2-wujianyong@hygon.cn/
- v3 cover: https://lore.kernel.org/all/20261029022036.4002331-1-wujianyong@hygon.cn/
- Chen Yu 评审（11-29）: https://lore.kernel.org/all/awxEEYOuwrX-3FQf@three-body/
- Jianyong Wu 今日回复（接受 5 点）: https://lore.kernel.org/all/0a4881a717524940bdabcadb95c05924@hygon.cn/
- v2 cover: https://lore.kernel.org/all/20260827122816.756234-1-wujianyong@hygon.cn/
- v2 01/23、02/23、04/23、07/23、08/23 补丁及 Peter 意见链接: 未获取到（历史邮件缓存已清理，仅存于前序文章记录）
