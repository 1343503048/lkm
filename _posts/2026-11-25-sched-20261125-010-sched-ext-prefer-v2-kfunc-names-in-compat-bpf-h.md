---
id: sched-20261125-010
date: '2026-11-25'
subject: 'sched_ext: Prefer ___v2 kfunc names in compat.bpf.h'
subsystem: sched
type: fix
status: under_review
severity: low
thread_root_msgid: <20261124224811.16134-1-ihor.solodrai@linux.dev>
lore_url: https://lore.kernel.org/all/20261124224811.16134-3-ihor.solodrai@linux.dev/
authors:
- Ihor Solodrai
maintainers_involved: []
current_version: v3
patch_series:
- version: v2
  msgid: <20261121003403.2928928-3-ihor.solodrai@linux.dev>
  date: '2026-11-21'
  summary: compat.bpf.h 优先解析 ___v2 kfunc 名，避免新 libbpf 下回退到 ___v1
  review_outcome: bpf-ci 指出 reenqueue_local_from_anywhere 谓词遗漏 ___v2 检查
- version: v3
  msgid: <20261124224811.16134-3-ihor.solodrai@linux.dev>
  date: '2026-11-25'
  summary: 补齐 ___v2 探测/调用路径并用 barrier_var 防 clang 折叠 || 检查
  review_outcome: 当日无新评审，等待 bpf 维护者收取
upstream_commit: null
fixes_commit: null
merged_branch: null
merge_assessment:
  likelihood: medium
  blocking_issues:
  - 等待 bpf-next 维护者 review 与同系列其余 patch 一起合入
  - 其余 ___v2___compat 谓词是否仍有遗漏待自查
  next_action: bpf 维护者评审 v3；作者自查同类谓词
contribution_opportunities:
- kind: review
  description: 核对 compat.bpf.h 其余谓词是否遗漏 ___v2 名检查及 barrier_var 有效性
- kind: testing
  description: 用新旧 libbpf 与 v6.19+/旧内核验证参数语义与重入队不被静默关闭
generated_at: '2026-11-26T00:09:00+08:00'
source_email_count: 1
related_articles:
- sched-20261121-011
tags:
- sched_ext
title: 'sched_ext: Prefer ___v2 kfunc names in compat.bpf.h'
layout: article
---

## TL;DR

本文为增量更新，完整脉络见下。

- <a class="article-ref" href="/lkm/2026/11/21/sched-20261121-011-sched-ext-prefer-v2-kfunc-names-in-compat-bpf-h.html">sched-20261121-011</a>：Ihor Solodrai 的 bpf-next v2 系列之 2/6：配合 libbpf「按原型选 kfunc 变体」的新行为，让 `compat.bpf.h` 优先解析 `___v2` kfunc 名，避免 wrapper 悄悄回退到 `___v1`（如 `scx_bpf_dsq_move_to_local()` 丢掉 `enq_flags`）。bpf-ci 机器人当日复审指出一个遗漏：`__COMPAT_scx_bpf_reenqueue_local_from_anywhere()` 仍只查 `___v2___compat` 名，新版 libbpf 下可能在 v6.19+ 内核上错误返回 false，静默禁用 scx_qmap 的 sched_switch 重入队。
- <a class="article-ref" href="/lkm/2026/11/25/sched-20261125-010-sched-ext-prefer-v2-kfunc-names-in-compat-bpf-h.html">sched-20261125-010</a>（今天）：**v3 发出**（bpf-next v3 2/6）——按 bpf-ci 意见补齐 `__COMPAT_scx_bpf_reenqueue_local_from_anywhere()` 与 `scx_bpf_reenqueue_local()` / `scx_bpf_reenqueue_local_from_anywhere()` 的 `___v2` 探测与调用路径，并加上 `barrier_var(v2)` 防止 clang 把两个 ksym 地址判断折成按位或；`compat.bpf.h` 中多处 wrapper 同样改为先试 `___v2` 再回退 `___v2___compat`。

## 背景与问题

（承接 <a class="article-ref" href="/lkm/2026/11/21/sched-20261121-011-sched-ext-prefer-v2-kfunc-names-in-compat-bpf-h.html">sched-20261121-011</a>）`compat.bpf.h` 声明 `scx_bpf_dsq_insert___v2___compat` 等名字；libbpf 会丢掉声明最后的 `___` 后缀并精确查找其余部分，从而解析出内核的 `___v2` kfunc。系列下一个 patch 让 libbpf 也丢掉内核函数名最后的后缀、按原型选择变体；于是 `___v2___compat` 名字解析不到任何东西，wrapper 静默回退到 `___v1` kfunc（例如 `scx_bpf_dsq_move_to_local()` 会丢掉 `enq_flags`）。同时若 `__COMPAT_scx_bpf_reenqueue_local_from_anywhere()` 只检查 `___v2___compat`，新版 libbpf 在 v6.19+ 内核上该谓词会返回 false，导致 `scx_qmap` 的 `qmap_sched_switch()` 重入队被静默关闭；此外若用 `||` 直接组合两个 `bpf_ksym_exists()`，clang 可能折叠为两个 ksym 地址的按位或，verifier 会拒绝。

