# Bead: bob-cli-p8 — Cycler offer-close project scope counts open #ref rows that bob-cli open\_scope\_count ignores

[Bead Pages](../README.md) / bob-cli-p8

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-on.10.1.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-on.10.1.land.md) · **Size:** small
**Created:** 2026-11-21 22:18:48 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-on.11][1] | Active obsidian-close-card phase edits the same cycler close card and offer-close verdicts |

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-on/bob-cli-on.11.md

<!-- sase:links:end -->

## Description

Proposed by bob-cli-on.10.1.2 (note #2, PROPOSED FOLLOW-UP) and confirmed by the bob-cli-on.10.1 land agent by reading both implementations.

bob-cli `open_scope_count` (src/native/task_complete/offer_close.rs:705) counts, for a `^prj` project task, only `task_status_hooks::parse_tasks` rows (lines carrying the `#task` global filter) that are open and not the project line itself. The cycler mirror `successorOfferCloseOpenScopeCount` (bob-plugins plugins/task-status-cycler/src/089h-successor-offer-close-copy.js, project branch) also adds `successorKeepMovingReferenceTasks(noteText, path)`, so a top-level `- [ ] #ref …` reference row in the project note raises "its N open tasks stay open" in Obsidian but not in bob-cli's successor card.

Repro: a project note with `- [ ] #task #prj P ^prj`, one open `- [ ] #task Row` and one open `- [ ] #ref Some article`; close the ^prj through the cycler offer-close path (or call successorOfferCloseOpenScopeCount on that note) and compare with bob-cli's offer-close descriptor (SV vectors in tests/fixtures/offer_close/vectors.json): the cycler counts 2, bob-cli counts 1.

Fix: bob-cli is the authority. Decide whether open reference rows belong in the project scope count; record the rule as a new SV vector in bob-cli tests/fixtures/offer_close/vectors.json, re-copy it byte for byte into plugins/task-status-cycler/scripts/fixtures/offer_close/, and align whichever side differs (default: drop successorKeepMovingReferenceTasks from the cycler count). Requirement lines are already excluded on both sides (SV25).

---

\## Bug

- **Location:** `bob-plugins plugins/task-status-cycler/src/089h-successor-offer-close-copy.js successorOfferCloseOpenScopeCount (project branch) vs bob-cli src/native/task_complete/offer_close.rs open_scope_count`

Project note with '- [ ] #task #prj P ^prj', an open '- [ ] #task Row', and an open '- [ ] #ref Article': the cycler scope note says 2 open tasks stay open, bob-cli's offer-close descriptor says 1.

The Obsidian close card overstates how many project tasks stay open whenever a project keeps reading-list rows; Mac and Obsidian cards disagree.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-p8: Cycler offer-close project scope counts open #ref rows that bob-cli open_scope_count ignores [ready]"]
```
