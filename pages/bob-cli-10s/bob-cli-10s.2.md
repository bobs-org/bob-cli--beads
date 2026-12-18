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

[2026-12-18T13:37:59Z · bob-cli-10s.2] Live Mac verification spike completed on macOS 26.5 (25F71), Highlights running, Hammerspoon running, Google Chrome 159.0.8154.60 (normal window id=648481827, vertical tabs enabled, current Space).

PROBE A (Hammerspoon AX coexistence) — PASS:
- Tested as a signed LSUIElement .app bundle (ProbeA.app) launched via open -n while net.kovidgoyal.kitty (pid 9218) stayed frontmost, observed from a separate WindowServer-connected observer (NSApplication.shared, .prohibited) mirroring ~/.hammerspoon/highlights_tab_keys.lua focused_pid_and_role and focus_owned_by_highlights.
- Verified configuration: NSPanel with styleMask [.borderless, .nonactivatingPanel], canBecomeKey=true, canBecomeMain=false, level=.floating, collectionBehavior=[.fullScreenAuxiliary, .transient, .ignoresCycle], isOpaque=false, backgroundColor=.clear, hasShadow=false, hidesOnDeactivate=false, isReleasedWhenClosed=false, becomesKeyOnlyIfNeeded=false, ignoresMouseEvents=true; firstResponder = HighlightsHintKeyView: NSView with acceptsFirstResponder=true, isAccessibilityElement()=true, accessibilityRole()=.group, accessibilityLabel()="Highlights link hints"; shown via panel.makeKeyAndOrderFront(nil) + panel.makeFirstResponder(keyView) without NSApp.activate.
- Result: frontmost app never changed (zero activation); system-wide kAXFocusedUIElementAttribute immediately reported pid=ProbeA, role=AXGroup, desc="Highlights link hints" (both ignoresMouseEvents=true and false), and kAXFocusedApplicationAttribute reported pid=ProbeA. Hammerspoon make_can_arm() (pid ~= hpid) and focus_owned_by_highlights() yield automatically. Calling panel.orderOut(nil) restored focus cleanly to pid=9218 (AXTextArea). No NSControl or hidden NSTextField fallback is needed; Phase 4 should explicitly set panel.becomesKeyOnlyIfNeeded = false.

PROBE B (Chrome 159 AppleScript inactive background tab) — BLOCKER (UNFIXABLE FOCUS ACTIVATION):
- Tested live against Chrome 159.0.8154.60 with net.kovidgoyal.kitty frontmost, monitoring NSWorkspace.didActivateApplicationNotification and before/after frontmostApplication + tab state (all probe tabs closed afterward):
  * Plan osascript (on run argv, make new tab at end of tabs of targetWin with properties {URL:targetURL}, restore active tab index): preserved active tab index (1) and active tab ID (648481829), passed quoted URLs safely, returned "OK:<tabId>" (640-645 ms cold, 203-259 ms warm), BUT ACTIVATED GOOGLE CHROME AND STOLE FOCUS (fm_before=net.kovidgoyal.kitty -> fm_after=com.google.Chrome, 2/2 runs).
  * make new tab ... with properties {URL:...} without index restore: activated Chrome (704.6 ms).
  * tell targetWin to make new tab with properties {URL:...}: activated Chrome (286.7 ms).
  * JXA targetWin.tabs.push(chrome.Tab({url:...})): activated Chrome (391.5 ms).
  * Root-cause isolation: make new tab at end of tabs of w (blank NTP, no URL) + set active tab index of w to savedIdx did NOT activate Chrome (fm stayed net.kovidgoyal.kitty), and set active tab index alone did NOT activate Chrome (165.6 ms); calling set URL of t to targetURL on that already-inactive tab immediately fired ACTIVATED:com.google.Chrome:46598, proving Chrome 159 TabAppleScript::setURL: unconditionally triggers activation.
  * Launch Services / AppleScript alternatives also activated Chrome and switched active tab: NSWorkspace.shared.open([url], withApplicationAt: chromeURL, configuration: activates=false) (723.0 ms), /usr/bin/open -g -a "Google Chrome" (457.8 ms), and AppleScript open location (481.9 ms).
  * /Applications/Google Chrome.app/Contents/Resources/scripting.sdef exposes no non-activating tab-creation or background-navigation property, and Chrome runs without --remote-debugging-port.

