# Bead: bob-cli-uk — Described album choices: the meaning beside every name

[Bead Pages](../README.md) / bob-cli-uk

**Status:** ✓ closed · **Resolution:** done · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.research.7y.final.w0](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.research.7y.final.w0.md) · **Assignee:** `bob-cli-uk.land`
**Created:** 2026-12-05 12:34:59 EST · **Closed:** 2026-12-06 09:09:28 EST
**Plan:** [202612/album\_choice\_descriptions.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/album_choice_descriptions.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202612/album_choice_descriptions.md][1] | derived from the plan's `bead_id:` frontmatter field |
| related | [bead:bob-cli-un][2] | uk.1 added the album_choice_description_missing warning, which is one of the two warnings tripping this assertion; uk.9/uk.10 may also run this e2e |
| related | [bead:bob-cli-ut][3] | Found during the uk.10 vault backfill; that phase re-indented eat/podcasts legacy lists as a workaround |

_Plus 5 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--plans/blob/main/202612/album_choice_descriptions.md
[2]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-un/README.md
[3]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-ut/README.md

<!-- sase:links:end -->

## Description

Every album choice carries one short, plain-text description that says what qualifies and where its boundary with its neighbours lies. New choices are born described; legacy gaps warn without ever holding an album. The description appears on the choice's stored track page and Track Card, and beside the choice in every menu that offers it: the Record Card `=` picker, the Schema Card, the Bob Mac Capture Record Card, and zsh completion. All 82 live choices in the vault are backfilled with reviewed copy. The work runs beside `bob-cli-uj` without changing its plan, and waits for an in-flight uj phase only where both touch the same surface.

## Notes

[2026-12-05T20:12:20Z · bob-cli-uj.land] DISCOVERED ISSUE: uk.2's own unit test native::albums::update::ops::tests::choice_and_field_descriptions_normalize_set_clear_and_keep_parents (added in 0e2ad1c6) fails on master 0343abcc, as seen in the bob-cli-uj land agent's just check. At ops.rs:5070 the inverse op for a description-only choice.set is ChoiceSet{set:{label:"Macros", description:"Reusable code sections.", emoji:""}}, but the test expects set:{description:"Reusable code sections."} only. Either the inverse should restore only the touched description component, or the test expectation is stale. Separately, the bob-plugins schema-writer e2e full self-test trips on the album_choice_description_missing warning (filed as bob-cli-un).

[2026-12-05T21:40:41Z · bob-cli-uj.land] DISCOVERED ISSUE: The approved bob-cli-uj lander ran the default `node --experimental-websocket scripts/obsidian-track-ui-e2e.cjs --theme light` suite on athena with the nested Track Card fix, current CLI commit 0343abcc, and a plugin bundle from pre-description commit a1cc6bcf plus the nested-header changes. Baseline (15), mounts (41), and nested acceptance (72) passed. The default run ended 274 checks with 4 failed: ownership `head-schema-at-field` (and its fatal duplicate) returned an Album Schema editor snapshot containing album_choice_description_missing warnings instead of the expected field; floor `floor-tracks-current-and-empty-chips` (and its fatal duplicate) reported current=null and empty=null. This remains outside uj scope; likely interacts with in-flight description work, so uk should triage it alongside the existing uk/un warning interaction.

[2026-12-06T10:03:30Z · bob-cli-ur.1--2] Coordination: bob-cli-ur.1 adds album_field_description_missing and album_field_descriptions_v1. This phase makes no vault backfill and no track changes; live check currently reports 8 expected field-description warnings and zero errors, and album sync dry-run changed nothing.

