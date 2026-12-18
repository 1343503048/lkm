---
id: sched-20261123-006
date: '2026-11-23'
subject: 'Revert "sched/fair: Add SIS_UTIL support to select_idle_capacity()"'
subsystem: sched
type: regression
status: under_review
severity: high
thread_root_msgid: <20261113153157.2495664-1-usama.arif@linux.dev>
lore_url: https://lore.kernel.org/all/20261113153157.2495664-1-usama.arif@linux.dev/
authors:
- Usama Arif
maintainers_involved:
- Vincent Guittot
current_version: v1
patch_series:
- version: v1
  msgid: <20261113153157.2495664-1-usama.arif@linux.dev>
  date: '2026-11-13'
  summary: 回退 61ea17a63719，恢复 select_idle_capacity() 对 allowed domain 的全量搜索
  review_outcome: 11-23 Vincent Guittot 提出 floor=3/4 与 util_est 高估的替代方向，未直接 ack revert
upstream_commit: null
fixes_commit: 61ea17a63719
merged_branch: null
merge_assessment:
  likelihood: medium
  blocking_issues:
  - Vincent 的 floor/util_est 替代方案未成文评审
  - 作者未回应替代方向
  - 无 Peter 等第二步维护者表态
  next_action: Usama 与 Vincent 对齐 revert 或 floor/util_est 修复路线，并补对比数据
contribution_opportunities:
- kind: testing
  description: 在非对称平台复现零扫描预算跳过，并对比 revert 与 floor+去 util_est 的延迟/扫描成本
- kind: review
  description: 评估移除系统利用率评估中的 util_est 对 SIS_UTIL 预算计算与 floor 取值的影响
- kind: discussion
  description: 提供更多平台数据点帮助维护者取舍 revert vs 加 floor
generated_at: '2026-11-24T09:00:00+08:00'
source_email_count: 1
related_articles:
- sched-20261113-001
tags:
- cfs
- load_balance
- regression
title: 'Revert "sched/fair: Add SIS_UTIL support to select_idle_capacity()"'
layout: article
---

## TL;DR

本文为增量更新，完整脉络见下。

- <a class="article-ref" href="/lkm/2026/11/13/sched-20261113-001-revert-sched-fair-add-sis-util-support-to-select-idle-capaci.html">sched-20261113-001</a>：Usama Arif 提交 revert 补丁，回退 `61ea17a63719`（给 `select_idle_capacity()` 套用 SIS_UTIL 扫描预算）：该提交在非对称路径下因零扫描预算而跳过 allowed domain 的全量搜索，导致唤醒型延迟敏感负载的分钟级 p50 延迟从 129ms 恶化到 223ms。补丁带完整 benchmark 数据与 `Fixes:` 标签，并 Cc stable，属于明确的回归修复，但当日尚未有维护者表态。
- <a class="article-ref" href="/lkm/2026/11/23/sched-20261123-006-revert-sched-fair-add-sis-util-support-to-select-idle-capaci.html">sched-20261123-006</a>（今天）：**Vincent Guittot（sched 维护者）迟到回复**（称邮件丢在 inbox）——他倾向不一定整体 revert，而是考虑给系统 util 判定加一个 floor（4 或 3）以保留固定开销，并指出 `util_est` 会加剧该问题（它把所有任务的 max 相加，总是高于 CPU utilization）；他透露自己有一个「给 sched_util governor 保留 util_est、但在评估系统利用率时移除」的补丁。作者尚未回应。

## 背景与问题

（承接 <a class="article-ref" href="/lkm/2026/11/13/sched-20261113-001-revert-sched-fair-add-sis-util-support-to-select-idle-capaci.html">sched-20261113-001</a>）`61ea17a63719`（"sched/fair: Add SIS_UTIL support to select_idle_capacity()"）把 SIS_UTIL 的扫描预算套用到 `select_idle_capacity()`。`select_idle_sibling()` 的早期检查会先看几个特定候选（target、previous、recently used CPU）；若都没选中，非对称路径会调用 `select_idle_capacity()` 搜索 allowed domain。但启用 SIS_UTIL 后，扫描预算为 0 时会让它在搜索之前就返回 -1，调用方随即返回所选 target，即使 domain 里还有未检查的 idle 且适配任务的 CPU。

扫描预算由聚合的 CFS utilization 推导。任务唤醒时，高聚合 utilization 可以与 idle CPU 并存——这正是问题所在。作者在 72 核 NVIDIA Grace arm64 服务器上复现：单个 LLC 内 1013-1024 的微小 capacity 差异即触发非对称选择，reference 与受影响内核都观测到零扫描 hint；reference 内核忽略 hint 仍搜索 domain，受影响内核则直接返回。延迟敏感的唤醒密集型生产负载的分钟级 p50 延迟平均值：reference 129ms，受影响 223ms。

