---
id: sched-20261124-007
date: '2026-11-24'
subject: 'sched/uclamp: Fix race condition leading to imbalanced uclamp_rq'
subsystem: sched
type: fix
status: under_review
severity: medium
thread_root_msgid: <20261121041507.39582-2-qyousef@layalina.io>
lore_url: https://lore.kernel.org/all/20261121041507.39582-2-qyousef@layalina.io/
authors:
- Qais Yousef
maintainers_involved:
- Vincent Guittot
current_version: v6
patch_series:
- version: v5
  msgid: <20261103005953.56271-1-qyousef@layalina.io>
  date: '2026-11-03'
  summary: 4 补丁：竞态修复 + UCLAMP_FLAG_IDLE wrapper + RFC revert RT nr_running 越界 + 移出
    core.c 配对
  review_outcome: 无外部 review
- version: v6
  msgid: <20261121041507.39582-2-qyousef@layalina.io>
  date: '2026-11-21'
  summary: 3 补丁：进 idle 校正竞态、wrapper 化、uclamp_rq_{inc,dec} 移出 core.c 与 nr_running 配对；删
    RFC RT revert
  review_outcome: 2/3 获 Kayra Cizmeci Reviewed-by；今日讨论 static key 去留与 init_uclamp_rq
    写法，Vincent 接受示意写法
upstream_commit: null
fixes_commit: null
merged_branch: null
merge_assessment:
  likelihood: medium
  blocking_issues:
  - 无 Peter 等维护者对 v6 1/3 与 3/3 的评审
  - static key 去留未定
  - RT group 节流遗留未闭环
  next_action: 等 Peter 表态是否值得 respin v7，作者据讨论决定是否采用 init_uclamp_rq 新写法
contribution_opportunities:
- kind: testing
  description: 度量去掉 sched_uclamp_used static key 在未用 uclamp 时的开销，为分歧提供数据
- kind: review
  description: 核对 3/3 与 nr_running 配对是否覆盖所有绕过 core 的 enqueue/dequeue 路径
generated_at: '2026-11-25T09:00:00+08:00'
source_email_count: 6
related_articles:
- sched-20261102-021
- sched-20261103-016
- sched-20261121-009
tags:
- uclamp
- rt
- cgroup
title: 'sched/uclamp: Fix race condition leading to imbalanced uclamp_rq'
layout: article
---

## TL;DR

本文为增量更新，完整脉络见下。

- <a class="article-ref" href="/lkm/2026/11/02/sched-20261102-021-sched-uclamp-fix-race-condition-leading-to-imbalanced-uclamp.html">sched-20261102-021</a>：Qais Yousef 给出新方案——把 `uclamp_rq_{inc,dec}()` 与 `{add,sub}_nr_running()` 配对，确保增删即 uclamp 增删；RT 侧需部分 revert `f4ebcbc0d7e00`，`{inc,dec}_rt_tasks()` 简化为 `{add,sub}_nr_running()`（`!group_rt_rq()` 时才调）。
- <a class="article-ref" href="/lkm/2026/11/03/sched-20261103-016-sched-uclamp-fix-race-condition-leading-to-imbalanced-uclamp.html">sched-20261103-016</a>：v5 正式发出，扩为 4 补丁（1/4 竞态修复、2/4 UCLAMP_FLAG_IDLE wrapper、3/4 RFC revert RT `rq->nr_running` 越界管理、4/4 把 `uclamp_rq_{inc,dec}()` 移出 core.c 并与 `{add,sub}_nr_running()` 配对）；暂无外部 review。
- <a class="article-ref" href="/lkm/2026/11/21/sched-20261121-009-sched-uclamp-fix-race-condition-leading-to-imbalanced-uclamp.html">sched-20261121-009</a>：v6 收敛为 3 补丁——1/3 竞态修复（进 idle 时校正）、2/3 UCLAMP_FLAG_IDLE wrapper（获 Kayra Cizmeci Reviewed-by）、3/3 把 `uclamp_rq_{inc,dec}()` 移出 core.c 并与 `{add,sub}_nr_running()` 配对；不再含 v5 的 RFC RT revert。
- <a class="article-ref" href="/lkm/2026/11/24/sched-20261124-007-sched-uclamp-fix-race-condition-leading-to-imbalanced-uclamp.html">sched-20261124-007</a>（今天）：评审围绕 **v6 1/3 依赖的 `sched_uclamp_used` static key 是否应移除**——Christian Loehle 认为 static key 检查几乎免费（分支预测）、enqueue 才是昂贵部分，并愿意补数字（含引入 static key 的原始 netperf）；Vincent Guittot 坚持 static key 是为不启用 uclamp 的用户避免开销，执行到 `p->uclamp[clamp_id].active` 的 `uclamp_rq_dec()` 并非无开销；Qais 不愿移除，随后给出 `init_uclamp_rq()` 改用 `memset(bucket,0)` + `uclamp_rq_set()` 的示意，Vincent 回「Yes, this should be ok」。是否据此 respin v7 待 Peter Zijlstra 表态。

