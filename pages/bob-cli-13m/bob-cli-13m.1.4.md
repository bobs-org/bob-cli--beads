# Bead: bob-cli-13m.1.4 — \`%c\*\` expands in the draft through capture-rewrite

[Bead Pages](../README.md) / [bob-cli-13m.1](bob-cli-13m.1.md) / bob-cli-13m.1.4

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-13m--review](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-13m.md) · **Assignee:** `bob-cli-13m.1.4` · **Size:** medium
**Created:** 2026-12-22 14:48:44 EST · **Closed:** 2026-12-22 19:41:59 EST
**Plan:** [202612/capture\_clip\_modifiers.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/capture_clip_modifiers.md)

## Description

expand-now: add the opt-in rewrite, bullet checks, menu row, timing tests and docs in bob-cli.

## Notes

[2026-12-23T00:41:47Z · bob-cli-13m.1.4] PROPOSED FOLLOW-UP: install_ui EarnedEtaTests.test_seeded_history_shows_bar_range_plan_and_summary fails whenever CARGO_TARGET_DIR is set — every SASE agent has it set, so `just check-scripts` stops at the install_ui suite for agents ("first timed build on athena" instead of "usually"). Fails identically on the clean base fe577bdf; all 159 tests pass with `env -u CARGO_TARGET_DIR`. The sandbox should drop that variable. No open task bead tracks it (bob-cli-rf and bob-cli-i8 are different problems).

[2026-12-23T00:41:53Z · bob-cli-13m.1.4] PROPOSED FOLLOW-UP: `just docs-check` fails on three links to https://bobs-org.github.io/task-todos/ — no page is built for /task-todos (plugin-apis.md:622, task-todo-marks.md:11 and :76, all from the mounted bob-plugins docs). Fails identically on the clean base fe577bdf and also stops every gate after "published URLs". Publish the page or retarget the links in bob-plugins. No open task bead tracks it.

[2026-12-23T00:41:59Z · bob-cli-13m.1.4] `capture-rewrite --cursor N -C/--expand-clip` now expands a `%c[N][!]*` that ends at the cursor, with one clipboard read: bullets when they are proved to capture what `%c` would, a saved clip otherwise. The `%` menu has an "Expand now" row, submit refuses an unexpanded star (`clip_not_expanded`), and the capture grammar is 57 (schema still 1).

Verified on the final tree (athena):
- `cargo test --workspace`: lib 10,865 passed and 6 ignored; cli 5,458 passed; 45 other test binaries and the doctests passed. `cargo fmt --check` clean. Clippy has no errors; the one warning left on a line I touched is the large-`Err` one in clip_sites.rs.
- The starred twin of every draft in the clip_surfaces corpus writes the same notes as its live `%c`, with one read.
- docs: lint, generated drift, strict build, edit links, search, tutorial, media and unit tests pass. `just docs-check` itself fails only on three /task-todos links, the same as on the base commit (follow-up noted).
- `just check-scripts` fails only in one install_ui test, the same as on the base commit, and passes without CARGO_TARGET_DIR (follow-up noted). The later steps were run directly and pass.
- Latency on athena, vault snapshot: rewrite-clip-now p50/p95 18.2/19.9 ms against the 50 ms budget; no existing lane regressed past 20% (figures in docs/develop/capture-performance.md).

Not done: no Mac p95 was measured. No other phase's work was started, and neither authorized memory edit was made; both belong to the record phase.

## Dependencies

- **Depends on:** [bob-cli-13m.1.3](bob-cli-13m.1.3.md) ✓ · ⧖ 2026-12-22
- **Blocks:** [bob-cli-13m.1.5](bob-cli-13m.1.5.md) ✓ · ⧖ 2026-12-22

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-13m.1.4](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-13m.1.4/README.md) | [bob-cli-13m.1.4](bob-cli-13m.1.4.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`8d323e8`](https://github.com/bobs-org/bob-cli/commit/8d323e836cdbc737adbb29b0e9b3e371c4f2d965) | feat(capture): expand a clip in the draft with \`%c\*\` | [bob-cli-13m.1.4](bob-cli-13m.1.4.md) | 2026-12-22 19:43:04 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-13m.1.4][1] | Check which follow-ups are already recorded | 4 |
| read-by | [agent:bob-cli-13m.1.7][2] | Evidence commits and verified behavior for the decision record | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-13m.1.4/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-13m.1.7/README.md

<!-- sase:referenced-by:end -->
