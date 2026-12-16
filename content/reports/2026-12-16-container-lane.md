---
title: "Curvine container lane daily test report - 2026-12-16"
linkTitle: "2026-12-16 container-lane"
date: 2026-12-16T00:00:00Z
weight: -20261216
tags: [container-lane, daily, no-go]
---

## Quality conclusion

### Executive summary

> [!CAUTION]
> Release decision: **NO-GO**. Container lane **FAILED**; ran **12** profiles in **5** modules, **3** of **5** modules passed.

### Quality gates

| Gate | Criterion | Actual | Verdict |
| --- | --- | --- | --- |
| Modules | Every module and every suite passed | 3/5 modules passed | FAIL |
| Failures | No failed cases, known or new | 12 failed: 5 new, 7 known | FAIL |
| Build | Scoped build produced a usable dist | completed | PASS |
| Resource cleanup | No leftover processes or mounts | 0 processes / 0 mounts | PASS |
| Failure attribution | Every failed case record is assigned to a root-cause group | 12/12 failed case records attributed; 8 root-cause groups | PASS |
| Performance | Report only; the numbers never block a release | 17 measured rows; 3 degraded, 9 below the baseline threshold | PASS |

### Conclusion

The lane failed in the **tests** phase. Review the failed phase before the next release decision.

## Test results

### Module summary

| Module | Profiles | Preflight | Result | Duration | Class | Cleanup |
| --- | --- | --- | --- | --- | --- | --- |
| curvine-ci | 1 | NOT_RECORDED | PASS | 33.4s | passed | PASSED |
| LTP | 8 | PASS | PASS | 55m13s | passed | PASSED |
| nextest | 1 | NOT_RECORDED | FAIL | 3m43s | failed | PASSED |
| Performance | 1 | NOT_RECORDED | PASS | 2m26s | passed | PASSED |
| xfstests | 1 | PASS | FAIL | 1h25m | known_failures | PASSED |

### Suite summary

| Suite | Result | Total | Passed | Failed | Skipped | Known | New | Duration |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| curvine-ci:fmt | PASS | 1 | 1 | 0 | 0 | - | - | 2.4s |
| curvine-ci:clippy | PASS | 1 | 1 | 0 | 0 | - | - | 27.2s |
| curvine-ci:clippy-etcd | PASS | 1 | 1 | 0 | 0 | - | - | 3.7s |
| ltp:posix-cv-smoke | PASS | 53 | 53 | 0 | 0 | - | - | 14.3s |
| ltp:fs_perms_simple | PASS | 18 | 18 | 0 | 0 | - | - | 0.5s |
| ltp:fsx | PASS | 1 | 1 | 0 | 0 | - | - | 29.1s |
| ltp:smoketest | PASS | 12 | 9 | 0 | 3 | - | - | 16.5s |
| ltp:fs_bind | PASS | 95 | 95 | 0 | 0 | - | - | 16.3s |
| ltp:fs-jfs | PASS | 29 | 26 | 0 | 3 | - | - | 6m23s |
| ltp:io | PASS | 2 | 2 | 0 | 0 | - | - | 0.6s |
| nextest:ci-no-ufs | FAIL | 4316 | 4310 | 6 | 0 | 1 | 5 | 3m43s |
| ltp:syscalls-jfs | PASS | 1252 | 1100 | 0 | 152 | 0 | 0 | 47m26s |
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
| smoketest | PASS | 9 | 0 | 3 | 0 | 0 |
| fs_bind | PASS | 95 | 0 | 0 | 0 | 0 |
| fs-jfs | PASS | 26 | 0 | 3 | 0 | 0 |
| io | PASS | 2 | 0 | 0 | 0 | 0 |
| syscalls-jfs | PASS | 1100 | 0 | 152 | 0 | 1 |

### Performance

> [!NOTE]
> Gate policy: **report only, non-blocking** for the container lane result. Rows are marked for human follow-up.

- Status: **PASS**
- Gate mode: **report_only**
- Conditions: threads **40**, small file count **5000**, duration seconds **140**, mount **client_fuse**, fs type **curvine**
- Baseline: frozen **2026-10-05**; compare only when conditions match.

