---
id: sched-20261201-007
date: '2026-12-01'
subject: 'cgroup/cpuset: Skip the sched domain attribute allocation on v2'
subsystem: sched
type: feature
status: under_review
severity: none
thread_root_msgid: <cover.1796039668.git.zhouchuyi@bytedance.com>
lore_url: https://lore.kernel.org/all/5033dad1379435bbc1aa1610245df178b264a278.1796039668.git.zhouchuyi@bytedance.com/
authors:
- Chuyi Zhou
maintainers_involved:
- Waiman Long
current_version: v2
patch_series:
- version: v1
  msgid: <b32bbb1feb9721cb58f756b43c7d53698b7fa03a.1795436486.git.zhouchuyi@bytedance.com>
  date: '2026-11-23'
  summary: v2 路径直接返回 attributes = NULL，省去每次 rebuild 的 sched_domain_attr 数组分配与 SD_ATTR_INIT
    初始化
  review_outcome: Ridong Chen Reviewed-by；作者称发 v2 会带上；无维护者 review
- version: v2
  msgid: <5033dad1379435bbc1aa1610245df178b264a278.1796039668.git.zhouchuyi@bytedance.com>
  date: '2026-11-30'
  summary: 扩为 4 补丁系列（正文未在缓存中获取到）；1/4 为原 sched domain attribute 分配跳过补丁
  review_outcome: Waiman Long 对 1/4 给 Reviewed-by；2/4–4/4 未在缓存中获取到
upstream_commit: null
fixes_commit: null
merged_branch: null
merge_assessment:
  likelihood: high
  blocking_issues:
  - 系列 cover 与 2/4–4/4 未在缓存中获取到，无法确认整套评审状态
  - 2/4–4/4 尚缺维护者表态/合入
  next_action: Waiman Long 继续评审 2/4–4/4 并由 cgroup/cpuset 树合入；作者按需发 v3
contribution_opportunities:
- kind: testing
  description: cpuset v2 多 partition + 热插拔场景量化 rebuild 分配/耗时收益并验证与 v1 行为一致
- kind: review
  description: 获取并审阅 v2 cover 与 2/4–4/4，核对 dattr NULL 等价处理
- kind: discussion
  description: 确认 v2 4 补丁拆分理由及其它可清理的 v2 cpuset sched-domain 冗余分配
generated_at: '2026-12-01T23:59:00+08:00'
source_email_count: 1
related_articles:
- sched-20261123-017
- sched-20261126-024
tags:
- cgroup
- topology
title: 'cgroup/cpuset: Skip the sched domain attribute allocation on v2'
layout: article
---

## TL;DR
本文为增量更新，完整脉络见下。

- <a class="article-ref" href="/lkm/2026/11/23/sched-20261123-017-cgroup-cpuset-skip-the-sched-domain-attribute-allocation-on.html">sched-20261123-017</a>：Chuyi Zhou（ByteDance）发 cpuset 清理/优化补丁（系列 1/3）——cgroup v2 cpuset 不支持自定义 sched domain attributes，但 `generate_sched_domains()` 仍为 v2 分配 `sched_domain_attr` 数组并把每项填为 `SD_ATTR_INIT`（单 partition 场景也一样），而调度器在匹配已有 domain 与构建新 domain 时都把 NULL attribute 指针视为默认值；补丁让 v2 直接返回 `attributes = NULL`，对 N>0 个 partition 每次 rebuild 省一次内存分配与 N 次 attribute 初始化。当时缓存中未获取到 cover 与 2/3、3/3，暂无 review。
- <a class="article-ref" href="/lkm/2026/11/26/sched-20261126-024-cgroup-cpuset-skip-the-sched-domain-attribute-allocation-on.html">sched-20261126-024</a>：**Ridong Chen 对 patch 1/3 给出 `Reviewed-by: Ridong Chen <ridong.chen@linux.dev>`**（简短致谢）；**Chuyi Zhou 回帖致谢并表示「I'll add Reviewed-by tag if I need to send v2」**。无新版本发出，其余两枚补丁与 cover 仍未在缓存中获取到。
- sched-20261201（今天）：系列已发出 **v2（4 补丁，patch 1/4）**，cover/1/4 的 msgid 见下（缓存中未收到补丁正文）；**cgroup/cpuset 维护者 Waiman Long 给出「The code looks good to me. Reviewed-by: Waiman Long <longman@redhat.com>」**。评论对象是 v2 的 1/4（`<5033dad1379435bbc1aa1610245df178b264a278.1796039668.git.zhouchuyi@bytedance.com>`）。其余 2/4–4/4 的正文与评审情况未在缓存中获取到。

