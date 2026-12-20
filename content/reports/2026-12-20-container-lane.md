---
title: "Curvine container lane daily test report - 2026-12-20"
linkTitle: "2026-12-20 container-lane"
date: 2026-12-20T00:00:00Z
weight: -20261220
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
| Performance | Report only; the numbers never block a release | 17 measured rows; 5 degraded, 7 below the baseline threshold | PASS |

### Conclusion

The lane failed in the **tests** phase. Review the failed phase before the next release decision.

## Test results

### Module summary

| Module | Profiles | Preflight | Result | Duration | Class | Cleanup |
| --- | --- | --- | --- | --- | --- | --- |
| curvine-ci | 1 | NOT_RECORDED | PASS | 7.1s | passed | PASSED |
| LTP | 8 | PASS | PASS | 55m05s | passed | PASSED |
| nextest | 1 | NOT_RECORDED | FAIL | 2m44s | failed | PASSED |
| Performance | 1 | NOT_RECORDED | PASS | 2m28s | passed | PASSED |
| xfstests | 1 | PASS | FAIL | 1h25m | known_failures | PASSED |

### Suite summary

| Suite | Result | Total | Passed | Failed | Skipped | Known | New | Duration |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| curvine-ci:fmt | PASS | 1 | 1 | 0 | 0 | - | - | 2.5s |
| curvine-ci:clippy | PASS | 1 | 1 | 0 | 0 | - | - | 4.2s |
| curvine-ci:clippy-etcd | PASS | 1 | 1 | 0 | 0 | - | - | 0.3s |
| ltp:posix-cv-smoke | PASS | 53 | 53 | 0 | 0 | - | - | 14.2s |
| ltp:fs_perms_simple | PASS | 18 | 18 | 0 | 0 | - | - | 0.5s |
| ltp:fsx | PASS | 1 | 1 | 0 | 0 | - | - | 29.3s |
| ltp:fs_bind | PASS | 95 | 95 | 0 | 0 | - | - | 16.1s |
| ltp:smoketest | PASS | 12 | 9 | 0 | 3 | - | - | 16.2s |
| ltp:fs-jfs | PASS | 29 | 26 | 0 | 3 | - | - | 6m20s |
| ltp:io | PASS | 2 | 2 | 0 | 0 | - | - | 0.6s |
| nextest:ci-no-ufs | FAIL | 4326 | 4320 | 6 | 0 | 1 | 5 | 2m44s |
| ltp:syscalls-jfs | PASS | 1252 | 1100 | 0 | 152 | 0 | 0 | 47m22s |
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
| fs_bind | PASS | 95 | 0 | 0 | 0 | 0 |
| smoketest | PASS | 9 | 0 | 3 | 0 | 0 |
| fs-jfs | PASS | 26 | 0 | 3 | 0 | 0 |
| io | PASS | 2 | 0 | 0 | 0 | 0 |
| syscalls-jfs | PASS | 1100 | 0 | 152 | 0 | 1 |

### Performance

> [!NOTE]
> Gate policy: **report only, non-blocking** for the container lane result. Rows are marked for human follow-up.

- Status: **PASS**
- Gate mode: **report_only**
- Conditions: threads **40**, small file count **5000**, duration seconds **142**, mount **client_fuse**, fs type **curvine**
- Baseline: frozen **2026-10-05**; compare only when conditions match.

#### Metadata operations

