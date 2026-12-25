# Bead: bob-cli-15m.1.4 — Obsidian label stage, naming question, and manager

[Bead Pages](../README.md) / [bob-cli-15m.1](bob-cli-15m.1.md) / bob-cli-15m.1.4

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.bob-cli-15m.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.research.bob-cli-15m.plan.md) · **Assignee:** `bob-cli-15m.1.4` · **Size:** medium
**Created:** 2026-12-23 23:46:41 EST · **Closed:** 2026-12-24 03:43:16 EST
**Plan:** [202612/described\_relation\_labels.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/described_relation_labels.md)

## Description

stage: give the Obsidian label stage two-line rows and the naming question, show meanings on Links stage badges, and add missing flags and a Describe action to the Relation labels manager.

## Notes

[2026-12-24T08:42:53Z · bob-cli-15m.1.4] PROPOSED FOLLOW-UP: Esc in the relation-label list closes the whole card in real Obsidian — the footer says "esc back to list", but Obsidian hands Escape to the modal onEscapeKey before the field, and BulletPropertyPickerModal.onEscapeKey (bob-navigation-hotkeys src/340-picker-core.js) has no branch for the relation-label stage, so handleKeydown never sees it. Confirmed in a scratch Obsidian; predates this phase. The new naming question has its own branch and goes back correctly.

[2026-12-24T08:43:01Z · bob-cli-15m.1.4] PROPOSED FOLLOW-UP: a one-off (Ctrl+D) relation label loses its one-off flag when a merge or move label resumes after the New block ID prompt — seen by reading the resume path in bob-navigation-hotkeys, not reproduced; predates this phase. Ordinary links keep the flag through that prompt now.

[2026-12-24T08:43:09Z · bob-cli-15m.1.4] For later phases: Ledger Tools api.relationLabels gained meaning(label) (documented in docs/develop/plugin-apis.md). Label rows keep the "⛓ moves dependents" badge text because the shared vectors pin it. The bob installed on athena has no `relations describe` yet, so until the release train ships it the live vault takes the fallback: it links and says the label still needs a description.

[2026-12-24T08:43:16Z · bob-cli-15m.1.4] Label stage, naming question, badge hover, manager Describe action, and rename note are done in bob-plugins (bob-navigation-hotkeys 2.128.1, bob-ledger-tools 1.208.2) with docs. Verified: build and validate pass; unit suite 14363 tests, 0 fail, 8 skipped (later CSS-only edit rechecked with 850 related tests); perf 66/66; docs:check passes; a scratch real Obsidian with a describe-capable bob, at desktop and phone width, in light and dark: rows keep one height, Return saves and links, Ctrl+D hides, Tab uses the suggestion, Esc and Back leave cleanly, the manager describes. Raised the navigation bundle ceiling per its policy. bob plugins sync ran without force.

## Dependencies

- **Depends on:** [bob-cli-15m.1.3](bob-cli-15m.1.3.md) ✓ · ⧖ 2026-12-23
- **Blocks:** [bob-cli-15m.1.6](bob-cli-15m.1.6.md) ✓ · ⧖ 2026-12-23

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-15m.1.4](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-15m.1.4/README.md) | [bob-cli-15m.1.4](bob-cli-15m.1.4.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-plugins | [`bob-plugins@699a815`](https://github.com/bobs-org/bob-plugins/commit/699a815a8cc134d2f1fd3a0eb3e6c9bf0d328c02) | feat(relations): show what a label means and ask for new ones | [bob-cli-15m.1.4](bob-cli-15m.1.4.md) | 2026-12-24 03:44:05 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-15m.1.4][1] | Need the phase scope and design file | 3 |
| read-by | [agent:bob-cli-15m.1.7][2] | Check what earlier phases landed and noted | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-15m.1.4/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-15m.1.7/README.md

<!-- sase:referenced-by:end -->
