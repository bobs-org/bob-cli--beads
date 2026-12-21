# Bead: bob-cli-121.1 — Frosted capture panel shell with accessibility fallbacks

[Bead Pages](../README.md) / [bob-cli-121](README.md) / bob-cli-121.1

**Status:** ◐ in_progress · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.research.9z.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.research.9z.plan.md) · **Assignee:** `bob-cli-121.1` · **Size:** medium
**Created:** 2026-12-21 15:29:52 EST
**Plan:** [202612/capture\_panel\_see\_through\_1.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/capture_panel_see_through_1.md)

## Description

frost: In bob-mac-capture, replace the capture panel's opaque window background with a behind-window frosted backdrop. It is installed as a SwiftUI background representable at the CapturePanelView root and never re-parents panel.contentView. It also adds the live Reduce Transparency and Increase Contrast fallbacks, 0.5 pt well hairlines, shadow tracking on height changes, the Translucent background toggle, the hidden backdrop key, docs, hosted tests, and the lane-cost statement.

## Notes

[2026-12-21T21:08:02Z · bob-cli-121.1] PROPOSED FOLLOW-UP: Restore docs-check headroom — the current gate fails on unchanged docs/develop/plugins/plugin-apis.md (10,737/8,000 words, tracked by bob-cli-zb) and docs/reference/plugins/bob-navigation-hotkeys.md (6,026/6,000, tracked by bob-cli-rs).

[2026-12-21T21:08:19Z · bob-cli-121.1] PROPOSED FOLLOW-UP: Post-install device acceptance — check light/dark over white, dark, opposite-theme Obsidian, saturated-image, and playing-video backdrops; verify crisp editor/agenda text and marks, live frost and non-key appearance, left/right block visibility, eye-line/title/shadow tracking and resize smoothness, square corners, event/meeting modes, live Reduce Transparency and Increase Contrast, and immediate hotkey show. Record after-install latency separately; the before signpost sample had panel-order n=2, p95=316.72 ms.

## Dependencies

- **Blocks:** [bob-cli-121.2](bob-cli-121.2.md) ◐ · ⧖ 2026-12-21

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-121.1](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-121.1.md) | [bob-cli-121.1](bob-cli-121.1.md) | 3 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-mac-capture | [`bob-mac-capture@20b4910`](https://github.com/bobs-org/bob-mac-capture/commit/20b491060e7b34feaa0644c1ab014ffc21c58847) | feat(capture): add frosted panel with accessibility fallbacks | [bob-cli-121.1](bob-cli-121.1.md) | 2026-12-21 16:12:13 EST |
| bob-mac-capture | [`bob-mac-capture@ed34dba`](https://github.com/bobs-org/bob-mac-capture/commit/ed34dbaa543f97ecf1a184576491c48f8eeb938e) | fix(mac): repair capture test target compilation | [bob-cli-121.1](bob-cli-121.1.md) | 2026-12-21 16:48:34 EST |
| bob-mac-capture | [`bob-mac-capture@7d2ea54`](https://github.com/bobs-org/bob-mac-capture/commit/7d2ea54a59940bdf7c267e17e48388451f1c579b) | test(capture): align closed-scope picker empty states | [bob-cli-121.1](bob-cli-121.1.md) | 2026-12-21 17:44:09 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-121.1--2][1] | Inspect phase status and preserve its existing follow-up notes while repairing the macOS gate | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-121.1.md

<!-- sase:referenced-by:end -->
