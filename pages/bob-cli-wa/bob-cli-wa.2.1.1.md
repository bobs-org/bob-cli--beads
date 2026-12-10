# Bead: bob-cli-wa.2.1.1 — Durable book birth inputs and chapter source storage

[Bead Pages](../README.md) / [bob-cli-wa.2.1](bob-cli-wa.2.1.md) / bob-cli-wa.2.1.1

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-wa.2](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-wa.2.md) · **Assignee:** `bob-cli-wa.2.1.1` · **Size:** medium
**Created:** 2026-12-09 12:35:50 EST · **Closed:** 2026-12-09 13:02:46 EST
**Plan:** [202612/book\_project\_birth.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/book_project_birth.md)

## Description

inputs: implement shared source selection, validated content-addressed chapters.json storage, and durable host-local birth intent so queued intake retains authored outlines and whole-book mode. Reuse the landed BookOutline model.

## Notes

[2026-12-09T18:02:46Z · bob-cli-wa.2.1.1] Implemented typed automatic/authored/whole-book requests and route-constrained source selection; added deterministic, validated write-once chapters.json storage with stored-ID preservation and safe pointers; added atomic versioned host-local pending intent keyed by canonical vault, target, and full PDF SHA-256; routed PDF and Audible outline previews through the shared selector. Verified: cargo test --lib native::books -- --nocapture (36 passed), cargo fmt --check, git diff --check, and sase bead epic-symbols bob-cli-wa.2.1.1 (none). Existing unrelated duplicate-test-attribute and noop-clone warnings remain.

## Dependencies

- **Blocks:** [bob-cli-wa.2.1.2](bob-cli-wa.2.1.2.md) ✓ · ⧖ 2026-12-09

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-wa.2.1.1](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-wa.2.1.1/README.md) | [bob-cli-wa.2.1.1](bob-cli-wa.2.1.1.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`7ff6ccc`](https://github.com/bobs-org/bob-cli/commit/7ff6cccdbeefeb75ec4027901ab2984c5834ebf2) | feat(books): add durable book birth inputs | [bob-cli-wa.2.1.1](bob-cli-wa.2.1.1.md) | 2026-12-09 13:04:17 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-wa.2.1.1][1] | Need the phase scope, design file, decisions, and prior work notes before proceeding | 3 |
| read-by | [agent:bob-cli-wa.2.1.land][2] | Need the child scope and notes | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-wa.2.1.1/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-wa.2.1.land.md

<!-- sase:referenced-by:end -->
