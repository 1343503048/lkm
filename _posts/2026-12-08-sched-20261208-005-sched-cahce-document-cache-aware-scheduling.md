---
id: sched-20261208-005
date: '2026-12-08'
subject: 'sched/cahce: Document cache aware scheduling'
subsystem: sched
type: feature
status: under_review
severity: none
thread_root_msgid: <cover.1796676117.git.tim.c.chen@linux.intel.com>
lore_url: https://lore.kernel.org/all/cover.1796676117.git.tim.c.chen@linux.intel.com/
authors:
- Tim Chen
maintainers_involved: []
current_version: v2
patch_series:
- version: v1
  msgid: <cover.1794507151.git.tim.c.chen@linux.intel.com>
  date: '2026-11-13'
  summary: 新增 sched-cache.rst 文档 + 修正 can_migrate_llc() 决策矩阵注释；12-02 review 后承诺 rebase
    与改文
  review_outcome: Shrikanth Hegde 提 index 顺序/命名/45%-60% 解释/debugfs status 建议；Tim 逐条回复
- version: v2
  msgid: <cover.1796676117.git.tim.c.chen@linux.intel.com>
  date: '2026-12-08'
  summary: 按 Shrikanth 反馈更新文档（fits_llc_nr、54% 迟滞示例），新增非 fair 当前任务的 active load balancing
    说明；决策矩阵改 45% 列并打 stable（v7.2.y/v7.3.y）
  review_outcome: 本日无新 review；debugfs status 仍未纳入（follow-up）
upstream_commit: null
fixes_commit: 23b2b5ccc45ce
merged_branch: null
merge_assessment:
  likelihood: medium
  blocking_issues:
  - v2 尚无 doc/sched 维护者最终 ack
  - reviewer 坚持的 debugfs status 状态项仍未纳入（作者称 follow-up）
  - index.rst 条目位置待 doc 维护者定夺
  next_action: doc/sched 维护者审阅并收取文档与注释修正；debugfs status 另开代码 follow-up
contribution_opportunities:
- kind: review
  description: 对照实现核对 fits_llc_nr 公式、45%/54%/60% 迟滞示例、debugfs 项描述及非 fair 类 active
    load balancing 说明
- kind: testing
  description: 在启用 CONFIG_SCHED_CACHE 的平台验证 llc_balancing 可调项与 enabled/实际状态差异并回帖数据
- kind: new_patch
  description: 实现只读 status debugfs 项以报告三种不聚合原因，作为后续代码补丁
- kind: discussion
  description: 就 status 应放全局还是 per-LLC/per-process 目录表态
generated_at: '2026-12-08T23:59:00+08:00'
source_email_count: 3
related_articles:
- sched-20261113-007
- sched-20261202-004
tags:
- cfs
- load_balance
- numa_balancing
- topology
title: 'sched/cahce: Document cache aware scheduling'
layout: article
---

## TL;DR

本文为增量更新，完整脉络见下。

- <a class="article-ref" href="/lkm/2026/11/13/sched-20261113-007-sched-cahce-document-cache-aware-scheduling.html">sched-20261113-007</a>：Tim Chen（Intel）发两补丁系列——为 cache aware scheduling（`CONFIG_SCHED_CACHE`）补文档（新增 `Documentation/scheduler/sched-cache.rst`，与 `sched-energy.rst` 同风格），并修正 `can_migrate_llc()` 上方注释里的迁移决策矩阵（若干单元格与默认阈值下函数实际计算结果不符，改用 45% 而非 40% 体现 `imb_pct` 迟滞）；注释修复为纯注释改动、打 stable。cover 标题原文有拼写笔误 "cahce"。
- <a class="article-ref" href="/lkm/2026/12/02/sched-20261202-004-documentation-scheduler-add-cache-aware-scheduling-documenta.html">sched-20261202-004</a>：Shrikanth Hegde 对 patch 1/2 文档提 nits（index.rst 条目应放末尾？`fits_llc_nr` 命名与「capacity 是 1024 倍数而这里是线程数」的表述、补解释 45%→60% 字段、并建议加 `status` debugfs 项以说明 `llc_balancing` 何时因硬件限制实际失效）。Tim 逐条回复：index 位置刻意放在 topology 相关文档之后（不坚持，Jon 可决定）；将 rebase 到 v7.4-rc1 并改用 `fits_llc_nr(nr_running_avg * SMT_threads, scale * llc_cpus)`、把限制描述为线程数（running threads < 80% LLC CPUs）；补 45%→54%(→60%) 解释；删除 PowerPC 段落（随 cacheinfo 通用化而弃用）；debugfs status 属代码改动，留作本系列之后的 follow-up。Shrikanth 回复接受 index 放当前或末尾均可，并坚持用户需要状态提示。
- <a class="article-ref" href="/lkm/2026/12/08/sched-20261208-005-sched-cahce-document-cache-aware-scheduling.html">sched-20261208-005</a>（今天）：**Tim Chen 发出 v2（2 补丁，cover 仍为笔误的 `sched/cahce: Document cache aware scheduling`，并由 Chen Yu co-developed）**。`v1->v2` 明确两条：① 按 Shrikanth 反馈更新 `sched_cache.rst`（采用 `fits_llc_nr(nr_running_avg * SMT_threads, scale * llc_cpus)`、补充 45%×1.2=54% 迟滞示例等）；② **新增「当前任务不是 fair 类时 active load balancing 如何处理」的说明**。patch 1 新增 `Documentation/scheduler/sched-cache.rst`（565 行）并在 `Documentation/scheduler/index.rst` 加一条目（+566）；patch 2 修正 `can_migrate_llc()` 上方示例表（改用 45% 列，纠正 40%→60% 禁止、50%→30% 允许、60%→40% 允许等单元格），纯注释改动，带 `Fixes: 23b2b5ccc45ce` 与 `Cc: stable # v7.2.y v7.3.y`。v2 cover 未提及 debugfs `status` 项，仍属未纳入的 follow-up；本日无新 review。

