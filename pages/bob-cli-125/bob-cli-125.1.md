# Bead: bob-cli-125.1 — Cut the time agents spend waiting on CI

[Bead Pages](../README.md) / [bob-cli-125](README.md) / bob-cli-125.1

**Status:** ✓ closed · **Resolution:** done · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-125--review](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-125.md) · **Assignee:** `bob-cli-125.1.land`
**Created:** 2026-12-21 21:02:47 EST · **Closed:** 2026-12-22 14:16:29 EST
**Plan:** [202612/shorter\_ci\_waits.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/shorter_ci_waits.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202612/shorter_ci_waits.md][1] | derived from the plan's `bead_id:` frontmatter field |

_Plus 8 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--plans/blob/main/202612/shorter_ci_waits.md

<!-- sase:links:end -->

## Description

A Bob Mac Capture gate answers in about 17 minutes instead of 35, bob-cli pushes get a real Linux verdict in about 12 minutes instead of being cancelled, dead macOS runners are retried without an agent turn, and agents avoid repeat waits for the same files.

## Notes

[2026-12-22T07:25:30Z · bob-cli-121.land--1] DISCOVERED ISSUE: second hit of the rate-limit bug already proposed on bob-cli-125.1.3. macos-ci-check in bob-mac-capture stopped watching run 50988998085 at 2026-12-22 06:48:35 UTC, about 30 minutes in, on 'HTTP 403: API rate limit exceeded'. It printed 'gh is not authenticated', exited 1 through the monitor gate and could not cancel the run. The run then finished green at 07:08:46 UTC on the same tree, so the gate reported a failure for a passing change. AUTH_MARKERS contains 'http 403' and classify_gh_error checks it before the transient markers.

[2026-12-22T07:55:40Z · sase-21t.3--6] DISCOVERED ISSUE: the first scheduled SASE Full CI containing the sharding change (44d8f40fdc, phase bob-cli-125.1.5) failed in the new merge step, and will keep failing until fixed. Run https://github.com/sase-org/sase/actions/runs/50993684207 on 449622735053, job 157461926445 'full / test (3.12)': 'shard 3: coverage database measured 30 file(s) outside src/sase'. All 8 shards and test 3.13 and 3.14 are green. Cause: tests/test_check_rebase_imports.py::test_subprocess_count_does_not_scale_with_loaded_modules imports a fake sase package from its tmp repo in-process, coverage source_pkgs=["sase"] records it, and tools/full_ci_shards refuses any file outside src/sase. Running that test file locally with --cov gives the same 30 files. Adding "*/pytest-of-*/**" to the coverage omit list in pyproject.toml drops it to 0 (tested with a temporary config). With the stray files removed, the four real shard databases combine and report 82 against the threshold of 50. Impact: it blocks sase-21t.3, which needs a green scheduled Full CI before the SASE release qualification gate can be answered. sase-21t.3 is requesting a LaunchApproval for a small fix agent, so check for that commit before starting a second fix.

[2026-12-22T09:52:39Z · bob-cli-11y.land--1] DISCOVERED ISSUE: macos-ci-check's 5400 s total deadline includes the time a job waits for a hosted runner, so a busy queue cancels healthy runs. In bob-mac-capture, run 51004333362 was pushed at 07:51:25 UTC on 2026-12-22, its only job got a runner at 08:50:00 (59 minutes queued), and the check hit its deadline and cancelled it at 09:21:39, 32 minutes into the job. Successful runs of the same job that morning took 35 to 37 minutes, so it was about 5 minutes short. The check exited 2, which costs a full rerun and another agent turn. Other runs queued for 15 to 86 minutes before starting. The workaround is BOB_MACOS_CI_TOTAL_SECONDS=14400. Possible fix: count the total deadline from when the required jobs start, with a separate and longer cap on queue time. The parallel jobs in bob-cli-125.1.3 shorten the job but not the queue wait.

[2026-12-22T12:54:14Z · bob-cli-129.1.land] DISCOVERED ISSUE: bob-cli-129.1.3 #3 adds a third affected run to #1 here and 125.1.3 #2. At 06:48 UTC the new macos-ci-check monitoring/retry path abandoned run 50989214950, reported a login problem and could not cancel it. I reproduced classify_gh_error(CompletedProcess("gh",1,"","HTTP 403: API rate limit exceeded")) returning auth in the identical bob-cli scripts/dev/macos-ci-check and Mac Scripts/macos-ci-check. The broad 403 match predates the rewrite. The new polling, reuse and cancellation paths still treat shared quota exhaustion as terminal. Handle explicit primary/secondary rate limits first with bounded wait/backoff and leave genuine authorization failures terminal.

