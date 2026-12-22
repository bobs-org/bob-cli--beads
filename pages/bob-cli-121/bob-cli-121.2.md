# Bead: bob-cli-121.2 — Hold-Option Peek quasimode

[Bead Pages](../README.md) / [bob-cli-121](README.md) / bob-cli-121.2

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.research.9z.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.research.9z.plan.md) · **Assignee:** `bob-cli-121.2` · **Size:** medium
**Created:** 2026-12-21 15:29:52 EST · **Closed:** 2026-12-21 23:08:18 EST
**Plan:** [202612/capture\_panel\_see\_through\_1.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/capture_panel_see_through_1.md)

## Description

peek: In bob-mac-capture, add a pure CapturePeekPolicy state machine in CaptureCore, testable on Linux. The controller wires it through the existing local event monitor so that holding Option alone fades the capture panel to a ghost, and every exit restores the panel instantly and idempotently. Also adds the Hold Option to peek toggle, Reduce Motion handling, keyboard and panel docs, and the conditional decision record.

## Notes

[2026-12-22T03:09:51Z · bob-cli-121.2] PROPOSED FOLLOW-UP: Post-install Peek acceptance on the Mac (extends the bob-cli-121.1 device list) — (1) hold Option alone over a white article, a dark page and opposite-theme Obsidian, and check that 13 pt body text behind the panel is readable at alpha 0.12; (2) check that every exit restores: Option up, any key, click, Command-Tab away, Escape, Ctrl-Tab, submit; (3) an Option-arrow or Option-Return burst never flashes the panel; (4) opening with Control-Shift-Command-I and still holding a modifier never peeks; (5) Reduce Motion makes both fades immediate; (6) Settings > Appearance > Hold Option to peek turns it off live, including mid-peek; (7) Peek works with Translucent background off and in event-note and meeting-note modes. Hosted tests cover alpha on every exit, but not what the page behind looks like.

[2026-12-22T03:10:00Z · bob-cli-121.2] PROPOSED FOLLOW-UP: Record after-install hotkey-to-panel for Peek — not measured, because agents cannot install the build. BEFORE, from the installed frost build 0.1.0+1005 (signposts 2026-12-21 20:49-21:12 EST): panel-order n=5, p50 424.10, p95 541.07 ms; keystroke-to-paint n=348, p50 37.91, p95 60.60 ms. The Mac was loaded (load average about 4.5) and panel-order missed its 60 ms budget before Peek too, so take the AFTER sample in the same quiet-Mac session as the bob-cli-121.1 frost A/B. Lane cost by code: show adds one modifier read, one policy step and one alphaValue assignment; become-key repeats them; keyDown adds one O(1) policy step; no subprocess and no model publication (a hosted test asserts zero).

[2026-12-22T03:10:09Z · bob-cli-121.2] PROPOSED FOLLOW-UP: Decide whether to record the frosted-panel decision — the reviewer chose record_frosted_decision = no, so no memory was changed. Proposed strand, drafted from the epic plan; the research report could not be opened here because SASE refused to clone the research sidecar (20.76 GB free, 21.47 GB required), so check it against the report section "Afterwards, record the decision". Title: The Capture Panel Is Frosted, And See-Through Is A Quasimode. Applies to: Bob Mac Capture. Claim: the panel rests at full window alpha over a behind-window frost; holding Option alone (Peek) is the only see-through, it reverts itself and is never persisted; there is no opacity slider; Reduce Transparency makes the panel opaque and Increase Contrast strengthens the well outlines. Why: static window alpha dims every glyph, and text over text is the worst case for transparency (Harrison et al. CHI 95, Harrison and Kurtenbach UIST 95, Ishak and Feiner UIST 04); contrast modeling put the agenda link blue under 4.5:1 at 90 percent alpha. Rejected: uniform translucency at rest, an opacity slider, click-through while peeking. Cost: CI cannot photograph the frost, and there is no ambient read-through. Reopens when: Apple fixes or deprecates the backdrop APIs, or Peek goes unused while Bryan still asks for ambient see-through. Evidence: plan:202612/capture_panel_see_through_1.md and research:202612/capture_panel_see_through/capture_panel_see_through__final.md.

[2026-12-22T03:10:18Z · bob-cli-121.2] Peek is implemented in bob-mac-capture on base afc004b1 and gated before landing: Scripts/macos-ci-check run 50954605600 passed Lint, Build, Test, Bundle, smoke and install (6886 tests, 0 failures, 2 skipped), including CapturePanelPeekTests 8/8, CapturePanelTranslucencyTests 5/5 and CapturePeekPolicyTests. Athena portable-check: 3681 tests, 0 failures. Mac scratch bundle and all four test-target typechecks passed. Docs: strict build and link check pass; docs-check lint still fails only on bob-ledger-tools.md and bob-navigation-hotkeys.md, both in bob-plugins (bob-cli-zb, bob-cli-rs). keyboard.md is at 5990 of 6000 words after trimming repeated prose, and capture-panel.md at 5984, so the next edit to either needs headroom first. The base master run failed only on the SaseLspStoreTests sase-menu timeout already noted on bob-cli-11y.7 and bob-cli-11x.7; that test passed in this gate. Remaining: green CI on the exact pushed SHA, then close this phase.

[2026-12-22T04:08:18Z · bob-cli-121.2--1] Verified green CI on the exact pushed SHA: bob-mac-capture 39541229a9072f3c8f73c6925feb337e6d0a48aa is the tip of origin/master, and its master push run 50960960780 passed Lint, Build, Test, Bundle, signature, launch smoke test and install/reinstall. 6886 tests, 0 failures, 2 skipped, including CapturePanelPeekTests 8/8, CapturePeekPolicyTests 16/16 and CapturePanelTranslucencyTests 5/5. No epic-symbol entries. Not measured: after-install hotkey-to-panel latency (note 2) and how Peek looks on the Mac (note 1).

## Dependencies

- **Depends on:** [bob-cli-121.1](bob-cli-121.1.md) ✓ · ⧖ 2026-12-21

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-121.2](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-121.2.md) | [bob-cli-121.2](bob-cli-121.2.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-mac-capture | [`bob-mac-capture@3954122`](https://github.com/bobs-org/bob-mac-capture/commit/39541229a9072f3c8f73c6925feb337e6d0a48aa) | feat(capture): hold Option to peek behind the panel | [bob-cli-121.2](bob-cli-121.2.md) | 2026-12-21 22:12:28 EST |
