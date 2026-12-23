---
title: "Curvine container lane daily test report - 2026-12-23"
linkTitle: "2026-12-23 container-lane"
date: 2026-12-23T00:00:00Z
weight: -20261223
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
| Failures | No failed cases, known or new | 12 failed: 5 new, 7 known | FAIL |
| Build | Scoped build produced a usable dist | completed | PASS |
| Resource cleanup | No leftover processes or mounts | 0 processes / 0 mounts | PASS |
| Failure attribution | Every failed case record is assigned to a root-cause group | 12/12 failed case records attributed; 8 root-cause groups | PASS |
| Performance | Report only; the numbers never block a release | 17 measured rows; 3 degraded, 8 below the baseline threshold | PASS |
| Chaos | Report only; scenario verdicts never block a release | 9 scenarios; 8 passed, 1 failed | PASS |

### Conclusion

The lane failed in the **tests** phase. Review the failed phase before the next release decision.

## Test results

### Module summary

| Module | Profiles | Preflight | Result | Duration | Class | Cleanup |
| --- | --- | --- | --- | --- | --- | --- |
| Chaos | 9 | NOT_RECORDED | PASS | 3m04s | passed | PASSED |
| curvine-ci | 1 | NOT_RECORDED | PASS | 33.5s | passed | PASSED |
| LTP | 8 | PASS | PASS | 56m38s | passed | PASSED |
| nextest | 1 | NOT_RECORDED | FAIL | 3m46s | failed | PASSED |
| Performance | 1 | NOT_RECORDED | PASS | 2m24s | passed | PASSED |
| xfstests | 1 | PASS | FAIL | 1h26m | known_failures | PASSED |

### Suite summary

| Suite | Result | Total | Passed | Failed | Skipped | Known | New | Duration |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| curvine-ci:fmt | PASS | 1 | 1 | 0 | 0 | - | - | 2.5s |
| curvine-ci:clippy | PASS | 1 | 1 | 0 | 0 | - | - | 26.5s |
| curvine-ci:clippy-etcd | PASS | 1 | 1 | 0 | 0 | - | - | 4.4s |
| ltp:posix-cv-smoke | PASS | 53 | 53 | 0 | 0 | - | - | 14.2s |
| ltp:fsx | PASS | 1 | 1 | 0 | 0 | - | - | 29.5s |
| ltp:fs_perms_simple | PASS | 18 | 18 | 0 | 0 | - | - | 0.5s |
| ltp:fs_bind | PASS | 95 | 95 | 0 | 0 | - | - | 16.4s |
| ltp:smoketest | PASS | 12 | 9 | 0 | 3 | - | - | 16.3s |
| ltp:fs-jfs | PASS | 29 | 26 | 0 | 3 | - | - | 6m28s |
| ltp:io | PASS | 2 | 2 | 0 | 0 | - | - | 0.6s |
| nextest:ci-no-ufs | FAIL | 4407 | 4401 | 6 | 0 | 1 | 5 | 3m46s |
| ltp:syscalls-jfs | PASS | 1252 | 1100 | 0 | 152 | 0 | 0 | 48m15s |
| xfstests:generic | FAIL | 162 | 106 | 6 | 50 | 6 | 0 | 1h26m |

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

- Scenarios recorded: **9** (**8** passed, **1** failed)

| Scenario | Fault class | Status | Reason | Fault hit | Failed checks | Cleanup | Interference | Duration |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| master-rpc-error | code_failpoint | PASS | - | YES | 0/15 | PASSED | none | 0.4s |
| master-rpc-delay | code_failpoint | PASS | - | YES | 0/15 | PASSED | none | 1.2s |
| master-journal-crash | crash_consistency | PASS | - | YES | 0/16 | PASSED | none | 1m06s |
| master-journal-after-flush-crash | crash_consistency | FAIL | oracle_safety_violation | YES | 1/16 | PASSED | none | 1m12s |
| master-kill-restart | process_kill | PASS | - | YES | 0/12 | PASSED | none | 8.8s |
| master-pause-resume | process_pause | PASS | - | YES | 0/12 | PASSED | none | 0.8s |
| worker-kill-restart | process_kill | PASS | - | YES | 0/12 | PASSED | none | 3.9s |
| worker-fill-cleanup | bounded_disk_fill | PASS | - | YES | 0/14 | PASSED | none | 0.5s |
| fuse-kill-restart | client_process_kill | PASS | - | YES | 0/10 | PASSED | none | 1.0s |

#### Scenario notes

- master-journal-after-flush-crash: status **FAIL**, reason **oracle_safety_violation**, failed checks target_state_present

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
| Create file | 14419.55 | ops/s | 2.77 ms | 4.09 | 4.09 | 4.09 | 6.04 | 200000 | 0 | 21668.74 | -33.5% | 4.09 | +0.1% | fail |
| Stat file | 109351.29 | ops/s | 0.36 ms | 0.51 | 0.51 | 0.51 | 2.22 | 200000 | 0 | 63487.48 | +72.2% | 2.05 | -75.1% | pass |
| Open file | 107869.30 | ops/s | 0.37 ms | 0.51 | 0.51 | 0.51 | 0.70 | 200000 | 0 | 63113.20 | +70.9% | 2.05 | -75.1% | pass |
| Rename file | 28549.28 | ops/s | 1.40 ms | 2.05 | 2.05 | 4.09 | 4.96 | 200000 | 0 | 30314.48 | -5.8% | 4.09 | +0.1% | pass |
| Delete file | 31988.73 | ops/s | 1.22 ms | 2.05 | 2.05 | 2.05 | 182.86 | 200000 | 0 | 31231.33 | +2.4% | 4.09 | -50.0% | pass |

