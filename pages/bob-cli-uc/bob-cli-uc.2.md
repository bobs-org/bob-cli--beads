# Bead: bob-cli-uc.2 — Mount the shipped Track Card reliably in both views (bob-plugins)

[Bead Pages](../README.md) / [bob-cli-uc](README.md) / bob-cli-uc.2

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.1ju](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.1ju.md) · **Assignee:** `bob-cli-uc.2` · **Size:** large
**Created:** 2026-12-04 06:15:18 EST · **Closed:** 2026-12-04 10:17:15 EST
**Plan:** [202612/track\_card.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/track_card.md)

## Description

own-the-page: fix the Live Preview and Reading hosts so the card adopts the title slot and owns frontmatter with real source text, absorb the stored walk line and `[!track]` callout through a track-specific shape check that accepts both byte shapes, make identity local-first with the report as a patch, fix the host-level defects, split the 999-line host fragment, and replace the stub e2e with a real xvfb Obsidian harness.

## Notes

[2026-12-04T15:17:37Z · bob-cli-uc.2.1.land--1] Closeout verification: own-the-page scope in plan:202612/track_card.md (split host, title-slot mounts in both views, track recognizer, dual-shape header absorber, local-first model, host defects, real xvfb e2e) is exactly the completed child plan plan:202612/track_card_ownership.md (now done) via closed epic bob-cli-uc.2.1 and its three closed phases. Acceptance: real-Obsidian baseline 15, mounts 41, ownership 101 (157 total, 0 failed); docs correction 701e1286 title-slot-only ownership; just check green. Outer epic bob-cli-uc and plan:202612/track_card.md left open for the waiting land agent.

[2026-12-04T15:17:48Z · bob-cli-uc.2.1.land--1] Verified own-the-page scope against plan:202612/track_card.md: split host, title-slot mounts, track recognizer, dual-shape absorber, local-first model, host defects, real e2e; completed via child plan plan:202612/track_card_ownership.md (done) and closed epic bob-cli-uc.2.1; acceptance and integration per epic close note. Outer epic bob-cli-uc and its plan left open.

## Dependencies

- **Blocks:** [bob-cli-uc.3](bob-cli-uc.3.md) ✓ · ⧖ 2026-12-04

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-uc.2](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-uc.2.md) | [bob-cli-uc.2](bob-cli-uc.2.md) | 0 |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-uc.2.1.land--1][1] | Check parent phase state after epic close | 2 |
| read-by | [agent:bob-cli-uc.land][2] | Need the child scope and notes | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-uc.2.1.land.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-uc.land.md

<!-- sase:referenced-by:end -->
