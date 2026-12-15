# Bead: bob-cli-r — Add a bounded policy for very large Bob Mac Capture pastes

[Bead Pages](../README.md) / bob-cli-r

**Status:** ✓ closed · **Resolution:** canceled · **Type:** ◆ task · **Task type:** · untyped
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.01g](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.01g.md) · **Size:** large
**Created:** 2026-08-14 13:28:47 EDT · **Closed:** 2026-09-18 12:13:42 EDT

## Description

Approved plan plan:202608/capture_paste_plain_text.md leaves very large pastes unbounded. Plain-text paste avoids rich import, but any large text edit still triggers the post-edit capture-parse and dry-run cascade without a size ceiling. It is cheap today for normal text, but unbounded in principle. Scope: define and implement a user-facing size/performance policy for large paste/edit events, keeping typing responsive and preserving draft correctness.

## References

- [plan:202608/capture\_paste\_plain\_text.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202608/capture_paste_plain_text.md)

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-r: Add a bounded policy for very large Bob Mac Capture pastes [closed]"]
```
