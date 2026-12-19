---
id: sched-20261218-013
date: 2026-12-18
subject: 'sched/eevdf: Add min slice check when selecting CPU'
subsystem: sched
type: feature
status: under_review
severity: none
thread_root_msgid: <20261211141119.1442608-8-vincent.guittot@linaro.org>
lore_url: https://lore.kernel.org/all/20261217153818.762639-2-soolaugust@gmail.com/
authors:
- Vincent Guittot
maintainers_involved: []
current_version: v4
patch_series:
- version: v4
  msgid: <20261211141119.1442608-8-vincent.guittot@linaro.org>
  date: 2026-12-11
  summary: 20 补丁 v4 中的 07/20：min slice 检查并入选核路径 + ASYM 排名常量
  review_outcome: 12-17/12-18 连续讨论：nohz mask 否决、ASYM 排名语义确认、select_idle_capacity 注释待修
upstream_commit: null
fixes_commit: null
merged_branch: null
merge_assessment:
  likelihood: medium
  blocking_issues:
  - 注释修复待进下一版
  - 系列整体（push 机制、KCSAN 等）仍在评审
  next_action: 修注释后继续 v4 收敛或发 v5
contribution_opportunities:
- kind: review
  description: 量化 busy-fits-with-idle-sibling vs misfit idle core 两种排名的放置收益（SMT+asym
    机器）
- kind: discussion
  description: 跟进 nohz idle mask LLC 拆分 proposal 与本系列的交互
generated_at: '2026-12-19T15:30:00'
source_email_count: 4
related_articles:
- sched-20261217-017
tags:
- eevdf
- cfs
title: 'sched/eevdf: Add min slice check when selecting CPU'
layout: article
---

## TL;DR

本文为增量更新，完整脉络见下。

- <a class="article-ref" href="/lkm/2026/09/21/sched-20260921-001-improving-latency-of-short-slice-tasks.html">sched-20260921-001</a> 至 <a class="article-ref" href="/lkm/2026/11/25/sched-20261125-016-improving-latency-of-short-slice-tasks.html">sched-20261125-016</a>：Vincent Guittot 的「Improving latency of short slice tasks」系列 v1（8 补丁）→ v3/v4（20 补丁），min slice 选 CPU 并入 `select_idle_capacity()`/`select_idle_cpu()`，逐步吸收正 lag 衰减、per-CPU min_slice 缓存、fair push 与 feec() OPP cost 改造；Tim Chen/Kayra Cizmeci/Chen Yu/Elif 等持续 review。
- <a class="article-ref" href="/lkm/2026/12/17/sched-20261217-017-sched-eevdf-add-min-slice-check-when-selecting-cpu.html">sched-20261217-017</a>：v4 patch 07/20 线程的两条讨论——Li kunyu 建议加 nohz idle mask 查找被 Vincent 否决（`nohz.idle_cpus_mask` 访问昂贵且不实时）；zhidao su 指出 ASYM 排名常量在 v4 rebase 后 busy CPU 的 core bias（-6）压过其 idle SMT sibling（-3），与注释「idle core 优先于 busy core」矛盾。
- <a class="article-ref" href="/lkm/2026/12/18/sched-20261218-013-sched-eevdf-add-min-slice-check-when-selecting-cpu.html">sched-20261218-013</a>（今天）：**Vincent Guittot 给出 idle CPU 选核的完整排序规则**，确认 zhidao su 指出的排名顺序正确（busy CPU with idle siblings 的确排在所有 idle core（含 misfit）之前）；**zhidao su 进一步指出 `select_idle_capacity()` 的注释与该排序相反**（`is_core_idle()` 只查 sibling，busy CPU + idle sibling 得 `preferred_core=true`，-2 被 core bias 拉到 -6 超过 -5/-4 的 misfit idle core 档）；**Vincent 确认将修注释**（"yes, I will fix the comment"）。Li kunyu 表示将先消化 RFC 系列再考虑贡献。

## 背景与问题

短 slice 任务在 `select_idle_cpu()` 选 CPU 时缺乏 min slice 检查——EEVDF 下短 slice 任务对延迟敏感，若被放到「忙碌但容量够」的 CPU 上会排队；系列在选核路径加入按 min slice 的判定与 ASYM（容量不对称）排序常量。v4 rebase 引入的 `ASYM_IDLE_CORE_BIAS` 使排名语义与注释脱节：注释声称「idle core 总是优先于（部分）busy core」，但常量表里 busy-but-fits 的 CPU（-6）实际排在 misfit 的 idle core（-4、-5）之前。这是 v4 评审中 zhidao su（小米）连续第二天追进的问题。

