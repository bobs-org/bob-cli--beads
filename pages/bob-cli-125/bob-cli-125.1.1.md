# Bead: bob-cli-125.1.1 — Make bob-cli CI able to pass again

[Bead Pages](../README.md) / [bob-cli-125.1](bob-cli-125.1.md) / bob-cli-125.1.1

**Status:** ◐ in_progress · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-125--review](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-125.md) · **Assignee:** `bob-cli-125.1.1` · **Size:** medium
**Created:** 2026-12-21 21:02:47 EST
**Plan:** [202612/shorter\_ci\_waits.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/shorter_ci_waits.md)

## Description

green: get the package under the cap and fix the failing macOS fixtures, agent tests and stale expectations.

## Notes

[2026-12-22T02:37:06Z · bob-cli-125.1.1] Package size: bob-obsidian 0.10.0 is 8,318,063 bytes (was 9,453,341 on master 42dfd969). Headroom is 1,119,121 bytes under the 9 MiB cap and 70,545 bytes under the 8 MiB warning. 257 files left the archive: 236 test-only .rs files and 21 fixtures. The only platform-named one is src/native/file_coordination/macos_tests.rs. package-check now fails on a packaged test-only file and on a missing shipped module for any platform.

[2026-12-22T02:37:30Z · bob-cli-125.1.1] Beyond the listed failures: ebf4c6ef documented existing_sase_block.machine in capture dry runs but never emitted it, which failed inline_machine_marker_readdresses_and_machine_clear_is_safe. Now emitted, in the capture output only; bob agents requests is unchanged. The lint failure in test_live.py did recur (runs 50927359094 and 50945376208): the fixture showed 87/235 for 0.08s while frames are at least 0.1s apart. It now stays 0.4s.

[2026-12-22T02:41:47Z · bob-cli-125.1.1] CI evidence, run 50954699437 on ci/full/bob-cli-125.1.1 (snapshot 712ed598, same files as this turn's commit): package passed in 3m47s, lint passed in 7m25s. test (ubuntu-latest) died with exit 143 and 'The runner has received a shutdown signal' 2m42s into compiling bob-obsidian, with no tests run. That is the known infrastructure failure, and its cause belongs to bob-lanes. GitHub refuses a job rerun while macOS is still queued. Local Linux: all test targets, just lint, fmt, check-scripts, check-release-tools and package-check pass.

[2026-12-22T02:41:53Z · bob-cli-125.1.1] PROPOSED FOLLOW-UP: just docs-check fails on master on the word budget of two pages mounted from bob-plugins (bob-ledger-tools.md 6,029/6,000 and bob-navigation-hotkeys.md 6,026/6,000). Not caused by this phase; bob-cli-122.5 recorded the same budget failure. just docs-build passes.

## Dependencies

- **Blocks:** [bob-cli-125.1.4](bob-cli-125.1.4.md) ◐ · ⧖ 2026-12-21

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-125.1.1](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-125.1.1.md) | [bob-cli-125.1.1](bob-cli-125.1.1.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`6ba5590`](https://github.com/bobs-org/bob-cli/commit/6ba5590ddb27f0965583c35277c5eea53cea3e01) | fix: repair CI and report a target's machine in capture dry runs | [bob-cli-125.1.1](bob-cli-125.1.1.md) | 2026-12-21 21:43:03 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-124--code][1] | Check that it already covers the CI failures seen on master | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-124.md

<!-- sase:referenced-by:end -->
