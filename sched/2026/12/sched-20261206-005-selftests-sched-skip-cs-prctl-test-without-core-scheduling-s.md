# selftests/sched: skip cs_prctl_test without core scheduling support

## TL;DR
Qiliang Yuan 发单补丁修 `tools/testing/selftests/sched/cs_prctl_test` 在无 SMT 或未启用 `CONFIG_SCHED_CORE` 的机器上误报失败的问题：`PR_SCHED_CORE` 在 SMT 未激活时返回 `ENODEV`、在未编译 core scheduling 时返回 `EINVAL`，测试原先不检查直接运行并在任何此类机器上失败。补丁在测试开头读取自身的 core-sched cookie，遇到 `ENODEV` 或 `EINVAL` 以 `KSFT_SKIP` 退出并说明原因，其他错误仍视为失败；同时注明此前 Sinadin Shan 与 Yifei Liu 的两版修复为何未被合并。`Fixes: 9f26990074931`"kselftest: Add test for core sched prctl interface"。v1 当日发出，无回复。

## 背景与问题
`PR_SCHED_CORE` 的可用性依赖运行环境与内核配置：

- SMT 未激活（非 core sched 系统）时 `PR_SCHED_CORE` 返回 `ENODEV`；
- 内核未编译 `CONFIG_SCHED_CORE` 时返回 `EINVAL`。

这两种情况下 core scheduling 根本无法测试，但 `cs_prctl_test` 不做任何检查就直接运行，于是在任何无 SMT 或该配置关闭的机器上都报告测试失败。作者在提交信息中给出实际输出：

```
Not a core sched system
tid=2445, / tgid=2445 / pgid=2445: ffffffffffffffff
...
(283) FAILED: get_cs_cookie(0) == 0
...
(cs_prctl_test.c:287) - core_sched create failed -- PGID: Invalid argument
```

修复动机是把这类环境正确识别为「不支持/不适用」并 skip，而不是让 selftest 持续产生假失败。此前已有两版尝试：

1. Sinadin Shan（`20250225200910.260569-3-sinadin.shan@oracle.com`）：以 `pid_max + 1` 探测，并把除 `ESRCH` 外任何错误都当成不支持；
2. Yifei Liu（`20251120230235.2857291-1-yifei.l.liu@oracle.com`）：报告 skip 后返回 1，runner 仍把它计为失败，且未覆盖未编译 `CONFIG_SCHED_CORE` 的内核。

两者均未被合并。

## 技术方案
单补丁（`tools/testing/selftests/sched/cs_prctl_test.c` +23 行）：

- 增加 `#include <linux/types.h>` 与 `#include "../kselftest.h"`。
- 新增 `check_core_sched()`，在 `main()` 中（处理完 keypress/delay 后、`srand(time(NULL))` 及进入独立进程组之前）调用：

```
/* Skip unless this kernel can do core scheduling on this machine */
static void check_core_sched(void)
{
	/* Keep it aligned or PR_SCHED_CORE_GET fails with EINVAL */
	__aligned_u64 cookie;

	if (!prctl(PR_SCHED_CORE, PR_SCHED_CORE_GET, 0, PIDTYPE_PID,
		   (unsigned long)&cookie))
		return;

	if (errno == ENODEV)
		ksft_exit_skip("core scheduling needs SMT, which is not active\n");
	if (errno == EINVAL)
		ksft_exit_skip("core scheduling is not supported (CONFIG_SCHED_CORE)\n");

	handle_error("core_sched get failed");
}
```

设计要点：

- 直接读取**测试自身**的 cookie（`PR_SCHED_CORE_GET` 对自己、`PIDTYPE_PID`），不需要另外构造探测进程；
- 使用 `__aligned_u64 cookie` 保持对齐（否则 `PR_SCHED_CORE_GET` 会以 `EINVAL` 失败，导致与「不支持」混淆）；
- 仅在 `ENODEV`（SMT 未激活）与 `EINVAL`（未编译 `CONFIG_SCHED_CORE`）时 `ksft_exit_skip()`，并在消息中区分两种原因；其它错误仍走 `handle_error()` 视为测试失败；
- 相比前两版：不依赖 `pid_max+1` 探测，也不会在 skip 后返回非零被 runner 计为失败。

## 版本演进与当前进展
*current_version: v1（2026-12-06，`<20261206-fix-selftests-sched-cs-prctl-skip-v1-1-b8bf6e7cd711@linux.dev>`，单补丁）*。

- 2026-12-06：v1 首发，基础版本 `base-commit: d14d00a5fea1ee2540be6a2238314b7ba1e41f86`，`change-id: 20261206-fix-selftests-sched-cs-prctl-skip-...`；当日缓存内无回复、无 review。

## Maintainer 意见与讨论焦点
本日未获取到任何维护者或社区成员的回复。历史背景（提交信息所述）：Sinadin Shan 与 Yifei Liu 曾分别提交同类修复，均未合入；作者在提交信息中明确对比了两版缺陷（一版返回 1 被 runner 计失败且不覆盖 `!CONFIG_SCHED_CORE`，另一版以 `pid_max+1` 探测并把非 `ESRCH` 错误全当不支持），本补丁以更精确的 `ENODEV`/`EINVAL` 区分作为改进点。尚无争议；可能被问及的点：

