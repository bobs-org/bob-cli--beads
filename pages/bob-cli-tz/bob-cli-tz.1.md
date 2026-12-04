# Bead: bob-cli-tz.1 — Plugin guards: tracks are never members, records, or accidental notes

[Bead Pages](../README.md) / [bob-cli-tz](README.md) / bob-cli-tz.1

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.research.7g.final.w0](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.research.7g.final.w0.md) · **Assignee:** `bob-cli-tz.1` · **Size:** small
**Created:** 2026-12-03 16:29:58 EST · **Closed:** 2026-12-03 17:03:51 EST
**Plan:** [202612/album\_tracks.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/album_tracks.md)

## Description

plugin_guards: in bob-plugins, keep `<album>/tracks/` files out of the album watcher and auto-sync, teach both record classifiers and the card species precedence the `track` kind, make a missing-track link sync instead of creating a note, and insert track links by exact path. Lands before any bob build writes tracks.

## Notes

[2026-12-03T22:03:31Z · bob-cli-tz.1] PROPOSED FOLLOW-UP: bob-plugins unit suite has 7 pre-existing failures unrelated to plugin_guards (test-ledger-tools-gcal-events.cjs x5, test-ledger-tools-pomodoro-home-chips.cjs x1, test-ledger-tools-pomodoro-themes.cjs x1; off-clock chip Live Preview decorations); identical 7 fail on pristine HEAD build -r phase worker recording pre-existing failures

[2026-12-03T22:03:37Z · bob-cli-tz.1] PROPOSED FOLLOW-UP: bob-plugins perf suite has 2 pre-existing CPU-budget failures (nav-groups-tree expanded workload, editor-update synthetic updates); identical 2 fail on pristine HEAD build -r phase worker recording pre-existing failures

[2026-12-03T22:03:51Z · bob-cli-tz.1] plugin_guards done in bob-plugins: 241l albumIsTrackPath + member/sync guards with echo-suppress (bob's own track writes never schedule trailing sync); 242d+208 classifiers learn track with album:-key Schema Card resolution and intact bob-prose-type-v1 markers; 240t track guard mounts no species; 640/641/483 missing-track links sync-once-and-open, never create; link index/suggestions pinned to exact-path. Verified: build+build:check, docs checks, affected suites 255/255 green, full unit 11146/11159 (7 pre-existing pristine failures noted), perf 43/45 (2 pre-existing pristine failures noted), bob plugins sync deployed (7 copied).

## Dependencies

- **Blocks:** [bob-cli-tz.6](bob-cli-tz.6.md) ✓ · ⧖ 2026-12-03

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-tz.1](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-tz.1/README.md) | [bob-cli-tz.1](bob-cli-tz.1.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-plugins | [`bob-plugins@f6363af`](https://github.com/bobs-org/bob-plugins/commit/f6363af5b54725cd78c919b445d961f6858dd9b8) | feat(bob-plugins): guard album tracks as generated projections | [bob-cli-tz.1](bob-cli-tz.1.md) | 2026-12-03 17:04:46 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-tz.1][1] | Need the phase scope and design file | 2 |
| read-by | [agent:bob-cli-tz.land][2] | Need the child scope and notes | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-tz.1/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-tz.land.md

<!-- sase:referenced-by:end -->
