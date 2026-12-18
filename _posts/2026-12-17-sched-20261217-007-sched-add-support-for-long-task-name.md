---
id: sched-20261217-007
date: '2026-12-17'
subject: 'sched: Add support for long task name'
subsystem: sched
type: feature
status: under_review
severity: none
thread_root_msgid: <20261216-tonyk-long_name-v10-0-84c6c6e7172c@igalia.com>
lore_url: https://lore.kernel.org/all/20261216-tonyk-long_name-v10-0-84c6c6e7172c@igalia.com/
authors:
- André Almeida
maintainers_involved: []
current_version: v10
patch_series:
- version: v5
  msgid: null
  date: '2026-08-27'
  summary: 6 补丁：comm 扩到 64 字节（TASK_COMM_EXT_LEN），旧 UAPI 保持 16 字节，新增 PR_{SET,GET}_EXT_NAME
    与 copy_task_comm()
  review_outcome: 零 review
- version: v6
  msgid: null
  date: '2026-09-10'
  summary: 修 security/ 编译错误、i915/blktrace 缓冲区尺寸与 KUnit 逻辑
  review_outcome: 零 review
- version: v7
  msgid: null
  date: '2026-09-11'
  summary: 修 bpf selftest 与 security/smack 编译错误
  review_outcome: 零 review
- version: v8
  msgid: <20261030-tonyk-long_name-v8-0-c9b030332254@igalia.com>
  date: '2026-10-30'
  summary: rebase 7.4、收集 tags，补充 patch 4/6 越界读解释
  review_outcome: 零 review；0-day 报 nouveau W=1 截断告警
- version: v9
  msgid: <20261205-tonyk-long_name-v9-0-98244983d8b3@igalia.com>
  date: '2026-12-05'
  summary: 7 补丁：新增处理假设 comm 为 TASK_COMM_LEN 的 prep commits，strncmp 上限卡到 TASK_COMM_LEN-1，修正
    prctl 未使用参数检查
  review_outcome: 零 review
- version: v10
  msgid: <20261216-tonyk-long_name-v10-0-84c6c6e7172c@igalia.com>
  date: '2026-12-16'
  summary: 9 补丁：适配 BPF selftests、修 prep commit 多处问题、测试 poison-fill、TASK_COMM_EXT_LEN
    改名 PR_TASK_COMM_EXT_LEN 并扩展 prctl selftest、更多接口 cap 到 TASK_COMM_LEN
  review_outcome: 今日缓存零回帖
upstream_commit: null
fixes_commit: null
merged_branch: null
merge_assessment:
  likelihood: unknown
  blocking_issues:
  - 零维护者 review（sched/core 与 tracing 侧均未表态）
  - task_struct 增大 48 字节仅有 no significant change 一句，无可复现数据
  - treewide/prep 补丁需多子系统 ack；新增 prctl UAPI 需与 man-pages/glibc 协调
  next_action: 等待维护者回帖；作者补 task_struct 尺寸与 tracing 开销数据及全量构建矩阵结果
contribution_opportunities:
- kind: testing
  description: 在 allyesconfig/allmodconfig、W=1 多架构构建 v10，汇总 comm 相关告警并回帖
- kind: review
  description: 审 PR_TASK_COMM_EXT_LEN 重命名、copy_task_comm 上限改动与 KUnit 边界覆盖
- kind: discussion
  description: 推动维护者就 task_struct +48 字节与新增 prctl 给出方向性意见
generated_at: '2026-12-17T23:59:00+08:00'
source_email_count: 2
related_articles:
- sched-20260828-009
- sched-20260911-002
- sched-20260912-010
- sched-20261031-005
- sched-20261101-009
- sched-20261206-001
tags:
- sched_debug
title: 'sched: Add support for long task name'
layout: article
---

## TL;DR
本文为增量更新，完整脉络见下。

