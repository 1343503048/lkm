---
id: sched-20261217-004
date: '2026-12-17'
subject: 'sched: Replace nr_pinned offset hack with a dedicated per-CPU counter'
subsystem: sched
type: fix
status: under_review
severity: none
thread_root_msgid: <20260825041320.2486529-2-fangqiurong@kylinos.cn>
lore_url: https://lore.kernel.org/all/20261216100618.853347-1-fangqiurong@kylinos.cn/
authors:
- Qiurong Fang
maintainers_involved: []
current_version: v2
patch_series:
- version: v1
  msgid: <20260825041320.2486529-2-fangqiurong@kylinos.cn>
  date: '2026-08-25'
  summary: RFC：用 per-CPU 变量 rq_nr_pinned 替换 rq->nr_pinned 的 generated offset 访问，删除
    rq-offsets.c 与 generated/rq-offsets.h
  review_outcome: 当日无 review；后 Vincent Mailhol 认可方向并建议去 RFC 重发并列 nit
- version: v2
  msgid: <20261216100618.853347-1-fangqiurong@kylinos.cn>
  date: '2026-12-16'
  summary: 去 RFC 重发的正式 v2（正文未在今日缓存中）；预期落实 codegen 表述、rq_nr_pinned 注释与 makefiles.rst/SBOM
    依赖清理
  review_outcome: Vincent Mailhol 给 Reviewed-by
upstream_commit: null
fixes_commit: null
merged_branch: null
merge_assessment:
  likelihood: medium
  blocking_issues:
  - sched 维护者尚未表态 per-CPU 方案与历史 offset 机制的取舍
  - v2 正文未在今日缓存中，需确认此前 nit（文档/SBOM 清理、注释与 codegen 表述）已落实
  next_action: 等待 sched 维护者 review；作者确认 v2 中 nit 落实情况
contribution_opportunities:
- kind: testing
  description: 在 CONFIG_DEBUG_PREEMPT 开/关、不同架构及模块加载场景构建 v2 并跑 migrate_disable/enable
    热路径测试
- kind: review
  description: objdump 对比 codegen 差异并确认 makefiles.rst 与 hardcoded_dependencies.py
    清理已到位
- kind: discussion
  description: 在列表确认是否仍需保留 offset 机制以支持未来 BPF 场景，推动维护者表态
generated_at: '2026-12-17T23:59:00+08:00'
source_email_count: 1
related_articles:
- sched-20260825-002
- sched-20261202-015
tags:
- sched_debug
title: 'sched: Replace nr_pinned offset hack with a dedicated per-CPU counter'
layout: article
---

## TL;DR
本文为增量更新，完整脉络见下。

- <a class="article-ref" href="/lkm/2026/08/25/sched-20260825-002-sched-replace-nr-pinned-offset-hack-percpu-counter.html">sched-20260825-002</a>：Qiurong Fang 发出 RFC，用简单的 per-CPU 变量替换 `rq->nr_pinned` 的 generated offset 访问方式，消除 `kernel/sched/rq-offsets.c`、Kbuild 规则和全局生成头文件 `include/generated/rq-offsets.h`；纯代码清理，删除 53 行、新增 6 行，codegen 与运行时行为不变，模块导出 wrapper 保留；当日无 review。
- <a class="article-ref" href="/lkm/2026/12/02/sched-20261202-015-sched-replace-nr-pinned-offset-hack-with-a-dedicated-per-cpu.html">sched-20261202-015</a>：**Vincent Mailhol 给出 review**：认为清理方向合理（「This clean-up makes sense to me. Not sure why it didn't catch attention.」），建议去掉 RFC 标签重新发送，并给出三处 nit（codegen 表述、注释变量名 `rq_nr_pinned`、同步清理 `makefiles.rst` 与 `hardcoded_dependencies.py`）；整体「looks mostly ready to me」。
- <a class="article-ref" href="/lkm/2026/12/17/sched-20261217-004-sched-replace-nr-pinned-offset-hack-with-a-dedicated-per-cpu.html">sched-20261217-004</a>（今天）：**作者发出正式 v2，Vincent Mailhol 给出 `Reviewed-by`**（`<c3aa06df-22e2-4f41-81d4-c8322e479d50@kernel.org>`，回复 v2 补丁 `<20261216100618.853347-1-fangqiurong@kylinos.cn>`）；v2 正文未在今日缓存中，故仅能确认作者已去 RFC 重发并获同一 reviewer 的 Reviewed-by，维护者表态仍待观察。

