# Bead: bob-cli-10s.2 — Run Mac coexistence/Chrome spike, add Apple Events entitlements, and extend glass toast primitives

[Bead Pages](../README.md) / [bob-cli-10s](README.md) / bob-cli-10s.2

**Status:** ◐ in_progress · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.research.9o.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.research.9o.plan.md) · **Assignee:** `bob-cli-10s.2` · **Size:** small
**Created:** 2026-12-18 07:58:16 EST
**Plan:** [202612/highlights\_link\_hints.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/highlights_link_hints.md)

## Description

mac-spike-packaging: execute the live Mac verification spike for non-activating panel Hammerspoon AX coexistence and Chrome AppleScript background tabs, add Hardened Runtime Apple Events packaging/CI checks, expose SettingsWindowController.isVisible, and add bottom-center backgroundTab toast support to GlassPanelHost and RefsGlassToastController.

## Notes

[2026-12-18T13:02:58Z · bob-cli-10s.2] Live spike status: ssh mac was reachable and Chrome processes were present, but the required AX coexistence and background-tab interaction probes were not completed; no behavior results are claimed. Verification remains incomplete: this host has no Swift toolchain (just portable-check fails with swift: command not found), and macOS CI must pass before this phase can close.

## Dependencies

- **Blocks:** [bob-cli-10s.4](bob-cli-10s.4.md) ◐ · ⧖ 2026-12-18

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-10s.2](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-10s.2/README.md) | [bob-cli-10s.2](bob-cli-10s.2.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-mac-capture | [`bob-mac-capture@8ba15de`](https://github.com/bobs-org/bob-mac-capture/commit/8ba15de4e2ea361d7a6362baef9f4cc4d2c11ae8) | feat(refs): add background tab toast and Apple Events packaging | [bob-cli-10s.2](bob-cli-10s.2.md) | 2026-12-18 08:04:07 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-10s.2][1] | Need prior phase notes and design details | 2 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-10s.2/README.md

<!-- sase:referenced-by:end -->