## 背景与问题

（承接 <a class="article-ref" href="/lkm/2026/11/13/sched-20261113-007-sched-cahce-document-cache-aware-scheduling.html">sched-20261113-007</a> / <a class="article-ref" href="/lkm/2026/12/02/sched-20261202-004-documentation-scheduler-add-cache-aware-scheduling-documenta.html">sched-20261202-004</a>）`CONFIG_SCHED_CACHE`（cache aware scheduling）此前缺少官方文档。系列为它补充与 `sched-energy.rst` 同风格的操作原理说明、debugfs 调参项与调优指导。同时 `kernel/sched/fair.c` 里 `can_migrate_llc()` 上方的迁移决策矩阵注释中多个单元格与默认阈值下函数实际计算不一致，需修正。

12-02 的 review 聚焦文档 patch 1：Shrikanth Hegde 指出 `index.rst` 新增条目位置、`fits_llc_nr` 命名及 capacity/线程数语义、决策矩阵缺少 45%→60% 的解释，以及 `llc_balancing/enabled` 与实际生效状态可能不一致、建议加状态提示；Tim 逐条回复并承诺在 v2 修订。今天 v2 落地这些修订，并新增 active load balancing 中非 fair 当前任务的说明；Tim 在 12-02 归为 follow-up 的 `status` debugfs 仍未随 v2 提交。

## 技术方案

（承接 <a class="article-ref" href="/lkm/2026/12/02/sched-20261202-004-documentation-scheduler-add-cache-aware-scheduling-documenta.html">sched-20261202-004</a> / 本次 v2，3 files +573/−7）

- patch 1 **`Documentation/scheduler: Add cache aware scheduling documentation`**：新增 `Documentation/scheduler/sched-cache.rst`（565 行），说明 cache aware scheduling（`CONFIG_SCHED_CACHE`）如何在每 cache group 跟踪 LLC occupancy、如何选择与撤回 preferred LLC、负载均衡如何偏向 preferred LLC、以及哪些安全阀让通用负载均衡接管；描述 `/sys/kernel/debug/sched/llc_balancing/` 下的 debugfs 可调项并给出调优指导；迁移决策表由 `can_migrate_llc()`、`fits_llc_capacity()`、`util_greater()` 的逻辑推导。v2 按 Shrikanth 反馈改为 `fits_llc_nr(nr_running_avg * SMT_threads, scale * llc_cpus)` 并补充 45%→54%→60%（`45% * 1.2 = 54%`）的 `imb_pct` 迟滞解释；`index.rst` 仍把 `sched-cache` 放在 `sched-energy` 之后；新增对「`cur` 不是 fair 类时 active load balancing 如何处理」的说明。带 `Co-developed-by: Chen Yu`、`Signed-off-by: Chen Yu`、`Signed-off-by: Tim Chen`。
- patch 2 **`sched/cache: Fix decision matrix comment above can_migrate_llc()`**：修正 `kernel/sched/fair.c` 注释里的两张决策表并改 45% 替代 40%；重算每个单元格后，修正的错误包括「40%→60% toward preferred LLC is forbidden」「50%→30% out of preferred LLC is allowed」「60%→40% out is allowed」等；改动为 `+7/−7` 纯注释，带 `Fixes: 23b2b5ccc45ce ("sched/cache: Introduce helper functions to enforce LLC migration policy")`、`Cc: stable@vger.kernel.org # v7.2.y v7.3.y`、`Co-developed-by: Chen Yu`、`Signed-off-by: Chen Yu`、`Signed-off-by: Tim Chen`。
- 未纳入本 v2 的内容：Shrikanth 坚持的 `status` debugfs 状态项（Tim 在 12-02 归为后续代码改动）；v2 文档仍保留一段说明「当前 PowerPC 有自己的 cacheinfo 实现，不填充通用 cacheinfo 时 LLC size 为 0」——这与 12-02 回复中「删除 PowerPC 相关段落」的承诺是否完全对应，需结合全文判断（本日缓存仅见 v2 邮件正文，未见 review 追问）。

## 版本演进与当前进展

*current_version: v2（2026-12-08，`<cover.1796676117.git.tim.c.chen@linux.intel.com>`，2 补丁）*。

