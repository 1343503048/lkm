---
id: sched-20261208-003
date: '2026-12-08'
subject: 'sched_ext: Fix stale fair load weight after renice under SCX'
subsystem: sched
type: discussion
status: stalled
severity: medium
thread_root_msgid: <20261204093507.424049cf@gandalf.local.home>
lore_url: https://lore.kernel.org/all/20261204093507.424049cf@gandalf.local.home/
authors:
- Steven Rostedt
maintainers_involved:
- Linus Torvalds
- Steven Rostedt
- Tejun Heo
- Andrea Righi
- Peter Zijlstra
- Mark Brown
current_version: v1
patch_series:
- version: v1
  msgid: <20261204093507.424049cf@gandalf.local.home>
  date: '2026-12-04'
  summary: 在 reweight_task_scx() 顶部（early return 之前）写入 p->se.load = *lw，修复 renice
    或 sched_setattr 切换后返回 fair 时 se.load 保持旧权重；附 QEMU 复现数据，Cc stable
  review_outcome: Tejun 先合入后撤回；Andrea 要求改走 switching_to_fair() + load_avg 的既有 v4 方案；12-05
    起线程演变为 AI 署名讨论，12-07/12-08 仍无技术 review
upstream_commit: null
fixes_commit: f0e1a0643a59
merged_branch: null
merge_assessment:
  likelihood: low
  blocking_issues:
  - 维护者认为方向错误：应在 switching_to_fair() 重建权重并同步 se->avg.load_avg，而非在 reweight_task_scx()
    写 fair 状态
  - Zicheng 的 v4 旧系列被遗漏，需找回并重审
  - 补丁已被从 sched_ext/for-7.4-fixes 撤回
  - 社区对 AI 生成补丁署名/门户政策尚无定论
  next_action: 等待 Peter 找回 Zicheng v4 并重审；若要继续应基于 switching_to_fair() + update_load()
    rebase 版本发正式补丁
contribution_opportunities:
- kind: testing
  description: 在 v7.4-rc5/tip 上复跑 scx_simple 与 scx_qmap -p 两条 stale weight 复现路径并验证
    v4 rebase 修复
- kind: review
  description: 审阅 update_load()/switching_to_fair() rebase diff 对 reweight_eevdf/reweight_entity/init_tg_cfs_entry
    调用点的覆盖与 PELT 一致性
- kind: discussion
  description: 推动社区就 AI 生成补丁署名与治理规范及 switching_to_fair() 方案职责边界形成结论
generated_at: '2026-12-08T23:59:00+08:00'
source_email_count: 6
related_articles:
- sched-20261204-008
- sched-20261205-001
- sched-20261206-003
- sched-20261207-002
tags:
- sched_ext
- cfs
title: 'sched_ext: Fix stale fair load weight after renice under SCX'
layout: article
---

## TL;DR

本文为增量更新，完整脉络见下。

