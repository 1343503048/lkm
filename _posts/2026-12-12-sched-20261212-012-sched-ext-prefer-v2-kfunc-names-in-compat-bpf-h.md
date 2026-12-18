---
id: sched-20261212-012
date: '2026-12-12'
subject: 'sched_ext: Prefer ___v2 kfunc names in compat.bpf.h'
subsystem: sched
type: fix
status: under_review
severity: low
thread_root_msgid: <20261210203257.11814-1-ihor.solodrai@linux.dev>
lore_url: https://lore.kernel.org/all/CAEf4Bzbe=y4Xow6z7ZwA5FOiBr2Le1q8fYgQCuD+wfbiOkUUUA@mail.gmail.com/
authors:
- Ihor Solodrai
maintainers_involved:
- Andrii Nakryiko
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
  review_outcome: 12-12 Andrii Nakryiko 向 Tejun 询问是否 ok 改动与经 bpf-next 合入；Tejun 尚未回复
upstream_commit: null
fixes_commit: null
merged_branch: null
merge_assessment:
  likelihood: medium
  blocking_issues:
  - 等待 Tejun Heo 的 ack（改动内容 + 经 bpf-next 收取路径）
  - 同系列其余 5 个 patch（libbpf 按原型选变体等）需一起推进，未在今日缓存
  - compat.bpf.h 其余谓词是否仍有遗漏未获维护者确认
  - v4 相对 v3 的完整 cover/变更点未在缓存
  next_action: Tejun 回复 Andrii 是否 ack；若 ack 则由 bpf-next 收取全套其余 patch；作者自查同类谓词
contribution_opportunities:
- kind: review
  description: 核对 compat.bpf.h 其余 ___v2___compat 谓词是否遗漏 ___v2 检查及 barrier_var 防折叠有效性
- kind: testing
  description: 用新旧 libbpf 编译并在 v6.19+/旧内核跑 scx_qmap，验证 enq_flags 不丢与重入队不被关闭
- kind: discussion
  description: 支持 Andrii 请求并提醒 sched_ext 文件经 bpf-next 收取的 ACK/流程细节
generated_at: '2026-12-12T23:59:00+08:00'
source_email_count: 1
related_articles:
- sched-20261121-011
- sched-20261125-010
- sched-20261211-006
tags:
- sched_ext
title: 'sched_ext: Prefer ___v2 kfunc names in compat.bpf.h'
layout: article
---

## TL;DR

本文为增量更新，完整脉络见下。

- <a class="article-ref" href="/lkm/2026/11/21/sched-20261121-011-sched-ext-prefer-v2-kfunc-names-in-compat-bpf-h.html">sched-20261121-011</a>：Ihor Solodrai 的 bpf-next v2 系列之 2/6：配合 libbpf「按原型选 kfunc 变体」的新行为，让 `compat.bpf.h` 优先解析 `___v2` kfunc 名，避免 wrapper 悄悄回退到 `___v1`（如 `scx_bpf_dsq_move_to_local()` 丢掉 `enq_flags`）；bpf-ci 指出 `__COMPAT_scx_bpf_reenqueue_local_from_anywhere()` 仍只查 `___v2___compat`，新版 libbpf 下可能在 v6.19+ 内核上错误返回 false，静默禁用 scx_qmap 的 sched_switch 重入队。
- <a class="article-ref" href="/lkm/2026/11/25/sched-20261125-010-sched-ext-prefer-v2-kfunc-names-in-compat-bpf-h.html">sched-20261125-010</a>：v3 发出（bpf-next v3 2/6）——按 bpf-ci 意见补齐 `__COMPAT_scx_bpf_reenqueue_local_from_anywhere()` 与 `scx_bpf_reenqueue_local()`/`scx_bpf_reenqueue_local_from_anywhere()` 的 `___v2` 探测与调用路径，并加 `barrier_var(v2)` 防止 clang 把两个 ksym 地址判断折成按位或；`compat.bpf.h` 多处 wrapper 改为先试 `___v2` 再回退 `___v2___compat`；当日无新评审。
- <a class="article-ref" href="/lkm/2026/12/11/sched-20261211-006-sched-ext-prefer-v2-kfunc-names-in-compat-bpf-h.html">sched-20261211-006</a>：v4 发出（bpf-next v4 2/6，`<20261210203257.11814-3-ihor.solodrai@linux.dev>`）——机制与 v3 一致并更新注释说明：先试 `___v2` 名，带「丢弃内核函数最后后缀、按原型选变体」补丁的新 libbpf 可按原型解析；旧 libbpf 因无后缀 kfunc 原型不同而解析不到，只能通过额外 `___compat` 后缀解析 `___v2___compat`；v4 cover 与其它 patch 未在当日缓存，无新评审。
- sched-20261212（今天）：**Andrii Nakryiko（bpf 维护者）在 v4 patch 2/6 线程回复，转向 sched_ext 维护者 Tejun Heo 询问「are you ok with these changes (and them going through bpf-next)? ack?」**——即 bpf 维护者侧认可由 bpf-next 路径收取这组 compat.bpf.h 改动，但需要 Tejun 对改动本身与「经 bpf-next 合入」的确认；本日缓存无 Tejun 回复、无新版本。

