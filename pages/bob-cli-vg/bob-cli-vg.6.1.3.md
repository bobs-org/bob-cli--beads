# Bead: bob-cli-vg.6.1.3 — Guarded YAML parent offer and final reference contract

[Bead Pages](../README.md) / [bob-cli-vg.6.1](bob-cli-vg.6.1.md) / bob-cli-vg.6.1.3

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.bob-cli-vg.6](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-vg.6.md) · **Assignee:** `bob-cli-vg.6.1.3` · **Size:** medium
**Created:** 2026-12-07 03:40:44 EST · **Closed:** 2026-12-07 08:17:58 EST
**Plan:** [202612/ref\_reparent\_obsidian\_gestures.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/ref_reparent_obsidian_gestures.md)

## Description

yaml-reparent-offer: capture the original parent span during property YAML excursions, offer an explicit reference reparent on return, restore it on dismissal without losing other edits, and finish lifecycle tests, docs, and the inherited Ref Card glossary correction.

## Notes

[2026-12-07T13:17:24Z · bob-cli-vg.6.1.3] PROPOSED FOLLOW-UP: scratch-vault real-Obsidian YAML-offer acceptance — land-agent Integration: YAML Enter moves and Esc/q/Ctrl+[ restore the exact old parent while an unrelated edit survives; record the executable command and result alongside the existing Ref Card acceptance runner

[2026-12-07T13:17:31Z · bob-cli-vg.6.1.3] PROPOSED FOLLOW-UP: npm test write-safety rename leaves a parked YAML excursion (bob-cli-vh) — scripts/test-ledger-tools-property-editor-write-safety.cjs "rename and delete close the open modal and clear dead Done buttons" fails identically on clean HEAD main.js (1 !== 0)

[2026-12-07T13:17:40Z · bob-cli-vg.6.1.3] PROPOSED FOLLOW-UP: npm test:perf expanded editor workload (bob-cli-um) — scripts/test-editor-update-cpu-performance.cjs cursor+scroll 35.56 ms/op exceeds 34.5; tracked as bob-cli-um on clean master

[2026-12-07T13:17:58Z · bob-cli-vg.6.1.3] YAML offer landed: capture parent span on props Source, offer Move the reading task to X? on Done, Esc/q/Ctrl+[ restore only that span behind a preimage guard. Verified: npm run build; 12/12 yaml-offer tests plus album yaml/entrypoints (65/65 focused); npm run validate; npm run docs:check (plugin-apis 8713/8000 warning only); just docs-gen + just docs-check; bob plugins sync --repo opened bob-plugins --no-pull -p bob-ledger-tools copied main.js/styles.css. glossary:ref-card Keys sentence corrected and sase memory init. npm test remaining failures reproduce on clean HEAD (bob-cli-vh write-safety rename, bob-cli-um cursor+scroll perf). Live Obsidian YAML-offer acceptance is land-agent Integration.

## Dependencies

- **Depends on:** [bob-cli-vg.6.1.2](bob-cli-vg.6.1.2.md) ✓ · ⧖ 2026-12-07

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-vg.6.1.3](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-vg.6.1.3/README.md) | [bob-cli-vg.6.1.3](bob-cli-vg.6.1.3.md) | 2 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`1ee8252`](https://github.com/bobs-org/bob-cli/commit/1ee82527f73c3235992d8fbf59da26fe20875c0e) | docs(memory): route Ref Card residence through bob ref reparent | [bob-cli-vg.6.1.3](bob-cli-vg.6.1.3.md) | 2026-12-07 08:19:18 EST |
| bob-plugins | [`bob-plugins@6c104d4`](https://github.com/bobs-org/bob-plugins/commit/6c104d4096624bb5e018bfa22d83c5934ab36aaa) | feat(ref): offer YAML parent reparent after props Source | [bob-cli-vg.6.1.3](bob-cli-vg.6.1.3.md) | 2026-12-07 08:20:06 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-vg.6.1.3][1] | Need remaining description, notes, DECISIONS, and design file after compaction | 7 |
| read-by | [agent:bob-cli-vg.6.1.land][2] | Need the child scope and notes | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-vg.6.1.3/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-vg.6.1.land.md

<!-- sase:referenced-by:end -->
