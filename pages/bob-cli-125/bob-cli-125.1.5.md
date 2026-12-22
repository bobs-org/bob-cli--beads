# Bead: bob-cli-125.1.5 — Shorten SASE Full CI and clarify when a manual run counts

[Bead Pages](../README.md) / [bob-cli-125.1](bob-cli-125.1.md) / bob-cli-125.1.5

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-125--review](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-125.md) · **Assignee:** `bob-cli-125.1.5` · **Size:** large
**Created:** 2026-12-21 21:02:48 EST · **Closed:** 2026-12-21 23:21:11 EST
**Plan:** [202612/shorter\_ci\_waits.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/shorter_ci_waits.md)

## Description

sase-full-ci: plan the SASE change that shards the slow test legs and lets a dispatched exact-commit run count as Full CI evidence.

## Notes

[2026-12-22T04:21:00Z · bob-cli-125.1.5--code] PROPOSED FOLLOW-UP: SASE test depends on checkout path length — tests/test_commit_workflow_publication_outcomes.py::test_publication_without_target_warns_but_keeps_primary_successful asserts that the full checkout path appears in console output, but a long path is line-wrapped in the middle and the test's whitespace join leaves a space inside it. Reproduced without this phase's changes: clean base 09ca987b92 passes at a 23-character path and fails at a 127-character one. It fails in nested agent checkouts such as sase/repos/external/projects/sase.

[2026-12-22T04:21:05Z · bob-cli-125.1.5--code] PROPOSED FOLLOW-UP: SASE test fails only under coverage — tests/ace/tui/test_agent_hijack_roster_offload.py::test_scheduled_decision_canonicalizes_paths_on_the_hijack_worker raises MainThreadFsViolation (main-thread os.stat/os.lstat in a guarded block) when run with --cov. It failed twice on clean base 09ca987b92 with local Python 3.14 and passes without --cov. Not tried on Python 3.12, which is the version Full CI runs with coverage, so check the first hosted 3.12 shards for it.

[2026-12-22T04:21:11Z · bob-cli-125.1.5--code] Implemented plan:202612/shard_sase_full_ci.md in the SASE repo. Local verification only; no hosted Full CI run has used this change yet.

What changed: full.yml passes caller-job: full, and ci.yml gains a test-shard job (3.12 in 4 coverage shards, 3.13 in 2, 3.14 in 2). test (3.12|3.13|3.14) stay the single verdicts: for Full CI they merge sessions, coverage and timings through the new tools/full_ci_shards, which fails closed on missing, duplicate, stale or mismatched shards. PR and qualify-ci runs stay unsharded. release-qualification.json and the release evaluator are unchanged. Sharding/timings docs and the pinned-SHA waiting procedure are written.

Local results (base 09ca987b92, Python 3.14):
- sase tool run -k check, run 77326d6aebdad678cb506a7ac2b38fdc: exit 1. The selector escalated to the full suite: 68,837 passed, 22 skipped, 1 failed. Both failed stages predate this change: the test is the path-length failure in the follow-up note, and the test-waits lint finding (tests/main/test_artifact_cli_resolve.py:684) is already fixed on origin/master by 65c9f73fcf. All other stages passed, including mypy, symvision and docs build + links.
- Focused tests for sharding, run_pytest, workflow contracts, evidence, qualification transport and release metrics: all pass. actionlint on full.yml is clean; ci.yml has one older SC2086 finding on a line not touched.
- Partition on this revision: 6,278 non-visual files, 1570/1570/1569/1569 for four shards and 3139/3139 for two.
- Four real coverage shards (1/160 to 4/160) combined with no problems, and the combined data equals the union of the inputs. HTML, XML and text reports took 136, 88 and 58 s on a loaded machine, so the merge runs them side by side.

For the land agent (hosted verification still to do): after the SASE commit is on master, dispatch or wait for Full CI on that exact SHA using "Waiting for one commit" in docs/contribute/release-train.md. Record SHA, run URL, queue and wall time, per-shard file/test counts and durations, slowest job, combined coverage, the master timings artifact and the three test verdicts, and compare them with the figures in plan:202612/shorter_ci_waits.md.

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-125.1.5](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-125.1.5.md) | [bob-cli-125.1.5](bob-cli-125.1.5.md) | 0 |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-125.1.5--code][1] | Confirm the close and notes landed | 3 |
| read-by | [agent:research.bob-cli-13a.gem][2] | Investigate macOS CI waiting times for bob-cli-13a | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-125.1.5.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.bob-cli-13a.gem/README.md

<!-- sase:referenced-by:end -->
