---
id: sched-20261209-004
date: '2026-12-09'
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
  summary: 在 reweight_task_scx() 顶部（early return 之前）写入 p->se.load = *lw，修复 renice/sched_setattr
    后返回 fair 时 se.load 保持旧权重；附 QEMU 复现数据与 Cc stable
  review_outcome: Tejun 先合入后撤回；Andrea 要求改走 switching_to_fair() + load_avg 既有 v4 方案；12-05
    起线程演变为 AI 署名讨论，12-09 仍无技术 review
upstream_commit: null
fixes_commit: f0e1a0643a59
merged_branch: null
merge_assessment:
  likelihood: low
  blocking_issues:
  - 维护者认为方向错误：应在 switching_to_fair() 重建权重并同步 se->avg.load_avg，而非在 reweight_task_scx()
    写 fair 状态
  - Zicheng Qu 的 v4 旧系列被遗漏，需找回并重审
  - 补丁已被从 sched_ext/for-7.4-fixes 撤回
  - 社区对 AI 生成补丁署名 tag 与 authorship 政策尚无定论
  next_action: 等待维护者找回 Zicheng v4 并重审；若要继续应基于 switching_to_fair() + update_load()
    rebase 版本发正式补丁
contribution_opportunities:
- kind: testing
  description: 在 v7.4-rc5/tip 上复跑 scx_simple 与 scx_qmap -p 两条 stale weight 复现路径并验证
    v4 rebase 修复
- kind: review
  description: 审阅 update_load()/switching_to_fair() rebase diff 对 reweight_eevdf/reweight_entity/init_tg_cfs_entry
    调用点的覆盖与 PELT 一致性
- kind: discussion
  description: 推动社区就 AI 生成补丁署名规范及 switching_to_fair() 方案职责边界形成结论
generated_at: '2026-12-09T23:59:00+08:00'
source_email_count: 2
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