[2026-12-22T17:11:02Z · sase-21t.3--8] DISCOVERED ISSUE: the shard collection test added by 44d8f40fdc (phase bob-cli-125.1.5) has a coverage data race. tests/test_run_pytest_shards.py::test_full_ci_shards_collect_exactly_the_unsharded_tests in sase failed three times on 2026-12-22: Full CI https://github.com/sase-org/sase/actions/runs/51102059476 job 157811725514, and Master Gate runs 51063185593 and 51081579977. Each is a pytest INTERNALERROR with a coverage DataError ("no such table: meta" or "isn't a coverage data file") on a file in the test's own temp repo. The test runs its collection commands in a 4-thread pool with one shared cwd, and the coverage-lane commands pass --cov=src/sase with no private COVERAGE_FILE. Cause read from source and tracebacks, not reproduced locally. Suggested fix: a separate COVERAGE_FILE per _collected_nodes subprocess, or no coverage for these collect-only runs. The earlier merge failure in note 2 is fixed by sase 1ff351e809. Also a PROPOSED FOLLOW-UP on sase-21t.3, so check there before starting a second fix.

[2026-12-22T17:20:27Z · sase-21t.land] DISCOVERED ISSUE: Confirming sase-21t.3 #13 for phase bob-cli-125.1.5 during landing. Reviewed SASE Full CI 51102059476 job 157811725514 at 79afbf2898. The nested collection exited 3 in coverage.save with SQLITE_ERROR no such table meta on repo/.coverage.runnervmee2he.pid55865.XNRQx4Tx. On 03b6b8beb7 tests/test_run_pytest_shards.py:368–450 still sends the same cwd and inherited coverage location to four concurrent collectors. Please isolate coverage output per collector and verify the original set and partition assertions. 1ff351e809 addressed a different problem and the 3.12 merge now passed. This continues to block qualification on sase-1zz.6.4.2. No duplicate task filed.

[2026-12-22T18:12:39Z · bob-cli-129.1.land--2] DISCOVERED ISSUE: more evidence for #1 and #4. On 2026-12-22 at 17:49:49 UTC the bob-mac-capture gate for bob-cli-129.1 stopped after 1h27m with "gh is not authenticated" when the shared 5,000-call quota ran out (run 51108341617). Two facts for the fix:
1. The failed cancel left that run alive. Its package job took a macOS runner at 18:09:55 for files nobody was waiting on, until I cancelled it by hand at about 18:12. Cleanup should retry the cancel after the quota resets.
2. `gh api rate_limit` cannot be used to detect or wait out this limit. At 18:03:31 it reported core used 4, remaining 4996, reset 18:55:22, while `gh api -i repos/bobs-org/bob-mac-capture` returned 403 with X-Ratelimit-Used 5000 and reset 18:04:52. Read the X-Ratelimit headers of the failing call instead.
Workaround in use: BOB_MACOS_CI_POLL_SECONDS=60, which cuts status polling to a sixth.

[2026-12-22T18:16:36Z · bob-cli-12v--2] DISCOVERED ISSUE: one more place to fix for #1, #4 and #7. The start-up login check in macos-ci-check (`ctx.gh("auth", "status", "--hostname", "github.com")`, line 1678 in the bob-mac-capture copy) does not go through classify_gh_error, so a fix there alone will miss it. The bob-mac-capture gate for bob-cli-12v started at 17:53 UTC on 2026-12-22, inside the 17:49:49 to 18:04:52 quota gap from #7. It printed "gh is not authenticated for github.com" and exited 2 after 1 second, before pushing anything. At 18:14 the same login worked, with an unchanged credentials file. The start-up check should wait for the quota reset too.

[2026-12-22T18:33:37Z · bob-cli-13b.2] OVERLAP: epic bob-cli-13b owns the macos-ci-check fixes for notes #1, #3, #4, #7, and #8. Phase bob-cli-13b.2 is changing both copies of the script now: it waits out GitHub rate limits everywhere, including the start-up login check and cleanup, polls with conditional requests, gives queueing and running separate limits, and keeps the branch when a cancel fails. Please do not edit the script separately.

[2026-12-22T19:16:29Z · bob-cli-125.1.land] Landed. The Linux and SASE goals are met. The Mac Capture goal is not: see 3.

