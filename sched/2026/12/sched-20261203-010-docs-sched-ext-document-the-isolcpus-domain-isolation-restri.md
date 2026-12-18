# docs: sched_ext: Document the isolcpus= domain isolation restriction

## TL;DR

Shaojie Sun 发一个两文件的文档补丁，记录 `sched_ext` 在启动参数使用 `isolcpus=` domain isolation（不给 flag 时的默认隔离模式）时拒绝加载 BPF 调度器的限制：自 commit `9f391f94a173 ("sched_ext: Disallow loading BPF scheduler if isolcpus= domain isolation is in effect")` 起行为如此，但 `Documentation/scheduler/sched-ext.rst` 概述与 `Documentation/admin-guide/cpu-isolation.rst` 都没提；用户只看到 bpf link 创建返回 `-EINVAL` 的 dmesg 单行，需自行从 housekeeping/cpuset/sched_ext 源码反推。补丁在 sched_ext 概述中说明限制与替代方案（cpuset isolated partitions），并在 CPU isolation 指南的 scheduler domain isolation 小节交叉引用。v1 当日发出后被 Sashiko 指出 affinity mask 描述不准确（并非完全不受限，只是不像 cpuset isolated partitions 那样被限定在分区内），作者同日迅速发出 v2 修正该措辞。暂无其他 review 意见。

## 背景与问题

`sched_ext` 在机器以 `isolcpus=`（domain flag，未给 flag 时为默认）启动时不允许加载 BPF 调度器。该行为自 commit `9f391f94a173` 起存在，但两处相关文档都未提及：既不在 `Documentation/scheduler/sched-ext.rst` 概述中，也不在描述 `isolcpus=` 的 `Documentation/admin-guide/cpu-isolation.rst` 中。用户在这样的机器上 attach BPF 调度器时，只会从 BPF link 创建得到 `-EINVAL` 以及 dmesg 中的一行：

```
sched_ext: Not compatible with "isolcpus=" domain isolation
```

不得不从 housekeeping、cpuset 与 sched_ext 的源码拼凑原因。根因在于语义不匹配：`isolcpus=` domain isolation 只把隔离 CPU 从顶层 sched domain 中移除，并不像 cpuset isolated partition 那样通过任务 CPU affinity mask 把任务约束在分区内；sched_ext 只尊重任务 affinity，没有「分区」概念，因此可能把任务放到其 mask 中的任意 CPU（包括 housekeeping CPU），从而静默破坏隔离，内核因此选择拒绝加载。

## 技术方案

两文件文档改动（v2 共 +23 行）：

- **`Documentation/scheduler/sched-ext.rst`（+18）**：新增一段说明——使用 `isolcpus=` `domain` flag（无 flag 时默认）的启动期 CPU isolation 不受支持，加载 BPF 调度器会失败并返回 `-EINVAL`，给出 dmesg 示例 `sched_ext: Not compatible with "isolcpus=" domain isolation`；解释 `isolcpus=` domain isolation 只把隔离 CPU 从顶层 sched domains 移除，但不像 cpuset isolated partitions 那样对任务 CPU affinity masks 施加进一步约束（任务可同时 affine 到 isolated 与 housekeeping CPU），sched_ext 没有此类分区概念，可能把任务放在其 mask 内任意 CPU 上并静默破坏隔离，所以内核拒绝加载；给出替代方案 cpuset isolated partitions（`cpuset.cpus.partition`），说明启动期 domain isolation 可从 `/sys/devices/system/cpu/isolated` 查看。
- **`Documentation/admin-guide/cpu-isolation.rst`（+5）**：在 Interfaces 小节 `isolcpus=` 相关说明之后加一条 Note，说明启动期 domain isolation 与 sched_ext 不兼容（加载 BPF 调度器返 `-EINVAL`，因隔离未在任务 CPU affinity masks 上强制），并指向 `Documentation/scheduler/sched-ext.rst`。
- **v1 → v2 修正**：v1 的措辞称 `isolcpus=` domain isolation「leaving the affected tasks with their full CPU affinity mask」/「without restricting affinity masks」，Sashiko 指出不准确；v2 改为「不像 cpuset isolated partition 那样把 mask 限定到分区；任务仍可 affine 到 isolated 与 housekeeping 两类 CPU」，并相应收紧 cpu-isolation.rst 的 Note（v1 的 v2 changelog 原文：「Fixed the inaccurate task affinity mask description pointed out by Sashiko: the masks are not left unrestricted, they are just not confined to a partition the way cpuset isolated partitions are.」）。

设计取舍：选择在 sched_ext 概述与 CPU isolation 指南两处分别说明并交叉引用（用户通常从后者进入），不改代码、不新增错误码说明；替代方案明确指向 cpuset isolated partitions 而非放开限制。

## 版本演进与当前进展

*current_version: v2（2026-12-03，`<20261203095044.805668-1-sunshaojie@kylinos.cn>`，2 个文档文件改动）*。

- v1（2026-12-03 08:03，`<20261203080337.732449-1-sunshaojie@kylinos.cn>`，+25/-0）：首次提交，附 `Fixes`/`Signed-off-by` 无（仅 Signed-off-by），覆盖两处文档，但 affinity mask 措辞被 Sashiko 指出不准确。
- v2（2026-12-03 09:50，`<20261203095044.805668-1-sunshaojie@kylinos.cn>`，+23）：修正 affinity mask 描述，其余结构不变；本日缓存未见其他 review 或 maintainer 回复。

## Maintainer 意见与讨论焦点

