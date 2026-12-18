# sched_ext: Skip put_prev_task_scx() ENQ_LAST warning under core scheduling

## TL;DR

这是一个面向 **6.18.y stable** 的 sched_ext 回补补丁（`[PATCH 6.18.y]`）：在 core scheduling 下跳过 `put_prev_task_scx()` 的 `ENQ_LAST` 警告（6.18.y-only，提交说明称 mainline v7.2+ 已通过 `d954004205c1` 应用该改动、其余 hunk 依赖 `4c95380701f5`）。今天 Sasha Levin 审核后**未接受，要求发 v2** 修正两点：① `d954004205c1` 首次出现在 **v7.3-rc1 而非 v7.2**；② 补丁注释引用的 `do_pick_task_scx()` 在 6.18 不存在、6.18 的 dispatch 来自 `balance_scx()`，注释应改为贴合 6.18 代码的描述。此外 Sasha 指出 **6.12 有同样的 false warning**（其中含 `b7d9c359e5cf ("sched_ext: Don't warn on core-sched forced idle in put_prev_task_scx()")`），要求同时补一个 6.12.y 版本。类目：stable-only 修复，需等作者发 v2。

## 背景与问题

在 core scheduling（SMT 线程共享核心的调度）下，`put_prev_task_scx()` 对 `ENQ_LAST` 状态可能误报 warning（false warning）：当同类/核心中仍有可运行任务、但 pick 因 core scheduling 约束允许本地可运行任务暂时不被调度（forced idle）时，`put_prev_task_scx()` 不应触发 `ENQ_LAST` 警告。主线上该修复对应的改动通过 commit `d954004205c1 ("sched_ext: Fix rq->core_pick corruption under core scheduling")` 进入（Sasha 更正其首见于 **v7.3-rc1**，而非作者提交说明写的 v7.2）；6.18.y 只回补这一 false warning 相关 hunk，且提交说明称其剩余 hunk 依赖 commit `4c95380701f5`。

6.12 也存在同样的 false warning，因为 6.12 带有 `b7d9c359e5cf ("sched_ext: Don't warn on core-sched forced idle in put_prev_task_scx()")`。本日缓存仅包含 Sasha Levin 对该补丁的回复（引用补丁提交说明与注释内容），补丁正文与提交者姓名未在本日缓存中获取到（msgid 显示来自 `jpiecuch@google.com`）。

## 技术方案

据 Sasha 引用：补丁的目标是在 6.18.y `put_prev_task_scx()` 中跳过 core scheduling 下的 `ENQ_LAST` 警告。作者原注释写：

```
+ * Under core scheduling, a pick dispatches only when nothing is locally
+ * runnable and can legitimately go idle with @p still runnable (see
+ * do_pick_task_scx()).
```

Sasha 指出 `do_pick_task_scx()` 在 6.18 中不存在，6.18 的 dispatch 发生在 `balance_scx()`，该注释描述的是 mainline 而非 6.18 代码树，需要按 6.18 的代码重写。

提交说明原文（Sasha 引用）：

```
This is a 6.18.y-only fix: mainline v7.2+ already applied this change in
d954004205c1, whose remaining hunks depend on commit 4c95380701f5
```

Sasha 更正：`d954004205c1 ("sched_ext: Fix rq->core_pick corruption under core scheduling")` 首次出现在 **v7.3-rc1**，不是 v7.2。

要求的新版本：6.18.y v2 修正上述两点（commit 版本号、注释贴合 6.18 代码/`balance_scx()`），并新增一个 6.12.y 版本（因为 6.12 同样带有该 false warning 相关 commit `b7d9c359e5cf`）。

## 版本演进与当前进展

*current_version: v1（6.18.y 回补，2026-12-14，msgid `<20261214141447.2096622-1-jpiecuch@google.com>`；补丁正文未在本日缓存中获取到）*。