## 技术方案

当日讨论收敛出的完整排序（Vincent 原文，core case）：

1. Fully idle core that fully fits
2. Busy CPU that fully fits with other CPUs of the core idle（单 CPU 模式、无同核其它 CPU 占用导致的容量折损）
3. Fully idle core that doesn't fit uclamp
4. Fully idle core that doesn't fit at all

「All idle thread cases come after all idle core cases including misfit cores which come after Busy CPUs with other CPUs of the core idle.」——即带 idle sibling 的 busy CPU 优先于一切 idle core（含 misfit core）。zhidao su 确认这与 enum 一致（`ASYM_BUSY_FITS=-6`、`ASYM_IDLE_UCLAMP_MISFIT=-5`、`ASYM_IDLE_COMPLETE_MISFIT=-4`），但 `select_idle_capacity()` 的注释（"This ensures that an idle core is always given priority over (partially) busy core."）描述的是相反语义——`is_core_idle()` 只检查 siblings，busy CPU 带 idle sibling 时 `preferred_core` 为 true，其 -2 档加上 bias 后变 -6 反而超过 misfit idle core 的 -5/-4。结论：代码行为是有意设计（排名正确），注释过时，Vincent 将修注释。

## 版本演进与当前进展

*current_version: v4（20 补丁系列在审；当日讨论不改代码，仅确认注释修复）*

- 12-18：Vincent 两条回复确认排序语义；zhidao su 指出注释不一致；Vincent 承诺修注释。无新版本。

## Maintainer 意见与讨论焦点

- **Vincent Guittot**（作者）：给出完整排序规则；确认修 `select_idle_capacity()` 注释。此前的关键裁决（nohz mask 否决）维持。
- **zhidao su**：确认 enum 与排序一致，指出注释矛盾——12-17 提出的问题在 12-18 得到正面确认（排名本身正确、注释错误）。
- **Li kunyu**：表示将先消化 RFC 系列、再看能否贡献或基于其继续。
- 未解决：无代码分歧；misfit idle core 排在 busy-fits CPU 之后是否为最优放置本身未被质疑（属设计决定）。

## 合入评估

*likelihood=medium*。系列（v4，20 补丁）总体评审活跃但当日仅注释级收敛；此前 v4 尚有 push 机制（08/20）与衰减假设等未收口点。*blocking_issues*：注释修复待进下一版；系列整体（含 08/20 push 机制、KCSAN 等）仍在评审中。*next_action*：Vincent 修注释后继续 v4 收敛或发 v5。*status=under_review*。

## 效果评估

暂无当日新数据。此前的相关数据见 <a class="article-ref" href="/lkm/2026/12/17/sched-20261217-017-sched-eevdf-add-min-slice-check-when-selecting-cpu.html">sched-20261217-017</a>（Elif 的 cyclictest p99.9 回退分析、Chen Yu 192 核 hackbench 无差异等）。

## 我可以参与的点

- kind: review — Li kunyu 已表态想基于该系列贡献；07/20 的「busy-fits-with-idle-sibling 优先于 misfit idle core」的放置收益尚未见量化数据（SMT+asym 容量机器上对比两种排名），是可补充的实验点。
- kind: discussion — nohz idle mask 的 LLC 拆分 proposal（K Prateek Nayak）若落地，Li kunyu 建议的「LLC 内 idle 查找」可重新评估；可跟进该 proposal 与本系列的交互。

## 参考链接

- 07/20 v4 patch: https://lore.kernel.org/all/20261217153818.762639-2-soolaugust@gmail.com/
- Vincent 的排序说明: https://lore.kernel.org/all/CAKfTPtDTTvTr7Z=mesXO8fSYG1O-DHbEPTBNGw1o8qRCqT-ddg@mail.gmail.com/
- zhidao su 的注释矛盾: https://lore.kernel.org/all/20261218123337.1812695-2-soolaugust@gmail.com/
- Vincent 确认修注释: https://lore.kernel.org/all/CAKfTPtAayVEUXGjTJ4bHjm3JNpjjkEO8U=jLjFsk7=XJqxeQUw@mail.gmail.com/
- 相关旧文: <a class="article-ref" href="/lkm/2026/12/17/sched-20261217-017-sched-eevdf-add-min-slice-check-when-selecting-cpu.html">sched-20261217-017</a>
- tip-bot commit: 未获取到
