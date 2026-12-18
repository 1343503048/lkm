# sched/preempt: Check preempt counts in notrace helpers

## TL;DR

Karl Mehltretter 的 3 补丁系列之 3/3 在 notrace 的 preempt-count helper 路径上增加计数检查，并（从评审意见可推断）在 branch profiling/追踪插桩上做了较大范围的排除；当日收到两位评审：Steven Rostedt 认为 branch profiling 面向生产代码而非 debug 代码，建议干脆让 `BRANCH_PROFILING` 依赖 `!DEBUG_PREEMPT`，Hongyan Xia 则认为 `!CONFIG_PREEMPTION` 分支的 hunk 不必要、整份 core.c 的排除范围过大，建议在 `DEBUG_LOCKS_WARN_ON()` 里改用 `unlikely_notrace()`，其余 LGTM。补丁处于评审中，需要按意见重做。

## 背景与问题

补丁正文未在当日缓存中，无法获取完整 commit message 与复现条件；从两封回复可还原其动机与争点：该补丁试图检查 notrace helper 中的 preempt count（并引入新宏替换 `__preempt_count_{inc/dec}()` 的旧用法），同时为避免 branch profiling（`CONFIG_BRANCH_PROFILE_NONE` 之外的 branch profiling 统计）对 core 路径插桩造成影响/递归，对整个 `kernel/sched/core.c` 做了大幅分支剖析排除。Steven 指出 branch profiling 的统计目标是生产代码，而 `DEBUG_PREEMPT` 下的 debug 路径并不需要统计，因此补丁出现这类组合问题是设计上的错配。

## 技术方案

当日无新版本，只有评审意见与替代建议：

- **Steven Rostedt 的建议**：与其在补丁里处理「branch profiling 与 debug preempt 路径」的冲突，不如让 `BRANCH_PROFILING` 直接依赖 `!DEBUG_PREEMPT`，这样上述问题根本不会出现。
- **Hongyan Xia 的意见**：① 一处注释/nit 称自己读补丁前无法解析「bounds checks」；② 在 `!CONFIG_PREEMPTION` 下本来就没有检查，该 hunk 可以不必要（为对称性保留也无妨）；③ 若保留改动，可以用补丁的新宏替换 `__preempt_count_{inc/dec}()`，因为它们已经没有用户；④ 对整个 core.c 的排除范围过大，branch profiling 使用者不会关心 `DEBUG_LOCKS_WARN_ON()` 里的分支统计，建议在该宏里全局改用 `unlikely_notrace()`；⑤ 其余部分 LGTM。
- 补丁正文可见片段还涉及新宏与 `__preempt_count_inc/dec` 的替换关系，但具体 diff 未获取到。

## 版本演进与当前进展

*current_version: v1（2026-11-16 发出，3/3，`<446e2bd042ce071da52ea80f577fe43c1b3dc031.1794814699.git.kmehltretter@gmail.com>`）*。当日收到 Steven Rostedt 与 Hongyan Xia 两位评审意见，无新版本。

## Maintainer 意见与讨论焦点

- **Steven Rostedt**：指出 branch profiling 只应面向生产代码，不该统计 debug 代码；主张把 `BRANCH_PROFILING` 依赖改为 `!DEBUG_PREEMPT`，从根源避免该冲突，而不是在补丁里打补丁。
- **Hongyan Xia**：认可主体（「The rest LGTM」），但要求精简 `!CONFIG_PREEMPTION` 的冗余 hunk、缩小 core.c 的排除范围（建议 `unlikely_notrace()` 全局用于 `DEBUG_LOCKS_WARN_ON()`），并提示新宏可替代已无用户的 `__preempt_count_{inc,dec}()`。
- 无 NAK；分歧是实现路径——直接改 `BRANCH_PROFILING` 依赖（Steven）vs 局部 `unlikely_notrace()`/缩小排除（Hongyan）。

## 合入评估

