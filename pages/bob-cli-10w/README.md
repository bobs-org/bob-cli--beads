# Bead: bob-cli-10w — Use non-activating Chrome MV3 native-messaging transport for Highlights Shift+F link hints

[Bead Pages](../README.md) / bob-cli-10w

**Status:** ○ open · **Type:** ◆ task · **Task type:** ✦ feature
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.bob-cli-10s.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-10s.land/README.md) · **Size:** large
**Created:** 2026-12-18 16:36:00 EST

## Description

\## Feature proposal

Add a true non-activating background Chrome tab transport for Highlights `Shift+F` link hints in `bob-mac-capture` (evaluating and implementing the research contingency: an MV3 Chrome extension plus native messaging host calling `chrome.tabs.create({windowId, url, active: false})`) and verify on a live Mac normal Chrome window that the selected tab stays unchanged with zero Chrome activation and zero Space switches. Do not revert to foreground opening or a focus switch-back hack.

\### Live Spike Evidence (from `bob-cli-10s.2` Notes #2 & #4)

- Tested live on macOS 26.5 (25F71) against Google Chrome `159.0.8154.60` and `159.0.8154.110` (normal window with vertical tabs enabled, current Space) with both `kitty` and Highlights frontmost.
- The approved `/usr/bin/osascript` `on run argv` script (`make new tab at end of tabs of targetWin with properties {URL:targetURL}` + restore `active tab index`) appended one tab, preserved window/index/selected tab ID, and returned `OK:<tabId>` with no Space switch, **but unconditionally activated Google Chrome and stole focus** (2/2 runs on `.60` and 2/2 runs on `.110`).
- Root-cause isolation proved Chrome 159 `TabAppleScript::setURL:` unconditionally triggers activation (creating a blank tab + restoring active index did not activate, while setting `URL` on that already-inactive tab fired `NSWorkspace.didActivateApplicationNotification`). JXA `tabs.push`, `NSWorkspace.open(..., activates: false)`, `/usr/bin/open -g -a "Google Chrome"`, and AppleScript `open location` also activated Chrome.
- `ChromeOsascriptBackgroundTab` (`Sources/BobMacCapture/Refs/HighlightsLinkHintsDispatcher.swift`) currently implements the locked `preserve_tab` `osascript` transport per `bob-cli-10s` DECISIONS; `OK:<id>` must not be treated as proof of non-activation.
- Research contingency in `file:explicit:9af3d102f991e85dd19d481e` measured `chrome.tabs.create({windowId, url, active: false})` at `~29.9 ms` with zero `tabs.onActivated`.

Proposed by `bob-cli-10s.2` (Note #5) and `bob-cli-10s.4` (Note #1), triaged by the `bob-cli-10s` land agent.


The approved epic plan `plan:202612/highlights_link_hints.md` (`bob-cli-10s`) locked `/usr/bin/osascript` `preserve_tab` as the `Shift+F` Chrome transport with zero browser extension or native messaging host. Replacing `osascript` with an MV3 Chrome extension and native messaging host requires reopening the transport architecture decision with Bryan and designing separate extension packaging, installation, and IPC outside `bob-cli-10s`.

## References

- file:explicit:9af3d102f991e85dd19d481e
- [plan:202612/highlights\_link\_hints.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/highlights_link_hints.md)

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-10w: Use non-activating Chrome MV3 native-messaging transport for Highlights Shift+F link hints [open]"]
```
