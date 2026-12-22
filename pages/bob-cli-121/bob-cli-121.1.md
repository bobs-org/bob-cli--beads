# Bead: bob-cli-121.1 — Frosted capture panel shell with accessibility fallbacks

[Bead Pages](../README.md) / [bob-cli-121](README.md) / bob-cli-121.1

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.research.9z.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.research.9z.plan.md) · **Assignee:** `bob-cli-121.1` · **Size:** medium
**Created:** 2026-12-21 15:29:52 EST · **Closed:** 2026-12-21 21:07:09 EST
**Plan:** [202612/capture\_panel\_see\_through\_1.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/capture_panel_see_through_1.md)

## Description

frost: In bob-mac-capture, replace the capture panel's opaque window background with a behind-window frosted backdrop. It is installed as a SwiftUI background representable at the CapturePanelView root and never re-parents panel.contentView. It also adds the live Reduce Transparency and Increase Contrast fallbacks, 0.5 pt well hairlines, shadow tracking on height changes, the Translucent background toggle, the hidden backdrop key, docs, hosted tests, and the lane-cost statement.

## Notes

[2026-12-21T21:08:02Z · bob-cli-121.1] PROPOSED FOLLOW-UP: Restore docs-check headroom — the current gate fails on unchanged docs/develop/plugins/plugin-apis.md (10,737/8,000 words, tracked by bob-cli-zb) and docs/reference/plugins/bob-navigation-hotkeys.md (6,026/6,000, tracked by bob-cli-rs).

[2026-12-21T21:08:19Z · bob-cli-121.1] PROPOSED FOLLOW-UP: Post-install device acceptance — check light/dark over white, dark, opposite-theme Obsidian, saturated-image, and playing-video backdrops; verify crisp editor/agenda text and marks, live frost and non-key appearance, left/right block visibility, eye-line/title/shadow tracking and resize smoothness, square corners, event/meeting modes, live Reduce Transparency and Increase Contrast, and immediate hotkey show. Record after-install latency separately; the before signpost sample had panel-order n=2, p95=316.72 ms.

[2026-12-22T02:06:55Z · bob-cli-121.1] PROPOSED FOLLOW-UP: Settle the frost hotkey-to-panel cost with a quiet-Mac A/B — first installed-build panel-order samples (2026-12-21 20:56-20:58 EST, build 0.1.0+1005) are 284, 220, 438, 424 ms: n=4, p50 283.78, p95 437.89, versus the before sample n=2, p95 316.72 and the 2026-12-02 range of 186-303 ms. Read literally that is +38% p95, past the plan 20% limit, but it is inconclusive: the samples straddle the 20:57:46 app reinstall on a swapping Mac, and lanes frost does not touch were also slow (parse p50 1270 ms). The span missed its 60 ms budget before frost too. In code, frost adds only one invalidateShadow() to show(), and only when the height changed; behind-window compositing is unmeasured. To settle it: on an idle Mac, open the panel about 20 times with Settings > Appearance > Translucent background on, then 20 with it off, and run Scripts/capture-perf-report --last 10m panel-order after each batch (signposts age out of the log within hours). If on is more than 20% slower than off, plan item A3 applies: turn the toggle off and reopen this phase.

[2026-12-22T02:07:09Z · bob-cli-121.1] Frost landed in bob-mac-capture 20b49106, with test repairs in ed34dbaa and 7d2ea54a. Those SHAs were red themselves (fixture and test-target failures); the first green master run containing all three is 9700d631 (CI run 50937878641: Build, Test, Bundle, smoke, and install all pass; 6852 tests, 0 failures, 2 skipped), including CapturePanelTranslucencyTests 5/5 with the metrics-invariance gate, CapturePanelTitleLayoutTests 1/1, and CapturePanelEyeLineTests 7/7. No frost code has changed since. Reviewed the diff against the plan: backdrop seam, live accessibility fallbacks, hairlines, shadow tracking, setting, hidden key, and docs are all present. The docs/capture-panel.md overage this phase caused (6022/6000) is gone: 5983 words since afc004b1. Strict docs build and link check pass; docs-check lint still fails only on bob-ledger-tools.md (bob-cli-zb) and bob-navigation-hotkeys.md (bob-cli-rs). No epic symbols remain. Not settled: after-install latency (inconclusive n=4, see follow-up note), the device acceptance list, and the visual polish requested in epic note 2 for the land agent.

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
