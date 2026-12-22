---
title: "Curvine container lane daily test report - 2026-12-21"
linkTitle: "2026-12-21 container-lane"
date: 2026-12-21T00:00:00Z
weight: -20261221
tags: [container-lane, daily, no-go]
---

## Quality conclusion

### Executive summary

> [!CAUTION]
> Release decision: **NO-GO**. Container lane **FAILED**; ran **21** profiles in **6** modules, **4** of **6** modules passed.

### Quality gates

| Gate | Criterion | Actual | Verdict |
| --- | --- | --- | --- |
| Modules | Every module and every suite passed | 4/6 modules passed | FAIL |
| Failures | No failed cases, known or new | 12 failed: 5 new, 7 known | FAIL |
| Build | Scoped build produced a usable dist | completed | PASS |
| Resource cleanup | No leftover processes or mounts | 0 processes / 0 mounts | PASS |
| Failure attribution | Every failed case record is assigned to a root-cause group | 12/12 failed case records attributed; 8 root-cause groups | PASS |
| Performance | Report only; the numbers never block a release | 17 measured rows; 5 degraded, 6 below the baseline threshold | PASS |
| Chaos | Report only; scenario verdicts never block a release | 9 scenarios; 9 passed, 0 failed | PASS |

### Conclusion

The lane failed in the **tests** phase. Review the failed phase before the next release decision.

## Test results

### Module summary

| Module | Profiles | Preflight | Result | Duration | Class | Cleanup |
| --- | --- | --- | --- | --- | --- | --- |
| Chaos | 9 | NOT_RECORDED | PASS | 2m04s | passed | PASSED |
| curvine-ci | 1 | NOT_RECORDED | PASS | 5m06s | passed | PASSED |
| LTP | 8 | PASS | PASS | 54m54s | passed | PASSED |
| nextest | 1 | NOT_RECORDED | FAIL | 6m48s | failed | PASSED |
| Performance | 1 | NOT_RECORDED | PASS | 2m20s | passed | PASSED |
| xfstests | 1 | PASS | FAIL | 1h25m | known_failures | PASSED |

### Suite summary

| Suite | Result | Total | Passed | Failed | Skipped | Known | New | Duration |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| curvine-ci:fmt | PASS | 1 | 1 | 0 | 0 | - | - | 2.6s |
| curvine-ci:clippy | PASS | 1 | 1 | 0 | 0 | - | - | 4m49s |
| curvine-ci:clippy-etcd | PASS | 1 | 1 | 0 | 0 | - | - | 14.6s |
| ltp:posix-cv-smoke | PASS | 53 | 53 | 0 | 0 | - | - | 14.2s |
| ltp:fs_perms_simple | PASS | 18 | 18 | 0 | 0 | - | - | 0.5s |
| ltp:fsx | PASS | 1 | 1 | 0 | 0 | - | - | 29.5s |
| ltp:fs_bind | PASS | 95 | 95 | 0 | 0 | - | - | 16.4s |
| ltp:smoketest | PASS | 12 | 9 | 0 | 3 | - | - | 16.4s |
| ltp:io | PASS | 2 | 2 | 0 | 0 | - | - | 0.6s |
| ltp:fs-jfs | PASS | 29 | 26 | 0 | 3 | - | - | 6m20s |
| nextest:ci-no-ufs | FAIL | 4368 | 4362 | 6 | 0 | 1 | 5 | 6m48s |
| ltp:syscalls-jfs | PASS | 1252 | 1100 | 0 | 152 | 0 | 0 | 47m11s |
| xfstests:generic | FAIL | 162 | 106 | 6 | 50 | 6 | 0 | 1h25m |

### LTP

- Status: **PASS**
- Suites completed: **8**
- Stats: **1304** passed / **0** real failed / **158** skipped / **0** report-consistency errors

| Suite | Status | Passed | Real failed | Skipped | Report errors | Return code |
| --- | --- | --- | --- | --- | --- | --- |
| posix-cv-smoke | PASS | 53 | 0 | 0 | 0 | 0 |
| fs_perms_simple | PASS | 18 | 0 | 0 | 0 | 0 |
| fsx | PASS | 1 | 0 | 0 | 0 | 0 |
| fs_bind | PASS | 95 | 0 | 0 | 0 | 0 |
| smoketest | PASS | 9 | 0 | 3 | 0 | 0 |
| io | PASS | 2 | 0 | 0 | 0 | 0 |
| fs-jfs | PASS | 26 | 0 | 3 | 0 | 0 |
| syscalls-jfs | PASS | 1100 | 0 | 152 | 0 | 1 |

### Chaos

> [!NOTE]
> Gate policy: **report only, non-blocking** in phase 1. Scenario verdicts are separate evidence and never change the release decision.

- Scenarios recorded: **9** (**9** passed, **0** failed)

