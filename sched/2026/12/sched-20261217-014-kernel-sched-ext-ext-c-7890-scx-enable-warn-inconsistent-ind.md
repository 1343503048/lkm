# kernel/sched/ext/ext.c:7890 scx_enable() warn: inconsistent indenting

## TL;DR
kernel test robot（smatch）报告一条代码风格/静态检查警告：`kernel/sched/ext/ext.c:7890` 的 `scx_enable()` 存在 `warn: inconsistent indenting`。该行是 `#ifdef CONFIG_EXT_SUB_SCHED` 条件编译下 `if/else` 的 `else` 分支 `kthread_init_work(&cmd->work, scx_root_enable_workfn);`，blame 显示最初由 `c97ce728bcc43a`（"sched_ext: Make scx_enable() take scx_enable_cmd"）引入；报告头指向 `bba2c3615bd6`（"sched_ext: Move sources under kernel/sched/ext/"）的 sparc-randconfig。属低优先级日志噪音，无功能影响，可顺手修缩进或忽略。

## 背景与问题
kernel test robot 在 torvalds 主线 `db76e4b3b62c3466ba829ce49da26324be6ae1f2` 上用 smatch（v0.5.0-9187-g5189e3fb）与 sparc-linux-gcc 11.5.0、`sparc-randconfig-2200-20261217` 编译时报告：

```
smatch warnings:
kernel/sched/ext/ext.c:7890 scx_enable() warn: inconsistent indenting
```

对应代码（带 blame）：

```
7885 #ifdef CONFIG_EXT_SUB_SCHED
7886  	if (cmd->ops->sub_cgroup_id > 1)
7887  		kthread_init_work(&cmd->work, scx_sub_enable_workfn);
7888  	else
7889 #endif	/* CONFIG_EXT_SUB_SCHED */
7890  		kthread_init_work(&cmd->work, scx_root_enable_workfn);
```

`#ifdef CONFIG_EXT_SUB_SCHED` 内的 `if/else` 与 `#endif` 的排版让 smatch 认为 7890 行的缩进不连续：条件落在 7888 的 `else` 时，7890 缩进两个 tab，但预处理器行不参与缩进上下文，smatch 无法识别这是 `else` 的分支体。报告注明该行最早由 commit `c97ce728bcc43adcc861375f48433ac7adfd4e2e`（"sched_ext: Make scx_enable() take scx_enable_cmd"，Tejun Heo）引入，而当前报告的 commit 头为 `bba2c3615bd6`（"sched_ext: Move sources under kernel/sched/ext/"）。

## 技术方案
今日无补丁。修复只需调整 `scx_enable()` 中 `#ifdef CONFIG_EXT_SUB_SCHED` 包裹的 if/else 与后续 `kthread_init_work()` 的缩进或条件编译写法（例如把 if/else 整体放进 `#ifdef`，或调整分支缩进让 smatch 能识别），不改变逻辑。robot 提示若作为独立修复，可加：

```
Fixes: bba2c3615bd6 ("sched_ext: Move sources under kernel/sched/ext/")
Reported-by: kernel test robot <lkp@intel.com>
Closes: https://lore.kernel.org/oe-kbuild-all/20261217051127.tJ43Fbhf-lkp@intel.com/
```

## 版本演进与当前进展
无版本演进（纯静态检查报告）：2026-12-17 kernel test robot 发出报告（`<20261217051127.tJ43Fbhf-lkp@intel.com>`）；今日缓存中无作者/维护者回复，也无修复补丁。

## Maintainer 意见与讨论焦点
今日缓存无维护者或社区回复；无 NAK。该告警由 smatch 缩进检查产生（`CONFIG_EXT_SUB_SCHED` 开关下的预处理器排版），不代表真实 bug；通常由 sched_ext 维护者顺手清理或忽略。

## 合入评估
*likelihood=unknown*。仅是风格/静态检查告警，无功能影响；没有补丁也没有人认领，无法评估何时被修。*blocking_issues*：无实际阻塞（非功能性）；是否值得单独提交补丁取决于维护者。*next_action*：sched_ext 维护者在整理 `kernel/sched/ext/` 代码时顺手调整该处条件编译缩进，或忽略该 smatch 警告。

## 效果评估
无性能数据、无测试数据；纯日志噪音（smatch 构建告警）。对调度器运行无影响。

## 我可以参与的点
- **new_patch**：可发一个极小 cleanup patch 调整 `scx_enable()` 中 `CONFIG_EXT_SUB_SCHED` if/else 缩进，带 `Fixes: bba2c3615bd6`、`Reported-by`/`Closes` 标签，消除 smatch 告警。
- **testing**：在 `CONFIG_EXT_SUB_SCHED=y/n` 两种 config 下用 smatch/0-day 复跑确认告警消失且无新告警。

## 参考链接
- kernel test robot 报告（含代码与 blame）: https://lore.kernel.org/all/20261217051127.tJ43Fbhf-lkp@intel.com/
- 报告引用的构建目录: https://lore.kernel.org/all/20261217051127.tJ43Fbhf-lkp@intel.com/
- tip-bot commit / stable backport: 未获取到

---
id: sched-20261217-014
date: '2026-12-17'
subject: "kernel/sched/ext/ext.c:7890 scx_enable() warn: inconsistent indenting"
subsystem: sched
type: bug
status: rfc
severity: low
thread_root_msgid: "<20261217051127.tJ43Fbhf-lkp@intel.com>"
lore_url: "https://lore.kernel.org/all/20261217051127.tJ43Fbhf-lkp@intel.com/"
authors: [kernel test robot]
maintainers_involved: []
current_version: null
patch_series: []
upstream_commit: null
fixes_commit: null
merged_branch: null
merge_assessment:
  likelihood: unknown
  blocking_issues:
    - "仅为 smatch 缩进告警，非功能性问题"
    - "尚无补丁或认领者，是否值得单独 fix 取决于维护者"
  next_action: "维护者整理 kernel/sched/ext 时顺手调整条件编译缩进，或忽略该警告"
contribution_opportunities:
  - kind: new_patch
    description: "发 cleanup patch 调整 scx_enable() 中 CONFIG_EXT_SUB_SCHED if/else 缩进，带 Fixes bba2c3615bd6 与 Reported-by/Closes"
  - kind: testing
    description: "在 CONFIG_EXT_SUB_SCHED=y/n 下用 smatch/0-day 复跑确认告警消失"
generated_at: "2026-12-17T23:59:00+08:00"
source_email_count: 1
related_articles: []
tags: [sched_ext]
---
