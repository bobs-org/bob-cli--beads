# Bead: bob-cli-zl — Same-stem notes in different folders cannot reread their \_N print the same day once it is filed

[Bead Pages](../README.md) / bob-cli-zl

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-z0.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-z0.land/README.md) · **Size:** medium
**Created:** 2026-12-16 08:19:09 EST

## Description

\## Bug

- **Location:** `src/native/highlights_ref/recapture.rs preflight_for_stem; plan_default_target`

Proposed by bob-cli-z0.3 (note #1, PROPOSED FOLLOW-UP), found by reading the code, not reproduced. Note A (folder x/notes.md) prints notes_YYMMDD. Note B (folder y/notes.md) then prints notes_YYMMDD_2. Once B's copy is filed, a second B snapshot that day should read it again as notes_YYMMDD_2__v2, but it refuses 'already captured'. Suspected root cause: recapture::preflight_for_stem probes only the unsuffixed dated stem, and plan_default_target refuses a filed same-reference _N occupant. Reproduce first in a scratch vault, using bob prose snapshot or bob snapshots keep -w twice on B with intake on.

A second same-day print of the second same-stem note is refused instead of producing a __v2 reading copy. This is rare: it needs two notes with the same stem, both printed on the same day.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-zl: Same-stem notes in different folders cannot reread their _N print the same day once it is filed [open]"]
```
