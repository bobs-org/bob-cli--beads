# Bead: bob-cli-uk — Described album choices: the meaning beside every name

[Bead Pages](../README.md) / bob-cli-uk

**Status:** ◐ in_progress · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.research.7y.final.w0](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.research.7y.final.w0.md) · **Assignee:** `bob-cli-uk.land`
**Created:** 2026-12-05 12:34:59 EST
**Plan:** [202612/album\_choice\_descriptions.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/album_choice_descriptions.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202612/album_choice_descriptions.md][1] | derived from the plan's `bead_id:` frontmatter field |
| related | [bead:bob-cli-un][2] | uk.1 added the album_choice_description_missing warning, which is one of the two warnings tripping this assertion; uk.9/uk.10 may also run this e2e |

_Plus 4 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--plans/blob/main/202612/album_choice_descriptions.md
[2]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-un/README.md

<!-- sase:links:end -->

## Description

Every album choice carries one short, plain-text description that says what qualifies and where its boundary with its neighbours lies. New choices are born described; legacy gaps warn without ever holding an album. The description appears on the choice's stored track page and Track Card, and beside the choice in every menu that offers it: the Record Card `=` picker, the Schema Card, the Bob Mac Capture Record Card, and zsh completion. All 82 live choices in the vault are backfilled with reviewed copy. The work runs beside `bob-cli-uj` without changing its plan, and waits for an in-flight uj phase only where both touch the same surface.

## Notes

[2026-12-05T20:12:20Z · bob-cli-uj.land] DISCOVERED ISSUE: uk.2's own unit test native::albums::update::ops::tests::choice_and_field_descriptions_normalize_set_clear_and_keep_parents (added in 0e2ad1c6) fails on master 0343abcc, as seen in the bob-cli-uj land agent's just check. At ops.rs:5070 the inverse op for a description-only choice.set is ChoiceSet{set:{label:"Macros", description:"Reusable code sections.", emoji:""}}, but the test expects set:{description:"Reusable code sections."} only. Either the inverse should restore only the touched description component, or the test expectation is stale. Separately, the bob-plugins schema-writer e2e full self-test trips on the album_choice_description_missing warning (filed as bob-cli-un).

[2026-12-05T21:40:41Z · bob-cli-uj.land] DISCOVERED ISSUE: The approved bob-cli-uj lander ran the default `node --experimental-websocket scripts/obsidian-track-ui-e2e.cjs --theme light` suite on athena with the nested Track Card fix, current CLI commit 0343abcc, and a plugin bundle from pre-description commit a1cc6bcf plus the nested-header changes. Baseline (15), mounts (41), and nested acceptance (72) passed. The default run ended 274 checks with 4 failed: ownership `head-schema-at-field` (and its fatal duplicate) returned an Album Schema editor snapshot containing album_choice_description_missing warnings instead of the expected field; floor `floor-tracks-current-and-empty-chips` (and its fatal duplicate) reported current=null and empty=null. This remains outside uj scope; likely interacts with in-flight description work, so uk should triage it alongside the existing uk/un warning interaction.

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [bob-cli-uk.1](bob-cli-uk.1.md) | bob-cli contract: parse, warn, fingerprint, report, and advertise descriptions | ✓ closed | medium | 2026-12-05 | 1 | 1 |
| [bob-cli-uk.10](bob-cli-uk.10.md) | Backfill the vault's 82 choices and accept every surface | ◐ in_progress | medium | 2026-12-05 | 1 | 1 |
| [bob-cli-uk.2](bob-cli-uk.2.md) | \`bob albums update\` reads and writes descriptions, byte-safe and undoable | ✓ closed | medium | 2026-12-05 | 1 | 1 |
| [bob-cli-uk.3](bob-cli-uk.3.md) | Capture completion and zsh menus carry descriptions | ✓ closed | small | 2026-12-05 | 1 | 1 |
| [bob-cli-uk.4](bob-cli-uk.4.md) | Plugin data layer: normalizers and report models keep descriptions | ✓ closed | small | 2026-12-05 | 1 | 1 |
| [bob-cli-uk.5](bob-cli-uk.5.md) | Stored track pages, chapters, and editions open with the definition | ✓ closed | medium | 2026-12-05 | 1 | 1 |
| [bob-cli-uk.6](bob-cli-uk.6.md) | Bob Mac Capture: the Record Card's vertical choice list | ◐ in_progress | medium | 2026-12-05 | 1 | 0 |
| [bob-cli-uk.7](bob-cli-uk.7.md) | Track Card: the definition under the headword | ✓ closed | medium | 2026-12-05 | 1 | 1 |
| [bob-cli-uk.8](bob-cli-uk.8.md) | Record Card \`=\` picker: two-line choice rows and the field rule | ✓ closed | small | 2026-12-05 | 1 | 1 |
| [bob-cli-uk.9](bob-cli-uk.9.md) | Schema Card authoring, then bob requires a description on new choices | ✓ closed | medium | 2026-12-05 | 1 | 2 |

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-uk: Described album choices: the meaning beside every name [in_progress]"]
    n1["bob-cli-uk.1: bob-cli contract: parse, warn, fingerprint, report, and advertise descriptions [closed]"]
    n2["bob-cli-uk.10: Backfill the vault's 82 choices and accept every surface [in_progress]"]
    n3["bob-cli-uk.2: `bob albums update` reads and writes descriptions, byte-safe and undoable [closed]"]
    n4["bob-cli-uk.3: Capture completion and zsh menus carry descriptions [closed]"]
    n5["bob-cli-uk.4: Plugin data layer: normalizers and report models keep descriptions [closed]"]
    n6["bob-cli-uk.5: Stored track pages, chapters, and editions open with the definition [closed]"]
    n7["bob-cli-uk.6: Bob Mac Capture: the Record Card's vertical choice list [in_progress]"]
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
| [bbugyi200.apollo.bob-cli-uk.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-uk.land/README.md) | [bob-cli-uk](README.md) | 0 |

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

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-uj.land][1] | Check uk epic phases that cover uj follow-ups (Mac Record Card detail, descriptions) | 1 |
| read-by | [agent:bob-cli-uk.1][2] | Need parent epic scope, notes, and whether earlier work landed | 1 |
| read-by | [agent:bob-cli-uk.8][3] | Need epic context and plan scope | 1 |
| read-by | [agent:bob-cli-uk.9][4] | need epic plan scope | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-uj.land.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-uk.1/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-uk.8/README.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-uk.9/README.md

<!-- sase:referenced-by:end -->
