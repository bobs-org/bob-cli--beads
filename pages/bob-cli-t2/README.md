# Bead: bob-cli-t2 — Gap Notes — say what filled each gap

[Bead Pages](../README.md) / bob-cli-t2

**Status:** ✓ closed · **Resolution:** done · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.1j6](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.1j6.md) · **Assignee:** `bob-cli-t2.land`
**Created:** 2026-12-02 13:32:20 EST · **Closed:** 2026-12-03 04:43:24 EST
**Plan:** [202612/gap\_notes.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/gap_notes.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202612/gap_notes.md][1] | derived from the plan's `bead_id:` frontmatter field |
| related | [bead:bob-cli-tl][2] | Closed Gap Notes epic whose da3fc66b added the Gaps section painter and its unregistered test |
| related | [bead:bob-cli-tp][3] | Closed Gap Notes epic whose Mac phase (6671b3aa) introduced the required running field |

_Plus 5 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--plans/blob/main/202612/gap_notes.md
[2]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-tl/README.md
[3]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-tp/README.md

<!-- sase:links:end -->

## Description

Every gap in a day's Gap Time can carry a short Gap Note pinned to a clock minute in the daily note's `## Gaps` section. Bob asks for one, with USED BEFORE completion, right after a start, tail record, or late close settles a gap of 15 minutes or more. Every surface that draws individual gaps marks noted ones with a quiet hollow ring, and `bob gaps`, the ribbons, and the Stats Dash read and write notes for any day. No measure changes: span, tracked time, Gap Time, coverage, and Worked are identical with or without notes.

## Notes

[2026-12-02T20:40:51Z · bob-cli-sr.land] DISCOVERED ISSUE (found by the bob-cli-sr land agent on master 159f5c36): just docs-check lint fails on reference/ word budget for two pages grown by 159f5c36 (feat(gap-notes), bob-cli-t2.1): docs/reference/configuration.md 5996 -> 6044 words and docs/reference/vault-format.md 6000 -> 6095 words (cap 6000 for reference/; counted with bob_docs.markdown.count_words at 159f5c36~1 vs HEAD). Trim or move the new ## Gaps config/vault-format text so both pages return under 6000.

[2026-12-02T22:43:56Z · bob-cli-s9.15.1.8.1.land] DISCOVERED ISSUE: editor-acceptance land triage of bob-cli-s9.15.1.8.1.4 note #2 independently counts current 07aef50c reference/configuration.md 6044, vault-format.md 6095, and json-outputs.md 6105 vs 6000 caps via bob_docs.markdown.count_words. Configuration/vault-format originate at t2.1 per your note #1; t2.4/t2.5 add JSON words over a 6017 base. Existing bob-cli-s2 corroborated for JSON; finish your own reference growth during docs seal. validation.md is a develop warning, not a hard error; capture-syntax is now 5997, under cap.

[2026-12-03T04:07:17Z · bob-cli-t1.11.1.land] DISCOVERED ISSUE: Landing triage for bob-cli-t1.11.1.2 note #1, .3 note #3 and .4 note #4 independently counts ad296c2b reference/configuration.md 6044, vault-format.md 6091, json-outputs.md 6117 (6000 cap). Configuration/vault-format growth is already attributed to t2.1 and JSON growth to t2.4/.5; docs seal t2.13 owns the causal cleanup. Added corroboration to bob-cli-s2 for JSON; no duplicate task. Mounted capture-previews.md is now exactly 6000 after d9f1a04a; develop/plugins/validation.md uses a warning-level 8000 cap, so that warning is not a failing gate.

[2026-12-03T04:11:55Z · bob-cli-t1.11.1.land] Integration coordination from bob-cli-t1.11.1.land: Mac 6671b3aa GapNoteSession.setDraft emits several onChange notifications, all forwarded through CapturePanelModel.objectWillChange by presentGapNoteOffer. This conflicts with the concurrently completed scoped keystroke observation work. The t1.11.1 repair tale will localize the app-side Gap Note presentation observer and retain your portable session, Bob writes, receipt, recall, focus, and dismissal behavior. No separate task or change to the Gap Notes contract is proposed.

