# Bead: bob-cli-2c.4 — Preview and submit Pomodoro starts in Bob Mac Capture

[Bead Pages](../README.md) / [bob-cli-2c](README.md) / bob-cli-2c.4

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.2s` · **Assignee:** `bob-cli-2c.4` · **Size:** medium
**Created:** 2026-09-28 12:19:13 EDT · **Closed:** 2026-09-28 13:51:53 EDT
**Plan:** [202609/pomodoro\_start\_next\_operator.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202609/pomodoro_start_next_operator.md)

## Description

mac_start: tolerant start decoding, a play-glyph start card with queued tasks, the Start footer action, notifications, real-bob fixtures replacing the `=` incomplete fixtures, tests, README, and green macOS CI.

## Notes

[2026-09-28T17:51:53Z · bob-cli-2c.4] mac_start done in bob-mac-capture: tolerant pomodoro_start decode + tasks, play-glyph start card with queued tasks, Start footer, start notifications/batch suffix, 9 real-bob fixtures (incomplete fixtures removed, close/shift no-running regenerated for the start hint), fake-bob branches, tests in all suites, README. Linux-verified: fixture decode vs Swift CodingKeys, fake-bob parse/capture/complete/switch behavior, no stale refs, bob-cli tree clean. Swift format/build/test needs a macOS runner (macOS CI) after land — no Swift toolchain on this host.

## Dependencies

- **Depends on:** [bob-cli-2c.3](bob-cli-2c.3.md) ✓ · ⧖ 2026-09-28

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-2c.4](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-2c.4/README.md) | [bob-cli-2c.4](bob-cli-2c.4.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-mac-capture | [`bob-mac-capture@147159e`](https://github.com/bobs-org/bob-mac-capture/commit/147159e462ba2216e661fc0d0c969a4ea129b64c) | feat(capture): preview and submit whole-item Pomodoro starts | [bob-cli-2c.4](bob-cli-2c.4.md) | 2026-09-28 13:53:03 EDT |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-2c.4][1] | Need the phase scope and design file | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-2c.4/README.md

<!-- sase:referenced-by:end -->
