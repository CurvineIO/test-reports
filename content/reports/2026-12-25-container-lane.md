---
title: "Curvine container lane daily test report - 2026-12-25"
linkTitle: "2026-12-25 container-lane"
date: 2026-12-25T00:00:00Z
weight: -20261225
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
| Failures | No failed cases, known or new | 11 failed: 4 new, 7 known | FAIL |
| Build | Scoped build produced a usable dist | completed | PASS |
| Resource cleanup | No leftover processes or mounts | 0 processes / 0 mounts | PASS |
| Failure attribution | Every failed case record is assigned to a root-cause group | 11/11 failed case records attributed; 8 root-cause groups | PASS |
| Performance | Report only; the numbers never block a release | 17 measured rows; 6 degraded, 7 below the baseline threshold | PASS |
| Chaos | Report only; scenario verdicts never block a release | 9 scenarios; 9 passed, 0 failed | PASS |

### Conclusion

The lane failed in the **tests** phase. Review the failed phase before the next release decision.

## Test results

### Module summary

| Module | Profiles | Preflight | Result | Duration | Class | Cleanup |
| --- | --- | --- | --- | --- | --- | --- |
| Chaos | 9 | NOT_RECORDED | PASS | 2m07s | passed | PASSED |
| curvine-ci | 1 | NOT_RECORDED | PASS | 13.4s | passed | PASSED |
| LTP | 8 | PASS | PASS | 55m56s | passed | PASSED |
| nextest | 1 | NOT_RECORDED | FAIL | 3m14s | failed | PASSED |
| Performance | 1 | NOT_RECORDED | PASS | 2m23s | passed | PASSED |
| xfstests | 1 | PASS | FAIL | 1h24m | known_failures | PASSED |

### Suite summary

| Suite | Result | Total | Passed | Failed | Skipped | Known | New | Duration |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| curvine-ci:fmt | PASS | 1 | 1 | 0 | 0 | - | - | 2.5s |
| curvine-ci:clippy | PASS | 1 | 1 | 0 | 0 | - | - | 10.5s |
| curvine-ci:clippy-etcd | PASS | 1 | 1 | 0 | 0 | - | - | 0.3s |
| ltp:posix-cv-smoke | PASS | 53 | 53 | 0 | 0 | - | - | 14.2s |
| ltp:fsx | PASS | 1 | 1 | 0 | 0 | - | - | 29.2s |
| ltp:fs_perms_simple | PASS | 18 | 18 | 0 | 0 | - | - | 0.5s |
| ltp:fs_bind | PASS | 95 | 95 | 0 | 0 | - | - | 16.2s |
| ltp:smoketest | PASS | 12 | 9 | 0 | 3 | - | - | 16.3s |
| ltp:io | PASS | 2 | 2 | 0 | 0 | - | - | 0.6s |
| ltp:fs-jfs | PASS | 29 | 26 | 0 | 3 | - | - | 6m40s |
| nextest:ci-no-ufs | FAIL | 4506 | 4501 | 5 | 0 | 1 | 4 | 3m14s |
| ltp:syscalls-jfs | PASS | 1252 | 1100 | 0 | 152 | 0 | 0 | 47m27s |
| xfstests:generic | FAIL | 162 | 106 | 6 | 50 | 6 | 0 | 1h24m |

### LTP

- Status: **PASS**
- Suites completed: **8**
- Stats: **1304** passed / **0** real failed / **158** skipped / **0** report-consistency errors

| Suite | Status | Passed | Real failed | Skipped | Report errors | Return code |
| --- | --- | --- | --- | --- | --- | --- |
| posix-cv-smoke | PASS | 53 | 0 | 0 | 0 | 0 |
| fsx | PASS | 1 | 0 | 0 | 0 | 0 |
| fs_perms_simple | PASS | 18 | 0 | 0 | 0 | 0 |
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
| master-journal-crash | crash_consistency | PASS | - | YES | 0/16 | PASSED | none | 1m06s |
| master-journal-after-flush-crash | crash_consistency | PASS | - | YES | 0/16 | PASSED | none | 9.2s |
| master-kill-restart | process_kill | PASS | - | YES | 0/12 | PASSED | none | 8.8s |
| master-pause-resume | process_pause | PASS | - | YES | 0/12 | PASSED | none | 0.8s |
| worker-kill-restart | process_kill | PASS | - | YES | 0/12 | PASSED | none | 3.9s |
| worker-fill-cleanup | bounded_disk_fill | PASS | - | YES | 0/14 | PASSED | none | 0.4s |
| fuse-kill-restart | client_process_kill | PASS | - | YES | 0/10 | PASSED | none | 1.0s |

### Performance

> [!NOTE]
> Gate policy: **report only, non-blocking** for the container lane result. Rows are marked for human follow-up.

- Status: **PASS**
- Gate mode: **report_only**
- Conditions: threads **40**, small file count **5000**, duration seconds **138**, mount **client_fuse**, fs type **curvine**
- Baseline: frozen **2026-10-05**; compare only when conditions match.

#### Metadata operations

| Item | Value | Unit | Avg cost | P50 ms | P95 ms | P99 ms | Max ms | Samples | Errors | Baseline value | Value delta | Baseline P99 ms | P99 delta | Status |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Create file | 17538.74 | ops/s | 2.28 ms | 4.09 | 4.09 | 4.09 | 5.65 | 200000 | 0 | 21668.74 | -19.1% | 4.09 | +0.1% | degraded |
| Stat file | 114839.77 | ops/s | 0.35 ms | 0.51 | 0.51 | 0.51 | 2.31 | 200000 | 0 | 63487.48 | +80.9% | 2.05 | -75.1% | pass |
| Open file | 113346.92 | ops/s | 0.35 ms | 0.51 | 0.51 | 0.51 | 0.59 | 200000 | 0 | 63113.20 | +79.6% | 2.05 | -75.1% | pass |
| Rename file | 28670.34 | ops/s | 1.39 ms | 2.05 | 2.05 | 4.09 | 4.33 | 200000 | 0 | 30314.48 | -5.4% | 4.09 | +0.1% | pass |
| Delete file | 32897.29 | ops/s | 1.19 ms | 2.05 | 2.05 | 2.05 | 129.90 | 200000 | 0 | 31231.33 | +5.3% | 4.09 | -50.0% | pass |

