# sched: Split preempt-count bookkeeping from raw updates

## TL;DR

Karl Mehltretter 的 RFC v2 大系列（13 补丁）第 03/13 补丁尝试把 preempt-count 的「簿记」与「底层 raw 更新」拆开，以便通过 `CONFIG_HAS_SEPARATE_PREEMPT_RESCHED_BITS` 等条件在需要的配置上单独维护计数语义；Steven Rostedt 当日评审建议改成在不需要时提供空 stub（`irqentry_hardirq_cookie` 与两个 inline helper 在 `!CONFIG_DEBUG_PREEMPT || CONFIG_HAS_SEPARATE_PREEMPT_RESCHED_BITS` 下返回常量），认为这样更易维护。属 RFC 阶段的方向性评审，尚无正式版本收敛。

## 背景与问题

本邮件仅为 Steven Rostedt 对 RFC PATCH v2 03/13 的回复，补丁正文未在当日缓存中，具体触发场景与完整动机未获取到。从回复引用的代码可知，该补丁围绕「是否需要独立 preempt-count 簿记/resched bits」的条件编译展开：在 `CONFIG_DEBUG_PREEMPT` 且硬件/架构不提供独立 reschedule bits（`!CONFIG_HAS_SEPARATE_PREEMPT_RESCHED_BITS`）时，需要通过 `irqentry_hardirq_cookie` 记录计数是否已 apply，并用 `irqentry_hardirq_count_valid()` 检查 `preempt_count >= 0`（此时 `preempt_count()` 不含共享的 reschedule bit，负值表示既有 underflow）；否则这些检查是多余的。

## 技术方案

当日无新版本，进展是 Steven 对实现形态的改进建议：与其在调用点写条件宏，不如让相关类型/helper 在不需要时成为空 stub：

- 在 `CONFIG_DEBUG_PREEMPT && !CONFIG_HAS_SEPARATE_PREEMPT_RESCHED_BITS` 下：`struct irqentry_hardirq_cookie { bool applied; }`；`irqentry_hardirq_count_applied(cookie)` 返回 `cookie.applied`；`irqentry_hardirq_count_valid()` 返回 `preempt_count >= 0` 并附注释说明无独立 resched bits 时负值即既有 underflow。
- 其他配置（`!CONFIG_DEBUG_PREEMPT || CONFIG_HAS_SEPARATE_PREEMPT_RESCHED_BITS`）下：`struct irqentry_hardirq_cookie {}`；两个 helper 直接返回 `true`。

Steven 的原话是「the above would look so much better and be much easier to maintain if you just made stubs when not needed」。未提及被放弃的备选方案。

## 版本演进与当前进展

*current_version: v2（RFC PATCH v2 03/13，2026-10-28，`<20261028033127.82193-4-kmehltretter@gmail.com>`）*。当日无新版本；只有 Steven 对 03/13 的实现形态建议。

## Maintainer 意见与讨论焦点

- **Steven Rostedt**：认可拆分方向，但要求把条件编译组织成「不需要时为 stub」的形式，指出这样代码更干净、更易维护；给出完整 stub 代码建议。
- 无 NAK，也无其他讨论者表态；争议点仅是实现风格，暂无原则性分歧。

## 合入评估

*likelihood=low*。属 13 补丁 RFC 大系列中的单个补丁，当日仅有该补丁的一条风格性评审；系列整体尚未收敛，未见作者回应或新版本。*blocking_issues*：RFC 阶段，作者需按 Steven 建议调整 stub 结构并重发；系列其余 12 个补丁的评审状态未获取到。*next_action*：作者回应 Steven 的建议并更新 RFC 系列，等待 preempt 维护者进一步评审。

## 效果评估

暂无效果数据；属 preempt-count 簿记重构/可维护性改动，邮件中未给出性能或正确性量化数据。

## 我可以参与的点

- **review**：核对 Steven 建议的 stub 版本在 `CONFIG_DEBUG_PREEMPT=y` 且 `CONFIG_HAS_SEPARATE_PREEMPT_RESCHED_BITS=n` 下是否保留原有 `irqentry_hardirq_count_valid()` 的 underflow 检查语义，并确认空 cookie 在所有调用点不会触发未使用变量告警。
- **discussion**：在 RFC 线程中确认该系列与同期 `sched/preempt: Check preempt counts in notrace helpers` 系列的重叠关系，避免重复方案。

## 参考链接

- RFC 系列 cover: https://lore.kernel.org/all/20261028033127.82193-1-kmehltretter@gmail.com/
- 03/13 补丁: https://lore.kernel.org/all/20261028033127.82193-4-kmehltretter@gmail.com/
- Steven Rostedt 评审: https://lore.kernel.org/all/20261124123638.0a4e795f@gandalf.local.home/

---
id: sched-20261125-002
date: '2026-11-25'
subject: "sched: Split preempt-count bookkeeping from raw updates"
subsystem: sched
type: feature
status: rfc
severity: none
thread_root_msgid: "<20261028033127.82193-1-kmehltretter@gmail.com>"
lore_url: "https://lore.kernel.org/all/20261028033127.82193-4-kmehltretter@gmail.com/"
authors: [Karl Mehltretter]
maintainers_involved: [Steven Rostedt]
current_version: v2
patch_series:
  - version: v2
    msgid: "<20261028033127.82193-4-kmehltretter@gmail.com>"
    date: '2026-10-28'
    summary: "拆分 preempt-count 簿记与 raw 更新，按 CONFIG_HAS_SEPARATE_PREEMPT_RESCHED_BITS/DEBUG_PREEMPT 条件编译"
    review_outcome: "Steven Rostedt 建议改为空 stub 形式；暂无其他评审"
upstream_commit: null
fixes_commit: null
merged_branch: null
merge_assessment:
  likelihood: low
  blocking_issues:
    - "RFC 13 补丁大系列整体未收敛，仅 03/13 收到风格性评审"
    - "需按 Steven 建议改为 stub 结构并重发"
  next_action: "作者回应 Steven 建议并更新 RFC 系列，等待 preempt 维护者评审"
contribution_opportunities:
  - kind: review
    description: "核对 stub 版本在 DEBUG_PREEMPT=y 且无独立 resched bits 时是否保留 underflow 检查语义"
  - kind: discussion
    description: "确认与 notrace preempt count 系列的方案重叠关系"
generated_at: "2026-11-25T23:52:00+08:00"
source_email_count: 1
related_articles: []
tags: [preempt]
---