今日 Vincent 的反馈把根因指向「aggregate utilization 判定过于激进 + util_est 累加偏差」：当 util_avg 显示系统过载时预算被压到 0，但如果留一个固定 floor，就能在「大部分 CPU 忙、仍有空闲 CPU」时至少尝试搜索。

## 技术方案

（承接）补丁直接 revert `61ea17a63719`，恢复对 allowed domain 的搜索，同时保留 capacity、uclamp 与 SMT 选择规则及其早退逻辑。副作用是：domain 中无合适 idle CPU 时可能再次需要全量扫描，扫描 CPU 成本可能回升。

补丁附带关/开 SIS_UTIL 的对照数据：关闭后 worker 主线程的聚合非自愿上下文切换率从 71.6k/s 降到 13.3k/s，重新开启又升到 73.7k/s；五分钟关闭窗口内每请求内核 CPU 时间下降 10.9%，可用分钟级 p50 样本均值 149ms（试运行前为 241ms）。

**今日 Vincent Guittot 提出的替代方向**：

- 也许不需要整体 revert，而是给这个过载判定加一个 floor 值 4 或 3，让 util_avg 判为过载时仍保留固定预算/开销：例如 4 CPU 上 3 CPU 全忙、1 CPU 全闲时仍会尝试找 CPU；8 CPU 同理；72 CPU 上 62 CPU 全忙时仍会至少试一轮。
- `util_est` 会放大问题：它把任务的最大值累加，结果总高于 CPU 的 utilization。
- Vincent 表示自己有一个补丁，思路是「为 sched_util governor 保留 util_est，但在评估系统利用率时移除它」（邮件该段在缓存中于括号处截断，后续细节未获取到）。

## 版本演进与当前进展

*current_version: v1（2026-11-13，`<20261113153157.2495664-1-usama.arif@linux.dev>`）*。v1 刚发出后数日无维护者回帖；今日（11-23）Vincent Guittot 回复，提出 floor 值 + util_est 根因方向，作者尚未更新补丁。

## Maintainer 意见与讨论焦点

- **Vincent Guittot（sched 维护者）**：为迟到回复道歉（邮件丢失）；没有直接 ack revert，而是提出「加 floor 3/4 保持固定开销」的备选，并指出 `util_est` 累加导致系统利用率虚高是放大因素，表示自己有移除评估用 util_est 的补丁。
- **Usama Arif（作者）**：此前给出 72 核 Grace 实测与 SIS_UTIL 开关对照；今日尚未回应 Vincent。
- 核心分歧：整体 revert（恢复全量搜索、可能增加扫描 CPU 成本） vs 保留 `61ea17a63719` 但给过载判定加 floor 并修 `util_est` 的高估问题。尚无其他维护者（Peter 等）表态。

## 合入评估

*likelihood=medium*。回归证据充分（真实硬件 + 生产负载 + 对照实验），但维护者明确给出一条不 revert 的替代路线（floor + util_est 修正）；最终合入形态取决于社区对扫描成本与延迟的权衡。*blocking_issues*：① Vincent 的 floor/util_est 方案尚未成文评审，revert 是否被接受未定；② 作者未回应替代方向；③ 无第二步 maintainer（Peter）表态。*next_action*：Usama 与 Vincent 对齐是走 revert 还是 floor/util_est 修复；若选择替代方案需补上对比数据与补丁。

## 效果评估

具体数字（均来自邮件正文，属实测）：

- 分钟级 p50 延迟：reference 129ms → 受影响 223ms（+72.9%）。
- 关闭 SIS_UTIL 后 worker 主线程聚合非自愿上下文切换率 71.6k/s → 13.3k/s；重新开启升到 73.7k/s。
- 五分钟关闭窗口：每请求内核 CPU 时间 -10.9%；可用分钟级 p50 样本均值 149ms（试运行前 241ms）。
- 硬件/平台：72 核 NVIDIA Grace arm64 服务器，非对称 LLC capacity 1013-1024。

## 我可以参与的点

- **testing**：在其它非对称平台（big.LITTLE / Intel hybrid / AMD heterogeneous）复现 `61ea17a63719` 的零扫描预算跳过行为；对比「revert」与「floor=3/4 + 去 util_est」两种方案的延迟与扫描 CPU 成本。
- **review**：分析 Vincent 的「给 sched_util governor 保留 util_est、评估系统利用率时移除」补丁对 SIS_UTIL 预算计算的影响，验证 floor 取值 3/4 的边界。
- **discussion**：为「保留 SIS_UTIL 但加 floor」与「整体 revert」的取舍提供更多平台数据点。

## 参考链接

- lore thread（revert 补丁）: https://lore.kernel.org/all/20261113153157.2495664-1-usama.arif@linux.dev/
- Vincent Guittot 回复: https://lore.kernel.org/all/CAKfTPtDVqKyQ491MdUr2RbGmJ9ivofiiX7D7Xd-Sh2F0NLFmRw@mail.gmail.com/
