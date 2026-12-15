# Bead: bob-cli-uc.5 — Acceptance matrix, docs, and the glossary split

[Bead Pages](../README.md) / [bob-cli-uc](README.md) / bob-cli-uc.5

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.1ju](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.1ju.md) · **Assignee:** `bob-cli-uc.5` · **Size:** medium
**Created:** 2026-12-04 06:15:18 EST · **Closed:** 2026-12-04 15:53:08 EST
**Plan:** [202612/track\_card.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/track_card.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | file:explicit:f3afecaa022a7ff9e2c0cabd | attached via sase artifact create --bead |

_Plus 3 automatic references — see [Referenced By](#referenced-by)._

<!-- sase:links:end -->

## Description

acceptance: run the full real-Obsidian matrix over the representative track set in both themes, attach screenshots, finish the plugin and bob-cli docs, deploy with `bob plugins sync`, and apply the approved glossary and decision memory changes.

## Notes

[2026-12-04T20:53:08Z · bob-cli-uc.5] Acceptance matrix green in real Obsidian on both themes (acceptance suite 46/46 light + 46/46 dark, realBob workspace 0.6.0): long-title, empty, 88-record, emoji-less tag-icon tile, 16-choice rail, narrow 360px, 200% zoom, keyboard-only cabinet toggle, vault unchanged; 10 screenshots + 2 JSON reports attached as artifacts. Fixed e2e stray-probe H2-ink false positive (ownership re-passes 134/134), 336 related unit tests green, both docs gates pass, track-card/cabinets/albums/records.md consistent with cross-links, approved glossary split applied + memory republished (no decision edits), bob plugins sync clean, no epic symbols left.

[2026-12-04T22:46:33Z · bob-cli-uc.land--1] PROPOSED FOLLOW-UP: The unrelated scripts/test-ledger-tools-nav-groups-tree-performance.cjs check exceeded its 30 ms CPU budget once during full test:perf (32.02 ms; file:explicit:f3afecaa022a7ff9e2c0cabd). The named test passed alone on the unchanged tree and the final full npm test passed all 47 perf tests; consider hardening the timing gate if it recurs.

## Dependencies

- **Depends on:** [bob-cli-uc.4](bob-cli-uc.4.md) ✓ · ⧖ 2026-12-04

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-uc.5](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-uc.5/README.md) | [bob-cli-uc.5](bob-cli-uc.5.md) | 2 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`0af091a`](https://github.com/bobs-org/bob-cli/commit/0af091a405836f73a03d88c2b8305d3d94c2922a) | docs(memory): publish glossary split with cross-links | [bob-cli-uc.5](bob-cli-uc.5.md) | 2026-12-04 15:54:18 EST |
| bob-plugins | [`bob-plugins@9ff8e38`](https://github.com/bobs-org/bob-plugins/commit/9ff8e387ce68e2363c9b11be99a050c32d116dd1) | test(track-ui): add Obsidian track UI e2e acceptance suite and docs | [bob-cli-uc.5](bob-cli-uc.5.md) | 2026-12-04 15:54:44 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-uc.5][1] | Need the phase scope and design file | 3 |
| read-by | [agent:bob-cli-uc.land][2] | Need the child scope and notes | 1 |
| read-by | [agent:bob-cli-uc.land--1][2] | Need the acceptance phase context before recording the newly observed out-of-scope performance flake | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-uc.5/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-uc.land.md

<!-- sase:referenced-by:end -->
