---
id: sched-20261211-006
date: '2026-12-11'
subject: 'sched_ext: Prefer ___v2 kfunc names in compat.bpf.h'
subsystem: sched
type: fix
status: under_review
severity: low
thread_root_msgid: <20261210203257.11814-1-ihor.solodrai@linux.dev>
lore_url: https://lore.kernel.org/all/20261210203257.11814-3-ihor.solodrai@linux.dev/
authors:
- Ihor Solodrai
maintainers_involved: []
current_version: v4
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
- version: v4
  msgid: <20261210203257.11814-3-ihor.solodrai@linux.dev>
  date: '2026-12-11'
  summary: bpf-next v4 2/6：保持先试 ___v2 再回退 ___v2___compat/___v1，更新兼容注释
  review_outcome: 本日无新评审回复；完整 v4 cover 未在缓存中
upstream_commit: null
fixes_commit: null
merged_branch: null
merge_assessment:
  likelihood: medium
  blocking_issues:
  - 等待 bpf-next 维护者 review 与同系列其余 patch 一起合入
  - 其余 ___v2___compat 谓词是否仍有遗漏待自查
  - v4 cover 与其它 patch 未在缓存中，系列整体状态未获取到
  next_action: bpf 维护者评审 v4 与同系列补丁；作者自查同类谓词
contribution_opportunities:
- kind: review
  description: 核对 compat.bpf.h 其余谓词是否遗漏 ___v2 名检查及 barrier_var 有效性
- kind: testing
  description: 用新旧 libbpf 与 v6.19+/旧内核验证参数语义与重入队不被静默关闭
- kind: discussion
  description: 确认 v4 相对 v3 的变更点及新声明与 libbpf 原型选择的匹配
generated_at: '2026-12-11T23:59:00+08:00'
source_email_count: 1
related_articles:
- sched-20261121-011
- sched-20261125-010
tags:
- sched_ext
title: 'sched_ext: Prefer ___v2 kfunc names in compat.bpf.h'
layout: article
---

## TL;DR

本文为增量更新，完整脉络见下。

- <a class="article-ref" href="/lkm/2026/11/21/sched-20261121-011-sched-ext-prefer-v2-kfunc-names-in-compat-bpf-h.html">sched-20261121-011</a>：Ihor Solodrai 的 bpf-next v2 系列之 2/6：配合 libbpf「按原型选 kfunc 变体」的新行为，让 `compat.bpf.h` 优先解析 `___v2` kfunc 名，避免 wrapper 悄悄回退到 `___v1`（如 `scx_bpf_dsq_move_to_local()` 丢掉 `enq_flags`）。bpf-ci 机器人当日复审指出一个遗漏：`__COMPAT_scx_bpf_reenqueue_local_from_anywhere()` 仍只查 `___v2___compat` 名，新版 libbpf 下可能在 v6.19+ 内核上错误返回 false，静默禁用 scx_qmap 的 sched_switch 重入队。
- <a class="article-ref" href="/lkm/2026/11/25/sched-20261125-010-sched-ext-prefer-v2-kfunc-names-in-compat-bpf-h.html">sched-20261125-010</a>：**v3 发出**（bpf-next v3 2/6）——按 bpf-ci 意见补齐 `__COMPAT_scx_bpf_reenqueue_local_from_anywhere()` 与 `scx_bpf_reenqueue_local()` / `scx_bpf_reenqueue_local_from_anywhere()` 的 `___v2` 探测与调用路径，并加上 `barrier_var(v2)` 防止 clang 把两个 ksym 地址判断折成按位或；`compat.bpf.h` 中多处 wrapper 同样改为先试 `___v2` 再回退 `___v2___compat`。
- sched-20261211（今天）：**v4 发出（bpf-next v4 2/6）**——本日缓存仅捕获到 patch 2/6（`<20261210203257.11814-3-ihor.solodrai@linux.dev>`），patch 正文保持同一机制并更新注释说明：`compat.bpf.h` 先尝试 `___v2` 名，带「丢弃内核函数最后后缀、按原型选变体」补丁的新 libbpf 可按原型解析；旧 libbpf 因无后缀 kfunc 原型不同而解析不到，只能通过额外的 `___compat` 后缀解析 `___v2___compat` 名字。补丁仍先试 `___v2` 再回退 `___v2___compat`/`___v1`，避免新版 libbpf 下 wrapper 静默回退 `___v1`（如 `scx_bpf_dsq_move_to_local()` 丢 `enq_flags`）。本日无新评审回复。

