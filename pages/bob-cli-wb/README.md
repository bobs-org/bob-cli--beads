# Bead: bob-cli-wb — Record capture files a plain note after a bold section group into that section, unstamped

[Bead Pages](../README.md) / bob-cli-wb

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.6d.cld](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.6d.cld/README.md) · **Size:** medium
**Created:** 2026-12-09 11:33:56 EST · **Closed:** 2026-12-09 19:19:07 EST

## Description

\## Bug

- **Location:** `src/native/capture_language/record.rs note-grouping loop (current_group.get_or_insert_with after a bold header)`

Repro (installed bob 0.8.0, grammar 43; read-only dry-run against the live vault):

    printf '@eat/787_coffee\n- **Source**\n  - extra source line\n- plain note\n' | bob capture --dry-run

Planned body: both `- extra source line` and `- plain note` land under the existing `## Source`
section, and neither carries the italic `*YYYY-MM-DD HH:MM* —` write-minute stamp. No `## Notes`
section is created. Reordering the draft (`- plain first` before the bold group) files the plain
note into a new `## Notes`, stamped, which is the documented behavior. A create draft
(`Zzz Test @eat/` + fields + the same two bullets) shows the same absorption.

Contrast: a notebook route files the same shape correctly. `@about_abby` + `- #"Interests"` +
`  - nested under section` + `- plain after section` writes the nested line into `## Interests` and
the plain bullet as a top-level note, stamped.

Root cause (bob-cli master c3340e04): `src/native/capture_language/record.rs`, in the note-grouping
loop around lines 930-1010. A whole-bold header opens `current_group` with `section: Some(title)`.
A later first-level plain note then calls `current_group.get_or_insert_with(...)`, which reuses the
still-open section group instead of closing it and starting an unsectioned group. The header's
nested lines are also pushed as that group's first-level lines (the `group.lines.is_empty()`
branch), so section members and later siblings become indistinguishable.

Docs (`docs/records.md` "Body" and `docs/capture.md` "Record notes") describe a bold *container
with nested bullets* becoming a `##` group, so its group is its nested bullets. They also say every
first-level note in a dated album carries the write-minute stamp.


A capture that puts any ordinary note after a bold section group silently files that note in the
wrong `##` section (for eat records, under the machine-owned `## Source` provenance block) without
its stamp. In dated albums that loses when the note was written, and the stored record no longer
reads like the draft. It also blocks a clean `- #Section` record-section shortcut, which needs the
container boundary to match notebooks and task drawers.

## Notes

[2026-12-09T17:13:02Z · bob-cli-wc.1] Absorbed by bob-cli-wc phase record-section-bullets.

[2026-12-10T00:19:07Z · bob-cli-wc.land] Fixed by bob-cli-wc phase record-section-bullets (309b1a0d, bob-cli-wc.6), which absorbed this bug but did not close it. Verified by bob-cli-wc.land on master e14edbf7: printf '@eat/787_coffee\n- **Source**\n  - extra\n- plain\n' | bob capture --dry-run files '- extra' under ## Source and '- *<write minute>* — plain' stamped under ## Notes; regression tests in tests/cli/capture/record.rs.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-wb: Record capture files a plain note after a bold section group into that section, unstamped [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-wc.8.5.land][1] | Confirm prior root landing outcome still stands | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-wc.8.5.land/README.md

<!-- sase:referenced-by:end -->
