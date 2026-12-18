---
id: sched-20261216-022
date: '2026-12-16'
subject: 'sched: Replace nr_pinned offset hack with a dedicated per-CPU counter'
subsystem: sched
type: fix
status: under_review
severity: none
thread_root_msgid: <20260825041320.2486529-2-fangqiurong@kylinos.cn>
lore_url: https://lore.kernel.org/all/20260825041320.2486529-2-fangqiurong@kylinos.cn/
authors:
- Qiurong Fang
maintainers_involved: []
current_version: v2
patch_series:
- version: v1
  msgid: <20260825041320.2486529-2-fangqiurong@kylinos.cn>
  date: '2026-08-25'
  summary: RFC：用 per-CPU 变量替代 rq->nr_pinned 的 generated offset 访问方式，删除 rq-offsets.c
  review_outcome: 12-02 Vincent Mailhol 认可方向，建议去 RFC 重发并列 codegen 表述、rq_nr_pinned
    注释、文档/SBOM 清理等 nit
- version: v2
  msgid: <20261216100618.853347-1-fangqiurong@kylinos.cn>
  date: '2026-12-16'
  summary: 非 RFC v2：落实 Vincent 全部 nit——修正 codegen 表述、wrapper 注释改 rq_nr_pinned、清理 makefiles.rst/SBOM
    残留、READ_ONCE(per_cpu(...))；删除 rq-offsets.c（7 files, +8/−58）
  review_outcome: 向 Vincent 回复已发 v2；暂无维护者表态
upstream_commit: null
fixes_commit: null
merged_branch: null
merge_assessment:
  likelihood: medium
  blocking_issues:
  - 仍缺 sched 维护者对 per-CPU 方案表态
  - 需维护者 review v2 并决定是否保留 offset 机制支持未来 BPF 场景
  - 缺多架构与 CONFIG_DEBUG_PREEMPT 的构建/objdump 对比验证
  next_action: Vincent/维护者 review v2；作者补构建与 codegen 对比数据
contribution_opportunities:
- kind: review
  description: 核对 per-CPU rq_nr_pinned 访问、Kbuild/文档/SBOM 清理完整性与 hotplug reader 并发
- kind: testing
  description: 多架构与 CONFIG_DEBUG_PREEMPT 开/关下构建并 objdump 对比 codegen
- kind: discussion
  description: 推动维护者确认是否保留 offset 机制以支持未来 BPF 场景
generated_at: '2026-12-16T23:59:00+08:00'
source_email_count: 3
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
- sched-20261202（今天）：**Vincent Mailhol 给出 review**：认为清理方向合理（「This clean-up makes sense to me. Not sure why it didn't catch attention.」），建议**去掉 RFC 标签重新发送**，并给出几处 nit——①「codegen 不变」的说法可稍作限定：现在是直接 inc/dec，不再需要计算 runqueue 地址，且 `CONFIG_DEBUG_PREEMPT` 下会新增 `__this_cpu_preempt_check()`；② 注释里的变量名应更新为 `rq_nr_pinned`；③ 删除 `rq-offsets.c` 后别忘了同步清理 `Documentation/kbuild/makefiles.rst` 与 `scripts/sbom/sbom/cmd_graph/hardcoded_dependencies.py`（给出 diff）。整体「looks mostly ready to me」。
- <a class="article-ref" href="/lkm/2026/12/16/sched-20261216-022-sched-replace-nr-pinned-offset-hack-with-a-dedicated-per-cpu.html">sched-20261216-022</a>（今天）：Vincent Mailhol 询问作者是否仍在推进、否则希望接手发 v2；Qiurong Fang 当日发出非 RFC 的 v2，逐条落实 Vincent 的 nit：修正 commit message/注释中 codegen 描述（不再计算 runqueue 地址，`CONFIG_DEBUG_PREEMPT` 下会多一次 `__this_cpu_preempt_check()` 调用）、导出 wrapper 注释改为指向 `rq_nr_pinned`、删除 `Documentation/kbuild/makefiles.rst` 与 `scripts/sbom/sbom/cmd_graph/hardcoded_dependencies.py` 中 rq-offsets 残留、`rq_has_pinned_tasks()` 读改为 `READ_ONCE(per_cpu(...))`；并删除 `kernel/sched/rq-offsets.c`（7 files changed, 8 insertions, 58 deletions）。

## 背景与问题
（承接 <a class="article-ref" href="/lkm/2026/08/25/sched-20260825-002-sched-replace-nr-pinned-offset-hack-percpu-counter.html">sched-20260825-002</a>）原 RFC 邮件 msgid 未在本日缓存中，以下引用其回复消息；commit `378b7708194f` 将 `migrate_{en,dis}able()` 内联到 `include/linux/sched.h`，此时 `struct rq` 不完整，无法直接访问 `rq->nr_pinned`。当时通过生成 offset 常量 + `arch_raw_cpu_ptr()` 间接访问，引入了：

- `kernel/sched/rq-offsets.c`（专用偏移量计算）
- Kbuild 规则生成 `include/generated/rq-offsets.h`
- `sched.h` 中的全局 `#include <generated/rq-offsets.h>`

该机制在 2025-07 bpf-next 讨论中被评为「least ugly」的选项，但本质仍是 hack。本日 Vincent 的 review 确认清理有价值，并点出文档/SBOM 依赖清理遗漏。

### 2026-12-16 更新
作者响应 Vincent 的 review 与「是否接手」询问，发出正式非 RFC v2，纯代码清理进入可评审状态。

## 技术方案
（承接 <a class="article-ref" href="/lkm/2026/08/25/sched-20260825-002-sched-replace-nr-pinned-offset-hack-percpu-counter.html">sched-20260825-002</a>）RFC 方案：