- v1（2026-12-14）：6.18.y-only 回补补丁发出；提交说明称 mainline v7.2+ 已由 `d954004205c1` 应用同改动、剩余 hunk 依赖 `4c95380701f5`；注释引用 `do_pick_task_scx()`。
- **2026-12-15（今天）**：Sasha Levin 回复，未接受并要求 v2：更正 `d954004205c1` 首见于 v7.3-rc1；`do_pick_task_scx()` 在 6.18 不存在、dispatch 在 `balance_scx()`，注释需贴合 6.18；同时要求补 6.12.y 版本（6.12 有同样 false warning 且带 `b7d9c359e5cf`）。无 v2、无作者回复。

## Maintainer 意见与讨论焦点

- **Sasha Levin（stable 维护者）**：今天唯一回复，逐点指出：
  1. 「`d954004205c1 ("sched_ext: Fix rq->core_pick corruption under core scheduling")` first appears in v7.3-rc1, not v7.2.」——提交说明中的版本号事实错误；
  2. 「`do_pick_task_scx()` doesn't exist in 6.18, and dispatch there happens from `balance_scx()`, so this comment describes mainline rather than this tree. Please write one that fits the 6.18 code.」——注释不匹配 6.18 代码；
  3. 「6.12 has the same false warning: it carries `b7d9c359e5cf ("sched_ext: Don't warn on core-sched forced idle in put_prev_task_scx()")` as well. Could you send a v2 for 6.18 with both points fixed, plus a 6.12.y version?」——要求 v2 修正两点并补 6.12.y 版本。
- **作者（jpiecuch@google.com，姓名未在本日缓存中获取到）**：本日无回复。
- **sched_ext 维护者**：本日缓存无其表态。
- **争议与未解决点**：① 提交说明中的版本号错误（v7.2 vs v7.3-rc1）需修正；② 注释需按 6.18 的 `balance_scx()` 实际代码重写；③ 6.12.y 同修复未提供；④ 是否上游存在针对 6.12 的不同回补来源（`b7d9c359e5cf` 已存在于 6.12 却仍有 false warning）需作者核对。无 NAK 式反对，属「修改后可收」的要求。

## 合入评估

*likelihood=medium*。补丁目标明确（消除 core scheduling 下 `put_prev_task_scx()` 的 false `ENQ_LAST` warning），stable 维护者已明确表示接受前提：修正两处提交说明/注释并补 6.12.y 版本，属可执行的修改请求而非方向否定；但在 v2 与 6.12.y 版本提交前不会入队。

*blocking_issues*：① 提交说明的 `d954004205c1` 首见版本需改为 v7.3-rc1（不是 v7.2）；② 注释中的 `do_pick_task_scx()` 在 6.18 不存在，需改为描述 `balance_scx()` 的实际 dispatch 行为；③ 需补充 6.12.y 版本（6.12 携带 `b7d9c359e5cf` 但同样有 false warning）；④ 本日缓存缺补丁正文与提交者姓名，无法核对 6.18 实际代码改动与是否与上游 hunk 一致。*next_action*：作者按 Sasha 要求发 6.18.y v2（修正版本号与注释）并补 6.12.y 版本；Sasha 复核后入队；可附 core scheduling + sched_ext 触发 false warning 的复现/验证结果。

## 效果评估

本日无性能或测试数据（仅 stable review 的文字反馈）。补丁效果预期为消除 core scheduling 下 `put_prev_task_scx()` 的 false `ENQ_LAST` warning（减少日志噪音/误报），无性能数据；作者/提交者若有复现日志未在本日缓存中获取到。

## 我可以参与的点

- **testing**：在 6.18.y（加 v2）与 6.12.y（加回补版本）上，启用 core scheduling + sched_ext BPF 调度器（如 scx_simple/scx_lavd 等）并制造 forced idle 场景（SMT 兄弟上运行不同任务/负载），确认 `put_prev_task_scx()` 的 `ENQ_LAST` warning 不再出现且无新 warning；把 `dmesg`/trace 结果回帖。
- **review**：核对 v2 的注释是否准确反映 6.18 的 `balance_scx()` dispatch 行为与 commit 版本号（v7.3-rc1），并检查 6.18 是否还依赖 `4c95380701f5` 的其它 hunk 范围正确（stable-only 范围是否最小/完整）。
- **testing**：在 6.12.y 上验证 `b7d9c359e5cf` 之后仍有哪条路径产生 false warning，确认 6.12.y 版本针对的是同一根因并提供复现日志。
- **discussion**：如需要，在列表提供 6.18/6.12 的回补差异对照（上游 `d954004205c1` 剩余 hunk 与依赖 `4c95380701f5`），帮助作者把 stable-only 补丁裁剪到最小正确集合。