- <a class="article-ref" href="/lkm/2026/08/28/sched-20260828-009-sched-add-support-for-long-task-name.html">sched-20260828-009</a>：André Almeida（Igalia）发出 v5，把 `struct task_struct` 的 `comm` 从 16 字节扩到 64（`TASK_COMM_EXT_LEN`），旧用户态接口保持 16 字节，仅新增 `PR_{SET,GET}_EXT_NAME` 读写完整长名；痛点与 kthread 在 `6b59808bfe48` 获得的长工作名待遇同源。8/28 当日及缓存末尾无人回帖——跨 42 文件、要动 `task_struct` 布局与 UAPI 的补丁，沉默本身就是信息。
- <a class="article-ref" href="/lkm/2026/09/11/sched-20260911-002-sched-add-support-for-long-task-name.html">sched-20260911-002</a>：v6 修复 `security/` 编译错误、i915/blktrace 缓冲区尺寸与 KUnit 测试逻辑；系列从 v5 到 v6 依旧零 review。
- <a class="article-ref" href="/lkm/2026/09/12/sched-20260912-010-sched-add-support-for-long-task-name.html">sched-20260912-010</a>：v7 修复 bpf selftest 与 `security/smack` 编译错误（cover 自嘲 "for good"），仍无任何人类 review。
- <a class="article-ref" href="/lkm/2026/10/31/sched-20261031-005-sched-add-support-for-long-task-name.html">sched-20261031-005</a>：v8 发出（cover + 4/6 入缓存）——把 kthreads 已有的长名支持（`6b59808bfe48`）推广到用户线程，新增 64 字节的 `PR_{SET,GET}_EXT_NAME`，并引入保证 NUL 结尾的 `copy_task_comm()`；仍然无任何人类 review。
- <a class="article-ref" href="/lkm/2026/11/01/sched-20261101-009-sched-extend-task-command-name-with-task-comm-ext-len.html">sched-20261101-009</a>：本窗口内 0-day 报告 v8 的 patch 4/6 在 W=1 构建下于 nouveau 驱动触发 snprintf 截断告警（`current->comm` 变长后输出 4–77 字节写入 32 字节目标），需作者跟进修复。
- <a class="article-ref" href="/lkm/2026/12/06/sched-20261206-001-sched-add-support-for-long-task-name.html">sched-20261206-001</a>：v9 发出，扩为 7 个补丁（0/7 cover + 5/7 入缓存）。相对 v8 增加处理「假设 comm 为 TASK_COMM_LEN」代码的 preparatory commits；修复 `strncmp()` 一方为 16 字节截断副本、另一方为 64 字节 `current->comm` 时的比较问题（统一把 `strncmp()` 上限卡到 `TASK_COMM_LEN - 1`）；修正 `prctl()` 对未使用参数 arg3/arg4/arg5 的检查；仍无任何人类 review。
- <a class="article-ref" href="/lkm/2026/12/17/sched-20261217-007-sched-add-support-for-long-task-name.html">sched-20261217-007</a>（今天）：**v10 发出（9 补丁，0/9 cover + 5/9 入缓存）**——相对 v9 适配 BPF selftests 到扩展后的 comm 长度、修复 "treewide: Prepare for expanding comm length" 的多处问题、在测试中 poison-fill 缓冲区排除误报、把 `TASK_COMM_EXT_LEN` 重命名为 `PR_TASK_COMM_EXT_LEN` 并扩展 prctl selftest、进一步把 audit/LSM/coredump/BPF/sound 等接口 cap 到 `TASK_COMM_LEN`。今日缓存仍无任何人类 review，维护者沉默持续。

## 背景与问题
（承接 <a class="article-ref" href="/lkm/2026/08/28/sched-20260828-009-sched-add-support-for-long-task-name.html">sched-20260828-009</a> 与 <a class="article-ref" href="/lkm/2026/09/11/sched-20260911-002-sched-add-support-for-long-task-name.html">sched-20260911-002</a>、<a class="article-ref" href="/lkm/2026/10/31/sched-20261031-005-sched-add-support-for-long-task-name.html">sched-20261031-005</a>）16 字节的 `comm` 是内核里最少动的 ABI 之一，但有两个方向的痛点：