*likelihood=low*。补丁触及 preempt-count 与 branch profiling 的交叉配置，两位评审都要求改结构（Steven 主张改 Kconfig 依赖，Hongyan 主张缩小 core.c 排除范围），当前版本不会直接合入；且与作者同期 13 补丁 RFC 系列（`sched: Split preempt-count bookkeeping from raw updates`）存在方案关联。*blocking_issues*：① branch profiling 与 DEBUG_PREEMPT 的冲突处理方式未定；② core.c 大规模排除被指过度，需改用 `unlikely_notrace()` 或调整宏；③ `!CONFIG_PREEMPTION` 冗余 hunk 待清理。*next_action*：作者按 Steven/Hongyan 意见重构并重发，明确是否采纳 `BRANCH_PROFILING` 依赖改动。

## 效果评估

暂无性能或正确性量化数据；邮件中未给出测试结果。修复目标为了让 `DEBUG_PREEMPT` 与 branch profiling 共存时 preempt count 检查仍正确且不污染分支统计。

## 我可以参与的点

- **review**：核对 `DEBUG_LOCKS_WARN_ON()` 全局改 `unlikely_notrace()` 是否会与 `CONFIG_BRANCH_PROFILING` 的统计预期/其他调用者冲突，并确认 `__preempt_count_{inc,dec}()` 是否确实已无用户。
- **testing**：在 `CONFIG_DEBUG_PREEMPT=y` + `CONFIG_BRANCH_PROFILING=y`（以及 `!CONFIG_PREEMPTION`）配置下编译并跑调度压力测试，验证 preempt count 检查不触发误报、branch profiling 构建无递归/告警。
- **discussion**：在列表上推动 Steven 的「`BRANCH_PROFILING` 依赖 `!DEBUG_PREEMPT`」方案与 Hongyan 的局部方案取舍。

## 参考链接

- 系列 cover: https://lore.kernel.org/all/cover.1794814699.git.kmehltretter@gmail.com/
- 3/3 补丁: https://lore.kernel.org/all/446e2bd042ce071da52ea80f577fe43c1b3dc031.1794814699.git.kmehltretter@gmail.com/
- Steven Rostedt 评审: https://lore.kernel.org/all/20261124110837.731d1d2e@gandalf.local.home/
- Hongyan Xia 评审: https://lore.kernel.org/all/c9b1e3a8-bb25-4808-bcf0-f2d5ba72a58f@transsion.com/

---
id: sched-20261125-003
date: '2026-11-25'
subject: "sched/preempt: Check preempt counts in notrace helpers"
subsystem: sched
type: fix
status: under_review
severity: low
thread_root_msgid: "<cover.1794814699.git.kmehltretter@gmail.com>"
lore_url: "https://lore.kernel.org/all/446e2bd042ce071da52ea80f577fe43c1b3dc031.1794814699.git.kmehltretter@gmail.com/"
authors: [Karl Mehltretter]
maintainers_involved: [Steven Rostedt]
current_version: v1
patch_series:
  - version: v1
    msgid: "<446e2bd042ce071da52ea80f577fe43c1b3dc031.1794814699.git.kmehltretter@gmail.com>"
    date: '2026-11-16'
    summary: "在 notrace preempt-count helper 中检查计数，并大范围排除 core.c 的 branch profiling"
    review_outcome: "Steven 建议 BRANCH_PROFILING 依赖 !DEBUG_PREEMPT；Hongyan 建议缩小排除范围并改用 unlikely_notrace"
upstream_commit: null
fixes_commit: null
merged_branch: null
merge_assessment:
  likelihood: low
  blocking_issues:
    - "branch profiling 与 DEBUG_PREEMPT 冲突的处理方式未定（改 Kconfig 依赖 vs 局部 unlikely_notrace）"
    - "整份 core.c 的 branch profiling 排除被指过度"
    - "!CONFIG_PREEMPTION 下存在冗余 hunk"
  next_action: "作者按 Steven/Hongyan 意见重构并重发"
contribution_opportunities:
  - kind: review
    description: "核对 DEBUG_LOCKS_WARN_ON 改 unlikely_notrace 的影响及旧宏是否已无用户"
  - kind: testing
    description: "DEBUG_PREEMPT + BRANCH_PROFILING 配置编译并跑调度压力测试"
  - kind: discussion
    description: "推动 BRANCH_PROFILING 依赖改动与局部方案的取舍"
generated_at: "2026-11-25T23:54:00+08:00"
source_email_count: 2
related_articles: []
tags: [preempt]
---
