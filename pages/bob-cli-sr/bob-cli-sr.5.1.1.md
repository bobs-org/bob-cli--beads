# Bead: bob-cli-sr.5.1.1 — Prepare plural clip storage and atomic persistence

[Bead Pages](../README.md) / [bob-cli-sr.5.1](bob-cli-sr.5.1.md) / bob-cli-sr.5.1.1

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.bob-cli-sr.5](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-sr.5.md) · **Assignee:** `bob-cli-sr.5.1.1` · **Size:** medium
**Created:** 2026-12-01 14:36:27 EST · **Closed:** 2026-12-01 15:24:15 EST
**Plan:** [202612/capture\_clip\_grammar\_41.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/capture_clip_grammar_41.md)

## Description

clip-plan-storage: replace the single planned clip with an ordered collection throughout capture, commit, and attachment-origin recording; preserve grammar 40 and all current bytes. Test reservation reuse and rollback across several plans.

## Notes

[2026-12-01T20:23:59Z · bob-cli-sr.5.1.1] PROPOSED FOLLOW-UP: clean-tree fmt drift plus 4 unused imports fail the fmt/lint gates on unmodified HEAD files (capture_language/mod.rs re-exports, clip_placement/editor_parse/item/directives formatting); toolchain drift, unrelated to clip-plan-storage

[2026-12-01T20:24:15Z · bob-cli-sr.5.1.1] clip-plan-storage done: PlannedCaptureItem carries ordered clip_plans (0-or-1 in grammar 40) via shared effective_clip_requests/plan_clip_plans helpers; ClipPlan::save_all_refs gives atomic plural save with shared written-set dedup; save_clip_plans and attachment origins updated (origins deduped by saved path). Verified: 3 new plural persistence/rollback tests pass, 60 capture_clip + 192 capture unit tests pass, 2273 capture CLI fixtures pass (grammar-40 bytes unchanged). No epic-symbol entries. Pre-existing fmt/lint drift on untouched HEAD files recorded as PROPOSED FOLLOW-UP.

## Dependencies

- **Blocks:** [bob-cli-sr.5.1.2](bob-cli-sr.5.1.2.md) ✓ · ⧖ 2026-12-01

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-sr.5.1.1](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-sr.5.1.1/README.md) | [bob-cli-sr.5.1.1](bob-cli-sr.5.1.1.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`729ae77`](https://github.com/bobs-org/bob-cli/commit/729ae779e158b1c0faea96efd8b9403ec422acd4) | feat(capture): support plural clip plans with shared save and rollback | [bob-cli-sr.5.1.1](bob-cli-sr.5.1.1.md) | 2026-12-01 15:25:32 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-sr.5.1.1][1] | Need the phase scope and design file | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-sr.5.1.1/README.md

<!-- sase:referenced-by:end -->
