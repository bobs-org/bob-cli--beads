# Bead: bob-cli-2j — Block ID Picker: show project-note filename availability for @route^id+

[Bead Pages](../README.md) / bob-cli-2j

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ✦ feature
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.bob-cli-2h.land` · **Size:** medium
**Created:** 2026-09-29 11:31:27 EDT

## Description

\## Feature proposal

When the Block ID Picker's New ID composer is in `project_note` intent (`@route^id+` or `@route:id+`), show whether the project note `<route>_<id with '-' replaced by '_'>.md` already exists, so a collision is visible before capture rather than only as a red live-preview error.

Today `bob capture-complete` returns `block_id.intent = "project_note"` with `used: []` (verified on bob-cli master 271cadd with `@sase:x+`, cursor 7), so the composer has no availability signal for this intent. Proposed: add an additive field to the `block_id` object for project-note intent (for example the target relative path and whether it exists), have the Mac composer's availability badge and detail strip use it, and cover it with real-bob fixtures in bob-mac-capture. The filename rule is documented in bob-cli docs/capture.md (search "The filename is `<route>_").


The approved bob-cli-2h plan (plan:202609/mac_block_id_picker.md, Design decision 8) listed project-note filename availability as out of scope and asked for it to be recorded as a proposed follow-up. The epic ships ID availability against used block IDs only.

## Notes

[2026-09-29T15:32:13Z · bob-cli-2h.land] RELATED (link could not be recorded — 'sase artifact link add' fails: artifact-link event store invalid, operation_id reused): bob-cli-2h — epic that shipped the New ID composer and block_id contract this feature extends; plan:202609/mac_block_id_picker.md Design decision 8.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-2j: Block ID Picker: show project-note filename availability for @route^id+ [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-an.6.land][1] | Lander bob-cli-an.6 obsolescence sweep | 1 |
| read-by | [agent:research.3b.cld][2] | Ranking open task beads; list JSON omitted these descriptions | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-an.6.land.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.3b.cld/README.md

<!-- sase:referenced-by:end -->