- 对 `EINVAL` 的归因是否可能与其他参数/对齐错误（如字节序、cookie 对齐）混淆——补丁用 `__aligned_u64` 规避；
- 是否希望在 kernel 无 `CONFIG_SCHED_CORE` 时直接不编译该测试（Makefile 层面），而非运行时 skip；缓存内无人提出。

## 合入评估
*likelihood=medium*。修复点明确、改动小且精确，正确处理了前两版未合入的两个缺陷（skip 返回码与 `!CONFIG_SCHED_CORE` 覆盖）；但当日零 review，且属于 selftests/sched 维护者审核范围，前两版未合入的历史也说明可能存在未明说的接受门槛。*blocking_issues*：① 尚无 review/acked-by；② 需确认在 `CONFIG_SCHED_CORE=y` 但 SMT 未激活（`ENODEV`）与未编译（`EINVAL`）之外的其他返回码是否确实不应 skip；③ 需 selftests 维护者确认 `KSFT_SKIP` 行为在 runner 下的计数。*next_action*：等待 selftests/sched 维护者 review；如维护者倾向编译期排除，作者可补 Makefile 条件。

## 效果评估
无性能数据。修复效果为功能正确性：在无 SMT 或未编译 `CONFIG_SCHED_CORE` 的机器上，`cs_prctl_test` 从「误报 FAILED / core_sched create failed -- PGID: Invalid argument」变为输出 `KSFT_SKIP` 并说明缺少 SMT 或 `CONFIG_SCHED_CORE`；实际硬件测试结果邮件未给出。

## 我可以参与的点
- **testing**：在三类环境验证——`CONFIG_SCHED_CORE=y` 且 SMT 激活（应正常跑完）、`CONFIG_SCHED_CORE=y` 但 SMT 关闭（应 skip 且提示 SMT）、`CONFIG_SCHED_CORE=n`（应 skip 且提示 CONFIG），并确认 `kselftest` runner 把 skip 计为 skip 而非 fail。
- **review**：核对 `check_core_sched()` 插入位置（在进入独立进程组/修改调度属性之前）、`__aligned_u64` 与 `EINVAL` 归因、以及不应 skip 的错误路径是否仍能失败。
- **discussion**：在列表回应「运行时 skip vs. Makefile 排除」的取舍，说明前两版失败原因与当前方案差异。

## 参考链接
- 补丁: https://lore.kernel.org/all/20261206-fix-selftests-sched-cs-prctl-skip-v1-1-b8bf6e7cd711@linux.dev/
- 此前尝试 [1]（Sinadin Shan，提交信息引用）: https://lore.kernel.org/r/20250225200910.260569-3-sinadin.shan@oracle.com
- 此前尝试 [2]（Yifei Liu，提交信息引用）: https://lore.kernel.org/r/20251120230235.2857291-1-yifei.l.liu@oracle.com
- Fixes 指向的引入 commit `9f26990074931`: 未获取到（邮件仅给出 hash 与 subject）
- tip-bot commit: 未获取到
- stable backport: 未获取到

---
id: sched-20261206-005
date: '2026-12-06'
subject: "selftests/sched: skip cs_prctl_test without core scheduling support"
subsystem: sched
type: fix
status: under_review
severity: low
thread_root_msgid: "<20261206-fix-selftests-sched-cs-prctl-skip-v1-1-b8bf6e7cd711@linux.dev>"
lore_url: "https://lore.kernel.org/all/20261206-fix-selftests-sched-cs-prctl-skip-v1-1-b8bf6e7cd711@linux.dev/"
authors: [Qiliang Yuan]
maintainers_involved: []
current_version: v1
patch_series:
  - version: v1
    msgid: "<20261206-fix-selftests-sched-cs-prctl-skip-v1-1-b8bf6e7cd711@linux.dev>"
    date: '2026-12-06'
    summary: "增加 check_core_sched()：读取自身 PR_SCHED_CORE_GET cookie，ENODEV/EINVAL 时 ksft_exit_skip 并区分原因，其他错误仍失败；修复前两版尝试的返回码与 CONFIG_SCHED_CORE 覆盖问题"
    review_outcome: "v1 刚发出，暂无 review 意见"
upstream_commit: null
fixes_commit: "9f26990074931"
merged_branch: null
merge_assessment:
  likelihood: medium
  blocking_issues:
    - "尚无 review/acked-by（selftests/sched 维护者未表态）"
    - "需确认除 ENODEV/EINVAL 外的错误返回仍应失败、以及 runner 对 KSFT_SKIP 的计数"
    - "历史两版同类修复均未合入，可能存在其他接受门槛（如 Makefile 条件编译）"
  next_action: "等待 selftests/sched 维护者 review；若倾向编译期排除可补 Makefile 条件"
contribution_opportunities:
  - kind: testing
    description: "在 SMT 开/关与 CONFIG_SCHED_CORE=y/n 四类环境验证 skip/通过行为及 runner 计数"
  - kind: review
    description: "核对 check_core_sched() 插入位置、__aligned_u64 对齐、EINVAL 归因与其他错误路径"
  - kind: discussion
    description: "回应运行时 skip 与 Makefile 排除的取舍，说明前两版差异"
generated_at: "2026-12-06T23:55:00+08:00"
source_email_count: 1
related_articles: []
tags: [core_sched, hyperthreading]
---