- <a class="article-ref" href="/lkm/2026/12/04/sched-20261204-008-sched-ext-fix-stale-fair-load-weight-after-renice-under-scx.html">sched-20261204-008</a>：Steven Rostedt 以 AI 辅助（`From: Steven Rostedt (LLM)`）发出 1 行修复：`set_load_weight()` 在调度类有 `->reweight_task` 时把 `p->se.load` 的写入交给该回调，而 `reweight_task_scx()` 只更新 `p->scx.weight`，导致任务在 SCHED_EXT 下被 renice 后带着旧的 fair load weight，回到 fair（或 fork）时权重不刷新——实测 nice 0/nice 10 两任务的运行时间比从 9.33 退化为 1.00。补丁在 `reweight_task_scx()` 最前面写 `p->se.load = *lw;`。**Tejun Heo 先将其合入 `sched_ext/for-7.4-fixes`（加 `# v6.12+`），随后因 Andrea Righi 指出该方向此前已与 Peter Zijlstra、Zicheng Qu 讨论并定为「在 `switching_to_fair()` 里重建权重 + 重算 `load_avg`」而撤回**。作者也在附言的 [RANT] 中表达对「AI 生成代码署名」的看法。
- <a class="article-ref" href="/lkm/2026/12/05/sched-20261205-001-sched-ext-fix-stale-fair-load-weight-after-renice-under-scx.html">sched-20261205-001</a>：Steven Rostedt 用 Claude Code 发现并生成 one-line 补丁，修 SCHED_EXT 下 renice 后 `p->se.load` 保留旧权重的问题（附 QEMU 复现数据）。Tejun Heo 先合入 `sched_ext/for-7.4-fixes` 又撤回；Andrea Righi 指出正确方向应是在 `switching_to_fair()` 重建权重并同步 `se->avg.load_avg`（Zicheng 的 v4 系列），建议重审旧系列。邮件列表随后演变为关于 AI 生成补丁署名/责任/`Assisted-by` vs `Vibe-coded-with:` 的长时间 RANT 讨论，补丁本身被搁置，技术讨论转向重审旧 v4 方案。
- <a class="article-ref" href="/lkm/2026/12/06/sched-20261206-003-sched-ext-fix-stale-fair-load-weight-after-renice-under-scx.html">sched-20261206-003</a>：补丁本体为在 `reweight_task_scx()` 顶部、early return 之前写入 `p->se.load = *lw;`，覆盖「SCX 下 renice 后卸载调度器」与「同一 `sched_setattr()` 从 SCHED_EXT 切到 SCHED_NORMAL 并改 nice」两条路径；附 QEMU v7.4-rc5 数据（bug 时 nice 0/nice 10 ratio 1.00，打补丁后恢复 9.29），`Fixes: f0e1a0643a59`、`Cc: stable`。12-06 当日仅有 Laurent Pinchart 一条针对 AI 议题的回复，无任何技术 review，合入前景未知。
- <a class="article-ref" href="/lkm/2026/12/07/sched-20261207-002-sched-ext-fix-stale-fair-load-weight-after-renice-under-scx.html">sched-20261207-002</a>：讨论完全转到 AI 生成代码的作者身份与社区治理，仍无补丁技术 review——Steven Rostedt 回应 Laurent Pinchart，称自己并不觉得 AI 生成代码是负面，但困扰于「代码不是自己写的却要挂自己作者名」；Linus Torvalds 回应「people need to just accept that this is the new reality」，强调重要的是人对问题作出反应并让工具产出结果；Lorenzo Stoakes 提出「Idiot + LLM = appalling results；Expert + LLM = force multiplier」，认为审查带宽有限而 AI 提交泛滥是 Linux 的生存风险；Steven 晚间再回复 Linus，澄清补丁不是他提示 AI 找的，而是 AI 在改调度器 governor 时主动发现上游 sched_ext reweight 的 bug 并建议发 stable，主张 authorship 应归 AI、但 Signed-off-by 只能由提交者承担。无新版本补丁、无技术结论。
- <a class="article-ref" href="/lkm/2026/12/08/sched-20261208-003-sched-ext-fix-stale-fair-load-weight-after-renice-under-scx.html">sched-20261208-003</a>（今天）：**讨论仍是 AI 署名与社区治理的延续，无任何补丁技术 review**——Steven Rostedt 回应 Lorenzo，称想设立「先用非 AI 补丁积累一定数量才能用 AI 提交」的要求，认为只有在不用 AI 手动写的过程中才能真正理解代码，「It's fine to have AI review your code, but if you are not making the modifications yourself, you are likely shutting off your brain」；Lorenzo 回应「There are near-infinite 1's + growing. 2's are being chased out and potential 2's are being discouraged」「1's have to be ignored (only viable solution), 2's have to be listened to」，并称「it's pushed me to the point of dropping all my reviewerships」、mm 已持续数月；Steven 澄清主要针对新贡献者，认为不懂代码只为打卡的 AI 提交「There's no skin in the game」，宁愿他们先手写代码；Chris Down 回应 Linus 关于 authorship 的说法，举 0-day robot 署名 375 个 commit（如 `0b86f02d91c8`）为例，并给出 `Fixes:` 统计——同一作者一年内修复约占 40%（今年 36%），若原 commit 是作者最早三个之一则降至约 20%，故「who writes the fix is only a rough measure of who took responsibility」；Mark Brown 补充在驱动类子系统看到的高比例生成补丁是「people doing quirks or fixes for their hardware」。补丁本身仍为 v1、已撤回/搁置，无 v2。

## 背景与问题

（承接 <a class="article-ref" href="/lkm/2026/12/05/sched-20261205-001-sched-ext-fix-stale-fair-load-weight-after-renice-under-scx.html">sched-20261205-001</a> / <a class="article-ref" href="/lkm/2026/12/06/sched-20261206-003-sched-ext-fix-stale-fair-load-weight-after-renice-under-scx.html">sched-20261206-003</a>）按 RANT 补丁的 changelog：`set_load_weight()` 把变化后的 weight 交给调度类的 `->reweight_task` 回调，只有调度类没有该回调时才自己写 `p->se.load`：

