# Bead: bob-cli-10v.7 — Render rule-set fields and area candidates in Bob Mac Capture

[Bead Pages](../README.md) / [bob-cli-10v](README.md) / bob-cli-10v.7

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.research.9r.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.research.9r.plan.md) · **Assignee:** `bob-cli-10v.7` · **Size:** medium
**Created:** 2026-12-18 16:14:06 EST · **Closed:** 2026-12-19 03:01:23 EST
**Plan:** [202612/choice\_field\_rules\_and\_root\_albums.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/choice_field_rules_and_root_albums.md)

## Description

mac-capture-rules-and-area-ui: tolerantly decode rule_by and area candidate metadata in CaptureCore, render rule/area UI in RecordCardView, update fixtures, and pass latency and macOS CI gates.

## Notes

[2026-12-19T07:22:40Z · bob-cli-10v.7] PROPOSED FOLLOW-UP: committed record fixtures are stale vs current bob — record-capture-mixed.json task rendering gained [created_at:: ...] and category suggestion order changed (Cafe/Pizza/Tacos/Thai reshuffle); re-run Scripts/generate-record-fixtures.sh fully and refresh

[2026-12-19T08:01:23Z · bob-cli-10v.7] Decoded rule_by/rule_effects tolerantly in CaptureCore with 8 new tests; RecordCardView renders from-Choice pills, conditional-required cues, choice glosses, and area hue dots plus breadcrumbs. Verified: portable-check build plus 3572 tests green on athena, macOS bundle plus test type-check green on mac, exact-SHA macOS run 50460031769 success. Fixtures regenerated truthfully (4 new); unrelated created_at/ordering drift reverted and noted as follow-up.

## Dependencies

- **Depends on:** [bob-cli-10v.4](bob-cli-10v.4.md) ✓ · ⧖ 2026-12-18
- **Blocks:** [bob-cli-10v.8](bob-cli-10v.8.md) ✓ · ⧖ 2026-12-18

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-10v.7](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-10v.7/README.md) | [bob-cli-10v.7](bob-cli-10v.7.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-mac-capture | [`bob-mac-capture@40ae09f`](https://github.com/bobs-org/bob-mac-capture/commit/40ae09f992c0ad2646a465b061cc408db3098e18) | feat(capture): render rule-set fields and area candidates on the Record Card | [bob-cli-10v.7](bob-cli-10v.7.md) | 2026-12-19 03:03:00 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-10v.7][1] | Need the phase scope and design file | 3 |
| read-by | [agent:bob-cli-10y.land--code][2] | Verify whether bob-cli_11 uncommitted bob-ledger-tools deploy from 09:21:45Z already landed or was superseded | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-10v.7/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-10y.land.md

<!-- sase:referenced-by:end -->