- <a class="article-ref" href="/lkm/2026/12/04/sched-20261204-008-sched-ext-fix-stale-fair-load-weight-after-renice-under-scx.html">sched-20261204-008</a>：Steven Rostedt 以 AI 辅助（`From: Steven Rostedt (LLM)`）发出 1 行修复：`set_load_weight()` 在调度类有 `->reweight_task` 时把 `p->se.load` 的写入交给该回调，而 `reweight_task_scx()` 只更新 `p->scx.weight`，导致任务在 SCHED_EXT 下被 renice 后带着旧的 fair load weight，回到 fair（或 fork）时权重不刷新——实测 nice 0/nice 10 两任务的运行时间比从 9.33 退化为 1.00。补丁在 `reweight_task_scx()` 最前面写 `p->se.load = *lw;`。**Tejun Heo 当日晚间先将其合入 `sched_ext/for-7.4-fixes`（加 `# v6.12+`），随后因 Andrea Righi 指出该方向此前已与 Peter Zijlstra、Zicheng Qu 讨论并定为「在 `switching_to_fair()` 里重建权重 + 重算 `load_avg`」而撤回（「Oh, I missed that. Lemme back out the patch.」）**。作者本人也在附言的 [RANT] 中表达了对「AI 生成代码署名」的看法。
- <a class="article-ref" href="/lkm/2026/12/05/sched-20261205-001-sched-ext-fix-stale-fair-load-weight-after-renice-under-scx.html">sched-20261205-001</a>：Steven Rostedt 用 Claude Code 发现并生成了一个 one-line 补丁，修 task 在 SCHED_EXT 下 renice 后 `p->se.load` 保留旧权重的问题（附 QEMU 复现数据）。Tejun Heo 先合入 sched_ext/for-7.4-fixes 又撤回；Andrea Righi 指出正确方向应是在 `switching_to_fair()` 重建权重并同步 `se->avg.load_avg`（Zicheng 的 v4 系列），建议重审该旧系列。邮件列表随后演变为一场关于 AI 生成补丁的作者署名/责任/`Assisted-by` vs `Vibe-coded-with:` 的长时间 RANT 讨论，补丁本身被搁置，技术讨论转向重审旧 v4 方案。
- <a class="article-ref" href="/lkm/2026/12/06/sched-20261206-003-sched-ext-fix-stale-fair-load-weight-after-renice-under-scx.html">sched-20261206-003</a>：补丁本体为在 `reweight_task_scx()` 顶部、early return 之前写入 `p->se.load = *lw;`，覆盖「SCX 下 renice 后卸载调度器」与「同一 `sched_setattr()` 从 SCHED_EXT 切到 SCHED_NORMAL 并改 nice」两条路径；附 QEMU v7.4-rc5 数据（bug 时 nice 0/nice 10 ratio 1.00，打补丁后恢复 9.29），`Fixes: f0e1a0643a59`、`Cc: stable`。12-06 当日仅有 Laurent Pinchart 一条针对 AI 议题的回复，无任何技术 review，合入前景未知。
- <a class="article-ref" href="/lkm/2026/12/07/sched-20261207-002-sched-ext-fix-stale-fair-load-weight-after-renice-under-scx.html">sched-20261207-002</a>：讨论完全转到 AI 生成代码的作者身份与社区治理，仍无补丁技术 review——Steven Rostedt 回应 Laurent Pinchart，称自己并不觉得 AI 生成代码是负面，但困扰于「代码不是自己写的却要挂自己作者名」；Linus Torvalds 回应「people need to just accept that this is the new reality」；Lorenzo Stoakes 提出「Idiot + LLM = appalling results；Expert + LLM = force multiplier」；Steven 晚间再回复 Linus，主张 authorship 应归 AI、但 Signed-off-by 只能由提交者承担。无新版本补丁、无技术结论。
- sched-20261209（今天）：**仍只有 AI/开发生态讨论，无技术 review**——Keith Busch 评论「Contributing to open source is becoming "pay to play." Most people don't get unlimited tokens.」；Steven Rostedt 回应不认同：没有 token 会迫使你亲自读代码、手动修改，这反而是相对于依赖 AI 的人的优势，开源正是继续学习的好地方；他解释自己并非不想手写，只是如今职责太多没有时间（15 年前会自己做），对像他这样没时间做大型开发的人 AI 很合适；他也愿意指导他人但找不到志愿者，指出这需要深入的 Linux 调度器知识，不是入门级工作。

## 背景与问题

- <a class="article-ref" href="/lkm/2026/12/04/sched-20261204-008-sched-ext-fix-stale-fair-load-weight-after-renice-under-scx.html">sched-20261204-008</a> / <a class="article-ref" href="/lkm/2026/12/05/sched-20261205-001-sched-ext-fix-stale-fair-load-weight-after-renice-under-scx.html">sched-20261205-001</a> / <a class="article-ref" href="/lkm/2026/12/06/sched-20261206-003-sched-ext-fix-stale-fair-load-weight-after-renice-under-scx.html">sched-20261206-003</a>：按 RANT 补丁的 changelog（Steven 称主要来自 Claude）：`set_load_weight()` 把变化后的 weight 交给调度类的 `->reweight_task` 回调，只有调度类没有该回调时才自己写 `p->se.load`：

```c
if (update_load && p->sched_class->reweight_task)
    p->sched_class->reweight_task(task_rq(p), p, &lw);
else
    p->se.load = lw;
```

  `reweight_task_fair()` 会在 reweight 时更新 `se.load`，但 `reweight_task_scx()` 只更新 `p->scx.weight`。因此任务在 ext 类下 nice 值变化后保留旧的 fair load weight；回到 fair 时 `switched_from_scx()`、`scx_disable_task()` 都不刷新，fair 也不会在切回时重算，fork 还会复制 stale `se.load`。两条触发路径：① 在 BPF 调度器运行任务时 renice 后卸载调度器（或移出 SCHED_EXT）；② 同一 `sched_setattr()` 中从 SCHED_EXT 切到 SCHED_NORMAL 并改 nice（`reweight_task_scx()` 在 early return 前返回）。复现（v7.4-rc5 + QEMU，scx_simple switch-all / scx_qmap -p）：同 CPU 两个 CPU-bound 任务（nice 0 与 nice 10），SCX 下对 nice-10 renice 后卸载，3 秒测量：control ratio 9.33，reniced under sched_ext ratio 1.00，with this patch ratio 9.29。
