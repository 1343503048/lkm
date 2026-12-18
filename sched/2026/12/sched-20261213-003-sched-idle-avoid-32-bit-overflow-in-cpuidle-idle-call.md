# sched/idle: avoid 32-bit overflow in cpuidle_idle_call()

## TL;DR

Jingyi Sun 发单补丁修复 `cpuidle_idle_call()` 在 32 位架构上的有符号 32 位乘法溢出：`cpu_wakeup_latency_qos_limit()` 返回微秒级 s32 值、`NSEC_PER_USEC` 为 `1000L`，当 wakeup latency QoS 限制超过 2147483 us（约 2.15 s）——包括默认值 `PM_QOS_CPU_LATENCY_DEFAULT_VALUE`（2,000,000,000 us）——时，在 `long` 为 32 位的架构上乘积溢出为负，拓宽到 u64 时符号扩展成巨大值，导致 `call_cpuidle_s2idle()` 实际绕过请求的唤醒延迟约束。修复仅在乘法前把返回值强转为 `u64`（+1/−1）；带 `Fixes: 99b42445f4a4` 与 `Cc: stable`。v1 刚发出，暂无 review。

## 背景与问题

`kernel/sched/idle.c` 的 `cpuidle_idle_call()` 在进入 s2idle 路径时计算最大允许延迟：

```c
		if (idle_should_enter_s2idle()) {
			max_latency_ns = cpu_wakeup_latency_qos_limit() *
					 NSEC_PER_USEC;

			entered_state = call_cpuidle_s2idle(drv, dev,
```

其中 `cpu_wakeup_latency_qos_limit()` 返回微秒单位的 `s32`，`NSEC_PER_USEC` 定义为 `1000L`。在 `long` 为 32 位的 32 位架构上，两者相乘按有符号 32 位算术求值；只要 QoS 限制超过 2147483 us（约 2.15 s）就会溢出，而 `PM_QOS_CPU_LATENCY_DEFAULT_VALUE` 默认即为 2,000,000,000 us。乘积变成负数后拓宽为 u64 会符号扩展为极大值（例如默认限制得到 `0xffffffffa94a2000`，3 秒限制得到 `0xffffffffb2d05e00`），于是 `call_cpuidle_s2idle()` 看到几乎无限大的 `max_latency_ns`，实际绕过了用户请求的 wakeup latency 约束。补丁标注 `Fixes: 99b42445f4a4 ("sched: idle: Respect the CPU system wakeup QoS limit for s2idle")` 并 `Cc: stable@vger.kernel.org`。

## 技术方案

单补丁改 `kernel/sched/idle.c`（+1/−1），在乘法前显式转换为 u64：

```c
 		if (idle_should_enter_s2idle()) {
-			max_latency_ns = cpu_wakeup_latency_qos_limit() *
+			max_latency_ns = (u64)cpu_wakeup_latency_qos_limit() *
 					 NSEC_PER_USEC;
```

`s32` 先按无符号/有符号值正确提升并转换为 u64，再与 `NSEC_PER_USEC` 相乘，避免 32 位中间结果溢出，保证默认 2s 与更长 QoS 限制下 `max_latency_ns` 仍为正确的纳秒值。方案是最小化的类型修正，不改算法、不改 QoS 语义；作者未在邮件中讨论其他备选方案（例如修改 `NSEC_PER_USEC` 类型或把 QoS 接口改为 s64）。补丁只有这一处改动，未提供运行实测数据。

## 版本演进与当前进展

*current_version: v1（2026-12-13，`<tencent_49A7C9EE12BAC91558421BF02168E42D6108@qq.com>`，单补丁）*。

- 2026-12-13（今天）：v1 发出，说明触发条件（32 位 `long`、QoS 限制 > 2147483 us 含默认值）、溢出示例值与 s2idle 约束被绕过的后果，带 `Fixes` 与 `Cc: stable`；本日缓存中无 review、无维护者回复、无版本更新。

## Maintainer 意见与讨论焦点

本日缓存暂无任何 review 或维护者意见，无人表达反对或 NAK。补丁内容引出的潜在评审关注点（尚无邮件讨论）：① 是否需要同时检查 `cpu_wakeup_latency_qos_limit()` 的其他调用点或 `NSEC_PER_USEC` 宏本身的类型（避免同类 32 位溢出）；② 32 位架构上默认 QoS 值 2s 即触发，是否需要给出 QEMU/32 位实测复现；③ 修复后 `call_cpuidle_s2idle()` 行为变化对既有 s2idle 状态选择的影响。

