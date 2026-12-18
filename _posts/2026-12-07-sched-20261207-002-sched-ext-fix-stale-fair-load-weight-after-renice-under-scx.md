---
id: sched-20261207-002
date: '2026-12-07'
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
- Tejun Heo
- Andrea Righi
- Peter Zijlstra
- Linus Torvalds
- Steven Rostedt
current_version: v1
patch_series:
- version: v1
  msgid: <20261204093507.424049cf@gandalf.local.home>
  date: '2026-12-04'
  summary: 在 reweight_task_scx() 顶部（early return 之前）写入 p->se.load = *lw，修复 renice
    或 sched_setattr 切换后返回 fair 时 se.load 保持旧权重；附 QEMU 复现数据，Cc stable
  review_outcome: Tejun 先合入后撤回；Andrea 要求改走 switching_to_fair() + load_avg 的既有 v4 方案；12-05
    起线程演变为 AI 署名讨论，12-07 无技术 review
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
  - 社区对 AI 生成补丁署名 tag 与 authorship 政策尚无定论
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
  description: 推动社区就 AI 生成补丁署名 tag 规范及 switching_to_fair() 方案职责边界形成结论
generated_at: '2026-12-07T23:59:00+08:00'
source_email_count: 4
related_articles:
- sched-20261204-008
- sched-20261205-001
- sched-20261206-003
tags:
- sched_ext
- cfs
title: 'sched_ext: Fix stale fair load weight after renice under SCX'
layout: article
---

## TL;DR

本文为增量更新，完整脉络见下。

- <a class="article-ref" href="/lkm/2026/12/04/sched-20261204-008-sched-ext-fix-stale-fair-load-weight-after-renice-under-scx.html">sched-20261204-008</a>：Steven Rostedt 以 AI 辅助（`From: Steven Rostedt (LLM)`）发出 1 行修复：`set_load_weight()` 在调度类有 `->reweight_task` 时把 `p->se.load` 的写入交给该回调，而 `reweight_task_scx()` 只更新 `p->scx.weight`，导致任务在 SCHED_EXT 下被 renice 后带着旧的 fair load weight，回到 fair（或 fork）时权重不刷新——实测 nice 0/nice 10 两任务的运行时间比从 9.33 退化为 1.00。补丁在 `reweight_task_scx()` 最前面写 `p->se.load = *lw;`。**Tejun Heo 当日晚间先将其合入 `sched_ext/for-7.4-fixes`（加 `# v6.12+`），随后因 Andrea Righi 指出该方向此前已与 Peter Zijlstra、Zicheng Qu 讨论并定为「在 `switching_to_fair()` 里重建权重 + 重算 `load_avg`」而撤回（「Oh, I missed that. Lemme back out the patch.」）**。作者本人也在附言的 [RANT] 中表达了对「AI 生成代码署名」的看法。
- <a class="article-ref" href="/lkm/2026/12/05/sched-20261205-001-sched-ext-fix-stale-fair-load-weight-after-renice-under-scx.html">sched-20261205-001</a>：Steven Rostedt 用 Claude Code 发现并生成了一个 one-line 补丁，修 task 在 SCHED_EXT 下 renice 后 `p->se.load` 保留旧权重的问题（附 QEMU 复现数据）。Tejun Heo 先合入 sched_ext/for-7.4-fixes 又撤回；Andrea Righi 指出正确方向应是在 `switching_to_fair()` 重建权重并同步 `se->avg.load_avg`（Zicheng 的 v4 系列），建议重审该旧系列。邮件列表随后演变为一场关于 AI 生成补丁的作者署名/责任/`Assisted-by` vs `Vibe-coded-with:` 的长时间 RANT 讨论，补丁本身被搁置，技术讨论转向重审旧 v4 方案。
- <a class="article-ref" href="/lkm/2026/12/06/sched-20261206-003-sched-ext-fix-stale-fair-load-weight-after-renice-under-scx.html">sched-20261206-003</a>：补丁本体为在 `reweight_task_scx()` 顶部、early return 之前写入 `p->se.load = *lw;`，覆盖「SCX 下 renice 后卸载调度器」与「同一 `sched_setattr()` 从 SCHED_EXT 切到 SCHED_NORMAL 并改 nice」两条路径；附 QEMU v7.4-rc5 数据（bug 时 nice 0/nice 10 ratio 1.00，打补丁后恢复 9.29），`Fixes: f0e1a0643a59`、`Cc: stable`。12-06 当日仅有 Laurent Pinchart 一条针对 AI 议题的回复，无任何技术 review，合入前景未知。
- sched-20261207（今天）：**讨论完全转到 AI 生成代码的作者身份与社区治理，仍无补丁技术 review**——Steven Rostedt 回应 Laurent Pinchart，称自己并不觉得 AI 生成代码是负面，但困扰于「代码不是自己写的却要挂自己作者名」；Linus Torvalds 回应「people need to just accept that this is the new reality」，强调重要的是人对问题作出反应并让工具产出结果；Lorenzo Stoakes 提出「Idiot + LLM = appalling results；Expert + LLM = force multiplier」，认为审查带宽有限而 AI 提交泛滥是 Linux 的生存风险；Steven 晚间再回复 Linus，澄清补丁不是他提示 AI 找的，而是 AI 在改调度器 governor 时主动发现上游 sched_ext reweight 的 bug 并建议发 stable，主张 authorship 应归 AI、但 Signed-off-by 只能由提交者承担。无新版本补丁、无技术结论。

