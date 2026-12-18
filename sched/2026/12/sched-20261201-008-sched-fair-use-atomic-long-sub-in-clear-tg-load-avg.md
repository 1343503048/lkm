# sched/fair: Use atomic_long_sub() in clear_tg_load_avg()

## TL;DR
Li kunyu 发出单补丁 `sched/fair: Use atomic_long_sub() in clear_tg_load_avg()`，但今日面对评审回复时作者直接表态「Right, thanks for the review. I'll drop this patch.」，**该补丁被作者放弃**。评审邮件正文与补丁正文均未在当日缓存中获取到，无法确定具体反对点；从补丁标题看属于 `clear_tg_load_avg()` 中原子记账操作的对称性/清理类改动。

## 背景与问题
从邮件标题可知，补丁针对 `sched/fair.c` 的 `clear_tg_load_avg()`，拟使用 `atomic_long_sub()`。今日缓存仅有作者的放弃声明：

- 作者 Li kunyu 于 2026-11-30 发出原始补丁（msgid `<20261130083500.5131-1-likunyu@open-hieco.net>`，补丁正文未在当日缓存中获取到）。
- 某评审者回复（msgid `<20261130120350.GM2668804@noisy.programming.kicks-ass.net>`，正文未在当日缓存中获取到）。
- 作者今日回复：「Hi, Right, thanks for the review. I'll drop this patch.」

原始补丁要修的具体问题、复现条件与评审理由均未在当日缓存中获取到，无法进一步还原。

## 技术方案
未获取到补丁正文；仅能确认补丁名为 `sched/fair: Use atomic_long_sub() in clear_tg_load_avg()`，作用点为 `clear_tg_load_avg()` 的原子长整型记账操作。由于作者已放弃该补丁，且评审正文未在缓存中，没有可评估的技术方案细节或备选方案记录。

## 版本演进与当前进展
*current_version: v1（2026-11-30，`<20261130083500.5131-1-likunyu@open-hieco.net>`）*。

- 2026-11-30：Li kunyu 发出单补丁 v1（正文未在缓存中获取到）。
- 2026-12-01（今天）：评审者回复（`<20261130120350.GM2668804@noisy.programming.kicks-ass.net>`，正文未在缓存中获取到）；作者回复同意评审意见并决定 drop 该补丁（`<763c3d96-2b6b-190a-ad8b-48b4351efcc7@open-hieco.net>`）。今日无 v2。

## Maintainer 意见与讨论焦点
- **评审者**（email 未在缓存中获取到姓名）：给出了评审意见（原文未获取到）；从作者回复「Right, thanks for the review. I'll drop this patch.」可知评审意见足以让作者撤回补丁。
- **Li kunyu（作者）**：接受评审意见并主动放弃该补丁。
- 无后续分歧记录；具体争议点未获取到。

## 合入评估
*likelihood=low*。作者已明确 drop 补丁，且未见替代版本或后续 patch；在作者重新提出并经列表确认前不会合入。*blocking_issues*：① 补丁已被作者放弃；② 评审意见原文与补丁正文未在缓存中获取到，无法判断是方向错误还是实现问题。*next_action*：作者说明放弃原因或重新提交符合评审意见的新版本（若问题仍存在）；否则该系列结束。

## 效果评估
暂无效果数据。补丁已被放弃，缓存中无性能数据、无测试结果。

## 我可以参与的点
- **discussion**：在列表中询问/整理该补丁被放弃的具体评审点，确认 `clear_tg_load_avg()` 的原子操作是否确实存在不对称问题或只是风格改动。
- **review**：若作者重新提交，核对 `clear_tg_load_avg()` 中 `atomic_long_add()/atomic_long_sub()` 的配对、并发路径与下溢边界。

## 参考链接
- 原始补丁（由 References 指向）: https://lore.kernel.org/all/20261130083500.5131-1-likunyu@open-hieco.net/
- 评审邮件（由 In-Reply-To 指向）: https://lore.kernel.org/all/20261130120350.GM2668804@noisy.programming.kicks-ass.net/
- 作者今日回复（drop 补丁）: https://lore.kernel.org/all/763c3d96-2b6b-190a-ad8b-48b4351efcc7@open-hieco.net/
- tip-bot commit: 未获取到
- stable backport: 未获取到

---
id: sched-20261201-008
date: '2026-12-01'
subject: "sched/fair: Use atomic_long_sub() in clear_tg_load_avg()"
subsystem: sched
type: fix
status: stalled
severity: low
thread_root_msgid: "<20261130083500.5131-1-likunyu@open-hieco.net>"
lore_url: "https://lore.kernel.org/all/20261130083500.5131-1-likunyu@open-hieco.net/"
authors: [Li kunyu]
maintainers_involved: []
current_version: v1
patch_series:
  - version: v1
    msgid: "<20261130083500.5131-1-likunyu@open-hieco.net>"
    date: '2026-11-30'
    summary: "补丁标题为使 clear_tg_load_avg() 使用 atomic_long_sub()；正文未在缓存中获取到"
    review_outcome: "评审后作者回复 I'll drop this patch；放弃补丁，无 v2"
upstream_commit: null
fixes_commit: null
merged_branch: null
merge_assessment:
  likelihood: low
  blocking_issues:
    - "作者已放弃该补丁"
    - "评审意见原文与补丁正文未在缓存中获取到"
  next_action: "作者说明放弃原因或按评审意见重新提交；否则系列结束"
contribution_opportunities:
  - kind: discussion
    description: "询问并整理补丁被放弃的具体评审点，确认 clear_tg_load_avg 原子操作是否有实际问题"
  - kind: review
    description: "若重新提交，核对 atomic_long_add/sub 配对、并发路径与下溢边界"
generated_at: "2026-12-01T23:59:00+08:00"
source_email_count: 1
related_articles: []
tags: [cfs]
---
