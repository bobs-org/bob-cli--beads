# Bead: bob-cli-wa.5.1.4 — Enable book overwrite routes and complete acceptance tests

[Bead Pages](../README.md) / [bob-cli-wa.5.1](bob-cli-wa.5.1.md) / bob-cli-wa.5.1.4

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-wa.5](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-wa.5.md) · **Assignee:** `bob-cli-wa.5.1.4` · **Size:** medium
**Created:** 2026-12-09 19:18:36 EST · **Closed:** 2026-12-10 01:16:54 EST
**Plan:** [202612/book\_overwrite\_promotion.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/book_overwrite_promotion.md)

## Description

routes: resolve replacement outlines across supported book create routes, enable the existing book flags for overwrite, expose complete human and JSON previews, update inaccurate help, and verify the phase acceptance matrix.

## Notes

[2026-12-10T06:16:54Z · bob-cli-wa.5.1.4] Completed book overwrite routes, PDF/Markdown/Audible source outline selection, progress-preserving catalogs, and human/JSON previews. Verified focused parser, promotion, Markdown/vault-note, Audible, protected catalog, and reconciliation tests; cargo check --tests; just docs-gen; just docs-check (449 passed, one optional-font skip); git diff --check. epic-symbols reported no leftovers.

## Dependencies

- **Depends on:** [bob-cli-wa.5.1.3](bob-cli-wa.5.1.3.md) ✓ · ⧖ 2026-12-09

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-wa.5.1.4](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-wa.5.1.4/README.md) | [bob-cli-wa.5.1.4](bob-cli-wa.5.1.4.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`4aeec60`](https://github.com/bobs-org/bob-cli/commit/4aeec603d745e766b45366af0453aa7e549194bf) | feat(highlights): complete book overwrite support | [bob-cli-wa.5.1.4](bob-cli-wa.5.1.4.md) | 2026-12-10 01:18:16 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-wa.5.1.4][1] | Need the phase scope, notes, and design file before resuming assigned work | 2 |
| read-by | [agent:bob-cli-wa.5.1.land][2] | Need the child scope and notes | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-wa.5.1.4/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-wa.5.1.land.md

<!-- sase:referenced-by:end -->