## 背景与问题

（承接 <a class="article-ref" href="/lkm/2026/12/05/sched-20261205-001-sched-ext-fix-stale-fair-load-weight-after-renice-under-scx.html">sched-20261205-001</a> / <a class="article-ref" href="/lkm/2026/12/06/sched-20261206-003-sched-ext-fix-stale-fair-load-weight-after-renice-under-scx.html">sched-20261206-003</a>）按 RANT 补丁的 changelog（Steven 称主要来自 Claude）：`set_load_weight()` 把变化后的 weight 交给调度类的 `->reweight_task` 回调，只有调度类没有该回调时才自己写 `p->se.load`：

```
if (update_load && p->sched_class->reweight_task)
    p->sched_class->reweight_task(task_rq(p), p, &lw);
else
    p->se.load = lw;
```

`reweight_task_fair()` 会在 reweight 时更新 `se.load`，但 `reweight_task_scx()` 只更新 `p->scx.weight`。因此任务在 ext 类下 nice 值变化后，会保留旧的 fair load weight；任务回到 fair 时 `switched_from_scx()`、`scx_disable_task()` 都不刷新它，fair 也不会在切回时重算权重，fork 还会把 stale `se.load` 复制给子任务。两条触发路径：

- 在 BPF 调度器运行任务时 renice，然后卸载调度器（或把任务移出 SCHED_EXT）；
- 在同一个 `sched_setattr()` 里把任务从 SCHED_EXT 切到 SCHED_NORMAL 并改 nice：`set_load_weight()` 在任务仍属 ext 类但已 disabled 时运行，`reweight_task_scx()` 提前返回。

复现（v7.4-rc5 + QEMU，scx_simple switch-all / scx_qmap -p）：同 CPU 两个 CPU-bound 任务（nice 0 与 nice 10），在 SCX 下对 nice-10 任务 renice 后卸载调度器，3 秒测量：

```
                              nice 0    nice 10   ratio  nice-10 weight
no sched_ext (control)          2711ms     290ms    9.33   112640
reniced under sched_ext         1500ms    1501ms    1.00   1048576 (nice 0)
... with this patch             2708ms     292ms    9.29   112640
```

`sched_setattr()` 场景中 SCHED_EXT 任务以 nice 5 切到 SCHED_NORMAL 时保留了 weight 1048576（nice 0）而非 343040。

2026-12-04 的合入波折（承接 <a class="article-ref" href="/lkm/2026/12/04/sched-20261204-008-sched-ext-fix-stale-fair-load-weight-after-renice-under-scx.html">sched-20261204-008</a>）：Tejun Heo 在看到补丁后先回答「Applied to sched_ext/for-7.4-fixes」并只把 stable 标签改成 `# v6.12+`；Andrea Righi 随后回复指出该问题早有既有结论（此前与 Zicheng Qu、Peter Zijlstra 的讨论，结论是在 `switching_to_fair()` 重建 load weight 并处理 PELT `load_avg`），并引用 Zicheng Qu 的 v4 系列追问为何未落地；Tejun 随即「Oh, I missed that. Lemme back out the patch.」撤回。Steven 接受结论并调侃要回去告诉「junior AI agent」其 patch 不会被接受。

本日新增的背景是讨论性质本身：补丁以 `[RANT][PATCH]`、`From: Steven Rostedt (LLM)` 和 `Assisted-by: Claude:claude-opus-5-5` 发出，作者在补丁内公开说明代码由 AI agent 生成，引发了对 AI 生成代码署名（ authorship / Signed-off-by / Assisted-by / `Vibe-coded-with:`）与社区审查带宽的长篇讨论；本日四封邮件全部是这一讨论的延续，未触及补丁代码本身。

## 技术方案