## 背景与问题
（承接 <a class="article-ref" href="/lkm/2026/08/25/sched-20260825-002-sched-replace-nr-pinned-offset-hack-percpu-counter.html">sched-20260825-002</a> 与 <a class="article-ref" href="/lkm/2026/12/02/sched-20261202-015-sched-replace-nr-pinned-offset-hack-with-a-dedicated-per-cpu.html">sched-20261202-015</a>）原 RFC 邮件 msgid 未在当日本缓存中，以下引用其回复消息；commit `378b7708194f` 将 `migrate_{en,dis}able()` 内联到 `include/linux/sched.h`，此时 `struct rq` 不完整，无法直接访问 `rq->nr_pinned`。当时通过生成 offset 常量 + `arch_raw_cpu_ptr()` 间接访问，引入了：

- `kernel/sched/rq-offsets.c`（专用偏移量计算）
- Kbuild 规则生成 `include/generated/rq-offsets.h`
- `sched.h` 中的全局 `#include <generated/rq-offsets.h>`

该机制在 2025-07 bpf-next 讨论中被评为「least ugly」的选项，但本质仍是 hack。此前 Vincent 的 review 确认清理有价值，并点出文档/SBOM 依赖清理遗漏。今天 v2 以正式（非 RFC）补丁重发。

## 技术方案
（承接 <a class="article-ref" href="/lkm/2026/08/25/sched-20260825-002-sched-replace-nr-pinned-offset-hack-percpu-counter.html">sched-20260825-002</a> 与 <a class="article-ref" href="/lkm/2026/12/02/sched-20261202-015-sched-replace-nr-pinned-offset-hack-with-a-dedicated-per-cpu.html">sched-20261202-015</a>）RFC 方案：

- `nr_pinned` 变为普通 per-CPU 变量 `rq_nr_pinned`；
- 写入用 `__this_cpu_inc()`/`__this_cpu_dec()`（调用点已 preempt-disabled）；
- 读取用 `per_cpu_ptr()` + `READ_ONCE()`（唯一的 hotplug reader）；
- 删除 `rq-offsets.c`、Kbuild 规则、`generated/rq-offsets.h` include；
- 模块导出的 wrapper 函数保留。

此前 Vincent 的补充 nit（作者 v2 应已落实，v2 正文未在今日缓存中，具体是否逐项采纳未获取到）：

- 说明 codegen 变化：直接增减不再计算 runqueue 地址，且 `CONFIG_DEBUG_PREEMPT` 会加入 `__this_cpu_preempt_check()` 验证，因此原 commit message/注释的「codegen 不变」需更准确地表述。
- 更新注释中的旧变量名引用为 `rq_nr_pinned`。
- 删除 `rq-offsets.c` 时同步清理：
  - `Documentation/kbuild/makefiles.rst`：生成 `include/generated/rq-offsets.h` 的说明改为只提 `include/generated/bounds.h`；
  - `scripts/sbom/sbom/cmd_graph/hardcoded_dependencies.py`：删除 `include/generated/rq-offsets.h` 与 `kernel/sched/rq-offsets.s` 两条 HARDCODED_DEPENDENCIES 映射。

## 版本演进与当前进展
*current_version: v2（2026-12-16，`<20261216100618.853347-1-fangqiurong@kylinos.cn>`，正文未在今日缓存中获取到）*。

