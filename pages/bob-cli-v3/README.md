# Bead: bob-cli-v3 — Empty gap bullets: track every noteworthy gap in ## Gaps

[Bead Pages](../README.md) / bob-cli-v3

**Status:** ◐ in_progress · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.research.84.final.w0](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.research.84.final.w0.md) · **Assignee:** `bob-cli-v3.land`
**Created:** 2026-12-06 13:55:53 EST
**Plan:** [202612/empty\_gap\_bullets.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/empty_gap_bullets.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202612/empty_gap_bullets.md][1] | derived from the plan's `bead_id:` frontmatter field |

[1]: https://github.com/bobs-org/bob-cli--plans/blob/main/202612/empty_gap_bullets.md

<!-- sase:links:end -->

## Description

Every settled gap of at least gaps.note_prompt minutes on today's daily note has a row in ## Gaps — an authored Gap Note or a Bob-owned empty gap bullet `- **HHMM**` that Bob keeps true to the ledger, flags quietly as "needs a note", and that Bryan turns into a Gap Note in place from the card, the CLI, Ctrl+Enter, Alt+G, or by typing.

## Notes

[2026-12-07T01:30:52Z · bob-cli-v3.land] LAND VERIFICATION (bob-cli-v3.land, 2026-12-07):

All 7 phases checked against source and commits.
- bob-cli: 34b936ca, ca29d5f0, 93fc009e, d2c2d053.
- bob-plugins: f99fe6f1, 62be6526. The build:check is current, the 7 gap plugin test scripts pass on master 88a99c7a, and vectors.json is byte-identical to bob-cli's.
- bob-mac-capture: c688111e, macOS CI green on master.
- Backfill pins are in the vault: 20261203 has 0655, 0730, 1745; 20261206 has 1410.
- Closeout memory records are present.
- Full CI run 47722674269 on d2c2d053 is green: lint, ubuntu, macOS, package.
- Local just check: fmt and clippy are clean. In cargo test, 14,746 passed and 1 failed (code_catalog, see below).
- Integration: no bob-cli commit that landed during the epic (034c348c, 01e231ad, 62d4efb5, fba71ef9, e49923cd, 230c837f, 33e1add3) touches gaps, day_span, gcal, or reconcile. No other ## Gaps reader needs a change.

REMAINING EPIC WORK: plugin-keys card fix #4 is incomplete. Bare {date, pin} opens never fetch bob gaps list context or prefill: the Stats Dash Add/Edit chip, the Day Strip click, and ghost rows. Only the row claim and the picker do. Task bob-cli-v0 is therefore still partly live. This is planned as the landing tale sase_plan_land_empty_gap_bullets_card_context.md, which also closes bob-cli-v0 and this epic.

FOLLOW-UP TRIAGE:
(1) v3.1 #1, STATS_CACHE_SCHEMA bump: declined. No persisted stats cache exists; GapNotesInputs is never serialized to disk, and vault-cache.md says stats uses no namespace.
(2) v3.2 #1 and v3.4 #2, collapsible_if at cancel.rs:88: declined. 01e231ad fixed it, and clippy is clean locally and on CI lint.
(3) v3.2 #2, the two bob-cli-ux capture tests: declined. Fixed by 01e231ad; they pass locally and on CI.
(4) v3.2 #2, v3.3 #1, and v3.7 #1, pandoc commonmark_x+alerts: corroborated duplicate bob-cli-ul with a +1. Noted that ~/.local/bin/pandoc 3.1.11.1 now hides it on apollo.
(5) v3.4 #1, editor-update CPU budget: corroborated duplicate bob-cli-um with a +1.
(6) v3.4 #1 and v3.5 #1, choice-pickers 'Parent action and p key': caused by active epic bob-cli-v5 (v5.3, v5.5, v5.6 reworked the Parent action; v5.7 #2 already proposed it). Recorded a DISCOVERED ISSUE note on bob-cli-v5.
(7) v3.7 #1, code_catalog_preserves_source_and_maps_rendered_pages: new task bob-cli-vc (ci, large). It fails on apollo and is skipped in CI.

