# Bead: bob-cli-q0 — bob ref meet: Mac-only Wispr Flow local-store notes adapter, schema-probed and doctor-gated

[Bead Pages](../README.md) / bob-cli-q0

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ✦ feature
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.bob-cli-pw.land` · **Size:** large
**Created:** 2026-11-25 08:15:31 EST

## Description

\## Feature proposal

Add a Mac-only Wispr Flow local-store adapter so `bob ref meet` (and Bob Mac Capture's Meeting Notes sheet) can read a meeting's notes from Wispr's local store, not only from the clipboard. The store is undocumented, so the adapter must probe the schema before reading, report its health through `bob ref doctor`, and degrade to the clipboard/file contract when the probe fails.

Source: the "Deferred" section of plan:202611/meeting_notes_event_refs.md (epic bob-cli-pw).

---

\## Feature proposal

\## Feature proposal

Add a Mac-only Wispr Flow local-store adapter so `bob ref meet` (and Bob Mac Capture's Meeting Notes sheet) can read a meeting's notes from Wispr's local store, not only from the clipboard. The store is undocumented, so the adapter must probe the schema before reading, report its health through `bob ref doctor`, and degrade to the clipboard/file contract when the probe fails.

Source: the "Deferred" section of plan:202611/meeting_notes_event_refs.md (epic bob-cli-pw).


Epic bob-cli-pw deliberately shipped only the producer-agnostic paste/file/stdin contract and listed the undocumented Wispr store adapter as later work.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-q0: bob ref meet: Mac-only Wispr Flow local-store notes adapter, schema-probed and doctor-gated [ready]"]
```
