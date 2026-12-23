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

## Dependencies

- **Blocks:** [bob-cli-13b.3](bob-cli-13b.3.md) ◐ · ⧖ 2026-12-22
- **Blocks:** [bob-cli-13b.4](bob-cli-13b.4.md) ◐ · ⧖ 2026-12-22

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-13b.1](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-13b.1.md) | [bob-cli-13b.1](bob-cli-13b.1.md) | 0 |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-125.1.land][1] | Map leftover issues onto this phase | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-125.1.land/README.md

<!-- sase:referenced-by:end -->
