---
id: sched-20261130-019
date: '2026-11-30'
subject: 'cgroup/cpuset: Skip the sched domain attribute allocation on v2'
subsystem: sched
type: feature
status: under_review
severity: none
thread_root_msgid: <cover.1796039668.git.zhouchuyi@bytedance.com>
lore_url: https://lore.kernel.org/all/5033dad1379435bbc1aa1610245df178b264a278.1796039668.git.zhouchuyi@bytedance.com/
authors:
- Chuyi Zhou
maintainers_involved: []
current_version: v2
patch_series:
- version: v1
  msgid: <b32bbb1feb9721cb58f756b43c7d53698b7fa03a.1795436486.git.zhouchuyi@bytedance.com>
  date: '2026-11-23'
  summary: v2 路径直接返回 attributes = NULL，省去每次 rebuild 的 sched_domain_attr 数组分配与 SD_ATTR_INIT
    初始化
  review_outcome: Ridong Chen 给 Reviewed-by；作者称发 v2 会带上；无维护者 review
- version: v2
  msgid: <5033dad1379435bbc1aa1610245df178b264a278.1796039668.git.zhouchuyi@bytedance.com>
  date: '2026-11-30'
  summary: 扩为 4 补丁系列，1/4 带 Ridong Chen Reviewed-by，代码同 v1
  review_outcome: 缓存仅见 1/4 与 cover msgid，其余 3 枚未获取到；暂无维护者 review
upstream_commit: null
fixes_commit: null
merged_branch: null
merge_assessment:
  likelihood: medium
  blocking_issues:
  - 缺 cgroup/cpuset 维护者 review
  - v2 其余 3 枚补丁与 cover 正文未获取到，需核对整套改动范围
  next_action: 获取并审阅 v2 2/4–4/4 与 cover；等待 cgroup/cpuset 维护者评审并收取
contribution_opportunities:
- kind: testing
  description: cpuset v2 多 partition + 热插拔场景量化 rebuild 分配/耗时收益
- kind: review
  description: 确认调度器对 NULL dattr 等价性与 v1 路径不受影响；审阅 v2 其余补丁
- kind: discussion
  description: 请作者说明 4 补丁系列分工，帮助维护者判断 1/4 独立可合入性
generated_at: '2026-11-30T23:59:00+08:00'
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
- <a class="article-ref" href="/lkm/2026/11/30/sched-20261130-019-cgroup-cpuset-skip-the-sched-domain-attribute-allocation-on.html">sched-20261130-019</a>（今天）：**v2 系列发出，扩为 4 补丁，patch 1/4 正文入缓存**——标题仍为 `cgroup/cpuset: Skip the sched domain attribute allocation on v2`，带上 `Reviewed-by: Ridong Chen`，实现与 v1 相同（`generate_sched_domains()` 删除 `dattr` 分配、`SD_ATTR_INIT` 初始化，`*attributes = NULL` 并加注释说明 v2 使用默认属性）。本日缓存只有 patch 1/4（msgid `<5033dad1379435bbc1aa1610245df178b264a278.1796039668.git.zhouchuyi@bytedance.com>`）与 cover msgid（`<cover.1796039668.git.zhouchuyi@bytedance.com>`），其余 3 枚补丁正文未获取到；暂无维护者 review。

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

v2 patch 1/4（`kernel/cgroup/cpuset.c`，+7/-14，与 v1 相同）：

- 删除局部 `struct sched_domain_attr *dattr;` 与 `dattr = NULL;`；
- 删除 `dattr = kmalloc_objs(struct sched_domain_attr, ndoms);` 及「Cgroup v2 doesn't support domain attributes…」注释；
- 删除循环中的 `if (dattr) dattr[i] = SD_ATTR_INIT;`；
- 保留非 isolating child partition root CPU 的 cpumask 复制到 `HK_TYPE_DOMAIN_BOOT` housekeeping cpumask 等逻辑，注释改为「Non-isolating child partition root CPUs are a subset of HK_TYPE_DOMAIN_BOOT housekeeping CPUs.」；
- `done:` 之后把 `*attributes = dattr;` 改为 `*attributes = NULL;`，并注释说明「Cgroup v2 uses the default domain attributes. The scheduler treats a NULL attribute array as SD_ATTR_INIT for every partition.」。

cgroup v1 的 `cpuset1_generate_sched_domains()` 不受影响（该函数在 v1 时早期返回）。v2 series 扩为 4 补丁，但本日缓存只收到 1/4；其余 3 枚补丁是否改动其它 cpuset/sched domain 路径未获取到。

