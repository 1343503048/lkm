---
id: sched-20261202-004
date: '2026-12-02'
subject: 'Documentation/scheduler: Add cache aware scheduling documentation'
subsystem: sched
type: feature
status: under_review
severity: none
thread_root_msgid: <cover.1794507151.git.tim.c.chen@linux.intel.com>
lore_url: https://lore.kernel.org/all/cover.1794507151.git.tim.c.chen@linux.intel.com/
authors:
- Tim Chen
maintainers_involved: []
current_version: v1
patch_series:
- version: v1
  msgid: <cover.1794507151.git.tim.c.chen@linux.intel.com>
  date: '2026-11-13'
  summary: 新增 sched-cache.rst 文档 + 修正 can_migrate_llc() 决策矩阵注释；今日 review 后承诺 rebase
    与改文
  review_outcome: Shrikanth Hegde 提 index 顺序/命名/45%-60% 解释/debugfs status 建议；Tim 逐条回复
upstream_commit: null
fixes_commit: null
merged_branch: null
merge_assessment:
  likelihood: medium
  blocking_issues:
  - v2 未发出（需 rebase 改 fits_llc_nr、补解释、删 PowerPC 段）
  - debugfs status 是随本系列还是 follow-up 未决
  - 尚无 doc/sched 维护者最终 ack
  next_action: Tim 发 v2 文档改动；Jon 与 sched 维护者收取；debugfs status 另开 follow-up
contribution_opportunities:
- kind: review
  description: 对照实现核对 rebase 后 fits_llc_nr 公式与 45%/60% 迟滞示例、debugfs 项描述
- kind: testing
  description: 在启用 CONFIG_SCHED_CACHE 的平台验证 llc_balancing 可调项与 enabled/实际状态差异
- kind: discussion
  description: 就 debugfs status 应放全局还是 per-task/per-LLC 目录表态
generated_at: '2026-12-02T23:59:00+08:00'
source_email_count: 3
related_articles:
- sched-20261113-007
tags:
- cfs
- load_balance
- numa_balancing
- topology
title: 'Documentation/scheduler: Add cache aware scheduling documentation'
layout: article
---

## TL;DR

本文为增量更新，完整脉络见下。

- <a class="article-ref" href="/lkm/2026/11/13/sched-20261113-007-sched-cahce-document-cache-aware-scheduling.html">sched-20261113-007</a>：Tim Chen（Intel）发两补丁系列——为 cache aware scheduling（`CONFIG_SCHED_CACHE`）补文档（新增 `Documentation/scheduler/sched-cache.rst`，与 `sched-energy.rst` 同风格），并修正 `can_migrate_llc()` 上方注释里的迁移决策矩阵（若干单元格与默认阈值下函数实际计算结果不符，改用 45% 而非 40% 体现 `imb_pct` 迟滞）；注释修复为纯注释改动、打 stable。cover 标题原文有拼写笔误 "cahce"。
- sched-20261202（今天）：Shrikanth Hegde 对 patch 1/2 文档提 nits（index.rst 条目应放末尾？`fits_llc_nr` 命名与「capacity 是 1024 倍数而这里是线程数」的表述、补解释 45%→60% 字段、并建议加 `status` debugfs 项以说明 `llc_balancing` 何时因硬件限制实际失效）。Tim 逐条回复：index 位置刻意放在 topology 相关文档之后（不坚持，Jon 可决定）；将 rebase 到 v7.4-rc1 并改用 `fits_llc_nr(nr_running_avg * SMT_threads, scale * llc_cpus)`、把限制描述为线程数（running threads < 80% LLC CPUs）；补 45%→54%(→60%) 解释；删除 PowerPC 段落（随 cacheinfo 通用化而弃用）；debugfs status 属代码改动，留作本系列之后的 follow-up。Shrikanth 回复接受 index 放当前或末尾均可，并坚持用户需要状态提示。

## 背景与问题

（承接 <a class="article-ref" href="/lkm/2026/11/13/sched-20261113-007-sched-cahce-document-cache-aware-scheduling.html">sched-20261113-007</a>）`CONFIG_SCHED_CACHE`（cache aware scheduling）此前缺少官方文档。系列为它补充与 `sched-energy.rst` 同风格的操作原理说明、debugfs 调参项与调优指导。同时 `kernel/sched/fair.c` 里 `can_migrate_llc()` 上方的迁移决策矩阵注释中多个单元格与默认阈值下函数实际计算不一致，需修正。

本日增量集中在对文档 patch 1 的 review：Shrikanth Hegde 指出 `index.rst` 新增条目位置未按字母排序、`fits_llc_nr` 已重命名且 capacity 与「CPU 数量」语义易混、决策矩阵 N 单元格缺少 45%→60% 的解释，以及用户从 `llc_balancing/enabled` 读到的只是期望值而非实际生效状态，建议文档/接口给出状态提示。

## 技术方案

（承接 <a class="article-ref" href="/lkm/2026/11/13/sched-20261113-007-sched-cahce-document-cache-aware-scheduling.html">sched-20261113-007</a>）

- patch 1 `Documentation/scheduler: Add cache aware scheduling documentation`：新增 `Documentation/scheduler/sched-cache.rst`（554 行），解释调度器工作原理、描述 debugfs 可调项并给出调优指导，`index.rst` 加一条目。
- patch 2 `sched/cache: Fix decision matrix comment above can_migrate_llc()`：修正示例表格，改 45% 替代 40% 以同时体现 `imb_pct` 迟滞；纯注释改动，打 stable 使注释与 v7.2.y / v7.3.y 代码一致。

