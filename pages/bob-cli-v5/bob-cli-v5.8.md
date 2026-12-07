# Bead: bob-cli-v5.8 — Depth-aware pointer drag with an honest drop caret

[Bead Pages](../README.md) / [bob-cli-v5](README.md) / bob-cli-v5.8

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.1kn](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.1kn.md) · **Assignee:** `bob-cli-v5.8` · **Size:** medium
**Created:** 2026-12-06 14:46:14 EST · **Closed:** 2026-12-06 19:54:10 EST
**Plan:** [202612/subtrack\_schema\_card.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/subtrack_schema_card.md)

## Description

depth_drag: let a deliberate horizontal drag offset choose a new depth, with a caret that names the destination parent, legal targets bounded by cycles and the depth cap, and plain vertical drags still confined to siblings.

## Notes

[2026-12-07T00:53:54Z · bob-cli-v5.8] PROPOSED FOLLOW-UP: test-ledger-tools-choice-pickers "Parent action and p key" fails on the clean base tree too (expects All-actions text "Parent", gets "Parent…  p" from the subtrack wrapper); needs a test-or-copy fix outside depth_drag.

[2026-12-07T00:54:00Z · bob-cli-v5.8] PROPOSED FOLLOW-UP: npm run docs:check fails on generated drift (docs/reference/glossary.md needs the applied track-card memory edit regenerated, docs/develop/decisions.md +32 lines) on the clean tree; regen belongs to track_follow_through/acceptance, not depth_drag.

[2026-12-07T00:54:10Z · bob-cli-v5.8] Depth drag ships: deliberate sideways push (>=1 indent step) chooses depth via the outliner rule (row below..row above+1, 16-cap, never into dragged subtree); caret indents and names ↳ parent/↰ top; drops record pending transfers through the one-envelope save (loud when parents change); vertical-only drags stay siblings. Verified: 15 new depth-drag tests green, 72 neighbor tests green, writer e2e self-test with real bob 0.7.0 green (no UNRUN), build:check + docs inventory green, bob plugins sync deployed. Pre-existing, out-of-scope: docs-check generated drift (glossary/decisions regen) and one choice-pickers All-actions text failure, both reproduce on the clean tree and are recorded as PROPOSED FOLLOW-UPs.

## Dependencies

- **Depends on:** [bob-cli-v5.7](bob-cli-v5.7.md) ✓ · ⧖ 2026-12-06
- **Blocks:** [bob-cli-v5.9](bob-cli-v5.9.md) ✓ · ⧖ 2026-12-06

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-v5.8](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-v5.8/README.md) | [bob-cli-v5.8](bob-cli-v5.8.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-plugins | [`bob-plugins@5ba2c58`](https://github.com/bobs-org/bob-plugins/commit/5ba2c580e31e519158744f002e61651221c3bb53) | feat(album-schema): depth-aware pointer drag with an honest drop caret | [bob-cli-v5.8](bob-cli-v5.8.md) | 2026-12-06 19:55:18 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-v5.8][1] | check prior progress notes | 2 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-v5.8/README.md

<!-- sase:referenced-by:end -->
