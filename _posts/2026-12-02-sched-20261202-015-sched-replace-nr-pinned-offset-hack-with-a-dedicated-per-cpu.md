---
id: sched-20261202-015
date: '2026-12-02'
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
current_version: v1
patch_series:
- version: v1
  msgid: <20260825041320.2486529-2-fangqiurong@kylinos.cn>
  date: '2026-08-25'
  summary: RFC：用 per-CPU 变量替代 rq->nr_pinned 的 generated offset 访问方式，删除 rq-offsets.c
  review_outcome: 12-02 Vincent Mailhol 认可方向，建议去 RFC 重发并列 codegen 表述、rq_nr_pinned
    注释、文档/SBOM 清理等 nit
upstream_commit: null
fixes_commit: null
merged_branch: null
merge_assessment:
  likelihood: medium
  blocking_issues:
  - 需按 nit 修改并去掉 RFC 标签重发
  - 需 sched 维护者对 per-CPU 方案表态
  - 需同步清理 makefiles.rst 与 hardcoded_dependencies.py
  next_action: 作者发正式 v2，更新 commit message/注释并补文档与 SBOM 清理；维护者评审
contribution_opportunities:
- kind: review
  description: 用 objdump 对比修改前后 codegen（含 CONFIG_DEBUG_PREEMPT）并核对 hotplug reader
    并发
- kind: testing
  description: 在多架构与 CONFIG_DEBUG_PREEMPT 开关下构建并跑 migrate_disable/enable 热路径
- kind: discussion
  description: 推动维护者确认是否仍保留 offset 机制以支持未来 BPF 场景
generated_at: '2026-12-02T23:59:00+08:00'
source_email_count: 1
related_articles:
- sched-20260825-002
tags:
- sched_debug
title: 'sched: Replace nr_pinned offset hack with a dedicated per-CPU counter'
layout: article
---

## TL;DR

本文为增量更新，完整脉络见下。

- <a class="article-ref" href="/lkm/2026/08/25/sched-20260825-002-sched-replace-nr-pinned-offset-hack-percpu-counter.html">sched-20260825-002</a>：Qiurong Fang 发出 RFC，用简单的 per-CPU 变量替换 `rq->nr_pinned` 的 generated offset 访问方式，消除 `kernel/sched/rq-offsets.c`、Kbuild 规则和全局生成头文件 `include/generated/rq-offsets.h`；纯代码清理，删除 53 行、新增 6 行，codegen 与运行时行为不变，模块导出 wrapper 保留；当日无 review。
- sched-20261202（今天）：**Vincent Mailhol 给出 review**：认为清理方向合理（「This clean-up makes sense to me. Not sure why it didn't catch attention.」），建议**去掉 RFC 标签重新发送**，并给出几处 nit——①「codegen 不变」的说法可稍作限定：现在是直接 inc/dec，不再需要计算 runqueue 地址，且 `CONFIG_DEBUG_PREEMPT` 下会新增 `__this_cpu_preempt_check()`；② 注释里的变量名应更新为 `rq_nr_pinned`；③ 删除 `rq-offsets.c` 后别忘了同步清理 `Documentation/kbuild/makefiles.rst` 与 `scripts/sbom/sbom/cmd_graph/hardcoded_dependencies.py`（给出 diff）。整体「looks mostly ready to me」。

## 背景与问题

（承接 <a class="article-ref" href="/lkm/2026/08/25/sched-20260825-002-sched-replace-nr-pinned-offset-hack-percpu-counter.html">sched-20260825-002</a>）原 RFC 邮件 msgid 未在本日缓存中，以下引用其回复消息；commit `378b7708194f` 将 `migrate_{en,dis}able()` 内联到 `include/linux/sched.h`，此时 `struct rq` 不完整，无法直接访问 `rq->nr_pinned`。当时通过生成 offset 常量 + `arch_raw_cpu_ptr()` 间接访问，引入了：

- `kernel/sched/rq-offsets.c`（专用偏移量计算）
- Kbuild 规则生成 `include/generated/rq-offsets.h`
- `sched.h` 中的全局 `#include <generated/rq-offsets.h>`

该机制在 2025-07 bpf-next 讨论中被评为「least ugly」的选项，但本质仍是 hack。本日 Vincent 的 review 确认清理有价值，并点出文档/SBOM 依赖清理遗漏。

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

## 版本演进与当前进展

*current_version: v1（RPC/RFC，2026-08-25，`<20260825041320.2486529-2-fangqiurong@kylinos.cn>`）*。

- 2026-08-25：RFC 发出，无 review（<a class="article-ref" href="/lkm/2026/08/25/sched-20260825-002-sched-replace-nr-pinned-offset-hack-percpu-counter.html">sched-20260825-002</a>）。
- 2026-12-02（今天）：Vincent Mailhol review 认可方向、建议去 RFC 重发并列 nit；尚未见作者发出非 RFC 版本或回应。

## Maintainer 意见与讨论焦点

- **Vincent Mailhol（reviewer）**：认为 clean-up 合理、奇怪之前未受关注；建议去掉 RFC 标签重发（「I think it should be resent, this time dropping the RFC tag.」）；列出三项 nit（codegen 表述、`rq_nr_pinned` 注释、`makefiles.rst` 与 `hardcoded_dependencies.py` 清理）；结论「looks mostly ready to me」。
- **sched 维护者（Peter Zijlstra 等）**：本日缓存未见回复；此前 RFC 也无维护者意见。
- 无 NAK；唯一未决是维护者是否接受 per-CPU 方案（而非保留 offset 方式以支持未来 BPF 场景）以及作者落实 nits。

## 合入评估

*likelihood=medium*。纯清理、逻辑等价且获 Vincent 正面 review 并指出可落实的 nits；但历史 RFC 仍无 sched 维护者表态，且作者尚未按建议去 RFC 重发、未补文档/SBOM 清理。*blocking_issues*：① 作者需按 nit 修改并去掉 RFC 标签重发；② 需 sched 维护者对 per-CPU 方案（对比保留 generated offset）表态；③ 需同步清理文档与 SBOM 依赖表。*next_action*：作者发正式 v2，更新 commit message 与注释、补 `makefiles.rst`/`hardcoded_dependencies.py` 清理；维护者评审。

## 效果评估

无性能数据；作者此前称 codegen 不变（「same plain RMW codegen as the open-coded access」），本日 Vincent 指出实际在 `CONFIG_DEBUG_PREEMPT` 下会多出 `__this_cpu_preempt_check()` 且不再计算 rq 地址——属编译层面差异，无运行时 benchmark。

## 我可以参与的点

- **review**：用 `objdump` 对比修改前后 codegen（含 `CONFIG_DEBUG_PREEMPT=y`），确认差异与 Vincent 描述一致并回帖；核对 `per_cpu_ptr() + READ_ONCE()` 的 hotplug reader 是否仍有并发窗口。
- **testing**：在开启/关闭 `CONFIG_DEBUG_PREEMPT`、不同架构与模块加载场景构建并跑 `migrate_disable/enable` 相关热路径测试，确认无回归。
- **discussion**：在列表上确认是否仍需保留 offset 机制以支持未来 BPF 场景，推动维护者给出收取/否决意见。

## 参考链接

- 原 RFC thread: https://lore.kernel.org/all/20260825041320.2486529-2-fangqiurong@kylinos.cn/
- Vincent Mailhol review（今天）: https://lore.kernel.org/all/ac2bb3d8-1786-4c49-9b46-845dd09738d9@kernel.org/
- 原始 bpf-next 讨论: 未获取到真实 msgid，未列链接
