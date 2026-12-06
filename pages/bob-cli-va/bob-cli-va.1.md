# Bead: bob-cli-va.1 — Parse, validate, fingerprint, report, and update the numbered field key

[Bead Pages](../README.md) / [bob-cli-va](README.md) / bob-cli-va.1

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.research.86.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.research.86.plan.md) · **Assignee:** `bob-cli-va.1` · **Size:** medium
**Created:** 2026-12-06 16:18:37 EST · **Closed:** 2026-12-06 17:33:10 EST
**Plan:** [202612/track\_section\_numbering.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/track_section_numbering.md)

## Description

numbered-schema-key: add the Choices-only numbered key to the record schema, fingerprint, schema JSON, the albums update field.set/remove-inverse protocol, and the schema docs; the renderer still ignores it.

## Notes

[2026-12-06T22:26:23Z · bob-cli-va.1] PROPOSED FOLLOW-UP: just check fails on host pandoc 3.1.3 commonmark_x+alerts (`The extension alerts is not supported for commonmark_x`) — 25 lib + 6 CLI snapshot/meeting/ref tests, including filter_snapshot_and_native_alert_divs and recatalog_uses_snapshot_reader_for_snapshot_sources. Identical on clean master 01e231ad (stash+rerun). Already tracked by bob-cli-ul. Same clean-tree run also fails code_catalog_preserves_source_and_maps_rendered_pages (block 4 page Some(1) vs Some(2)); not caused by numbered schema key.

[2026-12-06T22:33:10Z · bob-cli-va.1] Choices-only numbered is on RecordField, FIELD_KEYS, schema_json (authored only), fingerprint (tagged [numbered, value] only when authored), field.set/unset/remove-inverse, and docs/records.md. Renderer still ignores it. Targeted tests pass: numbered_parses_on_choices_and_refuses_elsewhere, numbered_schema_json_and_fingerprint_are_authored_only, numbered_set_unset_inverse_and_remove_restore, album_schema_fingerprint_tracks_order_and_semantic_changes, field_add_does_not_take_numbered. just docs-check green. just check red on pandoc 3.1.3 commonmark_x+alerts (25 lib + 6 CLI) plus code_catalog block-4 page map; both reproduced on clean master 01e231ad and tracked by bob-cli-ul. No memory edits (glossary is later phase).

## Dependencies

- **Blocks:** [bob-cli-va.2](bob-cli-va.2.md) ✓ · ⧖ 2026-12-06

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-va.1](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-va.1/README.md) | [bob-cli-va.1](bob-cli-va.1.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`e49923c`](https://github.com/bobs-org/bob-cli/commit/e49923cd35b9201a7fcceb6ee4e1c3c969a942c9) | feat(albums): accept a numbered choices-field key | [bob-cli-va.1](bob-cli-va.1.md) | 2026-12-06 17:34:42 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-va.1][1] | Need the phase scope, notes, and design file before diagnosing remaining check failures | 4 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-va.1/README.md

<!-- sase:referenced-by:end -->
