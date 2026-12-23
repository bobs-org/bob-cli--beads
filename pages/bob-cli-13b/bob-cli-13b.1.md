# Bead: bob-cli-13b.1 — Run Mac Capture CI on one Mac instead of three

[Bead Pages](../README.md) / [bob-cli-13b](README.md) / bob-cli-13b.1

**Status:** ◐ in_progress · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.research.bob-cli-13a.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.research.bob-cli-13a.plan.md) · **Assignee:** `bob-cli-13b.1` · **Size:** medium
**Created:** 2026-12-22 13:25:30 EST
**Plan:** [202612/mac\_ci\_wait\_loops.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/mac_ci_wait_loops.md)

## Description

one-mac: put the build, both test shards, and the package checks in one macos-26 job, move the script tests to Linux, and update the gate file and docs.

## Notes

[2026-12-22T18:42:51Z · bob-cli-13b.1] PROPOSED FOLLOW-UP: Mac Capture lint never fails on style — ci.yml runs `swift-format lint` without `--strict`, so style findings are warnings and the step passes. Green master run 51054118440 printed 10,218 warnings (6,783 Indentation, 1,559 AddLines, 1,473 LineLength). Only a file that does not parse turns the step red (checked with swift-format 6.3.0 on the mac). Predates this epic and was left alone, because --strict would fail on existing files. Options: lint only changed lines with --strict, or record the current findings as a baseline.

[2026-12-22T18:43:11Z · bob-cli-13b.1] one-mac progress: ci.yml, ci-gate.json, docs/develop/ci.md, AGENTS.md and the test-shard-1.txt comment are edited in bob-mac-capture (uncommitted, carried by the monitor). All five Python suites and just docs-check pass. The plan asks the probe for a badly formatted line, but that only warns (see the follow-up above), so the probe uses an unparsable Swift file outside every target to turn lint red. Next: precommit gate and probe run side by side, then add their times to the docs, commit, and run --landed.

[2026-12-23T01:44:39Z · bob-cli-13b.1--1] one-mac verification: PRECOMMIT PASS — run https://github.com/bobs-org/bob-mac-capture/actions/runs/51139725107 (snapshot ac93f84e, tree f259c340) passed every required step on attempt 3; Compare shards: all 7049 discovered tests ran exactly once (shard 1: 1118, shard 2: 5931); test-shard-1, test-shard-2 and render-fixtures kept 14 days. The live gate had exited 2 at 20:55 UTC because a spent GitHub quota read as a failed login, but the run went on to green; Scripts/macos-ci-check then verified it for the same tree and exited 0. PROBE AS DESIGNED — run https://github.com/bobs-org/bob-mac-capture/actions/runs/51139723189: Test (1/2) failed only on testOneMacProbeFails, Test (2/2) passed, Compare shards skipped, lint failed, Bundle and later steps skipped. A third run, 51171795624, got no Mac (two misses, then the 4 h limit). All three ci/precommit branches are gone. After that pass, master ce274e64 was merged in: ci.yml gained test_fake_bob_locks.py in the Linux scripts job, and docs/develop/ci.md gained the timings. On the merged files all six Python suites and all ten docs-check gates pass locally. Remaining: land, then --landed.

[2026-12-23T01:44:56Z · bob-cli-13b.1--1] PROPOSED FOLLOW-UP: docs-check fails on a busy host before it finishes — bob-docs gives `cargo build --locked --bin bob` 10 minutes (tools/docs/bob_docs/sandbox.py in bob-cli), and that includes waiting for an apollo-rustc-wrapper compile slot. On 2026-12-23 it waited over 7 minutes for a slot and exited 2 after seven gates had passed; the same build alone took 10m17s. Setting BOB_BIN to a prebuilt binary avoids it. Options: raise the limit, or do not count slot waits.

## Dependencies

- **Blocks:** [bob-cli-13b.3](bob-cli-13b.3.md) ◐ · ⧖ 2026-12-22
- **Blocks:** [bob-cli-13b.4](bob-cli-13b.4.md) ◐ · ⧖ 2026-12-22

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-13b.1](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-13b.1.md) | [bob-cli-13b.1](bob-cli-13b.1.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-mac-capture | [`bob-mac-capture@800664b`](https://github.com/bobs-org/bob-mac-capture/commit/800664b426b29a4feded9fe815aa47fbfa73f601) | ci: run every Mac check in one macOS job | [bob-cli-13b.1](bob-cli-13b.1.md) | 2026-12-22 20:45:55 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-125.1.land][1] | Map leftover issues onto this phase | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-125.1.land/README.md

<!-- sase:referenced-by:end -->
