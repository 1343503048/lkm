# sched_ext: Fix stale fair load weight after renice under SCX

## TL;DR
Steven Rostedt 用 Claude Code 发现并生成了一个 one-line 补丁，修 task 在 SCHED_EXT 下 renice 后 `p->se.load` 保留旧权重的问题（附 QEMU 复现数据）。Tejun Heo 先合入 sched_ext/for-7.4-fixes 又撤回；Andrea Righi 指出正确方向应是在 `switching_to_fair()` 重建权重并同步 `se->avg.load_avg`（Zicheng 的 v4 系列），建议重审该旧系列。邮件列表随后演变为一场关于 AI 生成补丁的作者署名/责任/`Assisted-by` vs `Vibe-coded-with:` 的长时间 RANT 讨论，补丁本身被搁置，技术讨论转向重审旧 v4 方案。

## 背景与问题
按 RANT 补丁的 changelog（Steven 称主要来自 Claude）：`set_load_weight()` 把变化后的 weight 交给调度类的 `->reweight_task` 回调，只有调度类没有该回调时才自己写 `p->se.load`：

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

## 技术方案
补丁为一行改动：在 `reweight_task_scx()` 顶部、任何 early return 之前把新 weight 写进 `se.load`（与 `p->scx.weight` 更新并列的写法只能修第一条路径，不能修 `sched_setattr()` 路径）。作者论证：任务在 ext 类时并不在任何 cfs_rq 上，因此这个普通 store 与 `set_load_weight()` 对 rt/dl/idle 任务所做的写法相同。补丁带 `Fixes: f0e1a0643a59 ("sched_ext: Implement BPF extensible scheduler class")` 与 `Cc: stable@kernel.org`，changelog 中注明 `Assisted-by: Claude:claude-opus-5-5`，From 行写为 `Steven Rostedt (LLM)`。

Andrea Righi 在列表上指出另一条已讨论过的路线：不是让 sched_ext 维护 fair 的 inactive 状态，而是让 fair 在 enqueue 前自行准备状态——在 `switching_to_fair()` 重建 load weight；同时还要考虑 PELT 状态（`se->avg.load_avg` 依赖 load weight，只更新 `se.load` 会让两者不一致）。这对应 Zicheng 的 v4 系列（重建权重 + 重新计算 `load_avg`）；Andrea 询问 Peter/Zicheng 该系列为何未合入，并建议在把 fair 状态更新塞进 `reweight_task_scx()` 之前先重审该方案。Peter Zijlstra 回复：大概是新版本被作为旧版本的回复发送（「this is terrible」）加上邮件太多而遗漏，「Let me go find it.」，随后在同一时间窗口贴出了对该旧系列的 rebase 版本 diff。

## 版本演进与当前进展
*current_version: v1（2026-12-04，`<20261204093507.424049cf@gandalf.local.home>`，单补丁）*。

- 2026-12-04：Steven 发出 `[RANT][PATCH]` 单补丁，说明 bug、复现数据与「全额 AI 生成」过程；Tejun 回复已合入 `sched_ext/for-7.4-fixes` 并补 stable tag `# v6.12+`。
- 2026-12-04：Andrea 提出 `switching_to_fair()` + PELT `load_avg` 的既有 v4 方案，建议先重审；Tejun 回帖「Oh, I missed that. Lemme back out the patch.」撤回；Steven 表示会转告「junior AI agent」。
- 2026-12-04：Peter 回复为何 v4 未落地（版本以回复形式发送被遗漏），称会去找；随后贴出 rebase 后的 `update_load()`/`switching_to_fair()` diff。
- 2026-12-05（今天）：线程继续围绕 AI 署名与责任展开（Peter、Andrea、Steven、Sasha Levin、Tejun、Linus Torvalds）；无新版本补丁，也无针对本 one-line 补丁的技术复查。

