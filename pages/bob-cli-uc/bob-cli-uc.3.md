# Bead: bob-cli-uc.3 — Header polish, truthful state, and actions (bob-plugins)

[Bead Pages](../README.md) / [bob-cli-uc](README.md) / bob-cli-uc.3

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.1ju](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.1ju.md) · **Assignee:** `bob-cli-uc.3` · **Size:** medium
**Created:** 2026-12-04 06:15:18 EST · **Closed:** 2026-12-04 10:53:43 EST
**Plan:** [202612/track\_card.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/track_card.md)

## Description

card-head: build the divider tile, kicker, title, and data-driven dek chips with snapshot-coherence rules; add one provenance slot (quiet Generated cue or a truthful state pill wired to the sync flight); replace the broken header `↗ Record` action with `＋ <noun>` and `⊞ Schema`; add the empty-track teaching strip.

## Notes

[2026-12-04T15:53:43Z · bob-cli-uc.3] card-head done: divider tile (tag fallback, 5 quantized tab stops, no animation), nowrap kicker with album-crumb-only ellipsis, data-driven dek chips (stored tally + of N/newest/linked group chips only for current items), provenance slot wired to item state x sync flight (Generated/Refreshing/Needs refresh+Refresh/Couldn't refresh+Retry/Edited+Restore), + <Noun> capture draft (verified via bob capture --dry-run for scalar and list fields) and Box Schema at field, header Record action removed, empty-track teaching strip with no Records cabinet. Verified: full unit 11253 pass, docs:check + build:check pass, real-Obsidian baseline 15/mounts 41/ownership 134 checks pass (33 new head checks incl. all 6 provenance rows, clipboard draft, schema modal, empty strip both views), bob plugins sync deployed. One intentional deviation: at <28rem actions wrap full-width below the kicker line, not below the dek, because the kit actions slot lives in the kicker row and relocation would need overlap-prone absolute positioning.

## Dependencies

- **Depends on:** [bob-cli-uc.1](bob-cli-uc.1.md) ✓ · ⧖ 2026-12-04
- **Depends on:** [bob-cli-uc.2](bob-cli-uc.2.md) ✓ · ⧖ 2026-12-04
- **Blocks:** [bob-cli-uc.4](bob-cli-uc.4.md) ✓ · ⧖ 2026-12-04

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-uc.3](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-uc.3/README.md) | [bob-cli-uc.3](bob-cli-uc.3.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-plugins | [`bob-plugins@e96f881`](https://github.com/bobs-org/bob-plugins/commit/e96f8811fd08f67233935a433a2552e91bab3aad) | feat(track-card): implement card-head divider, dek, provenance and actions | [bob-cli-uc.3](bob-cli-uc.3.md) | 2026-12-04 10:54:54 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-uc.3][1] | Need the phase scope and design file | 1 |
| read-by | [agent:bob-cli-uc.land][2] | Need the child scope and notes | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-uc.3/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-uc.land.md

<!-- sase:referenced-by:end -->