#### Metadata operations

| Item | Value | Unit | Avg cost | P50 ms | P95 ms | P99 ms | Max ms | Samples | Errors | Baseline value | Value delta | Baseline P99 ms | P99 delta | Status |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Create file | 14033.51 | ops/s | 2.85 ms | 4.09 | 4.09 | 4.09 | 6.23 | 200000 | 0 | 21668.74 | -35.2% | 4.09 | +0.1% | fail |
| Stat file | 110384.58 | ops/s | 0.36 ms | 0.51 | 0.51 | 0.51 | 1.56 | 200000 | 0 | 63487.48 | +73.9% | 2.05 | -75.1% | pass |
| Open file | 108802.15 | ops/s | 0.37 ms | 0.51 | 0.51 | 0.51 | 2.80 | 200000 | 0 | 63113.20 | +72.4% | 2.05 | -75.1% | pass |
| Rename file | 26110.81 | ops/s | 1.53 ms | 2.05 | 2.05 | 4.06 | 4.06 | 200000 | 0 | 30314.48 | -13.9% | 4.09 | -0.7% | degraded |
| Delete file | 28955.58 | ops/s | 1.34 ms | 2.05 | 2.05 | 2.05 | 186.08 | 200000 | 0 | 31231.33 | -7.3% | 4.09 | -50.0% | pass |

#### FIO read and write

| Item | Speed GiB/s | IOPS | Avg cost | P50 ms | P95 ms | P99 ms | Max ms | Samples | Errors | Baseline Speed GiB/s | Speed delta | Baseline P99 ms | P99 delta | Status |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Sequential write 64KB | 1.91 | 31215.05 | 7.84 ms | 7.90 | 9.90 | 11.60 | 21.24 | 262144 | 0 | 1.71 | +11.4% | 10.94 | +6.0% | pass |
| Sequential read 64KB | 1.62 | 26532.79 | 8.96 ms | 9.24 | 13.70 | 16.45 | 29.10 | 262144 | 0 | 2.28 | -29.0% | 12.78 | +28.7% | fail |
| Random write 64KB | 1.90 | 31052.36 | 7.99 ms | 7.83 | 8.85 | 10.16 | 196.40 | 262144 | 0 | 1.77 | +7.1% | 10.29 | -1.3% | pass |
| Random read 64KB | 0.97 | 15894.26 | 14.69 ms | 14.88 | 18.48 | 19.79 | 25.85 | 262144 | 0 | 1.12 | -13.4% | 19.53 | +1.3% | degraded |
| Sequential write 256KB | 2.25 | 9199.33 | 25.00 ms | 23.72 | 48.50 | 82.31 | 105.00 | 65536 | 0 | 2.73 | -17.7% | 36.44 | +125.9% | fail |
| Sequential read 256KB | 2.40 | 9837.29 | 21.76 ms | 23.72 | 31.33 | 32.90 | 55.94 | 65536 | 0 | 3.11 | -22.8% | 26.08 | +26.1% | fail |
| Random write 256KB | 2.19 | 8977.53 | 26.09 ms | 25.30 | 33.82 | 38.54 | 503.40 | 65536 | 0 | 2.51 | -12.7% | 30.28 | +27.3% | degraded |
| Random read 256KB | 1.87 | 7677.60 | 30.62 ms | 31.06 | 38.01 | 40.63 | 78.86 | 65536 | 0 | 2.37 | -20.9% | 34.34 | +18.3% | fail |
| Sequential write 1MB | 2.64 | 2700.96 | 80.95 ms | 83.36 | 177.21 | 242.22 | 477.15 | 16384 | 0 | 3.45 | -23.5% | 191.89 | +26.2% | fail |
| Sequential read 1MB | 2.02 | 2064.26 | 107.48 ms | 124.26 | 145.75 | 149.95 | 266.64 | 16384 | 0 | 2.72 | -25.9% | 108.53 | +38.2% | fail |
| Random write 1MB | 2.39 | 2451.96 | 93.29 ms | 92.80 | 132.64 | 278.92 | 535.85 | 16384 | 0 | 3.09 | -22.5% | 229.64 | +21.5% | fail |
| Random read 1MB | 1.63 | 1668.26 | 144.12 ms | 147.85 | 170.92 | 177.21 | 271.85 | 16384 | 0 | 2.15 | -24.2% | 135.27 | +31.0% | fail |