1. **可读性**：多线程程序（GPU/图形栈、大型服务）里线程名被截断到 15 字符，`perf`/`ftrace`/`trace-cmd` 输出中无法区分线程；kthread 已经通过 `6b59808bfe48` 拿到了"显示更长的来源名"待遇，用户态线程没有对等能力。
2. **不能直接放大数组**：`comm` 一旦变成 64 字节，所有依赖 `sizeof(p->comm)` / `sizeof(tsk->comm)` 的代码语义立刻改变——`get_task_comm(buf, tsk)` 这类宏甚至用 `BUILD_BUG_ON(sizeof(buf) != TASK_COMM_LEN)` 把"缓冲区必须正好 16 字节"编译期钉死。所以扩大字段的前置条件是把"复制 `comm`"这件事从一个裸 `memcpy`/`strscpy` 收敛成一个带长度语义的 helper。

作者还解释了为什么不能用 `strscpy()` 直接实现该 helper：在 tracing 路径上实测有可观开销（v5 cover 引用的 `20260526190625.3f4aca0a@gandalf.local.home` 性能讨论），所以 `copy_task_comm()` 的做法是"能 `memcpy` 就 `memcpy`，末尾补 NUL"。

（v8–v10 补充）v8 相对 v7 是 rebase 7.4 并收集 tags、补充 patch 4/6 越界读解释；v9 重新审视所有仍把 comm 当作 `TASK_COMM_LEN` 的代码，增加 preparatory commits 收口这些位置并处理 `strncmp()` 角落；v10 继续修收口面并适配新接口的测试与命名。

## 技术方案
（承接 <a class="article-ref" href="/lkm/2026/08/28/sched-20260828-009-sched-add-support-for-long-task-name.html">sched-20260828-009</a>，接口设计不变）早期 v5 的 6 个补丁结构为：

| # | 补丁 | 作用 |
|---|---|---|
| 1 | treewide: Get rid of get_task_comm() | 去掉把缓冲区大小写死为 16 的宏 |
| 2 | treewide: Replace memcpy(..., current->comm) with copy_task_comm() | 统一复制入口，保证目标缓冲区更小时仍 NUL 结尾 |
| 3 | lib/string_kunit: Add test for copy_task_comm() | `lib/tests/string_kunit.c` +38 行 |
| 4 | sched: Extend task command name with TASK_COMM_EXT_LEN | 本系列核心 |
| 5 | prctl: Add support for long user thread names | 新增 `PR_{SET,GET}_EXT_NAME` |
| 6 | selftests: prctl: Add test for long thread names | 扩展现有 `set-process-name.c` |

核心 4/6 的三处改动最能说明"兼容性怎么保"：

```c
 enum {
 	TASK_COMM_LEN = 16,
+	TASK_COMM_EXT_LEN = 64,
 };
-	char				comm[TASK_COMM_LEN];
+	char				comm[TASK_COMM_EXT_LEN];
```

- `include/linux/sched.h`：`copy_task_comm()` 内部上限由 `min(len, TASK_COMM_LEN)` 抬到 `min(len, TASK_COMM_EXT_LEN)`——**内核内**读者（如 trace event）可以拿到 64 字节。
- `kernel/sys.c` 的 `prctl()`：`PR_SET_NAME`/`PR_GET_NAME` 全部从 `sizeof(me->comm)` 改为显式 `TASK_COMM_LEN`——**旧 UAPI 一寸不变**。
- `fs/proc/array.c` 的 `proc_task_name()`：`strscpy_pad(tcomm, p->comm)` → `strscpy_pad(tcomm, p->comm, TASK_COMM_LEN)`，同样是把隐含的 16 字节写成显式。

也就是说：**64 字节的长名字只有新 prctl 拿得到，既有 `/proc` 命令名与 `ps`/`top` 的行为不变**；扩展收益主要落在 tracing/内核内消费者与显式使用新接口的程序上。

