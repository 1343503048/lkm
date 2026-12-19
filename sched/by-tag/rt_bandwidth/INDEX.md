# tag: rt_bandwidth

共 36 篇

- [sched-20261218-002](../../2026/12/sched-20261218-002-sched-deadline-second-bandwidth-accounting-fixes-and-sel.md) `fix/critical/under_review` — 本文为增量更新，完整脉络见下。
- [sched-20261218-001](../../2026/12/sched-20261218-001-sched-rt-throttling-cleanup-and-a-bit-of-documentation.md) `feature/under_review` — 本文为增量更新，完整脉络见下。
- [sched-20261217-020](../../2026/12/sched-20261217-020-sched-move-dl-s-admission-control-to-sysfs.md) `feature/medium/under_review` — 本文为增量更新，完整脉络见下。
- [sched-20261217-008](../../2026/12/sched-20261217-008-sched-deadline-bandwidth-accounting-fixes-and-selftests.md) `fix/critical/under_review` — 本文为增量更新，完整脉络见下。
- [sched-20261217-003](../../2026/12/sched-20261217-003-docs-sched-update-deadline-and-rt-group-with-new-default-ban.md) `fix/superseded` — Matteo Martelli 的文档补丁把 `Documentation/scheduler/sched-deadline.rst` 与 `sched-rt-group.rst` 更新到 commit `c2e390197ad1`（"sched/rt: Update default bandwidth for real-time tasks to ONE"）之后的新默认带宽语义，并补充 fair
- [sched-20261216-021](../../2026/12/sched-20261216-021-sched-rt-throttling-cleanup-and-a-bit-of-documentation.md) `feature/under_review` — 本文为增量更新，完整脉络见下。
- [sched-20261216-002](../../2026/12/sched-20261216-002-sched-deadline-bandwidth-accounting-fixes-and-selftests.md) `fix/critical/under_review` — 本文为增量更新，完整脉络见下。
- [sched-20261215-003](../../2026/12/sched-20261215-003-sched-rt-throttling-cleanup-and-a-bit-of-documentation.md) `feature/under_review` — 本文为增量更新，完整脉络见下。
- [sched-20261215-001](../../2026/12/sched-20261215-001-sched-deadline-bandwidth-accounting-fixes-and-selftests.md) `fix/critical/under_review` — 本文为增量更新，完整脉络见下。
- [sched-20261214-017](../../2026/12/sched-20261214-017-sched-rt-throttling-cleanup-and-a-bit-of-documentation.md) `feature/under_review` — 本文为增量更新，完整脉络见下。
- [sched-20261214-014](../../2026/12/sched-20261214-014-sched-deadline-bandwidth-accounting-fixes-and-selftests.md) `fix/critical/under_review` — 本文为增量更新，完整脉络见下。
- [sched-20261212-009](../../2026/12/sched-20261212-009-sched-deadline-add-dl-init-tg.md) `bug/medium/rfc` — Karl Mehltretter 回复 RFC v7 系列 patch 10/29《sched/deadline: Add dl_init_tg》，报告一个新的配额逃逸问题：**重写一个未改变的 `cpu.rt.max` 就会给该组的 dl server 一份新预算**——`tg_set_rt_bandwidth()` 每次写都调用 `dl_init_tg()`，`__update_parent_
- [sched-20261212-004](../../2026/12/sched-20261212-004-sched-rt-throttling-cleanup-and-a-bit-of-documentation.md) `feature/under_review` — 本文为增量更新，完整脉络见下。
- [sched-20261212-002](../../2026/12/sched-20261212-002-sched-deadline-bandwidth-accounting-fixes-and-selftests.md) `fix/critical/under_review` — 本文为增量更新，完整脉络见下。
- [sched-20261210-009](../../2026/12/sched-20261210-009-sched-move-dl-s-admission-control-to-sysfs.md) `feature/medium/under_review` — 本文为增量更新，完整脉络见下。
- [sched-20261209-008](../../2026/12/sched-20261209-008-sched-rt-throttling-cleanup-and-a-bit-of-documentation.md) `feature/under_review` — 本文为增量更新，完整脉络见下。
- [sched-20261204-013](../../2026/12/sched-20261204-013-hierarchical-constant-bandwidth-server.md) `feature/rfc` — 本文为增量更新，完整脉络见下。
- [sched-20261124-015](../../2026/11/sched-20261124-015-sched-limit-sysctl-sched-rt-period-runtime-us-to-rt-group-sc.md) `fix/low/under_review` — 本文为增量更新，完整脉络见下。
- [sched-20261124-014](../../2026/11/sched-20261124-014-sched-add-sysfs-files-for-the-per-cpu-fair-server-knobs.md) `feature/under_review` — Sebastian Andrzej Siewior 的 RT throttling/接口整理系列 v4 的 patch 3/6：为每个 rq 增加 kobject，在 `/sys/kernel/sched/cpuX/` 下暴露 per-CPU 的 fair_server 带宽旋钮（`fair_server_{period,runtime}`），复用 debugfs 的 set 逻辑，作为替代 de
- [sched-20261124-013](../../2026/11/sched-20261124-013-sched-move-dl-s-admission-control-to-sysfs.md) `feature/under_review` — Sebastian Andrzej Siewior 的 RT throttling/SCHED_DEADLINE 接口整理系列 v4 的 patch 2/6：把全局 SCHED_DEADLINE 准入控制从 `/proc/sys/kernel/sched_rt_{period,runtime}_us` 迁到稳定的 sysfs 接口（`/sys/kernel/sched/dl_{period,run
- [sched-20261123-004](../../2026/11/sched-20261123-004-sched-rt-throttling-cleanup-and-a-bit-of-documentation.md) `feature/under_review` — 本文为增量更新，完整脉络见下。
- [sched-20261120-018](../../2026/11/sched-20261120-018-sched-limit-sysctl-sched-rt-period-runtime-us-to-rt-group-sc.md) `fix/low/under_review` — 本文为增量更新，完整脉络见下。
- [sched-20261119-005](../../2026/11/sched-20261119-005-sched-limit-sysctl-sched-rt-period-runtime-us-to-rt-group-sc.md) `fix/low/under_review` — Sebastian Andrzej Siewior 的 v3 8 补丁系列（cover 主题「sched/deadline: Reject debugfs dl_server writes for not-active CPUs」，11/13 发出）里的 patch 6/8：在未开启 `RT_GROUP_SCHED` 时删除 `sched_rt_period_us`/`sched_rt_runti
- [sched-20261119-002](../../2026/11/sched-20261119-002-sched-rt-do-not-account-migrate-disabled-tasks-as-pushable.md) `fix/medium/under_review` — 本文为增量更新，完整脉络见下。
- [sched-20261118-006](../../2026/11/sched-20261118-006-sched-rt-do-not-account-migrate-disabled-tasks-as-pushab.md) `fix/medium/under_review` — 本文为增量更新，完整脉络见下。
- [sched-20261113-010](../../2026/11/sched-20261113-010-sched-rt-throttling-cleanup-and-a-bit-of-documentation.md) `feature/under_review` — 本文为增量更新，完整脉络见下。
- [sched-20261112-010](../../2026/11/sched-20261112-010-sched-rt-throttling-cleanup-and-a-bit-of-documentation.md) `feature/under_review` — 本文为增量更新，完整脉络见下。
- [sched-20261111-001](../../2026/11/sched-20261111-001-sched-rt-throttling-cleanup-and-a-bit-of-documentation.md) `feature/under_review` — Sebastian Andrzej Siewior（PREEMPT_RT 维护者）发 v2 七补丁系列，梳理 RT throttling 机制遗留的历史包袱：把 CONFIG_RT_GROUP_SCHED 标记为 broken（作者想直接删除但未被允许）、把 SCHED_DEADLINE 的准入控制从 `sched_rt_{period,runtime}_us` 解耦并迁到 `/sys/kerne
- [sched-20261110-007](../../2026/11/sched-20261110-007-hierarchical-constant-bandwidth-server.md) `feature/rfc` — Yuri Andriaccio 发第 7 版 RFC（29 补丁），用层次化 Constant Bandwidth Server（HCBS）替换现有 `RT_GROUP_SCHED` 机制，为 rt-cgroup 提供理论上更稳健、且与 SCHED_DEADLINE/SCHED_EXT 一致的带宽隔离。v7 相对 v6 变化巨大：rebase 到 7.4-rc1、修掉 v6 评审与 sashiko
- [sched-20261109-012](../../2026/11/sched-20261109-012-bug-sched-rt-rlimit-rttime-not-reset-after-blocking-under.md) `bug/medium/under_review` — 社区报告一个 RT 调度 bug：任务从 SCHED_FIFO 切到 SCHED_OTHER 并阻塞睡眠后，RLIMIT_RTTIME 的 RT 运行时间计数器没有复位——反复「FIFO 跑 8ms → 切 SCHED_OTHER → 睡眠 10ms」会让 RT runtime 跨睡眠累计，最终触发 SIGXCPU，即便每次 RT 执行区间都低于限制。附完整 reproducer，Ubuntu 7
- [sched-20261109-001](../../2026/11/sched-20261109-001-sched-deadline-bandwidth-accounting-fixes-and-selftests.md) `fix/high/under_review` — 本文为增量更新，完整脉络见下。
- [sched-20261107-011](../../2026/11/sched-20261107-011-sched-remove-config-rt-group-sched.md) `discussion/rfc` — 本文为增量更新，完整脉络见下。
- [sched-20261106-009](../../2026/11/sched-20261106-009-sched-remove-config-rt-group-sched.md) `discussion/rfc` — Sebastian Andrzej Siewior 提议删除 `CONFIG_RT_GROUP_SCHED`（-1438 行）：它「broken beyond repair」，启用后无法给任务设 SCHED_FIFO/RR（cgroup 无 runtime 可分配、cgroup v2 根本不能分配 runtime）、SCHED_DEADLINE 准入也卡死，主流发行版（Debian/OpenSus
- [sched-20261017-004](../../2026/10/sched-20261017-004-sched-rt-queue-a-push-when-a-queued-rt-task-is-boosted.md) `fix/high/under_review` — 本文为增量更新，完整脉络见 related_articles。
- [sched-20261015-001](../../2026/10/sched-20261015-001-sched-rt-no-rt-push-ipi-causes-multi-second-pi-boost-starvat.md) `regression/high/under_review` — 本文为增量更新，完整脉络见 related_articles。
- [sched-20260924-001](../../2026/09/sched-20260924-001-sched-rt-rebuild-domains-only-after-successful-rt-sysctl-wri.md) `fix/medium/under_review` — Joseph Salisbury 的修复补丁：把 `rebuild_sched_domains()` 从「每次 RT sysctl 写入前无条件执行」改为「仅当写入成功且值真实变化时」才执行，消除 RT 周期/运行时间参数每次读取都触发全量调度域重建的开销。本日 Chengfeng Lin 给出独立实测：在 v7.2 上该补丁把 RT sysctl 读延迟从约 8.57us 降到 0.264us（