- **Sashiko（AI review）**：v1 阶段指出任务 affinity mask 的描述不准确（并非「left unrestricted」），作者在 v2 采纳并改写措辞。
- **sched_ext / CPU isolation 维护者**：本日缓存中尚无 Tejun Heo、Peter Zijlstra、Frederic Weisbecker 等维护者的表态；无 NAK。
- 讨论焦点目前仅为措辞准确性（已修复）；潜在评审关注点是文档是否应与 `isolcpus=` 解析错误信息（dmesg 文案）逐字一致，以及是否需要在 `Documentation/admin-guide/kernel-parameters.txt` 的 `isolcpus=` 条目也加交叉引用（当前补丁未涉及）。

## 合入评估

*likelihood=medium*。纯文档补丁、无代码与行为风险，解释了真实存在的用户困惑（`-EINVAL` 与单行 dmesg），v2 已修正 Sashiko 指出的措辞问题；但尚待 sched_ext 与 CPU isolation 文档相关的维护者/评审者确认，且 `kernel-parameters.txt` 等入口是否也要同步说明可能被评审提出。

*blocking_issues*：
- 尚无维护者/reviewer 的 review 意见（除 Sashiko 措辞反馈外）；
- 需确认文档措辞与内核实际拒绝行为及 dmesg 字符串一致，以及是否需要补充其它文档入口。

*next_action*：等待 sched_ext（Tejun Heo/Andrea Righi）或 CPU isolation（Frederic Weisbecker）方向 review；按意见调整措辞或补充交叉引用后由对应维护者收取。

## 效果评估

无性能或测试数据；属文档说明修正。作者在 changelog 中说明的现象（bpf link 创建返回 `-EINVAL`、dmesg 单行提示）来源于代码阅读与既有 commit `9f391f94a173`，未见用户实测报告引用。

## 我可以参与的点

- **review**：核对文档中「`isolcpus=` domain isolation 不约束 affinity mask、但不同于 cpuset isolated partitions」的表述是否与 `kernel/sched/isolation.c` / `kernel/cgroup/cpuset.c` 的实际语义完全一致，以及是否漏掉 `nohz_full` 等其它隔离参数的交互说明。
- **extend**：在 `Documentation/admin-guide/kernel-parameters.txt` 的 `isolcpus=` 条目和 sched_ext 文档的错误码说明处补充对 `-EINVAL` 与 dmesg 文案的指引，方便用户直接定位原因。
- **testing**：用 `isolcpus=1-2`（默认 domain 模式）与显式 `isolcpus=1-2,domain` 启动，attach sched_ext 调度器验证 `-EINVAL` 与 dmesg 文案与文档一致；再用 cpuset isolated partition 验证替代方案确实可加载，并将结果回帖。

## 参考链接

- v2 补丁（最新）: https://lore.kernel.org/all/20261203095044.805668-1-sunshaojie@kylinos.cn/
- v1 补丁: https://lore.kernel.org/all/20261203080337.732449-1-sunshaojie@kylinos.cn/
- 行为来源 commit（补丁正文引用）: 9f391f94a173（"sched_ext: Disallow loading BPF scheduler if isolcpus= domain isolation is in effect"，hash 取自补丁正文）
- lore thread: https://lore.kernel.org/all/20261203080337.732449-1-sunshaojie@kylinos.cn/
- tip-bot commit: 未获取到
- stable backport: 未获取到

---
id: sched-20261203-010
date: '2026-12-03'
subject: "docs: sched_ext: Document the isolcpus= domain isolation restriction"
subsystem: sched
type: feature
status: under_review
severity: none
thread_root_msgid: "<20261203080337.732449-1-sunshaojie@kylinos.cn>"
lore_url: "https://lore.kernel.org/all/20261203095044.805668-1-sunshaojie@kylinos.cn/"
authors: [Shaojie Sun]
maintainers_involved: []
current_version: v2
patch_series:
  - version: v1
    msgid: "<20261203080337.732449-1-sunshaojie@kylinos.cn>"
    date: '2026-12-03'
    summary: "在 sched_ext 概述与 CPU isolation 指南记录 isolcpus= domain isolation 不兼容 sched_ext 及 cpuset isolated partitions 替代方案"
    review_outcome: "Sashiko 指出 affinity mask 描述不准确（并非不受限制）"
  - version: v2
    msgid: "<20261203095044.805668-1-sunshaojie@kylinos.cn>"
    date: '2026-12-03'
    summary: "修正 affinity mask 措辞：并非不受限，只是不像 cpuset isolated partitions 那样限定到分区；其余同 v1"
    review_outcome: "本日缓存暂无其他 review"
upstream_commit: null
fixes_commit: null
merged_branch: null
merge_assessment:
  likelihood: medium
  blocking_issues:
    - "尚无维护者/reviewer 的 review 意见（除 Sashiko 措辞反馈）"
    - "需确认措辞与内核实际行为/dmesg 文案一致及是否需补其它文档入口"
  next_action: "等待 sched_ext 或 CPU isolation 维护者 review；按意见调整后由对应维护者收取"
contribution_opportunities:
  - kind: review
    description: "核对文档对 isolcpus= domain isolation 与 cpuset isolated partitions 的语义描述及是否漏掉 nohz_full 等交互"
  - kind: extend
    description: "在 kernel-parameters.txt 的 isolcpus= 条目与 sched_ext 错误码说明补充交叉引用"
  - kind: testing
    description: "用 isolcpus= 默认/domain 模式验证 -EINVAL 与 dmesg 文案，并用 cpuset isolated partition 验证替代方案可加载"
generated_at: "2026-12-03T23:59:00+08:00"
source_email_count: 2
related_articles: []
tags: [sched_ext, affinity, topology]
---
