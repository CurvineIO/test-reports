---
title: "Curvine container lane daily test report - 2026-12-27"
linkTitle: "2026-12-27 container-lane"
date: 2026-12-27T00:00:00Z
weight: -20261227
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
| Failures | No failed cases, known or new | 10 failed: 4 new, 6 known | FAIL |
| Build | Scoped build produced a usable dist | completed | PASS |
| Resource cleanup | No leftover processes or mounts | 0 processes / 0 mounts | PASS |
| Failure attribution | Every failed case record is assigned to a root-cause group | 10/10 failed case records attributed; 2 root-cause groups | PASS |
| Performance | Report only; the numbers never block a release | 17 measured rows; 3 degraded, 9 below the baseline threshold | PASS |
| Chaos | Report only; scenario verdicts never block a release | 9 scenarios; 9 passed, 0 failed | PASS |

### Conclusion

The lane failed in the **tests** phase. Review the failed phase before the next release decision.

## Test results

### Module summary

| Module | Profiles | Preflight | Result | Duration | Class | Cleanup |
| --- | --- | --- | --- | --- | --- | --- |
| Chaos | 9 | NOT_RECORDED | PASS | 1m57s | passed | PASSED |
| curvine-ci | 1 | NOT_RECORDED | PASS | 7.9s | passed | PASSED |
| LTP | 8 | PASS | PASS | 55m34s | passed | PASSED |
| nextest | 1 | NOT_RECORDED | FAIL | 4m04s | failed | PASSED |
| Performance | 1 | NOT_RECORDED | PASS | 2m27s | passed | PASSED |
| xfstests | 1 | PASS | FAIL | 1h25m | known_failures | PASSED |

### Suite summary

| Suite | Result | Total | Passed | Failed | Skipped | Known | New | Duration |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| curvine-ci:fmt | PASS | 1 | 1 | 0 | 0 | - | - | 2.6s |
| curvine-ci:clippy | PASS | 1 | 1 | 0 | 0 | - | - | 5.0s |
| curvine-ci:clippy-etcd | PASS | 1 | 1 | 0 | 0 | - | - | 0.3s |
| ltp:posix-cv-smoke | PASS | 53 | 53 | 0 | 0 | - | - | 14.2s |
| ltp:fs_perms_simple | PASS | 18 | 18 | 0 | 0 | - | - | 0.5s |
| ltp:fsx | PASS | 1 | 1 | 0 | 0 | - | - | 29.5s |
| ltp:fs_bind | PASS | 95 | 95 | 0 | 0 | - | - | 16.0s |
| ltp:smoketest | PASS | 12 | 9 | 0 | 3 | - | - | 16.3s |
| ltp:fs-jfs | PASS | 29 | 26 | 0 | 3 | - | - | 6m30s |
| ltp:io | PASS | 2 | 2 | 0 | 0 | - | - | 0.6s |
| nextest:ci-no-ufs | FAIL | 4508 | 4503 | 5 | 0 | 1 | 4 | 4m04s |
| ltp:syscalls-jfs | PASS | 1252 | 1100 | 0 | 152 | 0 | 0 | 47m15s |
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

### Chaos

> [!NOTE]
> Gate policy: **report only, non-blocking** in phase 1. Scenario verdicts are separate evidence and never change the release decision.

- Scenarios recorded: **9** (**9** passed, **0** failed)

| Scenario | Fault class | Status | Reason | Fault hit | Failed checks | Cleanup | Interference | Duration |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| master-rpc-error | code_failpoint | PASS | - | YES | 0/15 | PASSED | none | 0.4s |
| master-rpc-delay | code_failpoint | PASS | - | YES | 0/15 | PASSED | none | 1.2s |
| master-journal-crash | crash_consistency | PASS | - | YES | 0/16 | PASSED | none | 1m06s |
| master-journal-after-flush-crash | crash_consistency | PASS | - | YES | 0/16 | PASSED | none | 6.1s |
| master-kill-restart | process_kill | PASS | - | YES | 0/12 | PASSED | none | 6.1s |
| master-pause-resume | process_pause | PASS | - | YES | 0/12 | PASSED | none | 0.8s |
| worker-kill-restart | process_kill | PASS | - | YES | 0/12 | PASSED | none | 3.9s |
| worker-fill-cleanup | bounded_disk_fill | PASS | - | YES | 0/14 | PASSED | none | 0.4s |
| fuse-kill-restart | client_process_kill | PASS | - | YES | 0/10 | PASSED | none | 1.0s |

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
| Create file | 17746.07 | ops/s | 2.25 ms | 4.09 | 4.09 | 4.09 | 5.24 | 200000 | 0 | 21668.74 | -18.1% | 4.09 | +0.1% | degraded |
| Stat file | 113348.38 | ops/s | 0.35 ms | 0.51 | 0.51 | 0.51 | 2.00 | 200000 | 0 | 63487.48 | +78.5% | 2.05 | -75.1% | pass |
| Open file | 112381.87 | ops/s | 0.36 ms | 0.51 | 0.51 | 0.51 | 2.55 | 200000 | 0 | 63113.20 | +78.1% | 2.05 | -75.1% | pass |
| Rename file | 29332.55 | ops/s | 1.36 ms | 2.05 | 2.05 | 2.05 | 4.63 | 200000 | 0 | 30314.48 | -3.2% | 4.09 | -50.0% | pass |
| Delete file | 33511.69 | ops/s | 1.17 ms | 2.05 | 2.05 | 2.05 | 129.01 | 200000 | 0 | 31231.33 | +7.3% | 4.09 | -50.0% | pass |