## 合入评估

*likelihood=medium*。根因清晰、修复最小（一行 `(u64)` cast），带 `Fixes` 与 `Cc: stable`，问题在 32 位架构下使用默认 QoS 值即可触发、影响 s2idle 的 wakeup latency 约束；但 v1 尚未获任何 review，作者也未附实测数据。*blocking_issues*：尚无 sched/idle 或 cpuidle 维护者评审；需确认是否还有同类调用点/宏类型问题需一并修。*next_action*：等待 sched/idle 维护者（及可能的 cpuidle/QoS 相关维护者）评审 v1；作者可补充 32 位架构复现与溢出前后 `max_latency_ns` 对比。

## 效果评估

暂无性能数据，也无复现日志/测试结果。邮件只给出静态算术分析：默认限制 `PM_QOS_CPU_LATENCY_DEFAULT_VALUE`（2,000,000,000 us）时 32 位乘积为负并符号扩展成 `0xffffffffa94a2000`，3 秒限制得到 `0xffffffffb2d05e00`，从而绕过 `call_cpuidle_s2idle()` 请求的延迟约束；修复后正确性来自类型提升，未给出运行时测量数字。

## 我可以参与的点

- **testing**：在 QEMU ARM32/i386 等 32 位内核上设置默认及 >2.15s 的 `cpu_wakeup_latency_qos_limit`，进入 s2idle 前后打印 `max_latency_ns` 与选中 idle state，对比打补丁前后的数值（默认应为 2,000,000,000,000 ns 量级而非 `0xffffffff...`），把复现结果回帖。
- **review**：核查 `cpu_wakeup_latency_qos_limit()` 的其他调用点、`NSEC_PER_USEC`/`NSEC_PER_SEC` 宏类型以及 s2idle 路径是否还有同类 32 位乘法溢出；确认 cast 放在乘法前而非宏内是否正确。
- **extend**：若维护者认为应同步修正 `NSEC_PER_USEC` 等宏类型，可基于此发后续补丁或补充 32 位 selftest 覆盖。

## 参考链接

- v1 补丁（今天）: https://lore.kernel.org/all/tencent_49A7C9EE12BAC91558421BF02168E42D6108@qq.com/
- lore thread: https://lore.kernel.org/all/tencent_49A7C9EE12BAC91558421BF02168E42D6108@qq.com/
- tip-bot commit / stable backport: 未获取到

---
id: sched-20261213-003
date: '2026-12-13'
subject: "sched/idle: avoid 32-bit overflow in cpuidle_idle_call()"
subsystem: sched
type: bug
status: under_review
severity: medium
thread_root_msgid: "<tencent_49A7C9EE12BAC91558421BF02168E42D6108@qq.com>"
lore_url: "https://lore.kernel.org/all/tencent_49A7C9EE12BAC91558421BF02168E42D6108@qq.com/"
authors: [Jingyi Sun]
maintainers_involved: []
current_version: v1
patch_series:
  - version: v1
    msgid: "<tencent_49A7C9EE12BAC91558421BF02168E42D6108@qq.com>"
    date: '2026-12-13'
    summary: "cpuidle_idle_call() 乘法前将 cpu_wakeup_latency_qos_limit() 强转 u64，避免 32 位架构中间结果溢出"
    review_outcome: "v1 刚发出，暂无 review 意见"
upstream_commit: null
fixes_commit: "99b42445f4a4"
merged_branch: null
merge_assessment:
  likelihood: medium
  blocking_issues:
    - "v1 刚发出，尚无 sched/idle 或 cpuidle 维护者 review"
    - "需确认是否还有其他调用点或 NSEC_PER_USEC 宏存在同类 32 位溢出"
  next_action: "等待维护者评审 v1，按需补充 32 位架构复现数据与其他调用点核查"
contribution_opportunities:
  - kind: testing
    description: "在 QEMU ARM32/i386 上以默认及 >2.15s QoS 限制验证 s2idle 路径的 max_latency_ns 与所选 idle state"
  - kind: review
    description: "核查 cpu_wakeup_latency_qos_limit 其他调用点、NSEC_PER_USEC 宏类型及同类 32 位乘法溢出"
  - kind: extend
    description: "若维护者要求同步修正宏类型或加回归测试，可发后续补丁补充 32 位 selftest 覆盖"
generated_at: "2026-12-13T23:59:00+08:00"
source_email_count: 1
related_articles: []
tags: [idle]
---
