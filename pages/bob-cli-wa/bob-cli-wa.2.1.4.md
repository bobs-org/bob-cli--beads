# Bead: bob-cli-wa.2.1.4 — Book creation flags, complete previews, and acceptance

[Bead Pages](../README.md) / [bob-cli-wa.2.1](bob-cli-wa.2.1.md) / bob-cli-wa.2.1.4

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-wa.2](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-wa.2.md) · **Assignee:** `bob-cli-wa.2.1.4` · **Size:** medium
**Created:** 2026-12-09 12:35:51 EST · **Closed:** 2026-12-09 17:53:16 EST
**Plan:** [202612/book\_project\_birth.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/book_project_birth.md)

## Description

cli: add -c/--chapters and -W/--whole-book, wire every books create route and reread, print the shared full birth plan in human and additive JSON dry runs, regenerate CLI documentation, and finish the birth-phase acceptance matrix.

## Notes

[2026-12-09T22:53:06Z · bob-cli-wa.2.1.4] PROPOSED FOLLOW-UP: two capture CLI tests fail identically on the clean base tree (capture::complete_task_types::lead_stays_off_record_routes, capture::record::record_clip_menu_and_parse_expose_record_anchors); same area holds the base-tree fmt drifts and the clippy len-zero at capture_complete/tests/records.rs:1772 — all untouched by the cli phase, toolchain-skew suspected

[2026-12-09T22:53:16Z · bob-cli-wa.2.1.4] cli phase done. Added -c/--chapters (file or - once) and -W/--whole-book to bob ref create with clap conflicts, stdin-ambiguity refusal, and precise exit-2 teaching errors. The parsed request rides CreateOptions through local PDF/Markdown/vault-note/PDF-URL/arXiv/Audible routes when the final effective ref type is books (explicit -t included); article/podcast/collection/meet/attach/overwrite/exact-output paths refuse instead of ignoring. OverwriteRequest carries the typed choice but every overwrite path refuses (temporary wa.5 boundary). Dry runs print the shared full birth plan (project, chapter tasks/edges, ref embed/catalog/source pointer, parent catalog change; -W previews classic) in human and additive book_birth JSON; outlines preserved; dry runs leave vault/queue/store untouched and preview the same collision/parent refusals as writes. Fixed a real acceptance gap: -k keeps now persist pending intent (busy-lock path already did). Verified: 16 new CLI tests in tests/cli/highlights/book_birth.rs, updated books_outline/audiobook expectations, 8 new unit tests; lib highlights_ref 1455 + books 114 + CLI highlights 736 + full CLI 4846 pass; just docs-gen/docs-check pass (also refreshed glossary.md from previously-landed code). Pre-existing failures recorded as PROPOSED FOLLOW-UP (2 capture tests, fmt/lint skew) reproduce identically on the clean base. Handoff for wa.5: OverwriteRequest.book_birth is the preflight seam; overwrite still refuses.

## Dependencies

- **Depends on:** [bob-cli-wa.2.1.3](bob-cli-wa.2.1.3.md) ✓ · ⧖ 2026-12-09

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-wa.2.1.4](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-wa.2.1.4/README.md) | [bob-cli-wa.2.1.4](bob-cli-wa.2.1.4.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`b0a191f`](https://github.com/bobs-org/bob-cli/commit/b0a191f86b84646a41f83ff8a54abadc5bed2838) | feat(ref): add chapters and whole-book birth to ref create | [bob-cli-wa.2.1.4](bob-cli-wa.2.1.4.md) | 2026-12-09 17:54:41 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-wa.2.1.4][1] | scope | 2 |
| read-by | [agent:bob-cli-wa.2.1.land][2] | Need the child scope and notes | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-wa.2.1.4/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-wa.2.1.land.md

<!-- sase:referenced-by:end -->
