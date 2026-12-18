---
id: sched-20261203-013
date: '2026-12-03'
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
- Frederic Weisbecker
- Hannes Reinecke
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
    齐全（v16 msgid 未获取到）
  review_outcome: 当日缓存无对 4/9 的新讨论；系列整体评审状态未获取到
- version: v17
  msgid: <20261129045436.255364-5-atomlin@atomlin.com>
  date: '2026-11-29'
  summary: 作为 multiqueue CPU isolation v17 第 04/10 补丁出现；同 2 行 if (!*str) break;，Fixes/Cc
    stable/Reviewed-by 保留
  review_outcome: 11-30 Frederic 给 R-b 并要求拆出单独发送，作者同意；12-03 Hannes Reinecke 在 thread
    回帖确认
upstream_commit: null
fixes_commit: 3662daf023500
merged_branch: null
merge_assessment:
  likelihood: high
  blocking_issues:
  - 作者尚未发出独立 fix 版本（需带三位 R-b、Fixes 与 Cc stable）
  - 独立版发出后需 sched 维护者收取并进 stable
  - v17 其余 9 个补丁在修复拆出后的 rebase 未见进展
  next_action: Aaron 发出独立 fix 补丁；sched 维护者走 sched/urgent 收取并送 stable
contribution_opportunities:
- kind: testing
  description: CONFIG_KASAN 内核用无尾随逗号 isolcpus= 未知 flag 启动，回帖复现前后结果
- kind: review
  description: 核对独立版保留三位 R-b、Fixes 与 Cc stable，以及 bisect 基线
- kind: discussion
  description: 协助说明 v17 系列其余 9 个补丁在修复拆出后的 rebase 方式
generated_at: '2026-12-03T23:59:00+08:00'
source_email_count: 1
related_articles:
- sched-20260910-015
- sched-20260911-001
- sched-20261129-007
- sched-20261130-004
tags:
- affinity
- topology
- nohz
title: 'sched/isolation: Prevent out-of-bounds read in isolcpus= boot parameter parser'
layout: article
---

## TL;DR

本文为增量更新，完整脉络见下。

- <a class="article-ref" href="/lkm/2026/09/10/sched-20260910-015-sched-isolation-prevent-out-of-bounds-read-in-isolcpus-boot.html">sched-20260910-015</a>：这不是技术讨论，而是一次**处置方式的变更通知**：Aaron Tomlin 的 `isolcpus=` 解析器越界读修复自 2026-05-23 发出、经 Valentin Schneider 评审后至今无进展，作者宣布放弃单独推进，把它作为前置补丁折叠进即将到来的 multiqueue CPU isolation 系列 v16，并承诺保留 Valentin 的 `Reviewed-by`、`Fixes:` 标签与 `Cc: stable`。值得关注的是「一个已获 R-b、需要进 stable 的小修复被绑上大系列」的处置方式本身。
- <a class="article-ref" href="/lkm/2026/09/11/sched-20260911-001-sched-isolation-prevent-out-of-bounds-read-in-isolcpus-boot.html">sched-20260911-001</a>：Aaron Tomlin 修复 isolcpus= 启动参数解析器在字符串末尾无尾随逗号时的越界读（2 行加一个边界检查）。独立投递的修复已折叠进 multiqueue CPU isolation v16 系列，当日缓存收到 v16 的 patch 4/9 全文，此前缺失的补丁正文（diff、Fixes、Cc stable、Reviewed-by）现在全部可核对。
- <a class="article-ref" href="/lkm/2026/11/29/sched-20261129-007-sched-isolation-prevent-out-of-bounds-read-in-isolcpus-boot.html">sched-20261129-007</a>：修复以 `[PATCH v17 04/10]` 出现在 multiqueue CPU isolation v17 系列中（msgid `<20261129045436.255364-5-atomlin@atomlin.com>`）。补丁正文完整入缓存：仅在 `housekeeping_isolcpus_setup()` 的 `pr_info("isolcpus: Skipped unknown flag %.*s\n", ...)` 之后加 `if (!*str) break;`（`kernel/sched/isolation.c` +2），保留 `Fixes: 3662daf023500`、`Cc: stable@vger.kernel.org`、`Reviewed-by: Valentin Schneider <vschneid@redhat.com>`；本日缓存未见对 v17 系列的新评审或 cover letter。
- <a class="article-ref" href="/lkm/2026/11/30/sched-20261130-004-sched-isolation-prevent-out-of-bounds-read-in-isolcpus-boot.html">sched-20261130-004</a>：**Frederic Weisbecker 给出 `Reviewed-by`，但要求把这个修复从 10 补丁系列中拆出来单独作为 fix 发送**——「Reviewed-by: Frederic Weisbecker ... But this should be sent seperately as a fix.」；Aaron Tomlin 回复同意「I will drop this patch from the series and post it separately.」至此该 2 行修复回到独立修复路径。
- sched-20261203（今天）：**Hannes Reinecke 在 v17 04/10 线程上回复确认（附 `Cheers, Hannes`，其回复引用了带 `Reviewed-by: Hannes Reinecke <hare@kernel.org>` 的补丁正文）**，即再增加一位资深 reviewer 的认可；本日缓存仍未见 Aaron Tomlin 发出独立 fix 版本，也无 sched 维护者收取记录。

