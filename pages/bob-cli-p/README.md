# Bead: bob-cli-p — Decide and implement NBSP normalization for capture input

[Bead Pages](../README.md) / bob-cli-p

**Status:** ✓ closed · **Resolution:** canceled · **Type:** ◆ task · **Task type:** · untyped
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.01g](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.01g.md) · **Size:** large
**Created:** 2026-08-14 13:28:28 EDT · **Closed:** 2026-09-18 12:13:42 EDT

## Description

Approved plan plan:202608/capture_paste_plain_text.md left NBSP normalization out of the Cmd-V plain-text paste fix. Web copies can contain U+00A0; because it is not an ASCII space, marker parsing such as @route, s:<N>, and p:<N> can look right but route wrong. Scope: decide whether pasted-only or all capture input should fold NBSP to space across bob-cli and bob-mac-capture, implement the chosen grammar behavior, and cover marker parsing tests.

## References

- [plan:202608/capture\_paste\_plain\_text.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202608/capture_paste_plain_text.md)

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-p: Decide and implement NBSP normalization for capture input [closed]"]
```
