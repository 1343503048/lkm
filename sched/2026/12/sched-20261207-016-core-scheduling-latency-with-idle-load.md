# core scheduling latency with idle load

## TL;DR

Thorsten Leemhuis（regressions 跟踪）向 Prateek、Mihail 追问「core scheduling latency with idle load」这个回归是否曾被合入或以其他方式修复，注意到一些针对 culprit 中 bug 的改动看起来并不相同；Peter Zijlstra 随后明确回答「It has not; Prateek, can you write a proper Changelog to go with it?」——即修复尚未应用，需要 Prateek 补写正式 changelog。今日缓存只有这两封短回复，未包含原始回归报告、culprit commit、补丁正文或复现条件，无法确认触发内核版本/硬件/负载细节；可见状态是修复自 2026-06 起长期搁置且缺少 changelog，合入可能性低。

## 背景与问题

（本日缓存仅有以下信息，原始报告细节未获取到）该讨论是一个名为「core scheduling latency with idle load」的回归线程。由引用链可见，线程最早的消息为 `<20260605105513.354837583@infradead.org>` 与 `<20260605124052.227463677@infradead.org>`（2026-06-05 前后），随后还有 `<avt_mdiPQ5gwAisa@lima-fedora>` 与 `<add0d6ee-c28d-4274-b8d1-58638abac47a@amd.com>` 等消息。Thorsten 负责跟踪 regression，他指出看到了针对该回归 culprit 中 bug 的若干改动，但从快速查看来看这些改动与当前修复「look different」，因此询问是否曾应用或已用其他方式解决。

由于 2026-12-07 缓存不包含该线程的原始报告与 culprit commit 内容，以下信息未获取到：具体触发条件（core scheduling 配置、SMT/负载类型、idle load 场景）、症状与延迟数字、首次报告的内核版本、`Fixes:` 指向的 commit、原始修复补丁的 msgid 与 diff。可确定的是该问题涉及 core scheduling 在 idle load 下的延迟回归，且修复与 culprit 相关。

## 技术方案

本日邮件未包含修复的技术方案或补丁正文，无法描述其实现细节、关键设计取舍或被放弃的备选方案（未获取到）。从 Peter 的回复可知：

- 当前存在一份待修的改动（Peter 说「can you write a proper Changelog to go with it?」，表明有对应修复需要补 changelog），但邮件未附其内容或 msgid；
- 该修复至今未被应用（Peter 明确回答「It has not」）；
- 线程中其他针对 culprit 中 bug 的改动与该修复不同，是否已覆盖或解决该回归未在邮件中说明。

## 版本演进与当前进展

*current_version: null（今日缓存未获取到补丁版本与 msgid）*。

- 2026-06-05：线程早期消息（`<20260605105513.354837583@infradead.org>` 等，内容未在今日缓存中）。
- 后续：`<add0d6ee-c28d-4274-b8d1-58638abac47a@amd.com>`（被今日 Thorsten 回复的消息）等讨论（内容未获取到）。
- **2026-12-07（今天）**：Thorsten Leemhuis 追问 Prateek/Mihail 是否已应用或另法解决，并指出相关 culprit bug 的改动看起来不同；Peter Zijlstra 回答「It has not; Prateek, can you write a proper Changelog to go with it?」。无新版本或合入动作。

## Maintainer 意见与讨论焦点

- **Peter Zijlstra（sched 维护者）**：明确表示修复「It has not」被应用，并要求 Prateek 补写 proper Changelog 才能继续推进；表明维护者愿意处理，但当前缺少规范的提交说明。
- **Thorsten Leemhuis（regressions 跟踪）**：负责跟进回归状态，询问 Prateek、Mihail 是否已应用或已被其他方式解决，并提示有改动触及 culprit bug 但看起来不同，需要澄清关系。
- **Prateek、Mihail（被询问者）**：本日缓存未见回复。
- 无正式 NAK；主要未决：修复未应用、缺 changelog；且需确认其他针对 culprit 的改动是否部分/完全不同地解决了回归。