## 背景与问题

（承接 <a class="article-ref" href="/lkm/2026/11/02/sched-20261102-021-sched-uclamp-fix-race-condition-leading-to-imbalanced-uclamp.html">sched-20261102-021</a> / 20261103-016 / 20261121-009）static key `sched_uclamp_used` 非原子翻转使各 CPU/调用点对 `uclamp_is_used()` 返回不一致，`uclamp_rq_inc` 与 `dec` 不对称（inc 无 dec 会留下损坏的 uclamp_rq）；同时 CFS/RT 带宽节流绕开 core enqueue/dequeue 造成 partial-dequeue 计数错乱。v6 的方案是接受 static key 翻转的非原子性（1/3 进入 idle 时校正）+ wrapper 化（2/3）+ 把 uclamp 计数与 `nr_running` 结构性配对（3/3）。

今日讨论焦点转向 v6 1/3 的 static key 本身：Christian 在更早的回帖中质疑是否还需要 static branch；Vincent 则从「不启用 uclamp 的绝大多数用户不应受影响」出发为 static key 辩护，双方就热路径开销各执一词。

## 技术方案

（承接 <a class="article-ref" href="/lkm/2026/11/21/sched-20261121-009-sched-uclamp-fix-race-condition-leading-to-imbalanced-uclamp.html">sched-20261121-009</a>）v6（3 补丁）：
- **1/3**：接受 static key 翻转的非原子性，改在**进入 idle 时**做校正动作，保证该瞬态只在 `uclamp_sched_used` 使能后短暂存在（`init_uclamp_rq()` 改为非 static 供 idle 路径调用）。
- **2/3**：用 `uclamp_rq_is_idle()/set_idle()/clear_idle()` wrapper 替换 `UCLAMP_FLAG_IDLE` 的 open coding。
- **3/3**：把 `uclamp_rq_{inc,dec}()` 从 core.c 移出并与 `{add,sub}_nr_running()` 配对——每个关心 uclamp 的类在更新 nr_running 时同步更新 rq uclamp 状态；RT 侧用 `{inc,dec}_tasks()`；RT group 节流因「不真正 dequeue、只对 nr_running 撒谎」留待后续；顺带删掉 `sched_delayed` 守卫与 `flags` 参数。

今日对 1/3 相关代码给出可选改法（Qais 回复中示意）：`init_uclamp_rq()` 不再整体赋值 `(struct uclamp_rq){ .value = uclamp_none(clamp_id) }`，而是

```c
memset(uc_rq[clamp_id].bucket, 0, sizeof(uc_rq[clamp_id].bucket));
uclamp_rq_set(rq, clamp_id, uclamp_none(clamp_id));
```

Vincent 回复该写法「Yes, this should be ok」（但同时也指出去掉 static key 的非 uclamp 路径含 for_each 等遍历开销，同样适用于其他 feature）。

## 版本演进与当前进展