本日 review 后的拟修改（Tim 回复承诺）：

- 文档基于 v7.4-rc1 编写，将 rebase 并把 `fits_capacity()` 示例改为 `fits_llc_nr(nr_running_avg * SMT_threads, scale * llc_cpus)`，把限制描述为线程数（「running threads 必须保持低于 LLC CPUs 的 80%」）而非 capacity 余量。
- 在决策矩阵补一条说明：「A task also cannot move from a 45% LLC into its preferred LLC that becomes 60% busy, because 60% is more than 20% above 45% (45% * 1.2 = 54%).」
- 删除 PowerPC 相关段落，仅保留通用陈述（Shrikanth 的 cacheinfo 通用化系列会修掉该问题，避免文档过时）。
- 关于 debugfs `status` 项：Tim 区分三种不聚合原因——（1）无 sched domain partition 跨多个 LLC，属全局状态，目前只在 `sched_verbose` 的 dmesg 报告，`enabled` 返回的是用户请求而非实际值，可在 `llc_balancing/` 加只读文件；（2）`llc_bytes == 0`，属 per-LLC domain，适合放 per-domain debugfs 目录，Shrikanth 的 cacheinfo 系列可移除该主因；（3）SMT/LLC 大小限制，取决于每进程 `nr_running_avg` 与 `aggr_tolerance`，需 per-process 状态，全局文件无法报告。Tim 认为这是代码改动，希望留作本系列之后的 follow-up；Shrikanth 认为全局状态部分「somewhat covered」，如需要可后加，但坚持用户会看到 `enabled` 而误以为生效。

## 版本演进与当前进展

*current_version: v1（2026-11-13，`<cover.1794507151.git.tim.c.chen@linux.intel.com>`，2 补丁）*。

- 2026-11-13：v1 发出，当日无 review（<a class="article-ref" href="/lkm/2026/11/13/sched-20261113-007-sched-cahce-document-cache-aware-scheduling.html">sched-20261113-007</a>）。
- 2026-12-02（今天）：Shrikanth Hegde 给出文档 review nits，Tim Chen 逐条回复并承诺 rebase/改文；Shrikanth 再回一句确认 index 位置不强求、状态提示可后续加。尚未发 v2。

## Maintainer 意见与讨论焦点

- **Shrikanth Hegde（IBM，reviewer）**：提出 4 点：`index.rst` 条目顺序（倾向末尾但非自己决定）；`fits_llc_nr` 命名及 capacity/线程数语义；补 45%→60% 的解释；建议加 `status` debugfs 字段暴露 `llc_balancing` 实际是否生效（因 HW 限制）。他另引用自己 11-27 的 cacheinfo 系列 (https://lore.kernel.org/all/20261127152242.306333-1-sshegde@linux.ibm.com/)，并在回复中认可全局状态已大致覆盖、必要时可补。
- **Tim Chen（作者）**：同意改名与 rebase、补 45%*1.2=54% 说明、删除 PowerPC 段；index 位置希望保持在 topology 相关文档之后但不强求；把 debugfs status 归为代码改动，希望作为本系列之后的 follow-up，并逐类解释三种不生效原因各自适合的报告位置。
- **Jonathan Corbet（Documentation 维护者）**：本日缓存未见对文档 patch 的回复。
- 无 NAK；未决点主要是 `status` debugfs 是否纳入本系列（作者倾向 follow-up、reviewer 希望有）以及 index 位置最终由 Jon 决定。

## 合入评估

*likelihood=medium*。纯文档 + 注释修正，风险低，review 意见均可通过改文解决且作者已逐条接受；但 v2 尚未发出，且 `status` debugfs 这一代码改动的归属（本系列 vs follow-up）与文档 index 位置待定。*blocking_issues*：① v2 未发出（需 rebase、改名、补解释、删 PowerPC 段）；② debugfs status 是否随本系列提交未决；③ 尚无 sched/doc 维护者最终 ack。*next_action*：Tim 发 v2 文档改动，Jon 与 sched 维护者过目后收取；debugfs status 视讨论另开 follow-up。

## 效果评估

无性能数据（纯文档与注释修正）。本日无量测内容。

## 我可以参与的点

- **review**：对照 `CONFIG_SCHED_CACHE` 实现核对 rebase 后的 `fits_llc_nr()` 公式、45%/60% 与 `imb_pct` 迟滞示例、`aggr_tolerance` 等 debugfs 项描述是否准确。
- **testing**：按文档调优指导在启用 `CONFIG_SCHED_CACHE` 的 x86/非 x86 平台验证 `llc_balancing/` 可调项行为，特别确认 `enabled` 与实际生效状态不一致的场景并回帖数据。
- **discussion**：就 debugfs `status` 应放在全局还是 per-task/per-LLC 目录表态，帮助作者与 Shrikanth 决定是否随本系列提交。

## 参考链接

- v1 cover: https://lore.kernel.org/all/cover.1794507151.git.tim.c.chen@linux.intel.com/
- patch 1/2 线程（Shrikanth review）: https://lore.kernel.org/all/7dd698a5-cbf6-446c-91ce-f026b46a6e18@linux.ibm.com/
- Tim Chen 回复: https://lore.kernel.org/all/3aae2e10d163775fa43490757cae20ee14e509e3.camel@linux.intel.com/
- Shrikanth 再次回复: https://lore.kernel.org/all/66cb54ed-21d6-44e1-80d6-d122abc1d72a@linux.ibm.com/
- Shrikanth cacheinfo 系列引用: https://lore.kernel.org/all/20261127152242.306333-1-sshegde@linux.ibm.com/