- v1（2026-11-13，`<cover.1794507151.git.tim.c.chen@linux.intel.com>`，2 补丁）：首发，当日无 review（<a class="article-ref" href="/lkm/2026/11/13/sched-20261113-007-sched-cahce-document-cache-aware-scheduling.html">sched-20261113-007</a>）。
- 2026-12-02：Shrikanth Hegde 给出文档 review nits，Tim Chen 逐条回复并承诺 rebase/改文；Shrikanth 再确认 index 位置不强求、状态提示可后续加（<a class="article-ref" href="/lkm/2026/12/02/sched-20261202-004-documentation-scheduler-add-cache-aware-scheduling-documenta.html">sched-20261202-004</a>）。
- **2026-12-08（今天）**：v2 发出（2 补丁）：文档按反馈更新并新增非 fair 当前任务的 active load balancing 说明；决策矩阵注释修正为 45% 列并打 stable（v7.2.y/v7.3.y）。本日无新 review、无主 maintainer ack。

## Maintainer 意见与讨论焦点

- **Shrikanth Hegde（IBM，reviewer）**：12-02 提出 index 顺序、`fits_llc_nr` 语义、45%→60% 解释与 `status` debugfs 状态提示；v2 文档已按前几项修订（`fits_llc_nr` 公式、54% 示例等），但 `status` 项未出现在 v2 封面/diff 中。本日缓存未见其新回复。
- **Tim Chen（作者）**：12-02 逐条回应并区分三种不聚合原因（无跨 LLC 的 sched domain partition、`llc_bytes == 0`、SMT/LLC 大小与 per-process `nr_running_avg`）；把 debugfs `status` 定性为需代码改动的 follow-up；今天发出 v2 落地文档修订与注释修正。
- **Jonathan Corbet（Documentation 维护者）**：两日缓存均未见回复；`index.rst` 条目位置仍待 doc 维护者决定。
- 本日无 NAK；未决点主要是 `status` debugfs 是否作为后续代码补丁尽快跟进，以及 v2 文档/注释的最终 ack。

## 合入评估

*likelihood=medium*。纯文档 + 注释修正、风险极低，v2 已吸收 Shrikanth 的文档意见并修正决策矩阵全部错误单元格，同时给注释修复打上 stable；但 v2 尚未获 doc/sched 维护者最终 ack，reviewer 坚持的 debugfs `status` 状态项仍被推为 follow-up。*blocking_issues*：① v2 尚无 maintainer/doc 维护者 ack；② `llc_balancing/enabled` 与实际生效状态不一致的 `status` 项仍未纳入（作者称 follow-up、Shrikanth 认为用户需要）；③ `index.rst` 位置待 Jonathan Corbet 定夺。*next_action*：Jonathan Corbet 与 sched 维护者审阅并收取 v1/v2 文档与注释修正；若需要 `status`，由作者另开代码 follow-up。

## 效果评估

无性能数据（纯文档与注释修正）。v2 变更统计：`kernel/sched/fair.c` 14 行注释修正（+7/−7）、`Documentation/scheduler/sched-cache.rst` 565 行 + `index.rst` +1；本日无量测内容。

## 我可以参与的点

- **review**：对照 `CONFIG_SCHED_CACHE` 实现核对 v2 文档中 `fits_llc_nr()` 公式、45%/54%/60% 迟滞示例、`aggr_tolerance` 等 debugfs 项描述及新增的非 fair 类 active load balancing 说明是否与代码一致。
- **testing**：按文档调优指导在启用 `CONFIG_SCHED_CACHE` 的 x86/非 x86 平台验证 `llc_balancing/` 可调项行为，特别确认 `enabled` 与实际生效状态不一致的场景并回帖数据，以支撑后续 `status` 接口设计。
- **new_patch**：若维护者同意，实现 12-02 讨论中的只读 `status` debugfs 项（全局或 per-LLC/per-process 分层报告三种不聚合原因）作为本系列之后的 follow-up。
- **discussion**：就 `status` 应放在全局还是 per-task/per-LLC 目录表态，帮助作者与 Shrikanth 收敛后续接口。

## 参考链接

- v2 cover（今天）: https://lore.kernel.org/all/cover.1796676117.git.tim.c.chen@linux.intel.com/
- v2 patch 1/2: https://lore.kernel.org/all/bcd2da486949ec57e96389516e8563063f90ed0d.1796676117.git.tim.c.chen@linux.intel.com/
- v2 patch 2/2: https://lore.kernel.org/all/13ac1c68e6772cd6d1805a0f9722a3f1edbe0980.1796676117.git.tim.c.chen@linux.intel.com/
- v1 cover: https://lore.kernel.org/all/cover.1794507151.git.tim.c.chen@linux.intel.com/
- v1 review 线程（Shrikanth）: https://lore.kernel.org/all/7dd698a5-cbf6-446c-91ce-f026b46a6e18@linux.ibm.com/
- Tim Chen 回复 Shrikanth: https://lore.kernel.org/all/3aae2e10d163775fa43490757cae20ee14e509e3.camel@linux.intel.com/
- stable backport: 未获取到
