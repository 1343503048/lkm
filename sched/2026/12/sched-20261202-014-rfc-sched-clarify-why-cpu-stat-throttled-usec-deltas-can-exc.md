# sched: clarify why cpu.stat throttled_usec deltas can exceed elapsed time

## TL;DR

Artur Onysko 发 RFC 文档澄清请求：cgroup v2 `cpu.stat` 导出的 `throttled_usec` 来自 `cfs_b->throttled_time`，CFS unthrottle 路径按 per-CPU CFS runqueue 累加各自流逝的节流时间，重叠的节流区间会叠加到同一 group 计数器；例如两个 rq 在同一 10ms 区间内各累计 10ms，计数器可前进 20ms。他请求 CFS bandwidth / cgroup v2 文档明确说明这是「累计 per-runqueue throttle 时间」并给一个小例子，避免读者把 `delta(throttled_usec) / elapsed` 当作应 ≤1 的比率。不提议改动记账逻辑，仅补文档。

## 背景与问题

`cgroup v2 cpu.stat` 的 `throttled_usec` 由 `cfs_b->throttled_time` 导出。CFS unthrottle 路径从各个 per-CPU CFS runqueue 累加流逝时间，同一 cgroup 内不同 CPU rq 的节流区间可以重叠，重叠部分会重复累计到同一个 group counter。因此即使实际经过的 wall-clock 时间为 10ms，两个 rq 各自累计 10ms 后 `throttled_usec` 的 delta 可为 20ms；读者按 `delta / elapsed` 计算会得到大于 1 的结果，这与文档未说明该统计口径有关。

作者引用源码位置：`kernel/sched/fair.c` 的 `L7240-L7248`、`kernel/sched/core.c` 的 `L10404-L10423`，以及现有文档 `docs.kernel.org/scheduler/sched-bwc.html#statistics`。他明确这是 source-derived arithmetic（基于源码推导的算术），仍需一个 delegated multi-CPU runtime measurement 实测验证；并注明源码审阅与 RFC 草稿由 Codex 协助。

## 技术方案

不修改内核记账实现，只提议文档澄清：

- 在 CFS bandwidth / cgroup v2 文档中明确说明 `throttled_usec` 是**累计 run-queue throttle 时间**（cumulative run-queue throttle time），而非被节流的 wall-clock union 时间；
- 给出一个小例子（如两个 rq 在同一 10ms 区间各自累计 10ms → counter delta 可为 20ms），使现有单位可被正确使用；
- 指出 `delta(throttled_usec) / elapsed time` 应预期可出现大于 1 的值。

具体补丁尚未发出，RFC 邮件未附 diff。

## 版本演进与当前进展

*v1（RFC，2026-12-02，`<CACarHMschY0GvUcJOrgUfTd0H_A-nuZ-Mf-1516vLSzkSpmcVQ@mail.gmail.com>`，仅邮件提议，无 patch）*。当日发出，尚无任何回复或文档修改。

## Maintainer 意见与讨论焦点

本日缓存无维护者或社区成员回复。潜在 review 焦点：该统计口径是否确实被 cgroup v2 ABI 视为「累计 per-rq 时间」而不可改（作者也明言不提议改 accounting）；文档补充应放在 `sched-bwc.rst` 还是 cgroup v2 文档；是否需要同时说明 `nr_throttled`/`throttled_usec` 的精确语义与重叠场景。

## 合入评估

*likelihood=unknown*。纯文档澄清、不涉及行为改动，若口径确认无误则风险极低，容易接受；但目前仅为 RFC 邮件、无 diff、无维护者表态，且作者明言例子是源码推导、尚缺实测验证。*blocking_issues*：① 缺 delegated multi-CPU 实测验证该示例；② 无 diff 与维护者 review；③ 需确认文档位置与措辞（避免承诺 ABI 之外的语义）。*next_action*：作者补实测、按反馈发出文档 patch；cgroup/sched 维护者确认统计口径后收取。

## 效果评估

无性能数据。RFC 给出基于源码的算术示例（两个 rq 在同一 10ms 区间各累计 10ms → counter 前进 20ms），但作者明确称「A delegated multi-CPU runtime measurement is still needed」，尚无实测数据。

## 我可以参与的点

- **testing**：在 multi-CPU 机器上创建一个被节流且跨多 rq 运行的 cgroup（delegated），采集 `cpu.stat` 的 `throttled_usec` 与外部耗时，验证 `delta > elapsed` 的场景并回帖数据，补上作者缺失的实测证据。
- **review**：核对 `update_curr()`/`unthrottle_cfs_rq()` 路径中 `cfs_b->throttled_time` 的累加与锁保护，确认文档措辞（per-rq 累计、区间可重叠）准确。
- **discussion**：建议文档 patch 的具体落点与示例格式，推动 cgroup/sched 维护者确认统计口径。

## 参考链接

- RFC 邮件: https://lore.kernel.org/all/CACarHMschY0GvUcJOrgUfTd0H_A-nuZ-Mf-1516vLSzkSpmcVQ@mail.gmail.com/

---
id: sched-20261202-014
date: '2026-12-02'
subject: "sched: clarify why cpu.stat throttled_usec deltas can exceed elapsed time"
subsystem: sched
type: discussion
status: rfc
severity: low
thread_root_msgid: "<CACarHMschY0GvUcJOrgUfTd0H_A-nuZ-Mf-1516vLSzkSpmcVQ@mail.gmail.com>"
lore_url: "https://lore.kernel.org/all/CACarHMschY0GvUcJOrgUfTd0H_A-nuZ-Mf-1516vLSzkSpmcVQ@mail.gmail.com/"
authors: [Artur Onysko]
maintainers_involved: []
current_version: v1
patch_series:
  - version: v1
    msgid: "<CACarHMschY0GvUcJOrgUfTd0H_A-nuZ-Mf-1516vLSzkSpmcVQ@mail.gmail.com>"
    date: '2026-12-02'
    summary: "RFC：文档说明 throttled_usec 为累计 per-rq throttle 时间并给重叠示例，不改 accounting"
    review_outcome: "刚发出，暂无回复"
upstream_commit: null
fixes_commit: null
merged_branch: null
merge_assessment:
  likelihood: unknown
  blocking_issues:
    - "缺 delegated multi-CPU 实测验证示例"
    - "无 diff 与维护者 review"
    - "需确认文档落点与统计口径措辞"
  next_action: "作者补实测并发文档 patch；cgroup/sched 维护者确认口径后收取"
contribution_opportunities:
  - kind: testing
    description: "在多 CPU delegated cgroup 上采集 throttled_usec delta 与 elapsed，验证 delta>elapsed 并回帖数据"
  - kind: review
    description: "核对 cfs_b->throttled_time 累加路径并校验文档措辞"
  - kind: discussion
    description: "建议文档 patch 落点与示例格式，推动维护者确认口径"
generated_at: "2026-12-02T23:59:00+08:00"
source_email_count: 1
related_articles: []
tags: [cgroup, cfs]
---
