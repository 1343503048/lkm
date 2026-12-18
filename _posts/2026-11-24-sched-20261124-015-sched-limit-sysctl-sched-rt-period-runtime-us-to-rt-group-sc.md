---
id: sched-20261124-015
date: '2026-11-24'
subject: 'sched: Limit sysctl sched_rt_{period|runtime}_us to RT_GROUP_SCHED'
subsystem: sched
type: fix
status: under_review
severity: low
thread_root_msgid: <20261113-sched_dl-v3-6-a76ffa1cdeee@linutronix.de>
lore_url: https://lore.kernel.org/all/awVi0VQJCBNYc8u9@jlelli-thinkpadt14gen4.remote.csb/
authors:
- Sebastian Andrzej Siewior
maintainers_involved:
- Juri Lelli
current_version: v4
patch_series:
- version: v3
  msgid: <20261113-sched_dl-v3-6-a76ffa1cdeee@linutronix.de>
  date: '2026-11-13'
  summary: v3 系列 patch 6/8：!RT_GROUP_SCHED 下删除两个 sysctl
  review_outcome: Juri 提议保留文件仅 DL 生效 + pr_warn_once，作者接受并承诺 respin
- version: v4
  msgid: <20261123-sched_dl-v4-4-d523e4d960d3@linutronix.de>
  date: '2026-11-23'
  summary: 折中方案：保留 sysctl、!RT_GROUP_SCHED 下写时告警；按 Juri 意见更新标题/提交信息与声明作用域
  review_outcome: Juri 指出文案/标题仍描述旧方案并给建议文案；作者已更新为 Issue a warning 版本
upstream_commit: null
fixes_commit: null
merged_branch: null
merge_assessment:
  likelihood: medium
  blocking_issues:
  - 同系列 2/6 的 procfs/sysfs 同步语义未定
  - LTP proc_sched_rt01 在新语义下的预期行为待确认
  next_action: 作者按新提交信息随 v5 重发，与 2/6、3/6 一起由维护者收取
contribution_opportunities:
- kind: testing
  description: 在 !RT_GROUP_SCHED 与 RT_GROUP_SCHED 下跑 LTP proc_sched_rt01 验证新语义与 warning
- kind: review
  description: 核对 sysctl_sched_rt_* 声明收窄后的编译路径与 warning 触发点
generated_at: '2026-11-25T09:00:00+08:00'
source_email_count: 2
related_articles:
- sched-20261119-005
- sched-20261120-018
tags:
- deadline
- rt_bandwidth
title: 'sched: Limit sysctl sched_rt_{period|runtime}_us to RT_GROUP_SCHED'
layout: article
---

## TL;DR

本文为增量更新，完整脉络见下。

- <a class="article-ref" href="/lkm/2026/11/19/sched-20261119-005-sched-limit-sysctl-sched-rt-period-runtime-us-to-rt-group-sc.html">sched-20261119-005</a>：Sebastian Andrzej Siewior 的 v3 8 补丁系列（cover 主题「sched/deadline: Reject debugfs dl_server writes for not-active CPUs」，11/13 发出）里的 patch 6/8：在未开启 `RT_GROUP_SCHED` 时删除 `sched_rt_period_us`/`sched_rt_runtime_us` 两个 sysctl——因为向它们写值「毫无作用」，但人们普遍误以为写它们能关闭 RT 限流。Intel 0day（kernel test robot）跑出 `ltp.proc_sched_rt01.fail`：LTP 往这两个文件写、文件已不存在而报错。Sebastian 回应这正是删除的预期副作用、倾向让测试适配而非保留文件。
- <a class="article-ref" href="/lkm/2026/11/20/sched-20261120-018-sched-limit-sysctl-sched-rt-period-runtime-us-to-rt-group-sc.html">sched-20261120-018</a>：**方案反转**——Juri Lelli 提出「保留文件、改为只作用于 DEADLINE admission control、写时 `pr_warn_once` 提示」的折中；Sebastian 接受（「Doesn't sound bad. Let me respin it with these changes.」）。
- <a class="article-ref" href="/lkm/2026/11/24/sched-20261124-015-sched-limit-sysctl-sched-rt-period-runtime-us-to-rt-group-sc.html">sched-20261124-015</a>（今天）：**v4 4/6 按折中方案落地并进一步改写**——作者先发出 v4 patch 4/6，Juri 指出标题与 changelog 仍在描述「删除接口」的旧方案、且「mirrored」表述对未跟进线程的用户不友好，并给出建议文案；Sebastian 随即给出更新后的提交信息：标题改为 `sched: Issue a warning for sysctl sched_rt_{period|runtime}_us on !RT_GROUP_SCHED`，明确「DL admission control 已迁 sysfs 且 proc 写会镜像到 sysfs；sysctl 仅在 RT_GROUP_SCHED 下控制 RT group 内的 RT throttling，未开启时无进一步用途」，改为在 `!RT_GROUP_SCHED` 下发 warning 引导用户迁移，并把 `sysctl_sched_rt_{period|runtime}` 的声明移入 `RT_GROUP_SCHED` 条件内。

