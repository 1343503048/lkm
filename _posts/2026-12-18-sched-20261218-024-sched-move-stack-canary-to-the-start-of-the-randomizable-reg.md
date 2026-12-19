---
id: sched-20261218-024
date: 2026-12-18
subject: 'sched: move stack_canary to the start of the randomizable region'
subsystem: sched
type: fix
status: under_review
severity: low
thread_root_msgid: <xhsmhy0b2ntmh.mognet@vschneid-thinkpadt14sgen2i.remote.csb>
lore_url: https://lore.kernel.org/all/xhsmh4icaonp7.mognet@vschneid-thinkpadt14sgen2i.remote.csb/
authors:
- Valentin Schneider
- Ruidong Tian
maintainers_involved:
- Valentin Schneider
- Peter Zijlstra
current_version: v2
patch_series:
- version: v2
  msgid: <xhsmhy0b2ntmh.mognet@vschneid-thinkpadt14sgen2i.remote.csb>
  date: 2026-11-09
  summary: 'riscv, sched: move stack_canary to thread_info（Peter 的 per-arch 偏移方案落地）'
  review_outcome: Ron Economos Tested-by；Peter 给 Signed-off-by 并问是否走丢、倾向 RISC-V 树；12-18
    Valentin 请 Ruidong 发 v3
upstream_commit: null
fixes_commit: null
merged_branch: null
merge_assessment:
  likelihood: high
  blocking_issues:
  - v3 待发（Ruidong 自发或授权 Valentin 代发）
  - 收取树（RISC-V）待确认
  next_action: v3 发出后走 RISC-V 树收取
contribution_opportunities: []
generated_at: '2026-12-19T15:30:00'
source_email_count: 1
related_articles:
- sched-20261112-008
tags:
- riscv
- preempt
title: 'sched: move stack_canary to the start of the randomizable region'
layout: article
---

## TL;DR

本文为增量更新，完整脉络见下。

- <a class="article-ref" href="/lkm/2026/11/06/sched-20261106-014-sched-move-stack-canary-to-the-start-of-the-randomizable-reg.html">sched-20261106-014</a>：RISC-V 的 `task_struct` 增长使 per-task stack canary 偏移超界、构建失败（把 `stack_canary` 挪到「可随机化区域」起始处的方案）；历经 Ruidong Tian（5 月 v1）与 Charles Mirabile（8 月 v2）未入主线。
- <a class="article-ref" href="/lkm/2026/11/07/sched-20261107-010-sched-move-stack-canary-to-the-start-of-the-randomizable-reg.html">sched-20261107-010</a>：Peter Zijlstra 否掉「挪到可随机化区起始」，给出 per-arch canary 偏移的结构化方案。
- <a class="article-ref" href="/lkm/2026/11/09/sched-20261109-014-sched-move-stack-canary-to-the-start-of-the-randomizable-reg.html">sched-20261109-014</a>：Valentin Schneider 落地 Peter 方案，发 `riscv, sched: move stack_canary to thread_info`。
- <a class="article-ref" href="/lkm/2026/11/12/sched-20261112-008-sched-move-stack-canary-to-the-start-of-the-randomizable-reg.html">sched-20261112-008</a>：Ron Economos 给 `Tested-by`（RISC-V + gcc 16 + `CONFIG_SCHED_CLASS_EXT=y` 构建失败被修复、真机可启动）；**Peter Zijlstra 补 `Signed-off-by` 并问「是不是走丢了、要不要重发」**，倾向走 RISC-V 树。
- <a class="article-ref" href="/lkm/2026/12/18/sched-20261218-024-sched-move-stack-canary-to-the-start-of-the-randomizable-reg.html">sched-20261218-024</a>（今天）：**Valentin Schneider 从 todo 清单里翻出该线程，请 Ruidong Tian 提交 v3**——或者若 Ruidong 愿意为自己的 changelog 给 `Signed-off-by`，Valentin 可以代发。

## 背景与问题

RISC-V 上 `task_struct` 的字段增长（SCHED_CLASS_EXT 等配置）使 `stack_canary` 的偏移超过随机化区域的边界，`asm-offsets` 生成代码越界、构建失败。历史方案（挪到随机化区起始）被 Peter 否决；最终方案（`riscv, sched: move stack_canary to thread_info`）已获 `Tested-by`（Ron Economos）与 Peter 的 `Signed-off-by`，但一直没有被任何树收取——即 Peter 11-12 所说的「走丢了」。

## 技术方案

当日无代码变化。补丁本体：把 RISC-V 的 per-task canary 移到 `thread_info`（Peter 的 per-arch 偏移方案）。讨论焦点只剩**流程**：v3 由谁的名义发出（Ruidong 提交，或 Ruidong 给 changelog 的 `Signed-off-by` 后由 Valentin 代发）、走哪个树（Peter 11-12 倾向 RISC-V 树）。

## 版本演进与当前进展

*current_version: v2（在案）；实际待发的是「thread_info 方案」的 v3*

- 12-18：Valentin 主动认领推进（提供 v3 路径二选一）。当日无 Ruidong 回复。

## Maintainer 意见与讨论焦点

- **Valentin Schneider**：从 todo 清单捡起，提供两条 v3 路径（Ruidong 自发 / Ruidong 给 S-o-b 后 Valentin 代发）。
- **Peter Zijlstra**（11-12 已表态）：`Signed-off-by` 已给、倾向 RISC-V 树收取。
- 无技术分歧；纯粹是「谁把补丁捡起来重发」的流程问题。

## 合入评估

*likelihood=high*。补丁已有 `Tested-by`（Ron Economos）+ Peter 的 `Signed-off-by`，无技术争议；卡点只是重发流程，12-18 被重新激活。*blocking_issues*：v3 尚未发出（等 Ruidong 选择路径）；收取树（RISC-V tree）需确认。*next_action*：Ruidong 提交 v3（或 Valentin 代发）后走 RISC-V 树。*status=under_review*（重激活）。

## 效果评估

修复效果数据在 11-12 的脉络：RISC-V + gcc 16 + `CONFIG_SCHED_CLASS_EXT=y` 的构建失败被修复、真机可启动（Ron Economos）。当日无新数据。

## 我可以参与的点

当前阶段暂无明显参与空间：补丁技术完备（Tested-by + S-o-b）、流程已被 Valentin 重新推动。可持续观察 v3 发出与 RISC-V 树收取。

## 参考链接

- Valentin 的重推动: https://lore.kernel.org/all/xhsmh4icaonp7.mognet@vschneid-thinkpadt14sgen2i.remote.csb/
- thread_info 方案补丁: https://lore.kernel.org/all/xhsmhy0b2ntmh.mognet@vschneid-thinkpadt14sgen2i.remote.csb/
- Peter 11-12 的 S-o-b 与走丢之问: https://lore.kernel.org/all/20261112153427.GV1779021@noisy.programming.kicks-ass.net/
- 相关旧文: <a class="article-ref" href="/lkm/2026/11/12/sched-20261112-008-sched-move-stack-canary-to-the-start-of-the-randomizable-reg.html">sched-20261112-008</a>
- tip-bot commit: 未获取到
