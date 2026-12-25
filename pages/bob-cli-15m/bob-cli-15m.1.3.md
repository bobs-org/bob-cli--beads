# Bead: bob-cli-15m.1.3 — Obsidian label mirror, write API, and hover text

[Bead Pages](../README.md) / [bob-cli-15m.1](bob-cli-15m.1.md) / bob-cli-15m.1.3

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.bob-cli-15m.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.research.bob-cli-15m.plan.md) · **Assignee:** `bob-cli-15m.1.3` · **Size:** medium
**Created:** 2026-12-23 23:46:40 EST · **Closed:** 2026-12-24 02:49:02 EST
**Plan:** [202612/described\_relation\_labels.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/described_relation_labels.md)

## Description

mirror: teach Bob Ledger Tools the new event, rules, and vectors, add api.relationLabels.describe, and show the stored direction and meaning when a label pill is hovered or read aloud.

## Notes

[2026-12-24T07:48:25Z · bob-cli-15m.1.3] PROPOSED FOLLOW-UP: Reading view DEPENDS ON rows probably lose their add/remove actions when the Tasks plugin is on — bob-plugins plugins/bob-ledger-tools/src/280-plugin-dependency-render.js passes rowCount: items.length (line 306) and gives up when it differs from the source line count (line 633). Tasks parks a half-rendered li.plugin-tasks-list-item directly in the section div while post-processors run, so the count is one too high. The same miscount stopped LINKS / LINKED FROM rows from being drawn in Reading view at all; this phase fixed that in 282-plugin-relation-render.js (relationReadingIsParkedTasksRow). The 280 case comes from reading the code, not from a run.

[2026-12-24T07:48:31Z · bob-cli-15m.1.3] PROPOSED FOLLOW-UP: bob-plugins scripts/obsidian-relation-move-e2e.cjs does not run on athena — with the long agent TMPDIR it exits at once, and with a short TMPDIR it printed nothing in 115 s. My own scratch Obsidian run hung the same way on the system keyring until I added --password-store=basic, unset DBUS_SESSION_BUS_ADDRESS, and used a short TMPDIR; those three changes probably fix the script (not tried on it).

[2026-12-24T07:48:39Z · bob-cli-15m.1.3] FOR stage (bob-cli-15m.1.4): api.relationLabels stays version 1. standing(label, { effects }) returns fixed / described / known / new, or null for a blank label and while the journal or link index is not fully read; ask for a sentence only on "new". Pass the configured effect labels in effects; this plugin does not parse config, and a configured effect label that no link uses has no row. closest(label) returns null or { label, key, reason: inverse|start|near, flips_direction }. Rows carry description (string or null) and undescribed (boolean). describe(label, text, { via }) resolves like the other writes; a bob without the command resolves as unsupported, which is what the installed ~/.cargo/bin/bob (0.10.0+214.gf4227af) does today. "journal" notifications fire only when the folded journal or its completeness changed. Obsidian sends no events for .bob/, so outside edits are picked up on window focus.

[2026-12-24T07:48:46Z · bob-cli-15m.1.3] FOR enforce: bob-cli docs/task-relations.md rule RV9 still lists only hide/unhide/rename as the plugin writes; add describe.

[2026-12-24T07:49:02Z · bob-cli-15m.1.3] Verified in bob-plugins (Bob Ledger Tools 1.208.1): vectors are a byte copy of bob-cli abfa8a94 and every group passes (fold sentences, listing, standing, closest). describe goes through a spawned bob, flags first, then --, then label and text; older, refusing, missing bob and mobile are all covered. npm run test:unit: 14,338 pass, 0 fail, 8 skipped. npm run test:perf: 66 of 66. build --check and validate pass. npm run docs:check passed before the last Reading view code fix; no docs prose changed after it. Scratch real Obsidian with the new bob: the two-line hover and matching accessible text show in Live Preview and Reading view on LINKS and LINKED FROM rows, and update without reopening the note. Also fixed Reading view relation rows never being drawn when the Tasks plugin is on. bob plugins sync ran without -F. The repo's own obsidian-relation-move-e2e.cjs did not run on athena (see follow-up note).

## Dependencies

- **Depends on:** [bob-cli-15m.1.1](bob-cli-15m.1.1.md) ✓ · ⧖ 2026-12-23
- **Blocks:** [bob-cli-15m.1.4](bob-cli-15m.1.4.md) ✓ · ⧖ 2026-12-23

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-15m.1.3](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-15m.1.3/README.md) | [bob-cli-15m.1.3](bob-cli-15m.1.3.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-plugins | [`bob-plugins@ff75915`](https://github.com/bobs-org/bob-plugins/commit/ff75915a003635651e7c26f4ca7f83ceda6532b3) | feat(ledger-tools): say what a relation label means on hover | [bob-cli-15m.1.3](bob-cli-15m.1.3.md) | 2026-12-24 02:49:52 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-15m.1.3][1] | Check for changes to my phase before closing | 2 |
| read-by | [agent:bob-cli-15m.1.4][2] | What the previous phase landed | 1 |
| read-by | [agent:bob-cli-15m.1.7][3] | Check what earlier phases landed and noted | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-15m.1.3/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-15m.1.4/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-15m.1.7/README.md

<!-- sase:referenced-by:end -->
