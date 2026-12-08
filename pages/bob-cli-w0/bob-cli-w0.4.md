# Bead: bob-cli-w0.4 — The audiobook Book Dossier layout in the offline renderer

[Bead Pages](../README.md) / [bob-cli-w0](README.md) / bob-cli-w0.4

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.research.8k.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.research.8k.plan.md) · **Assignee:** `bob-cli-w0.4` · **Size:** medium
**Created:** 2026-12-08 11:49:59 EST · **Closed:** 2026-12-08 12:16:20 EST
**Plan:** [202612/audible\_books\_route.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/audible_books_route.md)

## Description

dossier_render: teach web_clip_render.py the `audiobook` payload kind, meaning contract validation plus the book plate, chapter table, overview, provenance footer, CSS, and source view, all covered by adapter self-test fixtures.

## Notes

[2026-12-08T17:16:20Z · bob-cli-w0.4] Added audiobook payload validation, sanitized Book Dossier and source rendering, chapter/overview/provenance layout and CSS, and offline adapter fixture coverage. Verified Python compilation, adapter --self-test (ok; headed check skipped without Xvfb), git diff --check, and no remaining epic symbols.

## Dependencies

- **Blocks:** [bob-cli-w0.5](bob-cli-w0.5.md) ◐ · ⧖ 2026-12-08

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-w0.4](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-w0.4/README.md) | [bob-cli-w0.4](bob-cli-w0.4.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`c511f18`](https://github.com/bobs-org/bob-cli/commit/c511f18fba2d723b5d4188bb0c4620da10c5db15) | feat(web-clip): render audiobook book dossiers | [bob-cli-w0.4](bob-cli-w0.4.md) | 2026-12-08 12:17:57 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-w0.4][1] | Need the phase scope, design file, and prior work notes before implementation | 2 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-w0.4/README.md

<!-- sase:referenced-by:end -->
