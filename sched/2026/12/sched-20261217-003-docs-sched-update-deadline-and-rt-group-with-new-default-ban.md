# docs: sched: Update deadline and rt-group with new default bandwidth

## TL;DR
Matteo Martelli 的文档补丁把 `Documentation/scheduler/sched-deadline.rst` 与 `sched-rt-group.rst` 更新到 commit `c2e390197ad1`（"sched/rt: Update default bandwidth for real-time tasks to ONE"）之后的新默认带宽语义，并补充 fair_servers 的角色与默认配置说明。今日作者在 12-16 回复中已发现自己的文档改动与两条在途工作重叠，随后**正式撤回本补丁**，改推 Sebastian Andrzej Siewior 的 v7 系列（其中已用更清晰方式重写同一批文档）；本文记录其原始改动与撤回原因，无需继续参与该补丁。

## 背景与问题
commit `c2e390197ad1`（"sched/rt: Update default bandwidth for real-time tasks to ONE"）之后，RT/DEADLINE 的默认带宽语义已改变：

- `sched_rt_period_us` 与 `sched_rt_runtime_us` 的默认值都变为 1000000（1s），不再保留原来 950000/1000000（95%）的写法；
- RT-throttling 由 fair_servers（SCHED_DEADLINE server）实现，默认给 fair 类保留 5% CPU 时间，因此 -deadline 任务在每个 root_domain 上最多使用 95% × CPU 数；
- 原文档仍描述旧默认值和旧限制，且未提及 fair_servers 的存在与默认配置，容易让读者误解。

作者在 12-16 cover 中说明：提交时发现部分内容已被 HCBS 系列中 Yuri 的文档重写补丁覆盖，但本补丁仍可作为 HCBS 评审期间的临时澄清，并邀请 Yuri 复用文本或单独重发 mainline 部分。

## 技术方案
补丁只改两处文档（+18/−10）：

- `Documentation/scheduler/sched-deadline.rst`（§4.3 Default behavior）：将默认值从 `rt_runtime = 950000 / rt_period = 1000000` 改为两者都为 1000000（1s），并说明 RT-throttling 通过 fair_servers 实现、默认保留 5% CPU 给 fair 任务，因此 -deadline 任务在每个 root_domain 最多使用 95% × CPU 数。
- `Documentation/scheduler/sched-rt-group.rst`（§2.2 Default behaviour 及运行时间说明）：删除旧的「`sched_rt_runtime_us/sched_rt_period_us > 0.05` 以保留 fair dl_server 带宽」表述；改为说明两者默认均为 1000000（1s），RT-throttling 由 deadline servers（fair_servers）实现——其优先级最高，可抢占 RT 任务、防止 fair 任务饿死，默认启用并保留 5% CPU 给 fair 任务等。

## 版本演进与当前进展
*current_version: v1（2026-12-16，`<20261216-docs-fair-servers-v1-1-5f4a312ebb9f@codethink.co.uk>`，单补丁）*。

- 2026-12-16：v1 发出；作者在附注中指出 HCBS 系列中 Yuri 的文档重写补丁 `20261109163616.195264-27-yurand2000@gmail.com` 已覆盖部分内容，表示可让 Yuri 复用或重发。
- 2026-12-17（今天）：作者自行回复确认发现了 Sebastian 的 v7 系列（`20261214-sched_dl-v7-0-7f8335bb9521@linutronix.de`）已以更清晰方式处理同样的文档问题，明确「**Please ignore this patch in favour of Sebastian's patch set**」——本补丁被作者撤回。

## Maintainer 意见与讨论焦点
- **Matteo Martelli（作者）**：主动撤回本补丁，理由是 Sebastian 的 v7 系列文档改动更清晰、更完整。
- **Yuri（HCBS 系列文档补丁作者）**：被作者在 cover 中提及，但今日缓存未见回复。
- **Sebastian Andrzej Siewior**：其 v7 系列被作者指定为替代方案；今日直接邮件中未就本补丁发言。
- **维护者**：今日缓存无 sched 维护者回复；无 NAK，纯属作者自行撤回/被 supersede。

## 合入评估
*likelihood=low*。补丁已被作者明确撤回（superseded），不应再合入；相同文档修正由 Sebastian 的 v7 系列承载（另文分析）。*blocking_issues*：作者已放弃本补丁；与 HCBS 系列 Yuri 的文档补丁及 Sebastian v7 的文档补丁重复。*next_action*：无需推进本补丁；关注 Sebastian v7 系列中文档补丁的评审与合入即可。

## 效果评估
纯文档更新，无性能数据、无测试数据。内容本身仅修正与新默认带宽和 fair_servers 相关的事实描述；作者未提供额外量化指标。

## 我可以参与的点
当前阶段暂无明显参与空间（补丁已撤回）。若希望推动相同文档修正，可直接参与 Sebastian Andrzej Siewior 的 v7 系列中文档补丁（`sched: Mark RT_GROUP_SCHED broken` / `sched: Move DL's admission control to sysfs` 等线程）的评审与措辞讨论。

## 参考链接
- 本补丁 v1: https://lore.kernel.org/all/20261216-docs-fair-servers-v1-1-5f4a312ebb9f@codethink.co.uk/
- 作者撤回回复（今天）: https://lore.kernel.org/all/e8ed9671e9f8992a7233c6d8d68203a2@codethink.co.uk/
- 被引用的 commit 来源（HCBS 系列 patch 22）: https://lore.kernel.org/all/20260430213835.62217-22-yurand2000@gmail.com/
- HCBS 系列 Yuri 文档重写补丁: https://lore.kernel.org/all/20261109163616.195264-27-yurand2000@gmail.com/
- 替代方案 Sebastian v7 cover: https://lore.kernel.org/all/20261214-sched_dl-v7-0-7f8335bb9521@linutronix.de/
- tip-bot commit: 未获取到
- stable backport: 未获取到

---
id: sched-20261217-003
date: '2026-12-17'
subject: "docs: sched: Update deadline and rt-group with new default bandwidth"
subsystem: sched
type: fix
status: superseded
severity: none
thread_root_msgid: "<20261216-docs-fair-servers-v1-1-5f4a312ebb9f@codethink.co.uk>"
lore_url: "https://lore.kernel.org/all/20261216-docs-fair-servers-v1-1-5f4a312ebb9f@codethink.co.uk/"
authors: [Matteo Martelli]
maintainers_involved: []
current_version: v1
patch_series:
  - version: v1
    msgid: "<20261216-docs-fair-servers-v1-1-5f4a312ebb9f@codethink.co.uk>"
    date: '2026-12-16'
    summary: "更新 sched-deadline.rst 与 sched-rt-group.rst 中新的默认带宽（period=runtime=1000000）并补充 fair_servers 角色与默认 5% 保留说明"
    review_outcome: "作者今日自行撤回，改推 Sebastian Andrzej Siewior 的 v7 系列"
upstream_commit: null
fixes_commit: null
merged_branch: null
merge_assessment:
  likelihood: low
  blocking_issues:
    - "作者已明确撤回本补丁，指定 Sebastian 的 v7 系列为替代"
    - "与 HCBS 系列 Yuri 的文档重写补丁及 Sebastian v7 文档补丁重复"
  next_action: "无需推进本补丁；转向关注 Sebastian v7 系列的文档改动"
contribution_opportunities: []
generated_at: "2026-12-17T23:59:00+08:00"
source_email_count: 2
related_articles: []
tags: [deadline, rt, rt_bandwidth]
---
