---
title: "Curvine container lane daily test report - 2026-12-18"
linkTitle: "2026-12-18 container-lane"
date: 2026-12-18T00:00:00Z
weight: -20261218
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
| Failures | No failed cases, known or new | 11 failed: 5 new, 6 known | FAIL |
| Build | Scoped build produced a usable dist | completed | PASS |
| Resource cleanup | No leftover processes or mounts | 0 processes / 0 mounts | PASS |
| Failure attribution | Every failed case record is assigned to a root-cause group | 11/11 failed case records attributed; 7 root-cause groups | PASS |
| Performance | Report only; the numbers never block a release | 17 measured rows; 3 degraded, 9 below the baseline threshold | PASS |

### Conclusion

The lane failed in the **tests** phase. Review the failed phase before the next release decision.

## Test results

### Module summary

| Module | Profiles | Preflight | Result | Duration | Class | Cleanup |
| --- | --- | --- | --- | --- | --- | --- |
| curvine-ci | 1 | NOT_RECORDED | PASS | 19.9s | passed | PASSED |
| LTP | 8 | PASS | PASS | 55m11s | passed | PASSED |
| nextest | 1 | NOT_RECORDED | FAIL | 3m24s | failed | PASSED |
| Performance | 1 | NOT_RECORDED | PASS | 2m33s | passed | PASSED |
| xfstests | 1 | PASS | FAIL | 1h25m | known_failures | PASSED |

### Suite summary

| Suite | Result | Total | Passed | Failed | Skipped | Known | New | Duration |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| curvine-ci:fmt | PASS | 1 | 1 | 0 | 0 | - | - | 2.5s |
| curvine-ci:clippy | PASS | 1 | 1 | 0 | 0 | - | - | 17.1s |
| curvine-ci:clippy-etcd | PASS | 1 | 1 | 0 | 0 | - | - | 0.3s |
| ltp:posix-cv-smoke | PASS | 53 | 53 | 0 | 0 | - | - | 14.2s |
| ltp:fs_perms_simple | PASS | 18 | 18 | 0 | 0 | - | - | 0.5s |
| ltp:fsx | PASS | 1 | 1 | 0 | 0 | - | - | 29.2s |
| ltp:smoketest | PASS | 12 | 9 | 0 | 3 | - | - | 16.3s |
| ltp:fs_bind | PASS | 95 | 95 | 0 | 0 | - | - | 16.3s |
| ltp:fs-jfs | PASS | 29 | 26 | 0 | 3 | - | - | 6m14s |
| ltp:io | PASS | 2 | 2 | 0 | 0 | - | - | 0.6s |
| nextest:ci-no-ufs | FAIL | 4326 | 4320 | 6 | 0 | 1 | 5 | 3m24s |
| ltp:syscalls-jfs | PASS | 1252 | 1100 | 0 | 152 | 0 | 0 | 47m33s |
| xfstests:generic | FAIL | 162 | 107 | 5 | 50 | 5 | 0 | 1h25m |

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
- Conditions: threads **40**, small file count **5000**, duration seconds **146**, mount **client_fuse**, fs type **curvine**
- Baseline: frozen **2026-10-05**; compare only when conditions match.

#### Metadata operations

| Item | Value | Unit | Avg cost | P50 ms | P95 ms | P99 ms | Max ms | Samples | Errors | Baseline value | Value delta | Baseline P99 ms | P99 delta | Status |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Create file | 13341.87 | ops/s | 2.99 ms | 4.09 | 4.09 | 6.70 | 6.70 | 200000 | 0 | 21668.74 | -38.4% | 4.09 | +63.8% | fail |
| Stat file | 113782.06 | ops/s | 0.35 ms | 0.51 | 0.51 | 0.51 | 2.18 | 200000 | 0 | 63487.48 | +79.2% | 2.05 | -75.1% | pass |
| Open file | 113724.73 | ops/s | 0.35 ms | 0.51 | 0.51 | 0.51 | 0.69 | 200000 | 0 | 63113.20 | +80.2% | 2.05 | -75.1% | pass |
| Rename file | 26369.61 | ops/s | 1.51 ms | 2.05 | 2.05 | 3.79 | 3.79 | 200000 | 0 | 30314.48 | -13.0% | 4.09 | -7.3% | degraded |
| Delete file | 29108.54 | ops/s | 1.34 ms | 2.05 | 2.05 | 2.05 | 191.42 | 200000 | 0 | 31231.33 | -6.8% | 4.09 | -50.0% | pass |

