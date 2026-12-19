---
title: "Curvine container lane daily test report - 2026-12-19"
linkTitle: "2026-12-19 container-lane"
date: 2026-12-19T00:00:00Z
weight: -20261219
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
| Performance | Report only; the numbers never block a release | 17 measured rows; 4 degraded, 8 below the baseline threshold | PASS |

### Conclusion

The lane failed in the **tests** phase. Review the failed phase before the next release decision.

## Test results

### Module summary

| Module | Profiles | Preflight | Result | Duration | Class | Cleanup |
| --- | --- | --- | --- | --- | --- | --- |
| curvine-ci | 1 | NOT_RECORDED | PASS | 7.1s | passed | PASSED |
| LTP | 8 | PASS | PASS | 54m51s | passed | PASSED |
| nextest | 1 | NOT_RECORDED | FAIL | 2m43s | failed | PASSED |
| Performance | 1 | NOT_RECORDED | PASS | 2m27s | passed | PASSED |
| xfstests | 1 | PASS | FAIL | 1h27m | known_failures | PASSED |

### Suite summary

| Suite | Result | Total | Passed | Failed | Skipped | Known | New | Duration |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| curvine-ci:fmt | PASS | 1 | 1 | 0 | 0 | - | - | 2.6s |
| curvine-ci:clippy | PASS | 1 | 1 | 0 | 0 | - | - | 4.2s |
| curvine-ci:clippy-etcd | PASS | 1 | 1 | 0 | 0 | - | - | 0.3s |
| ltp:posix-cv-smoke | PASS | 53 | 53 | 0 | 0 | - | - | 14.3s |
| ltp:fs_perms_simple | PASS | 18 | 18 | 0 | 0 | - | - | 0.5s |
| ltp:fsx | PASS | 1 | 1 | 0 | 0 | - | - | 29.2s |
| ltp:smoketest | PASS | 12 | 9 | 0 | 3 | - | - | 16.0s |
| ltp:fs_bind | PASS | 95 | 95 | 0 | 0 | - | - | 16.1s |
| ltp:io | PASS | 2 | 2 | 0 | 0 | - | - | 0.6s |
| ltp:fs-jfs | PASS | 29 | 26 | 0 | 3 | - | - | 6m13s |
| nextest:ci-no-ufs | FAIL | 4326 | 4320 | 6 | 0 | 1 | 5 | 2m43s |
| ltp:syscalls-jfs | PASS | 1252 | 1100 | 0 | 152 | 0 | 0 | 47m15s |
| xfstests:generic | FAIL | 162 | 107 | 5 | 50 | 5 | 0 | 1h27m |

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
| io | PASS | 2 | 0 | 0 | 0 | 0 |
| fs-jfs | PASS | 26 | 0 | 3 | 0 | 0 |
| syscalls-jfs | PASS | 1100 | 0 | 152 | 0 | 1 |

### Performance

> [!NOTE]
> Gate policy: **report only, non-blocking** for the container lane result. Rows are marked for human follow-up.

- Status: **PASS**
- Gate mode: **report_only**
- Conditions: threads **40**, small file count **5000**, duration seconds **143**, mount **client_fuse**, fs type **curvine**
- Baseline: frozen **2026-10-05**; compare only when conditions match.

#### Metadata operations

