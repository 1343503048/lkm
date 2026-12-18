# sched/fair: Ignore marginal capacity gaps in asym idle selection

## TL;DR
Andrea Righi 的单补丁修非对称 CPU 容量（asym capacity）系统上 `util_fits_cpu()` 的 ~20% 余量过于严格导致高利用率任务在任何 CPU 上都不 fit、每次唤醒都退化到全 domain 扫描的问题：当没有 CPU 比当前 CPU「明显更大」（`capacity_greater()`，约 5% 迁移余量）时即视为 fit。今日收到 Usama Arif 的 `Tested-by`（Grace 无回退，但很少触发）与 Arnav Aghav 的生产数据（单独使用未恢复 p50 回退，但与 idle-hint 补丁互补）；尚无维护者 review，属可观察、可参与测试的修复。

## 背景与问题
在非对称 CPU 容量系统上，`util_fits_cpu()` 要求任务利用率与 CPU 容量之间留出约 20% 余量。当 CPU 之间的 CPPC 容量只差几个百分点（如 NVIDIA Vera 的 999–1024）时，利用率高于约 80% 的任务在**任何** CPU 上都无法通过 fit 检查：

- 任务永远不通过 `asym_fits_cpu()`，`select_idle_sibling()` 跳过全部 fast path（target、prev、recent_used_cpu）；
- 每次唤醒都落到 `select_idle_capacity()`，扫描整个 `sd_asym_cpucapacity` domain 寻找容量最大的 idle CPU；
- 这会耗费扫描时间，并把任务拖到容量略高的任意 CPU，而不管缓存局部性；而负载均衡器面对这种微小差异本来也不会迁移任务（`capacity_greater()` 需要约 5% 余量才移动 misfit 任务）。

## 技术方案
补丁在 `kernel/sched/fair.c` 新增 `asym_idle_fits_cpu()`（+38/−8）：

```c
static inline int asym_idle_fits_cpu(struct task_struct *p, unsigned long util,
				     unsigned long util_min,
				     unsigned long util_max, int cpu)
{
	int fits = util_fits_cpu(util, util_min, util_max, cpu);

	if (fits <= 0 && p->max_allowed_capacity &&
	    !capacity_greater(p->max_allowed_capacity, capacity_of(cpu)))
		fits = 1;

	return fits;
}
```

关键取舍：

- 使用 `capacity_of()`，因此处于显著 RT/IRQ/thermal 压力的 CPU 仍不会被当作 fit；
- 在同一 LLC/容量接近的 CPU 间不再为几个百分点的容量差扫描整个 asym domain，直接走 fast path；
- 在容量区分明显（如 big.LITTLE）的系统上，小核不受影响：重任务会在第一个 idle 大核处停止扫描，而不是找一颗同样大的。
- 补丁自述与「idle hint 绕过 SIS_UTIL」是互补关系：后者处理 target/prev/recent_used_cpu 都忙的场景，本补丁处理它们 idle 但因 20% 余量被误判不 fit 的场景。

## 版本演进与当前进展
*current_version: v1（2026-12-16 发出、2026-12-17 北京入缓存，`<20261216174419.2427463-1-arighi@nvidia.com>`，单补丁）*。今日为 review/测试日，无新版本：

- Usama Arif 在 Grace（72 核、无 SMT、CPPC 1004–1024）测试，schbench/hackbench 无回退，但任务 util 多在 `fits_capacity()` 阈值以下，所以补丁很少触发、未改变 Grace 的 idle-hit 率；给出 `Tested-by: Usama Arif <usama.arif@linux.dev>`。
- Arnav Aghav 在 Grace 生产 web 服务（v7.1 基线含 `61ea17a63719`，19–20 台/内核，91–93% CPU）测试：单独打本补丁 p50 仍停在未打补丁水平，未恢复回归。

## Maintainer 意见与讨论焦点
- **Andrea Righi（作者）**：指出这是与 Usama「idle hint」补丁不同的第二因素，并在回复中给出补丁链接，邀请 Usama 在 Grace 上分别单独及叠加测试。
- **Usama Arif（reviewer/测试者）**：确认 Grace 上无 schbench/hackbench 回退、给 `Tested-by`；同时如实指出在该环境「rarely triggers」、未改变 idle-hit 率。
- **Arnav Aghav（生产测试者）**：生产负载数据表明单独使用收益有限（p50 +5%、p99 −8%、requests/host +1%、CPU/request +1%），并推测本补丁在 target/prev/recent_used_cpu 全忙时无帮助、而这在 91–93% CPU 负载下很常见；同批主机上 Usama 的 idle-hint 补丁给出 p50 −44%、p99 −23%。
- **维护者（Peter Zijlstra / Vincent Guittot / Ingo Molnar 等）**：今日缓存未见回帖，无 NAK 也无正面表态。

## 合入评估
*likelihood=medium*。方向清晰、有明确 perf 收益数据（作者 Vera 数据）与 Grace 无回退背书，且与 idle-hint 互补；但存在两点不确定：① 单独使用在生产负载上未恢复 p50 回退，可能需与 idle-hint 成组评估；② 尚无 sched/fair 维护者 review。*blocking_issues*：缺维护者 review；生产收益依赖与 idle-hint 组合，且 Arnav 未能测量新 fit 路径的触发频率；`p->max_allowed_capacity` 的语义与容量源（CPPC）需 maintainer 确认。*next_action*：等待维护者评审；作者/测试者补充「两补丁叠加」在 Grace/Vera 的对比数据，并量化新 fit 路径命中率。

