# Bead: bob-cli-t2 — Gap Notes — say what filled each gap

[Bead Pages](../README.md) / bob-cli-t2

**Status:** ◐ in_progress · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.1j6](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.1j6.md) · **Assignee:** `bob-cli-t2.land`
**Created:** 2026-12-02 13:32:20 EST
**Plan:** [202612/gap\_notes.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/gap_notes.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202612/gap_notes.md][1] | derived from the plan's `bead_id:` frontmatter field |

_Plus 2 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--plans/blob/main/202612/gap_notes.md

<!-- sase:links:end -->

## Description

Every gap in a day's Gap Time can carry a short Gap Note pinned to a clock minute in the daily note's `## Gaps` section. Bob asks for one, with USED BEFORE completion, right after a start, tail record, or late close settles a gap of 15 minutes or more. Every surface that draws individual gaps marks noted ones with a quiet hollow ring, and `bob gaps`, the ribbons, and the Stats Dash read and write notes for any day. No measure changes: span, tracked time, Gap Time, coverage, and Worked are identical with or without notes.

## Notes

[2026-12-02T20:40:51Z · bob-cli-sr.land] DISCOVERED ISSUE (found by the bob-cli-sr land agent on master 159f5c36): just docs-check lint fails on reference/ word budget for two pages grown by 159f5c36 (feat(gap-notes), bob-cli-t2.1): docs/reference/configuration.md 5996 -> 6044 words and docs/reference/vault-format.md 6000 -> 6095 words (cap 6000 for reference/; counted with bob_docs.markdown.count_words at 159f5c36~1 vs HEAD). Trim or move the new ## Gaps config/vault-format text so both pages return under 6000.

[2026-12-02T22:43:56Z · bob-cli-s9.15.1.8.1.land] DISCOVERED ISSUE: editor-acceptance land triage of bob-cli-s9.15.1.8.1.4 note #2 independently counts current 07aef50c reference/configuration.md 6044, vault-format.md 6095, and json-outputs.md 6105 vs 6000 caps via bob_docs.markdown.count_words. Configuration/vault-format originate at t2.1 per your note #1; t2.4/t2.5 add JSON words over a 6017 base. Existing bob-cli-s2 corroborated for JSON; finish your own reference growth during docs seal. validation.md is a develop warning, not a hard error; capture-syntax is now 5997, under cap.

[2026-12-03T04:07:17Z · bob-cli-t1.11.1.land] DISCOVERED ISSUE: Landing triage for bob-cli-t1.11.1.2 note #1, .3 note #3 and .4 note #4 independently counts ad296c2b reference/configuration.md 6044, vault-format.md 6091, json-outputs.md 6117 (6000 cap). Configuration/vault-format growth is already attributed to t2.1 and JSON growth to t2.4/.5; docs seal t2.13 owns the causal cleanup. Added corroboration to bob-cli-s2 for JSON; no duplicate task. Mounted capture-previews.md is now exactly 6000 after d9f1a04a; develop/plugins/validation.md uses a warning-level 8000 cap, so that warning is not a failing gate.