| Item | Value | Unit | Avg cost | P50 ms | P95 ms | P99 ms | Max ms | Samples | Errors | Baseline value | Value delta | Baseline P99 ms | P99 delta | Status |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Create file | 13533.93 | ops/s | 2.95 ms | 4.09 | 4.09 | 4.09 | 6.29 | 200000 | 0 | 21668.74 | -37.5% | 4.09 | +0.1% | fail |
| Stat file | 115764.68 | ops/s | 0.34 ms | 0.51 | 0.51 | 0.51 | 0.87 | 200000 | 0 | 63487.48 | +82.3% | 2.05 | -75.1% | pass |
| Open file | 113765.05 | ops/s | 0.35 ms | 0.51 | 0.51 | 0.51 | 1.11 | 200000 | 0 | 63113.20 | +80.3% | 2.05 | -75.1% | pass |
| Rename file | 26148.76 | ops/s | 1.53 ms | 2.05 | 2.05 | 4.09 | 4.32 | 200000 | 0 | 30314.48 | -13.7% | 4.09 | +0.1% | degraded |
| Delete file | 30254.80 | ops/s | 1.29 ms | 2.05 | 2.05 | 2.05 | 180.09 | 200000 | 0 | 31231.33 | -3.1% | 4.09 | -50.0% | pass |

#### FIO read and write

| Item | Speed GiB/s | IOPS | Avg cost | P50 ms | P95 ms | P99 ms | Max ms | Samples | Errors | Baseline Speed GiB/s | Speed delta | Baseline P99 ms | P99 delta | Status |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Sequential write 64KB | 1.86 | 30442.92 | 7.98 ms | 8.03 | 10.16 | 11.73 | 18.15 | 262144 | 0 | 1.71 | +8.7% | 10.94 | +7.2% | pass |
| Sequential read 64KB | 1.90 | 31185.34 | 7.34 ms | 7.70 | 11.47 | 13.17 | 19.62 | 262144 | 0 | 2.28 | -16.5% | 12.78 | +3.1% | degraded |
| Random write 64KB | 1.87 | 30585.00 | 8.04 ms | 7.83 | 8.85 | 10.03 | 348.90 | 262144 | 0 | 1.77 | +5.5% | 10.29 | -2.6% | pass |
| Random read 64KB | 0.94 | 15372.31 | 15.37 ms | 15.66 | 19.27 | 20.32 | 28.52 | 262144 | 0 | 1.12 | -16.2% | 19.53 | +4.0% | degraded |
| Sequential write 256KB | 2.20 | 8999.73 | 25.16 ms | 25.03 | 45.35 | 61.60 | 88.34 | 65536 | 0 | 2.73 | -19.5% | 36.44 | +69.1% | fail |
| Sequential read 256KB | 1.87 | 7651.61 | 30.30 ms | 34.87 | 40.63 | 43.25 | 73.81 | 65536 | 0 | 3.11 | -39.9% | 26.08 | +65.9% | fail |
| Random write 256KB | 2.18 | 8943.23 | 26.47 ms | 25.82 | 33.82 | 38.01 | 458.82 | 65536 | 0 | 2.51 | -13.0% | 30.28 | +25.5% | degraded |
| Random read 256KB | 1.84 | 7550.23 | 31.35 ms | 32.11 | 38.54 | 41.16 | 56.87 | 65536 | 0 | 2.37 | -22.2% | 34.34 | +19.9% | fail |
| Sequential write 1MB | 2.63 | 2695.62 | 81.97 ms | 76.02 | 196.08 | 270.53 | 613.20 | 16384 | 0 | 3.45 | -23.7% | 191.89 | +41.0% | fail |
| Sequential read 1MB | 1.91 | 1954.90 | 119.20 ms | 135.27 | 175.11 | 198.18 | 226.22 | 16384 | 0 | 2.72 | -29.8% | 108.53 | +82.6% | fail |
| Random write 1MB | 2.41 | 2465.98 | 95.71 ms | 94.90 | 133.69 | 250.61 | 527.76 | 16384 | 0 | 3.09 | -22.1% | 229.64 | +9.1% | fail |
| Random read 1MB | 1.59 | 1624.11 | 148.80 ms | 152.04 | 175.11 | 183.50 | 303.57 | 16384 | 0 | 2.15 | -26.2% | 135.27 | +35.7% | fail |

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
| generic/795 | known | output mismatch |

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
| ltp:io | 0 | 0 | 0 |
| ltp:fs-jfs | 0 | 0 | 0 |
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
