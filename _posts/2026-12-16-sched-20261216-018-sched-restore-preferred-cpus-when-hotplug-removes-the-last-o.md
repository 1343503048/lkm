---
id: sched-20261216-018
date: '2026-12-16'
subject: 'sched: restore preferred CPUs when hotplug removes the last one'
subsystem: sched
type: fix
status: under_review
severity: low
thread_root_msgid: <20261113184257.621707-1-ynorov@nvidia.com>
lore_url: https://lore.kernel.org/all/av8n5_x8WghrGbTb@yury
authors:
- Yury Norov
maintainers_involved: []
current_version: v2
patch_series:
- version: v1
  msgid: <20261113184257.621707-1-ynorov@nvidia.com>
  date: '2026-11-13'
  summary: 7 补丁系列：hotplug 移除最后一颗 preferred CPU 时恢复集合
  review_outcome: Shrikanth 建议 pr_warn，Yury 拒绝（notice 语义）
- version: v2
  msgid: <20261215022449.1757605-1-ynorov@nvidia.com>
  date: '2026-12-15'
  summary: v2 6 补丁系列；patch 2/6 在 hotplug 移除最后一颗 preferred CPU 时恢复集合，patch 6/6 依赖此补丁
  review_outcome: Shrikanth Hegde 质疑问题场景与系列归属（patch 2/6 及依赖的 patch 6/6），认为仅在存在 alternative
    managers 时才有意义；作者未回复
upstream_commit: null
fixes_commit: null
merged_branch: null
merge_assessment:
  likelihood: low
  blocking_issues:
  - Shrikanth 质疑 patch 2/6 的问题场景与系列归属（patch 6/6 依赖）
  - 作者尚未回应 inconsistent 成立条件与 alternative managers 论证
  - 缺 sched 维护者 review 与完整 v2 补丁正文
  next_action: Yury 回应场景说明或调整系列范围，并补齐 v2 patch 正文供评审
contribution_opportunities:
- kind: discussion
  description: 澄清多 manager 并存时 preferred mask 变空/inconsistent 的具体场景，判断 patch 2/6 必要性
- kind: review
  description: 补全 v2 patch 后核对 hotplug 各顺序下恢复逻辑与 active mask/用户空间 manager 交互
generated_at: '2026-12-16T23:59:00+08:00'
source_email_count: 1
related_articles:
- sched-20261119-011
- sched-20261120-019
tags:
- affinity
- topology
title: 'sched: restore preferred CPUs when hotplug removes the last one'
layout: article
---

## TL;DR
本文为增量更新，完整脉络见下。

- <a class="article-ref" href="/lkm/2026/11/19/sched-20261119-011-sched-restore-preferred-cpus-when-hotplug-removes-the-last-o.html">sched-20261119-011</a>：Yury Norov 的 7 补丁系列 patch 2/7 在 hotplug 移除最后一颗 preferred CPU 时恢复集合；Shrikanth Hegde 建议日志用 `pr_warn`。
- <a class="article-ref" href="/lkm/2026/11/20/sched-20261120-019-sched-restore-preferred-cpus-when-hotplug-removes-the-last-o.html">sched-20261120-019</a>（今天）：**Yury 拒绝 pr_warn**——「Warning 暗示需要用户调查的异常，Notice 才是值得注意但正常的事」；从调度视角这是完全可恢复情形，消息本就是描述它，没什么好 warn 的。
- <a class="article-ref" href="/lkm/2026/12/16/sched-20261216-018-sched-restore-preferred-cpus-when-hotplug-removes-the-last-o.html">sched-20261216-018</a>（今天）：Shrikanth Hegde 对 v2 系列的 patch 2/6 提出质疑：若恢复 preferred CPU 的模块未加载，mask 与 active mask 相同且不会被改动，不存在变化；若已加载，mask 变空后由该模块恢复，他不理解何时/如何会变成 inconsistent。他认为 patch 2/6 以及因其而产生的 patch 6/6 未必属于本系列，只有在存在 alternative managers 时才有意义。