[2026-12-03T04:11:55Z · bob-cli-t1.11.1.land] Integration coordination from bob-cli-t1.11.1.land: Mac 6671b3aa GapNoteSession.setDraft emits several onChange notifications, all forwarded through CapturePanelModel.objectWillChange by presentGapNoteOffer. This conflicts with the concurrently completed scoped keystroke observation work. The t1.11.1 repair tale will localize the app-side Gap Note presentation observer and retain your portable session, Bob writes, receipt, recall, focus, and dismissal behavior. No separate task or change to the Gap Notes contract is proposed.

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [bob-cli-t2.1](bob-cli-t2.1.md) | Gaps section grammar, writer, vectors, and config | ✓ closed | medium | 2026-12-02 | 1 | 1 |
| [bob-cli-t2.10](bob-cli-t2.10.md) | Obsidian Gaps section paint and ghost rows | ✓ closed | medium | 2026-12-02 | 1 | 1 |
| [bob-cli-t2.11](bob-cli-t2.11.md) | Mac idle ribbon rings | ✓ closed | small | 2026-12-02 | 1 | 2 |
| [bob-cli-t2.12](bob-cli-t2.12.md) | Mac post-write gap note card | ✓ closed | medium | 2026-12-02 | 1 | 2 |
| [bob-cli-t2.13](bob-cli-t2.13.md) | Glossary, decision record, and docs seal | ✓ closed | small | 2026-12-02 | 1 | 1 |
| [bob-cli-t2.2](bob-cli-t2.2.md) | Read-time join and day\_span notes | ✓ closed | medium | 2026-12-02 | 1 | 1 |
| [bob-cli-t2.3](bob-cli-t2.3.md) | Log Recall gap kind | ✓ closed | small | 2026-12-02 | 1 | 1 |
| [bob-cli-t2.4](bob-cli-t2.4.md) | bob gaps list and note | ✓ closed | medium | 2026-12-02 | 1 | 1 |
| [bob-cli-t2.5](bob-cli-t2.5.md) | Offer engine and bob gaps offer | ✓ closed | small | 2026-12-02 | 1 | 1 |
| [bob-cli-t2.6](bob-cli-t2.6.md) | Capture offers, -g, hint, and covered warnings | ✓ closed | medium | 2026-12-02 | 1 | 1 |
| [bob-cli-t2.7](bob-cli-t2.7.md) | Obsidian gap note card and writer twin | ✓ closed | medium | 2026-12-02 | 1 | 1 |
| [bob-cli-t2.8](bob-cli-t2.8.md) | Obsidian post-gesture prompts | ✓ closed | small | 2026-12-02 | 1 | 1 |
| [bob-cli-t2.9](bob-cli-t2.9.md) | Obsidian ribbon rings, tooltips, and Stats Dash notes | ✓ closed | medium | 2026-12-02 | 1 | 1 |

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-t2: Gap Notes — say what filled each gap [in_progress]"]
    n1["bob-cli-t2.1: Gaps section grammar, writer, vectors, and config [closed]"]
    n2["bob-cli-t2.10: Obsidian Gaps section paint and ghost rows [closed]"]
    n3["bob-cli-t2.11: Mac idle ribbon rings [closed]"]
    n4["bob-cli-t2.12: Mac post-write gap note card [closed]"]
    n5["bob-cli-t2.13: Glossary, decision record, and docs seal [closed]"]
    n6["bob-cli-t2.2: Read-time join and day_span notes [closed]"]
    n7["bob-cli-t2.3: Log Recall gap kind [closed]"]
    n8["bob-cli-t2.4: bob gaps list and note [closed]"]
    n9["bob-cli-t2.5: Offer engine and bob gaps offer [closed]"]
    n10["bob-cli-t2.6: Capture offers, -g, hint, and covered warnings [closed]"]
    n11["bob-cli-t2.7: Obsidian gap note card and writer twin [closed]"]
    n12["bob-cli-t2.8: Obsidian post-gesture prompts [closed]"]
    n13["bob-cli-t2.9: Obsidian ribbon rings, tooltips, and Stats Dash notes [closed]"]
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
    n0 --> n11
    n0 --> n12
    n0 --> n13
    n1 -.-> n6
    n1 -.-> n7
    n2 -.-> n5
    n3 -.-> n4
    n4 -.-> n5
    n6 -.-> n3
    n6 -.-> n8
    n7 -.-> n4
    n7 -.-> n5
    n7 -.-> n11
    n8 -.-> n9
    n9 -.-> n10
    n9 -.-> n11
    n10 -.-> n4
    n10 -.-> n5
    n11 -.-> n12
    n12 -.-> n13
    n13 -.-> n2
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-t2.1](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-t2.1/README.md) | [bob-cli-t2.1](bob-cli-t2.1.md) | 1 |
| [bbugyi200.athena.bob-cli-t2.10](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-t2.10/README.md) | [bob-cli-t2.10](bob-cli-t2.10.md) | 1 |
| [bbugyi200.athena.bob-cli-t2.11](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-t2.11/README.md) | [bob-cli-t2.11](bob-cli-t2.11.md) | 2 |
| [bbugyi200.athena.bob-cli-t2.12](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-t2.12.md) | [bob-cli-t2.12](bob-cli-t2.12.md) | 2 |
| [bbugyi200.athena.bob-cli-t2.13](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-t2.13/README.md) | [bob-cli-t2.13](bob-cli-t2.13.md) | 1 |
| [bbugyi200.athena.bob-cli-t2.2](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-t2.2/README.md) | [bob-cli-t2.2](bob-cli-t2.2.md) | 1 |
| [bbugyi200.athena.bob-cli-t2.3](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-t2.3/README.md) | [bob-cli-t2.3](bob-cli-t2.3.md) | 1 |
| [bbugyi200.athena.bob-cli-t2.4](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-t2.4.md) | [bob-cli-t2.4](bob-cli-t2.4.md) | 1 |
| [bbugyi200.athena.bob-cli-t2.5](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-t2.5/README.md) | [bob-cli-t2.5](bob-cli-t2.5.md) | 1 |
| [bbugyi200.athena.bob-cli-t2.6](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-t2.6/README.md) | [bob-cli-t2.6](bob-cli-t2.6.md) | 1 |
| [bbugyi200.athena.bob-cli-t2.7](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-t2.7/README.md) | [bob-cli-t2.7](bob-cli-t2.7.md) | 1 |
| [bbugyi200.athena.bob-cli-t2.8](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-t2.8/README.md) | [bob-cli-t2.8](bob-cli-t2.8.md) | 1 |
| [bbugyi200.athena.bob-cli-t2.9](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-t2.9/README.md) | [bob-cli-t2.9](bob-cli-t2.9.md) | 1 |
| [bbugyi200.athena.bob-cli-t2.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-t2.land/README.md) | [bob-cli-t2](README.md) | 0 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`159f5c3`](https://github.com/bobs-org/bob-cli/commit/159f5c36256d82c9d70b2b3fae770586f809139d) | feat(gap-notes): add ## Gaps parser, writer, vectors, config and contract docs | [bob-cli-t2.1](bob-cli-t2.1.md) | 2026-12-02 14:31:08 EST |
| bob-cli | [`0129441`](https://github.com/bobs-org/bob-cli/commit/01294411aa1c6725fa184604b74452ae6e94591a) | feat(logs)!: add Gap log kind with canonical daily-note scanning | [bob-cli-t2.3](bob-cli-t2.3.md) | 2026-12-02 15:13:19 EST |
| bob-cli | [`da91b35`](https://github.com/bobs-org/bob-cli/commit/da91b3568bdd44f1b925f7bef7c2755b54a22d8d) | feat(gap-notes): join pins onto day\_span at read time | [bob-cli-t2.2](bob-cli-t2.2.md) | 2026-12-02 15:15:33 EST |
| bob-cli | [`7362316`](https://github.com/bobs-org/bob-cli/commit/73623166f6c7f88baae832f345069a6e4c2a149c) | feat(gaps): add gap CLI and phrase totals | [bob-cli-t2.4](bob-cli-t2.4.md) | 2026-12-02 16:22:29 EST |
| bob-cli | [`855d084`](https://github.com/bobs-org/bob-cli/commit/855d084f480450b6d5d62bde47b1ace7f5eeead9) | feat(native): add shared vault cache module | [bob-cli-t2.11](bob-cli-t2.11.md) | 2026-12-02 16:48:22 EST |
| bob-cli | [`555956f`](https://github.com/bobs-org/bob-cli/commit/555956f5765bfa8f699cfa8aef4d0371d35ab5d1) | feat(gaps): add offer engine and bob gaps offer | [bob-cli-t2.5](bob-cli-t2.5.md) | 2026-12-02 17:03:02 EST |
| bob-mac-capture | [`bob-mac-capture@44a4daa`](https://github.com/bobs-org/bob-mac-capture/commit/44a4daa34873b4d982d2dd82f557b4a725632f3c) | feat(agenda): ring noted gaps on the idle day ribbon | [bob-cli-t2.11](bob-cli-t2.11.md) | 2026-12-02 17:34:14 EST |
| bob-plugins | [`bob-plugins@872f2fd`](https://github.com/bobs-org/bob-plugins/commit/872f2fddbfd2c67a4d2fe9fede802b394ae213c4) | feat(gaps): add Obsidian gap note card and writer twin | [bob-cli-t2.7](bob-cli-t2.7.md) | 2026-12-02 17:44:58 EST |
| bob-cli | [`e0544cd`](https://github.com/bobs-org/bob-cli/commit/e0544cdbee7f18d7148a12ef0ce81bf72ff9ba75) | feat(capture): attach Gap Note offers, -g, hint, and covered warnings | [bob-cli-t2.6](bob-cli-t2.6.md) | 2026-12-02 17:50:35 EST |
| bob-plugins | [`bob-plugins@861186f`](https://github.com/bobs-org/bob-plugins/commit/861186f748d39c29ee5331442682c50c03e3bf40) | feat(gaps): offer gap-note prompts on start and late pomodoro close | [bob-cli-t2.8](bob-cli-t2.8.md) | 2026-12-02 18:04:26 EST |
| bob-plugins | [`bob-plugins@cfffc8b`](https://github.com/bobs-org/bob-plugins/commit/cfffc8b296b76a31e27d8e6f4c30d8e2e3cff301) | feat(gaps): paint Gap Note rings, captions, and Stats Dash notes | [bob-cli-t2.9](bob-cli-t2.9.md) | 2026-12-02 18:24:54 EST |
| bob-mac-capture | [`bob-mac-capture@6671b3a`](https://github.com/bobs-org/bob-mac-capture/commit/6671b3aae6670fed04f685223a09c05addba7709) | feat(capture): show post-write gap note card | [bob-cli-t2.12](bob-cli-t2.12.md) | 2026-12-02 18:26:28 EST |
| bob-plugins | [`bob-plugins@da3fc66`](https://github.com/bobs-org/bob-plugins/commit/da3fc66bcfdd0aa52a1385028515841a77147090) | feat(gaps): paint Obsidian Gaps section with rings, pills, and ghost rows | [bob-cli-t2.10](bob-cli-t2.10.md) | 2026-12-02 18:41:55 EST |
| bob-mac-capture | [`bob-mac-capture@019c84f`](https://github.com/bobs-org/bob-mac-capture/commit/019c84f42af94f1ae12b20abedd612697e7a7087) | fix(capture): await picker state and skip stale rename previews | [bob-cli-t2.12](bob-cli-t2.12.md) | 2026-12-03 01:49:52 EST |
| bob-cli | [`eb75da6`](https://github.com/bobs-org/bob-cli/commit/eb75da6ff3b534dac5bd6e72a48afcc579c438bd) | docs(gap-notes): record annotation contract | [bob-cli-t2.13](bob-cli-t2.13.md) | 2026-12-03 02:39:09 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-t2.1][1] | parent epic scope | 1 |
| read-by | [agent:bob-cli-t6.3][2] | Check whether the clean-base docs-check budget failure is already tracked before recording this phase follow-up | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-t2.1/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-t6.3/README.md

<!-- sase:referenced-by:end -->
