---
title: "Curvine container lane daily test report - 2026-12-31"
linkTitle: "2026-12-31 container-lane"
date: 2026-12-31T00:00:00Z
weight: -20261231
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
| Performance | Report only; the numbers never block a release | 17 measured rows; 4 degraded, 7 below the baseline threshold | PASS |
| Chaos | Report only; scenario verdicts never block a release | 9 scenarios; 9 passed, 0 failed | PASS |

### Conclusion

The lane failed in the **tests** phase. Review the failed phase before the next release decision.

## Test results

### Module summary

| Module | Profiles | Preflight | Result | Duration | Class | Cleanup |
| --- | --- | --- | --- | --- | --- | --- |
| Chaos | 9 | NOT_RECORDED | PASS | 2m02s | passed | PASSED |
| curvine-ci | 1 | NOT_RECORDED | PASS | 43.0s | passed | PASSED |
| LTP | 8 | PASS | PASS | 56m10s | passed | PASSED |
| nextest | 1 | NOT_RECORDED | FAIL | 3m50s | failed | PASSED |
| Performance | 1 | NOT_RECORDED | PASS | 2m26s | passed | PASSED |
| xfstests | 1 | PASS | FAIL | 1h24m | known_failures | PASSED |

### Suite summary

| Suite | Result | Total | Passed | Failed | Skipped | Known | New | Duration |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| curvine-ci:fmt | PASS | 1 | 1 | 0 | 0 | - | - | 2.6s |
| curvine-ci:clippy | PASS | 1 | 1 | 0 | 0 | - | - | 31.5s |
| curvine-ci:clippy-etcd | PASS | 1 | 1 | 0 | 0 | - | - | 9.0s |
| ltp:posix-cv-smoke | PASS | 53 | 53 | 0 | 0 | - | - | 14.2s |
| ltp:fsx | PASS | 1 | 1 | 0 | 0 | - | - | 29.5s |
| ltp:fs_perms_simple | PASS | 18 | 18 | 0 | 0 | - | - | 0.5s |
| ltp:fs_bind | PASS | 95 | 95 | 0 | 0 | - | - | 16.0s |
| ltp:smoketest | PASS | 12 | 9 | 0 | 3 | - | - | 16.6s |
| ltp:fs-jfs | PASS | 29 | 26 | 0 | 3 | - | - | 6m34s |
| ltp:io | PASS | 2 | 2 | 0 | 0 | - | - | 0.6s |
| nextest:ci-no-ufs | FAIL | 4753 | 4748 | 5 | 0 | 1 | 4 | 3m50s |
| ltp:syscalls-jfs | PASS | 1252 | 1100 | 0 | 152 | 0 | 0 | 47m42s |
| xfstests:generic | FAIL | 162 | 107 | 5 | 50 | 5 | 0 | 1h24m |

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
| master-journal-crash | crash_consistency | PASS | - | YES | 0/16 | PASSED | none | 1m06s |
| master-journal-after-flush-crash | crash_consistency | PASS | - | YES | 0/16 | PASSED | none | 6.1s |
| master-kill-restart | process_kill | PASS | - | YES | 0/12 | PASSED | none | 8.6s |
| master-pause-resume | process_pause | PASS | - | YES | 0/12 | PASSED | none | 0.8s |
| worker-kill-restart | process_kill | PASS | - | YES | 0/12 | PASSED | none | 3.9s |
| worker-fill-cleanup | bounded_disk_fill | PASS | - | YES | 0/14 | PASSED | none | 0.4s |
| fuse-kill-restart | client_process_kill | PASS | - | YES | 0/10 | PASSED | none | 1.0s |

### Performance

> [!NOTE]
> Gate policy: **report only, non-blocking** for the container lane result. Rows are marked for human follow-up.

- Status: **PASS**
- Gate mode: **report_only**
- Conditions: threads **40**, small file count **5000**, duration seconds **141**, mount **client_fuse**, fs type **curvine**
- Baseline: frozen **2026-10-05**; compare only when conditions match.

#### Metadata operations