#### FIO read and write

| Item | Speed GiB/s | IOPS | Avg cost | P50 ms | P95 ms | P99 ms | Max ms | Samples | Errors | Baseline Speed GiB/s | Speed delta | Baseline P99 ms | P99 delta | Status |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Sequential write 64KB | 1.93 | 31576.01 | 7.79 ms | 7.70 | 9.90 | 11.47 | 22.60 | 262144 | 0 | 1.71 | +12.7% | 10.94 | +4.8% | pass |
| Sequential read 64KB | 1.72 | 28142.14 | 8.41 ms | 8.72 | 13.04 | 15.14 | 27.52 | 262144 | 0 | 2.28 | -24.7% | 12.78 | +18.5% | fail |
| Random write 64KB | 1.82 | 29758.66 | 8.03 ms | 7.77 | 8.98 | 11.73 | 310.16 | 262144 | 0 | 1.77 | +2.6% | 10.29 | +14.0% | pass |
| Random read 64KB | 0.91 | 14854.88 | 16.06 ms | 16.45 | 19.79 | 20.84 | 28.62 | 262144 | 0 | 1.12 | -19.0% | 19.53 | +6.7% | degraded |
| Sequential write 256KB | 2.23 | 9139.03 | 23.04 ms | 21.89 | 56.36 | 80.22 | 170.03 | 65536 | 0 | 2.73 | -18.3% | 36.44 | +120.1% | fail |
| Sequential read 256KB | 1.88 | 7689.31 | 30.26 ms | 35.39 | 40.11 | 42.73 | 93.42 | 65536 | 0 | 3.11 | -39.6% | 26.08 | +63.8% | fail |
| Random write 256KB | 2.18 | 8929.83 | 26.39 ms | 25.56 | 34.34 | 40.63 | 539.06 | 65536 | 0 | 2.51 | -13.1% | 30.28 | +34.2% | degraded |
| Random read 256KB | 1.78 | 7305.32 | 32.65 ms | 33.42 | 39.06 | 40.63 | 55.55 | 65536 | 0 | 2.37 | -24.7% | 34.34 | +18.3% | fail |
| Sequential write 1MB | 2.69 | 2757.32 | 85.34 ms | 86.51 | 187.70 | 263.19 | 434.32 | 16384 | 0 | 3.45 | -22.0% | 191.89 | +37.2% | fail |
| Sequential read 1MB | 2.29 | 2349.30 | 91.17 ms | 96.99 | 137.36 | 143.65 | 216.87 | 16384 | 0 | 2.72 | -15.7% | 108.53 | +32.4% | degraded |
| Random write 1MB | 2.19 | 2246.54 | 103.33 ms | 93.85 | 183.50 | 325.06 | 606.88 | 16384 | 0 | 3.09 | -29.0% | 229.64 | +41.6% | fail |
| Random read 1MB | 1.64 | 1682.48 | 144.30 ms | 147.85 | 168.82 | 175.11 | 225.88 | 16384 | 0 | 2.15 | -23.6% | 135.27 | +29.5% | fail |

## Failures and attribution

### Failure analysis

Failed cases are grouped by root cause: **8** root-cause groups, **12** failed case records (5 new, 7 known). Cases are listed under their group below.

#### g-nextest-journal-notleader: 5 failed cases (5 new)

- Class: **harness_failure**; layer: **harness**; confidence: **medium**; issue: **needs_human**
- Root cause: journal tests mutate namespace before the promoted master serves
- Recommendation: promote to serving leader in test setup and rerun the file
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
- Root cause: master acks a journaled write before flush so a crash loses it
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
- Root cause: FUSE returns ENOENT for an fcntl lock on an unlinked path
- Recommendation: track product fix and retire the baseline entry
- Suite: **xfstests:generic**

| Case | Baseline | Key error |
| --- | --- | --- |
| generic/089 | known | can t lock lock file t_mtab : No such file or directory |

#### g-xfstests-stale-buffer-read: 1 failed case (1 known)

- Class: **pre_existing_failure**; layer: **product**; confidence: **high**; issue: **needs_human**
- Root cause: buffered read racing async O_DIRECT write returns stale data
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

#### g-xfstests-rename-dentry: 1 failed case (1 known)

- Class: **pre_existing_failure**; layer: **product**; confidence: **high**; issue: **needs_human**
- Root cause: creating files inside a repeatedly renamed directory reports ENOENT
- Recommendation: track product dentry fix and retire the baseline entry
- Suite: **xfstests:generic**

| Case | Baseline | Key error |
| --- | --- | --- |
| generic/707 | known | output mismatch |

#### g-xfstests-dropcaches-copy: 1 failed case (1 known)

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
| ltp:fs-jfs | 0 | 0 | 0 |
| ltp:io | 0 | 0 | 0 |
| nextest:ci-no-ufs | 6 | 6 | 0 |
| ltp:syscalls-jfs | 0 | 0 | 0 |
| xfstests:generic | 6 | 6 | 0 |

## Follow-up

### Defects and fixes

Open a product defect for each new failure case, then rerun the lane.

- Related issue: **needs_human**
- Related issue: **2953**

### Risks

- **7** known failures remain in the nightly baseline; they are pre-existing, not new regressions.
- 5 nextest failures are not in the known-failure baseline
- xfstests:generic has 6 accepted baseline failures

### Next actions

Fix the failures and rerun the lane; do not publish a GO decision.

## Publication note

This public report contains only sanitized test outcomes. Private execution evidence remains internal.