## Maintainer 意见与讨论焦点
- **Tejun Heo（sched_ext 维护者）**：先合入 for-7.4-fixes 后因 Andrea 指出已有方案而撤回；随后分享自己 agent 访问 lore 的工作流（b4 + `lei q` + headless browser 过 Anubis）。
- **Andrea Righi（sched_ext 维护者）**：明确反对该实现位置——「应该修在 `switching_to_fair()`，fair 自己准备状态，而不是让 sched_ext 维护 fair 的 inactive 状态」，并指出 `se->avg.load_avg` 与 `se.load` 的一致性问题，要求先重审 Zicheng v4 系列。
- **Peter Zijlstra（sched 维护者）**：承认旧系列未合入是流程/邮件量问题（新版本以回复形式发送很糟糕），表示会去找并已给出 rebase diff；未直接评价 one-line 补丁本身。
- **Linus Torvalds**：讨论 AI 署名时强调「who takes responsibility」——工具不是作者（「tools are not authors」，Claude 与 Coccinelle 一样），提交者要承担责任；不应把作者身份推给工具。
- **Steven Rostedt（作者）**：认为 Author 行关于 credit，自己几乎只做了 supervision，不愿把 AI 写的代码署为自己；最终提出应强制用类似 `Vibe-coded-with:` 的 tag 明确标注「代码由工具编写」，认为 `Assisted-by` 太含糊。
- **Sasha Levin / Andrea Righi**：讨论将 lore 访问 skill 贡献到列表（Sasha 提到类似工具与 `b4 dig`/`lei`）。
- 技术上无正式 NAK，但补丁已被撤回；署名格式（`Assisted-by`、`Vibe-coded-with:`）仍是社区未收敛的分歧。

## 合入评估
*likelihood=low*。补丁已被 Tejun 从 for-7.4-fixes 撤回，维护者 Andrea 明确指出方向错误并指向既有 v4 方案；虽然 bug 本身与复现数据被认可，但修复需以 `switching_to_fair()` 重建权重 + `load_avg` 同步的形式落地。*blocking_issues*：① 修复方案应改用 `switching_to_fair()` + PELT `load_avg` 路线（Zicheng v4），而非在 `reweight_task_scx()` 写 fair 状态；② 旧 v4 系列需 Peter 找回并重新提交/rebase；③ 社区对 AI 生成补丁的署名 tag 规范未定。*next_action*：等待 Peter 找回 Zicheng v4 并重审；如按该方向走，作者可基于 rebase diff 发正式版本并保留 stable 回退标记。

## 效果评估
来自补丁 changelog 的 QEMU/v7.4-rc5 数据：控制组 nice 0/nice 10 分别 2711ms/290ms（ratio 9.33，nice-10 weight 112640）；reniced under sched_ext 下为 1500ms/1501ms（ratio 1.00，stale weight 1048576）；打补丁后恢复为 2708ms/292ms（ratio 9.29，weight 112640）。`sched_setattr()` 场景中 SCHED_EXT→SCHED_NORMAL 且 nice 5 保留 1048576（应为 343040）。为作者（借助 AI 生成）的复现数据，未见第三方独立复现。

## 我可以参与的点
- **testing**：在 v7.4-rc5/最新 tip 上独立复跑 QEMU scx_simple 与 scx_qmap -p 两条路径，验证 stale `se.load`/`avg.load_avg` 现象，并测试 Zicheng v4 rebase 版本返回 fair 后的权重与 PELT 一致性。
- **review**：审阅 Peter 贴出的 `update_load()`/`switching_to_fair()` rebase diff 是否正确覆盖 `reweight_eevdf()`、`reweight_entity()` 与 `init_tg_cfs_entry()` 全部调用点，并评估对 sched_ext 任务切回 fair 的语义。
- **discussion**：在列表上推动社区就 AI 生成补丁的署名 tag（`Assisted-by` vs `Vibe-coded-with:`）形成明确结论，并澄清 `switching_to_fair()` 方案与 `reweight_task_scx()` 的职责边界。