## 合入评估

*likelihood=low*。修复自 2026-06 起未应用，今日维护者再次确认「It has not」，并要求 Prateek 先写 proper Changelog；当前缓存缺修复 diff、原始回归数据与 culprit 细节，且其他改动是否已解决该回归不明。*blocking_issues*：① 缺少 proper Changelog（Peter 明确要求）；② 修复尚未应用，且未见其在近期 sched 分支中排队；③ 需确认 thread 中针对 culprit bug 的其他改动与该修复的关系/是否覆盖回归。*next_action*：Prateek 按 Peter 要求写出正式 Changelog 并重新提交/推进修复；Thorsten 跟踪回归状态，确认其他改动是否解决；维护者 review 后再决定是否收取。

## 效果评估

暂无效果数据（今日缓存未包含回归的延迟/性能数字、复现结果或修复测试）。从标题与讨论可知属于 core scheduling 在 idle load 下的延迟回归，但具体数值未获取到。

## 我可以参与的点

- **discussion**：在列表上帮助确认针对 culprit bug 的近期改动（如 core scheduling / forced idle 相关修复）是否已覆盖该回归，向 Thorsten 提供当前主线状态与相关 commit 的对应关系。
- **testing**：在 SMT + core scheduling + idle load 场景下复现该回归，补充延迟/调度统计并验证候选修复（需要先获取原始复现条件与 patch，当前缓存未提供）。
- **review**：若 Prateek 补出 proper Changelog 与修复补丁，核对修复是否真正处理 culprit 根因而非绕路，并检查对 core scheduling forced idle/idle load 路径的副作用。

## 参考链接

- 线程根（2026-06-05，被引用消息）: https://lore.kernel.org/all/20260605105513.354837583@infradead.org/
- 线程早期消息（被引用）: https://lore.kernel.org/all/20260605124052.227463677@infradead.org/
- Thorsten Leemhuis 回复（今天）: https://lore.kernel.org/all/741c53b8-b0bf-4d5f-9cbf-3a94fd5b6abe@leemhuis.info/
- Peter Zijlstra 回复（今天）: https://lore.kernel.org/all/20261207144704.GR2668564@noisy.programming.kicks-ass.net/
- 被 Thorsten 回复的消息: https://lore.kernel.org/all/add0d6ee-c28d-4274-b8d1-58638abac47a@amd.com/
- 修复补丁 msgid / tip-bot commit / stable backport: 未获取到

---
id: sched-20261207-016
date: '2026-12-07'
subject: "core scheduling latency with idle load"
subsystem: sched
type: regression
status: stalled
severity: medium
thread_root_msgid: "<20260605105513.354837583@infradead.org>"
lore_url: "https://lore.kernel.org/all/20260605105513.354837583@infradead.org/"
authors: []
maintainers_involved: [Peter Zijlstra]
current_version: null
patch_series: []
upstream_commit: null
fixes_commit: null
merged_branch: null
merge_assessment:
  likelihood: low
  blocking_issues:
    - "修复尚未应用，Peter 要求 Prateek 补写 proper Changelog"
    - "今日缓存缺原始回归数据、culprit 细节与修复补丁"
    - "需确认针对 culprit bug 的其他改动与当前修复的关系/是否已覆盖回归"
  next_action: "Prateek 写出正式 Changelog 并推进修复；Thorsten 跟踪回归状态，维护者 review 后决定收取"
contribution_opportunities:
  - kind: discussion
    description: "核对近期针对 core scheduling culprit bug 的改动是否已覆盖该 idle load 回归并回复 Thorsten"
  - kind: testing
    description: "在 SMT + core scheduling + idle load 场景复现并补延迟/调度数据（需先获取原始条件与 patch）"
  - kind: review
    description: "若补出 Changelog 与 patch，审查修复是否处理根因及对 forced idle/idle load 路径的副作用"
generated_at: "2026-12-07T23:59:00+08:00"
source_email_count: 2
related_articles: []
tags: [core_sched, regression]
---
