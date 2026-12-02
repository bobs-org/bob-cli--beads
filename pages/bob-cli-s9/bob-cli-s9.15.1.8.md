# Bead: bob-cli-s9.15.1.8 — Verify editor parity and tighten measured budgets

[Bead Pages](../README.md) / [bob-cli-s9.15.1](bob-cli-s9.15.1.md) / bob-cli-s9.15.1.8

**Status:** ◐ in_progress · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-s9.15](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-s9.15.md) · **Assignee:** `bob-cli-s9.15.1.8` · **Size:** medium
**Created:** 2026-12-01 16:52:06 EST
**Plan:** [202612/plugin\_editor\_hot\_path.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/plugin_editor_hot_path.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | file:explicit:06185f69398eb2e4dda44b77 | attached via sase artifact create --bead |

_Plus 2 automatic references — see [Referenced By](#referenced-by)._

<!-- sase:links:end -->

## Description

editor-acceptance: integrate coverage, prove viewport and selection correctness in real Obsidian, publish before/after measurements, lower CPU and bundle ceilings, and deploy verified builds.

## Notes

[2026-12-02T02:48:45Z · bob-cli-s9.15.1.8--1] PROPOSED FOLLOW-UP: Fix three reproducible warm-candidate successor regressions tracked by bob-cli-s9.16.1.4 — after the required build, npm test and an isolated rerun of scripts/test-task-status-cycler-successor-wiring.cjs both fail the same 3/59 cases: warm finalize reads b/d.md, SV15 reads map from undefined, and an empty incoming relation edge still triggers an extra source read. These failures are outside editor acceptance.

[2026-12-02T06:28:27Z · bob-cli-s9.15.1.8--6] Editor acceptance remains blocked by the focused all-enabled dependency-edit gesture. Initial monitor yt2zrtgkb6sc and retry kacevyy97sv9 both used fixture date 2026-12-02 and failed with the same postcondition: the picker had one row (selectedIndex 0) and targetIndex -1 after searching for the synthetic dependency target. The exact missing candidate is the open task row 'Bob profiler dependency target' in profiler-other.md, block profiler-dependency-target; scripts/obsidian-perf.cjs and obsidian-perf-support.cjs construct that fixture row. The retained diagnostics intentionally omit row text, so the identity of the one rendered row and the reason the target was omitted are not established. Both runs state that no report was published; the retry JSON and Markdown output paths are absent. Therefore loaded plugin IDs/build identity, report output checks, report fixture provenance and report privacy/sentinel checks have no report evidence and are not accepted. The runner finally closes its CDP client and owned Obsidian process and attempts private scratch cleanup; the retained retry log has no cleanup-failure message, though there is no report teardown section. The repeat profiler and downstream real-Obsidian runners were not run because their report inputs are invalid. Epic-symbols check returned no entries.

## Dependencies

- **Depends on:** [bob-cli-s9.15.1.2](bob-cli-s9.15.1.2.md) ✓ · ⧖ 2026-12-01
- **Depends on:** [bob-cli-s9.15.1.3](bob-cli-s9.15.1.3.md) ✓ · ⧖ 2026-12-01
- **Depends on:** [bob-cli-s9.15.1.4](bob-cli-s9.15.1.4.md) ✓ · ⧖ 2026-12-01
- **Depends on:** [bob-cli-s9.15.1.5](bob-cli-s9.15.1.5.md) ✓ · ⧖ 2026-12-01
- **Depends on:** [bob-cli-s9.15.1.6](bob-cli-s9.15.1.6.md) ✓ · ⧖ 2026-12-01
- **Depends on:** [bob-cli-s9.15.1.7](bob-cli-s9.15.1.7.md) ✓ · ⧖ 2026-12-01

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-s9.15.1.8](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-s9.15.1.8.md) | [bob-cli-s9.15.1.8](bob-cli-s9.15.1.8.md) | 3 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-plugins | [`bob-plugins@027874c`](https://github.com/bobs-org/bob-plugins/commit/027874c055fb90d1153938fb73f2c31cce67af17) | test(perf): expand editor acceptance coverage | [bob-cli-s9.15.1.8](bob-cli-s9.15.1.8.md) | 2026-12-01 21:32:31 EST |
| bob-plugins | [`bob-plugins@5c73a03`](https://github.com/bobs-org/bob-plugins/commit/5c73a03db8809d38b89c100fdddf813f98e405ae) | build(task-status-cycler): refresh generated warm candidate bundle | [bob-cli-s9.15.1.8](bob-cli-s9.15.1.8.md) | 2026-12-01 21:50:15 EST |
| bob-plugins | [`bob-plugins@b39442f`](https://github.com/bobs-org/bob-plugins/commit/b39442f3d760827b064cce30af7b83fa88abf69c) | perf(editor): calibrate measured update budgets | [bob-cli-s9.15.1.8](bob-cli-s9.15.1.8.md) | 2026-12-02 01:00:07 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-s9.15.1.8--1][1] | Need the phase scope, design file, epic decisions, and current notes before continuing | 1 |
| read-by | [agent:bob-cli-s9.15.1.8--3][1] | Review assigned phase acceptance scope and bead state before deciding whether it can be closed | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-s9.15.1.8.md

<!-- sase:referenced-by:end -->