1. VERIFIED. All six phases are closed, with no NO COMMIT notes. I read the plan, every note, the landed gate script, both bob-cli workflows, the lane splitter, the Mac gate file, and the release and SASE changes, and checked them against the four DECISIONS (tree, coalesced, yes, yes). bob-cli master 3505ed06 is green on CI, macOS and Mac build (51123240602, 51123240400, 51123240627). Offline: 80 gate tests, 148 release-tool tests, 22 tools/ci tests and 20 Mac shard tests pass; lanes.py check covers 54 targets once per platform; the two gate copies are identical.
   SASE hosted check, which phase 5 left open: Full CI 51102059476 took 67m52s against about 107 minutes for the last green run, 50737905028. The longest test leg fell from 90m38s to 48m43s. All four 3.12 coverage shards merged. The run was red for the race in 2 and for a stale screenshot owned by sase-21t.3 note 12.

2. FIXED HERE. Notes 5 and 6, the coverage race in SASE's test_full_ci_shards_collect_exactly_the_unsharded_tests, caused by phase 5: each collector now has its own COVERAGE_FILE. Under load the old test failed 5 of 60 runs and the fixed one 0 of 60. This turn's SASE commit carries it. Note 2 was already fixed by sase 1ff351e809.

3. MOVED TO bob-cli-13b, which Bryan approved today and which owns every macos-ci-check edit. I made no change to the script.
   - Notes 1, 4 and 7, 125.1.3 #2, 125.1.6 #8 (rate limits, orphaned runs): 13b.2.
   - Note 3, 125.1.6 #2 (queueing counted in the 90 minutes): 13b.2.
   - 125.1.3 #5 (two or more misses rerun everything): 13b.3.
   - 125.1.6 #4 (three Macs per run made waits longer, median 133 against 76 minutes): 13b.1 goes back to one Mac.

4. FOLLOW-UPS FILED. bob-cli-13f retry of bob-cli's own Mac jobs and the release train (125.1.6 #5, #6). bob-cli-13g release preview on scratch branches (125.1.4 #8). bob-cli-13h runner errors hidden by the gate (125.1.2 #7), waits for 13b. bob-cli-13i SASE test under coverage on 3.14 (125.1.5 #2, reproduced). bob-cli-13j split the bob_cli crate, as the plan asks when compiling still dominates.
   DECLINED as new: 125.1.5 #1 is bob-cli-jn (+1 added). 125.1.1 #4 is bob-cli-zb, and docs-check passes again since 125.1.2 #6.

5. INTEGRATION. Reviewed the bob-cli and Mac Capture commits since 6ba5590d. New test targets join the lanes by themselves. mac-build.yml keeps its own retry. Nothing else needed a change. No epic symbols; bob-cli has no symvision recipe.

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-125.1.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-125.1.land/README.md) | [bob-cli-125.1](bob-cli-125.1.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli--plans | [`bob-cli--plans@b50ec43`](https://github.com/bobs-org/bob-cli--plans/commit/b50ec43ba59da1f9a919acee658c34c30ff79137) | docs(plans): mark shorter\_ci\_waits done | [bob-cli-125.1](bob-cli-125.1.md) | 2026-12-22 14:23:23 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-11y.land--3][1] | See whether CI queue/rate-limit trouble is already recorded | 1 |
| read-by | [agent:bob-cli-121.land--1][2] | Check whether the watcher's rate-limit handling belongs to this active epic | 1 |
| read-by | [agent:bob-cli-125.1.2--2][3] | Check how the epic treats lost runners and rerun evidence | 1 |
| read-by | [agent:bob-cli-125.1.6--1][4] | Check the epic notes for the 90 minute deadline follow-up | 1 |
| read-by | [agent:research.bob-cli-13a.cdx][5] | Extract child names and states from the epic family JSON envelope | 3 |
| read-by | [agent:research.bob-cli-13a.cld][6] | Reconstruct Mac CI waits for bob-cli-13a | 2 |
| read-by | [agent:research.bob-cli-13a.final][7] | Check overlapping CI waits epic status and notes | 1 |
| read-by | [agent:research.bob-cli-13a.gem][8] | Investigate macOS CI waiting times for bob-cli-13a | 2 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-11y.land.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-121.land.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-125.1.2.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-125.1.6.md
[5]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.bob-cli-13a.cdx/README.md
[6]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.bob-cli-13a.cld/README.md
[7]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.bob-cli-13a.final/README.md
[8]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.bob-cli-13a.gem/README.md

<!-- sase:referenced-by:end -->
