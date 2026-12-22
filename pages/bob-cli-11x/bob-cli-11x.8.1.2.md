# Bead: bob-cli-11x.8.1.2 — Resolve project rows in the shared draft graph

[Bead Pages](../README.md) / [bob-cli-11x.8.1](bob-cli-11x.8.1.md) / bob-cli-11x.8.1.2

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-11x.8](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-11x.8.md) · **Assignee:** `bob-cli-11x.8.1.2` · **Size:** medium
**Created:** 2026-12-21 18:48:29 EST · **Closed:** 2026-12-21 22:27:10 EST
**Plan:** [202612/project\_bullet\_relationships.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/project_bullet_relationships.md)

## Description

targets: Give residents stable occurrences alongside top-level items. Resolve adjacency, anchors, cycles and spans in editor and execution. Expose additive parse metadata and keep unimplemented writes fail-closed.

## Notes

[2026-12-22T03:26:50Z · bob-cli-11x.8.1.2] HANDOVER for dependencies/relations/picker: DraftTargetTable (capture_language/draft_refs.rs) holds one node per item plus one per first-level project bullet, keyed by DraftOccurrence {item, sub_bullet}. DraftProject::new is the one row mapping; editor, execution and completion all use it, and resolve_all is the one resolver. In plan.rs, draft_local_pre_pass keeps every edge that touches a row out of locally_referenced, forward_blocked and forward_edges, and records the first such modifier (including a top-level &^row) in unwired_row_relationship, which feeds the single gate refuse_unwired_row_relationships. Still open: (1) prepare_move_choice splices sub-bullets after the pre-pass, which shifts sub_bullet indexes, so remap occurrences or resolve after it; (2) row IDs are not yet in explicit_reserves; (3) closed or canceled checkbox rows are not checked lexically; (4) an existing-task selection of a row born in the same draft (@home_trip+a) is a separate occurrence; (5) the picker lists items only, not rows; a row title_span end is where a suggested ID would go.

[2026-12-22T03:26:56Z · bob-cli-11x.8.1.2] PROPOSED FOLLOW-UP: capture-complete -D disables every in-draft task below the cursor — rows_from_parse in capture_complete/draft_candidates.rs requires parsed_target.start == target.start after inserting the reference, but inserting text above a target always moves it, so the row reports "the draft edit did not preserve the task identities". Reproduces on clean base e94d406e: capture-complete -D -c 13 on "@home Owner &", blank line, "Later @home^later". The epic picker phase will hit this first. Compare against the start shifted by the earlier edits.

[2026-12-22T03:27:02Z · bob-cli-11x.8.1.2] Docs gates still red without this phase: just docs-check stops at two pages over the 6000-word cap (bob-ledger-tools.md, bob-navigation-hotkeys.md), then glossary.md and develop/decisions.md generated drift, then the decisions.md link to docs/block-id-prompt.md. Already filed as a PROPOSED FOLLOW-UP on bob-cli-11x.8.1.1 (note 2); capture-panel.md is now under the cap. The agent-test failures in note 1 there are fixed upstream by 6ba5590d.

[2026-12-22T03:27:10Z · bob-cli-11x.8.1.2] New project task rows are now nodes in the shared draft graph. Both parsers resolve - and ^id to and from rows through one function, with adjacency, per-note duplicate IDs, ambiguity, self edges and cycles (including a project waiting on its own work). capture-parse adds optional owner_sub_bullet and resolved_sub_bullet; schema stays 1, grammar stays 54. Live capture and dry-run still refuse any link to or from a row with project_relationships_unsupported and write nothing. Two items creating the same project note, or an ID clash with a row, now carry code duplicate_capture_block_id and keep exit 1. Verified: with this patch applied on origin/master d68ca210, all 17026 tests pass and fmt and the clippy gate are clean. In the workspace at e94d406e, 16985 pass and the same 18 tests fail as on the clean base. New: 16 resolver tests, 4 completion tests, 3 CLI tests, including parse, dry-run and submit agreeing on 18 refused drafts with files unchanged. Docs build, link check, tutorial and media pass; docs-check stops at failures the base also has (noted). p95 over 40 runs is level with base: parse 10 to 12 ms, pickers 42 to 48 ms, project dry-run 79 ms.

## Dependencies

- **Depends on:** [bob-cli-11x.8.1.1](bob-cli-11x.8.1.1.md) ✓ · ⧖ 2026-12-21
- **Blocks:** [bob-cli-11x.8.1.3](bob-cli-11x.8.1.3.md) ✓ · ⧖ 2026-12-21

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-11x.8.1.2](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-11x.8.1.2/README.md) | [bob-cli-11x.8.1.2](bob-cli-11x.8.1.2.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`7b06d79`](https://github.com/bobs-org/bob-cli/commit/7b06d795069bcaabc84a9b6ff8fe1c79f5628325) | feat(capture): resolve draft references to and from project tasks | [bob-cli-11x.8.1.2](bob-cli-11x.8.1.2.md) | 2026-12-21 22:28:45 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-11x.8.1.2][1] | Check current notes and status before closing | 3 |
| read-by | [agent:bob-cli-11x.8.1.3][2] | Confirm the docs drift is already tracked | 2 |
| read-by | [agent:bob-cli-11x.8.1.5][3] | Sibling phase notes and boundaries for relations phase | 1 |
| read-by | [agent:bob-cli-11x.8.1.6][4] | Need earlier phase handover notes | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-11x.8.1.2/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-11x.8.1.3/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-11x.8.1.5/README.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-11x.8.1.6/README.md

<!-- sase:referenced-by:end -->