| Scenario | Fault class | Status | Reason | Fault hit | Failed checks | Cleanup | Interference | Duration |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| master-rpc-error | code_failpoint | PASS | - | YES | 0/15 | PASSED | none | 0.4s |
| master-rpc-delay | code_failpoint | PASS | - | YES | 0/15 | PASSED | none | 1.2s |
| master-journal-crash | crash_consistency | PASS | - | YES | 0/16 | PASSED | none | 1m10s |
| master-journal-after-flush-crash | crash_consistency | PASS | - | YES | 0/16 | PASSED | none | 5.9s |
| master-kill-restart | process_kill | PASS | - | YES | 0/12 | PASSED | none | 6.1s |
| master-pause-resume | process_pause | PASS | - | YES | 0/12 | PASSED | none | 0.8s |
| worker-kill-restart | process_kill | PASS | - | YES | 0/12 | PASSED | none | 3.9s |
| worker-fill-cleanup | bounded_disk_fill | PASS | - | YES | 0/14 | PASSED | none | 0.5s |
| fuse-kill-restart | client_process_kill | PASS | - | YES | 0/10 | PASSED | none | 1.0s |

### Performance

> [!NOTE]
> Gate policy: **report only, non-blocking** for the container lane result. Rows are marked for human follow-up.

- Status: **PASS**
- Gate mode: **report_only**
- Conditions: threads **40**, small file count **5000**, duration seconds **134**, mount **client_fuse**, fs type **curvine**
- Baseline: frozen **2026-10-05**; compare only when conditions match.

#### Metadata operations

| Item | Value | Unit | Avg cost | P50 ms | P95 ms | P99 ms | Max ms | Samples | Errors | Baseline value | Value delta | Baseline P99 ms | P99 delta | Status |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Create file | 14741.40 | ops/s | 2.71 ms | 4.09 | 4.09 | 4.09 | 6.31 | 200000 | 0 | 21668.74 | -32.0% | 4.09 | +0.1% | fail |
| Stat file | 115922.43 | ops/s | 0.34 ms | 0.51 | 0.51 | 0.51 | 2.37 | 200000 | 0 | 63487.48 | +82.6% | 2.05 | -75.1% | pass |
| Open file | 114261.76 | ops/s | 0.35 ms | 0.51 | 0.51 | 0.51 | 1.06 | 200000 | 0 | 63113.20 | +81.0% | 2.05 | -75.1% | pass |
| Rename file | 29103.92 | ops/s | 1.37 ms | 2.05 | 2.05 | 2.05 | 3.86 | 200000 | 0 | 30314.48 | -4.0% | 4.09 | -50.0% | pass |
| Delete file | 32569.38 | ops/s | 1.19 ms | 2.05 | 2.05 | 2.05 | 179.48 | 200000 | 0 | 31231.33 | +4.3% | 4.09 | -50.0% | pass |

#### FIO read and write

| Item | Speed GiB/s | IOPS | Avg cost | P50 ms | P95 ms | P99 ms | Max ms | Samples | Errors | Baseline Speed GiB/s | Speed delta | Baseline P99 ms | P99 delta | Status |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Sequential write 64KB | 2.01 | 32961.65 | 7.44 ms | 7.44 | 9.24 | 10.42 | 21.19 | 262144 | 0 | 1.71 | +17.7% | 10.94 | -4.8% | pass |
| Sequential read 64KB | 1.82 | 29819.59 | 7.67 ms | 8.22 | 12.12 | 13.57 | 19.28 | 262144 | 0 | 2.28 | -20.2% | 12.78 | +6.1% | fail |
| Random write 64KB | 1.90 | 31118.71 | 7.79 ms | 7.50 | 8.59 | 9.90 | 368.94 | 262144 | 0 | 1.77 | +7.3% | 10.29 | -3.8% | pass |
| Random read 64KB | 0.98 | 16041.12 | 14.70 ms | 15.01 | 18.22 | 19.27 | 26.94 | 262144 | 0 | 1.12 | -12.6% | 19.53 | -1.3% | degraded |
| Sequential write 256KB | 2.53 | 10377.83 | 22.30 ms | 21.36 | 46.92 | 62.13 | 124.41 | 65536 | 0 | 2.73 | -7.2% | 36.44 | +70.5% | fail |
| Sequential read 256KB | 2.02 | 8262.23 | 27.29 ms | 32.90 | 39.06 | 44.83 | 79.71 | 65536 | 0 | 3.11 | -35.1% | 26.08 | +71.9% | fail |
| Random write 256KB | 2.31 | 9445.95 | 24.83 ms | 23.99 | 32.11 | 35.91 | 538.20 | 65536 | 0 | 2.51 | -8.1% | 30.28 | +18.6% | degraded |
| Random read 256KB | 1.90 | 7798.19 | 29.89 ms | 30.28 | 37.49 | 39.58 | 56.13 | 65536 | 0 | 2.37 | -19.7% | 34.34 | +15.3% | degraded |
| Sequential write 1MB | 2.95 | 3018.42 | 71.40 ms | 69.73 | 160.43 | 235.93 | 528.99 | 16384 | 0 | 3.45 | -14.6% | 191.89 | +23.0% | degraded |
| Sequential read 1MB | 2.15 | 2196.84 | 103.96 ms | 120.06 | 156.24 | 177.21 | 199.29 | 16384 | 0 | 2.72 | -21.1% | 108.53 | +63.3% | fail |
| Random write 1MB | 2.58 | 2638.75 | 89.84 ms | 87.56 | 127.40 | 233.83 | 601.44 | 16384 | 0 | 3.09 | -16.6% | 229.64 | +1.8% | degraded |
| Random read 1MB | 1.67 | 1709.34 | 140.96 ms | 143.65 | 164.63 | 173.02 | 230.38 | 16384 | 0 | 2.15 | -22.4% | 135.27 | +27.9% | fail |

