# Bead: bob-cli-125.1 — Cut the time agents spend waiting on CI

[Bead Pages](../README.md) / [bob-cli-125](README.md) / bob-cli-125.1

**Status:** ◐ in_progress · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-125--review](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-125.md) · **Assignee:** `bob-cli-125.1.land`
**Created:** 2026-12-21 21:02:47 EST
**Plan:** [202612/shorter\_ci\_waits.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/shorter_ci_waits.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202612/shorter_ci_waits.md][1] | derived from the plan's `bead_id:` frontmatter field |

_Plus 3 automatic references — see [Referenced By](#referenced-by)._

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

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-125.1.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-125.1.land/README.md) | [bob-cli-125.1](bob-cli-125.1.md) | 0 |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-11y.land--3][1] | See whether CI queue/rate-limit trouble is already recorded | 1 |
| read-by | [agent:bob-cli-121.land--1][2] | Check whether the watcher's rate-limit handling belongs to this active epic | 1 |
| read-by | [agent:bob-cli-125.1.2--2][3] | Check how the epic treats lost runners and rerun evidence | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-11y.land.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-121.land.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-125.1.2.md

<!-- sase:referenced-by:end -->
