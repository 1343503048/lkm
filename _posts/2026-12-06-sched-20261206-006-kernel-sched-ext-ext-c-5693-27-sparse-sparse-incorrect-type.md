---
id: sched-20261206-006
date: '2026-12-06'
subject: 'kernel/sched/ext/ext.c:5693:27: sparse: sparse: incorrect type in initializer
  (different base types)'
subsystem: sched
type: bug
status: rfc
severity: low
thread_root_msgid: <20261205223455.Us8mlQnj-lkp@intel.com>
lore_url: https://lore.kernel.org/all/20261205223455.Us8mlQnj-lkp@intel.com/
authors:
- kernel test robot
maintainers_involved: []
current_version: null
patch_series: []
upstream_commit: null
fixes_commit: 115d1ce98974
merged_branch: null
merge_assessment:
  likelihood: unknown
  blocking_issues:
  - 无 patch、无维护者确认
  - 报告建议的 Fixes 指向 115d1ce98974，但代码行最早由 987e00035c0e68 引入
  next_action: sched/ext 维护者评估是否单独修 free_kick_syncs() 的 rcu_replace_pointer 类型并清理
    __rcu 解引用告警
contribution_opportunities:
- kind: new_patch
  description: 修 free_kick_syncs() 中 rcu_replace_pointer() 与 struct scx_kick_syncs
    __rcu ** 类型不匹配，附 Reported-by 与 Closes
- kind: review
  description: 核对 deadline.c/ext.c 的 rq->curr/rq->donor/scx_root __rcu 解引用与标注
- kind: testing
  description: 用报告 config 复现 W=1 sparse 构建并对比告警数量
generated_at: '2026-12-06T23:58:00+08:00'
source_email_count: 1
related_articles: []
tags:
- sched_ext
- deadline
- proxy_execution
title: 'kernel/sched/ext/ext.c:5693:27: sparse: sparse: incorrect type in initializer
  (different base types)'
layout: article
---

## TL;DR
kernel test robot（0day/LKP）的 sparse（W=1，riscv-randconfig-r2311-20261205）构建告警报告，主题指向 `kernel/sched/ext/ext.c:5693:27` 的 `rcu_replace_pointer(*ksyncs, NULL, true)`：在 `free_kick_syncs()` 中 `ksyncs` 被标为 `struct scx_kick_syncs __rcu **` 后，与 `rcu_replace_pointer()` 的 `void *__tmp` 类型不匹配。报告同时附带大量 `kernel/sched/deadline.c` 与 `ext.c` 中 `rq->curr`/`rq->donor`/`scx_root`/`scx_sched` 的 `__rcu` 地址空间告警，属构建 lint 噪音、非运行时 bug，无 patch、无维护者回应。

## 背景与问题
kernel test robot 在 linus master（head `8e5ca834ee396006ec90fb3b9e404bdb5e3357d7`）上运行 sparse（clang 22.1.8、sparse v0.6.5-rc1-94-g0d159c10、config `riscv-randconfig-r2311-20261205`）时，报告一批「incorrect type ... (different address spaces)」与一条「incorrect type in initializer (different base types)」告警。报告的 `commit:` 字段是 `115d1ce98974`（"sched_ext: Annotate ksyncs with __rcu in alloc/free_kick_syncs()"，5 个月前），并给出建议标签 `Fixes: 115d1ce98974 ("sched_ext: Annotate ksyncs with __rcu in alloc/free_kick_syncs()")`、`Reported-by: kernel test robot`、`Closes:` 链接。

根因：`alloc_kick_syncs()`/`free_kick_syncs()` 的 `ksyncs` 被标注为 `struct scx_kick_syncs __rcu **` 后，`rcu_replace_pointer(*ksyncs, NULL, true)` 宏内部使用 `void *__tmp` 接收返回值，类型不再匹配（`expected void *__tmp` / `got struct scx_kick_syncs *`）；而同一报告的其余告警是 proxy execution 引入 `rq->curr`/`rq->donor` 等 `__rcu` 标注后，sched 各处在普通指针与 `[noderef] __rcu *` 之间混用。

## 技术方案
非补丁，为 sparse 告警报告。要点：

- **主告警**（`kernel/sched/ext/ext.c:5693:27`，`free_kick_syncs()`）：