[2026-12-06T12:57:42Z · bob-cli-uk.land] LANDING TRIAGE (bob-cli-uk.land, master 53da7f25 / bob-plugins 189250b9). Follow-ups not caused by the epic: pandoc alerts (uk.1#1, uk.5#3, uk.9#2, uk.10#1) -> +1 on bob-cli-ul; editor CPU perf flakes (uk.4#2, uk.7#3, uk.8#1) -> +1 on bob-cli-um; schema-writer e2e warning-as-failure (uk.9#3) -> +1 on bob-cli-un (album_tracks_stale also trips it, so the root cause predates uk); span writer indentless sequences (uk.10#4) -> new bob-cli-ut; bare-stem ref create docs (uk.10#6) -> new bob-cli-uu; floor-tracks-current-and-empty-chips from epic note #2 (bundle a1cc6bcf predates uk) -> new bob-cli-uv. Declined as already fixed: group_records unused import (uk.2#1, uk.5#1, uk.9#1; 0ed29232); glossary/decisions docs drift (uk.4#1, uk.5#2, uk.8#2; 0a873cca, just docs-check passes); obsidian-perf 1e3 (uk.7#2; 1a0ef775, 71/71 pass, noted on bob-cli-uo); album-update real-bob fixture without description (uk.7#1; b0b891f2 added it); vault ledger-tools deploy refusal (uk.7#4; uk.10 redeployed clean 189250b9). Epic note #1 (uk.2 inverse test) is resolved: uk.9 repaired the expectation, the inverse deliberately restores label+emoji+description, and the test passes in just check. Caused by uk but owned elsewhere: the Track Card + Add description ghost only stores a pending request (albumSchemaOpenChoiceDescription never opens the Schema Card); bob-cli-ur.3 (in progress) owns that fix per described_album_fields.md "Entry points that actually open", so it is not duplicated here. Remaining uk work goes to a lander tale: (1) invalid-description NUL sentinels leak into capture-complete JSON and zsh (reproduced: description "\u0000:number"); (2) the choice.set summary names the unchanged label on description-only edits (uk.10#5); (3) bob-plugins test-ledger-tools-track-card.cjs:247 has failed since uk.7's own commit 942881f5 (stale ghost-gate expectation; also seen by ur.2); (4) track-ui e2e head-schema-at-field (epic note #2) is broken by the new description warnings. Budget check uk.3 could not run: release builds pre-uk.3 0343abcc vs master, capture-complete at sase_blog_zettel section:: on the live vault, 50 runs each: median 18.9 ms -> 18.5 ms (noise); payload 2887 -> 4410 B (+1523 B, under the 2 KB budget; the largest field). just check: fmt+clippy green; the only failures are the 22 pandoc-alerts tests (bob-cli-ul).

[2026-12-06T14:09:28Z · bob-cli-uk.land] Land verification: all ten uk phases confirmed against source and commits (53da7f25 / plugins 189250b9), up/ur integration checked. Capture budget (sase_blog_zettel section::, 50 runs each): median 18.9ms->18.5ms (noise); payload +1523B (under 2KB). Triage recorded on epic: +1 ul/um/un, new ut/uu/uv, declines, ghost owned by ur.3. Remainder (bob-cli 46120c8c, plugins 5ef736e7): S1 sentinel filtering in capture-complete + zsh providers with 2 new tests, repro clean (no NUL, invalid omitted, valid kept); S2 choice.set summary names touched parts, 1 new test, inverse unchanged; S3 already fixed by ur.3 e71130c, unit suite green, no edit made; S4 probe asserts Status row by DOM, ownership 134/134 on athena; default 249 checks: floor x2 still red (noted on uv), mounts crumb x2 (DISCOVERED ISSUE on ur), acceptance scroll x2 (new task uw); plugins sync deployed 2 files. just check: fmt+clippy green, affected modules 147/147; other lib failures are the known pandoc-3.1.3 alerts issue. symvision recipe absent in this checkout (no-op).

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [bob-cli-uk.1](bob-cli-uk.1.md) | bob-cli contract: parse, warn, fingerprint, report, and advertise descriptions | ✓ closed | medium | 2026-12-05 | 1 | 1 |
| [bob-cli-uk.10](bob-cli-uk.10.md) | Backfill the vault's 82 choices and accept every surface | ✓ closed | medium | 2026-12-05 | 1 | 1 |
| [bob-cli-uk.2](bob-cli-uk.2.md) | \`bob albums update\` reads and writes descriptions, byte-safe and undoable | ✓ closed | medium | 2026-12-05 | 1 | 1 |
| [bob-cli-uk.3](bob-cli-uk.3.md) | Capture completion and zsh menus carry descriptions | ✓ closed | small | 2026-12-05 | 1 | 1 |
| [bob-cli-uk.4](bob-cli-uk.4.md) | Plugin data layer: normalizers and report models keep descriptions | ✓ closed | small | 2026-12-05 | 1 | 1 |
| [bob-cli-uk.5](bob-cli-uk.5.md) | Stored track pages, chapters, and editions open with the definition | ✓ closed | medium | 2026-12-05 | 1 | 1 |
| [bob-cli-uk.6](bob-cli-uk.6.md) | Bob Mac Capture: the Record Card's vertical choice list | ✓ closed | medium | 2026-12-05 | 1 | 0 |
| [bob-cli-uk.7](bob-cli-uk.7.md) | Track Card: the definition under the headword | ✓ closed | medium | 2026-12-05 | 1 | 1 |
| [bob-cli-uk.8](bob-cli-uk.8.md) | Record Card \`=\` picker: two-line choice rows and the field rule | ✓ closed | small | 2026-12-05 | 1 | 1 |
| [bob-cli-uk.9](bob-cli-uk.9.md) | Schema Card authoring, then bob requires a description on new choices | ✓ closed | medium | 2026-12-05 | 1 | 2 |

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-uk: Described album choices: the meaning beside every name [closed]"]
    n1["bob-cli-uk.1: bob-cli contract: parse, warn, fingerprint, report, and advertise descriptions [closed]"]
    n2["bob-cli-uk.10: Backfill the vault's 82 choices and accept every surface [closed]"]
    n3["bob-cli-uk.2: `bob albums update` reads and writes descriptions, byte-safe and undoable [closed]"]
    n4["bob-cli-uk.3: Capture completion and zsh menus carry descriptions [closed]"]
    n5["bob-cli-uk.4: Plugin data layer: normalizers and report models keep descriptions [closed]"]
    n6["bob-cli-uk.5: Stored track pages, chapters, and editions open with the definition [closed]"]
    n7["bob-cli-uk.6: Bob Mac Capture: the Record Card's vertical choice list [closed]"]
    n8["bob-cli-uk.7: Track Card: the definition under the headword [closed]"]
    n9["bob-cli-uk.8: Record Card `=` picker: two-line choice rows and the field rule [closed]"]
    n10["bob-cli-uk.9: Schema Card authoring, then bob requires a description on new choices [closed]"]
    n0 --> n1
    n0 --> n2
    n0 --> n3
    n0 --> n4
    n0 --> n5
    n0 --> n6
    n0 --> n7
    n0 --> n8
    n0 --> n9
    n0 --> n10
    n1 -.-> n3
    n1 -.-> n4
    n1 -.-> n5
    n1 -.-> n6
    n3 -.-> n2
    n3 -.-> n10
    n4 -.-> n7
    n5 -.-> n8
    n5 -.-> n9
    n5 -.-> n10
    n6 -.-> n2
    n6 -.-> n8
    n8 -.-> n2
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-uk.1](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-uk.1/README.md) | [bob-cli-uk.1](bob-cli-uk.1.md) | 1 |
| [bbugyi200.apollo.bob-cli-uk.10](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-uk.10.md) | [bob-cli-uk.10](bob-cli-uk.10.md) | 1 |
| [bbugyi200.apollo.bob-cli-uk.2](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-uk.2.md) | [bob-cli-uk.2](bob-cli-uk.2.md) | 1 |
| [bbugyi200.apollo.bob-cli-uk.3](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-uk.3.md) | [bob-cli-uk.3](bob-cli-uk.3.md) | 1 |
| [bbugyi200.apollo.bob-cli-uk.4](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-uk.4/README.md) | [bob-cli-uk.4](bob-cli-uk.4.md) | 1 |
| [bbugyi200.apollo.bob-cli-uk.5](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-uk.5/README.md) | [bob-cli-uk.5](bob-cli-uk.5.md) | 1 |
| [bbugyi200.apollo.bob-cli-uk.6](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-uk.6.md) | [bob-cli-uk.6](bob-cli-uk.6.md) | 0 |
| [bbugyi200.apollo.bob-cli-uk.7](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-uk.7/README.md) | [bob-cli-uk.7](bob-cli-uk.7.md) | 1 |
| [bbugyi200.apollo.bob-cli-uk.8](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-uk.8/README.md) | [bob-cli-uk.8](bob-cli-uk.8.md) | 1 |
| [bbugyi200.apollo.bob-cli-uk.9](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-uk.9/README.md) | [bob-cli-uk.9](bob-cli-uk.9.md) | 2 |
| [bbugyi200.apollo.bob-cli-uk.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-uk.land.md) | [bob-cli-uk](README.md) | 3 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`3f839e7`](https://github.com/bobs-org/bob-cli/commit/3f839e72467ecdb712b5ef04d2e1b141f616263e) | feat(albums): parse and report choice and field descriptions | [bob-cli-uk.1](bob-cli-uk.1.md) | 2026-12-05 13:51:38 EST |
| bob-plugins | [`bob-plugins@1b106b0`](https://github.com/bobs-org/bob-plugins/commit/1b106b026c19bb146f0f01610ff5673027413fb1) | feat(albums): carry choice and field descriptions through plugin data | [bob-cli-uk.4](bob-cli-uk.4.md) | 2026-12-05 14:13:32 EST |
| bob-cli | [`0e2ad1c`](https://github.com/bobs-org/bob-cli/commit/0e2ad1c62f8d77da8f97af3721a3b1c2e1658e97) | feat(albums): support descriptions in schema updates | [bob-cli-uk.2](bob-cli-uk.2.md) | 2026-12-05 14:21:33 EST |
| bob-plugins | [`bob-plugins@e7a3291`](https://github.com/bobs-org/bob-plugins/commit/e7a32914cfc002bd3aa6381e525e6876ee90804c) | feat(record-card): show choice descriptions and the field rule in the = picker | [bob-cli-uk.8](bob-cli-uk.8.md) | 2026-12-05 14:45:21 EST |
| bob-cli | [`a8cdcb3`](https://github.com/bobs-org/bob-cli/commit/a8cdcb3b32e1b5d8af3fd1482fab8dbcd46adf8e) | feat(capture): describe record value completions | [bob-cli-uk.3](bob-cli-uk.3.md) | 2026-12-05 15:04:40 EST |
| bob-cli | [`5751140`](https://github.com/bobs-org/bob-cli/commit/575114002e5e29b59b270f0cebf30d73fca5a84b) | feat(albums): project choice descriptions onto stored track pages, chapters, and editions | [bob-cli-uk.5](bob-cli-uk.5.md) | 2026-12-05 16:09:56 EST |
| bob-cli | [`d6c9cb3`](https://github.com/bobs-org/bob-cli/commit/d6c9cb373198ace77f4ffc1721cf8376a00cdc1c) | feat(albums)!: require a description on every new album choice | [bob-cli-uk.9](bob-cli-uk.9.md) | 2026-12-05 16:34:51 EST |
| bob-plugins | [`bob-plugins@b0b891f`](https://github.com/bobs-org/bob-plugins/commit/b0b891f2d46521358a27b3e9249b17f3a9dc6a01) | feat(albums): author choice descriptions in the Schema Card | [bob-cli-uk.9](bob-cli-uk.9.md) | 2026-12-05 16:35:34 EST |
| bob-plugins | [`bob-plugins@942881f`](https://github.com/bobs-org/bob-plugins/commit/942881f54e7e5780cef83bef926c06de819583a8) | feat(track-card): show album choice descriptions on Track Cards | [bob-cli-uk.7](bob-cli-uk.7.md) | 2026-12-05 16:50:26 EST |
| bob-cli | [`33ba75d`](https://github.com/bobs-org/bob-cli/commit/33ba75dabbc2fea5ae203eff3584c84a3579f094) | docs(memory): record album-choice policy and backfill gate | [bob-cli-uk.10](bob-cli-uk.10.md) | 2026-12-05 17:18:11 EST |
| bob-cli | [`e6eafe5`](https://github.com/bobs-org/bob-cli/commit/e6eafe59b6f28d28587a6e43d3a2ccc7b46a9da7) | fix(albums): scrub invalid description sentinels from completion and name choice.set edits | [bob-cli-uk](README.md) | 2026-12-06 09:11:06 EST |
| bob-plugins | [`bob-plugins@889af15`](https://github.com/bobs-org/bob-plugins/commit/889af153f518f9b777f3d1311fd613b00f56ef1b) | fix(track-ui): assert head-schema-at-field by Status row DOM, not text prefix | [bob-cli-uk](README.md) | 2026-12-06 09:12:08 EST |
| bob-cli--plans | [`bob-cli--plans@bdf5fd7`](https://github.com/bobs-org/bob-cli--plans/commit/bdf5fd7b5e8d7bde9288ff9eaf5ef90a3906447c) | chore(plans): mark bob-cli-uk epic plan done | [bob-cli-uk](README.md) | 2026-12-06 09:12:57 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-uj.land][1] | Check uk epic phases that cover uj follow-ups (Mac Record Card detail, descriptions) | 1 |
| read-by | [agent:bob-cli-uk.1][2] | Need parent epic scope, notes, and whether earlier work landed | 1 |
| read-by | [agent:bob-cli-uk.8][3] | Need epic context and plan scope | 1 |
| read-by | [agent:bob-cli-uk.9][4] | need epic plan scope | 1 |
| read-by | [agent:bob-cli-ur.1--3][5] | Check the coordination note bead for existing work from this phase | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-uj.land.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-uk.1/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-uk.8/README.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-uk.9/README.md
[5]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-ur.1.md

<!-- sase:referenced-by:end -->
