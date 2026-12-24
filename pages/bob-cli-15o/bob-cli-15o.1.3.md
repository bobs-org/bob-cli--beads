# Bead: bob-cli-15o.1.3 — Record Card and Schema Card support

[Bead Pages](../README.md) / [bob-cli-15o.1](bob-cli-15o.1.md) / bob-cli-15o.1.3

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.bob-cli-15o.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.research.bob-cli-15o.plan.md) · **Assignee:** `bob-cli-15o.1.3` · **Size:** medium
**Created:** 2026-12-24 08:42:53 EST · **Closed:** 2026-12-24 12:33:57 EST
**Plan:** [202612/question\_root\_field.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/question_root_field.md)

## Description

root-cards: bob-plugins. Edit a record's root from the Record Card, show and lock the field on the Schema Card, and label root groups in the walk footer.

## Notes

[2026-12-24T17:28:58Z · bob-cli-15o.1.3] PROPOSED FOLLOW-UP: The Record Card area picker shows codes that do nothing — recordDigit in bob-ledger-tools 242r only accepts kind "choices", so typing a digit on an area row or in its picker is ignored, and area codes are not zero-padded, so they would be ambiguous past nine areas. Root rows take typed, padded codes as of this phase. Area was left alone because this phase had to keep the cards unchanged with an older bob. Fix: let recordCardPicksByCode accept area, and pad the codes in recordCardAreaChoices.

[2026-12-24T17:29:05Z · bob-cli-15o.1.3] Known base failure, already tracked by bob-cli-tw: scripts/obsidian-record-card-e2e.cjs (full scope) times out at "demoted embed record card" on the clean base tree. It gives the same 82 pass / 46 fail before and after this phase, with no check changing. So the root change and its Undo have their own runner, scripts/obsidian-record-root-e2e.cjs (npm run test:e2e:record-root). This phase also taught the shared fixture check about the album_field_description_missing and album_choice_description_missing warnings, which had stopped the old runner earlier.

[2026-12-24T17:33:57Z · bob-cli-15o.1.3--1] Landed as bob-plugins 100d55cd on origin/master and deployed with bob plugins sync: bob-ledger-tools 1.209.0 in the vault matches the landed manifest.json, main.js and styles.css byte for byte. Verified: 14,388 unit and 66 performance tests, validate and docs:check pass; each surface is tested with and without album_root_field_v1. The real-Obsidian runner npm run test:e2e:record-root changes a record's root by typing its code, and Undo restores every note byte for byte. The older full-scope Record Card runner still times out at the demoted embed card exactly as on the clean base (bob-cli-tw). No epic symbols remain.

## Dependencies

- **Depends on:** [bob-cli-15o.1.2](bob-cli-15o.1.2.md) ✓ · ⧖ 2026-12-24
- **Blocks:** [bob-cli-15o.1.5](bob-cli-15o.1.5.md) ✓ · ⧖ 2026-12-24

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-15o.1.3](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-15o.1.3.md) | [bob-cli-15o.1.3](bob-cli-15o.1.3.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-plugins | [`bob-plugins@100d55c`](https://github.com/bobs-org/bob-plugins/commit/100d55cdb018fc2a2f291397cbadfe1f928a5153) | feat(ledger-tools): edit, lock, and walk records by root | [bob-cli-15o.1.3](bob-cli-15o.1.3.md) | 2026-12-24 12:29:54 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-15o.1.5][1] | Need what earlier phases landed | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-15o.1.5/README.md

<!-- sase:referenced-by:end -->