## 背景与问题

（承接 <a class="article-ref" href="/lkm/2026/09/10/sched-20260910-015-sched-isolation-prevent-out-of-bounds-read-in-isolcpus-boot.html">sched-20260910-015</a> / <a class="article-ref" href="/lkm/2026/09/11/sched-20260911-001-sched-isolation-prevent-out-of-bounds-read-in-isolcpus-boot.html">sched-20260911-001</a> / <a class="article-ref" href="/lkm/2026/11/29/sched-20261129-007-sched-isolation-prevent-out-of-bounds-read-in-isolcpus-boot.html">sched-20261129-007</a> / <a class="article-ref" href="/lkm/2026/11/30/sched-20261130-004-sched-isolation-prevent-out-of-bounds-read-in-isolcpus-boot.html">sched-20261130-004</a>）

`isolcpus=` 是启动期解析的内核命令行参数，由 `kernel/sched/isolation.c` 的 `housekeeping_isolcpus_setup()` 处理，解析结果决定 housekeeping cpumask（哪些 CPU 被排除在调度域/nohz/managed irq 之外）。

`housekeeping_isolcpus_setup()` 解析 `isolcpus=` 时假设各 flag 以逗号分隔。若最后一个子参数（合法或非法，如 `isolcpus=unknown`）后面没有逗号，`strncmp` 严格匹配失败后落入「跳过未知子参数」的兜底 for 循环：该循环消费字符直到逗号或 `'\0'`，终止时 `str` 恰好停在字符串结尾的 NULL 上；循环之后代码无条件执行 `str++`，指针越过字符串进入未初始化内存，外层 `while (isalpha(*str))` 随后读取越界数据，可能导致未定义行为或启动异常。

按补丁正文描述：内层循环有两个终止条件（逗号或 `'\0'`），前三个已知分支 `str += N` 已把逗号算进去，停在 `\0` 时外层循环会正常退出；但未知子参数分支收尾是无条件 `str++`，它假定内层循环一定停在逗号上。当命令行以未知 flag 结尾且无尾随逗号时，`str++` 把指针推到终止符之后，紧接着 `while (isalpha(*str))` 读到字符串边界外的一个字节；若相邻字节恰好是字母，解析器会继续读垃圾数据。问题由 sashiko-bot 报告，`Fixes: 3662daf023500 ("sched/isolation: Allow "isolcpus=" to skip unknown sub-parameters")` 并 `Cc: stable`。

## 技术方案

补丁仅 2 行（`kernel/sched/isolation.c`，+2）：在内层循环与 `str++` 之间加 `if (!*str) break;`——到达字符串末尾时干净退出解析循环，不再越过 NULL 终结符。v17 04/10 的完整 diff：

```c
 		}

 		pr_info("isolcpus: Skipped unknown flag %.*s\n", len, par);
+		if (!*str)
+			break;
 		str++;
 	}
```

补丁说明：`The "isolcpus=" boot parameter parser in housekeeping_isolcpus_setup() contains an out-of-bounds memory read bug when handling unterminated flags.`……`Fix this by adding a bounds check immediately before the pointer increment. This ensures the parsing loop cleanly terminates when reaching the end of the boot parameter string.`

补丁保留元数据：`Fixes: 3662daf023500`、`Cc: stable@vger.kernel.org`、`Reviewed-by: Valentin Schneider <vschneid@redhat.com>`、`Signed-off-by: Aaron Tomlin <atomlin@atomlin.com>`；11-30 追加 `Reviewed-by: Frederic Weisbecker`，今日线程中 Hannes Reinecke 的 `Reviewed-by` 亦在引用正文内。

## 版本演进与当前进展

*current_version: v17（修复作为 multiqueue CPU isolation v17 系列的 patch 04/10，2026-11-29，`<20261129045436.255364-5-atomlin@atomlin.com>`；补丁本体为原作者 v1 的 2 行改动）*。

