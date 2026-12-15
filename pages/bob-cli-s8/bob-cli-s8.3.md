# Bead: bob-cli-s8.3 — bob-cli: x= clock pins (~HHMM), whole-gap picker rows, fill tokens, and off-clock fills

[Bead Pages](../README.md) / [bob-cli-s8](README.md) / bob-cli-s8.3

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.research.6u.linker.w0` · **Assignee:** `bob-cli-s8.3` · **Size:** large
**Created:** 2026-11-30 04:07:06 EST · **Closed:** 2026-11-30 16:19:02 EST
**Plan:** [202611/gap\_time.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202611/gap_time.md)

## Description

clock-pin-fills: turn the reserved four-digit x= suffix into a clock pin whose untyped form fills the whole gap, add whole-gap picker rows, emit fill tokens from the engine, stop pinned fills from consuming placeholders, and make off-clock fills one gesture.

## Notes

[2026-11-30T21:23:58Z · bob-cli-s8.3.1.land] Verified `bob-cli-s8.3`'s `clock-pin-fills` requirements against its approved parent plan and the completed child epic. The final `offclock_fills = links` decision is honored: clock pins create fresh rows at exact-now geometry; retained links determine `[off::]` versus Worked; unlinked and mixed recordings remain Worked; task type and authored history are preserved. Existing whole-gap completion rows and schema-1 fill serialization remain covered by their suites.

The child closes the remaining acceptance gaps with capture-through-CLI coverage for inherited off-clock policy, `#on`, `offclock_types`, unlinked fills, exact clocks, task alias identity/deduplication, legacy target selection and post-append close indexes, complete/park/drop, retained-link clock after drops, dependency and schedule removal, project/ambiguity guards, all-file rollback on a late stack failure, and committed child Work Logs stamped at actual write time. Linked star logs and dot-to-star rewrite parse are covered. `capture-parse` help now locates link ranges in top-level `spans`; JSON output docs describe the lexical clock segment separately from the resolved interval/window. The plan sidecar now records this plan as done.

Final focused suites passed: past 59, rewrite 71, clock 19, past parse 6, past completion 7, day-span fills 3, close logs 16, and Pomodoro links 32; `cargo fmt --all` and `just docs-gen` passed. `just check` is blocked by an unused `BTreeSet` import in `src/native/task_dependencies/moved_tests.rs:11`, reproduced by Clippy in a clean checkout at 392d62ed; that file is unchanged. `just docs-check` reports only the unchanged Mac Capture reference page at 6010/6000 words, reproduced on the clean base; `docs/reference/json-outputs.md` is now within its cap. No `just check-full` was run. `sase bead epic-symbols bob-cli-s8.3` is empty; no `just symvision` recipe exists.

The parent phase is closed as its final child epic landed. Outer epic `bob-cli-s8` remains open for its land agent and sibling phases.

## Dependencies

- **Depends on:** [bob-cli-s8.1](bob-cli-s8.1.md) ✓ · ⧖ 2026-11-30
- **Blocks:** [bob-cli-s8.4](bob-cli-s8.4.md) ✓ · ⧖ 2026-11-30
- **Blocks:** [bob-cli-s8.5](bob-cli-s8.5.md) ✓ · ⧖ 2026-11-30

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-s8.land][1] | Need the child scope and notes | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-s8.land/README.md

<!-- sase:referenced-by:end -->
