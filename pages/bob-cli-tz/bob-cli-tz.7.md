# Bead: bob-cli-tz.7 — Track Card: the property card, members cabinet, rail, and record styling

[Bead Pages](../README.md) / [bob-cli-tz](README.md) / bob-cli-tz.7

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.research.7g.final.w0](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.research.7g.final.w0.md) · **Assignee:** `bob-cli-tz.7` · **Size:** medium
**Created:** 2026-12-03 16:29:58 EST · **Closed:** 2026-12-03 21:03:54 EST
**Plan:** [202612/album\_tracks.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/album_tracks.md)

## Description

track_card: add the `track` property-card species (tile, kicker, title, tally dek, state pill), absorb the `[!track]` callout at render time, add a Records cabinet of the page's members, paint the walk rail with a `track` navGroups route for `]N`, and style record sections with scoped CSS.

## Notes

[2026-12-04T02:03:16Z · bob-cli-tz.7] PROPOSED FOLLOW-UP: 8 pre-existing unit failures on the clean base tree (pomodoro/off-clock Live Preview + viewport rebuild: test-ledger-tools-pomodoro-home-chips, pomodoro-themes, daily-context-incremental, gcal-events) fail identically with and without the track_card change; needs a flake/CI triage bead.

[2026-12-04T02:03:22Z · bob-cli-tz.7] PROPOSED FOLLOW-UP: docs-check lint fails on clean tree at docs/develop/plugins/editor-performance.md:231 (home-path privacy hit); unrelated to track_card, needs its own fix.

[2026-12-04T02:03:28Z · bob-cli-tz.7] PROPOSED FOLLOW-UP: real-Obsidian Track Card e2e (card mount, [!track] absorption, rail k-of-n, ]n/]N, edit notice is track_card_ux) needs athena with Obsidian + generated fixture track; unit coverage only in this phase.

[2026-12-04T02:03:54Z · bob-cli-tz.7] track_card done in bob-plugins. Track species registered (plain tile, disc-3, TRACK kicker), precedence before record, kind lists + = dispatch to album Schema Card at track_field, [!track] region absorption, Records cabinet of member H2s, track navGroups route (ring ]n/[n, field jumps ]N/[N) with rail as card floor, scoped CSS + disc callout icon. Verified: new test-ledger-tools-track-card.cjs 17/17; affected suites 389/389; build:check + docs inventory clean; full unit 11162/11176 with only the 8 clean-tree failures; docs-check adds no new errors; bob plugins sync deployed (2 copied). 3 PROPOSED FOLLOW-UPs recorded (pre-existing unit failures, docs privacy lint, athena real-Obsidian e2e).

## Dependencies

- **Depends on:** [bob-cli-tz.6](bob-cli-tz.6.md) ✓ · ⧖ 2026-12-03
- **Blocks:** [bob-cli-tz.8](bob-cli-tz.8.md) ✓ · ⧖ 2026-12-03

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-tz.7](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-tz.7/README.md) | [bob-cli-tz.7](bob-cli-tz.7.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-plugins | [`bob-plugins@70f4eb1`](https://github.com/bobs-org/bob-plugins/commit/70f4eb100a44264a0724d97e240dc4e0b61feb8e) | feat(bob-plugins): paint the Track Card for stored album tracks | [bob-cli-tz.7](bob-cli-tz.7.md) | 2026-12-03 21:05:12 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-tz.7][1] | Need the phase scope and design file | 3 |
| read-by | [agent:bob-cli-tz.land][2] | Need the child scope and notes | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-tz.7/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-tz.land.md

<!-- sase:referenced-by:end -->
