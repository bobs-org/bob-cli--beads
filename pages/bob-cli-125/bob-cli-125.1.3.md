# Bead: bob-cli-125.1.3 — Split Mac Capture CI into parallel jobs

[Bead Pages](../README.md) / [bob-cli-125.1](bob-cli-125.1.md) / bob-cli-125.1.3

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-125--review](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-125.md) · **Assignee:** `bob-cli-125.1.3` · **Size:** medium
**Created:** 2026-12-21 21:02:48 EST · **Closed:** 2026-12-22 06:56:22 EST
**Plan:** [202612/shorter\_ci\_waits.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/shorter_ci_waits.md)

## Description

mac-lanes: run two test shards and the bundle and install checks side by side, with proof that every test still runs once.

## Notes

[2026-12-22T06:04:44Z · bob-cli-125.1.3] Implemented in bob-mac-capture, uncommitted until live runs pass: ci.yml split into test (1/2), test (2/2), package and check; Scripts/ci-test-shards (run, check, combine) with 20 offline tests, 21 of 21 hand mutations caught, passing on Python 3.9 and 3.13; .github/test-shard-1.txt (20 classes, 1,115 tests, 557 s of the 1,115 s average over 8 green logs); ci-gate.json, docs and justfile updated. Finished-test parsing matched XCTest's own count in all 8 logs. Shard 2 passes about 508 KB of test IDs in one argument (macOS limit 1 MiB); the suite grew 460 tests in the last week, so shards over 700 KB split into batches by themselves. docs-check and actionlint pass. Live check /tmp/maclanes-bryan/verify.sh: two --fresh gates in a row plus a rerun of one finished shard.

[2026-12-22T06:53:32Z · bob-cli-125.1.3--1] PROPOSED FOLLOW-UP: macos-ci-check gives up when the shared GitHub API quota runs out. In both bob-cli and bob-mac-capture, AUTH_MARKERS contains "http 403", so classify_gh_error reads "HTTP 403: API rate limit exceeded" as a login failure: the gate prints "gh is not authenticated", exits 2, deletes its branch, and cannot cancel its run, which keeps using Mac runners. Seen 2026-12-22 06:48 UTC on run 50987190319 after 41 minutes of queueing. Fix: treat a rate-limit 403 as a wait until X-RateLimit-Reset (from a real call; the rate_limit endpoint showed 4,988 left while every call was refused), and poll less often than every 10 s while a run is queued, since all agents share 5,000 calls an hour.

[2026-12-22T06:53:39Z · bob-cli-125.1.3--1] Live check, first attempt: verify.sh stopped with exit 2 on the API quota, not on a test. Run 50987190319 (same tree 556f9176) survived: package passed in 11m40s and shard 1 completed, while shard 2 was still queued; GitHub reports a macOS arm64 capacity shortage. It is kept as fresh run 1. /tmp/maclanes-bryan/verify2.sh follows it, runs a second fresh gate beside it, then reruns only shard 2 of run 1. Results go to /tmp/maclanes-bryan/v2.

[2026-12-22T09:32:59Z · bob-cli-125.1.3--2] Live check, second round. Shard failure in run 50987190319 was the tracked flake bob-cli-12h alone (it already failed five old-workflow runs), so no file changed; +1 recorded there. No test was skipped or loosened.
GREEN fresh run 1 of 2: run 50996405169 on base 5fbaf5fe. 6,917 tests discovered on both runners, 1,115 + 5,802 finished, no overlap; 554 s and 550 s of test time, so no rebalancing; 2 XCTest skips, both in shard 2 (testResponseDecodes... in ProjectTaskMovePickerPresentationTests, testRealSaseWhenEnabled). Job time: test (1/2) 15m53s (Build 5m58s, Test 9m30s), test (2/2) 15m45s (Build 5m57s, Test 9m26s), check 22s, package 10m47s (scripts 1m46s, bundle 7m19s). Queue time: 41m25s, 24m07s, 7s, and package 67m18s with no runner plus 54m42s after its retry. Old single job, green master runs: 32m45s to 35m56s of job time.
build --build-tests linked capture-sase-lsp-bench, BobMacCaptureInstallHelper, refs-rank and BobMacCapture on both shards.
render-fixtures: exactly one artifact, 1,265 files, same names as old-workflow run 50985652713 on the same base commit; 10 PNGs differ in bytes, the same 10 that differ between two old-workflow runs.
Retries: the gate reran only package in run 50996405169 and kept both shards. In run 50987190319 only shard 2 was rerun; check reading a rerun shard is still to be shown (attempt 4 is queued).
Rebased onto 7381c60f (no workflow overlap). check-scripts, actionlint and docs-check pass there. Still to do: fresh run 2 of 2 on the rebased files, /tmp/maclanes-bryan/verify3.sh, results in /tmp/maclanes-bryan/v3.