## 参考链接

- 6.18.y patch（补丁 msgid）: https://lore.kernel.org/all/20261214141447.2096622-1-jpiecuch@google.com/
- Sasha Levin 要求发 v2 的回复: https://lore.kernel.org/all/2026-12-14-1-daily-reply-0015@kernel.org/
- 上游 commit `d954004205c1`（Sasha 引用）: 未获取到 lore 链接
- 6.12 相关 commit `b7d9c359e5cf`（Sasha 引用）: 未获取到 lore 链接
- tip-bot commit / stable backport: 未获取到

---
id: sched-20261215-019
date: '2026-12-15'
subject: "sched_ext: Skip put_prev_task_scx() ENQ_LAST warning under core scheduling"
subsystem: sched
type: fix
status: under_review
severity: low
thread_root_msgid: "<20261214141447.2096622-1-jpiecuch@google.com>"
lore_url: "https://lore.kernel.org/all/20261214141447.2096622-1-jpiecuch@google.com/"
authors: []
maintainers_involved: [Sasha Levin]
current_version: v1
patch_series:
  - version: v1
    msgid: "<20261214141447.2096622-1-jpiecuch@google.com>"
    date: '2026-12-14'
    summary: "6.18.y-only 回补：跳过 put_prev_task_scx() 在 core scheduling forced idle 下的 ENQ_LAST 警告；提交说明称 mainline v7.2+ 已由 d954004205c1 应用、剩余 hunk 依赖 4c95380701f5；注释引用 do_pick_task_scx()"
    review_outcome: "Sasha：d954004205c1 首见于 v7.3-rc1 非 v7.2；do_pick_task_scx() 在 6.18 不存在、dispatch 来自 balance_scx()，注释需按 6.18 重写；6.12 同样有 false warning，要求发 v2 修正两点并补 6.12.y 版本"
upstream_commit: null
fixes_commit: null
merged_branch: null
merge_assessment:
  likelihood: medium
  blocking_issues:
    - "提交说明中 d954004205c1 首见版本应改为 v7.3-rc1（非 v7.2）"
    - "注释引用 do_pick_task_scx() 在 6.18 不存在，需改为描述 balance_scx() 的 dispatch 行为"
    - "需补充 6.12.y 版本（6.12 携带 b7d9c359e5cf 但同样有 false warning）"
    - "本日缓存缺补丁正文与提交者姓名，无法核对 6.18 实际代码改动与上游 hunk 一致性"
  next_action: "作者按 Sasha 要求发 6.18.y v2（修版本号与注释）并补 6.12.y 版本，附 core scheduling + sched_ext 复现/验证结果；Sasha 复核入队"
contribution_opportunities:
  - kind: testing
    description: "6.18.y v2 与 6.12.y 上启用 core scheduling + sched_ext 制造 forced idle，确认 ENQ_LAST warning 消失且无新 warning"
  - kind: review
    description: "核对 v2 注释是否贴合 6.18 balance_scx() 行为、commit 版本号及 stable-only hunk 是否最小完整（4c95380701f5 依赖）"
  - kind: testing
    description: "6.12.y 上验证 b7d9c359e5cf 之后仍产生 false warning 的路径并提供复现日志"
  - kind: discussion
    description: "提供 6.18/6.12 回补差异与上游 d954004205c1 剩余 hunk 对照"
generated_at: "2026-12-15T23:59:00+08:00"
source_email_count: 1
related_articles: []
tags: [sched_ext, core_sched]
---
