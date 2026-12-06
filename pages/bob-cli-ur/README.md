# Bead: bob-cli-ur — Described album fields: every field says what belongs in it

[Bead Pages](../README.md) / bob-cli-ur

**Status:** ◐ in_progress · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.ht](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.ht.md) · **Assignee:** `bob-cli-ur.land`
**Created:** 2026-12-06 03:36:48 EST
**Plan:** [202612/described\_album\_fields.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/described_album_fields.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202612/described_album_fields.md][1] | derived from the plan's `bead_id:` frontmatter field |
| related | file:explicit:b77fc7a5b50661c49c694edd | attached via sase artifact create --bead |
| related | file:explicit:bf1a1881b4f132c175b6dec9 | attached via sase artifact create --bead |

_Plus 3 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--plans/blob/main/202612/described_album_fields.md

<!-- sase:links:end -->

## Description

Every new album field is born with a one-sentence description of what belongs in it and how to decide it; legacy gaps warn without ever holding an album; every surface that asks someone to fill or read a field shows that sentence; and all 44 live fields in the vault are described.

## Notes

[2026-12-06T11:01:20Z · bob-cli-up.land] DISCOVERED ISSUE: On master 4a9bdfd9 (feat(albums): add described field metadata), just check's bob-obsidian --test cli fails 5 tests whose expectations predate album_field_description_missing / album_field_descriptions_v1: albums::albums_human_list_groups_by_root_and_shows_freshness (~1 vs ~4), albums::albums_list_and_check_json_shape (warnings 13 vs 9), albums::albums_root_filter_accepts_md_suffix (warnings 10 vs 7), albums::albums_schema_suggestion_and_healthy_neighbour_are_isolated (extra album_field_description_missing), records::update_envelope_capability_in_album_reports (got album_field_descriptions_v1). HEAD tests/cli/records.rs:3824 still omits that capability. Reproduced 2026-12-06 during bob-cli-up landing just check on this SHA. ur.1 note #2 already lists the same five. Not caused by printed-outlines landing (highlights_ref only).

[2026-12-06T13:45:28Z · bob-cli-uk.land] DISCOVERED ISSUE: mounts track-crumb-carries-field-rule fails on current master (bob-plugins 5ef736e7, BOB_BIN with uk remainder, athena, --suite mounts). The kicker field crumb tooltip reads 'status — Whether we have eaten here yet and whether we would go back.' (lowercase key) instead of the expected 'Status — <EAT_STATUS_RULE>' (label). EAT_STATUS_RULE text matches (scripts/obsidian-track-ui-e2e-lib.cjs:11); only the name part is the key, not the label. Reproduced twice (plus fatal duplicate). Likely from field-description read-surface work (ur.2 painted field descriptions on every read surface); the crumb path may now use field.key where it should use field.label. Not fixed here (uk remainder scope is choice descriptions + head-schema probe). Artifacts: /tmp/uk-mounts.json on athena.

