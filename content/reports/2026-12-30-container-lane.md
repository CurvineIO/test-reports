---
title: "Curvine container lane daily test report - 2026-12-30"
linkTitle: "2026-12-30 container-lane"
date: 2026-12-30T00:00:00Z
weight: -20261230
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
| Chaos | 9 | NOT_RECORDED | PASS | 2m01s | passed | PASSED |
| curvine-ci | 1 | NOT_RECORDED | PASS | 13.2s | passed | PASSED |
| LTP | 8 | PASS | PASS | 55m55s | passed | PASSED |
| nextest | 1 | NOT_RECORDED | FAIL | 3m06s | failed | PASSED |
| Performance | 1 | NOT_RECORDED | PASS | 2m22s | passed | PASSED |
| xfstests | 1 | PASS | FAIL | 1h25m | known_failures | PASSED |

### Suite summary

| Suite | Result | Total | Passed | Failed | Skipped | Known | New | Duration |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| curvine-ci:fmt | PASS | 1 | 1 | 0 | 0 | - | - | 2.7s |
| curvine-ci:clippy | PASS | 1 | 1 | 0 | 0 | - | - | 10.2s |
| curvine-ci:clippy-etcd | PASS | 1 | 1 | 0 | 0 | - | - | 0.3s |
| ltp:posix-cv-smoke | PASS | 53 | 53 | 0 | 0 | - | - | 14.2s |
| ltp:fsx | PASS | 1 | 1 | 0 | 0 | - | - | 29.1s |
| ltp:fs_perms_simple | PASS | 18 | 18 | 0 | 0 | - | - | 0.5s |
| ltp:fs_bind | PASS | 95 | 95 | 0 | 0 | - | - | 16.2s |
| ltp:smoketest | PASS | 12 | 9 | 0 | 3 | - | - | 16.1s |
| ltp:fs-jfs | PASS | 29 | 26 | 0 | 3 | - | - | 6m33s |
| ltp:io | PASS | 2 | 2 | 0 | 0 | - | - | 0.6s |
| nextest:ci-no-ufs | FAIL | 4712 | 4707 | 5 | 0 | 1 | 4 | 3m06s |
| ltp:syscalls-jfs | PASS | 1252 | 1100 | 0 | 152 | 0 | 0 | 47m28s |
| xfstests:generic | FAIL | 162 | 107 | 5 | 50 | 5 | 0 | 1h25m |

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
| master-journal-crash | crash_consistency | PASS | - | YES | 0/16 | PASSED | none | 1m09s |
| master-journal-after-flush-crash | crash_consistency | PASS | - | YES | 0/16 | PASSED | none | 6.1s |
| master-kill-restart | process_kill | PASS | - | YES | 0/12 | PASSED | none | 5.6s |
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
| Create file | 17327.84 | ops/s | 2.30 ms | 4.09 | 4.09 | 4.09 | 6.20 | 200000 | 0 | 21668.74 | -20.0% | 4.09 | +0.1% | fail |
| Stat file | 113241.45 | ops/s | 0.35 ms | 0.51 | 0.51 | 0.51 | 2.02 | 200000 | 0 | 63487.48 | +78.4% | 2.05 | -75.1% | pass |
| Open file | 111986.66 | ops/s | 0.36 ms | 0.51 | 0.51 | 0.51 | 2.37 | 200000 | 0 | 63113.20 | +77.4% | 2.05 | -75.1% | pass |
| Rename file | 29096.39 | ops/s | 1.37 ms | 2.05 | 2.05 | 2.05 | 3.93 | 200000 | 0 | 30314.48 | -4.0% | 4.09 | -50.0% | pass |
| Delete file | 32987.72 | ops/s | 1.19 ms | 2.05 | 2.05 | 2.05 | 126.34 | 200000 | 0 | 31231.33 | +5.6% | 4.09 | -50.0% | pass |

#### FIO read and write

| Item | Speed GiB/s | IOPS | Avg cost | P50 ms | P95 ms | P99 ms | Max ms | Samples | Errors | Baseline Speed GiB/s | Speed delta | Baseline P99 ms | P99 delta | Status |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Sequential write 64KB | 1.78 | 29195.23 | 8.40 ms | 8.36 | 11.08 | 12.65 | 30.84 | 262144 | 0 | 1.71 | +4.2% | 10.94 | +15.6% | degraded |
| Sequential read 64KB | 1.82 | 29748.52 | 7.78 ms | 8.16 | 12.12 | 13.83 | 21.73 | 262144 | 0 | 2.28 | -20.4% | 12.78 | +8.2% | fail |
| Random write 64KB | 1.80 | 29451.07 | 8.31 ms | 8.16 | 9.24 | 11.60 | 238.41 | 262144 | 0 | 1.77 | +1.6% | 10.29 | +12.7% | pass |
| Random read 64KB | 1.00 | 16453.93 | 14.12 ms | 14.35 | 17.96 | 19.27 | 24.81 | 262144 | 0 | 1.12 | -10.3% | 19.53 | -1.3% | degraded |
| Sequential write 256KB | 2.13 | 8709.10 | 26.62 ms | 24.51 | 53.74 | 62.13 | 114.29 | 65536 | 0 | 2.73 | -22.1% | 36.44 | +70.5% | fail |
| Sequential read 256KB | 2.20 | 9010.86 | 24.82 ms | 28.18 | 36.96 | 38.54 | 61.95 | 65536 | 0 | 3.11 | -29.3% | 26.08 | +47.8% | fail |
| Random write 256KB | 2.03 | 8323.09 | 28.87 ms | 27.66 | 38.01 | 65.80 | 481.43 | 65536 | 0 | 2.51 | -19.0% | 30.28 | +117.3% | fail |
| Random read 256KB | 1.99 | 8163.43 | 29.32 ms | 29.75 | 35.91 | 38.01 | 78.16 | 65536 | 0 | 2.37 | -15.9% | 34.34 | +10.7% | degraded |
| Sequential write 1MB | 2.43 | 2492.62 | 89.79 ms | 77.07 | 256.90 | 304.09 | 777.58 | 16384 | 0 | 3.45 | -29.4% | 191.89 | +58.5% | fail |
| Sequential read 1MB | 2.13 | 2185.70 | 102.70 ms | 119.01 | 147.85 | 154.14 | 256.65 | 16384 | 0 | 2.72 | -21.5% | 108.53 | +42.0% | fail |
| Random write 1MB | 1.79 | 1830.21 | 129.42 ms | 111.67 | 283.12 | 429.92 | 585.79 | 16384 | 0 | 3.09 | -42.2% | 229.64 | +87.2% | fail |
| Random read 1MB | 1.68 | 1716.32 | 139.89 ms | 141.56 | 164.63 | 173.02 | 232.98 | 16384 | 0 | 2.15 | -22.0% | 135.27 | +27.9% | fail |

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
| generic/795 | known | SCRATCH_MNT/orig0 SCRATCH_MNT/fsv0 differ: char 1, line 1 |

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
