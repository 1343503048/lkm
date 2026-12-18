# sched: Move DL's admission control to sysfs

## TL;DR

Sebastian Andrzej Siewior 的 RT throttling/SCHED_DEADLINE 接口整理系列 v4 的 patch 2/6：把全局 SCHED_DEADLINE 准入控制从 `/proc/sys/kernel/sched_rt_{period,runtime}_us` 迁到稳定的 sysfs 接口（`/sys/kernel/sched/dl_{period,runtime}_us`），procfs 保留兼容并镜像到 sysfs。今日 Juri Lelli 指出双向同步问题——写 sysfs 不会更新 `sysctl_sched_rt_*`，经 procfs 写一个旋钮会把另一个重置回过期的 sysctl 值（如先写 `dl_period_us=2000000` 再写 `sched_rt_runtime_us=-1`，period 又回到 1s）。双方就「procfs 是否应回显/双向同步」「是否在用过 sysfs 后让 proc 返回 -EINVAL」「`!RT_GROUP_SCHED` 下让 procfs 成为 sysfs 的只读视图」展开讨论，尚未定案。

## 背景与问题

该补丁源自作者从 v2（2026-11-10）、v3（2026-11-13 的 8 补丁系列）一路迭代的 RT throttling 清理路线：自 v6.12 起写 `-1` 到 `/proc/sys/kernel/sched_rt_runtime_us` 已不能真正关闭 RT throttling（该机制被 fair_server 这个 SCHED_DEADLINE server 接管），而全局 DL 资源控制（SCHED_DEADLINE admission control）仍与 RT 共用这两个全局 sysctl；`CONFIG_RT_GROUP_SCHED` 启用时该 proc 文件还会卡死，导致 DL 准入控制只能靠写 `-1` 禁用。作者的方案是把 DL 准入控制搬到 `/sys/kernel/sched/dl_{period,runtime}_us`，procfs 的 `sched_rt_{period,runtime}_us` 作为兼容入口镜像到 sysfs（而非删除，因删除会让 LTP `proc_sched_rt01` 等现有用户失败）。v4 重新整理为 6 补丁，本 patch 为 2/6。

今日 Juri 指出的具体缺陷：`sched_rt_handler()` 的 procfs 写入路径会把两个值一起传给 `sched_dl_try_boundary()`，但写 sysfs 文件时不会同步更新 `sysctl_sched_rt_{period,runtime}`。于是先写 sysfs 把 `dl_period_us` 设为 2000000，再经 procfs 写 `sched_rt_runtime_us = -1`，准入控制虽按预期关闭，但 `sysctl_sched_rt_period` 仍是旧的 1000000、period 被重置回 1s。

## 技术方案

（承接 v2/v3 系列方案）patch 2/6 把 `global_rt_period()`/`global_rt_runtime()` 替换为 `sysfs_dl_period`/`sysfs_dl_runtime`，暴露 `/sys/kernel/sched/dl_{runtime,period}_us`，并从 `sched_rt_handler()` 移除 `sched_domains_mutex` 与 `rebuild_sched_domains()`；procfs 写入继续可用并被镜像到 sysfs 接口（按作者在回帖中的描述：「The DL bits are mirror to the sysfs interface in case you ignore the warning and keep using proc」）。

今日讨论的处理方向（均未落成补丁）：

- **Sebastian**：原本期望用户看到 warning 后迁到 sysfs；「I could look into making the sysfs values appear in proc, too.」并提出可让 proc 接口在 sysfs 被使用过之后对 read/write 返回 `-EINVAL`；也提到曾考虑保留 `!RT_GROUP_SCHED` 下 procfs 作为 sysfs 状态的视图（无第二份拷贝），`sysctl_sched_rt_*` 只留给 `RT_GROUP_SCHED`（该 config 已标 BROKEN，后续走向取决于 HCBS 讨论）。
- **Juri**：担心「sysadmin 先用新接口配好，稍后旧应用又用旧接口改掉」的场景；对「用过 sysfs 后 proc 返回错误」持疑——是否影响旧工具取决于开机后有没有人写过 sysfs，行为不可见，会让 LTP `proc_sched_rt01` 时过时不过；倾向 procfs 只读视图/单向镜像。

## 版本演进与当前进展

*current_version: v4（2026-11-23，`<20261123-sched_dl-v4-2-d523e4d960d3@linutronix.de>`，v4 6 补丁系列之 patch 2/6）*。v4 相对 v3 的调整包括：不再删除 proc 接口、改为迁移到 sysfs + procfs 镜像、并配合同系列 4/6 改为 warning 提示。今日讨论为 v4 评审，尚未产生 v5。

## Maintainer 意见与讨论焦点

- **Juri Lelli（sched/deadline 维护者）**：指出双向不一致 bug（sysfs 写入不更新 `sysctl_sched_rt_*`，随后 procfs 写入会用过期值覆盖另一个旋钮）；追问旧应用与 sysadmin 混用新旧接口的兼容性问题；明确表示「I'm not convinced」对「sysfs 用过即让 proc 返回错误」的方案，并重申作者此前提过的「`!RT_GROUP_SCHED` 下 procfs 成为 `sysfs_dl_*` 状态视图」可能是更简单的选项。
- **Sebastian Andrzej Siewior（作者，PREEMPT_RT 维护者）**：澄清镜像初衷与对「误用 proc 关 RT throttling」用户的担忧；提出可选方案（sysfs 值也出现在 proc、或 sysfs 用过后 proc 返回 `-EINVAL`、或双向镜像）；表示「if you think it makes it easier to have it mirrored both way, let me look into it」，并希望 `RT_GROUP_SCHED` 标 broken 一年后可被移除。
- 无 NAK；分歧是 ABI/兼容性设计取舍，需要更多维护者意见（Juri 在同日 3/6 讨论中也提醒「hear from others in this thread」）。