#### FIO read and write

| Item | Speed GiB/s | IOPS | Avg cost | P50 ms | P95 ms | P99 ms | Max ms | Samples | Errors | Baseline Speed GiB/s | Speed delta | Baseline P99 ms | P99 delta | Status |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Sequential write 64KB | 1.86 | 30499.59 | 7.97 ms | 7.96 | 10.42 | 12.91 | 32.78 | 262144 | 0 | 1.71 | +8.9% | 10.94 | +18.0% | degraded |
| Sequential read 64KB | 1.53 | 25087.95 | 9.47 ms | 9.63 | 13.43 | 15.27 | 22.57 | 262144 | 0 | 2.28 | -32.8% | 12.78 | +19.5% | fail |
| Random write 64KB | 1.94 | 31863.86 | 7.80 ms | 7.77 | 8.72 | 9.90 | 32.23 | 262144 | 0 | 1.77 | +9.9% | 10.29 | -3.8% | pass |
| Random read 64KB | 0.89 | 14644.92 | 16.38 ms | 16.91 | 19.79 | 20.84 | 27.51 | 262144 | 0 | 1.12 | -20.2% | 19.53 | +6.7% | fail |
| Sequential write 256KB | 2.16 | 8828.78 | 24.59 ms | 22.15 | 60.56 | 74.97 | 125.47 | 65536 | 0 | 2.73 | -21.0% | 36.44 | +105.7% | fail |
| Sequential read 256KB | 1.98 | 8105.88 | 27.45 ms | 31.59 | 36.96 | 39.06 | 66.53 | 65536 | 0 | 3.11 | -36.4% | 26.08 | +49.8% | fail |
| Random write 256KB | 2.19 | 8960.35 | 25.32 ms | 23.72 | 35.39 | 42.21 | 486.77 | 65536 | 0 | 2.51 | -12.8% | 30.28 | +39.4% | degraded |
| Random read 256KB | 1.73 | 7091.87 | 33.96 ms | 34.87 | 41.16 | 43.25 | 64.14 | 65536 | 0 | 2.37 | -26.9% | 34.34 | +26.0% | fail |
| Sequential write 1MB | 2.53 | 2586.68 | 87.41 ms | 81.26 | 198.18 | 295.70 | 652.65 | 16384 | 0 | 3.45 | -26.8% | 191.89 | +54.1% | fail |
| Sequential read 1MB | 1.78 | 1823.48 | 126.99 ms | 147.85 | 162.53 | 170.92 | 265.21 | 16384 | 0 | 2.72 | -34.5% | 108.53 | +57.5% | fail |
| Random write 1MB | 2.16 | 2212.26 | 104.20 ms | 94.90 | 196.08 | 270.53 | 543.06 | 16384 | 0 | 3.09 | -30.1% | 229.64 | +17.8% | fail |
| Random read 1MB | 1.49 | 1527.93 | 160.40 ms | 162.53 | 181.40 | 187.70 | 288.41 | 16384 | 0 | 2.15 | -30.6% | 135.27 | +38.8% | fail |

## Failures and attribution

### Failure analysis

Failed cases are grouped by root cause: **2** root-cause groups, **10** failed case records (4 new, 6 known). Cases are listed under their group below.

#### g-nextest-curvine-server: 5 failed cases (4 new, 1 known)

- Class: **unknown_failure**; layer: **product**; confidence: **low**
- Root cause: curvine-server reports 5 failing tests
- Recommendation: rerun curvine-server and check it against the baseline
- Suite: **nextest:ci-no-ufs**

| Case | Baseline | Key error |
| --- | --- | --- |
| curvine-server::journal_test::test_apply_snapshot_refuses_empty_over_populated_files | new | Error: NotLeaderMaster |
| curvine-server::journal_test::test_journal_replay_consistency_between_leader_and_follower | new | Error: NotLeaderMaster |
| curvine-server::journal_test::test_master_restart_with_snapshot_recovery | new | Error: NotLeaderMaster |
| curvine-server::journal_test::test_ufs_loader_mkdir_recreates_missing_ufs_parent | new | Error: NotLeaderMaster |
| curvine-server::serving_gate_failover_test::abrupt_failover_during_writes_keeps_inode_ids_unique | known | - |

#### g-xfstests-generic: 5 failed cases (5 known)

- Class: **pre_existing_failure**; layer: **product**; confidence: **high**
- Root cause: xfstests:generic reports 5 failing cases listed in the known-failure baseline
- Recommendation: keep the baseline entries until the fix lands
- Suite: **xfstests:generic**

| Case | Baseline | Key error |
| --- | --- | --- |
| generic/035 | known | nlink is 1, should be 0 |
| generic/089 | known | can t lock lock file t_mtab : No such file or directory |
| generic/451 | known | get stale data from buffer read |
| generic/504 | known | lock info not found |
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
| nextest:ci-no-ufs | 5 | 5 | 0 |
| ltp:syscalls-jfs | 0 | 0 | 0 |
| xfstests:generic | 5 | 5 | 0 |

## Follow-up

### Defects and fixes

Open a product defect for each new failure case, then rerun the lane.

### Risks

- **6** known failures remain in the nightly baseline; they are pre-existing, not new regressions.
- 4 nextest failures are not in the known-failure baseline
- xfstests:generic has 5 accepted baseline failures

### Next actions

Fix the failures and rerun the lane; do not publish a GO decision.

## Publication note

This public report contains only sanitized test outcomes. Private execution evidence remains internal.
