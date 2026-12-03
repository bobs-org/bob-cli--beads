# Bead: bob-cli-t1.6 — Cached dependency-task facts and opt-in open-first task payloads

[Bead Pages](../README.md) / [bob-cli-t1](README.md) / bob-cli-t1.6

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.1j0](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.1j0.md) · **Assignee:** `bob-cli-t1.6` · **Size:** medium
**Created:** 2026-12-02 09:13:15 EST · **Closed:** 2026-12-02 12:38:20 EST
**Plan:** [202612/capture\_panel\_latency.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/capture_panel_latency.md)

## Description

task-facts: back capture_dependency_tasks::discover (&, ~, *, !, ((, closed Go To) with a per-note vault_cache namespace that capture-complete populates and bob __complete only reads, resolving bob-cli-sl. Build dependency_graph from those facts, skip done/ on open-only lanes, and add an opt-in open-first payload with a closed-history request, leaving the default bytes unchanged.

## Notes

[2026-12-02T16:32:23Z · bob-cli-t1.6] PROPOSED FOLLOW-UP: Restore the existing `just check` baseline by fixing strict-Clippy errors in untouched `pomodoro_themes`, `capture_drawers`, and `relation_labels` files; bob-cli-t1.6 also found no matching active task bead.

[2026-12-02T16:32:30Z · bob-cli-t1.6] PROPOSED FOLLOW-UP: Bring existing docs-check pages under their word caps: docs/develop/plugins/validation.md is 9,268/8,000 words and docs/reference/capture-syntax.md is 6,056/6,000; neither page was changed here, and no matching active task bead was found.

[2026-12-02T17:38:20Z · bob-cli-t1.6--4] Verified 2026-12-02 on athena. `cargo test --lib native::capture_dependency_tasks::tests`: 13 passed, 0 failed; release build succeeded. One `bench_capture --json` invocation, 5 samples after 1 warmup per binary/lane; each lane used identical argv and matched row counts and stdout_bytes. p50/p95 ms and payload bytes, installed bob -> release bob: complete-amp 228.833/238.045 -> 124.337/133.383 ms, 2,438,142 bytes; complete-star 354.148/355.890 -> 93.838/94.778 ms, 261,271 bytes; complete-bang 208.811/213.039 -> 94.974/98.717 ms, 277,135 bytes; complete-tilde 369.904/373.084 -> 132.331/150.993 ms, 2,548,706 bytes; complete-wikilink-task 223.327/226.038 -> 134.148/141.376 ms, 2,819,570 bytes. Both existing PROPOSED FOLLOW-UP notes preserved. Re-read t1.13 confirmed open-first handoff (-O for &, ~, ~~, ((; lazy -C history; older-Bob fallback); `epic-symbols` reported no leftovers.

## Dependencies

- **Blocks:** [bob-cli-t1.13](bob-cli-t1.13.md) ✓ · ⧖ 2026-12-02
- **Blocks:** [bob-cli-t1.14](bob-cli-t1.14.md) ◐ · ⧖ 2026-12-02
- **Depends on:** [bob-cli-t1.3](bob-cli-t1.3.md) ✓ · ⧖ 2026-12-02
- **Blocks:** [bob-cli-t1.7](bob-cli-t1.7.md) ✓ · ⧖ 2026-12-02

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-t1.6](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-t1.6.md) | [bob-cli-t1.6](bob-cli-t1.6.md) | 2 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`c8974a5`](https://github.com/bobs-org/bob-cli/commit/c8974a5f3220e8a3145d6fbbd71804de8c347d15) | feat(capture): cache dependency facts and add open-first results | [bob-cli-t1.6](bob-cli-t1.6.md) | 2026-12-02 11:35:11 EST |
| bob-cli | [`73ad962`](https://github.com/bobs-org/bob-cli/commit/73ad962f2f8c3b3eea8aa9cf65fbfeed81aca8fb) | test(capture): tolerate cache write contention in warm-cache test | [bob-cli-t1.6](bob-cli-t1.6.md) | 2026-12-02 12:18:22 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-t1.6--2][1] | Review phase scope, current notes, and verification evidence before final close | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-t1.6.md

<!-- sase:referenced-by:end -->