- v1（2026-05-23，独立投递，`<20260523210214.593704-1-atomlin@atomlin.com>`）：修复越界读，Valentin Schneider 给出 `Reviewed-by`，长期无进展。
- v16（2026-09-10，系列 patch 4/9）：修复折叠进 multiqueue CPU isolation 系列，补丁正文首次可见。
- v17（2026-11-29）：修复随系列更新到 v17（04/10），正文与元数据保持一致。
- 11-30：Frederic Weisbecker 给 `Reviewed-by` 并要求拆出单独作为 fix 发送；Aaron 同意从系列删除并单独投递（<a class="article-ref" href="/lkm/2026/11/30/sched-20261130-004-sched-isolation-prevent-out-of-bounds-read-in-isolcpus-boot.html">sched-20261130-004</a>）。
- **2026-12-03（今天）**：Hannes Reinecke 在该线程回复（引用 v17 04/10 补丁正文并附 `Cheers, Hannes`，表示认可/确认其 `Reviewed-by`）；独立 fix 版本仍未发出，无新代码。

## Maintainer 意见与讨论焦点

- **Frederic Weisbecker（sched/isolation 维护者，11-30）**：给出 `Reviewed-by` 并要求独立发送（「But this should be sent seperately as a fix.」），作者已同意拆出。
- **Valentin Schneider**：早在独立投递阶段已给 `Reviewed-by`，v16/v17 保留。
- **Hannes Reinecke**：其 `Reviewed-by: Hannes Reinecke <hare@kernel.org>` 出现在补丁引用正文中，今日回帖「Cheers, Hannes」再次确认支持。
- **Aaron Tomlin（作者）**：已承诺把补丁从系列中删除并单独投递；本日尚未见新的独立 patch 邮件。
- 无 NAK、无分歧；唯一未解决事项是流程性的：独立 fix 版本尚未实际发出/被 sched 维护者收取。

## 合入评估

*likelihood=high*。修复本体已获三位资深贡献者/维护者的 `Reviewed-by`（Valentin Schneider、Frederic Weisbecker、今日确认的 Hannes Reinecke），带 `Fixes:` 与 `Cc: stable`，改动仅 2 行且在启动期解析路径；此前唯一的流程障碍（被绑在持续迭代的 10 补丁大系列上）已由 Frederic 的要求与作者同意拆出解决。

*blocking_issues*：
- 作者尚未发出独立的 fix 版本（需带上三位 reviewer 的 R-b、`Fixes: 3662daf023500` 与 `Cc: stable`）；
- 独立版发出后需 sched 维护者收取并进入 stable；
- v17 系列其余 9 个补丁在修复拆出后的 rebase 未见进展（本日缓存未获取到）。

*next_action*：Aaron Tomlin 发出独立 `[PATCH]` 修复；sched 维护者走 `sched/urgent` 收取并送 stable。

## 效果评估

暂无效果数据：线程内没有复现报告或启动异常日志；属 `isolcpus=` 启动期解析边界修复，不涉及性能。KASAN 复现等原始报告细节未获取到（仅见补丁正文与 Reported-by 背景说明）。今日 Hannes 的回复亦无新增测试数据。

## 我可以参与的点

- **testing**：在开启 `CONFIG_KASAN` 的内核上用 `isolcpus=<未知flag>`（不带尾随逗号，如 `isolcpus=unknown`）及合法尾 flag 启动，确认修复前是否报越界读、修复后是否干净，把结果回帖到独立 patch 线程（该线程仍缺人类复现数据）。
- **review**：核对独立版是否完整保留 Valentin/Frederic/Hannes 三位 `Reviewed-by`、`Fixes: 3662daf023500` 与 `Cc: stable`，以及 bisect 基线是否需要因从 v17 拆出而调整。
- **discussion**：若独立版与仍在途的 multiqueue CPU isolation v17 系列有文本冲突，协助作者说明 v17 其余 9 个补丁如何 rebase。

## 参考链接

- Hannes Reinecke 今日回复: https://lore.kernel.org/all/b8729f7f-a273-4f53-bd46-c69aa8e5d72e@suse.de/
- v17 04/10 补丁: https://lore.kernel.org/all/20261129045436.255364-5-atomlin@atomlin.com/
- v17 cover: https://lore.kernel.org/all/20261129045436.255364-1-atomlin@atomlin.com/
- Frederic Weisbecker Reviewed-by 与拆分要求（11-30）: https://lore.kernel.org/all/awydEtc72pVlMgip@pavilion.home/
- Aaron Tomlin 回复（11-30）: https://lore.kernel.org/all/qqefy7igvkojp7dep5c24g6p4y3oeu5m5essjghdtzbysmlkxe@tfbwuelgvbev/
- v16 4/9 补丁、v1 原独立修复、处置通知、Valentin Schneider 评审: 未获取到（历史邮件缓存已清理，仅存于前序文章记录）
- Fixes 指向: 3662daf023500（"sched/isolation: Allow \"isolcpus=\" to skip unknown sub-parameters"，hash 取自补丁正文）