BLOCKER: Per plan:202612/highlights_link_hints.md Phase 2 (mac-spike-packaging), stopping and keeping bob-cli-10s.2 open so bob-cli-10s.4 (overlay-dispatch) does not build a focus-stealing osascript Chrome transport. True non-activating background Chrome tabs on Chrome 159 require pivoting F transport to the research report's MV3 Chrome extension + native messaging host contingency (chrome.tabs.create({windowId, url, active:false}), ~29.9 ms, zero tabs.onActivated in file:explicit:9af3d102f991e85dd19d481e) or an explicit product decision from Bryan.

Code & verification status (bob-mac-capture): fixed compile error (internal showBottomCenter + fadeOut default arg), fixed Reduce Motion bug (preserving holdDuration while setting fadeIn/fadeOut=0 and rises=false), cleaned empty-value toast layout/accessibilityLabel, clamped GlassPanelHost.bottomCenter, formatted entitlements/ci.yml check, and added RefsCopyComponentsTests + SettingsWindowControllerTests. Verified locally/remotely: just check-scripts (79/79), just portable-check on athena (3490 tests, 0 failures, 0 format warnings on touched lines), Mac scratch Scripts/bundle.sh + plutil + PlistBuddy + codesign entitlements + typecheck-tests.sh (all 4 targets PASS). Staging Scripts/macos-ci-check via /sase_monitor to repair and land green master.

[2026-12-18T14:58:34Z · bob-cli-10s.2--3] macOS 26 CI passed via ./Scripts/macos-ci-check (GitHub Actions run 50314354321: https://github.com/bobs-org/bob-mac-capture/actions/runs/50314354321, snapshot SHA 4b960cc863adde9b3c62d0b3251d79d8c20aa569). All required macOS 26 SwiftPM steps succeeded: Check scripts, Lint Swift formatting, Build, Test, Bundle, Verify plist and signature, Launch smoke test, and Install and reinstall. Keeping bob-cli-10s.2 open because Probe B hit an unfixable Chrome 159 focus-activation blocker (gating bob-cli-10s.4 until Bryan decides on the MV3 extension contingency).

## Dependencies

- **Blocks:** [bob-cli-10s.4](bob-cli-10s.4.md) ◐ · ⧖ 2026-12-18

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-10s.2](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-10s.2.md) | [bob-cli-10s.2](bob-cli-10s.2.md) | 2 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-mac-capture | [`bob-mac-capture@8ba15de`](https://github.com/bobs-org/bob-mac-capture/commit/8ba15de4e2ea361d7a6362baef9f4cc4d2c11ae8) | feat(refs): add background tab toast and Apple Events packaging | [bob-cli-10s.2](bob-cli-10s.2.md) | 2026-12-18 08:04:07 EST |
| bob-mac-capture | [`bob-mac-capture@5f10a25`](https://github.com/bobs-org/bob-mac-capture/commit/5f10a25b12e6a3edba3db188ea30c167d70465fb) | fix(refs): repair bottom-center toast primitives, entitlements check, and add unit tests | [bob-cli-10s.2](bob-cli-10s.2.md) | 2026-12-18 09:59:36 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-10s.2][1] | Need prior phase notes and design details | 2 |
| read-by | [agent:bob-cli-10s.2--3][1] | Inspect existing notes on bob-cli-10s.2 before appending CI verification note | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-10s.2.md

<!-- sase:referenced-by:end -->
