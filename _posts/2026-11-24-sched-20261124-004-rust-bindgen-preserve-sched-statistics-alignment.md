---
id: sched-20261124-004
date: '2026-11-24'
subject: 'rust: bindgen: Preserve sched_statistics alignment'
subsystem: sched
type: fix
status: under_review
severity: medium
thread_root_msgid: <20261119-fix-schedstats-bindgen-layout-v1-1-0599dd230ffd@gmail.com>
lore_url: https://lore.kernel.org/all/20261123-fix-schedstats-bindgen-layout-v3-1-ef7e83c32b42@gmail.com/
authors:
- Peder Bergan
maintainers_involved:
- Miguel Ojeda
current_version: v3
patch_series:
- version: v1
  msgid: <20261119-fix-schedstats-bindgen-layout-v1-1-0599dd230ffd@gmail.com>
  date: '2026-11-19'
  summary: --opaque-type sched_statistics 保对齐
  review_outcome: Miguel 认可 workaround，要求改 Cc stable 写法与注释
- version: v2
  msgid: <20261120-fix-schedstats-bindgen-layout-v2-1-1c42e4a996ae@gmail.com>
  date: '2026-11-20'
  summary: 补 padding 变更说明、bindgen bug 链接、stable 6.12.x、credit 报告/测试者、扩 Binder Cc
  review_outcome: Miguel 要求注释改通用措辞
- version: v3
  msgid: <20261123-fix-schedstats-bindgen-layout-v3-1-ef7e83c32b42@gmail.com>
  date: '2026-11-24'
  summary: 注释改为通用措辞覆盖列表下任意类型；其余不变
  review_outcome: 暂无新回复，等 Miguel/Tricca 收取
upstream_commit: null
fixes_commit: null
merged_branch: null
merge_assessment:
  likelihood: high
  blocking_issues: []
  next_action: 由 Miguel Ojeda/Tricca 收取 v3
contribution_opportunities:
- kind: review
  description: 确认 opaque 不破坏未来字段访问需求，核对 6.12.x 的 bindgen 版本影响
generated_at: '2026-11-25T09:00:00+08:00'
source_email_count: 1
related_articles:
- sched-20261120-012
- sched-20261121-014
tags:
- sched_debug
title: 'rust: bindgen: Preserve sched_statistics alignment'
layout: article
---

## TL;DR

本文为增量更新，完整脉络见下。

- <a class="article-ref" href="/lkm/2026/11/20/sched-20261120-012-rust-bindgen-preserve-sched-statistics-alignment.html">sched-20261120-012</a>：Peder Bergan 发 v1 修 Rust bindgen 布局 bug——`CONFIG_SCHEDSTATS=n` 时空结构体 `struct sched_statistics` 被 bindgen 丢掉对齐，导致其上 `task_struct.mm` 等字段错位（arm64 上报错位到 1168 vs C 的 1208），Rust Binder 经 `CurrentTask::mm()` 读错指针、`mmap()` 返 `-EINVAL`。补丁把 `sched_statistics` 设为 opaque 使 bindgen 采用 C 的尺寸/对齐；Miguel Ojeda review 并建议改 Cc stable 写法与注释措辞。
- <a class="article-ref" href="/lkm/2026/11/21/sched-20261121-014-rust-bindgen-preserve-sched-statistics-alignment.html">sched-20261121-014</a>：**v2 发出**——补充 bindgen 0.73.2 padding 变更如何暴露该问题、链接 bindgen bug、请求 stable 6.12.x 回退、credit Jules Mercier 报告与 OnePlus 6T 测试、扩大 Binder Cc 名单；另自查发现 bindgen 0.73.1 下 `task_struct.se` 也有 offset 错位。Miguel 再回复：其建议的注释应写成通用措辞（不点名 sched_statistics）。
- <a class="article-ref" href="/lkm/2026/11/24/sched-20261124-004-rust-bindgen-preserve-sched-statistics-alignment.html">sched-20261124-004</a>（今天）：**v3 发出**——把 `rust/bindgen_parameters` 里的注释改成通用措辞（「Making the types below opaque preserves their C alignment」，覆盖列表下方任意类型），并附 v2 链接；其余内容（`--opaque-type sched_statistics`、Reported-by/Tested-by Jules Mercier、Closes Rust-for-Linux issue #1269、Cc stable # 6.12.x）保持不变。当日缓存未见新的 review 回复，等 Miguel/Tricca 收取。

## 背景与问题