| Item | Value | Unit | Avg cost | P50 ms | P95 ms | P99 ms | Max ms | Samples | Errors | Baseline value | Value delta | Baseline P99 ms | P99 delta | Status |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Create file | 13850.58 | ops/s | 2.88 ms | 4.09 | 4.09 | 4.09 | 6.43 | 200000 | 0 | 21668.74 | -36.1% | 4.09 | +0.1% | fail |
| Stat file | 114715.75 | ops/s | 0.35 ms | 0.51 | 0.51 | 0.51 | 1.45 | 200000 | 0 | 63487.48 | +80.7% | 2.05 | -75.1% | pass |
| Open file | 113027.50 | ops/s | 0.35 ms | 0.51 | 0.51 | 0.51 | 1.69 | 200000 | 0 | 63113.20 | +79.1% | 2.05 | -75.1% | pass |
| Rename file | 26217.29 | ops/s | 1.52 ms | 2.05 | 2.05 | 4.00 | 4.00 | 200000 | 0 | 30314.48 | -13.5% | 4.09 | -2.3% | degraded |
| Delete file | 29524.62 | ops/s | 1.32 ms | 2.05 | 2.05 | 2.05 | 177.75 | 200000 | 0 | 31231.33 | -5.5% | 4.09 | -50.0% | pass |

#### FIO read and write

| Item | Speed GiB/s | IOPS | Avg cost | P50 ms | P95 ms | P99 ms | Max ms | Samples | Errors | Baseline Speed GiB/s | Speed delta | Baseline P99 ms | P99 delta | Status |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Sequential write 64KB | 1.84 | 30121.11 | 8.13 ms | 8.16 | 10.29 | 11.99 | 20.02 | 262144 | 0 | 1.71 | +7.5% | 10.94 | +9.6% | pass |
| Sequential read 64KB | 1.76 | 28822.87 | 8.06 ms | 8.45 | 12.52 | 14.35 | 21.32 | 262144 | 0 | 2.28 | -22.8% | 12.78 | +12.3% | fail |
| Random write 64KB | 1.85 | 30281.16 | 8.09 ms | 7.90 | 8.98 | 10.94 | 276.10 | 262144 | 0 | 1.77 | +4.4% | 10.29 | +6.4% | pass |
| Random read 64KB | 0.99 | 16264.05 | 14.29 ms | 14.48 | 18.22 | 19.27 | 26.90 | 262144 | 0 | 1.12 | -11.4% | 19.53 | -1.3% | degraded |
| Sequential write 256KB | 2.20 | 8999.73 | 25.43 ms | 22.41 | 59.51 | 89.65 | 114.70 | 65536 | 0 | 2.73 | -19.5% | 36.44 | +146.0% | fail |
| Sequential read 256KB | 1.92 | 7873.14 | 28.43 ms | 32.11 | 42.73 | 47.97 | 63.87 | 65536 | 0 | 3.11 | -38.2% | 26.08 | +83.9% | fail |
| Random write 256KB | 2.14 | 8750.97 | 27.03 ms | 26.08 | 35.39 | 39.58 | 479.76 | 65536 | 0 | 2.51 | -14.9% | 30.28 | +30.7% | degraded |
| Random read 256KB | 1.95 | 7994.14 | 28.98 ms | 29.75 | 36.44 | 38.54 | 56.83 | 65536 | 0 | 2.37 | -17.6% | 34.34 | +12.2% | degraded |
| Sequential write 1MB | 2.79 | 2856.84 | 78.69 ms | 81.26 | 173.02 | 233.83 | 356.85 | 16384 | 0 | 3.45 | -19.1% | 191.89 | +21.9% | degraded |
| Sequential read 1MB | 1.64 | 1676.97 | 143.25 ms | 156.24 | 170.92 | 179.31 | 289.93 | 16384 | 0 | 2.72 | -39.8% | 108.53 | +65.2% | fail |
| Random write 1MB | 2.36 | 2420.09 | 96.53 ms | 94.90 | 137.36 | 246.42 | 552.91 | 16384 | 0 | 3.09 | -23.5% | 229.64 | +7.3% | fail |
| Random read 1MB | 1.66 | 1704.71 | 141.54 ms | 143.65 | 166.72 | 173.02 | 257.93 | 16384 | 0 | 2.15 | -22.6% | 135.27 | +27.9% | fail |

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
| ltp:fs_bind | 0 | 0 | 0 |
| ltp:smoketest | 0 | 0 | 0 |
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
