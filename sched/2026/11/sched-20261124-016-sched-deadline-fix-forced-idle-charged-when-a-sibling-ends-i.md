# sched/deadline: Fix forced idle charged when a sibling ends it

## TL;DR

Fernand Sieber 发 2 补丁修复已合入 sched/urgent 的 `f4626e1c3c14`（"sched/deadline: Don't charge core-sched forced idle to the DL servers"）残留缺陷：当 SMT sibling 上带 cookie 的任务 block、由 core-wide pick 结束 forced idle 时，`pick_next_task()` 先把 `core_forceidle_count` 清零，随后 idle CPU 的 `put_prev_task_idle()` → `update_curr_idle()` 读到 `forced_idle_rq()` 为 false，于是把自 `idle->se.exec_start` 起的 forced-idle 时间仍记到 fair/ext DL server 上，CFS 任务被节流。patch 1 让 core-wide pick 在改变 forced-idle 状态前先按旧状态结算各 idle sibling 的 idle 时间（`charge_idle_to_dl_servers()`），不新增状态；patch 2 把 Karl Mehltretter 的「FIFO 800us spin + 10us sleep」模式加入 `cs_dl_server_test`。作者在 QEMU 2核×2线程上 8 次运行：tip/sched/core 8/8 复现失败，打补丁后两项测试 8/8 通过（CFS 份额 5.0% 与 5.6–5.8%）。带 `Fixes: f4626e1c3c14`、`Cc: stable`。

## 背景与问题

Karl Mehltretter 今日报告（`<20261124080737.1988-1-kmehltretter@gmail.com>`）：在 tip/sched/core `c47af8566706`（2-core 2-thread KVM guest，1000Hz tick）上，FIFO 任务 800us spin / 10us sleep 时，CFS 任务份额从 5.0% 掉到 1.7%。原因是 `pick_next_task()` 在 sibling 的 cookied 任务 block 时先清 `core_forceidle_count`，之后 idle CPU 才在 `put_prev_task_idle()` 的 `update_curr_idle()` 里按 `forced_idle_rq(rq)` 判断是否把 idle 时间计给 fair/ext server；此时读到 0，于是 forced-idle 时间段被记账给 fair server。已有 selftest `cs_dl_server_test` 之所以没发现，是因为它的 FIFO 子任务从不 block（forced idle 只通过 fair server 的 pick 结束）。

时间线（cover 描述）：CPU0/CPU1 为 SMT sibling；CPU1 运行带 cookie X 的 SCHED_FIFO 任务 R（spin + 短暂 sleep 循环），CPU0 上的 CFS 任务 C 无 cookie、仅通过 fair server 运行。

- t0：CPU0 forced idle，core cookie 为 X 且 CPU0 无 cookie-X 任务，运行 idle；`core_forceidle_count` 置位并 stamp `idle->se.exec_start`；
- t1：R block，CPU1 做 core-wide pick，无 cookie-X 任务，forced idle 结束——pick 清 `core_forceidle_count` 并为 CPU0 选 C；
- t2：CPU0 从 idle 切到 C，`update_curr_idle()` 扣除自上次更新起的 idle 时间给 fair/ext server；`forced_idle_rq(rq0)` 因 t1 已清零而返回 false，于是到 t1 为止的 forced-idle 时间被记账；
- t3：fair server 把 runtime 花在 C 根本无法运行的时间上，C 被节流，只拿到 0.8–1.8% 而不是 5% 预留。

## 技术方案

2 补丁（kernel/sched/core.c、kernel/sched/idle.c、kernel/sched/sched.h 与 tools/testing/selftests/sched/cs_dl_server_test.c，合计 +96/-45）：

- **patch 1/2 `sched/deadline: Keep forced idle uncharged when a sibling ends it`**（`Fixes: f4626e1c3c14`，Reported-by Karl Mehltretter，Closes: 上述报告链接，Cc: stable）：
  - 把 `update_curr_idle()` 里原先的计入逻辑抽出为 `void charge_idle_to_dl_servers(struct rq *rq, bool span_was_forced_idle)`（sched.h 声明导出）：`se->exec_start = now` 前移，仅当 `span_was_forced_idle == false` 时才调用 `dl_server_update_idle(&rq->fair_server, ...)` 与 ext server 的更新；
  - `pick_next_task()` 的核心循环里，在 `pick_task(rq_i, rf)` 之前，若 `rq_i->curr == rq_i->idle`，调用 `charge_idle_to_dl_servers(rq_i, fi_before && rq_i->nr_running)`，即按「pick 之前」的 forced-idle 状态结算此前这段 idle 时间，使任何被计费的跨度都不会跨越 forced-idle 状态变化；
  - `update_curr_idle()` 变为 `charge_idle_to_dl_servers(rq, forced_idle_rq(rq))`（只有 core-wide pick 会改变 `core_forceidle_count`，所以当前状态即整段状态）；
  - 不引入新状态，不改变 DL server 记账模型。
- **patch 2/2 `selftests/sched: Let the FIFO task block in cs_dl_server_test`**（Reported-by/Closes 同上）：新增 `spin_sleep_forever()`（`FIFO_SPIN_US=800`、`FIFO_SLEEP_US=10`），把 `fifo_child()` 增加 `bool blocks`，`main()` 拆出 `test_forced_idle(..., bool blocks)` 跑两轮：第二轮 FIFO 子任务按 800us spin / 10us sleep 循环，仍以 fair server 预留的一半为下限检查 CFS 份额。

