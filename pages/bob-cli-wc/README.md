# Bead: bob-cli-wc — Record refs as +stem (alias ,), record section bullets, and the Links cabinet

[Bead Pages](../README.md) / bob-cli-wc

**Status:** ✓ closed · **Resolution:** done · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.6d.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.research.6d.plan.md) · **Assignee:** `bob-cli-wc.land`
**Created:** 2026-12-09 12:07:36 EST · **Closed:** 2026-12-10 14:27:20 EST
**Plan:** [202612/record\_ref\_plus\_and\_sections.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/record_ref_plus_and_sections.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202612/record_ref_plus_and_sections.md][1] | derived from the plan's `bead_id:` frontmatter field |
| related | [bead:bob-cli-wg][2] | Follow-up #1 of the epic that shipped +stem record refs and the Links cabinet |
| related | [bead:bob-cli-wh][3] | Rejected section_catalog = album_wide branch of this epic |
| related | [bead:bob-cli-wi][4] | Extends this epic's exact-or-refuse +stem resolution (A8) |
| related | [bead:bob-cli-wj][5] | Exposes this epic's Record Link rule outside the plugin |
| supersedes | [bead:bob-cli-w9][6] | Record refs respelled +stem (alias ,); # keeps record sections; cabinet phases carried over |

_Plus 3 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--plans/blob/main/202612/record_ref_plus_and_sections.md
[2]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-wg/README.md
[3]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-wh/README.md
[4]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-wi/README.md
[5]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-wj/README.md
[6]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-w9/README.md

<!-- sase:links:end -->

## Description

In capture, `+` plus a few letters on a record note links a sibling record in the same album (`,` types the `+`), and the record stores an ordinary titled wikilink. On a record, `- #Section` (or `- /`) picks the H2 section the nested notes go under. Every record card shows its same-album outbound and inbound links in a live Links cabinet. bob-cli-w9 stays closed and is linked as superseded by this epic.

## Notes

[2026-12-10T00:27:53Z · bob-cli-wc.land] LAND TRIAGE (bob-cli-wc.land): PROPOSED FOLLOW-UPs — wc.3 #1 tree-index perf flake: duplicate, +1 bob-cli-vi. wc.5 #1 books dead_code clippy: declined, already fixed on master (e14edbf7 dropped the transitional allows; landing just check passed fmt+clippy). wc.7 #1 docs budgets: json-outputs.md still 6005/6000 -> +1 bob-cli-s2; configuration.md now within budget, nothing to file. wc.3 #2 (no live Obsidian pass) carried into the remaining-work plan. Plan follow-ups: #1 -> bob-cli-wg, #2 -> bob-cli-wh, #4 -> bob-cli-wi, #5 -> bob-cli-wj (feature, large, ready, related to this epic). Declined: #3 same-album boost for native [[ (tweak to Obsidian's native suggester with no reported need; revisit with bob-cli-wg), #6 accidental #word tag cleanup (A4 deliberately dropped tag hygiene; whether those words stay tags is Bryan's call, no concrete remediation), #7 renaming the n footer Links label on other note types (plan chose a record-only rename; no demand), #8 zettel host link field (a question for Bryan, not a task). Closed as fixed by this epic: bob-cli-wb (absorbed by wc.6 but left open), bob-cli-w7 (record # -> record_tag), bob-cli-w8 (record-card glossary). Discovered, not epic-caused: lib test planning_each_template_matches_planning_its_expansion fails deterministically since 5e5a1b0d -> DISCOVERED ISSUE note on bob-cli-w6. Mac version skew (old app cannot decode record_ref rows because group is an object) is epic-caused and goes into the remaining-work plan instead of a capability-flag task.