（承接 <a class="article-ref" href="/lkm/2026/12/05/sched-20261205-001-sched-ext-fix-stale-fair-load-weight-after-renice-under-scx.html">sched-20261205-001</a> / <a class="article-ref" href="/lkm/2026/12/06/sched-20261206-003-sched-ext-fix-stale-fair-load-weight-after-renice-under-scx.html">sched-20261206-003</a>）补丁为一行改动：在 `reweight_task_scx()` 顶部、任何 early return 之前把新 weight 写进 `se.load`（赋值 `*lw` 整体拷贝 `struct load_weight`），从而同时覆盖「SCX 下 renice 后卸载」与「`sched_setattr()` 在已 disabled 的 ext 任务上 reweight」两条路径。作者论证：任务在 ext 类时并不在任何 cfs_rq 上，因此这个普通 store 与 `set_load_weight()` 对 rt/dl/idle 任务所做的写法相同。补丁带 `Fixes: f0e1a0643a59 ("sched_ext: Implement BPF extensible scheduler class")` 与 `Cc: stable@kernel.org`。

此前讨论中被提出的替代方向（维护者 Andrea Righi 主张，后由 Peter Zijlstra 在 12-05 给出 rebase）：不是让 sched_ext 维护 fair 的 inactive 状态，而是让 fair 在 enqueue 前自行准备状态——在 `switching_to_fair()` 重建 load weight，并同步重算 PELT `se->avg.load_avg`（对应 Zicheng Qu 2026-06-24 的 v4 系列；Peter 在 12-05 给出 `update_load()` helper 的 rebase diff，尚未形成正式 v5）。本日邮件未提出新的技术方案，也未对这些方案作出取舍。

## 版本演进与当前进展

*current_version: v1（2026-12-04，`<20261204093507.424049cf@gandalf.local.home>`，单补丁）*。

- 2026-12-04：Steven 发出 `[RANT][PATCH]` 单补丁；Tejun 先合入 `sched_ext/for-7.4-fixes` 后因 Andrea 指出已有 `switching_to_fair()` v4 方案而撤回；Peter 表示会找回旧 v4 并贴出 rebase diff；Linus/Steven/Andrea/Peter/Sasha 等展开 AI 署名讨论。
- 2026-12-05：Peter 贴出 `update_load()`/`switching_to_fair()` rebase diff（另文 <a class="article-ref" href="/lkm/2026/12/05/sched-20261205-002-sched-fair-keep-load-avg-in-sync-after-reweighting.html">sched-20261205-002</a> 覆盖）；RANT 线程继续，无新版本补丁。
- 2026-12-06：Laurent Pinchart 回复 RANT 讨论（非技术）；补丁无技术 review，无 v2。
- **2026-12-07（今天）**：Steven 回复 Laurent，Linus 回应「Welcome to reality」，Lorenzo Stoakes 加入讨论，Steven 再回 Linus 澄清 AI 主动发现 bug 的过程；**仍无 v2、仍无 sched_ext 维护者对补丁的技术评审**。

## Maintainer 意见与讨论焦点

- **Linus Torvalds（主线维护者）**：今天表态「I really think people need to just accept that this is the new reality」，把 LLM 视为仍属 pattern matching 但能力已大幅增强的工具，强调「The important thing was that you reacted to the problem and asked it to do so and got the result. Welcome to reality.」；此前（12-04/05）他强调工具不是作者（「tools are not authors」），提交者要承担责任。
- **Steven Rostedt（补丁提交者/作者，tracing 维护者）**：今天详细解释其不适感——AI 完成了找 bug、写测试、验证、写 patch/changelog/commit 的全部思考，自己只是「mentoring it」并看着 token 计数上涨；认为不能把 credit 归于未做工作的自己；同时认为禁止 AI 已不可能（「like using a plunger to stop a leak in the Hoover Dam」），主张要教新开发者先手写代码并提供激励。晚间再回 Linus：AI 不是他提示去找 bug，而是做自己的 scheduler governors 时主动发现上游 sched_ext reweight bug 并建议发 stable、还知道用 `get_maintainers.pl` 找未列出的作者；他认为「authorship really belongs to the AI and not to the one submitting it」，但「It just can't have the Signed-off-by」。
- **Lorenzo Stoakes（ARM，社区 reviewer）**：认同分歧核心是「Idiot + LLM = appalling results；Expert + LLM = force multiplier」；指出 review bandwidth 有限而 schloppers 无限，是 Linux 的 existential risk；强调仍需要 expertise 与「disagreeable willingness to push back on LLMs」，「Let's not mourn the death of the software engineer just yet」。
- **Laurent Pinchart（前日参与者，被回复者）**：12-06 回复围绕 AI 议题，本日邮件引用其观点作为讨论起点。
- **技术侧维护者意见（承接前日，未改变）**：Tejun Heo 已撤回补丁；Andrea Righi 坚持应在 `switching_to_fair()` 修并同步 `se->avg.load_avg`，要求在 `reweight_task_scx()` 写 fair 状态之前先重审 Zicheng v4；Peter Zijlstra 承认旧系列因流程遗漏，已给出 rebase diff。本日无人对补丁代码本身发表新意见，也无 NAK，但补丁处于撤回/搁置状态，署名与 AI 政策争议仍未收敛。

