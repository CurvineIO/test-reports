---
title: "Curvine container lane daily test report - 2026-12-29"
linkTitle: "2026-12-29 container-lane"
date: 2026-12-29T00:00:00Z
weight: -20261229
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
| Chaos | 9 | NOT_RECORDED | PASS | 2m06s | passed | PASSED |
| curvine-ci | 1 | NOT_RECORDED | PASS | 36.4s | passed | PASSED |
| LTP | 8 | PASS | PASS | 56m11s | passed | PASSED |
| nextest | 1 | NOT_RECORDED | FAIL | 3m45s | failed | PASSED |
| Performance | 1 | NOT_RECORDED | PASS | 2m20s | passed | PASSED |
| xfstests | 1 | PASS | FAIL | 1h23m | known_failures | PASSED |

### Suite summary

| Suite | Result | Total | Passed | Failed | Skipped | Known | New | Duration |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| curvine-ci:fmt | PASS | 1 | 1 | 0 | 0 | - | - | 2.6s |
| curvine-ci:clippy | PASS | 1 | 1 | 0 | 0 | - | - | 28.7s |
| curvine-ci:clippy-etcd | PASS | 1 | 1 | 0 | 0 | - | - | 5.1s |
| ltp:posix-cv-smoke | PASS | 53 | 53 | 0 | 0 | - | - | 14.3s |
| ltp:fs_perms_simple | PASS | 18 | 18 | 0 | 0 | - | - | 0.5s |
| ltp:fsx | PASS | 1 | 1 | 0 | 0 | - | - | 29.0s |
| ltp:fs_bind | PASS | 95 | 95 | 0 | 0 | - | - | 16.2s |
| ltp:smoketest | PASS | 12 | 9 | 0 | 3 | - | - | 16.4s |
| ltp:fs-jfs | PASS | 29 | 26 | 0 | 3 | - | - | 6m34s |
| ltp:io | PASS | 2 | 2 | 0 | 0 | - | - | 0.6s |
| nextest:ci-no-ufs | FAIL | 4667 | 4662 | 5 | 0 | 1 | 4 | 3m45s |
| ltp:syscalls-jfs | PASS | 1252 | 1100 | 0 | 152 | 0 | 0 | 47m47s |
| xfstests:generic | FAIL | 162 | 107 | 5 | 50 | 5 | 0 | 1h23m |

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
| master-journal-crash | crash_consistency | PASS | - | YES | 0/16 | PASSED | none | 1m10s |
| master-journal-after-flush-crash | crash_consistency | PASS | - | YES | 0/16 | PASSED | none | 8.8s |
| master-kill-restart | process_kill | PASS | - | YES | 0/12 | PASSED | none | 5.6s |
| master-pause-resume | process_pause | PASS | - | YES | 0/12 | PASSED | none | 0.8s |
| worker-kill-restart | process_kill | PASS | - | YES | 0/12 | PASSED | none | 3.9s |
| worker-fill-cleanup | bounded_disk_fill | PASS | - | YES | 0/14 | PASSED | none | 0.6s |
| fuse-kill-restart | client_process_kill | PASS | - | YES | 0/10 | PASSED | none | 1.0s |

### Performance

> [!NOTE]
> Gate policy: **report only, non-blocking** for the container lane result. Rows are marked for human follow-up.

- Status: **PASS**
- Gate mode: **report_only**
- Conditions: threads **40**, small file count **5000**, duration seconds **136**, mount **client_fuse**, fs type **curvine**
- Baseline: frozen **2026-10-05**; compare only when conditions match.

#### Metadata operations