## 背景与问题
（承接）preferred CPU 机制的边界情形：hotplug 把最后一颗首选 CPU 下线后需要恢复集合。补丁正文未在当日缓存，仅从 review 邮件可推断其含一处日志打印；Shrikanth 建议改用 `pr_warn` 与内核「异常但可恢复」路径的告警惯例一致。

### 2026-12-16 更新
v1 的日志级别讨论后，Yury Norov 发出 v2 6 补丁系列（cover <20261215022449.1757605-1-ynorov@nvidia.com>）；今日 Shrikanth 对 patch 2/6 的必要性与系列范围提出质疑，作者未回复。

## 技术方案
今日为日志级别之辩、无代码：Yury 从语义上区分 warning（异常、可能需用户调查）与 notice（值得注意但正常），主张该 hotplug 恢复属后者，维持 notice 级别即可。

### 2026-12-16 更新
本日缓存仅收到 v2 patch 2/6 及回复，未包含完整补丁正文；可确认 patch 2/6 仍负责 hotplug 移除最后一颗 preferred CPU 时恢复集合，patch 6/6 依赖它。Shrikanth 的质疑集中在：无替代 manager 时 active mask 不变、preferred mask 不应出现空集，恢复逻辑仅在多个 manager 并存（alternative managers）场景才合理。

## 版本演进与当前进展
*current_version: v2（2026-12-15，<20261215022449.1757605-1-ynorov@nvidia.com>）*。

- v1（2026-11-13，7 补丁，<20261113184257.621707-1-ynorov@nvidia.com>）：patch 2/7 恢复最后一颗 preferred CPU，日志级别 notice vs pr_warn 讨论。
- v2（2026-12-15，6 补丁）：收到 Shrikanth Hegde 对 patch 2/6 的场景合理性与系列归属（patch 6/6 依赖）质疑；作者本日未回复。

## Maintainer 意见与讨论焦点
- **Shrikanth Hegde（IBM 评审）**：质疑 inconsistent 场景如何发生，认为 patch 2/6 及依赖它的 patch 6/6 仅在存在 alternative managers 时才有意义，不确定是否属于本系列。
- **Yury Norov（作者）**：本日未回复；v2 系列 patch 正文未在缓存中完整获取。
- 无维护者（Peter/Ingo）表态，无 NAK；核心未决点是需求场景与系列范围。

## 合入评估
*likelihood=low*。v2 仍缺维护者 review，且本日评审对补丁必要性与系列归属提出根本质疑。*blocking_issues*：① Shrikanth 质疑 patch 2/6 的问题场景与系列归属（patch 6/6 依赖）；② 作者尚未回应 inconsistent 成立条件与 alternative managers 论证；③ 缺 sched 维护者 review 与完整补丁正文。*next_action*：Yury 回应场景说明或调整系列范围，并补齐 v2 patch 正文供评审。

## 效果评估
本日无数据；历史记录也未见 benchmark，主要是 hotplug 边界行为与日志级别讨论。

## 我可以参与的点
- **discussion**：在列表澄清多 manager 并存时 preferred mask 可能变空/inconsistent 的具体场景，帮助判断 patch 2/6 是否必要或应移出系列。
- **review**：若作者回复并补全 v2 patch 正文，核对 hotplug 各顺序下恢复逻辑与 active mask/用户空间 manager 的交互。

## 参考链接
- v2 patch 2/6: https://lore.kernel.org/all/20261215022449.1757605-3-ynorov@nvidia.com/
- v2 cover: https://lore.kernel.org/all/20261215022449.1757605-1-ynorov@nvidia.com/
- Shrikanth Hegde 今日回复: https://lore.kernel.org/all/7a27bbb7-7b96-4a8f-ab42-da58423b1b4f@linux.ibm.com/
- v1 thread root: https://lore.kernel.org/all/20261113184257.621707-1-ynorov@nvidia.com/
