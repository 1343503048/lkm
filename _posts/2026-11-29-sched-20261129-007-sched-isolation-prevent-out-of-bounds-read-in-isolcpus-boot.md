---
id: sched-20261129-007
date: '2026-11-29'
subject: 'sched/isolation: Prevent out-of-bounds read in isolcpus= boot parameter
  parser'
subsystem: sched
type: fix
status: under_review
severity: low
thread_root_msgid: <20261129045436.255364-1-atomlin@atomlin.com>
lore_url: https://lore.kernel.org/all/20261129045436.255364-5-atomlin@atomlin.com/
authors:
- Aaron Tomlin
maintainers_involved:
- Valentin Schneider
current_version: v17
patch_series:
- version: v1
  msgid: null
  date: '2026-05-23'
  summary: 独立投递修复 isolcpus= 解析器越界读；获 Valentin Reviewed-by（v1 原始 msgid 未获取到，历史缓存已清理）
  review_outcome: Valentin 给 Reviewed-by；长期无进展，09-10 宣布折叠进 multiqueue CPU isolation
    系列
- version: v16
  msgid: null
  date: '2026-09-10'
  summary: 作为 multiqueue CPU isolation v16 第 4/9 补丁出现；2 行边界检查，R-b/Fixes/Cc stable
    齐全（v16 msgid 未获取到，历史缓存已清理）
  review_outcome: 当日缓存无对 4/9 的新讨论；系列整体评审状态未获取到
- version: v17
  msgid: <20261129045436.255364-5-atomlin@atomlin.com>
  date: '2026-11-29'
  summary: 作为 multiqueue CPU isolation v17 第 04/10 补丁出现；同 2 行 if (!*str) break;，Fixes/Cc
    stable/Reviewed-by 保留
  review_outcome: 本日缓存无新评审，v17 cover 未入缓存
upstream_commit: null
fixes_commit: 3662daf023500
merged_branch: null
merge_assessment:
  likelihood: medium
  blocking_issues:
  - 修复绑定在已迭代到 v17 的 multiqueue CPU isolation 大系列上，合入节奏受制于该系列
  - 本日缓存无 v17 cover/整体评审信息，折叠处置方式的维护者表态仍未见更新
  - 需核对 04/10 相对其他改写同一解析逻辑补丁的 bisect 顺序
  next_action: 跟踪 v17 系列评审/收取；可考虑让已获 R-b 的 2 行修复独立走 sched/urgent 再由大系列 rebase
contribution_opportunities:
- kind: testing
  description: CONFIG_KASAN 内核用无尾随逗号的 isolcpus= 未知 flag 启动，回帖复现前后结果
- kind: review
  description: 核对 v17 04/10 的 bisect 顺序与 v17 相对 v16 其他补丁变化
- kind: discussion
  description: 推动将小修复与 17 补丁大系列解耦或明确 stable 回合路径
generated_at: '2026-11-29T23:59:00+08:00'
source_email_count: 1
related_articles:
- sched-20260910-015
- sched-20260911-001
tags:
- affinity
- topology
- nohz
title: 'sched/isolation: Prevent out-of-bounds read in isolcpus= boot parameter parser'
layout: article
---

## TL;DR

本文为增量更新，完整脉络见下。

