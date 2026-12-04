# Bead: bob-cli-uc.2.1.3 — Absorb only verified track headers and prove the complete ownership contract

[Bead Pages](../README.md) / [bob-cli-uc.2.1](bob-cli-uc.2.1.md) / bob-cli-uc.2.1.3

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-uc.2](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-uc.2.md) · **Assignee:** `bob-cli-uc.2.1.3` · **Size:** medium
**Created:** 2026-12-04 06:24:11 EST · **Closed:** 2026-12-04 09:35:37 EST
**Plan:** [202612/track\_card\_ownership.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/track_card_ownership.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-ue][1] | Proposed by phase note 3; real-Obsidian report records the singleton notice |

_Plus 2 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-ue/README.md

<!-- sase:links:end -->

## Description

header-ownership: use one track-specific source recognizer for both stored header formats and both rendering paths, tie claims to live mounts and current source, prove fail-open behavior and navigation in the real harness, and complete the ownership documentation and deployment evidence for bob-cli-uc.2.

## Notes

[2026-12-04T14:34:36Z · bob-cli-uc.2.1.3] Real-Obsidian track UI e2e on athena (default all: baseline 15, mounts 41, ownership 101 checks; 157 passed, 0 failed, no skips; bob 0.6.0 generates the inline shape, the split shape is converted from synced bytes). Combined report plus ownership screenshots: turn in Live Preview and Reading, edited-header fail-open, title-slot fallback, denied embed.

🔒 track-card-ownership-report.json
🔒 track-ownership-turn-live.png
🔒 track-ownership-turn-reading.png
🔒 track-ownership-reading-fallback.png
🔒 track-ownership-edited-header-reading.png
🔒 track-ownership-embed-denied.png

[2026-12-04T14:35:16Z · bob-cli-uc.2.1.3] PROPOSED FOLLOW-UP: Live Preview shows the bob:track writer trailer as grey text at the end of every track — the `<!-- bob:track v1 sha256:… -->` line renders as muted source text below the last record in Live Preview (Reading hides it; see track-ownership-turn-live.png). It sits outside the header claim, so header ownership leaves it alone; hiding it would need either a trailer-only Live decoration in bob-ledger-tools or a bob-cli writer change to an Obsidian-hidden comment form.

[2026-12-04T14:35:21Z · bob-cli-uc.2.1.3] PROPOSED FOLLOW-UP: `]n` on a single-choice track reads only "No next link found" — a one-value field ring (play/tracks/mode/solo) has no neighbour, and nav falls through to the generic notice instead of a track reason like the tree rings give ("<field> has one track — ]N jumps fields"). The real e2e pins today's behaviour: path unchanged, header still owned.

[2026-12-04T14:35:37Z · bob-cli-uc.2.1.3] Verified the header-ownership contract on athena. (1) There is one pure recognizer for both stored header shapes (249zf0), covering the walk line and the 3-line callout. It validates the frontmatter against the path, the tally, the member noun, the album link, the label, and the provenance sentence. Real bob output for an empty track puts the writer trailer directly after the callout; Live Preview folds that line into the callout widget, so the claim covers it. Both the host and the Live Preview absorb field (240wg) route through it via propertyCardCatalogRegionForHide(kind=track). (2) Header claims are keyed by scope and fire only from accepted frontmatter ownership of the connected mounted card (new 240q onOwned/onRelease). Reading tags only renderer-verified walk and callout sections. Claims release on invalid plans, edits, wrong path, detached or fallback mounts, mode switch, invalidation, leaf disposal, and unload. (3) Unit tests: test-ledger-tools-track-header-ownership 20/20. Full npm test passed 11245 of 11250 with 0 failed; the 5 skips are unrelated BOB_BIN- or dashboard-gated suites. npm run docs:check passed. (4) The real harness now defaults to all suites, each with its own scratch vault and Obsidian process. Command: BOB_BIN=$(command -v bob) xvfb-run -a node --experimental-websocket scripts/obsidian-track-ui-e2e.cjs -e /snap/obsidian/current/app/obsidian -r … -o …. Result: PASS baseline 15, mounts 41, ownership 101 checks (157 total, 0 failed, no skips). Ownership covers: both shapes (bob 0.6.0 generates inline; split is converted from synced bytes) in both view orders from cold caches; report arrival never revoking ownership; one card with Properties, inline title, walk line, and callout hidden above the first H2, checked by computed style, ancestors, geometry, and stray text; the edited header visible; the edited body and the empty track absorbed; Live body and header edits releasing and reclaiming; Vim on with real ]n/]N keys through a ring step, a wrap, field jumps, the empty track, and the single-choice ring; Source mode; a denied embed; print media restoring nodes; title-slot fallback; unload and re-enable; and unchanged bytes. The report and screenshots are attached to this bead. (5) docs/track-card.md is updated with the local-first rule, ownership prerequisites, dual-shape absorption, the fail-open list, and the all-suite invocation. Deployed with bob plugins sync. NOTE FOR REVIEW: the bob-ledger-tools bundle grew by 28163 bytes and exceeded its ceiling by 12343. scripts/plugin-bundle-budgets.json is rebaselined per its stated policy (bytes 9226185, ceiling ceil(x1.05)=9687495, sha f8c6c8e0abba51fb), following the dd116906 precedent.

## Attachments

- 🔒 track-card-ownership-report.json · application/json · 79.5117 KiB (private attachment)
- 🔒 track-ownership-edited-header-reading.png · image/png · 1280×800 · 75.6455 KiB (private attachment)
- 🔒 track-ownership-embed-denied.png · image/png · 1280×800 · 70.9121 KiB (private attachment)
- 🔒 track-ownership-reading-fallback.png · image/png · 1280×800 · 55.9199 KiB (private attachment)
- 🔒 track-ownership-turn-live.png · image/png · 1280×800 · 45.5352 KiB (private attachment)
- 🔒 track-ownership-turn-reading.png · image/png · 1280×800 · 41.2129 KiB (private attachment)

## Dependencies

- **Depends on:** [bob-cli-uc.2.1.2](bob-cli-uc.2.1.2.md) ✓ · ⧖ 2026-12-04

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-uc.2.1.3](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-uc.2.1.3/README.md) | [bob-cli-uc.2.1.3](bob-cli-uc.2.1.3.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-plugins | [`bob-plugins@7f7abc5`](https://github.com/bobs-org/bob-plugins/commit/7f7abc5af35b7d8791f1ec59e2069c50f50510d4) | feat(track-card): absorb only verified track headers and prove ownership | [bob-cli-uc.2.1.3](bob-cli-uc.2.1.3.md) | 2026-12-04 09:36:31 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-uc.2.1.3][1] | Final check of phase scope and done criteria before closing | 2 |
| read-by | [agent:bob-cli-uc.2.1.land--1][2] | Verify child still closed | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-uc.2.1.3/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-uc.2.1.land.md

<!-- sase:referenced-by:end -->