（v10 补充，来自 cover 的 Changes in v10）v10 共 9 补丁：adapted bpf selftests to the extended length；various fixes for "treewide: Prepare for expanding comm length"；poison-fill buffer at tests to remove false positives；prctl: extend selftests and rename `TASK_COMM_EXT_LEN` to `PR_TASK_COMM_EXT_LEN`；cap more interfaces to `TASK_COMM_LEN`（audit、LSM、coredump、BPF、sound）。今日缓存仅含 cover 与 patch 5/9 `sched: Extend task command name with TASK_COMM_EXT_LEN`（同一核心改动：`TASK_COMM_LEN=16` 新增 `TASK_COMM_EXT_LEN=64`、`comm[]` 扩大、`copy_task_comm()` 上限提高、`proc_task_name()`/`prctl()` 显式 `TASK_COMM_LEN`，并修正了 blktrace/i915 缓冲区尺寸）。作者仍提醒：调用 `set_task_comm()` 时若传入短于 `TASK_COMM_EXT_LEN` 且无 NUL 的字符串，会在 `set_task_comm()` 中越界读，这是 API 调用者契约。

## 版本演进与当前进展
*current_version: v10（2026-12-16 发出、2026-12-17 入缓存，cover `<20261216-tonyk-long_name-v10-0-84c6c6e7172c@igalia.com>`，9 补丁；当日缓存含 0/9 与 5/9）*。

| 版本 | 时间 | 关键变化（作者自述） |
|---|---|---|
| v1 | 2026-05-17 | 初版；引入新的 `strtostr()` |
| v2 | 2026-05-24 | 放弃 `strtostr()`，改用自定义 `copy_task_comm()` + 加 KUnit |
| v3 | 2026-06-12 | 去掉 `get_task_comm()` 相关 commit 的简化；`copy_task_comm()` 简化为 memcpy + 末尾 NUL |
| v4 | 2026-07-17 | `copy_task_comm()` 只用于 `task_struct`，补 `len` 边界检查 |
| v5 | 2026-08-27 | helper 限定到 task_struct 并补 len 检查 |
| v6 | 2026-09-10 | 修 security/ 编译错误、i915/blktrace 缓冲区尺寸与 KUnit 逻辑 |
| v7 | 2026-09-11 | 修 bpf selftest 与 security/smack 编译错误 |
| v8 | 2026-10-30 | rebase 7.4 并收集 tags；补充 patch 4/6 越界读解释 |
| v9 | 2026-12-05 | 新增处理「假设 comm 为 TASK_COMM_LEN」的 preparatory commits；`strncmp()` 上限卡到 `TASK_COMM_LEN - 1`；修正 `prctl()` 对 arg3/arg4/arg5 的检查 |
| v10 | 2026-12-16 | 适配 BPF selftests；修复 preparatory commit 多处问题；测试中 poison-fill 缓冲区；把 `TASK_COMM_EXT_LEN` 重命名为 `PR_TASK_COMM_EXT_LEN` 并扩展 prctl selftest；把 audit/LSM/coredump/BPF/sound 等接口 cap 到 `TASK_COMM_LEN` |

验证情况（作者自述，无数字）：`selftests/prctl/set-process-name.c` 在 v10 新命名下通过并已扩展；KUnit 已适配 `copy_task_comm()`；作者在 v5 跑过与 [0] 相同的 benchmark，"no significant change was found"。v10 当日零回帖，维护者 review 依旧为零。

## Maintainer 意见与讨论焦点
与 v5–v9 相同：今日缓存内 v10 零回帖，sched/core 与 tracing 侧维护者均未表态，未获取到任何 review 标签。系列已迭代 10 版、跨约 7 个月，零反馈仍是最大风险。可预期的争议点（线程里至今无人正式回应，但决定成败）：