## 效果评估
- **作者 Vera 数据**（2 socket × 88 核 × SMT2，CPPC 999–1024，10 轮）：

  | 测试 | before | after |
  |---|---|---|
  | schbench -m 4 -t 22 (rps) | 6862 | 7134 |
  | schbench -m 4 -t 22 wake p99 (us) | 910 | 31 |
  | schbench -m 4 -t 44 (rps) | 12799 | 13853 |
  | schbench -m 4 -t 44 wake p99 (us) | 2209 | 69 |
  | schbench -m 4 -t 88 (rps) | 12299 | 12321 |
  | schbench -m 4 -t 88 wake p99 (us) | 802 | 628 |
  | hackbench pipe -g 8 (s) | 7.21 | 5.12 |
  | hackbench thread -g 8 (s) | 8.43 | 7.73 |
  | hackbench thread -g 16 (s) | 15.75 | 15.31 |

- **Usama（Grace 72 核，无 SMT，CPPC 1004–1024）**：schbench/hackbench 无回退；因任务 util 多在 `fits_capacity()` 阈值以下，很少触发，idle-hit 率未变。
- **Arnav（Grace 生产 web，19–20 台/内核，91–93% CPU）**：p50 +5%、p99 −8%、requests/host +1%、CPU/request +1%（单独使用未恢复回归）；同主机 idle-hint 补丁 p50 −44%、p99 −23%。

## 我可以参与的点
- **testing**：在 Grace/Vera 或其它 asym-capacity（CPPC 容量差 < 5%）机器上，按 Andrea 的请求分别测试本补丁、Usama 的 idle-hint 补丁及二者叠加，并回帖 idle-hit 率与 wake p99，验证互补关系。
- **testing**：用 bpftrace 等统计新 `asym_idle_fits_cpu()` 分支在生产负载（91–93% CPU，target/prev/recent 全忙）中的触发频率，回答 Arnav「未测量触发率」的空白。
- **review**：确认 `max_allowed_capacity` 与 `capacity_of()` 在 RT/IRQ/thermal 压力下的行为，以及 big.LITTLE 等明显容量层级系统是否完全不受影响。

## 参考链接
- 补丁（v1）: https://lore.kernel.org/all/20261216174419.2427463-1-arighi@nvidia.com/
- Usama Arif Tested-by 回复: https://lore.kernel.org/all/fd7d58e2-83bb-461d-9bb9-73de94a2864e@linux.dev/
- Arnav Aghav 生产数据回复: https://lore.kernel.org/all/CANtwnHaH+wRVJ3UgTsAd6C2HaHMrsfiA9gkKihfyON8=uXygow@mail.gmail.com/
- 相关 idle-hint 补丁（另文分析）: https://lore.kernel.org/all/20261216141724.1653121-1-usama.arif@linux.dev/
- tip-bot commit: 未获取到
- stable backport: 未获取到

---
id: sched-20261217-001
date: '2026-12-17'
subject: "sched/fair: Ignore marginal capacity gaps in asym idle selection"
subsystem: sched
type: fix
status: under_review
severity: medium
thread_root_msgid: "<20261216174419.2427463-1-arighi@nvidia.com>"
lore_url: "https://lore.kernel.org/all/20261216174419.2427463-1-arighi@nvidia.com/"
authors: [Andrea Righi]
maintainers_involved: []
current_version: v1
patch_series:
  - version: v1
    msgid: "<20261216174419.2427463-1-arighi@nvidia.com>"
    date: '2026-12-16'
    summary: "新增 asym_idle_fits_cpu()：当没有 CPU 比当前 capacity_greater() 时把不 fit 的 CPU 仍视为 fit，避免 asym idle 选核退化为全 domain 扫描"
    review_outcome: "Usama Arif 给 Tested-by（Grace 无回退但很少触发）；Arnav Aghav 生产数据单独使用未恢复 p50 回退"
upstream_commit: null
fixes_commit: null
merged_branch: null
merge_assessment:
  likelihood: medium
  blocking_issues:
    - "缺 sched/fair 维护者 review"
    - "单独使用在生产负载上未恢复 p50 回退，需与 idle-hint 补丁组合评估"
    - "未量化新 fit 路径在生产负载中的触发频率"
  next_action: "等待维护者评审；补充本补丁与 idle-hint 补丁单独/叠加的测试数据及命中率"
contribution_opportunities:
  - kind: testing
    description: "在 Grace/Vera 等 asym capacity 机器上分别测试本补丁、idle-hint 补丁及二者叠加，回帖 idle-hit 率与 wake p99"
  - kind: testing
    description: "统计 asym_idle_fits_cpu() 新分支在生产负载中的触发频率，补齐 Arnav 未测量的空白"
  - kind: review
    description: "核对 max_allowed_capacity/capacity_of() 在 RT/IRQ/thermal 压力与明显容量层级系统上的行为"
generated_at: "2026-12-17T23:59:00+08:00"
source_email_count: 3
related_articles: []
tags: [cfs, perf]
---
