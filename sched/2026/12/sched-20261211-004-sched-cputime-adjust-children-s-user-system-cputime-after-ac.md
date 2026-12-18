# sched/cputime: Adjust children's user/system cputime after accumulation

## TL;DR

本日缓存仅捕获到作者 Keisuke Nishimura 针对 2026-12-10 补丁发出的一封追补邮件：把 Frederic 加入收件人（理由是其此前在 CPU 时间记账方面的工作），并提到 `get_maintainer.pl` 有时返回不同的收件人集合。原补丁正文、版本、具体实现与评审意见均未在本日缓存中获取到；从 subject 看该补丁拟在累积之后调整子任务的 user/system cputime，但缺少正文证据，合入前景与影响面均**无法判断**（*likelihood=unknown*）。

## 背景与问题

**未获取到**原补丁正文与讨论上下文。唯一可见信息来自追补邮件：作者将 Frederic 加入收件人，并说明原因「given his previous work on CPU time accounting」，同时观察到 `get_maintainer.pl` 有时会返回不同的收件人集合。邮件未说明触发该补丁的具体 bug/场景、复现条件或影响范围；无法从本日缓存确认问题症状或内核版本。按标题字面含义，补丁涉及「children's user/system cputime after accumulation」的调整，但这只是标题层面的推断，无代码/正文佐证。

## 技术方案

本日缓存未包含补丁代码或 cover letter，**技术方案未获取到**。可确认的仅是流程性动作：作者在原补丁发出后追加 To 列表（加入 Frederic），以补齐 CPU 时间记账方向的评审者；`get_maintainer.pl` 收件人集合的不稳定本身是作者提到的流程观察，非技术方案内容。

## 版本演进与当前进展

*current_version: v1（2026-12-10 发出原补丁，msgid `<20261210145232.362843-1-keisuke.nishimura@inria.fr>`，由本日回复的 `in_reply_to` 得知；补丁正文未在缓存中）*。

- 2026-12-10：原补丁发出（未在 2026-12-11 缓存中获取到）。
- **2026-12-11（今天）**：Keisuke Nishimura 发出追补邮件（`<ac9f0b59-d496-41bd-8cc5-e91e4be2e465@inria.fr>`），补 To Frederic 并说明 `get_maintainer.pl` 行为；本日无新版本、无评审意见。

## Maintainer 意见与讨论焦点

本日缓存中无维护者或评审者表态；被加入收件人的 Frederic 尚未回复。无 NAK 信息，也无正面评价。唯一讨论点是作者关于 `get_maintainer.pl` 返回不同收件人集合的流程性观察，不涉及技术分歧。

## 合入评估

*likelihood=unknown*。本日仅有作者补 CC 的一封邮件，原补丁正文、评审反馈、维护者意见均未获取到，无法评估 code 质量、是否已有人 review、是否触及 ABI/用户可见统计语义或需要测试数据。*blocking_issues*：① 原补丁正文与讨论在缓存中缺失，无法核验技术正确性；② 无任何评审/维护者表态；③ 是否有配套测试或数据未获取到。*next_action*：等待原补丁进入拉取窗口或作者发出修订版；需要补看补丁正文与 Frederic/维护者反馈后再判断推进方向。

## 效果评估

**未获取到**任何性能或功能测试数据。邮件未给出 benchmark、复现结果或数字支撑；无法评估对 user/system cputime 统计（如 /proc、getrusage、cgroup cpu.stat 等）的实际影响。

## 我可以参与的点

- **review**：在获取到原补丁后，核对「children's user/system cputime after accumulation」的调整是否与 `thread_group_cputime()` 及 `sum_exec_runtime` 缩放逻辑一致，是否影响 `/proc/pid/stat`、`getrusage()`、cgroup `cpu.stat` 等对外接口的用户态/内核态拆分。
- **testing**：构造多级进程/线程组与 CPU 时间累积场景（含 fork/exec 子进程退出、父进程等待），对比补丁前后 user/system 时间统计以及与 `sum_exec_runtime` 的一致性。
- **discussion**：若 `get_maintainer.pl` 收件人集合不稳定导致漏 CC，可在列表上协助补齐 cputime 方向评审者；目前尚无具体技术问题可回应。

## 参考链接

- 今日追补邮件: https://lore.kernel.org/all/ac9f0b59-d496-41bd-8cc5-e91e4be2e465@inria.fr/
- 原补丁（由 `in_reply_to` 指向，正文未在缓存中）: https://lore.kernel.org/all/20261210145232.362843-1-keisuke.nishimura@inria.fr/
- tip-bot commit / stable backport: 未获取到

---
id: sched-20261211-004
date: '2026-12-11'
subject: "sched/cputime: Adjust children's user/system cputime after accumulation"
subsystem: sched
type: fix
status: under_review
severity: low
thread_root_msgid: "<20261210145232.362843-1-keisuke.nishimura@inria.fr>"
lore_url: "https://lore.kernel.org/all/20261210145232.362843-1-keisuke.nishimura@inria.fr/"
authors: [Keisuke Nishimura]
maintainers_involved: []
current_version: v1
patch_series:
  - version: v1
    msgid: "<20261210145232.362843-1-keisuke.nishimura@inria.fr>"
    date: '2026-12-10'
    summary: "按标题涉及在累积后调整 children 的 user/system cputime；补丁正文未在缓存获取到"
    review_outcome: "本日仅作者补 CC Frederic；无其它评审意见"
upstream_commit: null
fixes_commit: null
merged_branch: null
merge_assessment:
  likelihood: unknown
  blocking_issues:
    - "原补丁正文与讨论不在本日缓存，无法核验"
    - "无任何评审/维护者表态"
    - "无测试数据或复现信息"
  next_action: "等原补丁正文进入拉取窗口或作者修订版，并获取 Frederic/维护者反馈"
contribution_opportunities:
  - kind: review
    description: "核对 children user/system cputime 调整与 thread_group_cputime/sum_exec_runtime 缩放及对外接口一致性"
  - kind: testing
    description: "构造多级进程/线程组与子进程退出累积场景，对比补丁前后 user/system 统计"
  - kind: discussion
    description: "如 get_maintainer.pl 漏 CC，可协助补齐 cputime 方向评审者"
generated_at: "2026-12-11T23:59:00+08:00"
source_email_count: 1
related_articles: []
tags: [cfs]
---
