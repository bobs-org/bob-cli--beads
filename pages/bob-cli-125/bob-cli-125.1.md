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

_Plus 2 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--plans/blob/main/202612/shorter_ci_waits.md

<!-- sase:links:end -->

## Description

A Bob Mac Capture gate answers in about 17 minutes instead of 35, bob-cli pushes get a real Linux verdict in about 12 minutes instead of being cancelled, dead macOS runners are retried without an agent turn, and agents avoid repeat waits for the same files.

## Notes

[2026-12-22T07:25:30Z · bob-cli-121.land--1] DISCOVERED ISSUE: second hit of the rate-limit bug already proposed on bob-cli-125.1.3. macos-ci-check in bob-mac-capture stopped watching run 50988998085 at 2026-12-22 06:48:35 UTC, about 30 minutes in, on 'HTTP 403: API rate limit exceeded'. It printed 'gh is not authenticated', exited 1 through the monitor gate and could not cancel the run. The run then finished green at 07:08:46 UTC on the same tree, so the gate reported a failure for a passing change. AUTH_MARKERS contains 'http 403' and classify_gh_error checks it before the transient markers.

[2026-12-22T07:55:40Z · sase-21t.3--6] DISCOVERED ISSUE: the first scheduled SASE Full CI containing the sharding change (44d8f40fdc, phase bob-cli-125.1.5) failed in the new merge step, and will keep failing until fixed. Run https://github.com/sase-org/sase/actions/runs/50993684207 on 449622735053, job 157461926445 'full / test (3.12)': 'shard 3: coverage database measured 30 file(s) outside src/sase'. All 8 shards and test 3.13 and 3.14 are green. Cause: tests/test_check_rebase_imports.py::test_subprocess_count_does_not_scale_with_loaded_modules imports a fake sase package from its tmp repo in-process, coverage source_pkgs=["sase"] records it, and tools/full_ci_shards refuses any file outside src/sase. Running that test file locally with --cov gives the same 30 files. Adding "*/pytest-of-*/**" to the coverage omit list in pyproject.toml drops it to 0 (tested with a temporary config). With the stray files removed, the four real shard databases combine and report 82 against the threshold of 50. Impact: it blocks sase-21t.3, which needs a green scheduled Full CI before the SASE release qualification gate can be answered. sase-21t.3 is requesting a LaunchApproval for a small fix agent, so check for that commit before starting a second fix.

[2026-12-22T09:52:39Z · bob-cli-11y.land--1] DISCOVERED ISSUE: macos-ci-check's 5400 s total deadline includes the time a job waits for a hosted runner, so a busy queue cancels healthy runs. In bob-mac-capture, run 51004333362 was pushed at 07:51:25 UTC on 2026-12-22, its only job got a runner at 08:50:00 (59 minutes queued), and the check hit its deadline and cancelled it at 09:21:39, 32 minutes into the job. Successful runs of the same job that morning took 35 to 37 minutes, so it was about 5 minutes short. The check exited 2, which costs a full rerun and another agent turn. Other runs queued for 15 to 86 minutes before starting. The workaround is BOB_MACOS_CI_TOTAL_SECONDS=14400. Possible fix: count the total deadline from when the required jobs start, with a separate and longer cap on queue time. The parallel jobs in bob-cli-125.1.3 shorten the job but not the queue wait.

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-125.1.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-125.1.land/README.md) | [bob-cli-125.1](bob-cli-125.1.md) | 0 |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-121.land--1][1] | Check whether the watcher's rate-limit handling belongs to this active epic | 1 |
| read-by | [agent:bob-cli-125.1.2--2][2] | Check how the epic treats lost runners and rerun evidence | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-121.land.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-125.1.2.md

<!-- sase:referenced-by:end -->