（承接 <a class="article-ref" href="/lkm/2026/11/20/sched-20261120-012-rust-bindgen-preserve-sched-statistics-alignment.html">sched-20261120-012</a> / <a class="article-ref" href="/lkm/2026/11/21/sched-20261121-014-rust-bindgen-preserve-sched-statistics-alignment.html">sched-20261121-014</a>）`CONFIG_SCHEDSTATS` 关闭时 `sched_statistics` 是空结构体但仍 cache-line 对齐；bindgen 生成空定义时丢弃该对齐，且 0.73.2 不再在 over-aligned 字段前强制补显式 padding，于是后续字段整体前移。Jules Mercier 在 arm64 上报：`task_struct.mm` 偏移 1168（当前生成）vs 1208（C 正确），Rust Binder 由此 `CurrentTask::mm()` 读错指针、`mmap()` 返 -EINVAL。Rust 无任何代码直接访问该类型字段，故设 opaque 无副作用。v3 提交信息进一步说明 bindgen 0.73.2 也停止在 over-aligned 字段前补 padding，因此 stats 之后的字段都可能错位。

## 技术方案

单补丁 `rust/bindgen_parameters`（v3 +6 行）：加 `--opaque-type sched_statistics`，使 bindgen 用 C 的 size/alignment（不展开空结构体）。v3 的改动仅为注释：把原来点名 `sched_statistics` 的说明改为通用措辞并保留 bindgen issue 链接：

```
# Bindgen omits the alignment of empty structs. Bindgen 0.73.2 also stopped
# forcing padding before over-aligned fields, so following fields can be
# misplaced. Making the types below opaque preserves their C alignment.
# https://github.com/rust-lang/rust-bindgen/issues/3549
--opaque-type sched_statistics
```

## 版本演进与当前进展

*current_version: v3（2026-11-24，`<20261123-fix-schedstats-bindgen-layout-v3-1-ef7e83c32b42@gmail.com>`，单补丁）*。

- v1（`<20261119-fix-schedstats-bindgen-layout-v1-1-0599dd230ffd@gmail.com>`）：加 `--opaque-type sched_statistics`；Miguel 要求改 Cc stable 写法与注释。
- v2（`<20261120-fix-schedstats-bindgen-layout-v2-1-1c42e4a996ae@gmail.com>`）：补 padding 变更说明、bindgen bug 链接、stable 6.12.x、credit 报告/测试者、扩 Binder Cc；Miguel 要求注释改通用措辞。
- v3（今天）：按 Miguel 意见把注释改为覆盖列表中任意类型的通用措辞（「I generalized the comment to cover any types listed below it」），并把 `Fixes:` 换成 `Closes:`/`Link:` 等标签；提交信息注明 OpenAI Codex 协助 bindgen 改动、验证与草稿。

## Maintainer 意见与讨论焦点

- **Miguel Ojeda（Rust-for-Linux 维护者，承接 <a class="article-ref" href="/lkm/2026/11/21/sched-20261121-014-rust-bindgen-preserve-sched-statistics-alignment.html">sched-20261121-014</a>）**：澄清其建议的注释应写成通用措辞（未来可能往列表加更多 case），而非点名 `sched_statistics`；并寄望 bindgen bug 尽快修复。v3 已按此改写，当日缓存无新的反对意见。
- **Jules Mercier**：Reported-by + Tested-by（arm64 布局不匹配报告者，OnePlus 6T 测试）。
- 无 NAK；方向认可，剩余只是注释措辞，v3 已落实。

## 合入评估

*likelihood=high*。Rust 侧维护者认可为合理 workaround，v3 已按 Miguel 的注释意见改为通用措辞；改动局限于 bindgen 参数文件一行 `--opaque-type` 加注释。*blocking_issues*：无硬阻塞，等 Miguel Ojeda/Tricca 收取并回复 stable 6.12.x 标签形式。*next_action*：由 Rust 维护者收取（v3 可直接应用）。

## 效果评估

作者给出布局数据：arm64 6.12.y + bindgen 0.73.2 + schedstats 关时，offset 从 1168 修正为 1208、`task_struct.pid` offset 1208→1216 与 C 一致；`CONFIG_SCHEDSTATS=y` 两种 config 均一致（承接 <a class="article-ref" href="/lkm/2026/11/20/sched-20261120-012-rust-bindgen-preserve-sched-statistics-alignment.html">sched-20261120-012</a>）。Rust Binder 的 `mmap()` -EINVAL 因读错 `mm` 指针。无性能数据。

## 我可以参与的点

- **review**：确认 `--opaque-type sched_statistics` 不破坏未来对 `sched_statistics` 内字段的（潜在）访问；核对 6.12.x 的 Rust bindgen 版本是否同样受影响。

## 参考链接

- v3 补丁: https://lore.kernel.org/all/20261123-fix-schedstats-bindgen-layout-v3-1-ef7e83c32b42@gmail.com/
- v2: https://lore.kernel.org/all/20261120-fix-schedstats-bindgen-layout-v2-1-1c42e4a996ae@gmail.com/
- v1: https://lore.kernel.org/all/20261119-fix-schedstats-bindgen-layout-v1-1-0599dd230ffd@gmail.com/
- bindgen issue: https://github.com/rust-lang/rust-bindgen/issues/3549