- <a class="article-ref" href="/lkm/2026/12/07/sched-20261207-002-sched-ext-fix-stale-fair-load-weight-after-renice-under-scx.html">sched-20261207-002</a>：补丁以 `[RANT][PATCH]`、`From: Steven Rostedt (LLM)` 和 `Assisted-by: Claude:claude-opus-5-5` 发出，引发 AI 生成代码署名（authorship / Signed-off-by / Assisted-by / `Vibe-coded-with:`）与社区审查带宽的长篇讨论；当日的讨论聚焦 authorship 归属与 Linus「accept new reality」表态。
- sched-20261209（今天）：讨论背景转为「token/成本门槛与开源参与」：Keith Busch 认为开源正在变成「pay to play」，大多数人没有无限 tokens；Steven 从学习价值与个人时间约束两方面回应，并提到愿意 mentoring 但找不到志愿者、该工作需深入调度器知识。补丁状态无变化，仍被搁置。

## 技术方案

- <a class="article-ref" href="/lkm/2026/12/04/sched-20261204-008-sched-ext-fix-stale-fair-load-weight-after-renice-under-scx.html">sched-20261204-008</a> / <a class="article-ref" href="/lkm/2026/12/05/sched-20261205-001-sched-ext-fix-stale-fair-load-weight-after-renice-under-scx.html">sched-20261205-001</a> / <a class="article-ref" href="/lkm/2026/12/06/sched-20261206-003-sched-ext-fix-stale-fair-load-weight-after-renice-under-scx.html">sched-20261206-003</a>：补丁为 `kernel/sched/ext/ext.c` 中 `reweight_task_scx()` 顶部（`lockdep_assert_rq_held(task_rq(p));` 之后、`if (task_dead_and_done(p)) return;` 等 early return 之前）的单行新增：

```c
+	/*
+	 * set_load_weight() leaves se.load to the class when it has
+	 * ->reweight_task. Keep it current: it is the weight the task takes
+	 * back to the fair class. This must come before the early returns
+	 * below, as a task switching from SCX to fair through
+	 * sched_setscheduler() is reweighted here after scx_disable_task().
+	 */
+	p->se.load = *lw;
```

  赋值 `*lw` 整体拷贝 `struct load_weight`；放在最顶部以同时覆盖 `sched_setattr()` 路径（若放在 `p->scx.weight` 更新旁只能修第一条）。作者论证：任务在 ext 类时不在任何 cfs_rq 上，此普通 store 与 `set_load_weight()` 对 rt/dl/idle 任务所做相同。补丁带 `Fixes: f0e1a0643a59 ("sched_ext: Implement BPF extensible scheduler class")` 与 `Cc: stable@kernel.org`。
- <a class="article-ref" href="/lkm/2026/12/07/sched-20261207-002-sched-ext-fix-stale-fair-load-weight-after-renice-under-scx.html">sched-20261207-002</a>：替代方向由维护者 Andrea Righi 主张，Peter Zijlstra 在 12-05 给出 rebase diff：**不让 sched_ext 维护 fair 的 inactive 状态，而是在 `switching_to_fair()` 中重建 load weight 并同步重算 PELT `se->avg.load_avg`**（对应 Zicheng Qu 2026-06-24 的 v4 系列，尚未形成正式 v5）。当日无新技术方案。
- sched-20261209（今天）：无任何代码或技术方案改动，邮件仅讨论 AI 参与开源的门槛/署名/mentoring。

## 版本演进与当前进展

*current_version: v1（2026-12-04，`<20261204093507.424049cf@gandalf.local.home>`，单补丁）*。