[2026-12-03T08:02:43Z · bob-cli-t2.land] LANDING TRIAGE (bob-cli-t2.land) of child PROPOSED FOLLOW-UPs, epic notes, and lander findings at bob-cli eb75da6f / bob-plugins c30348e4 / bob-mac-capture 019c84f4:
(1) Clippy gate plus 4 lib tests (t2.1 #1, t2.2 #1, t2.3 #1, t2.5 #1, t2.6 #2): not caused by Gap Notes. The t1.4/t1.6 sites and the 4 tests are already DISCOVERED ISSUE note #1 on active epic bob-cli-t1, now corroborated there. New sites clip_placement.rs:489 and pomodoro_close.rs:368/385 come from 07aef50c (closed bob-cli-sr), so I filed new task bob-cli-tf (ci, small). The albums/sync.rs:988 site is gone.
(2) Docs word budgets (t2.1 #2, t2.4 #1, t2.8 #1, t2.10 #1, t2.11 #1, t2.12 #1, t2.13 #1, epic notes #1-#3): CAUSED BY THIS EPIC, so they stay epic work and go to the landing tale. count_words before -> after the epic: configuration.md 5996 -> 6044 (t2.1), vault-format.md 6000 -> 6091 (t2.1), json-outputs.md 5998 -> 6117 (t2.2/.3/.4/.5/.6; bob-cli-s2's current overage is entirely this epic's), and bob-plugins bob-ledger-tools.md 5999 -> 6340 (872f2fdd/861186f7/cfffc8b2/da3fc66b). develop/plugin-apis.md went 7909 -> 8116, which is warning-level only. NOT caused by the epic: bob-navigation-hotkeys.md 6077 (t6.3 4fc2d01b plus t6.8.1.2 c30348e4); I noted it on bob-cli-t6 and added +1 to bob-cli-rs. capture-previews.md was already fixed by d9f1a04a. develop/plugins/validation.md (9308/8000) is a warning-level cap, not a failing gate, and the epic did not grow it, so no task.
(3) vault_cache E0761 (t2.6 #1): caused by t2.11's 855d084f and already fixed by b8cdc3c9 plus 3853ce41. Only vault_cache.rs remains and the crate builds, so no task.
(4) npm MODULE_NOT_FOUND @codemirror/state (t2.7 #1, t2.9 #1): declined. It is environment-only. The linked workspace checkout has no node_modules, and the module is a declared devDependency in bob-plugins package.json. This is not a code defect.
(5) t2.8 #2 re-sync: verified. bob plugins list shows all 12 plugins synced with the repo HEAD.
(6) Mac Build preview() redeclaration and 7 Swift tests (t2.11 #3/#4): already fixed by cde14982 and the t1.11.1 test repairs. Exact-SHA macOS CI is green on 019c84f4 and 84d1410c.
(7) Epic note #4 (Gap Note observer): verified that CaptureGapNotePresentationState localizes it.
(8) Lander discovery: 9 tests/cli/areas.rs failures come from ad296c2b (t6.8.1.1). Noted as a DISCOVERED ISSUE on bob-cli-t6.8.1.
(9) Lander discovery, CAUSED BY THIS EPIC (bob gaps registration, t2.4/t2.5/t2.6): native::catalog public_leaves_are_entries_or_excluded (gaps leaves), completion kinds every_value_arg_has_a_decision (capture:gap-note, gaps note:at, gaps offer:line), runner every_native_command_is_on_exactly_one_canonical_path (109 vs 106), and cli help root_help_matches_sectioned_short_and_long_snapshots (gaps row missing). These go to the landing tale.

[2026-12-03T09:43:24Z · bob-cli-t2.land] LANDED (bob-cli-t2.land, final pass at bob-cli b246aedf / bob-plugins 0a73f79c / bob-mac-capture 5b326c4f). VERIFY: re-read the epic, all 13 closed phases, and their notes. The previous land pass (note #5) verified each phase against source and commits in all three repos. I spot-checked deliverables: src/native/gap_notes/{parse,write,vectors,join,offer,insight,cli}.rs; tests/cli gap_notes_join/gap_notes_offer/capture/gap_note; a freshly built 'bob gaps' with list/note/offer; BLT gap-note card/prompts/section-paint fragments; Mac GapNoteCardView/CaptureGapNotePresentationState; the glossary:gap-note and gap-time strands; and decisions:gap-notes-are-pin-keyed-annotations. Each memory edit was within the reviewer's authorizations, and the obsidian_start_prompt=card and gap_insight=yes branches were the ones implemented. The landing tale's d962ee6a (catalog/completion/runner/help registration plus condensed reference prose) and bob-plugins 0a73f79c fixed the 4 epic-caused registration test failures and the bob-cli/BLT word overages. FINISHED HERE: (a) 3 docs unit tests in tools/docs/tests/test_contracts.py were red since t2.1 159f5c36 registered gap-notes.md as contract 64 without updating the llmstxt Contracts list, the registry count, or the README table snapshot. I added gap-notes.md to the mkdocs.yml llmstxt Contracts section and updated the count to 64 and the README_TABLE_SHA256 (only the gap-notes row changed the table). (b) Condensed the api.gapNotes prose in bob-plugins docs/develop/plugin-apis.md from 8046 to 7999 words, clearing the epic-caused develop-cap warning. bob plugins sync dry-run: all 34 managed files unchanged; docs only. CHECKS: cargo fmt clean; lib catalog/completion/runner/gap_notes 300 pass; cli help/gap_note/snooze/catalog/logs 142 pass; just test fails only the out-of-scope 4 lib tests (bob-cli-t1 note #1) and 9 areas:: tests (bob-cli-t6.8.1); just lint fails only the out-of-scope capture_complete/cli.rs:584, capture_drawers.rs:491/648, relation_labels/scan.rs:490 (bob-cli-t1), and pomodoro_close.rs:368/385 (bob-cli-tf). Docs unit tests: 448 pass, and the 1 remaining failure is not epic-caused (see triage). just docs-check lint fails only on bob-navigation-hotkeys.md 6077/6000 (bob-cli-rs/t6), with the validation.md warning-only. configuration 5967, vault-format 5997, json-outputs 5980, bob-ledger-tools 5994. Drift, strict build, URL, lychee, edit-link, and search-smoke gates pass. INTEGRATION: reviewed post-start commits. cf4425fb/5498b5f0 already register Gap Note capture guards. b246aedf's Gap Notes reference refresh is accurate to the contract, and its 3 'pre-existing' contract-test failures are the ones fixed above. Mac 5b326c4f's completion snapshot store does not cache gap phrases or touch Gap Note writes. Earlier drift was integrated by the previous pass. FOLLOW-UP TRIAGE: all child PROPOSED FOLLOW-UPs are resolved as recorded in note #5 (bob-cli-tf filed; t1 corroborated; npm MODULE_NOT_FOUND declined as environment-only; Mac/vault_cache items already fixed). bob-cli-s2 is closed (json-outputs 5980). New lander discovery: test_capture_token_coverage, with literal '\\<query>'/'\\\\<query>' smoke queries missing since 3136a4c4. It is not caused by this epic and is recorded as a DISCOVERED ISSUE on active epic bob-cli-sz; bob-cli-fo was not a semantic duplicate. No --epic-symbol entries. bob-cli has no symvision recipe.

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
    n0["bob-cli-t2: Gap Notes — say what filled each gap [closed]"]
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
| [bbugyi200.athena.bob-cli-t2.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-t2.land/README.md) | [bob-cli-t2](README.md) | 5 |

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
| bob-cli | [`d962ee6`](https://github.com/bobs-org/bob-cli/commit/d962ee6a3ba5a3c04141e2f75a0cca6e3296221d) | feat(gaps): land Gap Notes registration and condense reference prose | [bob-cli-t2](README.md) | 2026-12-03 03:39:50 EST |
| bob-plugins | [`bob-plugins@0a73f79`](https://github.com/bobs-org/bob-plugins/commit/0a73f79c446351e0fe7792782fa68e7aeacf02d8) | docs(gaps): condense Gap Notes prose under word budget | [bob-cli-t2](README.md) | 2026-12-03 03:40:31 EST |
| bob-cli | [`312456f`](https://github.com/bobs-org/bob-cli/commit/312456f9a1c877a3533f5234092187e3233cb96b) | docs(gap-notes): register the Gap Notes contract in llms.txt and contract tests | [bob-cli-t2](README.md) | 2026-12-03 04:44:39 EST |
| bob-plugins | [`bob-plugins@b3d5b35`](https://github.com/bobs-org/bob-plugins/commit/b3d5b3579fca07c8e21861ec785b96901fa1b7ff) | docs(gaps): condense api.gapNotes reference under the develop budget | [bob-cli-t2](README.md) | 2026-12-03 04:45:14 EST |
| bob-cli--plans | [`bob-cli--plans@b1a2728`](https://github.com/bobs-org/bob-cli--plans/commit/b1a27285d1e1d5fd0581d41ab006124b83d237fc) | chore(plans): mark the Gap Notes epic plan done | [bob-cli-t2](README.md) | 2026-12-03 04:45:43 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:1je][1] | Check whether the Gap Notes epic is still active before filing the Mac decode bug | 1 |
| read-by | [agent:bob-cli-s9.15.1.8.1.land][2] | Confirm the prior lander's follow-up dispositions for bob-cli-s9.15.1.8.1 still hold | 1 |
| read-by | [agent:bob-cli-t2.1][3] | parent epic scope | 1 |
| read-by | [agent:bob-cli-t2.land][4] | Need the parent link | 3 |
| read-by | [agent:bob-cli-t6.3][5] | Check whether the clean-base docs-check budget failure is already tracked before recording this phase follow-up | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.1je/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-s9.15.1.8.1.land.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-t2.1/README.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-t2.land.md
[5]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-t6.3/README.md

<!-- sase:referenced-by:end -->
