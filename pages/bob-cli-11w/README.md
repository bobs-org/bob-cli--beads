# Bead: bob-cli-11w — Long record titles fail with raw 'File name too long (os error 36)': title-derived stems are not length-capped

[Bead Pages](../README.md) / bob-cli-11w

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.research.9x.cld](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.research.9x.cld/README.md) · **Size:** small
**Created:** 2026-12-21 08:35:18 EST

## Description

\## Bug

- **Location:** `src/native/records/stem.rs normalize_stem; src/native/capture_record.rs resolved_destination; bob records new planner`

In a scratch vault holding a root album `quote` (noun `quote`, required `area`), run
`bob records new quote "<a ~450-character sentence>" -s area=mind` with no `-S/--stem`.
`resolved_destination` (src/native/capture_record.rs) and the `records new` planner
derive the stem with `records::stem::normalize_stem(title)`, which has no length cap.
The planner then fails while reading the target:
`bob records new: read target …/quote/honesty_is_actually_a_blunt_instrument_…_cuts.md: File name too long (os error 36)`.
The same stem derivation backs `@album/` capture, so a capture of a long title presumably fails the same way.


Any album whose natural title is a sentence (quotes, questions, prose beats) hits a raw
OS error instead of a coded refusal that teaches `-S <stem>` / `@album/^stem`. Expected:
either refuse cleanly (e.g. a record_title / stem-too-long diagnostic with the explicit-stem
hint) or cap the generated stem below the filesystem limit (~255 bytes, minus `.md`).
Found while prototyping a quotes root album for the ^quotes-album vault task.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-11w: Long record titles fail with raw 'File name too long (os error 36)': title-derived stems are not length-capped [open]"]
```