- **`task_struct` 膨胀 48 字节**：`comm` 位于 `task_struct` 前部热区，扩到 64 字节会把该字段推过 cache line 边界；作者用 benchmark 说明"无显著变化"，但没有给出被追问过的具体数据。
- **UAPI 面积**：新增两个 `prctl` option 需要与 `man-pages` 侧对齐；glibc 的 `pthread_setname_np()` 是否/何时跟进 64 字节，没人问也没人答；`PR_TASK_COMM_EXT_LEN` 命名与用户态头文件需同步。
- **treewide 归属**：preparatory 补丁横跨 audit、LSM、coredump、BPF、sound、drm、net、trace events 等，这类补丁通常要拆给各子系统维护者 ack，是本系列落地节奏的最大不确定项；v5–v10 连续修出 nouveau、i915、blktrace、bpf test、smack、audit/LSM/coredump/sound 等漏网点，说明收口面仍在暴露问题。

## 合入评估
*likelihood=unknown*（不变）：无维护者意见可依据。*blocking_issues*：零 review（sched/core 与 tracing 侧均未表态）；`task_struct` 增大 48 字节只有一句「no significant change」、无可复现数据；preparatory/treewide 补丁需多子系统 ack；新增 prctl UAPI 需与 man-pages/glibc 协调；v10 仍未附全量构建矩阵结果；v10 刚重命名 `PR_TASK_COMM_EXT_LEN` 与新增 cap 面，需重新确认无遗漏。*next_action*：等第一批维护者回帖；作者侧需补 `task_struct` 尺寸与 tracing 开销数据，并用全量构建矩阵（allyesconfig/allmodconfig + 各 arch）先行自证收口完整。

## 效果评估
作者自述（无具体数字）：v10 的 selftests/prctl 扩展通过、KUnit 适配 `copy_task_comm()`；v2/v5 起与 [0] 相同的 benchmark「no significant change was found」。v10 新增的 BPF selftests 适配与 poison-fill 属于测试可靠性改进，无性能数字。此前 v8 曾被 0-day 报出 nouveau W=1 snprintf 截断告警（<a class="article-ref" href="/lkm/2026/11/01/sched-20261101-009-sched-extend-task-command-name-with-task-comm-ext-len.html">sched-20261101-009</a>），v9/v10 继续修收口问题，说明修改 `comm` 长度对现有 `printf` 格式的溢出检查仍需全量编译验证。

## 我可以参与的点
- **testing**：在 allyesconfig/allmodconfig、W=1、多架构下构建 v10，汇总所有 `comm`/`TASK_COMM_LEN` 相关编译与 `-Wformat-truncation` 告警并回帖，帮助作者闭环收口。
- **review**：审阅 v10 patch 5/9 把 `PR_TASK_COMM_EXT_LEN` 重命名后的 UAPI/内核内部一致性，以及 `copy_task_comm()` 上限改动是否影响所有非 task_struct 调用点；核对 patch 4 的 KUnit 用例是否覆盖短缓冲与无 NUL 边界。
- **discussion**：在列表上推动维护者给出方向性意见（是否愿意接受 `task_struct` +48 字节与新增 prctl），避免该系列长期零反馈空转。

## 参考链接
- v10 cover（今天）: https://lore.kernel.org/all/20261216-tonyk-long_name-v10-0-84c6c6e7172c@igalia.com/
- v10 patch 5/9（今天）: https://lore.kernel.org/all/20261216-tonyk-long_name-v10-5-84c6c6e7172c@igalia.com/
- v9 cover: https://lore.kernel.org/all/20261205-tonyk-long_name-v9-0-98244983d8b3@igalia.com/
- v8 cover: https://lore.kernel.org/all/20261030-tonyk-long_name-v8-0-c9b030332254@igalia.com/
- v7 cover: 未获取到（旧缓存已清理）
- v6 cover: 未获取到（旧缓存已清理）
- v5 cover: 未获取到（旧缓存已清理）
- tip-bot commit: 未获取到
- stable backport: 未获取到