UNRELATED OBSERVATION: bob-cli-uy (illegal block ghost widget) looks fixed by bob-plugins 2c386ec2 (StateField owns the ghosts). It belongs to the s9 landing and was left untouched.

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [bob-cli-v3.1](bob-cli-v3.1.md) | bob-cli empty row kind, read-time join, JSON, and list/check | ✓ closed | medium | 2026-12-06 | 1 | 1 |
| [bob-cli-v3.2](bob-cli-v3.2.md) | bob-cli bullet sync planner, gaps.track\_empty, and bob gaps sync | ✓ closed | medium | 2026-12-06 | 1 | 1 |
| [bob-cli-v3.3](bob-cli-v3.3.md) | bob-cli capture, reconcile, and gcal sync hooks | ✓ closed | medium | 2026-12-06 | 1 | 1 |
| [bob-cli-v3.4](bob-cli-v3.4.md) | bob-plugins empty-row paint, flag layers, and ghost dedup | ✓ closed | medium | 2026-12-06 | 1 | 1 |
| [bob-cli-v3.5](bob-cli-v3.5.md) | bob-plugins Ctrl+Enter claim, Alt+G gap picker, and card fixes | ✓ closed | medium | 2026-12-06 | 1 | 1 |
| [bob-cli-v3.6](bob-cli-v3.6.md) | Bob Mac Capture needs-note count on the idle ribbon | ✓ closed | small | 2026-12-06 | 1 | 1 |
| [bob-cli-v3.7](bob-cli-v3.7.md) | Launch-week backfill and memory records | ✓ closed | small | 2026-12-06 | 1 | 1 |

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-v3: Empty gap bullets: track every noteworthy gap in ## Gaps [in_progress]"]
    n1["bob-cli-v3.1: bob-cli empty row kind, read-time join, JSON, and list/check [closed]"]
    n2["bob-cli-v3.2: bob-cli bullet sync planner, gaps.track_empty, and bob gaps sync [closed]"]
    n3["bob-cli-v3.3: bob-cli capture, reconcile, and gcal sync hooks [closed]"]
    n4["bob-cli-v3.4: bob-plugins empty-row paint, flag layers, and ghost dedup [closed]"]
    n5["bob-cli-v3.5: bob-plugins Ctrl+Enter claim, Alt+G gap picker, and card fixes [closed]"]
    n6["bob-cli-v3.6: Bob Mac Capture needs-note count on the idle ribbon [closed]"]
    n7["bob-cli-v3.7: Launch-week backfill and memory records [closed]"]
    n0 --> n1
    n0 --> n2
    n0 --> n3
    n0 --> n4
    n0 --> n5
    n0 --> n6
    n0 --> n7
    n1 -.-> n2
    n1 -.-> n4
    n1 -.-> n6
    n2 -.-> n3
    n3 -.-> n7
    n4 -.-> n5
    n5 -.-> n7
    n6 -.-> n7
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-v3.1](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-v3.1/README.md) | [bob-cli-v3.1](bob-cli-v3.1.md) | 1 |
| [bbugyi200.apollo.bob-cli-v3.2](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-v3.2/README.md) | [bob-cli-v3.2](bob-cli-v3.2.md) | 1 |
| [bbugyi200.apollo.bob-cli-v3.3](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-v3.3/README.md) | [bob-cli-v3.3](bob-cli-v3.3.md) | 1 |
| [bbugyi200.apollo.bob-cli-v3.4](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-v3.4/README.md) | [bob-cli-v3.4](bob-cli-v3.4.md) | 1 |
| [bbugyi200.apollo.bob-cli-v3.5](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-v3.5/README.md) | [bob-cli-v3.5](bob-cli-v3.5.md) | 1 |
| [bbugyi200.apollo.bob-cli-v3.6](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-v3.6.md) | [bob-cli-v3.6](bob-cli-v3.6.md) | 1 |
| [bbugyi200.apollo.bob-cli-v3.7](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-v3.7/README.md) | [bob-cli-v3.7](bob-cli-v3.7.md) | 1 |
| [bbugyi200.apollo.bob-cli-v3.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-v3.land.md) | [bob-cli-v3](README.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`34b936c`](https://github.com/bobs-org/bob-cli/commit/34b936ca66d9f3674b9f9f787b8b410ee0802e7c) | feat(gap-notes): handle empty gap rows end to end | [bob-cli-v3.1](bob-cli-v3.1.md) | 2026-12-06 16:04:06 EST |
| bob-mac-capture | [`bob-mac-capture@c688111`](https://github.com/bobs-org/bob-mac-capture/commit/c688111e8a2a432d34d73a059b04b3a4cf36dd52) | feat(mac-capture): show needs-note count on the idle day ribbon | [bob-cli-v3.6](bob-cli-v3.6.md) | 2026-12-06 16:11:51 EST |
| bob-plugins | [`bob-plugins@f99fe6f`](https://github.com/bobs-org/bob-plugins/commit/f99fe6f14a4d3a7d34df7b89e3f018abef655bb6) | feat(gaps): paint empty rows and suppress duplicate ghosts | [bob-cli-v3.4](bob-cli-v3.4.md) | 2026-12-06 16:49:43 EST |
| bob-cli | [`ca29d5f`](https://github.com/bobs-org/bob-cli/commit/ca29d5f030127953aab34cc72fa7f9bd2b7106d7) | feat(gap-notes): add empty-bullet planner and bob gaps sync | [bob-cli-v3.2](bob-cli-v3.2.md) | 2026-12-06 17:33:25 EST |
| bob-plugins | [`bob-plugins@62be652`](https://github.com/bobs-org/bob-plugins/commit/62be6526e97d23daf115a1dd13272d26cf0373ce) | feat(gap-notes): claim gap rows via card API, picker, and Ctrl+Enter | [bob-cli-v3.5](bob-cli-v3.5.md) | 2026-12-06 17:35:54 EST |
| bob-cli | [`93fc009`](https://github.com/bobs-org/bob-cli/commit/93fc009ed220f8ae021e9301198313d313177ac0) | feat(gaps): hook empty-bullet planner into capture, reconcile, and gcal | [bob-cli-v3.3](bob-cli-v3.3.md) | 2026-12-06 18:55:49 EST |
| bob-cli | [`d2c2d05`](https://github.com/bobs-org/bob-cli/commit/d2c2d05368fbabab75e1b1106472d1d0d4f40b38) | docs(gaps): backfill launch week and record empty bullets | [bob-cli-v3.7](bob-cli-v3.7.md) | 2026-12-06 19:28:49 EST |
| bob-plugins | [`bob-plugins@4ae06d9`](https://github.com/bobs-org/bob-plugins/commit/4ae06d91675627b8769f60eabaee8cc5b0d14b43) | feat(gap-notes): resolve card kicker, ribbon, and prefill for pin opens | [bob-cli-v3](README.md) | 2026-12-06 21:03:07 EST |