## 背景与问题

（承接 <a class="article-ref" href="/lkm/2026/11/21/sched-20261121-011-sched-ext-prefer-v2-kfunc-names-in-compat-bpf-h.html">sched-20261121-011</a> 与 <a class="article-ref" href="/lkm/2026/11/25/sched-20261125-010-sched-ext-prefer-v2-kfunc-names-in-compat-bpf-h.html">sched-20261125-010</a>）

`compat.bpf.h` 声明 `scx_bpf_dsq_insert___v2___compat` 等名字；libbpf 会丢掉声明最后的 `___` 后缀并精确查找其余部分，从而解析出内核的 `___v2` kfunc。系列下一个 patch 让 libbpf 也丢掉内核函数名最后的后缀、按原型选择变体；于是 `___v2___compat` 名字解析不到任何东西，wrapper 静默回退到 `___v1` kfunc（例如 `scx_bpf_dsq_move_to_local()` 会丢掉 `enq_flags`）。同时若 `__COMPAT_scx_bpf_reenqueue_local_from_anywhere()` 只检查 `___v2___compat`，新版 libbpf 在 v6.19+ 内核上该谓词会返回 false，导致 `scx_qmap` 的 `qmap_sched_switch()` 重入队被静默关闭；此外若用 `||` 直接组合两个 `bpf_ksym_exists()`，clang 可能折叠为两个 ksym 地址的按位或，verifier 会拒绝。

v4 补丁正文再次明确了兼容策略的推理：新版 libbpf（带系列下一 patch）会按原型解析 `___v2` 名；旧 libbpf 对 `___v2` 名解析不到（无后缀 kfunc 原型不同），但仍会解析随后存在的 `___v2___compat` 名，因此「先试 `___v2`、再回退 `___v2___compat`」可同时服务两代 libbpf。

## 技术方案

（承接 v2/v3）改动集中在 `tools/sched_ext/include/scx/compat.bpf.h`：先尝试 `___v2` 名字，带新 patch 的 libbpf 按原型解析它们；旧 libbpf 因无后缀 kfunc 原型不同而解析不到、仍解析随后跟的 `___v2___compat` 名字。v3 已补齐 `___v2` 声明（如 `bool scx_bpf_dsq_move_to_local___v2(u64 dsq_id, u64 enq_flags) __ksym __weak;`、`void scx_bpf_reenqueue_local___v2(void) __ksym __weak;`）、wrapper 优先级 `___v2` → `___v2___compat` → `___v1` → 旧 helper、`barrier_var(v2)` 防折叠，以及 reenqueue 相关的 `___v2` 探测/调用路径。

**今天 v4 patch 2/6 的 diff**（`tools/sched_ext/include/scx/compat.bpf.h`，34 增 / 14 删）：

```c
 #define scx_bpf_dsq_move_to_local(dsq_id, enq_flags)				\
-	(bpf_ksym_exists(scx_bpf_dsq_move_to_local___v2___compat) ?		\
-	 scx_bpf_dsq_move_to_local___v2___compat((dsq_id), (enq_flags)) :	\
-	 (bpf_ksym_exists(scx_bpf_dsq_move_to_local___v1) ?			\
-	  scx_bpf_dsq_move_to_local___v1((dsq_id)) :				\
-	  scx_bpf_consume___old((dsq_id))))
+	(bpf_ksym_exists(scx_bpf_dsq_move_to_local___v2) ?			\
+	 scx_bpf_dsq_move_to_local___v2((dsq_id), (enq_flags)) :		\
+	 (bpf_ksym_exists(scx_bpf_dsq_move_to_local___v2___compat) ?		\
+	  scx_bpf_dsq_move_to_local___v2___compat((dsq_id), (enq_flags)) :	\
+	  (bpf_ksym_exists(scx_bpf_dsq_move_to_local___v1) ?			\
+	   scx_bpf_dsq_move_to_local___v1((dsq_id)) :				\
+	   scx_bpf_consume___old((dsq_id)))))
```