## 背景与问题
（承接 <a class="article-ref" href="/lkm/2026/11/23/sched-20261123-017-cgroup-cpuset-skip-the-sched-domain-attribute-allocation-on.html">sched-20261123-017</a>）`kernel/cgroup/cpuset.c` 中，cgroup v2 cpuset 不支持自定义 sched domain attributes，每个 partition 都应使用默认属性（`SD_ATTR_INIT`）；调度器侧对 `dattr == NULL` 的处理已是「默认属性」（匹配已有 sched domain 与构建新 domain 都接受 NULL attribute 指针）。但 `generate_sched_domains()` 在 v2 路径仍执行：

```c
	dattr = kmalloc_objs(struct sched_domain_attr, ndoms);
	...
	for (i = 0; i < ndoms; i++) {
		...
		if (dattr)
			dattr[i] = SD_ATTR_INIT;
	}
```

`ndoms = N`（>0）时会为每次 sched domain rebuild 分配含 N 项的 attribute 数组并逐项初始化，属冗余工作；在 cpuset partition 多、重建频繁（容器/VM 热插拔）的场景会产生无谓开销。

## 技术方案
（承接 <a class="article-ref" href="/lkm/2026/11/23/sched-20261123-017-cgroup-cpuset-skip-the-sched-domain-attribute-allocation-on.html">sched-20261123-017</a>）补丁（`kernel/cgroup/cpuset.c`，+7/-14）：

- 删除局部 `struct sched_domain_attr *dattr;` 与 `dattr = NULL;`；
- 删除 `dattr = kmalloc_objs(struct sched_domain_attr, ndoms);` 及「Cgroup v2 doesn't support domain attributes…」注释；
- 删除循环中的 `if (dattr) dattr[i] = SD_ATTR_INIT;`；
- 保留非 isolating child partition root CPU 的 cpumask 复制到 `HK_TYPE_DOMAIN_BOOT` housekeeping cpumask 等逻辑；
- `done:` 之后把 `*attributes = dattr;` 改为 `*attributes = NULL;`，并注释说明「Cgroup v2 uses the default domain attributes. The scheduler treats a NULL attribute array as SD_ATTR_INIT for every partition.」。

cgroup v1 的 `cpuset1_generate_sched_domains()` 不受影响（该函数在 v1 时早期返回）。

今日缓存未收到 v2 的 cover 与 1/4–4/4 补丁正文，无法确认 v2 相对 v1 的具体 diff（除系列补丁数由 3 变为 4、并带上 Ridong Chen 的 Reviewed-by 外）；Waiman 的 `Reviewed-by` 表明 1/4 代码未变或改动已获认可。

## 版本演进与当前进展
*current_version: v2（4 补丁，cover `<cover.1796039668.git.zhouchuyi@bytedance.com>`，1/4 `<5033dad1379435bbc1aa1610245df178b264a278.1796039668.git.zhouchuyi@bytedance.com>`，11-30 发出，正文未在当日缓存中获取到）*。

