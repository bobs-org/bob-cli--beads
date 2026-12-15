# Bead: bob-cli-q — Strip rich formatting from drag-and-drop into the Bob Mac Capture editor

[Bead Pages](../README.md) / bob-cli-q

**Status:** ✓ closed · **Resolution:** canceled · **Type:** ◆ task · **Task type:** · untyped
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.01g](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.01g.md) · **Size:** medium
**Created:** 2026-08-14 13:28:37 EDT · **Closed:** 2026-09-18 12:13:42 EDT

## Description

Approved plan plan:202608/capture_paste_plain_text.md fixed Cmd-V only. Drag-and-drop into the editor still uses AppKit native rich ingest, so browser/content drops can preserve formatting and pay the same synchronous HTML import cost. Scope: intercept text drops for the capture editor, prefer plain text with CR/LF normalization, preserve native fallthrough for non-text drops, and add macOS tests or manual verification.

## References

- [plan:202608/capture\_paste\_plain\_text.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202608/capture_paste_plain_text.md)

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-q: Strip rich formatting from drag-and-drop into the Bob Mac Capture editor [closed]"]
```
