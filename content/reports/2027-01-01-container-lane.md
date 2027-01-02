---
title: "Curvine container lane daily test report - 2027-01-01"
linkTitle: "2027-01-01 container-lane"
date: 2027-01-01T00:00:00Z
weight: -20270101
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
| Performance | Report only; the numbers never block a release | 17 measured rows; 6 degraded, 5 below the baseline threshold | PASS |
| Chaos | Report only; scenario verdicts never block a release | 9 scenarios; 9 passed, 0 failed | PASS |

### Conclusion

The lane failed in the **tests** phase. Review the failed phase before the next release decision.

## Test results

### Module summary

| Module | Profiles | Preflight | Result | Duration | Class | Cleanup |
| --- | --- | --- | --- | --- | --- | --- |
| Chaos | 9 | NOT_RECORDED | PASS | 2m10s | passed | PASSED |
| curvine-ci | 1 | NOT_RECORDED | PASS | 7.3s | passed | PASSED |
| LTP | 8 | PASS | PASS | 55m46s | passed | PASSED |
| nextest | 1 | NOT_RECORDED | FAIL | 2m45s | failed | PASSED |
| Performance | 1 | NOT_RECORDED | PASS | 2m18s | passed | PASSED |
| xfstests | 1 | PASS | FAIL | 1h22m | known_failures | PASSED |

### Suite summary

| Suite | Result | Total | Passed | Failed | Skipped | Known | New | Duration |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| curvine-ci:fmt | PASS | 1 | 1 | 0 | 0 | - | - | 2.7s |
| curvine-ci:clippy | PASS | 1 | 1 | 0 | 0 | - | - | 4.3s |
| curvine-ci:clippy-etcd | PASS | 1 | 1 | 0 | 0 | - | - | 0.3s |
| ltp:posix-cv-smoke | PASS | 53 | 53 | 0 | 0 | - | - | 14.2s |
| ltp:fs_perms_simple | PASS | 18 | 18 | 0 | 0 | - | - | 0.5s |
| ltp:fsx | PASS | 1 | 1 | 0 | 0 | - | - | 29.6s |
| ltp:smoketest | PASS | 12 | 9 | 0 | 3 | - | - | 16.4s |
| ltp:fs_bind | PASS | 95 | 95 | 0 | 0 | - | - | 16.2s |
| ltp:fs-jfs | PASS | 29 | 26 | 0 | 3 | - | - | 6m35s |
| ltp:io | PASS | 2 | 2 | 0 | 0 | - | - | 0.6s |
| nextest:ci-no-ufs | FAIL | 4753 | 4748 | 5 | 0 | 1 | 4 | 2m45s |
| ltp:syscalls-jfs | PASS | 1252 | 1100 | 0 | 152 | 0 | 0 | 47m22s |
| xfstests:generic | FAIL | 162 | 107 | 5 | 50 | 5 | 0 | 1h22m |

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

### Chaos

> [!NOTE]
> Gate policy: **report only, non-blocking** in phase 1. Scenario verdicts are separate evidence and never change the release decision.

- Scenarios recorded: **9** (**9** passed, **0** failed)

| Scenario | Fault class | Status | Reason | Fault hit | Failed checks | Cleanup | Interference | Duration |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| master-rpc-error | code_failpoint | PASS | - | YES | 0/15 | PASSED | none | 0.4s |
| master-rpc-delay | code_failpoint | PASS | - | YES | 0/15 | PASSED | none | 1.2s |
| master-journal-crash | crash_consistency | PASS | - | YES | 0/16 | PASSED | none | 1m07s |
| master-journal-after-flush-crash | crash_consistency | PASS | - | YES | 0/16 | PASSED | none | 9.4s |
| master-kill-restart | process_kill | PASS | - | YES | 0/12 | PASSED | none | 9.2s |
| master-pause-resume | process_pause | PASS | - | YES | 0/12 | PASSED | none | 0.8s |
| worker-kill-restart | process_kill | PASS | - | YES | 0/12 | PASSED | none | 3.9s |
| worker-fill-cleanup | bounded_disk_fill | PASS | - | YES | 0/14 | PASSED | none | 0.6s |
| fuse-kill-restart | client_process_kill | PASS | - | YES | 0/10 | PASSED | none | 1.0s |

### Performance

> [!NOTE]
> Gate policy: **report only, non-blocking** for the container lane result. Rows are marked for human follow-up.

- Status: **PASS**
- Gate mode: **report_only**
- Conditions: threads **40**, small file count **5000**, duration seconds **133**, mount **client_fuse**, fs type **curvine**
- Baseline: frozen **2026-10-05**; compare only when conditions match.

