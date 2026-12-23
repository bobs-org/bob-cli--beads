# Bead: bob-cli-13b.4 — Try Intel Macs for precommit checks

[Bead Pages](../README.md) / [bob-cli-13b](README.md) / bob-cli-13b.4

**Status:** ◐ in_progress · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.research.bob-cli-13a.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.research.bob-cli-13a.plan.md) · **Assignee:** `bob-cli-13b.4` · **Size:** small
**Created:** 2026-12-22 13:25:32 EST
**Plan:** [202612/mac\_ci\_wait\_loops.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/mac_ci_wait_loops.md)

## Description

intel: run five fresh checks on macos-26-intel, adopt it for precommit checks only if they meet the bar, and record the numbers either way.

## Notes

[2026-12-23T07:33:00Z · bob-cli-13b.4] Intel trial started. In bob-mac-capture, ci.yml now picks macos-26 for pushes to master and macos-26-intel for everything else (one runs-on line, uncommitted, on base 300d4f81). A monitor runs five fresh Scripts/macos-ci-check runs on those files, at most two at once, and stops starting new ones after one that does not pass. Its queue limit is 30 minutes instead of 4 hours, because a wait over 5 minutes already misses the bar. Driver, logs and report: /tmp/bob-cli-13b.4/ (trial.sh, report.py, check-N.log). Apple silicon numbers for the same Swift files, from green master run https://github.com/bobs-org/bob-mac-capture/actions/runs/51267252707: 7161 tests (1119 + 6042, 2 skipped by XCTest), 17m26s queue, 34m17s run, 51m44s push to green. Remaining: judge the bar, write docs/develop/ci.md either way, keep or revert ci.yml, land, --landed, close.

## Dependencies

- **Depends on:** [bob-cli-13b.1](bob-cli-13b.1.md) ✓ · ⧖ 2026-12-22
- **Depends on:** [bob-cli-13b.2](bob-cli-13b.2.md) ✓ · ⧖ 2026-12-22

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-13b.4](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-13b.4.md) | [bob-cli-13b.4](bob-cli-13b.4.md) | 0 |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-125.1.land][1] | Map leftover issues onto this phase | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-125.1.land/README.md

<!-- sase:referenced-by:end -->
