# Bead: bob-cli-sr.5.1.2 — Prepare line-owned parsing behind the grammar-40 adapter

[Bead Pages](../README.md) / [bob-cli-sr.5.1](bob-cli-sr.5.1.md) / bob-cli-sr.5.1.2

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.bob-cli-sr.5](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-sr.5.md) · **Assignee:** `bob-cli-sr.5.1.2` · **Size:** medium
**Created:** 2026-12-01 14:36:27 EST · **Closed:** 2026-12-01 16:59:54 EST
**Plan:** [202612/capture\_clip\_grammar\_41.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/capture_clip_grammar_41.md)

## Description

clip-source-anchors: introduce shared source anchors and per-line clip collection, including slots and coded refusals, for execution and editor parsing. Keep the public parser on grammar-40 ownership through one explicit compatibility adapter; test the line-owned representation directly without exposing new syntax.

## Notes

[2026-12-01T21:59:54Z · bob-cli-sr.5.1.2] Line-owned clip collection sits behind one named grammar-40 adapter. Public parse still uses item-wide duplicate copy, folds child %c onto the parent, and drops slots; parse_capture_text_line_owned / parse_for_editor_line_owned keep per-line clips, slots, source identity, and the new coded refusals. ClipAnchor kinds are wire-stable. Verified with just fmt, just lint, and just test (workspace, including 25 clip_source_anchors fixtures).

## Dependencies

- **Depends on:** [bob-cli-sr.5.1.1](bob-cli-sr.5.1.1.md) ✓ · ⧖ 2026-12-01
- **Blocks:** [bob-cli-sr.5.1.3](bob-cli-sr.5.1.3.md) ✓ · ⧖ 2026-12-01

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-sr.5.1.2](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-sr.5.1.2/README.md) | [bob-cli-sr.5.1.2](bob-cli-sr.5.1.2.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`cb610dd`](https://github.com/bobs-org/bob-cli/commit/cb610dd733901afd0b4029a032a8e6bd0c5e173d) | feat(capture): collect line-owned clip source anchors behind a grammar-40 adapter | [bob-cli-sr.5.1.2](bob-cli-sr.5.1.2.md) | 2026-12-01 17:24:49 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-sr.5.1.2][1] | Need JSON for notes, DECISIONS, and remaining fields | 5 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-sr.5.1.2/README.md

<!-- sase:referenced-by:end -->