- 11-23：v1 1/3 发出（<a class="article-ref" href="/lkm/2026/11/23/sched-20261123-017-cgroup-cpuset-skip-the-sched-domain-attribute-allocation-on.html">sched-20261123-017</a>），cover 与 2/3、3/3 未在缓存中获取到，暂无 review。
- 11-26：Ridong Chen 给 `Reviewed-by`；作者回帖致谢并表示如需发 v2 会带上该标签（<a class="article-ref" href="/lkm/2026/11/26/sched-20261126-024-cgroup-cpuset-skip-the-sched-domain-attribute-allocation-on.html">sched-20261126-024</a>）；无新版发出。
- 11-30：v2 发出，系列扩为 4 补丁（仅从 Waiman 回复的 In-Reply-To 引用获知 cover 与 1/4 msgid，补丁正文未在缓存中）。
- 2026-12-01（今天）：Waiman Long 对 v2 1/4 给出 `Reviewed-by`。

## Maintainer 意见与讨论焦点
- **Waiman Long（cgroup/cpuset 维护者）**：今日在 v2 1/4 上回复「The code looks good to me.」并给 `Reviewed-by: Waiman Long <longman@redhat.com>`。
- **Ridong Chen（前序 reviewer）**：11-26 已对 v1 1/3 给过 `Reviewed-by`。
- **Chuyi Zhou（作者）**：11-26 表示发 v2 时会带上 Reviewed-by；今日缓存中未获取到其回复。
- 无 NAK、无技术分歧；2/4–4/4 的评审反馈未在缓存中获取到。

## 合入评估
*likelihood=high*。补丁简单清晰、方向无争议，已获维护者 Waiman Long 对 v2 1/4 的 `Reviewed-by` 以及 Ridong Chen 的前序 `Reviewed-by`。*blocking_issues*：① 系列 cover 与 2/4–4/4 未在缓存中获取到，无法确认整套是否已完整评审；② 需维护者对 2/4–4/4 表态/合入；③ 若需 v3 需处理剩余评审意见。*next_action*：Waiman 继续评审 2/4–4/4 并合入（cgroup/cpuset 树），作者按需补 v3。

## 效果评估
（承接 <a class="article-ref" href="/lkm/2026/11/23/sched-20261123-017-cgroup-cpuset-skip-the-sched-domain-attribute-allocation-on.html">sched-20261123-017</a>）作者定性收益（未见量化 benchmark）：每个 >0 partition 的 sched domain rebuild 省一次 `kmalloc` 与 N 次 `SD_ATTR_INIT` 初始化；对 cpuset partition 多、重建频繁的容器/VM 热插拔场景减少无谓开销。今日仍无量化数据。

## 我可以参与的点
- **testing**：在 cpuset v2 多 partition + 频繁 CPU 热插拔的场景下测量 sched domain rebuild 的耗时/分配次数（含 kmalloc 统计）以量化收益，并验证 v2 与 v1 的 partition 行为一致。
- **review**：获取并审阅 v2 的 cover 与 2/4–4/4，确认系列整体拆分合理、1/4 可独立合入；核对调度器侧所有使用 `dattr` 的路径对 `NULL` 的处理等价于全 `SD_ATTR_INIT`。
- **discussion**：在列表确认 v2 4 补丁的拆分理由与是否还有可顺手清理的 v2 cpuset sched-domain 冗余分配。

## 参考链接
- v2 patch 1/4（由 In-Reply-To 指向）: https://lore.kernel.org/all/5033dad1379435bbc1aa1610245df178b264a278.1796039668.git.zhouchuyi@bytedance.com/
- v2 cover（由 References 指向）: https://lore.kernel.org/all/cover.1796039668.git.zhouchuyi@bytedance.com/
- Waiman Long Reviewed-by（今天）: https://lore.kernel.org/all/60a1d3b0-f45c-436f-922c-ed6dd3e440ac@redhat.com/
- v1 patch 1/3: https://lore.kernel.org/all/b32bbb1feb9721cb58f756b43c7d53698b7fa03a.1795436486.git.zhouchuyi@bytedance.com/
- Ridong Chen 前序 Reviewed-by: https://lore.kernel.org/all/4d70562b-6604-456f-9175-5b6b17f46f26@linux.dev/
- 作者前序回帖: https://lore.kernel.org/all/662116f4-8359-49c9-a78d-5635c2458cab@bytedance.com/
- tip-bot commit: 未获取到
- stable backport: 未获取到