- <a class="article-ref" href="/lkm/2026/09/10/sched-20260910-015-sched-isolation-prevent-out-of-bounds-read-in-isolcpus-boot.html">sched-20260910-015</a>：这不是技术讨论，而是一次**处置方式的变更通知**：Aaron Tomlin 的 `isolcpus=` 解析器越界读修复自 2026-05-23 发出、经 Valentin Schneider 评审后至今无进展，作者宣布放弃单独推进，把它作为前置补丁折叠进即将到来的 multiqueue CPU isolation 系列 v16，并承诺保留 Valentin 的 `Reviewed-by`、`Fixes:` 标签与 `Cc: stable`。**值得关注的点恰恰是这个处置决定本身**：一个已获 R-b、需要进 stable 的小修复被绑上一个已迭代到 v16 的大系列，等于把 stable 回合时点交给了大系列的合入节奏。
- <a class="article-ref" href="/lkm/2026/09/11/sched-20260911-001-sched-isolation-prevent-out-of-bounds-read-in-isolcpus-boot.html">sched-20260911-001</a>：Aaron Tomlin 修复 isolcpus= 启动参数解析器在字符串末尾无尾随逗号时的越界读（2 行加一个边界检查）。独立投递的修复已按作者 09-10 的宣布折叠进 multiqueue CPU isolation v16 系列，当日缓存收到 v16 的 patch 4/9 全文，此前一直缺失的补丁正文（diff、Fixes、Cc stable、Reviewed-by）现在全部可核对。
- <a class="article-ref" href="/lkm/2026/11/29/sched-20261129-007-sched-isolation-prevent-out-of-bounds-read-in-isolcpus-boot.html">sched-20261129-007</a>（今天）：修复以 `[PATCH v17 04/10]` 出现在 multiqueue CPU isolation v17 系列中（msgid `<20261129045436.255364-5-atomlin@atomlin.com>`）。补丁正文再次完整入缓存：仅在 `housekeeping_isolcpus_setup()` 的 `pr_info("isolcpus: Skipped unknown flag %.*s\n", ...)` 之后加 `if (!*str) break;`（kernel/sched/isolation.c +2），保留 `Fixes: 3662daf023500`、`Cc: stable@vger.kernel.org`、`Reviewed-by: Valentin Schneider <vschneid@redhat.com>`。本日缓存未见对 v17 系列的新评审或 cover letter。

## 背景与问题

（承接 <a class="article-ref" href="/lkm/2026/09/10/sched-20260910-015-sched-isolation-prevent-out-of-bounds-read-in-isolcpus-boot.html">sched-20260910-015</a> / <a class="article-ref" href="/lkm/2026/09/11/sched-20260911-001-sched-isolation-prevent-out-of-bounds-read-in-isolcpus-boot.html">sched-20260911-001</a>）

`isolcpus=` 是启动期解析的内核命令行参数，由 `kernel/sched/isolation.c` 的 `housekeeping_isolcpus_setup()` 处理，解析结果决定 housekeeping cpumask（哪些 CPU 被排除在调度域/nohz/managed irq 之外）。

housekeeping_isolcpus_setup() 解析 isolcpus= 时假设各 flag 以逗号分隔。若最后一个子参数（合法或非法，如 `isolcpus=unknown`）后面没有逗号，strncmp 严格匹配失败后落入「跳过未知子参数」的兜底 for 循环：该循环消费字符直到逗号或 `'\0'`，终止时 str 恰好停在字符串结尾的 NULL 上；循环之后代码无条件执行 `str++`，指针越过字符串进入未初始化内存，外层 `while (isalpha(*str))` 随后读取越界数据，可能导致未定义行为或启动异常。

按 v17 补丁正文的描述：内层循环有两个终止条件（逗号或 `'\0'`），前三个已知分支 `str += N` 已把逗号算进去，所以停在 `\0` 时外层循环会正常退出；但未知子参数分支收尾是无条件 `str++`，它假定内层循环一定停在逗号上。当命令行以未知 flag 结尾且无尾随逗号时，`str++` 把指针推到终止符之后，紧接着 `while (isalpha(*str))` 读到字符串边界外的一个字节；若相邻字节恰好是字母，解析器会继续读垃圾数据，可能导致未定义行为或启动异常。问题由 sashiko-bot@kernel.org 报告，`Fixes: 3662daf023500 ("sched/isolation: Allow "isolcpus=" to skip unknown sub-parameters")` 并 `Cc: stable`。

## 技术方案

补丁仅 2 行（`kernel/sched/isolation.c`，+2）：在内层循环与 `str++` 之间加 `if (!*str) break;`——到达字符串末尾时干净退出解析循环，不再越过 NULL 终结符。v17 04/10 的完整 diff（本日缓存）：

```c
 		}

 		pr_info("isolcpus: Skipped unknown flag %.*s\n", len, par);
+		if (!*str)
+			break;
 		str++;
 	}
```

补丁说明：`The "isolcpus=" boot parameter parser in housekeeping_isolcpus_setup() contains an out-of-bounds memory read bug when handling unterminated flags.`……`Fix this by adding a bounds check immediately before the pointer increment. This ensures the parsing loop cleanly terminates when reaching the end of the boot parameter string.`

补丁保留元数据：`Fixes: 3662daf023500`、`Cc: stable@vger.kernel.org`、`Reviewed-by: Valentin Schneider <vschneid@redhat.com>`、`Signed-off-by: Aaron Tomlin <atomlin@atomlin.com>`。