- 12-04：v1 发出；Tejun 先合入 `sched_ext/for-7.4-fixes`，后因 Andrea 指出已有 `switching_to_fair()` 方向而撤回。
- 12-05：Peter Zijlstra 给出旧 v4 方案的 rebase diff（`update_load()` helper 等），未成正式新版本；列表转入 AI 署名讨论。
- 12-06 / 12-07：无技术 review，讨论为 authorship 与 AI 工具治理。
- 12-09（今天）：无新版本/无技术 review；新增 Keith Busch 与 Steven Rostedt 关于 token 成本、学习价值与 mentorship 的往返讨论。

## Maintainer 意见与讨论焦点

- **Tejun Heo（sched_ext 维护者）**：此前已撤回该补丁，认为应在 `switching_to_fair()` 侧处理而非在 `reweight_task_scx()` 写 fair 状态；今日无新表态。
- **Andrea Righi（sched_ext 维护者）**：此前指出现有结论是「在 `switching_to_fair()` 重建权重并同步 PELT `load_avg`」，要求重审 Zicheng Qu 的 v4 系列；今日无新表态。
- **Peter Zijlstra（sched 维护者）**：此前找回并给出旧 v4 系列的 rebase diff；今日无新表态。
- **Steven Rostedt（作者、RT 维护者）**：今日回应 Keith Busch，主张没 token 反而促使人自己学代码，但自己因职责繁重没时间手写，AI 对这类人是合适的，且愿指导志愿者（但找不到人）；继续坚持 authorship 与 Signed-off-by 分离的观点。
- **Keith Busch（reviewer/社区成员）**：今日发言认为开源正变成「pay to play」，多数人没有无限 tokens。
- 未决/分歧：补丁技术方向已被维护者否定（应走 `switching_to_fair()` 重建权重 + `load_avg`）；社区对 AI 生成补丁署名与审查带宽仍无定论。

## 合入评估

*likelihood=low*。补丁实现本身被维护者认定方向不对（应在 `switching_to_fair()` 重建权重/PELT），原补丁已被撤回且无新版本；列表讨论停留在 AI 治理层面，未见恢复合入路径。*blocking_issues*：① 需改走 `switching_to_fair()` + `load_avg` 重算方向（Zicheng Qu v4 / Peter rebase）；② Zicheng 旧系列需找回并重审；③ AI 署名政策未定。*next_action*：等待维护者重审/作者基于 `switching_to_fair()` 方向发新版本；本系列持续观察即可。

## 效果评估

补丁自带 QEMU v7.4-rc5 复现数据（前序）：no sched_ext control nice 0/nice 10 运行时间 2711ms/290ms（ratio 9.33，weight 112640）；reniced under sched_ext 1500ms/1501ms（ratio 1.00，nice-10 weight 1048576 即 nice 0）；with this patch 2708ms/292ms（ratio 9.29，weight 112640）。`sched_setattr()` 场景中 SCHED_EXT nice 5 切到 SCHED_NORMAL 时保留 weight 1048576 而非 343040。今日无新测试数据。

## 我可以参与的点

- **testing**：在 v7.4-rc5/tip 上复跑 scx_simple 与 scx_qmap -p 两条 stale weight 复现路径，并验证 `switching_to_fair()` + `load_avg` 重算的 rebase 方案。
- **review**：审阅 `update_load()`/`switching_to_fair()` rebase diff 对 `reweight_eevdf`/`reweight_entity`/`init_tg_cfs_entry` 调用点的覆盖与 PELT 一致性。
- **discussion**：参与列表关于 AI 生成补丁署名（authorship/Signed-off-by/Assisted-by）与贡献门槛的讨论，或就 `switching_to_fair()` 方案职责边界提供意见。

## 参考链接

- RANT 补丁/线程根: https://lore.kernel.org/all/20261204093507.424049cf@gandalf.local.home/
- Keith Busch 今日回复: https://lore.kernel.org/all/axjjgk0qbrFKl4h9@kbusch-mbp/
- Steven Rostedt 今日回复: https://lore.kernel.org/all/20261209093146.2cdc89c3@gandalf.local.home/
- lore thread: https://lore.kernel.org/all/20261204093507.424049cf@gandalf.local.home/
- tip-bot commit: 未获取到
- stable backport: 未获取到
