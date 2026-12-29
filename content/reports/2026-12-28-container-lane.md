---
title: "Curvine container lane daily test report - 2026-12-28"
linkTitle: "2026-12-28 container-lane"
date: 2026-12-28T00:00:00Z
weight: -20261228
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
| Performance | Report only; the numbers never block a release | 17 measured rows; 4 degraded, 8 below the baseline threshold | PASS |
| Chaos | Report only; scenario verdicts never block a release | 9 scenarios; 9 passed, 0 failed | PASS |

### Conclusion

The lane failed in the **tests** phase. Review the failed phase before the next release decision.

## Test results

### Module summary

| Module | Profiles | Preflight | Result | Duration | Class | Cleanup |
| --- | --- | --- | --- | --- | --- | --- |
| Chaos | 9 | NOT_RECORDED | PASS | 2m03s | passed | PASSED |
| curvine-ci | 1 | NOT_RECORDED | PASS | 5m01s | passed | PASSED |
| LTP | 8 | PASS | PASS | 55m50s | passed | PASSED |
| nextest | 1 | NOT_RECORDED | FAIL | 6m58s | failed | PASSED |
| Performance | 1 | NOT_RECORDED | PASS | 2m25s | passed | PASSED |
| xfstests | 1 | PASS | FAIL | 1h24m | known_failures | PASSED |

### Suite summary

| Suite | Result | Total | Passed | Failed | Skipped | Known | New | Duration |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| curvine-ci:fmt | PASS | 1 | 1 | 0 | 0 | - | - | 2.5s |
| curvine-ci:clippy | PASS | 1 | 1 | 0 | 0 | - | - | 4m47s |
| curvine-ci:clippy-etcd | PASS | 1 | 1 | 0 | 0 | - | - | 10.9s |
| ltp:posix-cv-smoke | PASS | 53 | 53 | 0 | 0 | - | - | 14.3s |
| ltp:fs_perms_simple | PASS | 18 | 18 | 0 | 0 | - | - | 0.5s |
| ltp:fsx | PASS | 1 | 1 | 0 | 0 | - | - | 29.3s |
| ltp:smoketest | PASS | 12 | 9 | 0 | 3 | - | - | 16.4s |
| ltp:fs_bind | PASS | 95 | 95 | 0 | 0 | - | - | 16.4s |
| ltp:fs-jfs | PASS | 29 | 26 | 0 | 3 | - | - | 6m32s |
| ltp:io | PASS | 2 | 2 | 0 | 0 | - | - | 0.6s |
| nextest:ci-no-ufs | FAIL | 4623 | 4618 | 5 | 0 | 1 | 4 | 6m58s |
| ltp:syscalls-jfs | PASS | 1252 | 1100 | 0 | 152 | 0 | 0 | 47m23s |
| xfstests:generic | FAIL | 162 | 107 | 5 | 50 | 5 | 0 | 1h24m |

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
| master-journal-crash | crash_consistency | PASS | - | YES | 0/16 | PASSED | none | 1m10s |
| master-journal-after-flush-crash | crash_consistency | PASS | - | YES | 0/16 | PASSED | none | 8.8s |
| master-kill-restart | process_kill | PASS | - | YES | 0/12 | PASSED | none | 8.9s |
| master-pause-resume | process_pause | PASS | - | YES | 0/12 | PASSED | none | 0.8s |
| worker-kill-restart | process_kill | PASS | - | YES | 0/12 | PASSED | none | 3.9s |
| worker-fill-cleanup | bounded_disk_fill | PASS | - | YES | 0/14 | PASSED | none | 0.7s |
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
| Create file | 18056.38 | ops/s | 2.21 ms | 4.09 | 4.09 | 4.09 | 6.23 | 200000 | 0 | 21668.74 | -16.7% | 4.09 | +0.1% | degraded |
| Stat file | 116073.25 | ops/s | 0.34 ms | 0.51 | 0.51 | 0.51 | 1.26 | 200000 | 0 | 63487.48 | +82.8% | 2.05 | -75.1% | pass |
| Open file | 114874.52 | ops/s | 0.35 ms | 0.51 | 0.51 | 0.51 | 2.23 | 200000 | 0 | 63113.20 | +82.0% | 2.05 | -75.1% | pass |
| Rename file | 29365.09 | ops/s | 1.36 ms | 2.05 | 2.05 | 2.05 | 3.63 | 200000 | 0 | 30314.48 | -3.1% | 4.09 | -50.0% | pass |
| Delete file | 32923.51 | ops/s | 1.19 ms | 2.05 | 2.05 | 2.05 | 121.48 | 200000 | 0 | 31231.33 | +5.4% | 4.09 | -50.0% | pass |