## Failures and attribution

### Failure analysis

Failed cases are grouped by root cause: **8** root-cause groups, **12** failed case records (5 new, 7 known). Cases are listed under their group below.

#### g-nextest-journal-notleader: 5 failed cases (5 new)

- Class: **harness_failure**; layer: **harness**; confidence: **medium**; issue: **needs_human**
- Root cause: journal tests mutate while the master is not yet serving after promotion
- Recommendation: wait for the serving gate in the test setup and rerun the file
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

#### g-xfstests-nlink: 1 failed case (1 known)

- Class: **pre_existing_failure**; layer: **product**; confidence: **high**; issue: **needs_human**
- Root cause: FUSE getattr reports nlink 1 on directories after rename overwrite
- Recommendation: track product fix and retire the baseline entry
- Suite: **xfstests:generic**

| Case | Baseline | Key error |
| --- | --- | --- |
| generic/035 | known | nlink is 1, should be 0 |

#### g-xfstests-lock-unlinked: 1 failed case (1 known)

- Class: **pre_existing_failure**; layer: **product**; confidence: **high**; issue: **needs_human**
- Root cause: FUSE returns ENOENT for fcntl lock on an unlinked path
- Recommendation: track product fix and retire the baseline entry
- Suite: **xfstests:generic**

| Case | Baseline | Key error |
| --- | --- | --- |
| generic/089 | known | can t lock lock file t_mtab : No such file or directory |

#### g-xfstests-stale-buffer-read: 1 failed case (1 known)

- Class: **pre_existing_failure**; layer: **product**; confidence: **high**; issue: **needs_human**
- Root cause: Buffered read racing async O_DIRECT write returns stale data
- Recommendation: track product cache fix and retire the baseline entry
- Suite: **xfstests:generic**

| Case | Baseline | Key error |
| --- | --- | --- |
| generic/451 | known | get stale data from buffer read |

#### g-xfstests-flock-owner: 1 failed case (1 known)

- Class: **pre_existing_failure**; layer: **product**; confidence: **high**; issue: **needs_human**
- Root cause: flock on a Curvine file leaves no owner record in proc locks
- Recommendation: track product lock fix and retire the baseline entry
- Suite: **xfstests:generic**

| Case | Baseline | Key error |
| --- | --- | --- |
| generic/504 | known | lock info not found |

#### g-xfstests-rename-dentry: 1 failed case (1 known)

- Class: **pre_existing_failure**; layer: **product**; confidence: **high**; issue: **needs_human**
- Root cause: creating files inside a repeatedly renamed directory reports ENOENT
- Recommendation: track product dentry fix and retire the baseline entry
- Suite: **xfstests:generic**

| Case | Baseline | Key error |
| --- | --- | --- |
| generic/707 | known | output mismatch |

#### g-xfstests-rm-cp-cache: 1 failed case (1 known)

- Class: **pre_existing_failure**; layer: **product**; confidence: **high**; issue: **needs_human**
- Root cause: Repeated rm and cp under drop_caches yields EEXIST and data diffs
- Recommendation: track product cache fix and retire the baseline entry
- Suite: **xfstests:generic**

| Case | Baseline | Key error |
| --- | --- | --- |
| generic/795 | known | output mismatch |

### Attribution

Phase: **tests**. Reason: **test_failures**.

### Failed case reconciliation

| Suite | Reported failures | Source failures | Delta |
| --- | --- | --- | --- |
| ltp:posix-cv-smoke | 0 | 0 | 0 |
| ltp:fs_perms_simple | 0 | 0 | 0 |
| ltp:fsx | 0 | 0 | 0 |
| ltp:fs_bind | 0 | 0 | 0 |
| ltp:smoketest | 0 | 0 | 0 |
| ltp:io | 0 | 0 | 0 |
| ltp:fs-jfs | 0 | 0 | 0 |
| nextest:ci-no-ufs | 6 | 6 | 0 |
| ltp:syscalls-jfs | 0 | 0 | 0 |
| xfstests:generic | 6 | 6 | 0 |

## Follow-up

### Defects and fixes

Open a product defect for each new failure case, then rerun the lane.

- Related issue: **needs_human**
- Related issue: **2953**

### Risks

- **7** known failures remain in the nightly baseline; they are pre-existing, not new regressions.
- 5 nextest failures are not in the known-failure baseline
- xfstests:generic has 6 accepted baseline failures

### Next actions

Fix the failures and rerun the lane; do not publish a GO decision.

## Publication note

This public report contains only sanitized test outcomes. Private execution evidence remains internal.
