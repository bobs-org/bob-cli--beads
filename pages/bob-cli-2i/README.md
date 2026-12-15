# Bead: bob-cli-2i — Block ID Picker: add block IDs to unidentified tasks (@route+ parent picker and Link picker)

[Bead Pages](../README.md) / bob-cli-2i

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ✦ feature
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.bob-cli-2h.land` · **Size:** large
**Created:** 2026-09-29 11:31:20 EDT · **Closed:** 2026-10-23 17:18:51 EDT

## Description

\## Feature proposal

Extend the Block ID Picker (bob-cli-2h) so a person can give an unidentified task a block ID from inside the picker, on two surfaces:

1. `@route+` / `@@route+` parent-task context: today these child-capture markers use the generic inline list. Route them into the same generic `CapturePicker*` card as `^` and `@route:` (browse the note's tasks grouped by heading, fuzzy filter), and when the chosen parent task has no `^block-id`, offer an "Add block ID" flow that proposes a Bob-suggested ID (reuse `capture_block_ids` suggestions and used-ID availability) and writes it.
2. Link picker (`@route:` as a whole item): today only tasks that already carry a block ID are linkable. Let the person pick an unidentified task and mint an ID for it in the same step.

Both need a new Bob contract: a completion/rewrite interface that adds an authored block ID to an existing task line atomically (`bob capture-task-id` already exists and may be the right primitive), plus Mac flow, fixtures, and tests in bob-mac-capture. Coordinate the contract across bob-cli and bob-mac-capture.


The approved bob-cli-2h plan (plan:202609/mac_block_id_picker.md, Design decision 8) explicitly listed both the `@route+`/`@@route+` parent-task picker with its Add block ID flow and adding an ID to an unidentified task from the Link picker as out of scope, to be recorded as proposed follow-ups. They need a new write-side Bob contract, which that epic deliberately avoided.

## Notes

[2026-09-29T15:32:07Z · bob-cli-2h.land] RELATED (link could not be recorded — 'sase artifact link add' fails: artifact-link event store invalid, operation_id reused): bob-cli-2h — epic that shipped the generic CapturePicker and Block ID Picker this feature extends; plan:202609/mac_block_id_picker.md Design decision 8.

[2026-10-23T21:18:51Z · bob-cli-an.6.land] Obsolescence sweep (bob-cli-an.6 lander): both surfaces shipped. Link-picker ID-less rows open the Add block ID prompt (bob-mac-capture e9865e6, bob-cli-2v.5), and the file-route and bare-plus parent pickers assign an ID through parent_replacement (bob-mac-capture e9b5f81, bob-cli-41.2; src/native/capture_task_id.rs:558). Contract in docs/capture.md:1296-1299 and :1366-1383.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-2i: Block ID Picker: add block IDs to unidentified tasks (@route+ parent picker and Link picker) [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-an.6.land][1] | Lander bob-cli-an.6 obsolescence sweep | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-an.6.land.md

<!-- sase:referenced-by:end -->
