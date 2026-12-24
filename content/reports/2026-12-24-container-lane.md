---
title: "Curvine container lane daily test report - 2026-12-24"
linkTitle: "2026-12-24 container-lane"
date: 2026-12-24T00:00:00Z
weight: -20261224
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
| Performance | Report only; the numbers never block a release | 17 measured rows; 6 degraded, 6 below the baseline threshold | PASS |
| Chaos | Report only; scenario verdicts never block a release | 9 scenarios; 8 passed, 1 failed | PASS |

### Conclusion

The lane failed in the **tests** phase. Review the failed phase before the next release decision.

## Test results

### Module summary

| Module | Profiles | Preflight | Result | Duration | Class | Cleanup |
| --- | --- | --- | --- | --- | --- | --- |
| Chaos | 9 | NOT_RECORDED | PASS | 3m13s | passed | PASSED |
| curvine-ci | 1 | NOT_RECORDED | PASS | 14.0s | passed | PASSED |
| LTP | 8 | PASS | PASS | 55m41s | passed | PASSED |
| nextest | 1 | NOT_RECORDED | FAIL | 3m07s | failed | PASSED |
| Performance | 1 | NOT_RECORDED | PASS | 2m20s | passed | PASSED |
| xfstests | 1 | PASS | FAIL | 1h24m | known_failures | PASSED |

### Suite summary

| Suite | Result | Total | Passed | Failed | Skipped | Known | New | Duration |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| curvine-ci:fmt | PASS | 1 | 1 | 0 | 0 | - | - | 2.6s |
| curvine-ci:clippy | PASS | 1 | 1 | 0 | 0 | - | - | 10.1s |
| curvine-ci:clippy-etcd | PASS | 1 | 1 | 0 | 0 | - | - | 1.4s |
| ltp:posix-cv-smoke | PASS | 53 | 53 | 0 | 0 | - | - | 14.4s |
| ltp:fs_perms_simple | PASS | 18 | 18 | 0 | 0 | - | - | 0.5s |
| ltp:fsx | PASS | 1 | 1 | 0 | 0 | - | - | 30.1s |
| ltp:fs_bind | PASS | 95 | 95 | 0 | 0 | - | - | 16.2s |
| ltp:smoketest | PASS | 12 | 9 | 0 | 3 | - | - | 16.3s |
| ltp:fs-jfs | PASS | 29 | 26 | 0 | 3 | - | - | 6m33s |
| ltp:io | PASS | 2 | 2 | 0 | 0 | - | - | 0.6s |
| nextest:ci-no-ufs | FAIL | 4493 | 4487 | 6 | 0 | 1 | 5 | 3m07s |
| ltp:syscalls-jfs | PASS | 1252 | 1100 | 0 | 152 | 0 | 0 | 47m15s |
| xfstests:generic | FAIL | 162 | 106 | 6 | 50 | 6 | 0 | 1h24m |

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
| fs-jfs | PASS | 26 | 0 | 3 | 0 | 0 |
| io | PASS | 2 | 0 | 0 | 0 | 0 |
| syscalls-jfs | PASS | 1100 | 0 | 152 | 0 | 1 |

### Chaos

> [!NOTE]
> Gate policy: **report only, non-blocking** in phase 1. Scenario verdicts are separate evidence and never change the release decision.

- Scenarios recorded: **9** (**8** passed, **1** failed)

| Scenario | Fault class | Status | Reason | Fault hit | Failed checks | Cleanup | Interference | Duration |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| master-rpc-error | code_failpoint | PASS | - | YES | 0/15 | PASSED | none | 0.4s |
| master-rpc-delay | code_failpoint | PASS | - | YES | 0/15 | PASSED | none | 1.2s |
| master-journal-crash | crash_consistency | PASS | - | YES | 0/16 | PASSED | none | 1m12s |
| master-journal-after-flush-crash | crash_consistency | FAIL | oracle_safety_violation | YES | 1/16 | PASSED | none | 1m06s |
| master-kill-restart | process_kill | PASS | - | YES | 0/12 | PASSED | none | 11.9s |
| master-pause-resume | process_pause | PASS | - | YES | 0/12 | PASSED | none | 0.8s |
| worker-kill-restart | process_kill | PASS | - | YES | 0/12 | PASSED | none | 3.9s |
| worker-fill-cleanup | bounded_disk_fill | PASS | - | YES | 0/14 | PASSED | none | 0.5s |
| fuse-kill-restart | client_process_kill | PASS | - | YES | 0/10 | PASSED | none | 1.0s |

#### Scenario notes

