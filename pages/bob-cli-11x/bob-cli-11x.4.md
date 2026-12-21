# Bead: bob-cli-11x.4 — Execute backward draft edges

[Bead Pages](../README.md) / [bob-cli-11x](README.md) / bob-cli-11x.4

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.7f.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.research.7f.plan.md) · **Assignee:** `bob-cli-11x.4` · **Size:** medium
**Created:** 2026-12-21 08:39:35 EST · **Closed:** 2026-12-21 16:52:52 EST
**Plan:** [202612/same\_capture\_dependencies.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/same_capture_dependencies.md)

## Description

backward-edges: wire the DraftTargetTable into the batch planner. Reserve explicit IDs early, mint IDs for referenced tasks, and record each item's staged identity. Run backward edges through the unchanged writers, add the no-vault fast path and preview JSON, and prove byte-equivalence to explicit locators.

## Notes

[2026-12-21T21:52:29Z · bob-cli-11x.4] PROPOSED FOLLOW-UP: just docs-check fails identically on the clean base tree (docs/develop/plugins/plugin-apis.md and docs/reference/plugins/bob-navigation-hotkeys.md over word budget); needs a docs-budget pass, unrelated to backward-edges.

[2026-12-21T21:52:35Z · bob-cli-11x.4] PROPOSED FOLLOW-UP: CLI test highlights::diagrams::highlights_create_live_svg_pdf_keeps_foreign_object_label fails identically on the clean base tree (live SVG renders 0 of 1 with an Image-not-printable placeholder); needs an environment/tooling look, unrelated to backward-edges.

[2026-12-21T21:52:52Z · bob-cli-11x.4] Backward draft edges execute: pre-pass resolves refs (invalid diagnostics, cycle check, then local_ref_forward_unsupported for forward refs), explicit IDs reserved before any mint, locally-referenced plain tasks mint deterministic IDs at birth, staged occurrence-to-identity map rewrites backward edges to pre-resolved vault locators through unchanged writers, JSON gains in_draft/draft_item with human previews reading 'this capture', and newborn-only batches skip the vault graph (5-item &- dry-run: 0 graph builds). Verified: 6 new lib tests + 8 new CLI oracle tests (byte-identical to explicit locators for &/*/~//~~ previous+anchor forms, forward refusals leave files untouched), full lib suite 10591 passed, full CLI suite 5325 passed (1 pre-existing highlights PDF failure, fails on clean base too), fmt+clippy gates clean, just docs-gen run, dry-run lanes within 150ms budget with no A/B regression. Two pre-existing failures recorded as PROPOSED FOLLOW-UP notes.

## Dependencies

- **Depends on:** [bob-cli-11x.2](bob-cli-11x.2.md) ✓ · ⧖ 2026-12-21
- **Depends on:** [bob-cli-11x.3](bob-cli-11x.3.md) ✓ · ⧖ 2026-12-21
- **Blocks:** [bob-cli-11x.6](bob-cli-11x.6.md) ✓ · ⧖ 2026-12-21

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-11x.4](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-11x.4/README.md) | [bob-cli-11x.4](bob-cli-11x.4.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`9921b5d`](https://github.com/bobs-org/bob-cli/commit/9921b5d7e78fc8be30fb69a14c3bd0c73eb0ad86) | feat(capture)!: resolve backward draft edges in batch planner | [bob-cli-11x.4](bob-cli-11x.4.md) | 2026-12-21 17:13:18 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-11x.4][1] | final scope check before closing backward-edges phase | 2 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-11x.4/README.md

<!-- sase:referenced-by:end -->
