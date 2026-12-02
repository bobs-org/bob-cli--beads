# Bead: bob-cli-sr.12 — Every clip names its destination

[Bead Pages](../README.md) / [bob-cli-sr](README.md) / bob-cli-sr.12

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.research.72.linker.w0](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.research.72.linker.w0.md) · **Assignee:** `bob-cli-sr.12` · **Size:** medium
**Created:** 2026-12-01 12:12:53 EST · **Closed:** 2026-12-02 11:49:37 EST
**Plan:** [202612/capture\_clip\_line\_owned.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/capture_clip_line_owned.md)

## Description

clip-destinations: the `%c` menu row names where the clip will land ("→ under “Fix issue” · requirement"). Task, Pomodoro, and section block-diff rows that a clip wrote carry additive `clip` provenance, following the merge `origin` precedent. Human output tints them.

## Notes

[2026-12-02T16:48:36Z · bob-cli-sr.12] PROPOSED FOLLOW-UP: Base HEAD c4ae66b4 does not compile (already tracked by bob-cli-sz.1) — draft.rs:1097/1100/1685/1688 call note_goto_query_token/task_goto_query_token unqualified (E0425); this phase diff qualifies them as super::tokens::… so the tree builds; bob-cli-sz.1 should keep or reconcile that fix.

[2026-12-02T16:48:43Z · bob-cli-sr.12] PROPOSED FOLLOW-UP: Three alias tests fail identically on the clean base tree (verified by stashing this phase; tracked by bob-cli-sz.1) — lib native::capture_language::tests::rewrite::rewrite_draft_expands_backslash_directive_alias ("x foo \\" expects ExpandSigilAlias) and tests::alias_tip::sigil_alias_tip_proves_each_positive_row ("x foo %": no tip) still expect the Work Log backslash alias c4ae66b4 made literal; cli capture::rewrite::capture_rewrite_json_stamps_the_alias_on_forward_sigil_aliases row ("#", hash_item_start, "/") feeds a draft with no "/" key.

[2026-12-02T16:48:51Z · bob-cli-sr.12] PROPOSED FOLLOW-UP: just docs-check fails lint on the clean base — docs/reference/capture-syntax.md is over its reference/ word budget (6056 > 6000); this phase does not touch that file. Also, base generated docs were stale vs c4ae66b4 (capture-rewrite.md and glossary.md backslash Work Log sentence); just docs-gen in this phase regenerated them.

[2026-12-02T16:49:37Z · bob-cli-sr.12] Verified: %c menu detail names the destination in %n style (→ <dest> · `%c3` for the last three clips) for every anchor kind (slot, task/note/requirement/Work Log rows, drawer titles, ## sections, existing-task notes/#drawer, notebook top notes, %n %c, close-log entries), falling back to the count hint where %c refuses, computed from the existing editor probe with no extra I/O; task_blocks/pomodoro_blocks/section_blocks rows written by a clip carry clip:{item,site}, forwarded through later same-note edits and settle reordering (new clip_blocks.rs tracker, 7 unit tests); human clip lines tint violet. Every clip_surfaces corpus module plus record.rs asserts menu details and block-row provenance (dry-run == commit). Docs: capture.md Clipboard + JSON reference (clips[], Task/Pomodoro blocks), capture-complete help regenerated via just docs-gen. Checks: cargo fmt --check ok; just lint exit 0 with no warnings on changed lines; cargo test --lib 8733 pass, cargo test --test cli 4581 pass, capture_cache 8 pass; the 3 failing alias tests and the docs-check capture-syntax.md budget lint reproduce identically on the clean base (PROPOSED FOLLOW-UP notes, tracked by bob-cli-sz.1); docs build --strict, links (fragments), urls all OK.

## Dependencies

- **Depends on:** [bob-cli-sr.10](bob-cli-sr.10.md) ✓ · ⧖ 2026-12-01
- **Blocks:** [bob-cli-sr.13](bob-cli-sr.13.md) ✓ · ⧖ 2026-12-01
- **Depends on:** [bob-cli-sr.6](bob-cli-sr.6.md) ✓ · ⧖ 2026-12-01
- **Depends on:** [bob-cli-sr.7](bob-cli-sr.7.md) ✓ · ⧖ 2026-12-01
- **Depends on:** [bob-cli-sr.8](bob-cli-sr.8.md) ✓ · ⧖ 2026-12-01
- **Depends on:** [bob-cli-sr.9](bob-cli-sr.9.md) ✓ · ⧖ 2026-12-01

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-sr.12](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-sr.12/README.md) | [bob-cli-sr.12](bob-cli-sr.12.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`c45aaa5`](https://github.com/bobs-org/bob-cli/commit/c45aaa5fe34de84b31478c3730e01fe123da1b63) | feat(capture): name every clip's destination and stamp clip provenance on block rows | [bob-cli-sr.12](bob-cli-sr.12.md) | 2026-12-02 12:44:38 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-sr.12][1] | Need the phase scope and design file | 2 |
| read-by | [agent:h7][2] | Check status of in-progress phases for the %c user guide | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-sr.12/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.h7/README.md

<!-- sase:referenced-by:end -->