[2026-12-22T11:56:22Z · bob-cli-125.1.3--3] Live check, third round. GREEN fresh run 2 of 2: run 51023408894, snapshot 60c9a556 on base 7381c60f. 6,994 tests discovered, 1,115 + 5,879 finished, each exactly once; 558 s and 625 s of test time (67 s apart, under the two-minute limit, so no rebalancing); the same 2 XCTest skips as run 1, both in shard 2.
Job time (attempt 2): test (1/2) 16m16s (Build 6m17s, Test 9m35s), test (2/2) 18m39s (Build 7m31s, Test 10m42s), package 12m05s (scripts 1m50s, bundle 8m17s), check 13s. Queue time: 37m30s, 15m28s, 1m16s, 6s. Attempt 1: package had no runner for 36m25s and test (2/2) for 59m11s, both cancelled; test (1/2) queued 59m15s and passed in 15m56s. The gate took about 2h10m in total, nearly all of it waiting for Macs.
Both shards linked refs-rank, capture-sase-lsp-bench, BobMacCapture and BobMacCaptureInstallHelper. Exactly one render-fixtures artifact, 1,265 files, same names as the old workflow.
Partial reruns: run 50987190319 attempts 4 to 6 reran only shard 2 and kept shard 1 and package, but none got a Mac, so check never ran there. Instead only the Linux check job of run 51023408894 was rerun (attempt 3): it read both shard artifacts from attempt 2, passed, and replaced render-fixtures, leaving one. After attempt 3 of run 50987190319 the run held shard 1 from attempt 1 beside shard 2 from attempt 3. NOT shown end to end: one check job reading two shards from two different attempts.
Moved onto 64eb0e17 (new Today-link tests, no CI files). The change is identical to the tested one; check-scripts, actionlint and docs-check pass there. The full Mac suite has not run on 64eb0e17 plus this change; the push to master will do that.
PROPOSED FOLLOW-UP: when two or more jobs miss a runner, macos-ci-check reruns the whole workflow. In run 51023408894 that repeated the green shard 1 (16 more Mac minutes, and 37 minutes more queueing). `gh run rerun --failed` did select cancelled jobs with no runner and kept green ones in run 50987190319 (attempts 2, 3, 5 and 6), which the plan was unsure about, so the gate could use it for several misses. Same script in bob-cli.

## Dependencies

- **Depends on:** [bob-cli-125.1.2](bob-cli-125.1.2.md) ✓ · ⧖ 2026-12-21
- **Blocks:** [bob-cli-125.1.6](bob-cli-125.1.6.md) ✓ · ⧖ 2026-12-21

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-125.1.3](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-125.1.3.md) | [bob-cli-125.1.3](bob-cli-125.1.3.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-mac-capture | [`bob-mac-capture@4a612e4`](https://github.com/bobs-org/bob-mac-capture/commit/4a612e40b0c7216d780d1412db02f30f7ad7d6d2) | ci: run the Mac tests in two shards beside the package checks | [bob-cli-125.1.3](bob-cli-125.1.3.md) | 2026-12-22 06:56:54 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-121.land--1][1] | Its notes mention both macos-ci-check and rate limits | 1 |
| read-by | [agent:bob-cli-125.1.3--3][2] | Continue the mac-lanes phase: acceptance rule and notes so far | 1 |
| read-by | [agent:research.bob-cli-13a.cdx][3] | Verify original CI changes, earlier test failures, and conflicts without relying on swarm reports | 1 |
| read-by | [agent:research.bob-cli-13a.cld][4] | Prior/ongoing CI wait work for bob-cli-13a | 1 |
| read-by | [agent:research.bob-cli-13a.gem][5] | Read phase notes on bob-mac-capture CI speed and prior CI wait beads | 2 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-121.land.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-125.1.3.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.bob-cli-13a.cdx/README.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.bob-cli-13a.cld/README.md
[5]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.bob-cli-13a.gem/README.md

<!-- sase:referenced-by:end -->
