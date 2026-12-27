# Bead: bob-cli-18r — Test the VoiceOver texts of the agent home card in Mac Capture

[Bead Pages](../README.md) / bob-cli-18r

**Status:** ○ open · **Type:** ◆ task · **Task type:** ✦ feature
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-183.1.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-183.1.land/README.md) · **Size:** small
**Created:** 2026-12-27 06:34:06 EST

## Description

The home and name card in Mac Capture (`bob-cli-183.1.5`, bob-mac-capture `8ca55d24`) has two VoiceOver texts that are made by replacing a phrase in other text. If the other text changes, the replacement does nothing and no test fails:

- `mustMoveAccessibilityText` in `CaptureInboxRouteChoiceView.swift` drops the Shift-Return sentence, because an agent's inbox task cannot be kept.
- The preview line in `CaptureAgentHomeFields.swift` turns `↩ choose` into `press Return to choose`.

Both read correctly today; the phase checked them in the source. `CapturePullInRequirementCardTests` already tests a footer's text this way.

---

\## Feature proposal

Assert the inbox card's must-move text and the preview line's spoken text in the Mac Capture tests, light and test-only.

The epic only had to check the labels, and it did. The app behaves correctly, and landing a Mac test costs a macOS CI run of about 40 minutes.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-18r: Test the VoiceOver texts of the agent home card in Mac Capture [open]"]
```
