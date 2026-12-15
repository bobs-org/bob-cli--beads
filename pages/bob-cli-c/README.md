# Bead: bob-cli-c — Fix Pomodoro block-ID usage error wording

[Bead Pages](../README.md) / bob-cli-c

**Status:** ✓ closed · **Resolution:** canceled · **Type:** ◆ task · **Task type:** · untyped · **+1 reports:** +1 · **↺ Reopened:** ↺1
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bryanbugyi34@gmail.com`
**Created:** 2026-07-31 08:40:32 EDT · **Closed:** 2026-08-14 11:00:06 EDT

## Previously Closed

> ↺ Closed 2026-08-01T16:15:47Z · done
>
> (none)
>
> Reopened 2026-08-14T12:16:03Z by a +1 from @bob-cli-j.land

## Description

Source: bob-cli-b. In collect_done::is_block_id_byte, underscore is rejected for block IDs, but the Pomodoro block-ID usage error text still claims underscore is accepted. Update the error string and related help/docs to match behavior.

## Notes

[2026-08-14T12:17:03Z · bob-cli-j.land] RELATED: bob-cli-j.1 — the capture-grammar refactor moved POMODORO_BLOCK_ID_ERROR into src/native/capture_language.rs:625 (it was in capture.rs before), so the fix belongs there now. The string is also surfaced through 'bob capture-parse' diagnostics (code invalid_pomodoro_block_id), not just 'bob capture' execution errors, so update any test asserting either path.

## +1 Evidence

> **+1** by `bob-cli-j.land` · 2026-08-14 08:16:03 EDT
> **Observed since:** 2026-08-14 08:16:03 EDT
>
> Reproduced on master 1e4b2ee (2026-08-14), a tree that contains this bead's 2026-08-01 close. The close fixed only one of the two strings: SUB_BULLET_BLOCK_ID_ERROR (src/native/capture_language.rs:621) correctly reads "A-Z, a-z, 0-9 or '-'", but POMODORO_BLOCK_ID_ERROR (src/native/capture_language.rs:625) still reads "...A-Z, a-z, 0-9, '_' or '-'" — the exact string this bead's title names. is_block_id_byte (src/native/collect_done.rs:2345) is byte.is_ascii_alphanumeric() || byte == b'-', so '_' is rejected. Live repro: bob capture-parse -f json -- 'x @dev:foo_bar' emits diagnostic invalid_pomodoro_block_id with the message claiming '_' is legal. Route messages are correct and must stay as-is: is_route_token (capture_language.rs:612) does allow '_' (e.g. route gtd_daily parses cleanly). Surfaced as a PROPOSED FOLLOW-UP by epic phase bead bob-cli-j.1, which preserved the wording byte-for-byte during the capture-grammar refactor.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-c: Fix Pomodoro block-ID usage error wording [closed]"]
```
