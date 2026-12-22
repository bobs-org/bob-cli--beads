# Bead: bob-cli-12y — snooze-accept scratch app shares the installed Capture app's draft stash and refs files

[Bead Pages](../README.md) / bob-cli-12y

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-129.1.land--code](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-129.1.land.md) · **Size:** small
**Created:** 2026-12-22 09:42:21 EST

## Description

The acceptance harness promises never to disturb production Bob Mac Capture, but a scratch app it launches reads and writes the installed app's own files.

Five stores (`FileCanceledDraftStashStore`, `NoteGotoOpenLogStore`, `RefsSnapshotStore`, `RefsOpenLogStore`, `RefsNewMarkStore`) hard-code the folder `~/Library/Application Support/org.bobs.bob-mac-capture`, whatever the running bundle ID is. `launch_scratch` sets only `XDG_STATE_HOME` and `BOB_DIR`. Found by reading the code while building an isolated timing run for bob-cli-129.1; no lost data has been observed.

Root cause and fix: launch the scratch app with `CFFIXED_USER_HOME` (and `HOME`) set to a folder under the harness root. A small Swift program on the Mac confirmed that this moves `applicationSupportDirectory` and the home directory. `cfprefsd` still keeps the scratch defaults domain in the real Preferences folder, so `down` must keep deleting it. Have `guard` compare the production folder before and after.

---

\## Bug

- **Location:** `bob-mac-capture Scripts/snooze-accept.sh launch_scratch; Sources/CaptureCore/CanceledDraftStashStore.swift and Sources/RefsCore/RefsStores.swift bundleIdentifier`

Run Scripts/snooze-accept.sh up on the Mac, then compare modification times in ~/Library/Application Support/org.bobs.bob-mac-capture after the scratch app refreshes refs.

An acceptance run can replace Bryan's saved drafts, refs snapshot and open history.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-12y: snooze-accept scratch app shares the installed Capture app's draft stash and refs files [open]"]
```