并新增 `scx_bpf_dsq_move_to_local___v2`、`scx_bpf_dsq_insert___v2` 等 `__ksym __weak` 声明，注释更新为「Older libbpf can resolve scx_bpf_dsq_insert___v2() only through the extra ___compat suffix.」等。v4 相对 v3 的完整 changelog/cover 未在本日缓存中获取到（仅 patch 2/6 在缓存中），无法确认是否还有其它非调度侧 patch 调整。

## 版本演进与当前进展

*current_version: v4（2026-12-11 收到，`<20261210203257.11814-3-ihor.solodrai@linux.dev>`，bpf-next v4 之 2/6）*。

- v2（2026-11-21，`<20261121003403.2928928-3-ihor.solodrai@linux.dev>`）：改 `compat.bpf.h` 优先解析 `___v2`；bpf-ci 指出 `reenqueue_local_from_anywhere` 谓词遗漏 `___v2` 检查、且两个 ksym 检查应分开分支。
- v3（2026-11-25，`<20261124224811.16134-3-ihor.solodrai@linux.dev>`）：补齐上述遗漏与 `barrier_var` 防折叠；当日无新评审。
- **v4（今天）**：收到 bpf-next v4 2/6 patch 邮件（`<20261210203257.11814-3-ihor.solodrai@linux.dev>`），机制与 v3 一致并更新注释；本日缓存未见 v4 cover 或新评审回复，v5 不存在。

## Maintainer 意见与讨论焦点

- **bpf-ci（CI 机器人，非维护者）**：v2 复审指出 `__COMPAT_scx_bpf_reenqueue_local_from_anywhere()` 只测 compat 名会在新版 libbpf + v6.19+ 内核上误判，并提醒 `||` 可能被 clang 折叠；v3 已按建议补上 `___v2` 检查与 `barrier_var(v2)`。
- 本日缓存无 bpf/sched_ext 维护者新表态，无 NAK；焦点仍是兼容层各谓词是否还有只查 `___v2___compat` 的遗漏，以及整组 6 补丁（含 libbpf 侧按原型选变体）能否被 bpf-next 收取。

## 合入评估

*likelihood=medium*。改动小、目标明确，v3 已补齐 bpf-ci 上轮指出两处（`___v2` 检查与 barrier），v4 继续推进；但需 bpf 维护者收取，且同系列其余 5 个 patch（尤其 libbpf 侧按原型选变体）需一起推进；本日没有新增 review 信息，v4 相对 v3 是否还有评审修改点未获取到。*blocking_issues*：① 等待 bpf-next 维护者 review 与合入；② `compat.bpf.h` 其余类似谓词是否仍有只查 compat 名的遗漏；③ v4 cover 与其它 patch 未在缓存中，无法确认系列整体状态。*next_action*：bpf 维护者评审 v4 与同系列其余补丁；作者自查是否还有其它 `___v2___compat` 谓词遗漏。

## 效果评估

无性能数据；价值在兼容层正确性——避免新版 libbpf 下 wrapper 无声回退到旧 kfunc 语义（丢参数），以及避免 `scx_qmap` 重入队被静默禁用。邮件中未给出测试输出或新数字；v4 亦未附测试结果。

## 我可以参与的点

- **review**：核对 `compat.bpf.h` 其余 `___v2___compat` 谓词是否还有同类只查 compat 名、未查 `___v2` 名的遗漏；确认 `barrier_var` 用法能否在所有 clang 版本/优化级别下阻止折叠。
- **testing**：分别用新旧 libbpf 编译并在 v6.19+ 与旧内核上跑 `scx_qmap`/使用 `scx_bpf_dsq_move_to_local()` 的 BPF scheduler，验证无参数丢失与重入队被关的问题。
- **discussion**：在 bpf-next 列表上确认 v4 相对 v3 的 cover 变更点，并协助核对 `scx_bpf_dsq_insert___v2` 等新声明与 libbpf 原型选择逻辑的匹配。

## 参考链接

- v4 补丁 2/6（今天）: https://lore.kernel.org/all/20261210203257.11814-3-ihor.solodrai@linux.dev/
- v3 补丁 2/6: https://lore.kernel.org/all/20261124224811.16134-3-ihor.solodrai@linux.dev/
- v2 补丁 2/6: https://lore.kernel.org/all/20261121003403.2928928-3-ihor.solodrai@linux.dev/
- bpf-ci 复审原文: 未获取到（链接不在本日缓存可校验集合中）
- tip-bot commit / stable backport: 未获取到