*current_version: v6（2026-11-21，`<20261121041507.39582-2-qyousef@layalina.io>`，3 补丁）*。今日无新版本；评审集中在 1/3 的 static key 与 `init_uclamp_rq()` 初始化写法，Qais 表示「Peter let me know if this is worth respinning another version」。

## Maintainer 意见与讨论焦点

- **Vincent Guittot（sched/fair 维护者）**：static key 是 numa/cache aware/eas/uclamp 这类 feature 的默认规则——不让未启用者受影响；「executing `uclamp_rq_dec` up to `p->uclamp[clamp_id].active` will not be free of overhead」；并指出同样适用于其他 feature、相关路径含 for_each。对 Qais 给的 `init_uclamp_rq()` 示意表示可以接受（「Yes, this should be ok」）。
- **Christian Loehle（Arm，reviewer）**：理解 static branch 存在的原因，但只要 `p->uclamp[clamp_id].active` 恒为 0（uClamp 从未使用），该检查在任何像样的分支预测器上几乎免费；且 enqueue 路径才是 uClamp 更昂贵的部分；愿意回来补充数字，包括当年引入 static key 的原始 netperf 测试。
- **Qais Yousef（作者）**：倾向不移除 static key（「Removing the static key could bring back the complaints about the overhead as Vincent pointed out. I prefer not to...」），认为 git 历史已记录引入原因；是否值得再 respin 一版交由 Peter 定夺。
- 无 NAK；分歧是性能取舍而非正确性，v6 的 1/3/3/3 仍缺 Peter 等维护者的实质评审。

## 合入评估

*likelihood=medium*。v6 结构收敛、2/3 已有 Reviewed-by，但 1/3 的竞态处理与 static key 去留仍在讨论（Vincent 接受初始化写法但未承诺整体方案），3/3 的 nr_running 配对与 RT group 节流遗留仍缺调度维护者（尤其 Peter）表态。*blocking_issues*：无 Peter 等对 v6 1/3、3/3 的评审；static key 去留与 `init_uclamp_rq()` 写法定案；RT group 节流遗留未闭环。*next_action*：等 Peter 对「是否值得 respin v7」表态，作者据 Vincent/Christian 的讨论决定是否采用 `init_uclamp_rq()` 新写法。

## 效果评估

今日无新 benchmark 数据：Vincent 称去掉 static key 会在 `uclamp_rq_dec` 中引入遍历到 `active` 的开销（定性判断，未见具体数字）；Christian 称分支预测下几乎免费并承诺补 netperf 历史数据，目前未给出数值。正确性收益见 v6 已有描述（修复 uclamp 计数失衡与节流 bypass）。

## 我可以参与的点

- **testing**：补测去掉 `sched_uclamp_used` static key 后在未使用 uClamp 的负载（如原文 netperf 场景）上的开销差异，为 Vincent/Christian 的分歧提供数据；同时验证 1/3 在开启 uclamp + 带宽节流下的计数不变量。
- **review**：核对 3/3 把 `uclamp_rq_{inc,dec}()` 与 `{add,sub}_nr_running()` 配对是否覆盖所有绕过 core 的 enqueue/dequeue 路径（尤其 RT group 节流）。

## 参考链接

- lore thread（v6 1/3）: https://lore.kernel.org/all/20261121041507.39582-2-qyousef@layalina.io/
- v5 cover: https://lore.kernel.org/all/20261103005953.56271-1-qyousef@layalina.io/
- Vincent 谈 static key 开销: https://lore.kernel.org/all/CAKfTPtAT_gPBMaw_xyjkY4TTEA6+kuPBAAyNvMvT4Uq6T42xkA@mail.gmail.com/
- Christian 回应: https://lore.kernel.org/all/8150e8ee-cd2c-41c0-8c5c-3f0c7a087ac2@arm.com/
- Qais 的 init_uclamp_rq 示意: https://lore.kernel.org/all/awVGz7vg874E5C83@aerith/
- Vincent 回应示意: https://lore.kernel.org/all/CAKfTPtDuFrckrkw=FXBOOY8nN93hpwmRYaNi7j5+4_ZhOyZW-Q@mail.gmail.com/