## 背景与问题

（承接 <a class="article-ref" href="/lkm/2026/11/21/sched-20261121-011-sched-ext-prefer-v2-kfunc-names-in-compat-bpf-h.html">sched-20261121-011</a>、<a class="article-ref" href="/lkm/2026/11/25/sched-20261125-010-sched-ext-prefer-v2-kfunc-names-in-compat-bpf-h.html">sched-20261125-010</a>、<a class="article-ref" href="/lkm/2026/12/11/sched-20261211-006-sched-ext-prefer-v2-kfunc-names-in-compat-bpf-h.html">sched-20261211-006</a>）`compat.bpf.h` 声明 `scx_bpf_dsq_insert___v2___compat` 等名字；libbpf 会丢掉声明最后的 `___` 后缀并精确查找其余部分，从而解析出内核的 `___v2` kfunc。系列下一个 patch 让 libbpf 也丢掉内核函数名最后的后缀、按原型选择变体；于是 `___v2___compat` 名字解析不到任何东西，wrapper 静默回退到 `___v1` kfunc（例如 `scx_bpf_dsq_move_to_local()` 会丢掉 `enq_flags`）。若 `__COMPAT_scx_bpf_reenqueue_local_from_anywhere()` 只检查 `___v2___compat`，新版 libbpf 在 v6.19+ 内核上该谓词会返回 false，导致 `scx_qmap` 的 `qmap_sched_switch()` 重入队被静默关闭；若用 `||` 直接组合两个 `bpf_ksym_exists()`，clang 可能折叠为两个 ksym 地址的按位或，verifier 会拒绝。v4 补丁正文再次明确兼容策略：新版 libbpf（带系列下一 patch）按原型解析 `___v2` 名；旧 libbpf 对 `___v2` 名解析不到（无后缀 kfunc 原型不同），但仍会解析随后存在的 `___v2___compat` 名，因此「先试 `___v2`、再回退 `___v2___compat`」同时服务两代 libbpf。今天的讨论焦点从技术细节转为**合入路径**：这些改动位于 sched_ext 的 BPF 侧头文件 `tools/sched_ext/include/scx/compat.bpf.h`，归 sched_ext 维护者 Tejun 管理，而该系列属于 bpf-next 补丁集（其余 5 patch 主要在 libbpf/bpf 侧）；Andrii 需要 Tejun 对「改动内容」与「经 bpf-next 收取」双重点头。

## 技术方案

（承接 <a class="article-ref" href="/lkm/2026/11/21/sched-20261121-011-sched-ext-prefer-v2-kfunc-names-in-compat-bpf-h.html">sched-20261121-011</a>、<a class="article-ref" href="/lkm/2026/11/25/sched-20261125-010-sched-ext-prefer-v2-kfunc-names-in-compat-bpf-h.html">sched-20261125-010</a>、<a class="article-ref" href="/lkm/2026/12/11/sched-20261211-006-sched-ext-prefer-v2-kfunc-names-in-compat-bpf-h.html">sched-20261211-006</a>）改动集中在 `tools/sched_ext/include/scx/compat.bpf.h`：先尝试 `___v2` 名字，带新 patch 的 libbpf 按原型解析它们；旧 libbpf 因无后缀 kfunc 原型不同而解析不到、仍解析随后跟的 `___v2___compat` 名字。v3 已补齐 `___v2` 声明（如 `bool scx_bpf_dsq_move_to_local___v2(u64 dsq_id, u64 enq_flags) __ksym __weak;`、`void scx_bpf_reenqueue_local___v2(void) __ksym __weak;`）、wrapper 优先级 `___v2` → `___v2___compat` → `___v1` → 旧 helper、`barrier_var(v2)` 防折叠，以及 reenqueue 相关的 `___v2` 探测/调用路径；v4 保持同一机制并更新兼容推理注释（「Older libbpf can resolve scx_bpf_dsq_insert___v2() only through the extra ___compat suffix.」等）。

**今天无新代码/方案变化**：Andrii Nakryiko 只回复「Tejun, are you ok with these changes (and them going through bpf-next)? ack?」，没有提出技术修改；本日缓存未含该系列其余 5 个 patch（特别是 libbpf 侧按原型选变体的 patch）的正文或 v4 cover。

## 版本演进与当前进展

*current_version: v4（2026-12-11/12 收到，`<20261210203257.11814-3-ihor.solodrai@linux.dev>`，bpf-next v4 之 2/6）*。

