---
title: "Curvine container lane daily test report - 2026-12-17"
linkTitle: "2026-12-17 container-lane"
date: 2026-12-17T00:00:00Z
weight: -20261217
tags: [container-lane, daily, no-go]
---

## Quality conclusion

### Executive summary

> [!CAUTION]
> Release decision: **NO-GO**. Container lane **FAILED**; ran **12** profiles in **12** modules, **1** of **12** modules passed.

### Quality gates

| Gate | Criterion | Actual | Verdict |
| --- | --- | --- | --- |
| Modules | Every module and every suite passed | 1/12 modules passed | FAIL |
| Failures | No failed cases, known or new | 6 failed: 5 new, 1 known | FAIL |
| Build | Scoped build produced a usable dist | completed | PASS |
| Resource cleanup | No leftover processes or mounts | 0 processes / 0 mounts | PASS |
| Failure attribution | Every failed case record is assigned to a root-cause group | 6/6 failed case records attributed; 2 root-cause groups | PASS |

### Conclusion

The lane failed in the **deploy** phase. Review the failed phase before the next release decision.

## Test results

### Module summary

| Module | Profiles | Preflight | Result | Duration | Class | Cleanup |
| --- | --- | --- | --- | --- | --- | --- |
| curvine-ci | 1 | NOT_RECORDED | PASS | 26.1s | passed | PASSED |
| ltp-posix-cv-smoke | 1 | NOT_RECORDED | FAIL | 0.0s | deploy_failed | PASSED |
| ltp-fsx | 1 | NOT_RECORDED | FAIL | 0.0s | deploy_failed | PASSED |
| ltp-fs_perms_simple | 1 | NOT_RECORDED | FAIL | 0.0s | deploy_failed | PASSED |
| ltp-fs_bind | 1 | NOT_RECORDED | FAIL | 0.0s | deploy_failed | PASSED |
| ltp-smoketest | 1 | NOT_RECORDED | FAIL | 0.0s | deploy_failed | PASSED |
| ltp-io | 1 | NOT_RECORDED | FAIL | 0.0s | deploy_failed | PASSED |
| ltp-fs-jfs | 1 | NOT_RECORDED | FAIL | 0.0s | deploy_failed | PASSED |
| nextest | 1 | NOT_RECORDED | FAIL | 3m37s | failed | PASSED |
| ltp-syscalls-jfs | 1 | NOT_RECORDED | FAIL | 0.0s | deploy_failed | PASSED |
| Performance | 1 | NOT_RECORDED | FAIL | 0.0s | deploy_failed | PASSED |
| xfstests-generic | 1 | NOT_RECORDED | FAIL | 0.0s | deploy_failed | PASSED |

### Suite summary

| Suite | Result | Total | Passed | Failed | Skipped | Known | New | Duration |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| curvine-ci:fmt | PASS | 1 | 1 | 0 | 0 | - | - | 2.4s |
| curvine-ci:clippy | PASS | 1 | 1 | 0 | 0 | - | - | 21.1s |
| curvine-ci:clippy-etcd | PASS | 1 | 1 | 0 | 0 | - | - | 2.5s |
| nextest:ci-no-ufs | FAIL | 4322 | 4316 | 6 | 0 | 1 | 5 | 3m37s |

## Failures and attribution

### Failure analysis

Failed cases are grouped by root cause: **2** root-cause groups, **6** failed case records (5 new, 1 known). Cases are listed under their group below.

#### g-nextest-journal-notleader: 5 failed cases (5 new)

- Class: **harness_failure**; layer: **harness**; confidence: **medium**; issue: **needs_human**
- Root cause: journal cases use a bare journal system that never becomes serving leader
- Recommendation: merge the pending journal test leader-promotion fix and rerun
- Suite: **nextest:ci-no-ufs**

| Case | Baseline | Key error |
| --- | --- | --- |
| curvine-server::journal_test::test_apply_snapshot_refuses_empty_over_populated_files | new | Error: NotLeaderMaster |
| curvine-server::journal_test::test_journal_replay_consistency_between_leader_and_follower | new | Error: NotLeaderMaster |
| curvine-server::journal_test::test_master_restart_with_snapshot_recovery | new | Error: NotLeaderMaster |
| curvine-server::journal_test::test_ufs_loader_complete_file_skips_non_mount | new | Error: NotLeaderMaster |
| curvine-server::journal_test::test_ufs_loader_mkdir_recreates_missing_ufs_parent | new | Error: NotLeaderMaster |

#### g-nextest-abrupt-failover-ack: 1 failed case (1 known)

- Class: **pre_existing_failure**; layer: **product**; confidence: **high**; issue: **2953**
- Root cause: master acks a journaled write before flush so SIGKILL loses it
- Recommendation: keep the baseline entry until the durability fix lands
- Suite: **nextest:ci-no-ufs**

| Case | Baseline | Key error |
| --- | --- | --- |
| curvine-server::serving_gate_failover_test::abrupt_failover_during_writes_keeps_inode_ids_unique | known | - |

### Attribution

Phase: **deploy**. Reason: **process_start_failed**.

### Failed case reconciliation

| Suite | Reported failures | Source failures | Delta |
| --- | --- | --- | --- |
| nextest:ci-no-ufs | 6 | 6 | 0 |

## Follow-up

### Defects and fixes

Open a product defect for each new failure case, then rerun the lane.

- Related issue: **needs_human**
- Related issue: **2953**

### Risks

- **1** known failure remain in the nightly baseline; they are pre-existing, not new regressions.
- 5 nextest failures are not in the known-failure baseline

### Next actions

Fix the failures and rerun the lane; do not publish a GO decision.

## Publication note

This public report contains only sanitized test outcomes. Private execution evidence remains internal.
