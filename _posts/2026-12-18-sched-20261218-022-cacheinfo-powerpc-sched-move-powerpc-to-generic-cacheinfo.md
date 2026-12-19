---
id: sched-20261218-022
date: 2026-12-18
subject: 'cacheinfo, powerpc, sched: Move powerpc to generic cacheinfo'
subsystem: sched
type: feature
status: under_review
severity: none
thread_root_msgid: <20261214104354.200832-1-sshegde@linux.ibm.com>
lore_url: https://lore.kernel.org/all/20261214104354.200832-1-sshegde@linux.ibm.com/
authors:
- Shrikanth Hegde
maintainers_involved: []
current_version: v4
patch_series:
- version: v4
  msgid: <20261214104354.200832-1-sshegde@linux.ibm.com>
  date: 2026-12-14
  summary: 9 补丁：powerpc 迁移 generic cacheinfo + LPM/DLPAR teardown/rebuild + 删 sched
    侧过期注释
  review_outcome: 12-18 Jirka 在 IC922 POWER9 给 Tested-by（llc_bytes 正确、CAS 按设计工作、PowerNV
    无 split cache）；报 ways_of_associativity=0 呈现问题
upstream_commit: null
fixes_commit: null
merged_branch: null
merge_assessment:
  likelihood: medium
  blocking_issues:
  - ways_of_associativity=0 的 sysfs 呈现待处理
  - powerpc/cacheinfo 维护者 review 缺席
  next_action: 处理 sysfs 瑕疵并 Cc powerpc/cacheinfo 维护者收取
contribution_opportunities:
- kind: review
  description: 给出 ways_of_associativity=0 呈现问题的处理意见（跳过导出 vs 语义修正）
- kind: testing
  description: 在 pSeries 上跑 LPM 前后的 cacheinfo 一致性检查（系列至今未测的路径）
generated_at: '2026-12-19T15:30:00'
source_email_count: 1
related_articles:
- sched-20261217-015
tags:
- topology
title: 'cacheinfo, powerpc, sched: Move powerpc to generic cacheinfo'
layout: article
---

## TL;DR

本文为增量更新，完整脉络见下。

- <a class="article-ref" href="/lkm/2026/11/19/sched-20261119-010-sched-topology-remove-stale-comment-around-llc-bytes-on-powe.html">sched-20261119-010</a> 至 <a class="article-ref" href="/lkm/2026/11/27/sched-20261127-019-cacheinfo-powerpc-sched-move-powerpc-to-generic-cacheinfo.html">sched-20261127-019</a>：Shrikanth Hegde（IBM）的系列让 PowerPC 填充 generic cacheinfo，从而让 cache-aware scheduling 在 POWER 上拿到真实 LLC 大小（v1 删过期注释 → v2 加完整 teardown/rebuild 支持 LPM/DLPAR）。
- <a class="article-ref" href="/lkm/2026/12/11/sched-20261211-010-cacheinfo-powerpc-sched-move-powerpc-to-generic-cacheinfo.html">sched-20261211-010</a>：v3 后作者审视 LPM/DLPAR 锁设计、Sashiko 提醒 split L2/L3 cache 的启动风险；请 Thorsten/Matt 测 powermac。
- <a class="article-ref" href="/lkm/2026/12/17/sched-20261217-015-cacheinfo-powerpc-sched-move-powerpc-to-generic-cacheinfo.html">sched-20261217-015</a>：**v4（9 补丁）发出，Matt 已帮忙测试 powermac**；作者声明若无人报 split L2/L3 cache 则 drop patch 4（"cacheinfo: Support higher level split caches"）。
- <a class="article-ref" href="/lkm/2026/12/18/sched-20261218-022-cacheinfo-powerpc-sched-move-powerpc-to-generic-cacheinfo.html">sched-20261218-022</a>（今天）：**Jirka Hladky 提交 IC922（2x POWER9 PowerNV、SMT4、160 CPU）上的完整验证并给 `Tested-by`**：RHEL 9 回移（与 Chen Yu footprint 系列组合）后 cache 大小/共享关系与 stock 内核一致（L1 32K/核、L2 512K + L3 10MiB/核对）、无 cacheinfo 警告、**`llc_bytes` 正确为 10 MiB**，cache-aware scheduling 在 POWER9 上按设计工作（NAS MG 被挡在聚合外、小多线程进程被聚合）；回答 patch 4 的问题（PowerNV 上 L2/L3 也是 unified，无 split cache）；报一个 sysfs 小差异（L2/L3 现在显示 `ways_of_associativity = 0`，旧代码不创建该文件；generic 代码把 0 视为 fully associative，而 POWER9 的这些 cache 并非全相联）。

## 背景与问题