| Item | Value | Unit | Avg cost | P50 ms | P95 ms | P99 ms | Max ms | Samples | Errors | Baseline value | Value delta | Baseline P99 ms | P99 delta | Status |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Create file | 17904.20 | ops/s | 2.23 ms | 4.09 | 4.09 | 4.09 | 5.23 | 200000 | 0 | 21668.74 | -17.4% | 4.09 | +0.1% | degraded |
| Stat file | 114075.21 | ops/s | 0.35 ms | 0.51 | 0.51 | 0.51 | 0.62 | 200000 | 0 | 63487.48 | +79.7% | 2.05 | -75.1% | pass |
| Open file | 111877.03 | ops/s | 0.36 ms | 0.51 | 0.51 | 0.51 | 1.07 | 200000 | 0 | 63113.20 | +77.3% | 2.05 | -75.1% | pass |
| Rename file | 29739.52 | ops/s | 1.34 ms | 2.05 | 2.05 | 2.05 | 3.80 | 200000 | 0 | 30314.48 | -1.9% | 4.09 | -50.0% | pass |
| Delete file | 33212.20 | ops/s | 1.18 ms | 2.05 | 2.05 | 2.05 | 127.25 | 200000 | 0 | 31231.33 | +6.3% | 4.09 | -50.0% | pass |

#### FIO read and write

| Item | Speed GiB/s | IOPS | Avg cost | P50 ms | P95 ms | P99 ms | Max ms | Samples | Errors | Baseline Speed GiB/s | Speed delta | Baseline P99 ms | P99 delta | Status |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Sequential write 64KB | 1.87 | 30560.04 | 7.88 ms | 7.96 | 10.29 | 12.52 | 19.91 | 262144 | 0 | 1.71 | +9.1% | 10.94 | +14.4% | pass |
| Sequential read 64KB | 1.62 | 26540.85 | 8.94 ms | 9.11 | 13.57 | 16.45 | 25.78 | 262144 | 0 | 2.28 | -29.0% | 12.78 | +28.7% | fail |
| Random write 64KB | 1.82 | 29812.81 | 8.13 ms | 7.77 | 8.85 | 10.42 | 506.67 | 262144 | 0 | 1.77 | +2.8% | 10.29 | +1.3% | pass |
| Random read 64KB | 0.93 | 15290.71 | 15.64 ms | 15.93 | 19.01 | 20.05 | 27.38 | 262144 | 0 | 1.12 | -16.7% | 19.53 | +2.7% | degraded |
| Sequential write 256KB | 2.29 | 9364.96 | 24.73 ms | 23.99 | 46.92 | 58.98 | 96.95 | 65536 | 0 | 2.73 | -16.3% | 36.44 | +61.9% | fail |
| Sequential read 256KB | 1.71 | 6995.73 | 34.48 ms | 36.44 | 49.55 | 55.84 | 67.35 | 65536 | 0 | 3.11 | -45.1% | 26.08 | +114.1% | fail |
| Random write 256KB | 2.16 | 8837.11 | 25.76 ms | 24.51 | 35.39 | 40.63 | 599.80 | 65536 | 0 | 2.51 | -14.0% | 30.28 | +34.2% | degraded |
| Random read 256KB | 1.85 | 7576.42 | 31.21 ms | 31.59 | 38.54 | 40.11 | 54.82 | 65536 | 0 | 2.37 | -22.0% | 34.34 | +16.8% | fail |
| Sequential write 1MB | 2.51 | 2565.21 | 87.61 ms | 79.17 | 208.67 | 295.70 | 461.14 | 16384 | 0 | 3.45 | -27.4% | 191.89 | +54.1% | fail |
| Sequential read 1MB | 2.29 | 2340.57 | 94.47 ms | 94.90 | 139.46 | 145.75 | 262.58 | 16384 | 0 | 2.72 | -16.0% | 108.53 | +34.3% | degraded |
| Random write 1MB | 1.88 | 1929.80 | 123.12 ms | 109.58 | 233.83 | 320.86 | 630.58 | 16384 | 0 | 3.09 | -39.0% | 229.64 | +39.7% | fail |
| Random read 1MB | 1.56 | 1593.15 | 152.60 ms | 156.24 | 177.21 | 183.50 | 296.14 | 16384 | 0 | 2.15 | -27.6% | 135.27 | +35.7% | fail |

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
