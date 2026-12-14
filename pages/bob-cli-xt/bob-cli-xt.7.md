# Bead: bob-cli-xt.7 — The \`=\` editor on prose notes

[Bead Pages](../README.md) / [bob-cli-xt](README.md) / bob-cli-xt.7

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.6m.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.research.6m.plan.md) · **Assignee:** `bob-cli-xt.7` · **Size:** medium
**Created:** 2026-12-13 20:24:15 EST · **Closed:** 2026-12-13 22:31:58 EST
**Plan:** [202612/prose\_snapshots.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/prose_snapshots.md)

## Description

prose_editor: Make `=` on a prose note open a real Prose editor (Title, Summary, Lives under, Section numbers) behind props_prose_contract_v1, and fix the trap that types into a missing title.

## Notes

[2026-12-14T03:31:58Z · bob-cli-xt.7] Implemented the Prose = editor route with exact props_prose_contract_v1 gating, four Prose settings, missing-title-safe old-Bob fallback, guarded section-number formatting, and prose-aware parent validation. Verified 75 focused tests, build/build:check, docs:check, docs inventory, diff check, and synced bob-ledger-tools plus bob-navigation-hotkeys to the vault; epic-symbol check found no entries.

## Dependencies

- **Depends on:** [bob-cli-xt.3](bob-cli-xt.3.md) ✓ · ⧖ 2026-12-13
- **Blocks:** [bob-cli-xt.9](bob-cli-xt.9.md) ✓ · ⧖ 2026-12-13

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-xt.7](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-xt.7/README.md) | [bob-cli-xt.7](bob-cli-xt.7.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-plugins | [`bob-plugins@a8e1ae0`](https://github.com/bobs-org/bob-plugins/commit/a8e1ae05fba7c393a2385924e3c74a2ef39918c3) | feat(prose): add typed Prose property editor | [bob-cli-xt.7](bob-cli-xt.7.md) | 2026-12-13 22:33:14 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-xs.land][1] | Check follow-ups touching shared Prose Card surfaces | 1 |
| read-by | [agent:bob-cli-xt.7][2] | Inspect recorded phase notes before deciding what remains | 2 |
| read-by | [agent:bob-cli-xt.9][3] | check dependency state for snapshot_sheet | 1 |
| read-by | [agent:ir--code][4] | Check child notes for the same bob-plugins test failures | 2 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-xs.land.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-xt.7/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-xt.9/README.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.ir.md

<!-- sase:referenced-by:end -->
