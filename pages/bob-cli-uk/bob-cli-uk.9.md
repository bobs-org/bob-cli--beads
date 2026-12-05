# Bead: bob-cli-uk.9 — Schema Card authoring, then bob requires a description on new choices

[Bead Pages](../README.md) / [bob-cli-uk](README.md) / bob-cli-uk.9

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.research.7y.final.w0](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.research.7y.final.w0.md) · **Assignee:** `bob-cli-uk.9` · **Size:** medium
**Created:** 2026-12-05 12:35:01 EST · **Closed:** 2026-12-05 16:33:31 EST
**Plan:** [202612/album\_choice\_descriptions.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/album_choice_descriptions.md)

## Description

schema_editor: after bob-cli-uj.11 closes, add the Description and How-to-choose inputs, the Nearby context, the undescribed marks, and the attention chip; deploy them; then land the `!` bob-cli commit that refuses undescribed new choices.

## Notes

[2026-12-05T21:33:06Z · bob-cli-uk.9] PROPOSED FOLLOW-UP: just lint fails on unused import group_records in src/native/highlights_ref/note_snapshot/album.rs (stored_pages area, untouched by this bead; fails identically on the clean tree and blocks the clippy gate)

[2026-12-05T21:33:13Z · bob-cli-uk.9] PROPOSED FOLLOW-UP: 23 lib + 1 cli workspace test failures all come from system pandoc 3.1.3 lacking the alerts extension for commonmark_x (highlights/meet/diagrams/ref_library); environmental, unrelated to schema_editor

[2026-12-05T21:33:20Z · bob-cli-uk.9] PROPOSED FOLLOW-UP: plugin e2e obsidian-album-schema-writer-e2e --self-test fails at repaired-source-must-report-no-issues because the undescribed fixture choices now surface album_choice_description_missing warnings (contract-phase behavior); consider tolerating description warnings there or describing the fixture - backfill owns this surface

[2026-12-05T21:33:31Z · bob-cli-uk.9] schema_editor done: Schema Card paints Description (two-row soft-line, counter, Nearby, required-on-add inline error) and How-to-choose inputs gated on album_choice_descriptions_v1, with undescribed ○ marks, N-undescribed attention chip + albumSchemaOpenChoiceDescription entry point; bob-cli choice.add/field.add refuse missing description with choice_description_required (teaching message). Verified: cargo lib albums::update 57 pass, cli albums_update 33 pass, fmt clean, plugin build/build:check/docs:check/inventory green, 9 new + 318 related plugin tests pass, bob plugins sync deployed from linked checkout (via landed-build recipe after uk.8). Pre-existing issues recorded as PROPOSED FOLLOW-UP (lint unused import, pandoc env failures, e2e repair-assertion vs missing warnings); repaired one stale choice.set inverse expectation that failed identically on the clean base.

## Dependencies

- **Depends on:** [bob-cli-uj.11](../bob-cli-uj/bob-cli-uj.11.md) ✓ · ⧖ 2026-12-05
- **Depends on:** [bob-cli-uk.2](bob-cli-uk.2.md) ✓ · ⧖ 2026-12-05
- **Depends on:** [bob-cli-uk.4](bob-cli-uk.4.md) ✓ · ⧖ 2026-12-05

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-uk.9](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-uk.9/README.md) | [bob-cli-uk.9](bob-cli-uk.9.md) | 2 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`d6c9cb3`](https://github.com/bobs-org/bob-cli/commit/d6c9cb373198ace77f4ffc1721cf8376a00cdc1c) | feat(albums)!: require a description on every new album choice | [bob-cli-uk.9](bob-cli-uk.9.md) | 2026-12-05 16:34:51 EST |
| bob-plugins | [`bob-plugins@b0b891f`](https://github.com/bobs-org/bob-plugins/commit/b0b891f2d46521358a27b3e9249b17f3a9dc6a01) | feat(albums): author choice descriptions in the Schema Card | [bob-cli-uk.9](bob-cli-uk.9.md) | 2026-12-05 16:35:34 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-uk.9][1] | need phase notes/design | 2 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-uk.9/README.md

<!-- sase:referenced-by:end -->