## 背景与问题

（承接 <a class="article-ref" href="/lkm/2026/11/19/sched-20261119-005-sched-limit-sysctl-sched-rt-period-runtime-us-to-rt-group-sc.html">sched-20261119-005</a> / <a class="article-ref" href="/lkm/2026/11/20/sched-20261120-018-sched-limit-sysctl-sched-rt-period-runtime-us-to-rt-group-sc.html">sched-20261120-018</a>）两个全局 sysctl 只在 `RT_GROUP_SCHED` 开启时才真正参与 RT 带宽记账；未开启时写它们无效果，但用户普遍误以为能关闭 RT 限流。Sebastian 原方案是删除文件，但 LTP `proc_sched_rt01` 因此 fail，且正如 Juri 指出：删除会让现有用户「失去的是还在工作的旋钮」——5/8 已把 RT 限流功能挪到 sysfs，用户并非省下无用物。

今日 Juri 追加的文档问题：v4 4/6 的标题/changelog 仍在说要移除接口，与折中方案不符；且「mirrored」一词对没有跟进邮件线程的用户难以理解，A/B 到底对应哪些路径不清楚。

## 技术方案

（承接 <a class="article-ref" href="/lkm/2026/11/20/sched-20261120-018-sched-limit-sysctl-sched-rt-period-runtime-us-to-rt-group-sc.html">sched-20261120-018</a>）Juri 的折中（被 Sebastian 接受）：对 `!RT_GROUP_SCHED` 保留 `sched_rt_{period,runtime}_us`，但由 `sched_dl_try_boundary()` 同款代码支撑，只对 DEADLINE admission control 起作用；保留现有校验语义（LTP 检查 EINVAL 用例，0 是合法 runtime）；写时 `pr_warn_once()` 说明只控制 DEADLINE admission control；文档同步；将来新接口成熟后再讨论废弃 procfs 名。

今日更新后的 v4 4/6 方案（作者在回帖中给出更新提交信息）：

- 标题改为 **`sched: Issue a warning for sysctl sched_rt_{period|runtime}_us on !RT_GROUP_SCHED`**；
- admission control for SCHED_DL 已迁到 sysfs，且通过 proc 的更新会镜像（mirrored）到 sysfs 接口；
- `sched_rt_{period,runtime}_us` 仅在 `RT_GROUP_SCHED` 开启时控制 RT group 内的 RT throttling；未开启时「serves no further purpose」；
- 在 `!RT_GROUP_SCHED` 情况下仅打印 warning，鼓励用户迁移到新接口；
- 把 `sysctl_sched_rt_{period|runtime}` 的声明移入 `RT_GROUP_SCHED`（因该宏之外不再访问）。

Juri 建议的 warning 文案（供参考）：

```
sched_rt_{period,runtime}_us only control SCHED_DEADLINE admission control,
now also available in /sys/kernel/sched/dl_{period,runtime}_us.
RT throttling is done by the fair server, see /sys/kernel/sched/cpuX/fair_server_{period,runtime}.
```

