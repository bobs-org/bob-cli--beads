# Bead: bob-cli-ms.8 — Finish the Record Card: the title moves into the sheet, records drop their H1, and real Obsidian proves it

[Bead Pages](../README.md) / [bob-cli-ms](README.md) / bob-cli-ms.8

**Status:** ◐ in_progress · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.bob-cli-ms.land` · **Assignee:** `bob-cli-ms.8.land`
**Created:** 2026-11-17 22:26:14 EST
**Plan:** [202611/record\_card\_title\_and\_proof.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202611/record_card_title_and_proof.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202611/record_card_title_and_proof.md][1] | derived from the plan's `bead_id:` frontmatter field |
| related | [bead:bob-cli-tw][2] | Adjacent acceptance or grammar context; distinct failing node recorded in task description |
| related | file:explicit:99f77573d0f7c4cc8d5ac10c | attached via sase artifact create --bead |
| related | file:explicit:efc9308543f16a6e01f1e753 | attached via sase artifact create --bead |

_Plus 14 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--plans/blob/main/202611/record_card_title_and_proof.md
[2]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-tw/README.md

<!-- sase:links:end -->

## Description

Every record note shows its title at the top of the record sheet instead of an H1. bob writes and keeps record notes without an H1, and the live vault has none. The record-sheet tests pass on any date. A real-Obsidian walkthrough on athena proves the Record Card epic acceptance, including the Properties hide.

## Notes

[2026-11-18T15:51:43Z · bob-cli-n7.land] DISCOVERED ISSUE: bob-cli-n7 landing triage of n7.3 PROPOSED FOLLOW-UP notes #1/#5. Commit 2f80442b (ms.8.2) introduced an unformatted .all closure at tests/cli/albums_create.rs:1149. Independently reproduced cargo fmt --all -- --check exit 1 on clean f0857be8; GitHub master run 44335332552 lint job 134910728869 has the identical diff, ubuntu tests/package pass and macOS is cancelled. No semantic duplicate in task search or all 68 last-week tasks. This is causally owned by ms.8, so no new task. n7 landing closeout tale will apply the one-line rustfmt-only integration repair while preserving the H1-less assertion.

[2026-11-18T23:08:30Z · bob-cli-n7.land--a] Rustfmt integration evidence from T4 exact tree: tests/cli/albums_create.rs now passes the workflow formatting gate with the H1-less record assertion. In CI run 44408541155 at snapshot 2dfbcb85d861f5f73ef6da8b059f7e6b25651ade, lint job 135170174879 completed Format, clippy, scripts, and release-tool tests successfully; Linux and macOS test jobs also passed.

[2026-11-19T18:06:42Z · bob-cli-ms.8.land] FOLLOW-UP TRIAGE: Used sase_new_task, read size policy and all-status semantic matches, swept all 59 last-week tasks, and inspected active epic scopes. Reviewed every note on .8.1/.8.2/.8.3, child epic .8.3.1 and its 7+22+6 phase notes. .8.1 note 1 timing proposals: existing km/io/ki own those nodes; ju closed after b2a6d2b CPU-time repair, and this proposal predates its close, so no reopen. Child .8.3.1.1 note 4 and .8.3.1.2 note 11 MN-click proposals already corroborated lp by child lander; no second report of the same evidence. .8.3.1.1 note 4 lint proposal declined as fixed by bb864f88 (then_some at albums/report.rs) and later passing lint. .8.3.1.2 note 18 and .8.3.1.3 note 3 tick fixture proposals already corroborated nf with exact baseline evidence; no duplicate. .8.3.1.3 note 2 parent mismatch already filed as small ng; seven uncovered keys remain explicitly excluded from success, no vault edit or allowlist. No genuinely distinct unfiled follow-up and no new task. Parent ms follow-ups were also reread: docs budget resolved by 3914ab50; held-lock test already n0; abandoned deploy resolved; tidy catalog/completion/runner registrations fixed; rollover repaired in 9ad471d; glossary fixed by 03ab2b3d/mz; title rename/quick-picks/in-sheet edits/provenance cleanup already n1/n2/n3/n4. Existing known-red evidence is retained rather than duplicated.

[2026-11-19T18:07:34Z · bob-cli-ms.8.land] POST-START INTEGRATION UPDATE: Latest CLI commit e7aa392d (nh.1) already moves the record YAML scalar serializer into yaml_spans behind the same records compatibility wrapper, preserving the previous quoting algorithm, and pins BOB_NOW=at in tests/cli/tick.rs alongside BOB_TICK_NOW. Thus the historical nf fixture proposal is source-resolved on this landing head; the fresh just check will verify it, and prior 12-failure reports must not be presented as the current result. No additional repair is needed for those changes. Record-walk integration 3b5490c1 preserves managed nav lines during tidy; c02d405d stages neighbours atomically; 28eec335 reuses grouping once per album; plugin e7d82af docks the rail and 395088a wires hide ownership into its builder. Shared property-card commits ccfc12b/8d6fd78 already migrate record ownership and editor registration, with dead row-painter removal and generation-bound release handles. New copy-chip and successor-picker changes do not duplicate the Record Card. No additional source integration edits identified.

[2026-11-19T18:54:36Z · bob-cli-ms.8.land--1] FINAL-GATE REVIEW / REMAINING TALE: Completed saved audit file:explicit:efc9308543f16a6e01f1e753 remains valid. Fresh just check PASSED on CLI e7aa392d; the historical nf tick failures are resolved on this tree. Plugin build/docs:gen/validate/docs:check passed on febfc6b. npm test is RED: 7451 unit passes, 5 failures, 1 skip; separate perf 8/8. Three known failures remain km (event-link 113.5ms/25ms), ki (KT1-KT8 resident count 1195ms/1000ms, already present in its reopened evidence), and n0 (held-lock schema writer two commits). The fourth is ni.4 stale Copy card expected row IDs after 0a4a91f; isolated reproduction and DISCOVERED ISSUE recorded on active ni via sase_new_task, no duplicate task. Fifth is epic-owned harness code introduced by ms.4 f49e175: obsidian-record-writer-e2e.cjs inherits host lock/state and accepts a failed albums sync when command=sync. One isolated and twelve four-worker runs pass unchanged; holding a disposable BOB_VAULT_SYNC_LOCK_FILE reproduces status=1/ok=false/lock_busy at setup, then exactly the misleading callout byte-preservation failure. The original full-suite log lacks its sync report; the defect and matching mechanism are demonstrated, not a claimed historical trace. This is remaining parent-epic test work, not a new unrelated task. A small tale will isolate scratch lock/state paths, require successful setup, preserve all byte/Undo/refusal assertions, and finish both ms.8 and ms normal closeouts in its own coding turn without waiting for its future commit or CI. Source start/end/current heads unchanged and clean; 12 deployed plugins match clean febfc6b with zero drift, no deployment performed. Re-read all 14 descendants: all closed, note counts unchanged; relevant plans parse with no link errors (58 unrelated global historical errors); no symvision recipe. Complete prior follow-up outcomes in note #3 stand: km/io/ki, ju not reopened, lp/nf/ng already tracked, lint fixed, parent docs/registry/glossary/deploy fixes and n0/n1/n2/n3/n4 accounted for. Gate summary, every raw log and diagnosis: file:explicit:99f77573d0f7c4cc8d5ac10c. Epics remain open until the tale repairs this harness and verifies closeout.

[2026-11-19T22:26:20Z · bob-cli-nh.6.1.land] DISCOVERED ISSUE: Proposed by bob-cli-nh.6.1.2 note 5; its full record CDP runner failed render-fold-collapse-and-navigation-are-markdown-neutral once in three runs on unchanged host code, then passed twice. Scratch Git history showed startup bob albums sync/projects sync during the hash window (projects sync inserts a Projects callout into body.md). Evidence file:explicit:b9fee3d94935c22cdac23dbb and file:explicit:e0c4d18220635127d479ffc0. The byte-neutrality runner/fixture was introduced by your closed child bob-cli-ms.8.3.1.2 (b88bc46) and this active epic owns real acceptance; review startup synchronization before taking inventory. This is distinct from the record-writer inherited-lock failure in your note 5. No unrelated task or weakening of the byte assertion.

[2026-11-27T13:15:15Z · bob-cli-qp.land] DISCOVERED ISSUE (recurrence, from bob-cli-qp.4 note #1, triaged by bob-cli-qp.land): on 2026-11-26 ~20:35Z the full bob-plugins npm run test:unit failed scripts/test-obsidian-record-writer-e2e.cjs once at the existing [!records] callout byte-preservation assertion while the Ref Card shell phase was landing; isolated reruns on the unchanged qp.4 tree and on the clean base passed. This matches the inherited host lock/state mechanism recorded in this epic's note #5 (obsidian-record-writer-e2e.cjs accepting a failed albums sync); the Ref Cards change did not touch that runner. No new task filed.

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-n7.land--a][1] | Append the rustfmt integration repair evidence required by the T4 closeout | 2 |
| read-by | [agent:bob-cli-na.1][2] | Check whether the active Record Card epic already tracks the same clean-base rustfmt failure | 1 |
| read-by | [agent:bob-cli-qp.4][3] | Check whether the record-writer e2e flake is already tracked before noting it on this phase | 1 |
| read-by | [agent:bob-cli-qp.land][4] | Check whether the record-writer e2e byte-preservation failure from qp.4 is tracked here | 2 |
| read-by | [agent:bob-cli-s9.15.1.8.1.5.land][5] | Check whether record demoted-embed acceptance belongs to active Record Card epic | 1 |
| read-by | [agent:f2--9][6] | Verify higher ancestor remains open after closeout | 6 |
| read-by | [agent:research.5i.cdx][7] | Verify the actual scope of moving record titles into their sheets | 1 |
| read-by | [agent:research.5i.cld][8] | Context for property card unification research | 1 |
| read-by | [agent:research.5i.final][9] | Confirm record-card title/H1 phases status for consolidated property-card identity research | 1 |
| read-by | [agent:research.5i.gem][10] | Understand remaining Record Card H1 retirement and title-in-sheet design | 2 |
| read-by | [agent:research.5i.grk][11] | Need the title-into-sheet and H1-retire child epic as the record-note precedent | 1 |
| read-by | [agent:research.5i.mus][12] | Need child epic details for property-card unification research | 1 |
| read-by | [agent:research.5l.mus][13] | Need record card title-into-sheet context for property card bottom links | 1 |
| read-by | [agent:research.6o.cld][14] | Check overlap of in-flight record-card and prose work with planned link-walk rail changes | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-n7.land.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-na.1/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-qp.4/README.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-qp.land/README.md
[5]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-s9.15.1.8.1.5.land/README.md
[6]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.f2.md
[7]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.5i.cdx/README.md
[8]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.5i.cld/README.md
[9]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.5i.final/README.md
[10]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.5i.gem/README.md
[11]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.5i.grk/README.md
[12]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.5i.mus/README.md
[13]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.5l.mus/README.md
[14]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.6o.cld/README.md

<!-- sase:referenced-by:end -->
