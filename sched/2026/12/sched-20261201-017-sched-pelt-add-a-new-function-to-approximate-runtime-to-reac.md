# sched/pelt: Add a new function to approximate runtime to reach given util

## TL;DR
Qais Yousef 的 10 补丁系列 v3（`[PATCH v3 03/10]` 为其中第 3 个补丁）在 `sched/pelt` 中新增一个近似达到给定 util 所需 runtime 的函数。今日缓存仅收到作者对评审者（open-hieco.net，姓名未在缓存中获取到）意见的回复：同意把相关变量改名为 `period`、解释 `delta` 是 `accumulate_sum()` 的常规输入、保持字面量以便编译器优化成 `<< 10`（也认可编译器可能识别常量变量）、并接受另一条有效建议。系列仍处于 review 阶段，暂无维护者表态。

## 背景与问题
从补丁标题可知，本补丁在 `sched/pelt` 中新增函数，用于**近似计算达到给定 util 所需的 runtime**。在当前主线 EEVDF/CFS 的 PELT 记账下，util 随 runtime 累积并按半衰期衰减；预测「需要运行多久才能到某 util」可用于调度决策/特性评估。

今日缓存未获取到补丁正文与 cover（仅收到 3/10 的一封作者回复），因此该近似的具体公式、调用者（哪个调度特性使用它）、以及为什么要近似而非精确计算，均未在缓存中获取到。

## 技术方案
补丁正文未在今日缓存中获取到，只能从作者回复中还原几个实现细节：

- 代码中有所提议改名的变量，作者同意 `period` 可能是更好的名字（原名称未获取到）。
- 关于 `delta` 的使用：作者说明 `Delta is the usual input to accumulate_sum().`
- 关于常量写法：作者表示保留了字面量，「so that compiler hopefully would turn this into `<< 10`」，并认可「compiler can still see the variable is constant and do that」（即接受改用常量变量或保留字面量均可由编译器优化）。
- 对评审者的另一条建议（具体内容未获取到），作者回复「Valid suggestion. I'll take it into account.」

系列其余 9 个补丁（含 03/10 之外的改动）均未在今日缓存中获取到。

## 版本演进与当前进展
*current_version: v3（2026-11-26，`<20261126051429.14091-1-qyousef@layalina.io>` 为 cover；patch 03/10 为 `<20261126051429.14091-4-qyousef@layalina.io>`）*。

- 2026-11-26：系列 v3（10 补丁）发出；缓存中未获取到 v1/v2 与系列正文。
- 2026-12-01（今天）：Qais Yousef 回复评审者（`<e64956eb-393e-6fa7-3351-acffa4ee779e@open-hieco.net>`，原文未在缓存中获取到）关于命名、常量写法等的意见，表示同意改名 `period`、接受另一点建议，并解释 `delta` 的来源与字面量 `<< 10` 的考虑。无新版本发出，无维护者回复。

## Maintainer 意见与讨论焦点
- **评审者**（open-hieco.net；邮件原文与姓名未在当日缓存中获取到）：对 patch 03/10 提出若干命名/实现细节建议（从作者回应可见至少包括变量名、常量写法、以及另一点未具名建议）。
- **Qais Yousef（作者）**：接受改名 `period` 与另一点建议；解释 `delta` 是 `accumulate_sum()` 的常规输入；倾向保留字面量以让编译器生成 `<< 10`，并认可编译器也可识别常量变量；「Valid suggestion. I'll take it into account.」
- 当日缓存无 sched 维护者（如 Vincent Guittot/Peter Zijlstra）表态；无 NAK。争议点未获取到（评审原文缺失）。

## 合入评估
*likelihood=unknown*。仅从当日缓存无法判断该 10 补丁系列的状态：无维护者表态、cover 与补丁正文均未获取到，当前收到的是作者对一条评审意见的回复（属常规迭代）。*blocking_issues*：① 当日缓存缺 cover、补丁正文与评审原文，无法评估方案正确性与接口设计；② 缺维护者 review；③ 作者尚需按评审意见更新下一版本。*next_action*：作者发下一版本落实命名与实现调整；等待 sched/pelt 维护者（Vincent/Peter）评审。

## 效果评估
暂无效果数据。当日缓存仅有作者对评审意见的文字回复，未给出任何性能或准确性数据；新函数的近似误差、开销与测试结果均未获取到。

## 我可以参与的点
- **review**：获取完整 v3 系列（cover 与 10 个补丁）后审阅新函数在 PELT 乘性衰减模型下「近似达到给定 util 的 runtime」的推导与边界（util 0/1024、period 长度、常量 `<< 10` 精度），以及调用者使用近似值的容错性。
- **testing**：在 `sched/pelt` 单测/自测或 sched_debug 上对比近似值与实际达成给定 util 所需 runtime 的误差，覆盖不同利用率/负载类型。
- **discussion**：在列表确认该函数的预期用户（哪个调度特性）与是否应同时提供精确计算/文档说明。

## 参考链接
- v3 cover（由 References 指向）: https://lore.kernel.org/all/20261126051429.14091-1-qyousef@layalina.io/
- v3 patch 03/10（由 References 指向）: https://lore.kernel.org/all/20261126051429.14091-4-qyousef@layalina.io/
- 评审邮件（由 In-Reply-To 指向）: https://lore.kernel.org/all/e64956eb-393e-6fa7-3351-acffa4ee779e@open-hieco.net/
- 作者今日回复: https://lore.kernel.org/all/aw4V75fQc1qAHb7s@aerith/
- tip-bot commit: 未获取到
- stable backport: 未获取到

---
id: sched-20261201-017
date: '2026-12-01'
subject: "sched/pelt: Add a new function to approximate runtime to reach given util"
subsystem: sched
type: feature
status: under_review
severity: none
thread_root_msgid: "<20261126051429.14091-1-qyousef@layalina.io>"
lore_url: "https://lore.kernel.org/all/20261126051429.14091-4-qyousef@layalina.io/"
authors: [Qais Yousef]
maintainers_involved: []
current_version: v3
patch_series:
  - version: v3
    msgid: "<20261126051429.14091-4-qyousef@layalina.io>"
    date: '2026-11-26'
    summary: "10 补丁系列的 patch 03/10：sched/pelt 新增近似达到给定 util 所需 runtime 的函数；正文未在缓存中获取到"
    review_outcome: "12-01 作者回复评审者：同意改名 period、接受另一建议，解释 delta 与字面量 << 10；未有新版"
upstream_commit: null
fixes_commit: null
merged_branch: null
merge_assessment:
  likelihood: unknown
  blocking_issues:
    - "当日缓存缺 cover、补丁正文与评审原文，方案细节无法评估"
    - "缺 sched/pelt 维护者 review"
    - "需按评审意见更新下一版本"
  next_action: "作者落实命名与实现调整并发新版本；等待 Vincent/Peter 评审"
contribution_opportunities:
  - kind: review
    description: "获取完整 v3 系列后审阅近似函数在 PELT 衰减模型下的推导、边界与精度"
  - kind: testing
    description: "对比近似值与实际达到给定 util 所需 runtime 的误差，覆盖不同利用率/负载类型"
  - kind: discussion
    description: "确认该函数的预期调用者与是否需要精确计算/文档说明"
generated_at: "2026-12-01T23:59:00+08:00"
source_email_count: 1
related_articles: []
tags: [cfs, eevdf]
---