## 版本演进与当前进展

*current_version: v17（指所属 multiqueue CPU isolation 系列的版本；修复作为系列 patch 04/10，2026-11-29，`<20261129045436.255364-5-atomlin@atomlin.com>`）*。

- v1（2026-05-23，独立投递，`<20260523210214.593704-1-atomlin@atomlin.com>`）：修复越界读，Valentin Schneider 给出 Reviewed-by，长期无进展。
- v16（09-10/09-11，系列 patch 4/9，`<20260910164237.500196-5-atomlin@atomlin.com>`）：修复折叠进 multiqueue CPU isolation 系列，补丁正文首次可见，R-b/Fixes/Cc stable 齐全。
- v17（2026-11-29，今天，系列 patch 04/10）：修复随系列更新到 v17，位置为第 4 个补丁/共 10 个补丁，正文与元数据保持一致；本日缓存无新增评审、无 cover letter。

## Maintainer 意见与讨论焦点

- **Valentin Schneider**：早在独立投递阶段已给 `Reviewed-by`，v16/v17 中保留。
- 本日缓存内没有对 v17 04/10 的新讨论，也无对 v17 系列整体的新评审；v17 cover letter 与其他 9 个补丁未入本日缓存，系列整体维护者表态未获取到。
- 历史争议仍是处置方式：一个已获 R-b、带 `Fixes:` 与 `Cc: stable` 的小修复被绑定在已迭代到 17 版的大系列上（<a class="article-ref" href="/lkm/2026/09/10/sched-20260910-015-sched-isolation-prevent-out-of-bounds-read-in-isolcpus-boot.html">sched-20260910-015</a> 记录），当日无人对该流程提出改变。

## 合入评估

*likelihood=medium*。修复本身阻力极小——已有 Valentin 的 `Reviewed-by`、`Fixes:`、`Cc: stable`，改动局限在启动期一个解析函数、无功能行为变更风险，且 v17 正文再次确认两行边界检查；但合入时点仍绑定在 multiqueue CPU isolation 大系列（现已到 v17、17 补丁规模）上，大系列自身是否被接受未知。*blocking_issues*：① 修复随 17 补丁大系列走，进度取决于 v17 系列能否被 sched 维护者接受；② 本日缓存无 v17 系列 cover/评审信息，Valentin 对折叠处置的表态仍未见更新；③ 与 Fixes 指向同一解析逻辑的系列内其他补丁的 bisect 顺序需持续核对。*next_action*：跟踪 v17 系列在 sched 树的评审/收取；若希望稳定回到 stable，可考虑将已获 R-b 的 2 行修复独立走 `sched/urgent` 并让大系列 rebase。

## 效果评估

暂无效果数据：线程内没有复现报告或启动异常日志；属 `isolcpus=` 启动期解析边界修复，不涉及性能。KASAN 复现等原始报告细节未获取到（仅见补丁正文与 Reported-by 背景说明）。

## 我可以参与的点

- **testing**：在开启 `CONFIG_KASAN` 的内核上用 `isolcpus=<未知flag>`（不带尾随逗号）启动，确认修复前是否报越界读、修复后是否干净，将结果回帖到 v17 线程（该线程仍缺人类复现数据）。
- **review**：核对 v17 系列 04/10 的排序是否满足 `Fixes: 3662daf023500` 的 bisect 基线（修复应先于改写同一解析逻辑的补丁），并确认 v17 相对 v16 其他 9 个补丁的变化。
- **discussion**：在原线程/maintainer 侧推动将这个已获 R-b 的小修复与 17 补丁大系列解耦，或明确其 stable 回合路径。

## 参考链接

- v17 04/10 补丁（今天）: https://lore.kernel.org/all/20261129045436.255364-5-atomlin@atomlin.com/
- v17 cover: https://lore.kernel.org/all/20261129045436.255364-1-atomlin@atomlin.com/
- v16 4/9 补丁、v1 原独立修复、处置通知、Valentin Schneider 评审: 未获取到（历史邮件缓存已清理，仅存于前序文章记录）
- Fixes 指向: 3662daf023500（"sched/isolation: Allow \"isolcpus=\" to skip unknown sub-parameters"，hash 取自补丁正文）