- master-journal-after-flush-crash: status **FAIL**, reason **oracle_safety_violation**, failed checks target_state_present

### Performance

> [!NOTE]
> Gate policy: **report only, non-blocking** for the container lane result. Rows are marked for human follow-up.

- Status: **PASS**
- Gate mode: **report_only**
- Conditions: threads **40**, small file count **5000**, duration seconds **136**, mount **client_fuse**, fs type **curvine**
- Baseline: frozen **2026-10-05**; compare only when conditions match.

#### Metadata operations

| Item | Value | Unit | Avg cost | P50 ms | P95 ms | P99 ms | Max ms | Samples | Errors | Baseline value | Value delta | Baseline P99 ms | P99 delta | Status |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Create file | 14923.51 | ops/s | 2.68 ms | 4.09 | 4.09 | 4.09 | 6.03 | 200000 | 0 | 21668.74 | -31.1% | 4.09 | +0.1% | fail |
| Stat file | 116857.46 | ops/s | 0.34 ms | 0.51 | 0.51 | 0.51 | 2.33 | 200000 | 0 | 63487.48 | +84.1% | 2.05 | -75.1% | pass |
| Open file | 116354.75 | ops/s | 0.34 ms | 0.51 | 0.51 | 0.51 | 1.09 | 200000 | 0 | 63113.20 | +84.4% | 2.05 | -75.1% | pass |
| Rename file | 29086.47 | ops/s | 1.37 ms | 2.05 | 2.05 | 2.05 | 3.97 | 200000 | 0 | 30314.48 | -4.1% | 4.09 | -50.0% | pass |
| Delete file | 31874.11 | ops/s | 1.22 ms | 2.05 | 2.05 | 2.05 | 184.93 | 200000 | 0 | 31231.33 | +2.1% | 4.09 | -50.0% | pass |

#### FIO read and write

| Item | Speed GiB/s | IOPS | Avg cost | P50 ms | P95 ms | P99 ms | Max ms | Samples | Errors | Baseline Speed GiB/s | Speed delta | Baseline P99 ms | P99 delta | Status |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Sequential write 64KB | 1.87 | 30685.24 | 7.94 ms | 8.16 | 9.76 | 11.21 | 21.80 | 262144 | 0 | 1.71 | +9.5% | 10.94 | +2.4% | pass |
| Sequential read 64KB | 1.70 | 27908.44 | 8.46 ms | 8.85 | 12.91 | 14.61 | 20.52 | 262144 | 0 | 2.28 | -25.3% | 12.78 | +14.4% | fail |
| Random write 64KB | 1.76 | 28873.66 | 8.40 ms | 8.03 | 9.24 | 12.26 | 512.47 | 262144 | 0 | 1.77 | -0.4% | 10.29 | +19.1% | degraded |
| Random read 64KB | 0.97 | 15884.63 | 14.88 ms | 15.14 | 18.48 | 19.53 | 25.89 | 262144 | 0 | 1.12 | -13.4% | 19.53 | -0.0% | degraded |
| Sequential write 256KB | 2.15 | 8810.97 | 26.39 ms | 25.30 | 50.59 | 61.08 | 86.64 | 65536 | 0 | 2.73 | -21.2% | 36.44 | +67.6% | fail |
| Sequential read 256KB | 2.46 | 10088.67 | 21.62 ms | 20.84 | 32.37 | 34.34 | 61.46 | 65536 | 0 | 3.11 | -20.8% | 26.08 | +31.7% | fail |
| Random write 256KB | 2.16 | 8849.04 | 26.21 ms | 25.30 | 34.87 | 38.54 | 452.96 | 65536 | 0 | 2.51 | -13.9% | 30.28 | +27.3% | degraded |
| Random read 256KB | 1.89 | 7757.58 | 30.49 ms | 31.06 | 37.49 | 39.58 | 63.74 | 65536 | 0 | 2.37 | -20.1% | 34.34 | +15.3% | fail |
| Sequential write 1MB | 2.92 | 2987.06 | 73.77 ms | 69.73 | 196.08 | 240.12 | 519.08 | 16384 | 0 | 3.45 | -15.4% | 191.89 | +25.1% | degraded |
| Sequential read 1MB | 2.45 | 2507.88 | 85.41 ms | 87.56 | 127.40 | 141.56 | 193.64 | 16384 | 0 | 2.72 | -10.0% | 108.53 | +30.4% | degraded |
| Random write 1MB | 2.37 | 2427.26 | 97.37 ms | 95.94 | 135.27 | 248.51 | 505.56 | 16384 | 0 | 3.09 | -23.3% | 229.64 | +8.2% | fail |
| Random read 1MB | 1.72 | 1764.76 | 134.93 ms | 139.46 | 160.43 | 166.72 | 266.35 | 16384 | 0 | 2.15 | -19.8% | 135.27 | +23.3% | degraded |