## 合入评估

*likelihood=medium*。方向获 Juri 原则认可（v3 时期已从「删除」翻转为「保留 + 告警」），但 v4 的 procfs/sysfs 双向同步语义尚未收敛：Juri 明确对 `-EINVAL` 方案不放心、作者提出多种备选。*blocking_issues*：sysfs 写入与 `sysctl_sched_rt_*` 同步问题未修；procfs 兼容语义（镜像/只读视图/报错）待定；同系列 3/6 的单位与 ABI 文档问题也牵涉本 patch 的命名。*next_action*：作者按 Juri 意见给出一致方案（推荐 procfs 成为 sysfs 视图或双向同步），并与同系列 3/6、4/6 一起更新出 v5。

## 效果评估

无性能数据；属接口/ABI 整理。作者给出的可复现行为缺陷：写 `dl_period_us=2000000` 后写 `sched_rt_runtime_us=-1` 会把 period 重置回旧 `sysctl_sched_rt_period`（1000000），说明当前镜像路径不是双向。

## 我可以参与的点

- **review**：核对 procfs 兼容路径在 `!RT_GROUP_SCHED` 与 `RT_GROUP_SCHED` 两种配置下应如何读取/写入（单视图 vs 双拷贝），以及 LTP `proc_sched_rt01` 对返回码的期望。
- **testing**：构造「sysfs 写 period → procfs 写 runtime」与反向顺序的交叉写入测试，验证最终 `dl_period_us`/`dl_runtime_us` 与 procfs 回显一致。
- **discussion**：在列表表态支持「procfs 视图化」还是「双向镜像」，帮助收敛 ABI 取舍。

## 参考链接

- v4 patch 2/6（被回复）: https://lore.kernel.org/all/20261123-sched_dl-v4-2-d523e4d960d3@linutronix.de/
- Juri 指出同步问题: https://lore.kernel.org/all/awU9KmFsbiyvbcOr@jlelli-thinkpadt14gen4.remote.csb/
- Sebastian 回应: https://lore.kernel.org/all/20261124075332.nZysJRfS@linutronix.de/
- Juri 追问混用场景: https://lore.kernel.org/all/awVfotZsGc8S_aB0@jlelli-thinkpadt14gen4.remote.csb/
- Sebastian 提 -EINVAL 方案: https://lore.kernel.org/all/20261124103507.4u5Sz_bU@linutronix.de/
- Juri 不认同并提只读视图: https://lore.kernel.org/all/awVvOGe-RwmLCqDv@jlelli-thinkpadt14gen4.remote.csb/
- Sebastian 最后回复: https://lore.kernel.org/all/20261124141157.Vf15QS4p@linutronix.de/

---
id: sched-20261124-013
date: '2026-11-24'
subject: "sched: Move DL's admission control to sysfs"
subsystem: sched
type: feature
status: under_review
severity: none
thread_root_msgid: "<20261123-sched_dl-v4-2-d523e4d960d3@linutronix.de>"
lore_url: "https://lore.kernel.org/all/awU9KmFsbiyvbcOr@jlelli-thinkpadt14gen4.remote.csb/"
authors: [Sebastian Andrzej Siewior]
maintainers_involved: [Juri Lelli]
current_version: v4
patch_series:
  - version: v4
    msgid: "<20261123-sched_dl-v4-2-d523e4d960d3@linutronix.de>"
    date: '2026-11-23'
    summary: "DL admission control 迁到 /sys/kernel/sched/dl_{period,runtime}_us，procfs 保留镜像"
    review_outcome: "Juri 指出 sysfs 与 sysctl_sched_rt_* 不同步；兼容语义（镜像/只读视图/-EINVAL）讨论未定"
upstream_commit: null
fixes_commit: null
merged_branch: null
merge_assessment:
  likelihood: medium
  blocking_issues: ["sysfs 写与 sysctl_sched_rt_* 不同步", "procfs 兼容语义未定（镜像/只读视图/报错）", "单位与 ABI 文档跨 2/6、3/6 需统一"]
  next_action: "作者按 Juri 意见给出一致方案并与同系列 3/6、4/6 一起出 v5"
contribution_opportunities:
  - kind: review
    description: "核对 !RT_GROUP_SCHED 与 RT_GROUP_SCHED 下 procfs 兼容路径的读写语义"
  - kind: testing
    description: "交叉写 sysfs period 与 procfs runtime 验证最终值与回显一致"
  - kind: discussion
    description: "就 procfs 只读视图 vs 双向镜像表态，帮助收敛 ABI 取舍"
generated_at: "2026-11-25T09:00:00+08:00"
source_email_count: 6
related_articles: []
tags: [deadline, rt_bandwidth]
---