```
if (update_load && p->sched_class->reweight_task)
    p->sched_class->reweight_task(task_rq(p), p, &lw);
else
    p->se.load = lw;
```

`reweight_task_fair()` 会在 reweight 时更新 `se.load`，但 `reweight_task_scx()` 只更新 `p->scx.weight`。因此任务在 ext 类下 nice 值变化后保留旧的 fair load weight；任务回到 fair 时 `switched_from_scx()`、`scx_disable_task()` 都不刷新它，fair 也不会在切回时重算权重，fork 还会把 stale `se.load` 复制给子任务。两条触发路径：

- 在 BPF 调度器运行任务时 renice，然后卸载调度器（或把任务移出 SCHED_EXT）；
- 在同一个 `sched_setattr()` 里把任务从 SCHED_EXT 切到 SCHED_NORMAL 并改 nice：`set_load_weight()` 在任务仍属 ext 类但已 disabled 时运行，`reweight_task_scx()` 提前返回。

复现（v7.4-rc5 + QEMU，scx_simple switch-all / scx_qmap -p）：同 CPU 两个 CPU-bound 任务（nice 0 与 nice 10），在 SCX 下对 nice-10 任务 renice 后卸载调度器，3 秒测量：

```
                              nice 0    nice 10   ratio  nice-10 weight
no sched_ext (control)          2711ms     290ms    9.33   112640
reniced under sched_ext         1500ms    1501ms    1.00   1048576 (nice 0)
... with this patch             2708ms     292ms    9.29   112640
```

`sched_setattr()` 场景中 SCHED_EXT 任务以 nice 5 切到 SCHED_NORMAL 时保留 weight 1048576（nice 0）而非 343040。

2026-12-04 的合入波折（承接 <a class="article-ref" href="/lkm/2026/12/04/sched-20261204-008-sched-ext-fix-stale-fair-load-weight-after-renice-under-scx.html">sched-20261204-008</a>）：Tejun Heo 先回答「Applied to sched_ext/for-7.4-fixes」并只把 stable 标签改成 `# v6.12+`；Andrea Righi 随后指出该问题早有结论（与 Zicheng Qu、Peter Zijlstra 讨论定为在 `switching_to_fair()` 重建 load weight 并处理 PELT `load_avg`），引用 Zicheng Qu 的 v4 系列追问为何未落地；Tejun 随即「Oh, I missed that. Lemme back out the patch.」撤回。Steven 接受结论。

自 12-05 起讨论性质转为社区治理：补丁以 `[RANT][PATCH]`、`From: Steven Rostedt (LLM)` 和 `Assisted-by: Claude:claude-opus-5-5` 发出，作者公开说明代码由 AI agent 生成，引发对 AI 生成代码署名（authorship / Signed-off-by / Assisted-by / `Vibe-coded-with:`）与审查带宽的长篇讨论；今天六封邮件全部是这一治理讨论的延续，未触及补丁代码或 `switching_to_fair()` 方案。

## 技术方案

（承接 <a class="article-ref" href="/lkm/2026/12/05/sched-20261205-001-sched-ext-fix-stale-fair-load-weight-after-renice-under-scx.html">sched-20261205-001</a> / <a class="article-ref" href="/lkm/2026/12/06/sched-20261206-003-sched-ext-fix-stale-fair-load-weight-after-renice-under-scx.html">sched-20261206-003</a>）补丁为一行改动：在 `reweight_task_scx()` 顶部、任何 early return 之前把新 weight 写进 `se.load`（赋值 `*lw` 整体拷贝 `struct load_weight`），同时覆盖「SCX 下 renice 后卸载」与「`sched_setattr()` 在已 disabled 的 ext 任务上 reweight」两条路径。作者论证：任务在 ext 类时不在任何 cfs_rq 上，这个普通 store 与 `set_load_weight()` 对 rt/dl/idle 任务所做写法相同。补丁带 `Fixes: f0e1a0643a59 ("sched_ext: Implement BPF extensible scheduler class")` 与 `Cc: stable@kernel.org`。

此前讨论中被提出的替代方向（维护者 Andrea Righi 主张，Peter Zijlstra 在 12-05 给出 rebase）：不是让 sched_ext 维护 fair 的 inactive 状态，而是让 fair 在 enqueue 前自行准备状态——在 `switching_to_fair()` 重建 load weight，并同步重算 PELT `se->avg.load_avg`（对应 Zicheng Qu 2026-06-24 的 v4 系列；Peter 在 12-05 给出 `update_load()` helper 的 rebase diff，尚未形成正式 v5）。

