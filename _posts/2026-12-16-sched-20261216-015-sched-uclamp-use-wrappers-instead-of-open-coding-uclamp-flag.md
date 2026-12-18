---
id: sched-20261216-015
date: '2026-12-16'
subject: 'sched/uclamp: Use wrappers instead of open coding UCLAMP_FLAG_IDLE'
subsystem: sched
type: feature
status: under_review
severity: none
thread_root_msgid: <20261213084820.388080-1-qyousef@layalina.io>
lore_url: https://lore.kernel.org/all/20261213084820.388080-1-qyousef@layalina.io/
authors:
- Qais Yousef
maintainers_involved:
- Vincent Guittot
current_version: v11
patch_series:
- version: v11
  msgid: <20261213084820.388080-2-qyousef@layalina.io>
  date: '2026-12-13'
  summary: 3 补丁系列 patch 1/3：用 uclamp_rq_is_idle/set_idle/clear_idle wrapper 替换对 UCLAMP_FLAG_IDLE
    的直接操作
  review_outcome: patch 1/3 获 Kayra/Vincent/Christian 三个 Reviewed-by；Li kunyu 在 Hygon
    7447v 上 Tested-by；Qais 致谢
upstream_commit: null
fixes_commit: null
merged_branch: null
merge_assessment:
  likelihood: high
  blocking_issues:
  - 同系列 patches 2/3、3/3 未在本日缓存，整套状态未确认
  next_action: 等待同系列其余补丁 review/整合并由 sched 维护者收取
contribution_opportunities:
- kind: testing
  description: 在 arm64/x86 大小核、CONFIG_UCLAMP_TASK 与 cgroup uclamp 场景回归测试
- kind: review
  description: 核对 wrapper 实现与所有 UCLAMP_FLAG_IDLE 访问点替换完整性
- kind: discussion
  description: 跟进 patches 2/3、3/3 的评审进展
generated_at: '2026-12-16T23:59:00+08:00'
source_email_count: 1
related_articles: []
tags:
- uclamp
title: 'sched/uclamp: Use wrappers instead of open coding UCLAMP_FLAG_IDLE'
layout: article
---

## TL;DR
Qais Yousef 的 [PATCH v11 1/3] 用已有的 `uclamp_rq_is_idle()` 与新增的 set/clear wrapper 替换对 `rq->uclamp_flags` 中 `UCLAMP_FLAG_IDLE` 的直接位操作，属可读性清理、无行为变化。patch 1/3 已带 Kayra Cizmeci、Vincent Guittot、Christian Loehle 三个 Reviewed-by；本日 Li kunyu 在 Hygon 7447v（384 logical cores）上测试通过并给 Tested-by，Qais 回复致谢。

## 背景与问题
uclamp 代码中已经存在 `uclamp_rq_is_idle()`，但多处仍直接 open-code 对 `rq->uclamp_flags & UCLAMP_FLAG_IDLE` 的检查与置位/清零，重复且可读性差。patch 1/3 将该标志的访问统一收口到 wrapper 中，为后续补丁（2/3、3/3）做准备。

## 技术方案
在 `kernel/sched/sched.h` 新增/配套 wrapper：使用 `uclamp_rq_is_idle(rq)` 查询，新增 `uclamp_rq_set_idle(rq)` 与 `uclamp_rq_clear_idle(rq)` 负责置位/清零 `UCLAMP_FLAG_IDLE`；在 `kernel/sched/core.c` 中替换以下 open coding：
- `uclamp_idle_value()`：`rq->uclamp_flags |= UCLAMP_FLAG_IDLE` → `uclamp_rq_set_idle(rq)`；
- `uclamp_idle_reset()`：`!(rq->uclamp_flags & UCLAMP_FLAG_IDLE)` → `!uclamp_rq_is_idle(rq)`；
- `uclamp_rq_inc()`、`uclamp_rq_reinc_id()`：检查并清除标志改为 `uclamp_rq_is_idle()` + `uclamp_rq_clear_idle()`；
- `init_uclamp_rq()`：初始化改为 `uclamp_rq_set_idle(rq)`。
改动规模：`kernel/sched/core.c` 14 行修改、`kernel/sched/sched.h` +10/−7（约 +17/−7）。无逻辑变化。

## 版本演进与当前进展
*current_version: v11（2026-12-13，<20261213084820.388080-2-qyousef@layalina.io>）*。

- v11 系列 3 补丁，patch 1/3 已带 Kayra Cizmeci、Vincent Guittot、Christian Loehle 的 Reviewed-by。
- 2026-12-16（今天）：Li kunyu 在 Hygon 7447v CPU（Model 7，384 logical cores）测试通过并给 Tested-by；Qais Yousef 回复 "Thanks for testing."。同系列 2/3、3/3 未在本日缓存。

## Maintainer 意见与讨论焦点
- **Vincent Guittot（sched 维护者）**：在 patch 正文给出 Reviewed-by。
- **Kayra Cizmeci、Christian Loehle**：给出 Reviewed-by。
- **Li kunyu**：本日给 `Tested-by: Li kunyu <likunyu@open-hieco.net>`，报告在 Hygon 7447v（384 logical cores）上一切符合预期。
- 无反对意见；讨论仅是测试致谢，无技术争议。

## 合入评估
*likelihood=high*。纯可读性重构、无行为变化，patch 1/3 有 3 个 Reviewed-by 与第三方测试，风险极低。*blocking_issues*：系列 2/3、3/3 未在本日缓存，无法确认整套状态；需维护者收取。*next_action*：等待同系列其余补丁 review/整合并由 sched 维护者收取。

## 效果评估
纯重构，无性能数据。测试结果：Li kunyu 在 Hygon 7447v CPU（Model 7，384 logical cores）上应用 patch 1/3 后功能符合预期。

## 我可以参与的点
- **testing**：在其它架构（arm64/x86 大小核）、开启/关闭 CONFIG_UCLAMP_TASK 以及 cgroup uclamp 场景下回归测试。
- **review**：核对 wrapper 命名/内联属性与所有 `UCLAMP_FLAG_IDLE` 访问点是否已完全替换。
- **discussion**：跟进同系列 patches 2/3、3/3 的评审与最终合入。

## 参考链接
- patch 1/3: https://lore.kernel.org/all/20261213084820.388080-2-qyousef@layalina.io/
- Li kunyu Tested-by: https://lore.kernel.org/all/6ff464a2-e7b7-4e2c-8063-ab893c59969c@open-hieco.net/
- Qais Yousef 今日回复: https://lore.kernel.org/all/ayHwV2UFWQWGsalP@aerith/
