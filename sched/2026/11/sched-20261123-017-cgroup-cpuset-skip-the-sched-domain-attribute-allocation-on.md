# cgroup/cpuset: Skip the sched domain attribute allocation on v2

## TL;DR

Chuyi Zhou（ByteDance）发 cpuset 清理/优化补丁（缓存中见系列 1/3）：cgroup v2 cpuset 每个 partition 都使用默认 sched domain attributes，但 `generate_sched_domains()` 仍为 v2 分配 `sched_domain_attr` 数组并把每项填为 `SD_ATTR_INIT`，即使单 partition 场景也是如此；而调度器在匹配已有 domain 与构建新 domain 时都把 NULL attribute 指针视为默认值。补丁让 v2 直接返回 `attributes = NULL`，对 N>0 个 partition 每次 rebuild 省一次内存分配与 N 次 attribute 初始化。刚发出，缓存中未获取到 cover 与 2/3、3/3，暂无 review。

## 背景与问题

`kernel/cgroup/cpuset.c` 里，cgroup v2 cpuset 不支持自定义 sched domain attributes，每个 partition 都应使用默认属性（`SD_ATTR_INIT`）。调度器侧对 `dattr == NULL` 的处理已经是「默认属性」：匹配已有 sched domain 与构建新 domain 时都接受 NULL attribute 指针。然而 `generate_sched_domains()` 在 v2 路径仍执行：

```c
	dattr = kmalloc_objs(struct sched_domain_attr, ndoms);
	...
	for (i = 0; i < ndoms; i++) {
		...
		if (dattr)
			dattr[i] = SD_ATTR_INIT;
	}
```

在 `ndoms = N`（>0）时会为每次 sched domain rebuild 分配一个含 N 项的 attribute 数组并逐项初始化，纯属冗余工作；在 cpuset partition 数量多、重建频繁的场景（如容器/VM 热插拔）会产生无谓的分配与初始化开销。

## 技术方案

补丁（`kernel/cgroup/cpuset.c`，+7/-14）相对原代码：

- 删除局部 `struct sched_domain_attr *dattr;` 及 `dattr = NULL;`；
- 删除 `dattr = kmalloc_objs(struct sched_domain_attr, ndoms);` 以及注释「Cgroup v2 doesn't support domain attributes, just set all of them to SD_ATTR_INIT」；
- 删除循环中的 `if (dattr) dattr[i] = SD_ATTR_INIT;`；
- 保留非 isolating child partition root CPUs 的 cpumask 复制到 `HK_TYPE_DOMAIN_BOOT` housekeeping cpumask 等逻辑；
- 在 `done:` 之后把 `*attributes = dattr;` 改为 `*attributes = NULL;`，并注释说明「Cgroup v2 uses the default domain attributes. The scheduler treats a NULL attribute array as SD_ATTR_INIT for every partition.」。

对 cgroup v1 的 `cpuset1_generate_sched_domains()` 路径不受影响（该函数在 v1 时早期返回）。

## 版本演进与当前进展

*current_version: v1（2026-11-23，`<b32bbb1feb9721cb58f756b43c7d53698b7fa03a.1795436486.git.zhouchuyi@bytedance.com>`，系列 1/3）*。缓存中仅收到 1/3 补丁正文，系列 cover 与 2/3、3/3 未获取到；当日暂无 review。

## Maintainer 意见与讨论焦点

当日缓存无维护者/社区回帖。潜在关注点：cgroup v1 与 v2 的 `attributes` 语义差异（v1 仍可能自定义 attr）、以及是否有树外/未来 cgroup v2 自定义 domain attribute 需求与「v2 一律 NULL = SD_ATTR_INIT」的假设冲突；其余为纯清理优化，争议预期较小。需 cgroup 维护者（Waiman Long 等）确认。

## 合入评估

*likelihood=medium*。改动小、语义清晰（调度器已支持 NULL = 默认），且为纯优化；但仅有 1/3 在缓存中可见，系列其余补丁未获取到，且刚发出无 review。*blocking_issues*：① 需 cgroup/cpuset 维护者确认；② 缓存缺少 cover 与 2/3、3/3，需完整系列评审。*next_action*：维护者 review 整个 3 补丁系列并确认 v2 NULL attribute 假设；无争议则可合入。

## 效果评估

无 benchmark 数据。作者仅说明收益：对 N>0 个 partition，每次 sched domain rebuild 省一次 `kmalloc_objs(struct sched_domain_attr, ndoms)` 内存分配与 N 次 `SD_ATTR_INIT` 初始化。属纯开销优化，未见量化测量（作者未给数字）。

## 我可以参与的点

- **testing**：在大量 cpuset v2 partition（如 100+）且频繁重建 sched domain 的场景下测 patch 前后的重建耗时/分配次数，验证 `attributes=NULL` 路径与既有 domain 匹配结果一致。
- **review**：核对所有消费 `*attributes` 的调度器路径对 NULL 的处理是否确实等价于每项 `SD_ATTR_INIT`（包括 `partition_sched_domains()`/`build_sched_domains()` 与 domain 匹配逻辑），并确认 cgroup v1 路径未受影响。
- **discussion**：确认系列 2/3、3/3 的上下文（缓存未获取到）是否与 1/3 有关联需要一并评估。

## 参考链接

- lore thread（1/3）: https://lore.kernel.org/all/b32bbb1feb9721cb58f756b43c7d53698b7fa03a.1795436486.git.zhouchuyi@bytedance.com/

---
id: sched-20261123-017
date: '2026-11-23'
subject: "cgroup/cpuset: Skip the sched domain attribute allocation on v2"
subsystem: sched
type: feature
status: under_review
severity: none
thread_root_msgid: "<b32bbb1feb9721cb58f756b43c7d53698b7fa03a.1795436486.git.zhouchuyi@bytedance.com>"
lore_url: "https://lore.kernel.org/all/b32bbb1feb9721cb58f756b43c7d53698b7fa03a.1795436486.git.zhouchuyi@bytedance.com/"
authors: [Chuyi Zhou]
maintainers_involved: []
current_version: v1
patch_series:
  - version: v1
    msgid: "<b32bbb1feb9721cb58f756b43c7d53698b7fa03a.1795436486.git.zhouchuyi@bytedance.com>"
    date: '2026-11-23'
    summary: "v2 cpuset 返回 attributes=NULL，省去每次 rebuild 的 attr 数组分配与初始化（系列 1/3）"
    review_outcome: "刚发出，暂无 review；cover 与 2/3、3/3 未在缓存中获取到"
upstream_commit: null
fixes_commit: null
merged_branch: null
merge_assessment:
  likelihood: medium
  blocking_issues: ["等待 cgroup/cpuset 维护者 review", "缓存缺少 cover 与 2/3、3/3"]
  next_action: "维护者评审完整 3 补丁系列并确认 v2 NULL attribute 假设"
contribution_opportunities:
  - kind: testing
    description: "在大量 cpuset v2 partition 且频繁重建场景测量 patch 前后重建耗时/分配数"
  - kind: review
    description: "核对调度器所有消费 attributes 的路径对 NULL 与 SD_ATTR_INIT 等价性及 v1 路径不受影响"
  - kind: discussion
    description: "确认系列 2/3、3/3 上下文是否需一并评估"
generated_at: "2026-11-24T09:00:00+08:00"
source_email_count: 1
related_articles: []
tags: [cgroup, topology]
---