今天邮件未提出任何新的技术方案或代码改动；治理讨论中的可选提议（Steven 的「非 AI 补丁门槛」、Lorenzo 的「忽略不可信提交、倾听可信提交者」）均非技术实现。

## 版本演进与当前进展

*current_version: v1（2026-12-04，`<20261204093507.424049cf@gandalf.local.home>`，单补丁）*。

- 2026-12-04：Steven 发出 `[RANT][PATCH]` 单补丁；Tejun 先合入 `sched_ext/for-7.4-fixes` 后因 Andrea 指出已有 `switching_to_fair()` v4 方案而撤回；Peter 表示会找回旧 v4 并贴出 rebase diff；Linus/Steven/Andrea/Peter/Sasha 等展开 AI 署名讨论。
- 2026-12-05：Peter 贴出 `update_load()`/`switching_to_fair()` rebase diff（另文 <a class="article-ref" href="/lkm/2026/12/05/sched-20261205-002-sched-fair-keep-load-avg-in-sync-after-reweighting.html">sched-20261205-002</a> 覆盖）；RANT 线程继续，无新版本补丁。
- 2026-12-06：Laurent Pinchart 回复 RANT 讨论（非技术）；补丁无技术 review，无 v2。
- 2026-12-07：Steven 回复 Laurent，Linus 回应「Welcome to reality」，Lorenzo 加入讨论，Steven 再回 Linus 澄清 AI 主动发现 bug 的过程；仍无 v2、无 sched_ext 维护者对补丁的技术评审。
- **2026-12-08（今天）**：Steven Rostedt、Lorenzo Stoakes、Chris Down、Mark Brown 继续 AI 政策讨论；**仍无 v2、仍无 sched_ext 维护者对补丁的技术评审，补丁保持撤回/搁置**。

## Maintainer 意见与讨论焦点

- **Steven Rostedt（补丁提交者/作者，tracing 维护者）**：今天回应 Lorenzo，提议可设立「先有若干非 AI 补丁才能用 AI 提交」的门槛；认为 Sashiko 帮自己找 bug 但仍手工修复，希望「decrease the number of 1s and increase the number of 2s」；强调理解代码只能靠不用 AI 手动工作，「It's fine to have AI review your code, but if you are not making the modifications yourself, you are likely shutting off your brain」；随后澄清主要担心新贡献者「There's way too many AI vibe coders that just want to check off a box to have their name in the Linux kernel」「There's no skin in the game」，对陌生新贡献者更愿意看他们手写代码，而不是把自己的 review 喂给 AI bots。
- **Lorenzo Stoakes（ARM，社区 reviewer）**：反驳「要求聪明人不用工具很傻」并称识别 AI 是打不赢的军备竞赛；核心立场「There are near-infinite 1's + growing. 2's are being chased out and potential 2's are being discouraged」「1's have to be ignored (only viable solution), 2's have to be listened to」；并称该问题已让自己想放弃 reviewer 职责，mm 已持续数月。
- **Chris Down（社区成员）**：回应 Linus「不应把 authorship 推给工具」——指出 0-day robot 署名 375 个 commit（如 `0b86f02d91c8`）且有三分之一仅维护者签收，说明工具有署名先例；给出 Fixes 统计：同一作者一年内修复约 40%（今年 36%），作者最早三个 commit 被 fix 的比例降至约 20%，因此「who writes the fix is only a rough measure of who took responsibility」。
- **Mark Brown（维护者）**：补充许多驱动类子系统收到的生成补丁是「people doing quirks or fixes for their hardware」，说明问题在不同子系统表现不同。
- **Linus Torvalds（主线维护者，前日）**：强调「people need to just accept that this is the new reality」「The important thing was that you reacted to the problem and asked it to do so and got the result. Welcome to reality.」同时坚持「tools are not authors」，提交者要为发出的补丁负责。
- **技术侧维护者意见（承接前日，未改变）**：Tejun Heo 已撤回补丁；Andrea Righi 坚持应在 `switching_to_fair()` 修并同步 `se->avg.load_avg`，要求先重审 Zicheng v4；Peter Zijlstra 承认旧系列因流程遗漏，已给出 rebase diff。今天无人对补丁代码本身发表意见，也无 NAK。
- 未决焦点完全在治理层：AI 生成补丁的作者身份与署名 tag、是否设门槛/如何识别不可信提交、审查带宽如何保护。