- `nr_pinned` 变为普通 per-CPU 变量 `rq_nr_pinned`；
- 写入用 `__this_cpu_inc()`/`__this_cpu_dec()`（调用点已 preempt-disabled）；
- 读取用 `per_cpu_ptr()` + `READ_ONCE()`（唯一的 hotplug reader）；
- 删除 `rq-offsets.c`、Kbuild 规则、`generated/rq-offsets.h` include；
- 模块导出的 wrapper 函数保留。

本日 Vincent 的补充 nit（待作者下一版落实）：

- 说明 codegen 变化：直接增减不再计算 runqueue 地址，且 `CONFIG_DEBUG_PREEMPT` 会加入 `__this_cpu_preempt_check()` 验证，因此原 commit message/注释的「codegen 不变」需更准确地表述。
- 更新注释中的旧变量名引用为 `rq_nr_pinned`。
- 删除 `rq-offsets.c` 时同步清理：
  - `Documentation/kbuild/makefiles.rst`：生成 `include/generated/rq-offsets.h` 的说明改为只提 `include/generated/bounds.h`；
  - `scripts/sbom/sbom/cmd_graph/hardcoded_dependencies.py`：删除 `include/generated/rq-offsets.h` 与 `kernel/sched/rq-offsets.s` 两条 HARDCODED_DEPENDENCIES 映射。

### 2026-12-16 更新
v2 改动汇总：
- 删除 `kernel/sched/rq-offsets.c`，移除 Kbuild 中生成 `include/generated/rq-offsets.h` 的规则，`include/linux/sched.h` 移除 `generated/rq-offsets.h` include 与 offset 访问；
- `nr_pinned` 改用 per-CPU 变量 `rq_nr_pinned`，`migrate_disable()/migrate_enable()` 中继续 `__this_cpu_inc/dec`，`rq_has_pinned_tasks()` 用 `READ_ONCE(per_cpu(rq_nr_pinned, cpu))`；
- 修正 commit message：不再计算 runqueue 地址，`CONFIG_DEBUG_PREEMPT` 会新增 `__this_cpu_preempt_check()` 调用，运行时行为不变；
- 更新 exported-wrapper 注释引用 `rq_nr_pinned`；
- 同步清理 `Documentation/kbuild/makefiles.rst`、`scripts/sbom/sbom/cmd_graph/hardcoded_dependencies.py`；`missing-syscalls` 依赖从 `$(rq-offsets-file)` 改回 `$(offsets-file)`。

## 版本演进与当前进展
*current_version: v2（2026-12-16，<20261216100618.853347-1-fangqiurong@kylinos.cn>）*。

- v1（2026-08-25，RFC <20260825041320.2486529-2-fangqiurong@kylinos.cn>）：初始 RFC，12-02 Vincent 认可方向并列 nit。
- 2026-12-16（今天）：Vincent 询问作者是否继续或愿接手；Qiurong Fang 当日发出非 RFC v2 并回复 Vincent 已落实全部意见（7 files, +8/−58）。

## Maintainer 意见与讨论焦点
- **Vincent Mailhol（reviewer）**：认可清理方向，建议去 RFC 重发并逐条列出 codegen 表述、`rq_nr_pinned` 注释、文档/SBOM 清理 nit；本日询问作者是否仍在做、否则愿意接手发 v2。
- **Qiurong Fang（作者）**：回复已按意见发出非 RFC v2，并致谢/致歉慢回复。
- 本日无 sched 维护者（Peter/Ingo）表态；焦点：维护者是否接受 per-CPU 方案（vs 保留 generated offset 以支持未来 BPF 场景）。

## 合入评估
*likelihood=medium*。v2 已完整落实 reviewer 意见、逻辑等价且清理彻底，但仍缺 sched 维护者表态，且历史上 RFC 长期未被关注。*blocking_issues*：① 仍缺 sched 维护者对 per-CPU 方案表态；② 需维护者 review v2（尤其是否保留 offset 机制支持未来 BPF 场景）；③ 多架构构建与 CONFIG_DEBUG_PREEMPT 开关的回归验证。*next_action*：Vincent/维护者 review v2；作者等待反馈并补充 build/codegen 对比数据。

## 效果评估
无性能数据；作者说明运行时行为不变，但 codegen 有变化：不再计算 runqueue 地址，`CONFIG_DEBUG_PREEMPT` 开启时 `__this_cpu_*` 增加 `__this_cpu_preempt_check()` 调用。尚未给出 objdump 对比。

## 我可以参与的点
- **review**：核对 v2 中 per-CPU `rq_nr_pinned` 访问、Kbuild/文档/SBOM 清理完整性以及 hotplug reader 的 `READ_ONCE(per_cpu(...))` 并发性。
- **testing**：在多架构与 `CONFIG_DEBUG_PREEMPT` 开/关下构建并跑 migrate_disable/enable 热路径，附 objdump 对比 codegen。
- **discussion**：推动维护者确认是否仍保留 offset 机制以支持未来 BPF 访问需求。

## 参考链接
- Vincent Mailhol 询问: https://lore.kernel.org/all/680d6b6b-341e-4f07-8a3d-9692e77239b7@kernel.org/
- v2 补丁: https://lore.kernel.org/all/20261216100618.853347-1-fangqiurong@kylinos.cn/
- 作者回复 Vincent: https://lore.kernel.org/all/20261216101117.863042-1-fangqiurong@kylinos.cn/
- 原 RFC thread root: https://lore.kernel.org/all/20260825041320.2486529-2-fangqiurong@kylinos.cn/
