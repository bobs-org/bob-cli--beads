# Bead: bob-cli-v5.5 — One rebuilt, keyboard-first Parent picker widget

[Bead Pages](../README.md) / [bob-cli-v5](README.md) / bob-cli-v5.5

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.1kn](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.1kn.md) · **Assignee:** `bob-cli-v5.5` · **Size:** medium
**Created:** 2026-12-06 14:46:14 EST · **Closed:** 2026-12-06 17:39:20 EST
**Plan:** [202612/subtrack\_schema\_card.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/subtrack_schema_card.md)

## Description

parent_picker: replace the broken Parent picker with a shared combobox widget (live filter, arrow and Ctrl+N/P highlight, digit codes only on an empty filter, depth-aware candidates) wired through explicit stage hooks, and make `p` a Move stage that previews and saves in two Enters.

## Notes

[2026-12-06T22:39:20Z · bob-cli-v5.5] Parent picker rebuilt as shared combobox + Move stage via explicit stage-kind registry (draft/build/keydown/enter/op); old schemaParentWireCard chain deleted. Verified: 124 unit/card tests pass (choice-pickers, arrange-card, choice-tree, schema-arrange, outline, place-drag, card-shell, descriptions), writer e2e self-test + reparent-only pass with BOB_BIN bob 0.7.0, npm run build/build:check/docs:inventory-check/docs:check green, bob plugins sync deployed. Docs/albums.md documents Move stage + picker keys; manifest bumped to 1.187.14.

## Dependencies

- **Depends on:** [bob-cli-v5.4](bob-cli-v5.4.md) ✓ · ⧖ 2026-12-06
- **Blocks:** [bob-cli-v5.6](bob-cli-v5.6.md) ✓ · ⧖ 2026-12-06

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-v5.5](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-v5.5/README.md) | [bob-cli-v5.5](bob-cli-v5.5.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-plugins | [`bob-plugins@faf4b1a`](https://github.com/bobs-org/bob-plugins/commit/faf4b1a68ee3ef3b9f67b6bc10f8f126cb56a2e5) | feat(albums): rebuild Parent picker as keyboard-first Move combobox | [bob-cli-v5.5](bob-cli-v5.5.md) | 2026-12-06 17:40:41 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-v5.5][1] | Need full bead state including notes and attachments | 2 |
| read-by | [agent:research.8b.cld][2] | Check whether the rebuilt Parent picker widget can be reused for ref reparent | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-v5.5/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.8b.cld/README.md

<!-- sase:referenced-by:end -->