## Failures and attribution

### Failure analysis

Failed cases are grouped by root cause: **8** root-cause groups, **12** failed case records (5 new, 7 known). Cases are listed under their group below.

#### g-41b5d52b38ee: 5 failed cases (5 new)

- Class: **harness_failure**; layer: **harness**; confidence: **high**; issue: **needs_human**
- Root cause: journal_test helper mutates before the master is a serving leader
- Recommendation: promote to serving leader in the test setup and rerun journal_test
- Suite: **nextest:ci-no-ufs**

| Case | Baseline | Key error |
| --- | --- | --- |
| curvine-server::journal_test::test_apply_snapshot_refuses_empty_over_populated_files | new | Error: NotLeaderMaster |
| curvine-server::journal_test::test_journal_replay_consistency_between_leader_and_follower | new | Error: NotLeaderMaster |
| curvine-server::journal_test::test_master_restart_with_snapshot_recovery | new | Error: NotLeaderMaster |
| curvine-server::journal_test::test_ufs_loader_complete_file_skips_non_mount | new | Error: NotLeaderMaster |
| curvine-server::journal_test::test_ufs_loader_mkdir_recreates_missing_ufs_parent | new | Error: NotLeaderMaster |

#### g-10a2725864de: 1 failed case (1 known)

- Class: **pre_existing_failure**; layer: **product**; confidence: **high**; issue: **2953**
- Root cause: master acks a journaled write before flush so a leader kill loses it
- Recommendation: keep the baseline entry until the durability fix lands
- Suite: **nextest:ci-no-ufs**

| Case | Baseline | Key error |
| --- | --- | --- |
| curvine-server::serving_gate_failover_test::abrupt_failover_during_writes_keeps_inode_ids_unique | known | - |

#### g-f85e7baa7962: 1 failed case (1 known)

- Class: **pre_existing_failure**; layer: **product**; confidence: **high**; issue: **needs_human**
- Root cause: FUSE getattr reports nlink 1 on directories after rename overwrite
- Recommendation: track product fix and retire the baseline entry
- Suite: **xfstests:generic**

| Case | Baseline | Key error |
| --- | --- | --- |
| generic/035 | known | nlink is 1, should be 0 |

#### g-28e923ed9727: 1 failed case (1 known)

- Class: **pre_existing_failure**; layer: **product**; confidence: **high**; issue: **needs_human**
- Root cause: FUSE returns ENOENT for an fcntl lock on an unlinked path
- Recommendation: track product fix and retire the baseline entry
- Suite: **xfstests:generic**

| Case | Baseline | Key error |
| --- | --- | --- |
| generic/089 | known | can t lock lock file t_mtab : No such file or directory |

#### g-f949be5f1b92: 1 failed case (1 known)

- Class: **pre_existing_failure**; layer: **product**; confidence: **high**; issue: **needs_human**
- Root cause: buffered read racing async direct write returns stale data
- Recommendation: track product cache fix and retire the baseline entry
- Suite: **xfstests:generic**

| Case | Baseline | Key error |
| --- | --- | --- |
| generic/451 | known | get stale data from buffer read |

#### g-586c40cdf507: 1 failed case (1 known)

- Class: **pre_existing_failure**; layer: **product**; confidence: **high**; issue: **needs_human**
- Root cause: flock on a Curvine file leaves no owner record in the lock table
- Recommendation: track product lock fix and retire the baseline entry
- Suite: **xfstests:generic**

| Case | Baseline | Key error |
| --- | --- | --- |
| generic/504 | known | lock info not found |

#### g-964dd5323c57: 1 failed case (1 known)

- Class: **pre_existing_failure**; layer: **product**; confidence: **high**; issue: **needs_human**
- Root cause: creating files inside a repeatedly renamed directory reports ENOENT
- Recommendation: track product dentry fix and retire the baseline entry
- Suite: **xfstests:generic**

| Case | Baseline | Key error |
| --- | --- | --- |
| generic/707 | known | output mismatch |

#### g-aea6acf19858: 1 failed case (1 known)

- Class: **pre_existing_failure**; layer: **product**; confidence: **high**; issue: **needs_human**
- Root cause: repeated rm and cp under drop_caches yields differing file data
- Recommendation: track product cache coherency fix and retire the baseline entry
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
| ltp:fs-jfs | 0 | 0 | 0 |
| ltp:io | 0 | 0 | 0 |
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
