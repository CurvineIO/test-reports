---
title: "Curvine container lane daily test report - 2026-12-22"
linkTitle: "2026-12-22 container-lane"
date: 2026-12-22T00:00:00Z
weight: -20261222
tags: [container-lane, daily, no-go]
---

## Quality conclusion

### Executive summary

> [!CAUTION]
> Release decision: **NO-GO**. Container lane **FAILED**; ran **21** profiles in **6** modules, **3** of **6** modules passed.

### Quality gates

| Gate | Criterion | Actual | Verdict |
| --- | --- | --- | --- |
| Modules | Every module and every suite passed | 3/6 modules passed | FAIL |
| Failures | No failed cases, known or new | 13 failed: 5 new, 8 known | FAIL |
| Build | Scoped build produced a usable dist | completed | PASS |
| Resource cleanup | No leftover processes or mounts | 0 processes / 0 mounts | PASS |
| Failure attribution | Every failed case record is assigned to a root-cause group | 13/13 failed case records attributed; 9 root-cause groups | PASS |
| Performance | Report only; the numbers never block a release | 17 measured rows; 2 degraded, 9 below the baseline threshold | PASS |
| Chaos | Report only; scenario verdicts never block a release | 9 scenarios; 8 passed, 1 failed | PASS |

### Conclusion

The lane failed in the **tests** phase. Review the failed phase before the next release decision.

## Test results

### Module summary

| Module | Profiles | Preflight | Result | Duration | Class | Cleanup |
| --- | --- | --- | --- | --- | --- | --- |
| Chaos | 9 | NOT_RECORDED | PASS | 3m03s | passed | PASSED |
| curvine-ci | 1 | NOT_RECORDED | PASS | 23.5s | passed | PASSED |
| LTP | 8 | PASS | FAIL | 55m21s | known_failures | PASSED |
| nextest | 1 | NOT_RECORDED | FAIL | 3m19s | failed | PASSED |
| Performance | 1 | NOT_RECORDED | PASS | 2m26s | passed | PASSED |
| xfstests | 1 | PASS | FAIL | 1h24m | known_failures | PASSED |

### Suite summary

| Suite | Result | Total | Passed | Failed | Skipped | Known | New | Duration |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| curvine-ci:fmt | PASS | 1 | 1 | 0 | 0 | - | - | 2.4s |
| curvine-ci:clippy | PASS | 1 | 1 | 0 | 0 | - | - | 18.8s |
| curvine-ci:clippy-etcd | PASS | 1 | 1 | 0 | 0 | - | - | 2.3s |
| ltp:posix-cv-smoke | PASS | 53 | 53 | 0 | 0 | - | - | 14.4s |
| ltp:fsx | PASS | 1 | 1 | 0 | 0 | - | - | 29.3s |
| ltp:fs_perms_simple | PASS | 18 | 18 | 0 | 0 | - | - | 0.5s |
| ltp:smoketest | PASS | 12 | 9 | 0 | 3 | - | - | 16.3s |
| ltp:fs_bind | PASS | 95 | 95 | 0 | 0 | - | - | 16.1s |
| ltp:io | PASS | 2 | 2 | 0 | 0 | - | - | 0.6s |
| ltp:fs-jfs | PASS | 29 | 26 | 0 | 3 | - | - | 6m15s |
| nextest:ci-no-ufs | FAIL | 4385 | 4379 | 6 | 0 | 1 | 5 | 3m19s |
| ltp:syscalls-jfs | FAIL | 1252 | 1099 | 1 | 152 | 1 | 0 | 47m42s |
| xfstests:generic | FAIL | 162 | 106 | 6 | 50 | 6 | 0 | 1h24m |

### LTP

- Status: **FAIL**
- Suites completed: **8**
- Stats: **1303** passed / **0** real failed / **158** skipped / **0** report-consistency errors