## 技术方案

（承接 v2）改为先尝试 `___v2` 名字：带新 patch 的 libbpf 按原型解析它们；旧 libbpf 因无后缀 kfunc 原型不同而解析不到、仍解析随后跟的 `___v2___compat` 名字。

今日 v3 在 `tools/sched_ext/include/scx/compat.bpf.h`（34 增 / 14 删）进一步补齐：

- 增加 `___v2` 声明（如 `bool scx_bpf_dsq_move_to_local___v2(u64 dsq_id, u64 enq_flags) __ksym __weak;`、`void scx_bpf_reenqueue_local___v2(void) __ksym __weak;`）。
- `scx_bpf_dsq_move_to_local()`、`scx_bpf_dsq_insert()` 等 wrapper 的优先级改为 `___v2` → `___v2___compat` → `___v1` → 旧 helper。
- `__COMPAT_scx_bpf_reenqueue_local_from_anywhere()` 先查 `bpf_ksym_exists(scx_bpf_reenqueue_local___v2)`，并用 `barrier_var(v2)` 阻止编译器把两个 ksym 检查折叠成按位或再 `return v2 || bpf_ksym_exists(...___compat)`。
- `scx_bpf_reenqueue_local()` 与 `scx_bpf_reenqueue_local_from_anywhere()` 增加优先调用 `scx_bpf_reenqueue_local___v2()` 的分支。

## 版本演进与当前进展

*current_version: v3（2026-11-25 收到，`<20261124224811.16134-3-ihor.solodrai@linux.dev>`，bpf-next v3 之 2/6）*。

- v2（2026-11-21，`<20261121003403.2928928-3-ihor.solodrai@linux.dev>`）：改 `compat.bpf.h` 优先解析 `___v2`；bpf-ci 指出 `reenqueue_local_from_anywhere` 谓词遗漏 `___v2` 检查、且两个 ksym 检查应分开分支。
- v3（今天）：补齐上述遗漏与 `barrier_var` 防折叠；今日缓存未见新评审回复。

## Maintainer 意见与讨论焦点

- **bpf-ci（CI 机器人，非维护者）**：v2 复审指出 `__COMPAT_scx_bpf_reenqueue_local_from_anywhere()` 只测 compat 名会在新版 libbpf + v6.19+ 内核上误判，并提醒 `||` 可能被 clang 折叠；v3 的 diff 显示已按建议补上 `___v2` 检查与 `barrier_var(v2)`。
- 今日缓存无 bpf/sched_ext 维护者新表态，无 NAK；焦点是兼容层各谓词是否还有同类遗漏。

## 合入评估

*likelihood=medium*。改动小、目标明确，v3 已补齐 bpf-ci 上轮指出两处（`___v2` 检查与 barrier）；但需 bpf 维护者收取，且同系列其他 5 个 patch（含 libbpf 侧按原型选变体）需一起推进。*blocking_issues*：等待 bpf-next 维护者 review 与合入；`compat.bpf.h` 其余类似谓词是否仍有只查 compat 名的遗漏需确认。*next_action*：bpf 维护者评审 v3；作者可自查是否还有其它 `___v2___compat` 谓词遗漏。

## 效果评估

无性能数据；价值在兼容层正确性——避免新版 libbpf 下 wrapper 无声回退到旧 kfunc 语义（丢参数），以及避免 `scx_qmap` 重入队被静默禁用。邮件中未给出测试输出。

## 我可以参与的点

- **review**：核对 `compat.bpf.h` 其余 `___v2___compat` 谓词是否还有同类只查 compat 名、未查 `___v2` 名的遗漏；确认 `barrier_var` 用法能否在所有 clang 版本/优化级别下阻止折叠。
- **testing**：分别用新旧 libbpf 编译并在 v6.19+ 与旧内核上跑 `scx_qmap`/使用 `scx_bpf_dsq_move_to_local()` 的 BPF scheduler，验证无参数丢失与重入队被关的问题。

## 参考链接

- v3 补丁: https://lore.kernel.org/all/20261124224811.16134-3-ihor.solodrai@linux.dev/
- v2 补丁: https://lore.kernel.org/all/20261121003403.2928928-3-ihor.solodrai@linux.dev/
