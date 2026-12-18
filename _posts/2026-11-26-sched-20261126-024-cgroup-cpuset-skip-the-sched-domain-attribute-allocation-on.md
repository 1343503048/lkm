---
id: sched-20261126-024
date: '2026-11-26'
subject: 'cgroup/cpuset: Skip the sched domain attribute allocation on v2'
subsystem: sched
type: feature
status: under_review
severity: none
thread_root_msgid: <b32bbb1feb9721cb58f756b43c7d53698b7fa03a.1795436486.git.zhouchuyi@bytedance.com>
lore_url: https://lore.kernel.org/all/4d70562b-6604-456f-9175-5b6b17f46f26@linux.dev/
authors:
- Chuyi Zhou
maintainers_involved: []
current_version: v1
patch_series:
- version: v1
  msgid: <b32bbb1feb9721cb58f756b43c7d53698b7fa03a.1795436486.git.zhouchuyi@bytedance.com>
  date: '2026-11-23'
  summary: v2 路径直接返回 attributes = NULL，省去每次 rebuild 的 sched_domain_attr 数组分配与 SD_ATTR_INIT
    初始化
  review_outcome: Ridong Chen 给 Reviewed-by；作者称如需发 v2 会带上；无维护者 review
upstream_commit: null
fixes_commit: null
merged_branch: null
merge_assessment:
  likelihood: medium
  blocking_issues:
  - 缺 cgroup/cpuset 维护者 review
  - 缓存中未见 series cover 与 2/3、3/3
  - v2 是否需带 Reviewed-by 或其它改动待定
  next_action: 维护者评审并合入；作者按需发 v2
contribution_opportunities:
- kind: testing
  description: 在 cpuset v2 多 partition + 热插拔场景量化 rebuild 的分配/耗时收益
- kind: review
  description: 确认调度器侧对 NULL dattr 的等价处理及 v1 路径不受影响
- kind: review
  description: 获取并审阅系列 2/3、3/3 与 cover
generated_at: '2026-11-26T23:55:00+08:00'
source_email_count: 2
related_articles:
- sched-20261123-017
tags:
- cgroup
- topology
title: 'cgroup/cpuset: Skip the sched domain attribute allocation on v2'
layout: article
---

## TL;DR

本文为增量更新，完整脉络见下。

- <a class="article-ref" href="/lkm/2026/11/23/sched-20261123-017-cgroup-cpuset-skip-the-sched-domain-attribute-allocation-on.html">sched-20261123-017</a>：Chuyi Zhou（ByteDance）发 cpuset 清理/优化补丁（系列 1/3）——cgroup v2 cpuset 不支持自定义 sched domain attributes，但 `generate_sched_domains()` 仍为 v2 分配 `sched_domain_attr` 数组并把每项填为 `SD_ATTR_INIT`（单 partition 场景也一样），而调度器在匹配已有 domain 与构建新 domain 时都把 NULL attribute 指针视为默认值；补丁让 v2 直接返回 `attributes = NULL`，对 N>0 个 partition 每次 rebuild 省一次内存分配与 N 次 attribute 初始化。当时缓存中未获取到 cover 与 2/3、3/3，暂无 review。
- sched-20261126（今天）：**Ridong Chen 对 patch 1/3 给出 `Reviewed-by: Ridong Chen <ridong.chen@linux.dev>`**（简短致谢）；**Chuyi Zhou 回帖致谢并表示「I'll add Reviewed-by tag if I need to send v2」**。无新版本发出，其余两枚补丁与 cover 仍未在缓存中获取到。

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

今日无代码变更：Ridong Chen 给出 `Reviewed-by`；Chuyi Zhou 表示如需发 v2 会带上该标签。

## 版本演进与当前进展

*current_version: v1（2026-11-23，`<b32bbb1feb9721cb58f756b43c7d53698b7fa03a.1795436486.git.zhouchuyi@bytedance.com>`，系列 1/3）*。

- 11-23：1/3 发出（cover 与 2/3、3/3 未在缓存中获取到），暂无 review。
- 11-26（今天）：Ridong Chen 给 `Reviewed-by`；作者回帖致谢并称发 v2 时会带上标签；无新版发出。

## Maintainer 意见与讨论焦点

- **Ridong Chen（reviewer）**：`Reviewed-by: Ridong Chen <ridong.chen@linux.dev>`（简短致谢式评审）。
- **Chuyi Zhou（作者）**：致谢并称如需发 v2 会加入该 `Reviewed-by`。
- 无维护者（Waiman Long 等 cgroup/cpuset 维护者）在缓存中表态；无争议、无 NAK。

## 合入评估

*likelihood=medium*。补丁简单、方向无争议且已获一枚 `Reviewed-by`；但仍缺 cgroup/cpuset 维护者 review，系列 cover 与 2/3、3/3 未在缓存中出现（无法确认整套是否已完整提交）。

*blocking_issues*：① cgroup/cpuset 维护者 review 缺失；② 缓存中未见 series cover 与 2/3、3/3；③ 若需 v2，确认是否仅需带 Reviewed-by 或还有其它改动。

*next_action*：维护者（Waiman Long）评审并给出 Ack/合入；作者按需发 v2（带 Reviewed-by）。

## 效果评估

- 作者定性收益（未见量化 benchmark）：每个 >0 partition 的 sched domain rebuild 省一次 `kmalloc` 与 N 次 `SD_ATTR_INIT` 初始化；对 cpuset partition 多、重建频繁的容器/VM 热插拔场景减少无谓开销。

## 我可以参与的点

- **testing**：在 cpuset v2 多 partition + 频繁 CPU 热插拔的场景下测量 sched domain rebuild 的耗时/分配次数（含 kmalloc 统计）以量化收益。
- **review**：确认调度器侧所有使用 `dattr` 的路径（`build_sched_domains()`/`sched_domain_attr` 匹配）对 `NULL` 的处理确实等价于全 `SD_ATTR_INIT`，以及 v1 路径未受影响。
- **review**：获取并审阅系列 2/3、3/3 与 cover，确认 1/3 的独立可合入性。

## 参考链接

- Ridong Chen 的 Reviewed-by: https://lore.kernel.org/all/4d70562b-6604-456f-9175-5b6b17f46f26@linux.dev/
- 作者回帖: https://lore.kernel.org/all/662116f4-8359-49c9-a78d-5635c2458cab@bytedance.com/
- 1/3 补丁: https://lore.kernel.org/all/b32bbb1feb9721cb58f756b43c7d53698b7fa03a.1795436486.git.zhouchuyi@bytedance.com/
- 前一日文章: <a class="article-ref" href="/lkm/2026/11/23/sched-20261123-017-cgroup-cpuset-skip-the-sched-domain-attribute-allocation-on.html">sched-20261123-017</a>