```
	static void free_kick_syncs(void)
	{
		for_each_possible_cpu(cpu) {
			struct scx_kick_syncs __rcu **ksyncs = per_cpu_ptr(&scx_kick_syncs, cpu);
			struct scx_kick_syncs *to_free;

			to_free = rcu_replace_pointer(*ksyncs, NULL, true);
			if (to_free)
				kvfree_rcu(to_free, rcu);
		}
	}
```

  报告显示该行输出的类型为 `expected void *__tmp` 与 `got struct scx_kick_syncs *`（不同 base types）；代码行由 `987e00035c0e68`（"sched_ext: Rename pnt_seq to kick_sync"，Tejun Heo，2025-10-22 引入到 ext.c 历史）最早写入，`__rcu` 标注来自 `115d1ce98974`。

- **伴随告警**（同为 `different address spaces`）：
  - `kernel/sched/deadline.c`：多处 `rq->curr` / `rq->donor`（`struct task_struct [noderef] __rcu *`）被当成普通 `struct task_struct *` 传给函数或以 `struct sched_dl_entity` 比较（行号如 1188、1286、1815、2130、2618/2619、2693、2713、2754、2973、3312/3314/3316、3578、3631 等）；
  - `kernel/sched/ext/ext.c`：初始化 `struct scx_sched *sch` 时直接取 `scx_root`/`scx_sched`（`[noderef] __rcu *`，如 2880、3016、3389、3802、4346、4375、4387、4493、4510、7410、7726 等处），以及 1323、1494、1643、2187、2198、3158、6513/6514 等处的 `curr`/`donor` 混用；
  - `kernel/sched/build_policy.c` 汇总编译的其它既有 sparse 噪音（kfunc 未声明 static 等）。

报告给出 config/reproduce 下载地址，并请求若单独修复则加 `Reported-by: kernel test robot` 与 `Closes:` 标签。

## 版本演进与当前进展
*current_version: null*。为 kernel test robot 自动报告（`<20261205223455.Us8mlQnj-lkp@intel.com>`），当日发出、无回应；无 patch 版本演进。

## Maintainer 意见与讨论焦点
无维护者表态。主告警是 `__rcu` 标注与 `rcu_replace_pointer()` 宏参数类型的机械不一致（可用 `to_free = rcu_replace_pointer(*ksyncs, NULL, true)` 配合局部变量类型/`rcu_dereference` 或调整标注解决）；其余大量 `__rcu` 地址空间告警与既有 proxy-execution/sched_ext `__rcu` 标注同步清理工作同源（可参考此前 2026-10-24 的同类 sparse 报告讨论，本次缓存未见维护者回应）。

## 合入评估
*likelihood=unknown*。属构建期 sparse 噪音报告、非运行时 bug，无 patch 与回应；通常由 ext/sched 维护者顺手修正 `__rcu`/`rcu_replace_pointer` 用法或调整标注，也可能被忽略。*blocking_issues*：无 patch、无归因确认（报告建议的 `Fixes` 指向 `115d1ce98974`，但代码行最早来自 `987e00035c0e68`）。*next_action*：sched/ext 维护者评估是否以单独补丁修正 `free_kick_syncs()` 的 `rcu_replace_pointer()` 类型问题，并决定是否批量清理 `deadline.c`/`ext.c` 的 `__rcu` 解引用告警。

## 效果评估
无性能/运行时影响，为纯编译期 sparse 静态检查告警，无量化数据。

## 我可以参与的点
- **new_patch**：提交修复 `free_kick_syncs()` 中 `rcu_replace_pointer()` 与 `struct scx_kick_syncs __rcu **` 类型不匹配的小补丁，并按报告要求加 `Reported-by: kernel test robot` 与 `Closes:` 标签。
- **review**：逐点核对 `deadline.c`/`ext.c` 中 `rq->curr`/`rq->donor`/`scx_root` 等 `__rcu` 解引用是否确需 `rcu_dereference()` 或应调整标注，区分真标注缺失与可忽略的 sparse 噪音。
- **testing**：用报告给出的 config 在本地复现 W=1 sparse 构建，确认修复后告警数量变化。

## 参考链接
- 报告: https://lore.kernel.org/all/20261205223455.Us8mlQnj-lkp@intel.com/
- 复现材料与 config: https://download.01.org/0day-ci/archive/20261205/20261205223455.Us8mlQnj-lkp@intel.com/config
- 复现步骤: https://download.01.org/0day-ci/archive/20261205/20261205223455.Us8mlQnj-lkp@intel.com/reproduce
- 说明: 报告中 `kernel/sched/ext/ext.c` 与 `kernel/sched/deadline.c` 的完整告警行号以报告原文为准，本缓存正文已截取包含 `ext.c:5693` 与相关行号
- tip-bot commit: 未获取到
- stable backport: 未获取到