## 参考链接
- RANT 根邮件（补丁与复现数据）: https://lore.kernel.org/all/20261204093507.424049cf@gandalf.local.home/
- Tejun 合入通知: https://lore.kernel.org/all/549599e5e57cf1dd1ba47338c52261f2@kernel.org/
- Tejun 撤回补丁: https://lore.kernel.org/all/axLf17tZOpX-0c48@slm.duckdns.org/
- Andrea 指出已有 v4 方案: https://lore.kernel.org/all/axLe54vTUeRzDJdk@gpd4/
- Peter 回应「Let me go find it」: https://lore.kernel.org/all/20261204161932.GU2668804@noisy.programming.kicks-ass.net/
- Andrea 补充（AI 访问 lore skill）: https://lore.kernel.org/all/axLrTuS-7A1nfa3_@gpd4/
- Tejun 分享 agent 邮件工作流: https://lore.kernel.org/all/94386bdc677ad17b19cb824584138dd7@kernel.org/
- Linus 谈作者与责任: https://lore.kernel.org/all/CAHk-=whBjwnL5VtQHQaS3t9B4=zH0To1S=rG3jwOzz7FVHYwTA@mail.gmail.com/
- Steven 谈署名与 credit: https://lore.kernel.org/all/20261204134723.235e373b@gandalf.local.home/
- Linus「tools are not authors」: https://lore.kernel.org/all/CAHk-=wigKJ7fnNmt_Ree-6jLN0So6jYNhCra=5igksKo1Vi5LA@mail.gmail.com/
- Steven 提议 Vibe-coded-with: https://lore.kernel.org/all/20261205082937.005adacd@robin/
- tip-bot commit: 未获取到
- stable backport: 未获取到

---
id: sched-20261205-001
date: '2026-12-05'
subject: "sched_ext: Fix stale fair load weight after renice under SCX"
subsystem: sched
type: discussion
status: stalled
severity: medium
thread_root_msgid: "<20261204093507.424049cf@gandalf.local.home>"
lore_url: "https://lore.kernel.org/all/20261204093507.424049cf@gandalf.local.home/"
authors: [Steven Rostedt]
maintainers_involved: [Tejun Heo, Andrea Righi, Peter Zijlstra, Linus Torvalds]
current_version: v1
patch_series:
  - version: v1
    msgid: "<20261204093507.424049cf@gandalf.local.home>"
    date: '2026-12-04'
    summary: "在 reweight_task_scx() 顶部把新 weight 写入 se.load；由 Claude Code 生成，From 标 (LLM)，带 Assisted-by"
    review_outcome: "Tejun 先合入后撤回；Andrea 要求改走 switching_to_fair() + load_avg 的既有 v4 方案；线程演变为 AI 署名大讨论"
upstream_commit: null
fixes_commit: "f0e1a0643a59"
merged_branch: null
merge_assessment:
  likelihood: low
  blocking_issues:
    - "维护者认为方向错误：应在 switching_to_fair() 重建权重并同步 se->avg.load_avg，而非在 reweight_task_scx() 写 fair 状态"
    - "Zicheng 的 v4 旧系列被遗漏，需找回并重审"
    - "补丁已被从 sched_ext/for-7.4-fixes 撤回"
    - "社区对 AI 生成补丁署名 tag 尚无定论"
  next_action: "等待 Peter 找回 Zicheng v4 并重审；作者若继续应基于 switching_to_fair() + update_load() rebase 版本发正式补丁"
contribution_opportunities:
  - kind: testing
    description: "在 v7.4-rc5/tip 上复跑 scx_simple 与 scx_qmap -p 两条 stale weight 复现路径并验证 v4 rebase 修复"
  - kind: review
    description: "审阅 update_load()/switching_to_fair() rebase diff 对 reweight_eevdf/reweight_entity/init_tg_cfs_entry 调用点的覆盖与 PELT 一致性"
  - kind: discussion
    description: "推动社区就 AI 生成补丁的署名 tag 规范及 switching_to_fair() 方案职责边界形成结论"
generated_at: "2026-12-05T23:59:00+08:00"
source_email_count: 15
related_articles: []
tags: [sched_ext, cfs]
---