## 合入评估

*likelihood=low*。补丁本身已被 Tejun 从 `sched_ext/for-7.4-fixes` 撤回，维护者 Andrea Righi 明确指出实现方向错误（应在 `switching_to_fair()` 重建权重并同步 PELT `load_avg`），应走既有 v4 路线；本日讨论完全聚焦 AI 署名与社区治理，未出现任何技术性支持或新方案，也未产生 v2。*blocking_issues*：① 维护者认为方向错误（`reweight_task_scx()` 不应写 fair 状态；应走 `switching_to_fair()` + `update_load()`/`load_avg` 路线）；② Zicheng v4 系列仍需找回并重审，尚无正式 v5；③ 社区对 AI 生成补丁的署名 tag（`Assisted-by` vs `Vibe-coded-with:`）及作者身份政策未定；④ 补丁已被撤回。*next_action*：若继续解决该 bug，应基于 `switching_to_fair()` + `load_avg` 同步的 rebase 版本发正式补丁并补测试；AI 署名规范需社区另行形成结论，短期不推动本补丁合入。

## 效果评估

（承接 <a class="article-ref" href="/lkm/2026/12/05/sched-20261205-001-sched-ext-fix-stale-fair-load-weight-after-renice-under-scx.html">sched-20261205-001</a> / <a class="article-ref" href="/lkm/2026/12/06/sched-20261206-003-sched-ext-fix-stale-fair-load-weight-after-renice-under-scx.html">sched-20261206-003</a>）补丁 changelog 给出的 QEMU/v7.4-rc5 数据：控制组 nice 0/nice 10 分别 2711ms/290ms（ratio 9.33，nice-10 weight 112640）；reniced under sched_ext 下为 1500ms/1501ms（ratio 1.00，stale weight 1048576）；打补丁后恢复为 2708ms/292ms（ratio 9.29，weight 112640）；`sched_setattr()` 场景中 SCHED_EXT→SCHED_NORMAL 且 nice 5 保留 1048576（应为 343040）。为作者（借助 AI 生成）的复现数据，未见第三方独立复现。本日讨论无新增量化数据。

## 我可以参与的点

- **testing**：在 v7.4-rc5/最新 tip 上独立复跑 QEMU scx_simple 与 scx_qmap -p 两条路径，验证 stale `se.load`/`avg.load_avg` 现象，并测试 Zicheng v4 rebase 版本返回 fair 后的权重与 PELT 一致性。
- **review**：审阅 Peter 贴出的 `update_load()`/`switching_to_fair()` rebase diff 是否覆盖 `reweight_eevdf()`、`reweight_entity()` 与 `init_tg_cfs_entry()` 全部调用点，并评估 sched_ext 任务切回 fair 的语义。
- **discussion**：在列表上推动社区就 AI 生成补丁的署名 tag（`Assisted-by` vs `Vibe-coded-with:`）形成明确结论，并把 RANT 线程的讨论拉回 `switching_to_fair()` 方案与 `reweight_task_scx()` 的职责边界。

## 参考链接

- RANT 根邮件（补丁与复现数据）: https://lore.kernel.org/all/20261204093507.424049cf@gandalf.local.home/
- Steven Rostedt 回复 Laurent（今天）: https://lore.kernel.org/all/20261206184055.541468d0@robin/
- Linus Torvalds 回复（今天）: https://lore.kernel.org/all/CAHk-=wjVEgu5eSZh0oiu8VT0hQmxSBth0=6KAYa9+sphcRX+HQ@mail.gmail.com/
- Lorenzo Stoakes 回复（今天）: https://lore.kernel.org/all/axZ75jXxF8qStvdo@gremlin/
- Steven Rostedt 再回 Linus（今天）: https://lore.kernel.org/all/20261207084255.0a00f223@gandalf.local.home/
- Laurent Pinchart 前日回复（被回复消息）: https://lore.kernel.org/all/20261206072525.GA1047183@killaraus.ideasonboard.com/
- tip-bot commit: 未获取到
- stable backport: 未获取到