PowerPC 此前不填充 generic cacheinfo，`get_effective_llc_bytes()` 恒返回 0，cache-aware scheduling 在 POWER 上被禁用（fail-open 漏洞见 <a class="article-ref" href="/lkm/2026/12/18/sched-20261218-011-sched-cache-fixes-for-cache-aware-scheduling-scan-and-footpr.html">sched-20261218-011</a>）。系列把 powerpc 迁到 generic cacheinfo，同时处理 pSeries LPM（固件拓扑整体替换）与 DLPAR 的 teardown/rebuild。Jirka 12-18 的验证是 Shrikanth 一直等待的「有 CAS 负载的真实 POWER 机器」数据。

## 技术方案

系列 v4（9 补丁）要点见前文脉络。12-18 的新增信息：

- RHEL 9 回移时 patch 1 需适配（该内核无 `cache_of_set_id()`，id 路径未被检验——老内核限制）。
- sysfs 差异：除新 uevent 文件外，L2/L3 现在出现 `ways_of_associativity = 0`；旧 powerpc 代码不创建该文件。generic cacheinfo 把 0 当 fully associative 语义，但 POWER9 的 L2/L3 非全相联——呈现为「值缺失但文件存在」的小瑕疵。

## 版本演进与当前进展

*current_version: v4（9 补丁；12-18 收到 `Tested-by`）*

- 12-18：IC922 验证 + `Tested-by: Jirka Hladky`；patch 4 的 split cache 问题得到否定性数据（PowerNV 无 split L2/L3）；`ways_of_associativity=0` 的新瑕疵入单。

## Maintainer 意见与讨论焦点

- **Jirka Hladky**：完整验证 + `Tested-by`；确认 PowerNV 无 split cache（patch 4 的保留理由进一步削弱）；提出 `ways_of_associativity = 0` 的 sysfs 呈现问题。
- **Shrikanth Hegde**：当日未在缓存中回复。
- 未解决：`ways_of_associativity = 0` 是否修（如不创建文件或跳过导出）；powerpc 维护者（Michael Ellerman）侧的收取表态未出现。

## 合入评估

*likelihood=medium*。功能验证（含 CAS 端到端）已由 Red Hat 完成；收取需走 powerpc 树（Michael Ellerman）+ cacheinfo 侧（Sudeep Holla），此前未见这两位表态。*blocking_issues*：`ways_of_associativity=0` 呈现待处理或解释；powerpc/cacheinfo 维护者的 review 缺席。*next_action*：作者处理 sysfs 瑕疵（或说明接受）、Cc powerpc 维护者收取。*status=under_review*。

## 效果评估

Jirka 的 IC922 数据（RHEL 9 + CAS backport + footprint 系列 + cacheinfo v4）：

- cache 大小/共享 sysfs 与 stock 一致：L1 32K/core、L2 512K + L3 10 MiB/core-pair；`llc_bytes` = 10 MiB（此前 POWER9 恒 0）。
- CAS 行为按设计：memory-heavy NAS MG 不进聚合、小多线程进程被聚合。
- stress-ng sem 的 POWER9 回退（-15%~-24%）被确认为独立问题（SMT4 阈值设计，见 <a class="article-ref" href="/lkm/2026/12/18/sched-20261218-011-sched-cache-fixes-for-cache-aware-scheduling-scan-and-footpr.html">sched-20261218-011</a>），与本系列无关且早于本系列。

## 我可以参与的点

- kind: review — `ways_of_associativity = 0` 的处理（跳过导出 vs 语义修正）是个小而明确的 review/补丁点；熟悉 sysfs ABI 兼容规则的人可以给出倾向性意见（新增文件 vs 改变缺失文件语义的差异）。
- kind: testing — pSeries LPM（拓扑整体替换）路径至今未测（v2 起作者一直在等）；有 pSeries 环境的测试者跑一次 LPM migration 前后的 `/sys/devices/system/cpu/cpuN/cache` 一致性检查是系列收取前的最后缺口。

## 参考链接

- Jirka 的验证: https://lore.kernel.org/all/CAE4VaGD_J1Dqkg-Z4B7mko1yB9GsPmSN+GemKxvOHPwmNBqfmA@mail.gmail.com/
- v4 系列: https://lore.kernel.org/all/20261214104354.200832-1-sshegde@linux.ibm.com/
- 相关旧文: <a class="article-ref" href="/lkm/2026/12/17/sched-20261217-015-cacheinfo-powerpc-sched-move-powerpc-to-generic-cacheinfo.html">sched-20261217-015</a>、<a class="article-ref" href="/lkm/2026/12/18/sched-20261218-011-sched-cache-fixes-for-cache-aware-scheduling-scan-and-footpr.html">sched-20261218-011</a>（CAS 端到端验证上下文）
- tip-bot commit: 未获取到