| Suite | Status | Passed | Real failed | Skipped | Report errors | Return code |
| --- | --- | --- | --- | --- | --- | --- |
| posix-cv-smoke | PASS | 53 | 0 | 0 | 0 | 0 |
| fsx | PASS | 1 | 0 | 0 | 0 | 0 |
| fs_perms_simple | PASS | 18 | 0 | 0 | 0 | 0 |
| smoketest | PASS | 9 | 0 | 3 | 0 | 0 |
| fs_bind | PASS | 95 | 0 | 0 | 0 | 0 |
| io | PASS | 2 | 0 | 0 | 0 | 0 |
| fs-jfs | PASS | 26 | 0 | 3 | 0 | 0 |
| syscalls-jfs | FAIL | 1099 | 0 | 152 | 0 | 1 |

### Chaos

> [!NOTE]
> Gate policy: **report only, non-blocking** in phase 1. Scenario verdicts are separate evidence and never change the release decision.

- Scenarios recorded: **9** (**8** passed, **1** failed)

| Scenario | Fault class | Status | Reason | Fault hit | Failed checks | Cleanup | Interference | Duration |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| master-rpc-error | code_failpoint | PASS | - | YES | 0/15 | PASSED | none | 0.4s |
| master-rpc-delay | code_failpoint | PASS | - | YES | 0/15 | PASSED | none | 1.2s |
| master-journal-crash | crash_consistency | PASS | - | YES | 0/16 | PASSED | none | 1m08s |
| master-journal-after-flush-crash | crash_consistency | FAIL | oracle_safety_violation | YES | 1/16 | PASSED | none | 1m06s |
| master-kill-restart | process_kill | PASS | - | YES | 0/12 | PASSED | none | 5.7s |
| master-pause-resume | process_pause | PASS | - | YES | 0/12 | PASSED | none | 0.8s |
| worker-kill-restart | process_kill | PASS | - | YES | 0/12 | PASSED | none | 3.9s |
| worker-fill-cleanup | bounded_disk_fill | PASS | - | YES | 0/14 | PASSED | none | 0.6s |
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
| Create file | 14228.48 | ops/s | 2.81 ms | 4.09 | 4.09 | 4.09 | 6.65 | 200000 | 0 | 21668.74 | -34.3% | 4.09 | +0.1% | fail |
| Stat file | 114952.02 | ops/s | 0.35 ms | 0.51 | 0.51 | 0.51 | 2.48 | 200000 | 0 | 63487.48 | +81.1% | 2.05 | -75.1% | pass |
| Open file | 113362.12 | ops/s | 0.35 ms | 0.51 | 0.51 | 0.51 | 2.07 | 200000 | 0 | 63113.20 | +79.6% | 2.05 | -75.1% | pass |
| Rename file | 28523.35 | ops/s | 1.40 ms | 2.05 | 2.05 | 4.09 | 4.18 | 200000 | 0 | 30314.48 | -5.9% | 4.09 | +0.1% | pass |
| Delete file | 32311.05 | ops/s | 1.20 ms | 2.05 | 2.05 | 2.05 | 184.40 | 200000 | 0 | 31231.33 | +3.5% | 4.09 | -50.0% | pass |

#### FIO read and write