## Failures and attribution

### Failure analysis

Failed cases are grouped by root cause: **8** root-cause groups, **12** failed case records (5 new, 7 known). Cases are listed under their group below.

#### g-nextest-journal-notleader: 5 failed cases (5 new)

- Class: **product_failure**; layer: **product**; confidence: **medium**; issue: **needs_human**
- Root cause: journal and snapshot cases fail with NotLeaderMaster on the tested revision
- Recommendation: merge the pending journal_test fix into main and rerun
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

#### g-xfstests-generic-035-nlink: 1 failed case (1 known)

- Class: **pre_existing_failure**; layer: **product**; confidence: **high**; issue: **needs_human**
- Root cause: directory nlink is reported as 1 after rename overwrites it
- Recommendation: keep the baseline entry until directory nlink matches
- Suite: **xfstests:generic**

| Case | Baseline | Key error |
| --- | --- | --- |
| generic/035 | known | nlink is 1, should be 0 |

#### g-xfstests-generic-089-lock-unlinked: 1 failed case (1 known)

- Class: **pre_existing_failure**; layer: **product**; confidence: **high**; issue: **needs_human**
- Root cause: fcntl lock on an unlinked hardlink returns ENOENT
- Recommendation: keep the baseline entry until the lock path matches
- Suite: **xfstests:generic**

| Case | Baseline | Key error |
| --- | --- | --- |
| generic/089 | known | can t lock lock file t_mtab : No such file or directory |

#### g-xfstests-generic-451-stale-cache: 1 failed case (1 known)

- Class: **pre_existing_failure**; layer: **product**; confidence: **high**; issue: **needs_human**
- Root cause: buffered read returns stale page-cache data after a direct write
- Recommendation: keep the baseline entry until read caching matches
- Suite: **xfstests:generic**

| Case | Baseline | Key error |
| --- | --- | --- |
| generic/451 | known | get stale data from buffer read |

#### g-xfstests-generic-504-flock-record: 1 failed case (1 known)

- Class: **pre_existing_failure**; layer: **product**; confidence: **high**; issue: **needs_human**
- Root cause: flock leaves no owner record so the lock lookup fails
- Recommendation: keep the baseline entry until lock records appear
- Suite: **xfstests:generic**

| Case | Baseline | Key error |
| --- | --- | --- |
| generic/504 | known | lock info not found |

#### g-xfstests-generic-707-renamed-dentry: 1 failed case (1 known)

- Class: **pre_existing_failure**; layer: **product**; confidence: **high**; issue: **needs_human**
- Root cause: moved directory dentry is unresolved so creation reports ENOENT
- Recommendation: keep the baseline entry until dentry lookup matches
- Suite: **xfstests:generic**

| Case | Baseline | Key error |
| --- | --- | --- |
| generic/707 | known | output mismatch |

#### g-xfstests-generic-795-copy-mismatch: 1 failed case (1 known)

- Class: **pre_existing_failure**; layer: **product**; confidence: **high**; issue: **needs_human**
- Root cause: rm and cp under drop_caches surface EEXIST and data mismatch
- Recommendation: keep the baseline entry until copy semantics match
- Suite: **xfstests:generic**

| Case | Baseline | Key error |
| --- | --- | --- |
| generic/795 | known | SCRATCH_MNT/orig2 SCRATCH_MNT/fsv2 differ: char 589825, line 2324 |

### Attribution

Phase: **tests**. Reason: **test_failures**.

### Failed case reconciliation

| Suite | Reported failures | Source failures | Delta |
| --- | --- | --- | --- |
| ltp:posix-cv-smoke | 0 | 0 | 0 |
| ltp:fs_perms_simple | 0 | 0 | 0 |
| ltp:fsx | 0 | 0 | 0 |
| ltp:smoketest | 0 | 0 | 0 |
| ltp:fs_bind | 0 | 0 | 0 |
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