#### FIO read and write

| Item | Speed GiB/s | IOPS | Avg cost | P50 ms | P95 ms | P99 ms | Max ms | Samples | Errors | Baseline Speed GiB/s | Speed delta | Baseline P99 ms | P99 delta | Status |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Sequential write 64KB | 1.97 | 32319.57 | 7.66 ms | 7.63 | 9.50 | 10.68 | 21.97 | 262144 | 0 | 1.71 | +15.4% | 10.94 | -2.4% | pass |
| Sequential read 64KB | 1.64 | 26815.06 | 8.74 ms | 9.11 | 13.30 | 15.40 | 23.42 | 262144 | 0 | 2.28 | -28.2% | 12.78 | +20.5% | fail |
| Random write 64KB | 1.90 | 31174.22 | 7.82 ms | 7.63 | 8.59 | 10.16 | 277.40 | 262144 | 0 | 1.77 | +7.5% | 10.29 | -1.3% | pass |
| Random read 64KB | 0.88 | 14463.92 | 16.38 ms | 16.91 | 20.32 | 21.36 | 29.63 | 262144 | 0 | 1.12 | -21.2% | 19.53 | +9.4% | fail |
| Sequential write 256KB | 2.43 | 9953.83 | 23.24 ms | 24.25 | 43.25 | 67.63 | 123.41 | 65536 | 0 | 2.73 | -11.0% | 36.44 | +85.6% | fail |
| Sequential read 256KB | 1.66 | 6789.18 | 34.04 ms | 33.42 | 64.23 | 74.97 | 82.11 | 65536 | 0 | 3.11 | -46.7% | 26.08 | +187.5% | fail |
| Random write 256KB | 2.28 | 9334.28 | 24.86 ms | 23.99 | 33.42 | 39.58 | 440.07 | 65536 | 0 | 2.51 | -9.2% | 30.28 | +30.7% | degraded |
| Random read 256KB | 1.73 | 7079.62 | 33.70 ms | 34.34 | 41.16 | 43.25 | 75.04 | 65536 | 0 | 2.37 | -27.1% | 34.34 | +26.0% | fail |
| Sequential write 1MB | 2.56 | 2616.42 | 84.96 ms | 76.02 | 208.67 | 278.92 | 553.62 | 16384 | 0 | 3.45 | -25.9% | 191.89 | +45.4% | fail |
| Sequential read 1MB | 1.90 | 1941.23 | 106.03 ms | 112.72 | 187.70 | 202.38 | 299.86 | 16384 | 0 | 2.72 | -30.3% | 108.53 | +86.5% | fail |
| Random write 1MB | 2.49 | 2546.87 | 87.27 ms | 84.41 | 131.60 | 267.39 | 542.26 | 16384 | 0 | 3.09 | -19.5% | 229.64 | +16.4% | degraded |
| Random read 1MB | 1.45 | 1488.51 | 163.87 ms | 168.82 | 187.70 | 193.99 | 300.71 | 16384 | 0 | 2.15 | -32.4% | 135.27 | +43.4% | fail |

## Failures and attribution

### Failure analysis

Failed cases are grouped by root cause: **7** root-cause groups, **11** failed case records (5 new, 6 known). Cases are listed under their group below.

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

#### g-xfstests-rm-cp-cache: 1 failed case (1 known)

- Class: **pre_existing_failure**; layer: **product**; confidence: **high**; issue: **needs_human**
- Root cause: Repeated rm and cp under drop_caches yields EEXIST and data diffs
- Recommendation: track product cache fix and retire the baseline entry
- Suite: **xfstests:generic**

| Case | Baseline | Key error |
| --- | --- | --- |
| generic/795 | known | SCRATCH_MNT/orig2 SCRATCH_MNT/fsv2 differ: char 200705, line 761 |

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
| xfstests:generic | 5 | 5 | 0 |

## Follow-up

### Defects and fixes

Open a product defect for each new failure case, then rerun the lane.

- Related issue: **needs_human**
- Related issue: **2953**

### Risks

- **6** known failures remain in the nightly baseline; they are pre-existing, not new regressions.
- 5 nextest failures are not in the known-failure baseline
- xfstests:generic has 5 accepted baseline failures

### Next actions

Fix the failures and rerun the lane; do not publish a GO decision.

## Publication note

This public report contains only sanitized test outcomes. Private execution evidence remains internal.