## 合入评估

*likelihood=low*。补丁本体已被 Tejun 从 `sched_ext/for-7.4-fixes` 撤回，维护者 Andrea Righi 明确指出实现方向错误（应在 `switching_to_fair()` 重建权重并同步 PELT `load_avg`），应走既有 v4 路线；今天讨论完全聚焦 AI 署名与社区治理，未出现任何技术性支持或新方案，也未产生 v2。*blocking_issues*：① 维护者认为方向错误（`reweight_task_scx()` 不应写 fair 状态；应走 `switching_to_fair()` + `update_load()`/`load_avg` 路线）；② Zicheng v4 系列仍需找回并重审，尚无正式 v5；③ 社区对 AI 生成补丁的署名 tag 与 authorship 政策未定；④ 补丁已被撤回。*next_action*：若继续解决该 bug，应基于 `switching_to_fair()` + `load_avg` 同步的 rebase 版本发正式补丁并补测试；AI 署名规范需社区另行形成结论，短期不推动本补丁合入。

## 效果评估

（承接 <a class="article-ref" href="/lkm/2026/12/05/sched-20261205-001-sched-ext-fix-stale-fair-load-weight-after-renice-under-scx.html">sched-20261205-001</a> / <a class="article-ref" href="/lkm/2026/12/06/sched-20261206-003-sched-ext-fix-stale-fair-load-weight-after-renice-under-scx.html">sched-20261206-003</a>）补丁 changelog 给出的 QEMU/v7.4-rc5 数据：控制组 nice 0/nice 10 分别 2711ms/290ms（ratio 9.33，nice-10 weight 112640）；reniced under sched_ext 下 1500ms/1501ms（ratio 1.00，stale weight 1048576）；打补丁后 2708ms/292ms（ratio 9.29，weight 112640）；`sched_setattr()` 场景中 SCHED_EXT→SCHED_NORMAL 且 nice 5 保留 1048576（应为 343040）。为作者（借助 AI 生成）的复现数据，未见第三方独立复现。今天讨论无新增量化数据；Chris Down 给出的 Fixes 统计（约 40% / 最早三 commit 约 20%）为社区治理数据，非本补丁效果数据。

## 我可以参与的点

- **testing**：在 v7.4-rc5/最新 tip 上独立复跑 QEMU scx_simple 与 scx_qmap -p 两条路径，验证 stale `se.load`/`avg.load_avg` 现象，并测试 Zicheng v4 rebase 版本返回 fair 后的权重与 PELT 一致性。
- **review**：审阅 Peter 贴出的 `update_load()`/`switching_to_fair()` rebase diff 是否覆盖 `reweight_eevdf()`、`reweight_entity()` 与 `init_tg_cfs_entry()` 全部调用点，并评估 sched_ext 任务切回 fair 的语义。
- **discussion**：在列表上推动社区就 AI 生成补丁的署名、门槛与治理机制形成明确结论，并把 RANT 线程的讨论拉回 `switching_to_fair()` 方案与 `reweight_task_scx()` 的职责边界。

## 参考链接

- RANT 根邮件（补丁与复现数据）: https://lore.kernel.org/all/20261204093507.424049cf@gandalf.local.home/
- Linus Torvalds 前日回复: https://lore.kernel.org/all/CAHk-=wjVEgu5eSZh0oiu8VT0hQmxSBth0=6KAYa9+sphcRX+HQ@mail.gmail.com/
- Steven Rostedt 回复 Lorenzo（今天）: https://lore.kernel.org/all/20261207123009.4973d368@gandalf.local.home/
- Lorenzo Stoakes 回复 Steven（今天）: https://lore.kernel.org/all/axbtv-Pb6v4qvH07@gremlin/
- Steven Rostedt 再回复（今天）: https://lore.kernel.org/all/20261207125319.61965ab9@gandalf.local.home/
- Lorenzo Stoakes 再回复（今天）: https://lore.kernel.org/all/axb0aKbLk-kXzDk4@gremlin/
- Chris Down 回复 Linus（今天）: https://lore.kernel.org/all/axcnqVv8DIFubBnG@chrisdown.name/
- Mark Brown 回复（今天）: https://lore.kernel.org/all/270e499f-422a-41e1-befa-7b6bbebfed42@sirena.org.uk/
- tip-bot commit: 未获取到
- stable backport: 未获取到