| Item | Speed GiB/s | IOPS | Avg cost | P50 ms | P95 ms | P99 ms | Max ms | Samples | Errors | Baseline Speed GiB/s | Speed delta | Baseline P99 ms | P99 delta | Status |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Sequential write 64KB | 1.89 | 31019.29 | 7.88 ms | 7.90 | 9.76 | 11.47 | 27.05 | 262144 | 0 | 1.71 | +10.7% | 10.94 | +4.8% | pass |
| Sequential read 64KB | 1.69 | 27687.37 | 8.66 ms | 8.98 | 13.04 | 14.88 | 21.64 | 262144 | 0 | 2.28 | -25.9% | 12.78 | +16.4% | fail |
| Random write 64KB | 1.77 | 28959.79 | 8.42 ms | 7.77 | 8.85 | 10.68 | 857.54 | 262144 | 0 | 1.77 | -0.1% | 10.29 | +3.8% | pass |
| Random read 64KB | 0.96 | 15784.20 | 14.89 ms | 15.27 | 18.48 | 19.79 | 27.61 | 262144 | 0 | 1.12 | -14.0% | 19.53 | +1.3% | degraded |
| Sequential write 256KB | 2.18 | 8932.26 | 25.16 ms | 25.82 | 47.45 | 62.13 | 126.25 | 65536 | 0 | 2.73 | -20.1% | 36.44 | +70.5% | fail |
| Sequential read 256KB | 1.93 | 7902.57 | 30.08 ms | 34.34 | 44.83 | 52.69 | 58.94 | 65536 | 0 | 3.11 | -38.0% | 26.08 | +102.0% | fail |
| Random write 256KB | 2.03 | 8323.09 | 28.65 ms | 26.61 | 40.63 | 86.51 | 537.36 | 65536 | 0 | 2.51 | -19.0% | 30.28 | +185.7% | fail |
| Random read 256KB | 1.88 | 7683.90 | 31.05 ms | 31.59 | 38.01 | 40.11 | 61.51 | 65536 | 0 | 2.37 | -20.8% | 34.34 | +16.8% | fail |
| Sequential write 1MB | 2.57 | 2630.70 | 86.81 ms | 83.36 | 191.89 | 235.93 | 468.19 | 16384 | 0 | 3.45 | -25.5% | 191.89 | +23.0% | fail |
| Sequential read 1MB | 2.18 | 2230.03 | 99.60 ms | 119.01 | 147.85 | 158.33 | 284.23 | 16384 | 0 | 2.72 | -19.9% | 108.53 | +45.9% | degraded |
| Random write 1MB | 2.38 | 2438.10 | 99.57 ms | 96.99 | 145.75 | 246.42 | 618.06 | 16384 | 0 | 3.09 | -22.9% | 229.64 | +7.3% | fail |
| Random read 1MB | 1.64 | 1677.14 | 143.96 ms | 147.85 | 170.92 | 177.21 | 231.70 | 16384 | 0 | 2.15 | -23.8% | 135.27 | +31.0% | fail |

## Failures and attribution

### Failure analysis

Failed cases are grouped by root cause: **9** root-cause groups, **13** failed case records (5 new, 8 known). Cases are listed under their group below.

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

#### g-ltp-sendmsg-loopback: 1 failed case (1 known)

- Class: **pre_existing_failure**; layer: **environment**; confidence: **high**; issue: **needs_human**
- Root cause: lane image ships no ip or ifconfig so sendmsg01 cannot raise loopback
- Recommendation: add iproute2 to the lane image and retire the baseline entry
- Suite: **ltp:syscalls-jfs**

| Case | Baseline | Key error |
| --- | --- | --- |
| sendmsg01 | known | sendmsg01 1 TBROK : sendmsg01.c:544: ip/ifconfig failed to bring up loop back |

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
| ltp:smoketest | 0 | 0 | 0 |
| ltp:fs_bind | 0 | 0 | 0 |
| ltp:io | 0 | 0 | 0 |
| ltp:fs-jfs | 0 | 0 | 0 |
| nextest:ci-no-ufs | 6 | 6 | 0 |
| ltp:syscalls-jfs | 1 | 1 | 0 |
| xfstests:generic | 6 | 6 | 0 |

## Follow-up

### Defects and fixes

Open a product defect for each new failure case, then rerun the lane.

- Related issue: **needs_human**
- Related issue: **2953**

### Risks

- **8** known failures remain in the nightly baseline; they are pre-existing, not new regressions.
- 5 nextest failures are not in the known-failure baseline
- ltp:syscalls-jfs has 1 accepted baseline failures
- xfstests:generic has 6 accepted baseline failures

### Next actions

Fix the failures and rerun the lane; do not publish a GO decision.

## Publication note

This public report contains only sanitized test outcomes. Private execution evidence remains internal.