[2026-12-10T00:30:58Z · bob-cli-wc.land] LAND VERIFY (bob-cli-wc.land): bob-cli phases verified in source and by dry-run/complete against ~/bob (+stem expansion and literal matrix, - #Draft routing, bob-cli-wb fix, record # -> record_tag); chezmoi cabinets.record.links open_up_to 10 present; integration: dec0b1c8/a7816087 already fixed the epic-caused record directive completion regressions, route-scope (bob-cli-we) and ref-parent (bob-cli-w6) commits do not conflict, bob-plugins 7e0f311c/b9763e35 and Mac da24d76/367fe19/4030655/a063192/5bf57c8 do not conflict. REMAINING EPIC-CAUSED WORK found and proposed as a child epic (parent_bead bob-cli-wc, plan sase_plan_record_links_landing_fixes): plugin Record Link index treats Obsidian list parent line numbers as indexes (wrong #hide subtrees, possible infinite loop), drops all frontmatter links (no position), rescans the vault and repaints every record card on each no-arg resolved event, snippets leak #hide text and keep italic stamps, dates come from created; cabinet misses group-chip/eye-slash/toggle/a11y/broken-title/footer-empty-state spec items; bob record_ref reselects a complete +stem so Mac Return loops, record_ref group is an object that pre-e65a72d Mac apps cannot decode, links copy is not in JSON; Mac comma restore leaks to Parent Task commas, A9 states mostly untested, hand-written fixtures. just check on e14edbf7: 1 failure (planning_each_template_matches_planning_its_expansion, caused by bob-cli-w6.3, noted there). No epic-symbol entries. Epic stays open until the child epic lands.

[2026-12-10T19:27:20Z · bob-cli-wc.8.5.land] NESTED CLOSEOUT (bob-cli-wc.8.5.land rerun). Rechecked: phases wc.1-wc.7 closed; child epic wc.8 (and its child wc.8.5) closed after delivering every remaining epic-caused item from land note #2: Record Link index (list-parent indexing, frontmatter links, no vault rescan or repaint), snippet/date fixes, cabinet spec items, record_ref Return/group shape/links copy, the old-app decoder, comma restore and A9 tests against real bob replies, and the record-note comma rewrite. The grammar-45 regression from wc.5 (21d00ce3) that swallowed record-note [[ and (( completion is fixed in bob 46bcbf76 and proven by Mac fixtures regenerated from that bob. Prior triage outcomes stand and are not duplicated: bob-cli-wg/wh/wi/wj ready; bob-cli-vi and bob-cli-s2 carry their +1s; bob-cli-w6 holds the template-test discovered issue; bob-cli-wb/w7/w8 closed; bob-cli-w9 stays closed as superseded (lineage). Delivery: all 12 plugins synced at bob-plugins 140fe104; bob-cli ubuntu CI test green at b6d4d437 with no Cargo.toml/CHANGELOG edits; Mac macos-ci-check snapshot 6b313e2e run 48620740592 green on every required step. Post-child drift through bob-cli e567457e, bob-plugins 140fe104, and Mac 21a9d9b1 (route scopes, type accelerators, task-home expansion, books) never auto-applies record_ref and leaves record completion and Record Link code intact. No epic-symbol entries; bob-cli has no symvision recipe. Pending, plan-permitted: the live Obsidian cabinet pass and the Mac-measured latency/e2e pass (no grammar-48 bob on the Mac PATH).

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [bob-cli-wc.1](bob-cli-wc.1.md) | Link this epic to the superseded bob-cli-w9 | ✓ closed | xsmall | 2026-12-09 | 1 | 0 |
| [bob-cli-wc.2](bob-cli-wc.2.md) | Record Link index model (bob-plugins) | ✓ closed | medium | 2026-12-09 | 1 | 3 |
| [bob-cli-wc.3](bob-cli-wc.3.md) | Links cabinet on record cards, Walk footer rename, and the chezmoi threshold | ✓ closed | large | 2026-12-09 | 1 | 2 |
| [bob-cli-wc.4](bob-cli-wc.4.md) | +stem record refs in capture grammar (bob-cli, additive) | ✓ closed | medium | 2026-12-09 | 1 | 1 |
| [bob-cli-wc.5](bob-cli-wc.5.md) | record\_ref completion, the record\_ref comma alias, and the wrong-menu fixes | ✓ closed | medium | 2026-12-09 | 1 | 1 |
| [bob-cli-wc.6](bob-cli-wc.6.md) | Record H2 section bullets (absorbs bob-cli-wb) | ✓ closed | medium | 2026-12-09 | 1 | 1 |
| [bob-cli-wc.7](bob-cli-wc.7.md) | Bob Mac Capture record\_ref and record\_section rows, spans, tip, and preview | ✓ closed | medium | 2026-12-09 | 1 | 1 |

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-wc: Record refs as +stem (alias ,), record section bullets, and the Links cabinet [closed]"]
    n1["bob-cli-wc.1: Link this epic to the superseded bob-cli-w9 [closed]"]
    n2["bob-cli-wc.2: Record Link index model (bob-plugins) [closed]"]
    n3["bob-cli-wc.3: Links cabinet on record cards, Walk footer rename, and the chezmoi threshold [closed]"]
    n4["bob-cli-wc.4: +stem record refs in capture grammar (bob-cli, additive) [closed]"]
    n5["bob-cli-wc.5: record_ref completion, the record_ref comma alias, and the wrong-menu fixes [closed]"]
    n6["bob-cli-wc.6: Record H2 section bullets (absorbs bob-cli-wb) [closed]"]
    n7["bob-cli-wc.7: Bob Mac Capture record_ref and record_section rows, spans, tip, and preview [closed]"]
    n8["bob-cli-wc.8: Finish bob-cli-wc - Record Link index and Links cabinet fixes, record_ref contract fixes, and Mac record capture fixes [closed]"]
    n9["bob-cli-wc.8.1: Record Link index correctness (bob-plugins) [closed]"]
    n10["bob-cli-wc.8.2: Links cabinet and Walk footer conformance (bob-plugins) [closed]"]
    n11["bob-cli-wc.8.3: record_ref Return, group shape, and links copy contract (bob-cli) [closed]"]
    n12["bob-cli-wc.8.4: Bob Mac Capture record_ref follow-through [closed]"]
    n13["bob-cli-wc.8.5: Finish bob-cli-wc.8 - record-note comma rewrite, live Record Link dates and cabinet fixes, and real-reply Mac record tests [closed]"]
    n14["bob-cli-wc.8.5.1: Record-note comma rewrite loads the record policy (bob-cli) [closed]"]
    n15["bob-cli-wc.8.5.2: Live Record Link dates, snippets, jumps, and deploy (bob-plugins) [closed]"]
    n16["bob-cli-wc.8.5.3: Mac record_ref behavior proven against real bob replies (bob-mac-capture) [closed]"]
    n0 --> n1
    n0 --> n2
    n0 --> n3
    n0 --> n4
    n0 --> n5
    n0 --> n6
    n0 --> n7
    n0 --> n8
    n8 --> n9
    n8 --> n10
    n8 --> n11
    n8 --> n12
    n8 --> n13
    n13 --> n14
    n13 --> n15
    n13 --> n16
    n2 -.-> n3
    n4 -.-> n5
    n5 -.-> n6
    n5 -.-> n7
    n6 -.-> n7
    n9 -.-> n10
    n11 -.-> n12
    n14 -.-> n16
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-wc.1](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-wc.1/README.md) | [bob-cli-wc.1](bob-cli-wc.1.md) | 0 |
| [bbugyi200.athena.bob-cli-wc.2](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-wc.2.md) | [bob-cli-wc.2](bob-cli-wc.2.md) | 3 |
| [bbugyi200.athena.bob-cli-wc.3](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-wc.3.md) | [bob-cli-wc.3](bob-cli-wc.3.md) | 2 |
| [bbugyi200.athena.bob-cli-wc.4](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-wc.4/README.md) | [bob-cli-wc.4](bob-cli-wc.4.md) | 1 |
| [bbugyi200.athena.bob-cli-wc.5](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-wc.5/README.md) | [bob-cli-wc.5](bob-cli-wc.5.md) | 1 |
| [bbugyi200.athena.bob-cli-wc.6](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-wc.6/README.md) | [bob-cli-wc.6](bob-cli-wc.6.md) | 1 |
| [bbugyi200.athena.bob-cli-wc.7](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-wc.7.md) | [bob-cli-wc.7](bob-cli-wc.7.md) | 1 |
| [bbugyi200.athena.bob-cli-wc.8.1](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-wc.8.1.md) | [bob-cli-wc.8.1](bob-cli-wc.8.1.md) | 2 |
| [bbugyi200.athena.bob-cli-wc.8.2](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-wc.8.2/README.md) | [bob-cli-wc.8.2](bob-cli-wc.8.2.md) | 1 |
| [bbugyi200.athena.bob-cli-wc.8.3](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-wc.8.3.md) | [bob-cli-wc.8.3](bob-cli-wc.8.3.md) | 1 |
| [bbugyi200.athena.bob-cli-wc.8.4](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-wc.8.4.md) | [bob-cli-wc.8.4](bob-cli-wc.8.4.md) | 5 |
| [bbugyi200.athena.bob-cli-wc.8.5.1](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-wc.8.5.1.md) | [bob-cli-wc.8.5.1](bob-cli-wc.8.5.1.md) | 1 |
| [bbugyi200.athena.bob-cli-wc.8.5.2](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-wc.8.5.2/README.md) | [bob-cli-wc.8.5.2](bob-cli-wc.8.5.2.md) | 1 |
| [bbugyi200.athena.bob-cli-wc.8.5.3](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-wc.8.5.3.md) | [bob-cli-wc.8.5.3](bob-cli-wc.8.5.3.md) | 1 |
| [bbugyi200.athena.bob-cli-wc.8.5.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-wc.8.5.land/README.md) | [bob-cli-wc.8.5](bob-cli-wc.8.5.md) | 17 |
| [bbugyi200.athena.bob-cli-wc.8.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-wc.8.land.md) | [bob-cli-wc.8](bob-cli-wc.8.md) | 0 |
| [bbugyi200.athena.bob-cli-wc.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-wc.land.md) | [bob-cli-wc](README.md) | 0 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`c2b6b5e`](https://github.com/bobs-org/bob-cli/commit/c2b6b5eb0f8e615d47cf1dfb189793ad881fab0a) | docs(records): document Record Link behavior | [bob-cli-wc.2](bob-cli-wc.2.md) | 2026-12-09 12:54:55 EST |
| bob-plugins | [`bob-plugins@dfd242e`](https://github.com/bobs-org/bob-plugins/commit/dfd242ebc8cd99e747b457a0442723c9e1e3e4b6) | feat(ledger-tools): add same-album Record Link index | [bob-cli-wc.2](bob-cli-wc.2.md) | 2026-12-09 12:55:24 EST |
| bob-plugins | [`bob-plugins@54bf26b`](https://github.com/bobs-org/bob-plugins/commit/54bf26bf1f48dabb6647aa6536cdff803275cdda) | fix(ledger): preserve grouped rows and snippet underscores | [bob-cli-wc.2](bob-cli-wc.2.md) | 2026-12-09 13:06:14 EST |
| bob-cli | [`8be8c4b`](https://github.com/bobs-org/bob-cli/commit/8be8c4bdc7943154a58496e2abb31819f1921c59) | feat(capture): admit +stem record refs in record note text | [bob-cli-wc.4](bob-cli-wc.4.md) | 2026-12-09 13:13:45 EST |
| bob-cli | [`3f72131`](https://github.com/bobs-org/bob-cli/commit/3f72131ee3889acae36ecf7a6314e2f187ede8f3) | feat(record-links): Links cabinet, Walk footer, and record threshold | [bob-cli-wc.3](bob-cli-wc.3.md) | 2026-12-09 14:04:57 EST |
| bob-plugins | [`bob-plugins@18a3f3d`](https://github.com/bobs-org/bob-plugins/commit/18a3f3df21ccf6fefec17f6fa5f6726f24d9a2c2) | feat(record-links): derived Links cabinet and Walk footer on record cards | [bob-cli-wc.3](bob-cli-wc.3.md) | 2026-12-09 14:05:44 EST |
| bob-cli | [`21d00ce`](https://github.com/bobs-org/bob-cli/commit/21d00ce37be8bbcabb8579f1cd4df144a26d7660) | feat(capture): claim record\_ref for + on record note text | [bob-cli-wc.5](bob-cli-wc.5.md) | 2026-12-09 15:08:25 EST |
| bob-cli | [`309b1a0`](https://github.com/bobs-org/bob-cli/commit/309b1a0d1d67242674d6ded7c30f66499578efd8) | feat(capture)!: route record section bullets to record H2s | [bob-cli-wc.6](bob-cli-wc.6.md) | 2026-12-09 17:07:18 EST |
| bob-mac-capture | [`bob-mac-capture@e65a72d`](https://github.com/bobs-org/bob-mac-capture/commit/e65a72d0ba6e8ba6f3f310c1ec8544698d6eaeb1) | feat(mac-capture): render record\_ref lists, Links row, and comma restore | [bob-cli-wc.7](bob-cli-wc.7.md) | 2026-12-09 18:11:52 EST |
| bob-cli | [`ce4d19f`](https://github.com/bobs-org/bob-cli/commit/ce4d19f94bffbdc5b125a6bd68643f7a6585d0dd) | feat(capture): fix record\_ref completion contract | [bob-cli-wc.8.3](bob-cli-wc.8.3.md) | 2026-12-09 19:53:52 EST |
| bob-mac-capture | [`bob-mac-capture@300d694`](https://github.com/bobs-org/bob-mac-capture/commit/300d69452d2522cb726268055c5df58f9c2941b2) | feat(capture): finish record\_ref Mac Capture follow-through | [bob-cli-wc.8.4](bob-cli-wc.8.4.md) | 2026-12-09 21:07:28 EST |
| bob-mac-capture | [`bob-mac-capture@055f3b2`](https://github.com/bobs-org/bob-mac-capture/commit/055f3b215553ebf5c30021fc5fa1b1dd18a69588) | fix(capture): repair Mac record completion gate failures | [bob-cli-wc.8.4](bob-cli-wc.8.4.md) | 2026-12-09 21:54:26 EST |
| bob-mac-capture | [`bob-mac-capture@8e07757`](https://github.com/bobs-org/bob-mac-capture/commit/8e077570baedfdcf99b60f5b50562bf2e1febd6a) | fix(capture): stabilize record\_ref and File-under CI fixtures | [bob-cli-wc.8.4](bob-cli-wc.8.4.md) | 2026-12-09 22:35:19 EST |
| bob-mac-capture | [`bob-mac-capture@2235ea3`](https://github.com/bobs-org/bob-mac-capture/commit/2235ea31ef80f60049f47f9bf2d0d0715746abc7) | test: expose completion context to record-ref test | [bob-cli-wc.8.4](bob-cli-wc.8.4.md) | 2026-12-09 22:52:59 EST |
| bob-cli | [`3a43f48`](https://github.com/bobs-org/bob-cli/commit/3a43f48ae5eeb8c5a4a26af71fa774470758fd06) | fix(highlights): reuse annotated freeze and heal book catalogs | [bob-cli-wc.8.1](bob-cli-wc.8.1.md) | 2026-12-09 23:10:58 EST |
| bob-plugins | [`bob-plugins@92431b3`](https://github.com/bobs-org/bob-plugins/commit/92431b3a1f9264c2ff2e96f97060b685dc2b600b) | fix(record-links): stamp dates, hide snippets, and pin index snapshots | [bob-cli-wc.8.1](bob-cli-wc.8.1.md) | 2026-12-09 23:13:31 EST |
| bob-plugins | [`bob-plugins@ecb1474`](https://github.com/bobs-org/bob-plugins/commit/ecb1474d72150d55a68e350cf300063357df2fd0) | feat(record-links): Links cabinet and Walk footer conformance | [bob-cli-wc.8.2](bob-cli-wc.8.2.md) | 2026-12-09 23:34:19 EST |
| bob-mac-capture | [`bob-mac-capture@283a8af`](https://github.com/bobs-org/bob-mac-capture/commit/283a8afc6d393f5c3e9b459dc5b869bee881f2de) | fix(capture): honor Bob route needs for bare @ completion | [bob-cli-wc.8.4](bob-cli-wc.8.4.md) | 2026-12-09 23:43:26 EST |
| bob-cli | [`9f3c0f2`](https://github.com/bobs-org/bob-cli/commit/9f3c0f2c0211f9042160ab1970d1d92b1f46474b) | fix(capture): load the record policy for record-note comma rewrites | [bob-cli-wc.8.5.1](bob-cli-wc.8.5.1.md) | 2026-12-10 01:53:09 EST |
| bob-plugins | [`bob-plugins@e50bf94`](https://github.com/bobs-org/bob-plugins/commit/e50bf94f4bf9c97f0a743f6f7c7b1bf25f63d12d) | fix(record-links): use note text for dates and snippets | [bob-cli-wc.8.5.2](bob-cli-wc.8.5.2.md) | 2026-12-10 01:53:15 EST |
| bob-mac-capture | [`bob-mac-capture@2d41843`](https://github.com/bobs-org/bob-mac-capture/commit/2d41843ee1290a2c3e69c49f0bc0cc6721ea208b) | test(capture): prove record\_ref Return, comma, and A9 against real bob | [bob-cli-wc.8.5.3](bob-cli-wc.8.5.3.md) | 2026-12-10 03:43:57 EST |
| bob-cli | [`9b0ae17`](https://github.com/bobs-org/bob-cli/commit/9b0ae17395f6c82fa5b6fdcaa8e8a73d465f0a6e) | perf(capture): skip album presentation reads for rewrite policy | [bob-cli-wc.8.5](bob-cli-wc.8.5.md) | 2026-12-10 04:57:37 EST |
| bob-mac-capture | [`bob-mac-capture@916b3f7`](https://github.com/bobs-org/bob-mac-capture/commit/916b3f7b34403033af5f3cd96bb70ef8a9b9f832) | test(mac-capture): verify settled record alias restoration | [bob-cli-wc.8.5](bob-cli-wc.8.5.md) | 2026-12-10 04:58:24 EST |
| bob-plugins | [`bob-plugins@60faef8`](https://github.com/bobs-org/bob-plugins/commit/60faef8dfd37222ae8868f1d6daf97c04009c2f6) | fix(ledger-tools): resolve record links across sibling bullets | [bob-cli-wc.8.5](bob-cli-wc.8.5.md) | 2026-12-10 04:59:06 EST |
| bob-cli | [`c9d70c0`](https://github.com/bobs-org/bob-cli/commit/c9d70c0567f4f2bf40192bf18237b10a76fa56d4) | perf(capture): buffer album frontmatter reads | [bob-cli-wc.8.5](bob-cli-wc.8.5.md) | 2026-12-10 05:11:24 EST |
| bob-mac-capture | [`bob-mac-capture@def4378`](https://github.com/bobs-org/bob-mac-capture/commit/def4378293521c58e17a36ed8c0c9394fd126364) | test(mac-capture): regenerate record link fixtures | [bob-cli-wc.8.5](bob-cli-wc.8.5.md) | 2026-12-10 05:11:59 EST |
| bob-cli | [`77bd7a4`](https://github.com/bobs-org/bob-cli/commit/77bd7a41b81782abb9b835f99814adb4f8966282) | docs(capture): record comma rewrite gate results | [bob-cli-wc.8.5](bob-cli-wc.8.5.md) | 2026-12-10 05:43:22 EST |
| bob-cli | [`7f47361`](https://github.com/bobs-org/bob-cli/commit/7f47361e4678d1d3dcdf2f30b2db342278a81eb8) | docs(capture): scrub home path from performance report | [bob-cli-wc.8.5](bob-cli-wc.8.5.md) | 2026-12-10 06:30:15 EST |
| bob-mac-capture | [`bob-mac-capture@e900eb0`](https://github.com/bobs-org/bob-mac-capture/commit/e900eb07cdd826107acd49094dff656f3d23be99) | test(capture): align record tests with Bob 0.8.0 replies | [bob-cli-wc.8.5](bob-cli-wc.8.5.md) | 2026-12-10 06:30:51 EST |
| bob-cli | [`83c1d05`](https://github.com/bobs-org/bob-cli/commit/83c1d05ccc76ccbce5e2312663423819f65b2414) | test(refs): resync book fixture before rename | [bob-cli-wc.8.5](bob-cli-wc.8.5.md) | 2026-12-10 07:56:49 EST |
| bob-mac-capture | [`bob-mac-capture@ad10249`](https://github.com/bobs-org/bob-mac-capture/commit/ad10249420ecc865bfa90cf5efa87c6c586e71cf) | test(capture): align record fixtures and selection | [bob-cli-wc.8.5](bob-cli-wc.8.5.md) | 2026-12-10 07:57:28 EST |
| bob-mac-capture | [`bob-mac-capture@b7f4120`](https://github.com/bobs-org/bob-mac-capture/commit/b7f41204ccf6aec053583e37d928b7c9e16cac00) | test: report Bob calls in record capture failures | [bob-cli-wc.8.5](bob-cli-wc.8.5.md) | 2026-12-10 09:32:58 EST |
| bob-cli | [`46bcbf7`](https://github.com/bobs-org/bob-cli/commit/46bcbf76c4e21b9aa52157b4006a0333516c4fee) | fix(capture): restore record note wikilinks | [bob-cli-wc.8.5](bob-cli-wc.8.5.md) | 2026-12-10 11:04:00 EST |
| bob-mac-capture | [`bob-mac-capture@e44099e`](https://github.com/bobs-org/bob-mac-capture/commit/e44099e29209e3fa7370315255293107b443b2b6) | fix(capture): restore record note wikilinks | [bob-cli-wc.8.5](bob-cli-wc.8.5.md) | 2026-12-10 11:04:37 EST |
| bob-mac-capture | [`bob-mac-capture@42776c6`](https://github.com/bobs-org/bob-mac-capture/commit/42776c6483019d4e0cbfd930384a7b4695dee31c) | test(mac-capture): regenerate record wikilink fixtures | [bob-cli-wc.8.5](bob-cli-wc.8.5.md) | 2026-12-10 11:22:08 EST |
| bob-mac-capture | [`bob-mac-capture@a6bb36a`](https://github.com/bobs-org/bob-mac-capture/commit/a6bb36a23807b57de1471129e756ccd1235eaccd) | test(capture): refresh generated record fixtures | [bob-cli-wc.8.5](bob-cli-wc.8.5.md) | 2026-12-10 12:15:54 EST |
| bob-mac-capture | [`bob-mac-capture@daf566d`](https://github.com/bobs-org/bob-mac-capture/commit/daf566df3bedb66ea618231cb7b50da58a52f1bd) | test(capture): assert the wikilink\_task reply behind record task pickers | [bob-cli-wc.8.5](bob-cli-wc.8.5.md) | 2026-12-10 14:28:01 EST |
| bob-cli--plans | [`bob-cli--plans@b44037e`](https://github.com/bobs-org/bob-cli--plans/commit/b44037e9f026fdbe1d3678d8e71f834914ba21b4) | chore(plans): mark the record links plans done after nested landing | [bob-cli-wc.8.5](bob-cli-wc.8.5.md) | 2026-12-10 14:28:35 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-wa.6--1][1] | See if this epic already tracks the template test failure | 1 |
| read-by | [agent:bob-cli-wc.8.5.land--2][2] | Reread root epic notes and scope before nested closeout | 1 |
| read-by | [agent:bob-cli-wc.8.5.land--3][2] | Review the top ancestor scope and notes before stopping nested closeout at the first blocker | 4 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-wa.6.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-wc.8.5.land.md

<!-- sase:referenced-by:end -->