- v2（2026-11-21，`<20261121003403.2928928-3-ihor.solodrai@linux.dev>`）：改 `compat.bpf.h` 优先解析 `___v2`；bpf-ci 指出 `reenqueue_local_from_anywhere` 遗漏与两个 ksym 检查应分开分支。
- v3（2026-11-25，`<20261124224811.16134-3-ihor.solodrai@linux.dev>`）：补齐遗漏与 `barrier_var` 防折叠；当日无新评审。
- v4（2026-12-11，`<20261210203257.11814-3-ihor.solodrai@linux.dev>`）：机制与 v3 一致、更新注释；12-11 文章判断等待 bpf 维护者收取（<a class="article-ref" href="/lkm/2026/12/11/sched-20261211-006-sched-ext-prefer-v2-kfunc-names-in-compat-bpf-h.html">sched-20261211-006</a>）。
- **2026-12-12（今天）**：Andrii Nakryiko 回复 v4 patch 2/6，向 Tejun Heo 询问是否接受这些改动以及是否可经 bpf-next 合入（`ack?`）；本日缓存无 Tejun 回复、无 v5。

## Maintainer 意见与讨论焦点

- **Andrii Nakryiko（bpf 维护者）**：今天在 v4 patch 2/6 线程向 Tejun 发问——「Tejun, are you ok with these changes (and them going through bpf-next)? ack?」；表明 bpf 侧没有提出新的技术异议，关键卡在 sched_ext 维护者是否接受改动内容与经 bpf-next 路径收取（因为文件在 `tools/sched_ext/` 下但系列属 bpf-next，涉及两套维护树/流程）。
- **Tejun Heo（sched_ext 维护者）**：**本日尚未回复**；此前 12-11 文章记录中，本系列也无 Tejun 表态。
- **bpf-ci（CI 机器人，非维护者）**：v2 时指出 `__COMPAT_scx_bpf_reenqueue_local_from_anywhere()` 只顾 `___v2___compat` 的问题与 `||` 折叠风险，v3 已按建议修复。
- 无 NAK；未决焦点：① Tejun 是否 ack 改动与经 bpf-next 合入；② 同系列其余 5 个 patch（尤其 libbpf 侧按原型选变体）的评审与合入进度未在今日缓存中；③ `compat.bpf.h` 其余类似谓词是否还有只查 compat 名的遗漏（尚无维护者确认）。

## 合入评估

*likelihood=medium*。技术方案已稳定（v3 修掉 bpf-ci 两处意见、v4 保持机制并补注释），bpf 维护者 Andrii 已进入向 Tejun 确认合入路径的阶段，说明 bpf 侧无阻塞；但该系列跨 sched_ext 与 bpf-next 两个维护域，仍需 Tejun 对改动本身与经 bpf-next 收取的明确 ack，且本日仅收到这一封确认请求、无新 patch/版本、其余 5 patch 状态未在缓存。*blocking_issues*：① 等待 Tejun Heo 的 ack（内容 + bpf-next 路径）；② 同系列其余 5 个 patch（libbpf 原型选择等）需一起推进，未在今日缓存；③ `compat.bpf.h` 其它谓词是否仍有遗漏未获维护者确认；④ v4 相对 v3 的完整 cover/变更点未在缓存。*next_action*：Tejun 回复 Andrii 是否 ack；若 ack，系列经 bpf-next 收取（其余 5 patch 一并）；作者可顺手自查同类 `___v2___compat` 谓词。

## 效果评估

无性能数据；价值在兼容层正确性——避免新版 libbpf 下 wrapper 无声回退到旧 kfunc 语义（丢参数）并避免 `scx_qmap` 重入队被静默禁用。本日邮件无测试输出或新数字。

## 我可以参与的点

- **review**：核对 `compat.bpf.h` 其余 `___v2___compat` 谓词是否还有只查 compat 名、未查 `___v2` 名的遗漏，并确认 `barrier_var` 用法在所有 clang 版本/优化级别下阻止折叠。
- **testing**：分别用新旧 libbpf 编译并在 v6.19+ 与旧内核上运行 `scx_qmap`/使用 `scx_bpf_dsq_move_to_local()` 的 BPF scheduler，验证无 `enq_flags` 参数丢失与重入队被静默关闭问题。
- **discussion**：在列表支持 Andrii 的请求并提醒跨树流程细节（sched_ext 文件经 bpf-next 收取时的 ACK/Signed-off-by 机制），帮助 Tejun 尽快回复。

## 参考链接

- Andrii Nakryiko 询问 Tejun ack（今天）: https://lore.kernel.org/all/CAEf4Bzbe=y4Xow6z7ZwA5FOiBr2Le1q8fYgQCuD+wfbiOkUUUA@mail.gmail.com/
- v4 patch 2/6（被回复）: https://lore.kernel.org/all/20261210203257.11814-3-ihor.solodrai@linux.dev/
- v4 thread root / cover（不在今日缓存）: https://lore.kernel.org/all/20261210203257.11814-1-ihor.solodrai@linux.dev/
- v3 patch 2/6: https://lore.kernel.org/all/20261124224811.16134-3-ihor.solodrai@linux.dev/
- v2 patch 2/6: https://lore.kernel.org/all/20261121003403.2928928-3-ihor.solodrai@linux.dev/
- tip-bot commit / stable backport: 未获取到