## 版本演进与当前进展

*current_version: v4（2026-11-23，`<20261123-sched_dl-v4-4-d523e4d960d3@linutronix.de>`，v4 6 补丁系列之 patch 4/6）*。

- v3（2026-11-13，`<20261113-sched_dl-v3-6-a76ffa1cdeee@linutronix.de>`，patch 6/8）：`!RT_GROUP_SCHED` 下删除两个 sysctl；LTP 失败。
- v4 初版（2026-11-23）：按折中方案改为保留 + 写时告警，但标题/changelog 仍沿用旧描述。
- 今日：按 Juri 意见更新为 `Issue a warning ...` 并收窄 `sysctl_sched_rt_{period|runtime}` 声明作用域。

## Maintainer 意见与讨论焦点

- **Juri Lelli（sched/deadline 维护者）**：指出 v4 4/6 的标题/changelog 仍在描述上一版（删除接口）的方案；解释「mirrored」对未跟进线程的用户不够清楚，提供建议文案（说明 `sched_rt_{period,runtime}_us` 现在只控制 SCHED_DEADLINE admission control、新位置在 `dl_{period,runtime}_us`，RT throttling 由 fair server 完成、位置在 `cpuX/fair_server_{period,runtime}`）。
- **Sebastian Andrzej Siewior（作者，PREEMPT_RT 维护者）**：接受并给出更新后的提交信息（改标题为发 warning、说明 proc 更新镜像到 sysfs、未开 `RT_GROUP_SCHED` 时无进一步用途、声明移入 `RT_GROUP_SCHED`）。
- 无 NAK；双方对「保留 + 告警」的折中已一致。

## 合入评估

*likelihood=medium*。折中方案已由作者与 deadline 维护者达成一致，v4 4/6 的文字已按 Juri 意见更新；但本 patch 的最终语义依赖系列其余补丁的落地（2/6 的 procfs/sysfs 同步问题、3/6 的单位与 ABI 文档），且 LTP `proc_sched_rt01` 在「写成功但仅对 DL 生效」的新语义下的表现仍待确认。*blocking_issues*：同系列 2/6 的 procfs/sysfs 同步语义未定；LTP 预期行为待确认。*next_action*：作者按新提交信息重发 v5 4/6，并与 2/6、3/6 的结论一起由维护者收取。

## 效果评估

无性能数据；可见效果从「删除文件导致 LTP fail」转为「文件保留、仅对 DEADLINE admission control 生效并在 `!RT_GROUP_SCHED` 下写时告警」，接口兼容性更好，且 warning 文案明确指向 sysfs 新位置。

## 我可以参与的点

- **testing**：在 `!RT_GROUP_SCHED` 与 `RT_GROUP_SCHED` 两种配置下跑 LTP `proc_sched_rt01`，确认「写仍成功但仅影响 DL」的新语义与 warning 输出符合预期。
- **review**：核对 `sysctl_sched_rt_{period|runtime}` 声明移入 `RT_GROUP_SCHED` 后各引用编译路径无遗漏，以及 warning 的 `pr_warn_once` 触发点与文案。

## 参考链接

- v4 patch 4/6（被回复）: https://lore.kernel.org/all/20261123-sched_dl-v4-4-d523e4d960d3@linutronix.de/
- Juri 指出 changelog/文案问题: https://lore.kernel.org/all/awVi0VQJCBNYc8u9@jlelli-thinkpadt14gen4.remote.csb/
- Sebastian 更新提交信息: https://lore.kernel.org/all/20261124135944.VIRpdBBG@linutronix.de/
- v3 patch 6/8: https://lore.kernel.org/all/20261113-sched_dl-v3-6-a76ffa1cdeee@linutronix.de/
- Juri 前日折中方案: https://lore.kernel.org/all/awBiDzEvUch_5ZJn@jlelli-thinkpadt14gen4.remote.csb/