[2026-12-06T14:13:05Z · bob-cli-ur.land] LAND TRIAGE (bob-cli-ur.land, 2026-12-06): Follow-up outcomes. (1) ur.1 #3 + ur.3 #2, the pandoc commonmark_x+alerts baseline: duplicate, +1 on bob-cli-ul. Today's just check on ed67c2c4 fails the identical 17 lib + 5 CLI set, and every albums, records, and capture test passes. (2) ur.2 #1, the track-card line-247 test: declined, now resolved; test-ledger-tools-track-card.cjs passes 51/51 on bob-plugins master c2a8a686. (3) ur.2 #2 + ur.5 #1, real-Obsidian track-ui e2e and Schema cabinet screenshots: epic acceptance, not a separate task; folded into the remaining-work tale to run on athena, where uj.land already ran this suite. (4) ur.2 #5, the 1.187.6 deploy: declined, resolved; the vault runs bob-ledger-tools 1.187.7, which contains both 189250b9 and e71130c0. (5) ur.3 #1, the editor CPU perf budget: duplicate, +1 on bob-cli-um. (6) ur.4 #1, the MeetingNotes testLateListCannotReplaceNewerChooserGeneration flake: duplicate, +1 on bob-cli-qk, whose notes already name that test. (7) Epic note #1, five CLI tests on 4a9bdfd9: fixed by 4734540a; all five pass today. (8) bob-cli-un was fixed by e71130c0; I re-ran the schema-writer self-test against a bob built from master (complete) and closed it. Integration: I updated docs/records.md (Schema description row post-flip; bob records show prints field and choice descriptions) and docs/capture.md (record_field description, zsh Label · kind — description, field_description for every kind); the contract phase had skipped the capture.md part. Post-epic commits 53da7f25, 46120c8c, 14d02c19, and 44a9e2c0 and plugin commits 5ef736e7 and c2a8a686 do not touch field descriptions. The note-snapshot edition Key's use of Choices-field rules predates this epic (911d146b) and is print-only. epic-symbols: none.

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [bob-cli-ur.1](bob-cli-ur.1.md) | bob-cli: field.add carries a description, legacy gaps warn, menus and records show say it | ✓ closed | medium | 2026-12-06 | 1 | 2 |
| [bob-cli-ur.2](bob-cli-ur.2.md) | bob-plugins: field descriptions on every read surface | ✓ closed | medium | 2026-12-06 | 1 | 1 |
| [bob-cli-ur.3](bob-cli-ur.3.md) | Schema Card authoring, then bob requires a description on every new field | ✓ closed | medium | 2026-12-06 | 1 | 2 |
| [bob-cli-ur.4](bob-cli-ur.4.md) | Bob Mac Capture: the field list and every active field show their rule | ✓ closed | medium | 2026-12-06 | 1 | 1 |
| [bob-cli-ur.5](bob-cli-ur.5.md) | Describe the vault's 40 remaining fields and accept every surface | ✓ closed | medium | 2026-12-06 | 1 | 1 |

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-ur: Described album fields: every field says what belongs in it [in_progress]"]
    n1["bob-cli-ur.1: bob-cli: field.add carries a description, legacy gaps warn, menus and records show say it [closed]"]
    n2["bob-cli-ur.2: bob-plugins: field descriptions on every read surface [closed]"]
    n3["bob-cli-ur.3: Schema Card authoring, then bob requires a description on every new field [closed]"]
    n4["bob-cli-ur.4: Bob Mac Capture: the field list and every active field show their rule [closed]"]
    n5["bob-cli-ur.5: Describe the vault's 40 remaining fields and accept every surface [closed]"]
    n0 --> n1
    n0 --> n2
    n0 --> n3
    n0 --> n4
    n0 --> n5
    n1 -.-> n3
    n1 -.-> n4
    n1 -.-> n5
    n2 -.-> n5
    n3 -.-> n5
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-ur.1](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-ur.1.md) | [bob-cli-ur.1](bob-cli-ur.1.md) | 2 |
| [bbugyi200.apollo.bob-cli-ur.2](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-ur.2/README.md) | [bob-cli-ur.2](bob-cli-ur.2.md) | 1 |
| [bbugyi200.apollo.bob-cli-ur.3](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-ur.3/README.md) | [bob-cli-ur.3](bob-cli-ur.3.md) | 2 |
| [bbugyi200.apollo.bob-cli-ur.4](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-ur.4/README.md) | [bob-cli-ur.4](bob-cli-ur.4.md) | 1 |
| [bbugyi200.apollo.bob-cli-ur.5](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-ur.5/README.md) | [bob-cli-ur.5](bob-cli-ur.5.md) | 1 |
| [bbugyi200.apollo.bob-cli-ur.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-ur.land.md) | [bob-cli-ur](README.md) | 3 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-plugins | [`bob-plugins@189250b`](https://github.com/bobs-org/bob-plugins/commit/189250b90229e686f66b6411285073a175155537) | feat(bob-ledger-tools): paint field descriptions on every read surface | [bob-cli-ur.2](bob-cli-ur.2.md) | 2026-12-06 04:10:06 EST |
| bob-cli | [`4a9bdfd`](https://github.com/bobs-org/bob-cli/commit/4a9bdfd948303efea8f3da85f0fbda0220ed4ffd) | feat(albums): add described field metadata | [bob-cli-ur.1](bob-cli-ur.1.md) | 2026-12-06 04:37:47 EST |
| bob-cli | [`4734540`](https://github.com/bobs-org/bob-cli/commit/4734540a82a0763607a72918a12fe6f6359b0004) | test(albums): update field description expectations | [bob-cli-ur.1](bob-cli-ur.1.md) | 2026-12-06 06:01:17 EST |
| bob-cli | [`b978bd0`](https://github.com/bobs-org/bob-cli/commit/b978bd0d74f8a8b0681ae77c8d69a479b15978f2) | feat(albums)!: require a description on every new album field | [bob-cli-ur.3](bob-cli-ur.3.md) | 2026-12-06 07:34:07 EST |
| bob-plugins | [`bob-plugins@e71130c`](https://github.com/bobs-org/bob-plugins/commit/e71130c0df576475c8efc622a499a0be85599215) | feat(bob-ledger-tools): author field descriptions in the Schema Card | [bob-cli-ur.3](bob-cli-ur.3.md) | 2026-12-06 07:34:48 EST |
| bob-cli | [`ed67c2c`](https://github.com/bobs-org/bob-cli/commit/ed67c2c4a403c9d6a6490bcd7a6b8765e1a670f9) | feat(albums): backfill field descriptions without page churn | [bob-cli-ur.5](bob-cli-ur.5.md) | 2026-12-06 08:39:30 EST |
| bob-mac-capture | [`bob-mac-capture@ed8fccc`](https://github.com/bobs-org/bob-mac-capture/commit/ed8fccc14bf11f3c3cab66cd3a203f27ff68c904) | feat(record-card): render field descriptions in candidate rows and rule lines | [bob-cli-ur.4](bob-cli-ur.4.md) | 2026-12-06 08:39:53 EST |
| bob-cli | [`66d654d`](https://github.com/bobs-org/bob-cli/commit/66d654da1d1fd3d3992a3ea31f776002d3a7e8e7) | docs(albums): document field descriptions in capture menus and records show | [bob-cli-ur](README.md) | 2026-12-06 09:15:29 EST |
| bob-mac-capture | [`bob-mac-capture@a42401f`](https://github.com/bobs-org/bob-mac-capture/commit/a42401f3ad93cfcba87cff0660cfd83a56bd073f) | feat(capture): add described fields to album records | [bob-cli-ur](README.md) | 2026-12-06 12:57:00 EST |
| bob-plugins | [`bob-plugins@84244d0`](https://github.com/bobs-org/bob-plugins/commit/84244d031b64387ec768bf8036b6863f2b051063) | feat(ledger): add described album fields to track cards | [bob-cli-ur](README.md) | 2026-12-06 12:57:43 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-ur.2][1] | parent epic scope | 1 |
| read-by | [agent:bob-cli-ur.4][2] | Need parent epic scope | 1 |
| read-by | [agent:bob-cli-ur.land][3] | Need the epic scope, children, and linked plan file | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-ur.2/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-ur.4/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-ur.land.md

<!-- sase:referenced-by:end -->