#### FIO read and write

| Item | Speed GiB/s | IOPS | Avg cost | P50 ms | P95 ms | P99 ms | Max ms | Samples | Errors | Baseline Speed GiB/s | Speed delta | Baseline P99 ms | P99 delta | Status |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Sequential write 64KB | 1.75 | 28593.37 | 8.57 ms | 8.59 | 11.21 | 13.17 | 35.94 | 262144 | 0 | 1.71 | +2.1% | 10.94 | +20.4% | degraded |
| Sequential read 64KB | 1.70 | 27899.53 | 8.56 ms | 8.98 | 12.78 | 14.48 | 19.88 | 262144 | 0 | 2.28 | -25.3% | 12.78 | +13.3% | fail |
| Random write 64KB | 1.57 | 25655.12 | 9.55 ms | 8.45 | 9.76 | 13.43 | 1373.36 | 262144 | 0 | 1.77 | -11.5% | 10.29 | +30.6% | degraded |
| Random read 64KB | 1.01 | 16486.01 | 14.17 ms | 14.35 | 17.69 | 19.01 | 30.75 | 262144 | 0 | 1.12 | -10.2% | 19.53 | -2.7% | degraded |
| Sequential write 256KB | 2.10 | 8617.49 | 26.98 ms | 26.35 | 52.69 | 64.23 | 118.97 | 65536 | 0 | 2.73 | -22.9% | 36.44 | +76.2% | fail |
| Sequential read 256KB | 2.46 | 10076.26 | 21.39 ms | 22.15 | 31.33 | 32.90 | 68.74 | 65536 | 0 | 3.11 | -20.9% | 26.08 | +26.1% | fail |
| Random write 256KB | 1.88 | 7715.56 | 31.47 ms | 29.23 | 48.50 | 74.97 | 512.83 | 65536 | 0 | 2.51 | -25.0% | 30.28 | +147.6% | fail |
| Random read 256KB | 2.01 | 8223.87 | 28.03 ms | 28.44 | 35.39 | 37.49 | 58.37 | 65536 | 0 | 2.37 | -15.3% | 34.34 | +9.2% | degraded |
| Sequential write 1MB | 2.39 | 2450.13 | 90.85 ms | 80.22 | 225.44 | 274.73 | 672.41 | 16384 | 0 | 3.45 | -30.6% | 191.89 | +43.2% | fail |
| Sequential read 1MB | 2.30 | 2354.36 | 93.24 ms | 93.85 | 141.56 | 154.14 | 240.03 | 16384 | 0 | 2.72 | -15.5% | 108.53 | +42.0% | degraded |
| Random write 1MB | 2.15 | 2204.22 | 109.95 ms | 107.48 | 152.04 | 299.89 | 523.60 | 16384 | 0 | 3.09 | -30.3% | 229.64 | +30.6% | fail |
| Random read 1MB | 1.71 | 1748.37 | 136.60 ms | 139.46 | 162.53 | 168.82 | 273.11 | 16384 | 0 | 2.15 | -20.6% | 135.27 | +24.8% | fail |

## Failures and attribution

### Failure analysis

Failed cases are grouped by root cause: **8** root-cause groups, **11** failed case records (4 new, 7 known). Cases are listed under their group below.

#### g-64f282a4759b: 4 failed cases (4 new)

- Class: **harness_failure**; layer: **harness**; confidence: **high**; issue: **needs_human**
- Root cause: journal_test waits for leader role but not for the applied term
- Recommendation: wait for is_serving before namespace mutation and rerun journal_test
- Suite: **nextest:ci-no-ufs**

| Case | Baseline | Key error |
| --- | --- | --- |
| curvine-server::journal_test::test_apply_snapshot_refuses_empty_over_populated_files | new | Error: NotLeaderMaster |
| curvine-server::journal_test::test_journal_replay_consistency_between_leader_and_follower | new | Error: NotLeaderMaster |
| curvine-server::journal_test::test_master_restart_with_snapshot_recovery | new | Error: NotLeaderMaster |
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
| ltp:fsx | 0 | 0 | 0 |
| ltp:fs_perms_simple | 0 | 0 | 0 |
| ltp:fs_bind | 0 | 0 | 0 |
| ltp:smoketest | 0 | 0 | 0 |
| ltp:io | 0 | 0 | 0 |
| ltp:fs-jfs | 0 | 0 | 0 |
| nextest:ci-no-ufs | 5 | 5 | 0 |
| ltp:syscalls-jfs | 0 | 0 | 0 |
| xfstests:generic | 6 | 6 | 0 |

## Follow-up

### Defects and fixes

Open a product defect for each new failure case, then rerun the lane.

- Related issue: **needs_human**
- Related issue: **2953**

### Risks

- **7** known failures remain in the nightly baseline; they are pre-existing, not new regressions.
- 4 nextest failures are not in the known-failure baseline
- xfstests:generic has 6 accepted baseline failures

### Next actions

Fix the failures and rerun the lane; do not publish a GO decision.

## Publication note

This public report contains only sanitized test outcomes. Private execution evidence remains internal.