- 2026-08-25：RFC 发出，无 review（<a class="article-ref" href="/lkm/2026/08/25/sched-20260825-002-sched-replace-nr-pinned-offset-hack-percpu-counter.html">sched-20260825-002</a>）。
- 2026-12-02：Vincent Mailhol 首轮 review 认可方向、建议去 RFC 重发并列 nit；未见作者回应（<a class="article-ref" href="/lkm/2026/12/02/sched-20261202-015-sched-replace-nr-pinned-offset-hack-with-a-dedicated-per-cpu.html">sched-20261202-015</a>）。
- 2026-12-16/17（今天）：作者按建议发出非 RFC 的 v2；Vincent Mailhol 今日在 v2 上给出 `Reviewed-by: Vincent Mailhol <mailhol@kernel.org>`。

## Maintainer 意见与讨论焦点
- **Vincent Mailhol（reviewer）**：此前认为 clean-up 合理、建议去 RFC；今日直接给 `Reviewed-by`，未再提出新问题。
- **sched 维护者（Peter Zijlstra / Ingo Molnar 等）**：今日缓存未见回复；此前 RFC 也无维护者意见。
- 无 NAK；仍待确认 v2 是否采纳了此前全部 nit（原文未在缓存中），以及维护者是否接受 per-CPU 方案而保留历史 offset 机制（为未来 BPF 场景）。

## 合入评估
*likelihood=medium*。纯清理、逻辑等价，已从 RFC 转为正式 v2 并获 Vincent Mailhol `Reviewed-by`；但 sched 维护者至今未表态，且 v2 正文不在今日缓存、无法确认 nit 全部落实（尤其文档与 SBOM 依赖表清理）。*blocking_issues*：① 需 sched 维护者对 per-CPU 方案（对比保留 generated offset 以支持未来 BPF 场景）表态；② 需确认 v2 已逐项落实 codegen 表述、`rq_nr_pinned` 注释以及 `makefiles.rst`/`hardcoded_dependencies.py` 清理。*next_action*：等待 sched 维护者 review；如维护者无异议即可收取，由作者确认 v2 正文中的 nit 落实情况。

## 效果评估
无性能数据；作者此前称 codegen 不变（「same plain RMW codegen as the open-coded access」），此前 Vincent 指出实际在 `CONFIG_DEBUG_PREEMPT` 下会多出 `__this_cpu_preempt_check()` 且不再计算 rq 地址——属编译层面差异，无运行时 benchmark；今日无新增数据。

## 我可以参与的点
- **testing**：在开启/关闭 `CONFIG_DEBUG_PREEMPT`、不同架构与模块加载场景构建 v2 并跑 `migrate_disable/enable` 相关热路径测试，确认无回归。
- **review**：用 `objdump` 对比修改前后 codegen（含 `CONFIG_DEBUG_PREEMPT=y`），核对 Vincent 描述的差异，并确认 v2 是否已清理 `makefiles.rst` 与 `hardcoded_dependencies.py`。
- **discussion**：在列表上确认是否仍需保留 offset 机制以支持未来 BPF 场景，推动维护者给出收取/否决意见。

## 参考链接
- 原 RFC thread: https://lore.kernel.org/all/20260825041320.2486529-2-fangqiurong@kylinos.cn/
- Vincent Mailhol 首轮 review: https://lore.kernel.org/all/ac2bb3d8-1786-4c49-9b46-845dd09738d9@kernel.org/
- v2 补丁（今日回复引用）: https://lore.kernel.org/all/20261216100618.853347-1-fangqiurong@kylinos.cn/
- Vincent Mailhol 今日 Reviewed-by: https://lore.kernel.org/all/c3aa06df-22e2-4f41-81d4-c8322e479d50@kernel.org/
- 原始 bpf-next 讨论: 未获取到真实 msgid，未列链接
- tip-bot commit: 未获取到
- stable backport: 未获取到
