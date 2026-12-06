# Bead: bob-cli-uk.7 — Track Card: the definition under the headword

[Bead Pages](../README.md) / [bob-cli-uk](README.md) / bob-cli-uk.7

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.research.7y.final.w0](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.research.7y.final.w0.md) · **Assignee:** `bob-cli-uk.7` · **Size:** medium
**Created:** 2026-12-05 12:35:00 EST · **Closed:** 2026-12-05 16:48:39 EST
**Plan:** [202612/album\_choice\_descriptions.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/album_choice_descriptions.md)

## Description

track_card: after bob-cli-uj.9 and bob-cli-uj.10 close, paint the description as the Track Card subtitle, accept the stored lede and `summary:`, style chapter-section ledes, show the add-description ghost, and add render-time tooltips to the cabinet, rail, and `[!records]` headings.

## Notes

[2026-12-05T21:47:50Z · bob-cli-uk.7] PROPOSED FOLLOW-UP: bob-plugins album-update real-bob dry-run (`choice.add` without description) exits 2 against PATH bob 0.6.0 after uk.9 required descriptions; this phase did not touch scripts/test-ledger-tools-album-update.cjs — add description to the fixture payload.

[2026-12-05T21:47:57Z · bob-cli-uk.7] PROPOSED FOLLOW-UP: scripts/test-obsidian-perf.cjs "1e3" idle-ms no longer throws /finite positive duration/; this phase did not touch that file — Number("1e3") is 1000 and is accepted.

[2026-12-05T21:48:04Z · bob-cli-uk.7] PROPOSED FOLLOW-UP: bob-plugins npm test:perf flake — expanded editor workload cursor+scroll 38.07 ms/op over 34.5 ms budget (same class as bob-cli-uk.8 note #1); unit Track Card suites pass.

[2026-12-05T21:48:31Z · bob-cli-uk.7] PROPOSED FOLLOW-UP: bob plugins sync refused to overwrite vault bob-ledger-tools; another apollo checkout (bob-cli_12) deployed an uncommitted stamped bundle. Sync from a clean committed tree after this lands; do not -F while that deploy is live.

[2026-12-05T21:48:39Z · bob-cli-uk.7] Track Card carries choice descriptions: subtitle+title from description, gated ＋ Add description ghost, described 4-line [!track] callout with blank >, chapter-section *lede* styling, cabinet/rail/[!records] tooltips via albumChoiceHoverTitle. Verified: build, docs:gen+docs:check, targeted unit 134 pass, track e2e 13 pass. Full npm test: 11365 pass; 2 fails on untouched files (album-update choice.add vs uk.9 required descriptions; obsidian-perf 1e3 idle-ms) plus editor-CPU perf flake (uk.8). plugins sync blocked by another checkout's uncommitted ledger-tools deploy.

## Dependencies

- **Depends on:** [bob-cli-uj.10](../bob-cli-uj/bob-cli-uj.10.md) ✓ · ⧖ 2026-12-05
- **Depends on:** [bob-cli-uj.9](../bob-cli-uj/bob-cli-uj.9.md) ✓ · ⧖ 2026-12-05
- **Blocks:** [bob-cli-uk.10](bob-cli-uk.10.md) ✓ · ⧖ 2026-12-05
- **Depends on:** [bob-cli-uk.4](bob-cli-uk.4.md) ✓ · ⧖ 2026-12-05
- **Depends on:** [bob-cli-uk.5](bob-cli-uk.5.md) ✓ · ⧖ 2026-12-05

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-uk.7](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-uk.7/README.md) | [bob-cli-uk.7](bob-cli-uk.7.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-plugins | [`bob-plugins@942881f`](https://github.com/bobs-org/bob-plugins/commit/942881f54e7e5780cef83bef926c06de819583a8) | feat(track-card): show album choice descriptions on Track Cards | [bob-cli-uk.7](bob-cli-uk.7.md) | 2026-12-05 16:50:26 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-s9.19.7.3.1.2][1] | Check whether the failing track-card choice-description test is tracked | 1 |
| read-by | [agent:bob-cli-uk.7][2] | Need notes and comments from earlier agents | 3 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-s9.19.7.3.1.2/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-uk.7/README.md

<!-- sase:referenced-by:end -->
