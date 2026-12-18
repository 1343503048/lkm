# sched_ext: Drop unlocked scx_rq_clock_invalidate() from scx_root_disable()

## TL;DR

Kuba Piecuch 向 6.18.y stable 转发/适配 Tejun Heo 的补丁（上游 commit `d44093323131a42a85184315bb9b6da4813cc39b`）：`scx_root_disable()` 在取 rq lock 之前对每个 rq 调用 `scx_rq_clock_invalidate()`，该函数是对 `rq->scx.flags` 的普通读-改-写，而其它所有写者都在 rq lock 下，无锁更新可能与并发 flags 更新竞争并丢失一侧的位。作者指出这次失效化本身并无必要：缓存时钟仅由已加载调度器的 BPF 程序经 `scx_bpf_now()` 读取，sched_ext 被禁用期间没有东西能重新验证时钟（`scx_rq_clock_update()` 同样受 `scx_enabled()` 门控），而在下次调度器启用前的常规 rq lock 周期也会刷新/失效它，使其实际不可观察；因此选择直接删除失效化而不是修锁（v2 更新了描述与注释说明「不必要而非被锁周期涵盖」）。补丁带 `Fixes: 3a9910b5904d ("sched_ext: Implement scx_bpf_now()")`；Kuba 注明 6.18.y 上该 `for_each_possible_cpu()` 循环除 invalidation 外无其它工作（无 `dl_server_swap_bw()` 等），因此整段循环与未用的 `cpu` 变量一起删除。v1 刚发出（6.18.y），暂无 review。

## 背景与问题

`scx_root_disable()` 在禁用 sched_ext 调度器时，会在取各 rq lock 之前遍历所有 possible CPU 并调用 `scx_rq_clock_invalidate(rq)`，用于防止下一个 SCX 调度器读到上一个调度器遗留的过期 rq clock。问题是 `scx_rq_clock_invalidate()` 对 `rq->scx.flags` 做的是普通读-改-写（无锁），而 `rq->scx.flags` 的所有其它写者都在 rq lock 下运行；无锁 RMW 与并发 flags 更新交错时会丢失其中一侧的位（例如 `SCX_RQ_CLOCK_VALID` 或其它标志）。在 6.18.y 上该循环除了这一个调用外不做任何事。

作者进一步论证「为什么直接删而不是加锁」：被失效化的缓存时钟只被已加载 SCX 调度器的 BPF 程序通过 `scx_bpf_now()` 读取；sched_ext 被禁用期间没有东西能重新验证它（`scx_rq_clock_update()` 也被 `scx_enabled()` 门控）；而在下个调度器启用前的常规 rq lock 周期（`sched_switch`/`__schedule` 等）会刷新或失效该时钟，使其在实际可观察前已不陈旧。因此无效化本身是不必要的（v2 修改描述与注释，明确「不必要」而非「被下面的 rq lock 周期涵盖」）。根因提交为 `3a9910b5904d ("sched_ext: Implement scx_bpf_now()")`。

## 技术方案

6.18.y 适配补丁（上游 commit `d44093323131a42a85184315bb9b6da4813cc39b`，`kernel/sched/ext.c` −10 行，base-commit `a3c82e3f4eda6662daba4bc5b67b4078cc76aa60`）：

- 从 `scx_root_disable()` 中删除未使用的局部变量 `int cpu;`。
- 删除如下代码块：

```c
	/*
	 * Invalidate all the rq clocks to prevent getting outdated
	 * rq clocks from a previous scx scheduler.
	 */
	for_each_possible_cpu(cpu) {
		struct rq *rq = cpu_rq(cpu);
		scx_rq_clock_invalidate(rq);
	}
```

Kuba Piecuch 的 6.18.y 适配说明：上游路径从 `kernel/sched/ext/ext.c` 改为 `kernel/sched/ext.c`；在 6.18.y 上 `scx_root_disable()` 的 `for_each_possible_cpu()` 循环没有 `dl_server_swap_bw()` 等工作且不做其它事，因此整段循环连同未用的 `cpu` 变量一起删除（等价于上游 v2 语义）。

作者归属：`From: Tejun Heo <tj@kernel.org>`，`Signed-off-by: Tejun Heo`，`Cc: Changwoo Min`，Kuba 追加 `Signed-off-by: Kuba Piecuch`；`Fixes: 3a9910b5904d ("sched_ext: Implement scx_bpf_now()")`。Kuba 注明补丁在 AI coding assistant 帮助下编写，已人工 review 并验证测试运行结果。

## 版本演进与当前进展

*current_version: v2（上游补丁的 v2 描述，2026-12-14 由 Kuba Piecuch 适配发到 6.18.y，`<20261214142726.3217537-1-jpiecuch@google.com>`）*。

- 上游：Tejun Heo 的补丁经 v1→v2（v2 更新 Description 与注释：无效化是「unnecessary rather than subsumed by the rq lock cycle below」），对应上游 commit `d44093323131a42a85184315bb9b6da4813cc39b`。
- 2026-12-14：Kuba Piecuch 为 6.18.y 适配发出（`[PATCH 6.18.y]`），删除整段循环与未用变量；本日无 review 回复、无后续版本。

## Maintainer 意见与讨论焦点