#### Metadata operations

| Item | Value | Unit | Avg cost | P50 ms | P95 ms | P99 ms | Max ms | Samples | Errors | Baseline value | Value delta | Baseline P99 ms | P99 delta | Status |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Create file | 18262.50 | ops/s | 2.19 ms | 4.09 | 4.09 | 4.09 | 5.31 | 200000 | 0 | 21668.74 | -15.7% | 4.09 | +0.1% | degraded |
| Stat file | 115048.40 | ops/s | 0.35 ms | 0.51 | 0.51 | 0.51 | 0.76 | 200000 | 0 | 63487.48 | +81.2% | 2.05 | -75.1% | pass |
| Open file | 113364.89 | ops/s | 0.35 ms | 0.51 | 0.51 | 0.51 | 2.38 | 200000 | 0 | 63113.20 | +79.6% | 2.05 | -75.1% | pass |
| Rename file | 29155.56 | ops/s | 1.37 ms | 2.05 | 2.05 | 4.09 | 4.92 | 200000 | 0 | 30314.48 | -3.8% | 4.09 | +0.1% | pass |
| Delete file | 32561.09 | ops/s | 1.20 ms | 2.05 | 2.05 | 2.05 | 124.67 | 200000 | 0 | 31231.33 | +4.3% | 4.09 | -50.0% | pass |

#### FIO read and write

| Item | Speed GiB/s | IOPS | Avg cost | P50 ms | P95 ms | P99 ms | Max ms | Samples | Errors | Baseline Speed GiB/s | Speed delta | Baseline P99 ms | P99 delta | Status |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Sequential write 64KB | 1.93 | 31564.60 | 7.82 ms | 7.83 | 10.03 | 11.21 | 33.12 | 262144 | 0 | 1.71 | +12.7% | 10.94 | +2.4% | pass |
| Sequential read 64KB | 1.84 | 30103.81 | 7.69 ms | 8.03 | 11.86 | 13.43 | 18.82 | 262144 | 0 | 2.28 | -19.4% | 12.78 | +5.1% | degraded |
| Random write 64KB | 1.87 | 30624.30 | 8.05 ms | 7.70 | 8.72 | 10.81 | 446.55 | 262144 | 0 | 1.77 | +5.6% | 10.29 | +5.1% | pass |
| Random read 64KB | 0.99 | 16176.74 | 14.49 ms | 14.75 | 18.22 | 19.27 | 25.71 | 262144 | 0 | 1.12 | -11.8% | 19.53 | -1.3% | degraded |
| Sequential write 256KB | 2.43 | 9958.36 | 22.47 ms | 23.46 | 46.92 | 62.13 | 101.73 | 65536 | 0 | 2.73 | -10.9% | 36.44 | +70.5% | fail |
| Sequential read 256KB | 2.10 | 8594.89 | 25.83 ms | 29.23 | 37.49 | 39.58 | 73.05 | 65536 | 0 | 3.11 | -32.5% | 26.08 | +51.8% | fail |
| Random write 256KB | 2.30 | 9413.39 | 24.92 ms | 25.30 | 33.42 | 36.96 | 56.48 | 65536 | 0 | 2.51 | -8.4% | 30.28 | +22.1% | degraded |
| Random read 256KB | 1.93 | 7894.00 | 29.63 ms | 30.02 | 36.96 | 39.06 | 83.33 | 65536 | 0 | 2.37 | -18.7% | 34.34 | +13.7% | degraded |
| Sequential write 1MB | 2.62 | 2679.75 | 84.03 ms | 86.51 | 196.08 | 238.03 | 459.18 | 16384 | 0 | 3.45 | -24.1% | 191.89 | +24.0% | fail |
| Sequential read 1MB | 2.07 | 2118.16 | 105.46 ms | 120.06 | 149.95 | 154.14 | 249.94 | 16384 | 0 | 2.72 | -24.0% | 108.53 | +42.0% | fail |
| Random write 1MB | 2.27 | 2325.62 | 101.28 ms | 99.09 | 156.24 | 248.51 | 524.78 | 16384 | 0 | 3.09 | -26.5% | 229.64 | +8.2% | fail |
| Random read 1MB | 1.72 | 1765.90 | 135.66 ms | 137.36 | 160.43 | 166.72 | 260.46 | 16384 | 0 | 2.15 | -19.8% | 135.27 | +23.3% | degraded |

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
| ltp:smoketest | 0 | 0 | 0 |
| ltp:fs_bind | 0 | 0 | 0 |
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
