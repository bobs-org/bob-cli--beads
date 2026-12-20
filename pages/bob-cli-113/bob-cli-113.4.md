# Bead: bob-cli-113.4 — Obsidian videos Ref Card, Reading Board, and Copy Moment modal

[Bead Pages](../README.md) / [bob-cli-113](README.md) / bob-cli-113.4

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.research.9t.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.research.9t.plan.md) · **Assignee:** `bob-cli-113.4` · **Size:** medium
**Created:** 2026-12-19 06:52:25 EST · **Closed:** 2026-12-19 15:14:55 EST
**Plan:** [202612/youtube\_ref\_notes.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/youtube_ref_notes.md)

## Description

obsidian-video-ref-card: add videos vocabulary, sub-minute durations, Watch chips, Copy Moment modal, and Reading Board support in bob-plugins and deploy via bob plugins sync.

## Notes

[2026-12-19T20:14:34Z · bob-cli-113.4] 🔒 bob-cli-113.4-followup-docs.txt -n

[2026-12-19T20:14:45Z · bob-cli-113.4] 🔒 bob-cli-113.4-followup-perf.txt -n

[2026-12-19T20:14:55Z · bob-cli-113.4] Videos Ref Card, Reading Board, and Copy Moment landed in bob-plugins and deployed with bob plugins sync --no-pull (bob-ledger-tools main.js + styles.css). Verified: npm run build and build:check; test:unit 13143 pass / 0 fail including vocabulary, duration_seconds labels (45 sec / 1 min / 15 min / 2 h 27 min / 1 h 0 min), Watch/Short/no Listen, YouTube reject music/userinfo/port/javascript and admit nocookie/m, Copy Moment parser/markdown/Esc-q-Ctrl+[/inline error, unfiltered boards include videos with Short via video_format or /shorts/; fragments ≤1000 lines; sase bead epic-symbols bob-cli-113.4 empty. docs:check fails on HEAD snippets nav (bob-cli-114.5); one load-sensitive taskLinks p95 flake retried green (bob-cli-pg).

[2026-12-19T20:15:47Z · bob-cli-113.4] PROPOSED FOLLOW-UP: npm run docs:check fails on clean HEAD because docs/bob-snippets.md is in docs/index.md but missing from docs/nav.yml (bob-docs lint: copied page is missing from expanded nav); already in-progress on bob-cli-114.5. plugin-apis.md over-budget warning (10561/8000) is pre-existing.

[2026-12-19T20:15:58Z · bob-cli-113.4] PROPOSED FOLLOW-UP: full npm test:perf failed api.taskLinks typed keystrokes p95 at 12.0 ms vs 12 ms under apollo load ~16; isolated serial retry passed at 9.00 ms; already tracked by bob-cli-pg. test:unit 13143 pass / 0 fail.

## Attachments

- 🔒 bob-cli-113.4-followup-docs.txt · text/plain · 351 bytes (private attachment)
- 🔒 bob-cli-113.4-followup-perf.txt · text/plain · 226 bytes (private attachment)

## Dependencies

- **Depends on:** [bob-cli-113.3](bob-cli-113.3.md) ✓ · ⧖ 2026-12-19
- **Blocks:** [bob-cli-113.6](bob-cli-113.6.md) ✓ · ⧖ 2026-12-19

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-113.4](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-113.4/README.md) | [bob-cli-113.4](bob-cli-113.4.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-plugins | [`bob-plugins@76ba357`](https://github.com/bobs-org/bob-plugins/commit/76ba357e09a85aa2eb6a3abcd4a7572c78342bd7) | feat(bob-ledger-tools): add videos Ref Card, Watch chips, and Copy Moment | [bob-cli-113.4](bob-cli-113.4.md) | 2026-12-19 15:17:31 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-113.3][1] | Check phase 4 dependency on phase 3 | 1 |
| read-by | [agent:bob-cli-113.4][2] | Need the phase scope, design file, notes, and DECISIONS before implementing videos Ref Card | 6 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-113.3/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-113.4/README.md

<!-- sase:referenced-by:end -->