#### FIO read and write

| Item | Speed GiB/s | IOPS | Avg cost | P50 ms | P95 ms | P99 ms | Max ms | Samples | Errors | Baseline Speed GiB/s | Speed delta | Baseline P99 ms | P99 delta | Status |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Sequential write 64KB | 1.79 | 29394.93 | 8.24 ms | 8.29 | 10.94 | 12.65 | 21.27 | 262144 | 0 | 1.71 | +4.9% | 10.94 | +15.6% | degraded |
| Sequential read 64KB | 1.79 | 29352.14 | 8.00 ms | 8.36 | 12.52 | 14.48 | 22.55 | 262144 | 0 | 2.28 | -21.4% | 12.78 | +13.3% | fail |
| Random write 64KB | 1.82 | 29795.86 | 8.28 ms | 7.96 | 8.98 | 10.94 | 416.75 | 262144 | 0 | 1.77 | +2.7% | 10.29 | +6.4% | pass |
| Random read 64KB | 0.96 | 15730.21 | 14.95 ms | 15.27 | 18.48 | 19.79 | 31.56 | 262144 | 0 | 1.12 | -14.3% | 19.53 | +1.3% | degraded |
| Sequential write 256KB | 2.23 | 9116.15 | 25.24 ms | 24.77 | 53.22 | 70.78 | 115.42 | 65536 | 0 | 2.73 | -18.5% | 36.44 | +94.2% | fail |
| Sequential read 256KB | 2.35 | 9641.90 | 23.32 ms | 26.61 | 35.39 | 43.25 | 71.02 | 65536 | 0 | 3.11 | -24.3% | 26.08 | +65.9% | fail |
| Random write 256KB | 2.09 | 8561.20 | 27.19 ms | 26.35 | 35.91 | 42.73 | 500.62 | 65536 | 0 | 2.51 | -16.7% | 30.28 | +41.1% | degraded |
| Random read 256KB | 1.87 | 7648.03 | 29.99 ms | 30.54 | 38.54 | 41.68 | 76.52 | 65536 | 0 | 2.37 | -21.2% | 34.34 | +21.4% | fail |
| Sequential write 1MB | 2.59 | 2655.43 | 86.11 ms | 86.51 | 198.18 | 256.90 | 511.88 | 16384 | 0 | 3.45 | -24.8% | 191.89 | +33.9% | fail |
| Sequential read 1MB | 1.69 | 1731.56 | 138.81 ms | 149.95 | 177.21 | 212.86 | 257.53 | 16384 | 0 | 2.72 | -37.8% | 108.53 | +96.1% | fail |
| Random write 1MB | 1.59 | 1629.92 | 149.12 ms | 115.87 | 299.89 | 1035.99 | 1149.13 | 16384 | 0 | 3.09 | -48.5% | 229.64 | +351.1% | fail |
| Random read 1MB | 1.64 | 1683.52 | 142.61 ms | 145.75 | 168.82 | 175.11 | 246.57 | 16384 | 0 | 2.15 | -23.5% | 135.27 | +29.5% | fail |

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