本日无维护者或社区成员回复，暂无讨论焦点。补丁说明中的关键判断（供 reviewer 核对）：① `rq->scx.flags` 的所有其它写者都在 rq lock 下，故该无锁 RMW 存在丢位风险；② 失效化不必要：缓存时钟只在 sched_ext 启用且运行已加载调度器的 BPF 程序时经 `scx_bpf_now()` 读取，禁用期间无法重新验证，且下一次调度前的 rq lock 周期会刷新/失效；③ 6.18.y 上该循环无其它工作需要保留（上游新版本含 `dl_server_swap_bw()` 的循环在 6.18.y 不存在）。需 stable 维护者确认此「删而非修」的方案以及 6.18.y 适配正确。

## 合入评估

*likelihood=high*（对 6.18.y stable 而言）。这是上游已合入提交 `d44093323131a42a85184315bb9b6da4813cc39b` 的 6.18.y 适配回移（作者 Tejun Heo，含 `Fixes: 3a9910b5904d`），代码仅为删除无锁 invalidation 及无用的循环/变量，风险很低；唯一需确认的是 6.18.y 上的适配与上游 v2 描述一致（本日 Kuba 已说明适配方式）。本日尚无 stable/sched_ext 维护者回复。*blocking_issues*：① 待 stable 维护者（Greg KH 等）确认接受该 6.18.y 回移；② 需确认 6.18.y 的 `scx_root_disable()` 中该循环确实无其它副作用（补丁说明已论证）。*next_action*：等待 stable 维护者 review/Ack 并合入 6.18.y。

## 效果评估

本日无性能数据或基准测试。补丁解决的是无锁 RMW 与并发 flags 写者竞争导致位丢失的正确性隐患（静态代码分析/竞态推理），作者未给出复现 crash/丢位的运行数据；Kuba 注明「reviewed the patch and verified the tests run by the tool」，未列出具体测试名称或结果数字。

## 我可以参与的点

- **review**：核对 6.18.y 的 `scx_root_disable()` 与上游版本差异，确认删除的 `for_each_possible_cpu()` 循环在 6.18.y 确实只包含 `scx_rq_clock_invalidate()`（无 `dl_server_swap_bw()`/其它标志清理依赖该 `cpu` 变量）。
- **testing**：在 6.18.y + sched_ext 反复 load/unload 调度器（SCX 调度器快速切换 + CPU hotplug/并发 BPF 程序调用 `scx_bpf_now()`）场景下，用 KCSAN/KASAN 与 lockdep 验证删除后无 `scx.flags` 丢位、无过期时钟可观察以及旧调度器时钟不被新调度器读到。
- **testing**：验证 `scx_bpf_now()` 在下一个调度器加载后立即返回刷新后的时钟（检查 `SCX_RQ_CLOCK_VALID` 路径是否由 rq lock 周期正确重新验证）。
- **discussion**：在 stable 线程补充与上游 `d44093323131a42a85184315bb9b6da4813cc39b` 的逐行对照与测试日志，协助稳定合入。

## 参考链接

- v1 6.18.y 补丁（今天）: https://lore.kernel.org/all/20261214142726.3217537-1-jpiecuch@google.com/
- 上游提交 d44093323131a42a85184315bb9b6da4813cc39b / Fixes 3a9910b5904d: 未获取到 lore msgid 链接
- tip-bot commit / stable backport: 未获取到

---
id: sched-20261214-013
date: '2026-12-14'
subject: "sched_ext: Drop unlocked scx_rq_clock_invalidate() from scx_root_disable()"
subsystem: sched
type: bug
status: under_review
severity: low
thread_root_msgid: "<20261214142726.3217537-1-jpiecuch@google.com>"
lore_url: "https://lore.kernel.org/all/20261214142726.3217537-1-jpiecuch@google.com/"
authors: [Tejun Heo, Kuba Piecuch]
maintainers_involved: []
current_version: v2
patch_series:
  - version: v2
    msgid: "<20261214142726.3217537-1-jpiecuch@google.com>"
    date: '2026-12-14'
    summary: "6.18.y 适配上游 d44093323：删除 scx_root_disable() 中无锁 scx_rq_clock_invalidate() 循环与未用 cpu 变量"
    review_outcome: "v1 刚发出（适配自上游 v2），暂无 review"
upstream_commit: "d44093323131a42a85184315bb9b6da4813cc39b"
fixes_commit: "3a9910b5904d"
merged_branch: null
merge_assessment:
  likelihood: high
  blocking_issues:
    - "待 6.18.y stable 维护者确认接受该上游回移适配"
    - "需确认 6.18.y 循环内无其它副作用依赖"
  next_action: "等待 stable 维护者 review/Ack 并合入 6.18.y"
contribution_opportunities:
  - kind: review
    description: "核对 6.18.y scx_root_disable() 与上游差异，确认删除循环无其它依赖"
  - kind: testing
    description: "在 6.18.y sched_ext 反复 load/unload+hotplug 下用 KCSAN/lockdep 验证无 flags 丢位与过期时钟"
  - kind: testing
    description: "验证 scx_bpf_now() 在新调度器加载后时钟刷新正确"
  - kind: discussion
    description: "在 stable 线程补充与上游 d44093323 的逐行对照与测试日志"
generated_at: "2026-12-14T23:59:00+08:00"
source_email_count: 1
related_articles: []
tags: [sched_ext]
---