| Item | Value | Unit | Avg cost | P50 ms | P95 ms | P99 ms | Max ms | Samples | Errors | Baseline value | Value delta | Baseline P99 ms | P99 delta | Status |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Create file | 16961.42 | ops/s | 2.36 ms | 4.09 | 4.09 | 4.09 | 5.54 | 200000 | 0 | 21668.74 | -21.7% | 4.09 | +0.1% | fail |
| Stat file | 115569.33 | ops/s | 0.35 ms | 0.51 | 0.51 | 0.51 | 1.43 | 200000 | 0 | 63487.48 | +82.0% | 2.05 | -75.1% | pass |
| Open file | 115460.46 | ops/s | 0.35 ms | 0.51 | 0.51 | 0.51 | 2.47 | 200000 | 0 | 63113.20 | +82.9% | 2.05 | -75.1% | pass |
| Rename file | 28594.75 | ops/s | 1.40 ms | 2.05 | 2.05 | 3.46 | 3.46 | 200000 | 0 | 30314.48 | -5.7% | 4.09 | -15.3% | pass |
| Delete file | 32103.83 | ops/s | 1.22 ms | 2.05 | 2.05 | 2.05 | 125.49 | 200000 | 0 | 31231.33 | +2.8% | 4.09 | -50.0% | pass |

#### FIO read and write

| Item | Speed GiB/s | IOPS | Avg cost | P50 ms | P95 ms | P99 ms | Max ms | Samples | Errors | Baseline Speed GiB/s | Speed delta | Baseline P99 ms | P99 delta | Status |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Sequential write 64KB | 1.86 | 30492.50 | 8.00 ms | 8.16 | 10.16 | 11.60 | 21.89 | 262144 | 0 | 1.71 | +8.8% | 10.94 | +6.0% | pass |
| Sequential read 64KB | 1.80 | 29570.67 | 7.85 ms | 8.29 | 12.26 | 14.09 | 21.42 | 262144 | 0 | 2.28 | -20.8% | 12.78 | +10.3% | fail |
| Random write 64KB | 1.83 | 29952.47 | 8.20 ms | 7.83 | 8.98 | 11.34 | 456.92 | 262144 | 0 | 1.77 | +3.3% | 10.29 | +10.2% | pass |
| Random read 64KB | 1.00 | 16440.51 | 14.39 ms | 14.61 | 17.96 | 19.01 | 24.89 | 262144 | 0 | 1.12 | -10.4% | 19.53 | -2.7% | degraded |
| Sequential write 256KB | 2.21 | 9036.96 | 24.72 ms | 23.20 | 50.07 | 71.83 | 120.91 | 65536 | 0 | 2.73 | -19.2% | 36.44 | +97.1% | fail |
| Sequential read 256KB | 2.43 | 9955.34 | 22.29 ms | 22.68 | 33.82 | 39.06 | 60.57 | 65536 | 0 | 3.11 | -21.8% | 26.08 | +49.8% | fail |
| Random write 256KB | 2.11 | 8650.48 | 26.87 ms | 26.08 | 35.39 | 41.16 | 527.70 | 65536 | 0 | 2.51 | -15.9% | 30.28 | +35.9% | degraded |
| Random read 256KB | 1.96 | 8035.31 | 28.88 ms | 29.23 | 36.44 | 38.54 | 67.00 | 65536 | 0 | 2.37 | -17.2% | 34.34 | +12.2% | degraded |
| Sequential write 1MB | 2.64 | 2699.18 | 85.43 ms | 85.46 | 191.89 | 254.80 | 433.67 | 16384 | 0 | 3.45 | -23.6% | 191.89 | +32.8% | fail |
| Sequential read 1MB | 1.87 | 1916.03 | 122.80 ms | 141.56 | 179.31 | 193.99 | 260.40 | 16384 | 0 | 2.72 | -31.2% | 108.53 | +78.7% | fail |
| Random write 1MB | 2.18 | 2236.11 | 106.15 ms | 100.14 | 198.18 | 316.67 | 644.22 | 16384 | 0 | 3.09 | -29.3% | 229.64 | +37.9% | fail |
| Random read 1MB | 1.73 | 1773.54 | 135.69 ms | 137.36 | 160.43 | 168.82 | 283.11 | 16384 | 0 | 2.15 | -19.4% | 135.27 | +24.8% | degraded |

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
