# Bead: bob-cli-125.1.2 — Teach macos-ci-check to retry dead runners and reuse green trees

[Bead Pages](../README.md) / [bob-cli-125.1](bob-cli-125.1.md) / bob-cli-125.1.2

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-125--review](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-125.md) · **Assignee:** `bob-cli-125.1.2` · **Size:** medium
**Created:** 2026-12-21 21:02:47 EST · **Closed:** 2026-12-22 00:42:19 EST
**Plan:** [202612/shorter\_ci\_waits.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/shorter_ci_waits.md)

## Description

gate: give each repo its own check list, retry confirmed runner misses and verify green runs before reusing them.

## Notes

[2026-12-22T02:31:47Z · bob-cli-125.1.2] Implemented, uncommitted until the live gates pass: shared macos-ci-check rewritten in bob-cli and bob-mac-capture (byte-identical, as are the tests), .github/ci-gate.json in each repo encoding today's layout, both docs/develop/ci.md pages. Verified offline: 79 tests pass in both repos; 24 hand mutations of retry/reuse/landed logic are all caught. Verified read-only against GitHub: run 50885618106 attempt 1 classifies as an unverified miss and its annotation confirms it; Mac master afc004b1 matches green precommit 292506c3; nope.yml returns the unregistered path. Added -f/--fresh (not in the plan) because mac-lanes needs two fresh passes on one tree, and reuse would answer the second from the first.

[2026-12-22T02:31:55Z · bob-cli-125.1.2] For mac-lanes and bob-lanes: (1) update .github/ci-gate.json in the same commit as the workflow; unknown keys, empty lists and repeats are refused. (2) Do not run a dependent job (such as the shard check) under always(): when a shard gets no runner it would fail for real and block the retry. (3) After a partial rerun GitHub copies finished siblings into the new attempt with new job IDs but their original startedAt (seen on sase run 50720541770), so freshness is judged by start time. (4) Use --fresh when a second real run of the same files is needed.

[2026-12-22T02:32:04Z · bob-cli-125.1.2] Checks that fail on the clean base too: just docs-check stops at lint because bob-plugins pages bob-ledger-tools.md (6029/6000) and bob-navigation-hotkeys.md (6026/6000) are over budget; the first is tracked by bob-cli-zb, build and links pass. install_ui test_live.py test_real_cargo_install_transcript_uses_correct_phases_and_hides_chatter missed a progress frame once under load and passed 2 of 2 reruns alone; phase green already covers it.

[2026-12-22T04:23:54Z · bob-cli-125.1.2--1] Live gates on the script as first written. Mac: exit 0, https://github.com/bobs-org/bob-mac-capture/actions/runs/50955589622, 35 min, attempt 1, no reruns, every required step ok. bob-cli: exit 1, https://github.com/bobs-org/bob-cli/actions/runs/50955598032, 73 min, attempt 1, no reruns. Its 25 distinct failing tests are exactly the 25 on the clean base (runs 50945376208 and 50927359094), plus the known package cap (9,453,331 bytes, over 9 MiB); lint passed and ran test_macos_ci_check.py (79 tests). Both snapshot branches were deleted and are gone from origin.

[2026-12-22T04:24:04Z · bob-cli-125.1.2--1] The bob-cli gate exposed an old script bug, now fixed in both copies: gh run view --log-failed prefixes each line with job, step and timestamp, so the line-anchored patterns never matched and no failing Rust test, Swift Testing identifier or compiler error was ever printed. The prefix, byte-order mark and colour codes are now stripped and repeats are listed once; the fake gh emits the real format. After rebasing onto bob-cli 59e2e985 and Mac cc531abc: 80 of 80 tests pass in both repos, 4 of 4 mutations of the fix are caught, and the real Follow code re-judging runs 50955598032 and 50917490722 live gives exit 1 with all names. A fresh bob-cli live gate is running before landing.

[2026-12-22T05:40:47Z · bob-cli-125.1.2--2] Second bob-cli live gate, on 59e2e985 plus this change: exit 1, https://github.com/bobs-org/bob-cli/actions/runs/50971965518, 64 min, attempt 1, no reruns. macOS (every required step), lint (test_macos_ci_check.py, 80 tests) and package passed. The only failure is test (ubuntu-latest): exit 143 with "The runner has received a shutdown signal", 2m15s into compiling. No Linux test ran, so this gate has no Linux test verdict and no test names to print; the first gate did run them on Linux and matched the clean base exactly. This is the shutdown the plan passes to bob-lanes. Not rerun: master has not compiled its lib tests since f466f6f7 (noted on bob-cli-122), so any rebased tree would fail for that reason. The gate deleted its branch and it is gone from origin.

Name printing was therefore checked on real logs, not in a full live gate: all 25 names from run 50955598032, and the E0063 compile errors from master runs 50977362926 and 50973891211.

After fast-forwarding to bob-cli 9e69e910 and Mac ddd17efb: both file pairs identical, 80 of 80 tests pass in each repo, and just docs-check now passes in bob-cli (note 3's page budgets are fixed). The new mac-build.yml does not run on ci/precommit branches, so ci-gate.json is unchanged.

[2026-12-22T05:40:53Z · bob-cli-125.1.2--2] PROPOSED FOLLOW-UP: macos-ci-check should print the runner's own error lines when a job dies before any test or compiler error. In run 50971965518 the log said "The runner has received a shutdown signal" and exit code 143, but the gate printed only "no test names could be extracted from the failed-job logs", so the reader had to fetch the log to learn it was the runner. Change both copies together.

[2026-12-22T05:42:19Z · bob-cli-125.1.2--2] Closed by explicit `sase stitch create -B close` after create_commit landed a82ee82e ("feat(ci): retry missing runners and reuse green trees in macos-ci-check"). The commit author requested bead completion after verifying the bead scope. Reopen with `sase bead open bob-cli-125.1.2` if more work remains.

## Dependencies

- **Blocks:** [bob-cli-125.1.3](bob-cli-125.1.3.md) ✓ · ⧖ 2026-12-21
- **Blocks:** [bob-cli-125.1.4](bob-cli-125.1.4.md) ✓ · ⧖ 2026-12-21

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-125.1.2](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-125.1.2.md) | [bob-cli-125.1.2](bob-cli-125.1.2.md) | 2 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`a82ee82`](https://github.com/bobs-org/bob-cli/commit/a82ee82e92d4a1ae0f9f7eae9978e09faaf4e011) | feat(ci): retry missing runners and reuse green trees in macos-ci-check | [bob-cli-125.1.2](bob-cli-125.1.2.md) | 2026-12-22 00:41:52 EST |
| bob-mac-capture | [`bob-mac-capture@19affd8`](https://github.com/bobs-org/bob-mac-capture/commit/19affd8102d726a61687ee803eec63db3f87ee2a) | feat(ci): retry missing runners and reuse green trees in macos-ci-check | [bob-cli-125.1.2](bob-cli-125.1.2.md) | 2026-12-22 00:42:29 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-11y.land][1] | Need the child scope: runner cancellation retries | 1 |
| read-by | [agent:bob-cli-125.1.2--2][2] | Finish this phase: check acceptance criteria and notes before landing | 1 |
| read-by | [agent:research.bob-cli-13a.gem][3] | Investigate macOS CI waiting times for bob-cli-13a | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-11y.land/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-125.1.2.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.bob-cli-13a.gem/README.md

<!-- sase:referenced-by:end -->
