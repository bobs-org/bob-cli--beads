# Bead: bob-cli-13z — Keep %t placeholder masks out of draft task picker titles and routes

[Bead Pages](../README.md) / bob-cli-13z

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-134.1.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-134.1.land/README.md) · **Size:** medium
**Created:** 2026-12-23 02:58:15 EST

## Description

\## Bug

- **Location:** `src/native/capture_complete/engine.rs template_completion_gate and capture_complete/draft_candidates.rs`

Use bob capture-complete -D -f json at the end of the sigil in `Trip {0} @home^trip-{0}@ %t` followed by lines `- Book ^book`, `- Pay`, `- see &`, a blank line, `one`, `two`. Compare &, *, ~, ~~ and ((. The same-length template mask is parsed as literal text and returned as display fields, including home_trip_xxx. See also bob-mac-capture Tests/Fixtures/draft-link-complete-disabled.json. Keep the mask internal and show the original placeholder or omit unknowable display fields. Preserve byte ranges and the existing template splice restrictions.

The masked route looks like an actual destination. The disabled (( rows omit link_target but can still display the masked fields.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-13z: Keep %t placeholder masks out of draft task picker titles and routes [open]"]
```