## 版本演进与当前进展

*current_version: v2（2026-11-30，`<5033dad1379435bbc1aa1610245df178b264a278.1796039668.git.zhouchuyi@bytedance.com>`，系列 1/4）*。

- v1（2026-11-23，`<b32bbb1feb9721cb58f756b43c7d53698b7fa03a.1795436486.git.zhouchuyi@bytedance.com>`，系列 1/3）：1/3 发出，暂无 review（<a class="article-ref" href="/lkm/2026/11/23/sched-20261123-017-cgroup-cpuset-skip-the-sched-domain-attribute-allocation-on.html">sched-20261123-017</a>）。
- 2026-11-26：Ridong Chen 给 `Reviewed-by`；作者称发 v2 会带上（<a class="article-ref" href="/lkm/2026/11/26/sched-20261126-024-cgroup-cpuset-skip-the-sched-domain-attribute-allocation-on.html">sched-20261126-024</a>）。
- **2026-11-30**：v2 系列（4 补丁）发出，patch 1/4 带上 `Reviewed-by: Ridong Chen`，代码与 v1 相同；cover 与 2/4–4/4 未入缓存。

## Maintainer 意见与讨论焦点

- **Ridong Chen（reviewer）**：`Reviewed-by: Ridong Chen <ridong.chen@linux.dev>`，v2 1/4 中保留。
- **Chuyi Zhou（作者）**：按承诺在 v2 带上 R-b 标签；本日未在缓存中附额外说明（cover 未入缓存）。
- **cgroup/cpuset 维护者（如 Waiman Long 等）**：本日仍未见表态；无 NAK。潜在讨论点仍为调度器侧对 NULL `dattr` 的等价性确认，以及 v2 新增的 3 枚补丁内容未知。

## 合入评估

*likelihood=medium*。补丁简单、方向无争议且已有 Ridong Chen `Reviewed-by` 并带入 v2；但系列扩为 4 补丁、本日缓存只有 1/4 与 cover msgid，无法判断其余 3 枚补丁是否涉及更大改动或存在争议，且仍缺 cgroup/cpuset 维护者 review。*blocking_issues*：① cgroup/cpuset 维护者 review 缺失；② v2 其余 3 枚补丁与 cover 正文未获取到，需核对整套改动范围；③ 需确认 1/4 独立可合入性/是否需与后续补丁配套。*next_action*：获取并审阅 v2 2/4–4/4 与 cover；等待 cgroup/cpuset 维护者评审并收取。

## 效果评估

- 作者定性收益（未见量化 benchmark）：每个 >0 partition 的 sched domain rebuild 省一次 `kmalloc` 与 N 次 `SD_ATTR_INIT` 初始化；对 cpuset partition 多、重建频繁的容器/VM 热插拔场景减少无谓开销。
- 本日 v2 未附新的性能/内存测量数据。

## 我可以参与的点

- **testing**：在 cpuset v2 多 partition + 频繁 CPU 热插拔的场景下测量 sched domain rebuild 的耗时/分配次数（含 kmalloc 统计），为「省一次 alloc + N 次初始化」提供量化数据。
- **review**：确认调度器侧所有使用 `dattr` 的路径（`build_sched_domains()`/`sched_domain_attr` 匹配）对 `NULL` 的处理确实等价于全 `SD_ATTR_INIT`，以及 v1 路径未受影响；获取并审阅 v2 2/4–4/4 与 cover。
- **discussion**：在 v2 线程中请作者说明 4 补丁系列的分工，帮助维护者判断 1/4 是否可独立合入。

## 参考链接

- v2 1/4（今天）: https://lore.kernel.org/all/5033dad1379435bbc1aa1610245df178b264a278.1796039668.git.zhouchuyi@bytedance.com/
- v2 cover（未入缓存，msgid 取自回复头）: https://lore.kernel.org/all/cover.1796039668.git.zhouchuyi@bytedance.com/
- v1 1/3（前序）: https://lore.kernel.org/all/b32bbb1feb9721cb58f756b43c7d53698b7fa03a.1795436486.git.zhouchuyi@bytedance.com/
- Ridong Chen 的 Reviewed-by（前序）: https://lore.kernel.org/all/4d70562b-6604-456f-9175-5b6b17f46f26@linux.dev/
- 作者回帖（前序）: https://lore.kernel.org/all/662116f4-8359-49c9-a78d-5635c2458cab@bytedance.com/
- v2 2/4–4/4 与 cover 正文: 未获取到