作者说明该系列在 AI 编码助手协助下准备，本人已 review 并测试全部内容；两个补丁可应用到 sched/urgent，但注意该基线上既有 selftest 还需 `87a825f3c680`（"sched/core: Rank DL server picks as deadline in the core-wide pick"）——正如其早前邮件所述。

## 版本演进与当前进展

*current_version: v1（2026-11-24，`<cover.1795510960.git.sieberf@amazon.com>`，2 补丁）*。今日因 Karl 报告而发出（cover in-reply-to 报告邮件），Fernand 在报告下回帖指向该系列（`<20261124094603.67808-1-sieberf@amazon.com>`）。当日无其他维护者 review。

## Maintainer 意见与讨论焦点

当日缓存无维护者/社区（除报告者 Karl 与作者）表态。该修复直接承接已合入 sched/urgent 的 `f4626e1c3c14`（原系列 patch 4/5），争议点预计集中在 patch 1 把 idle 计费前移到 core-wide pick 是否覆盖所有 forced-idle 状态变化点（作者论证「only this pick changes core_forceidle_count」），以及 `charge_idle_to_dl_servers()` 的导出命名/语义。

## 合入评估

*likelihood=high*。修复的是 sched/urgent 已合入提交的残留漏洞，带 `Fixes:`、`Cc: stable`、报告者确认与 8/8 复现/修复验证数据，且补丁针对 sched/urgent 基线；作者已自测两轮 selftest。*blocking_issues*：无硬阻塞；验收时需注意 sched/urgent 基线上的前置 selftest 需求 `87a825f3c680`；等 sched/core（Peter/Ingo）或 deadline（Juri）维护者评审/收取。*next_action*：维护者评审 patch 1 的 `pick_next_task()` 调用位置与 `fi_before && rq_i->nr_running` 条件后收取，并走 stable。

## 效果评估

作者与报告者数据一致：

- Karl（报告）：tip/sched/core `c47af8566706`，2-core 2-thread KVM guest、HZ=1000，FIFO spin 800us / sleep 10us，CFS 任务份额从 5.0% 降到 1.7%（cover 引报告为「0.8-1.8% instead of its 5% reservation」）。
- Fernand（cover，QEMU 2 cores × 2 threads，各 8 次运行）：tip/sched/core 对 Karl 模式 8/8 失败；打补丁后两项测试均 8/8 通过，CFS 份额分别为 5.0% 与 5.6–5.8%。
- 单次 patch 说明：同一 setup 下打 patch 后 C 拿到 5.6–5.8%。

## 我可以参与的点

- **testing**：在真机 SMT + `HZ=1000` 上跑新版 `cs_dl_server_test`（含 blocking pass），并用 `schedstat` 检查 forced-idle 时间是否仍被计入 fair server；验证 `87a825f3c680` 在 sched/urgent 基线上的必要性说明。
- **review**：核对 patch 1 在 `pick_next_task()` 中对每个 `rq_i` 先结算 idle 时间的条件（`fi_before && rq_i->nr_running`、`rq_i->curr == rq_i->idle`）在 SMT 多 sibling/core 场景的普适性。

## 参考链接

- cover: https://lore.kernel.org/all/cover.1795510960.git.sieberf@amazon.com/
- patch 1/2: https://lore.kernel.org/all/0eb24d6c957d45f9f7274eb9e92d9dbd3c76117d.1795510960.git.sieberf@amazon.com/
- patch 2/2: https://lore.kernel.org/all/0bea929ef61909f5eb5038d111027e1d5e710fee.1795510960.git.sieberf@amazon.com/
- Karl 报告: https://lore.kernel.org/all/20261124080737.1988-1-kmehltretter@gmail.com/
- Fernand 指向修复: https://lore.kernel.org/all/20261124094603.67808-1-sieberf@amazon.com/

---
id: sched-20261124-016
date: '2026-11-24'
subject: "sched/deadline: Fix forced idle charged when a sibling ends it"
subsystem: sched
type: fix
status: under_review
severity: high
thread_root_msgid: "<20261124080737.1988-1-kmehltretter@gmail.com>"
lore_url: "https://lore.kernel.org/all/cover.1795510960.git.sieberf@amazon.com/"
authors: [Fernand Sieber]
maintainers_involved: []
current_version: v1
patch_series:
  - version: v1
    msgid: "<cover.1795510960.git.sieberf@amazon.com>"
    date: '2026-11-24'
    summary: "2 补丁：core-wide pick 前按旧 forced-idle 状态结算 idle 时间（charge_idle_to_dl_servers）；selftest 加入 FIFO 阻塞模式"
    review_outcome: "暂无维护者 review；报告者 Karl 已确认问题"
upstream_commit: null
fixes_commit: "f4626e1c3c14"
merged_branch: null
merge_assessment:
  likelihood: high
  blocking_issues: ["等 sched/core 或 deadline 维护者评审收取", "sched/urgent 基线 selftest 需前置 87a825f3c680"]
  next_action: "维护者确认 patch 1 的 pick 前结算条件后收取并走 stable"
contribution_opportunities:
  - kind: testing
    description: "真机 SMT + HZ=1000 跑新版 cs_dl_server_test 并检查 forced-idle 记账"
  - kind: review
    description: "核对 pick_next_task() 中按旧状态结算 idle 时间条件的普适性"
generated_at: "2026-11-25T09:00:00+08:00"
source_email_count: 5
related_articles: []
tags: [deadline, core_sched, dl_server, regression]
---
