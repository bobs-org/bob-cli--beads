# Bead: bob-cli-1a1 — Mac Capture's arrow keys do nothing in Similar tasks and other cards, because real arrows carry extra flags

[Bead Pages](../README.md) / bob-cli-1a1

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-19k.1.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-19k.1.land/README.md) · **Size:** small
**Created:** 2026-12-29 01:21:37 EST

## Description

Proposed by bob-cli-19k.1.5 (note #2) for the Similar tasks strip. The bob-cli-19k.1 land agent found the same check in 12 more key handlers. Older than that epic: the Similar tasks code dates from 01cc470e (2026-10-21).

Cause: `CaptureKeyCommandRouter.command(for:context:)` keeps every device-independent flag in `modifiers`, and these handlers take an arrow key only when `modifiers.isEmpty`. AppKit sets `.numericPad` and `.function` on every real arrow key, so the check never passes. The key then falls through as if the card did not know it.

Handlers with the check (bob-mac-capture 0be6f3cf): moveChoiceCommand, pullInChoiceCommand (reason recall and offers), pullInLinkCommand, pullInLinkNameCommand, inboxRouteChoiceCommand, refParentPickerCommand, similarFocusedCommand, relationLabelPromptCommand, pickerCommand, stashPickerCommand, templateShelfCommand.

Fix: compare `strippedReturnModifiers(modifiers)` for the arrow keys, as `spellingStripKey` already does. Then send `[.numericPad, .function]` with every arrow in the router tests. Today they send bare arrows, so they pass. CaptureSpellingStripRouterTests shows the form.

Not tried in the running app: check one card by hand first, in case a list view handles the arrows itself.

---

\## Bug

- **Location:** `bob-mac-capture Sources/BobMacCapture/CaptureKeyCommandRouter.swift (similarFocusedCommand and the other handlers that test modifiers.isEmpty for arrows)`

1. On the Mac, build an NSEvent from a CGEvent for key codes 123 to 126 and print its flags. All four carry `.numericPad` and `.function`, so `modifiers.isEmpty` is false (run by the land agent on macOS 26.5).
2. Read `similarFocusedCommand`: with those flags, Left, Right, Up and Down return nil. The controller changes no flags before it calls the router.


Up, Down, Left and Right are documented for these cards but likely do nothing. Control-N and Control-P still work where a card has them; the Similar tasks strip has no such keys.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-1a1: Mac Capture's arrow keys do nothing in Similar tasks and other cards, because real arrows carry extra flags [open]"]
```
