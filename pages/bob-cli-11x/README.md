# Bead: bob-cli-11x — Same-capture dependencies with &- and &^id

[Bead Pages](../README.md) / bob-cli-11x

**Status:** ✓ closed · **Resolution:** done · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.7f.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.research.7f.plan.md) · **Assignee:** `bob-cli-11x.land`
**Created:** 2026-12-21 08:39:34 EST · **Closed:** 2026-12-22 08:58:29 EST
**Plan:** [202612/same\_capture\_dependencies.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/same_capture_dependencies.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202612/same_capture_dependencies.md][1] | derived from the plan's `bead_id:` frontmatter field |

_Plus 5 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--plans/blob/main/202612/same_capture_dependencies.md

<!-- sase:links:end -->

## Description

One bulk capture can wire dependencies and relations between the tasks it creates: `&-` for the previous task and `&^id` for a named task in either direction. Mac Capture gets a draft-aware `In this capture` picker. Errors fail closed with teaching messages, previews show the final state, and the vault format stays unchanged.

## Notes

[2026-12-22T10:46:02Z · bob-cli-11x.8.1.land] DISCOVERED ISSUE: an existing task cannot reference a later draft task. `@bob+x ~^b`, a blank line, then `Later task @home^b` exits 1 with "`~^b` names a task in this capture whose staged identity cannot be proven; capture the tasks first, then add the link". `&^b` and `*^b` fail the same way. The backward order works (`First task @home^b`, then `@bob+x &^b`). Nothing is written. Forward references came with bob-cli-11x.6, and the build before bob-cli-11x.8.1 (57ac0b61b) behaves the same, so this belongs here and not to the child epic. Either support it or refuse it with a coded message that says to put the new task first. Proposed by bob-cli-11x.8.1.5 (note 5), reproduced by bob-cli-11x.8.1.land.

[2026-12-22T10:46:07Z · bob-cli-11x.8.1.land] DISCOVERED ISSUE: the trailing ^id on an unrouted task breaks when the task also has a relationship modifier. (1) `Go &home:milk ^go` saves the task as ^go-2, so a second item `Next one &^go` is refused with "no task with block ID ^go in mac_inbox.md; did you mean ^go-2?". Phase bob-cli-11x.8.1.6 also saw the JSON report block_id "go". (2) `Go ^go ~home:milk` keeps `^go` in the title text and mints its own ID, giving `Go ^go … ^go`. A routed `@home^go` works, and a new project's task bullet accepts the ID on either side. Unrouted trailing IDs came with bob-cli-11x.3, and the build before bob-cli-11x.8.1 (57ac0b61b) behaves the same. The pickers can produce draft (1). Proposed by bob-cli-11x.8.1.6 (notes 1 and 2), reproduced by bob-cli-11x.8.1.land.

[2026-12-22T10:46:13Z · bob-cli-11x.8.1.land] DISCOVERED ISSUE: Bob Mac Capture's preview card does not say which task of a new project each relationship row belongs to. CaptureRelationshipPresentation builds "⛓ depends on · Draft notes · …", "🧱 blocks · Old work · …" and "🪢 links to …" from dependency_updates[] and relation_updates[] without the owning task. That was enough while a capture had one owner, but since bob-cli-11x.8.1 a project capture can carry rows for several tasks. The JSON already names both ends: dependent_text for ⛓, prerequisites[0].text for 🧱, and source/target for 🪢. The terminal preview has the same gap, and bob-cli-11x.8.1 fixes it in its landing tale; the child epic planned no Mac changes. Found by reading the client at 64eb0e17. The rest of the client fits the new contract: it sorts draft_edits itself and treats task_ref as opaque. Recorded by bob-cli-11x.8.1.land.

[2026-12-22T11:34:10Z · bob-cli-11x.land] LANDING REVIEW by bob-cli-11x.land, on bob-cli 2bd48e365 and bob-mac-capture 64eb0e17.
The eight phases and child epic 8.1 landed what they report, and no phase used NO COMMIT.
The epic is not done: remaining work goes into a landing tale that also closes this bead.

REMAINING EPIC WORK (reproduced in scratch vaults or read in the code):
1. A standalone trailing `^id` is missed when a modifier, directive, type, `%sase:` or
   child bullet follows it. `Go &home:milk ^go` saves `^go-2` (epic note #2).
2. An existing-task item cannot be the target of `&-`, or own a forward reference (epic
   note #1). The picker shows no draft rows for one with no text.
3. Settled previews can repeat an old DEPENDS ON row, and omit a BLOCKS line that a
   later item added.
4. `🧱` rows do not say when the blocked task is in this capture (.7 note 2).
5. `resolved_span` covers the whole line for an unnamed `&-` target (.7 note 3).
6. The dependency graph rescans every note for each edge. The plan's born-together item
   3 promised one pass, so bob-cli-12j is epic work, not a separate defect.
7. born-together (c3725ff3) landed no tests, including the bob-cli-11v regression.
8. docs/capture.md has three stale statements about draft references and the grammar
   revision.
9. Mac preview rows of a new project do not name their owning task (epic note #3).

FOLLOW-UP TRIAGE
- .3 note 1, .4 note 1, .5 note 1 (bob-cli docs budgets), .7 note 5 (Mac docs budgets):
  declined. `just docs-check` passes in both repos.
- .4 note 2 (highlights live SVG PDF test): declined. It passes now.
- .6 note 1 (host completion wants Python stages): filed bob-cli-12o. The receipt
  confirms it for that run; nobody has checked whether later runs still do it.
- .7 note 1 (rows below disabled): declined, fixed by 70f7281d.
- .7 notes 2 and 3: epic work, items 4 and 5 above.
- .7 note 4: declined, resolved by bob-mac-capture 9700d631.
- .7 note 7 (Mac sends decomposed text): filed bob-cli-12m.
- .7 note 8 (editor never clears bare .single underlines): filed bob-cli-12n.
- .7 notes 9 and 10 (SaseLspStoreTests timeout): duplicate of bob-cli-12h, +1 added.
- 8.1's proposals were triaged in its own note #1 (bob-cli-12j, 12k, 12l).
- bob-cli-11u and bob-cli-11v: both fixes verified in scratch vaults, beads closed.

INTEGRATION: reviewed the commits since c3725ff3 that are not the epic's. `%sase:`
drafts work with draft references except for item 1, and the Closed scope already handles
draft rows (71bbc36b). Nothing else needed a change.

CHECKS: `just docs-check` passed in both repos. `sase bead epic-symbols` lists nothing.
I changed no source files and did not run `just check`.

[2026-12-22T13:58:29Z · bob-cli-11x.land--code] Landing tale plan:202612/same_capture_dependencies_landing.md is implemented. Verified, by item of note #4:
1. Trailing ^id: every row of the plan's table and each "keep" case, through capture-parse and bob capture (capture_language/tests/draft_refs.rs, tests/cli/capture/draft_refs.rs). The picker names a target that has child bullets on its parent line.
2. Existing tasks as targets and owners: &, *, ~, ~~, backward and forward, write the same bytes as the explicit locators; each refusal leaves every file unchanged. A loop through an existing task that the draft also creates is now refused. One case stays refused by design: a fan-out of existing tasks owning a forward reference (local_ref_unproven).
3. Settled cards: a matrix of drafts compares each DEPENDS ON row with the committed line, with a later drop and the BLOCKS row.
4. dependent_in_draft / dependent_draft_item: JSON and terminal, onto a draft task and a vault task.
5. resolved_span: blank-line task, list bullet, and a line with modifiers.
6. Graph: one scan per unchanged note; bob-cli-12j is closed with counts and timings. All latency budgets are met and no lane regressed by more than 20%.
7. born-together tests: no [fresh::] stamp from a later * or a same-batch drop; %f and %f0 on the task's own line still stamp.
8. Docs: docs/capture.md and docs/reference/json-capture.md. just docs-check passes.
9. Mac: a new project's relationship rows name their owner, and the pill reads dependent_in_draft.
Checks: bob-cli just check exit 0 (10,075 library and 5,389 CLI tests among them). bob-mac-capture just portable-check (3,754 tests) and just docs-check pass, and the macOS targets build and type-check in a scratch copy on the mac.
Scripts/macos-ci-check passed on the final Mac files (run 51060269804: tests, bundle, launch, and install). Found on the way: bob-cli-12s (the Mac docs check writes master's bob into the caller's cargo target).

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [bob-cli-11x.1](bob-cli-11x.1.md) | Fail closed on list-bullet directive errors | ✓ closed | small | 2026-12-21 | 1 | 1 |
| [bob-cli-11x.2](bob-cli-11x.2.md) | Born-together correctness and graph caching | ✓ closed | medium | 2026-12-21 | 1 | 1 |
| [bob-cli-11x.3](bob-cli-11x.3.md) | Draft-local tokens, blank-line ^id, and draft diagnostics | ✓ closed | medium | 2026-12-21 | 1 | 1 |
| [bob-cli-11x.4](bob-cli-11x.4.md) | Execute backward draft edges | ✓ closed | medium | 2026-12-21 | 1 | 1 |
| [bob-cli-11x.5](bob-cli-11x.5.md) | Draft-aware capture-complete | ✓ closed | medium | 2026-12-21 | 1 | 1 |
| [bob-cli-11x.6](bob-cli-11x.6.md) | Forward draft edges, link deferral, and user docs | ✓ closed | medium | 2026-12-21 | 1 | 1 |
| [bob-cli-11x.7](bob-cli-11x.7.md) | Mac In this capture picker, single-undo splice, spans, previews | ✓ closed | medium | 2026-12-21 | 1 | 1 |
| [bob-cli-11x.8](bob-cli-11x.8.md) | Project-note bullet dependency parity | ✓ closed | large | 2026-12-21 | 1 | 0 |

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-11x: Same-capture dependencies with &- and &^id [closed]"]
    n1["bob-cli-11x.1: Fail closed on list-bullet directive errors [closed]"]
    n2["bob-cli-11x.2: Born-together correctness and graph caching [closed]"]
    n3["bob-cli-11x.3: Draft-local tokens, blank-line ^id, and draft diagnostics [closed]"]
    n4["bob-cli-11x.4: Execute backward draft edges [closed]"]
    n5["bob-cli-11x.5: Draft-aware capture-complete [closed]"]
    n6["bob-cli-11x.6: Forward draft edges, link deferral, and user docs [closed]"]
    n7["bob-cli-11x.7: Mac In this capture picker, single-undo splice, spans, previews [closed]"]
    n8["bob-cli-11x.8: Project-note bullet dependency parity [closed]"]
    n9["bob-cli-11x.8.1: Dependencies and relations on project-note task bullets [closed]"]
    n10["bob-cli-11x.8.1.1: Identify the project task that owns each modifier [closed]"]
    n11["bob-cli-11x.8.1.2: Resolve project rows in the shared draft graph [closed]"]
    n12["bob-cli-11x.8.1.3: Stage project residents and write dependency edges [closed]"]
    n13["bob-cli-11x.8.1.4: Settle individual project links, offers and previews [closed]"]
    n14["bob-cli-11x.8.1.5: Apply project task relations and their label effects [closed]"]
    n15["bob-cli-11x.8.1.6: Complete project relationships and publish the contract [closed]"]
    n0 --> n1
    n0 --> n2
    n0 --> n3
    n0 --> n4
    n0 --> n5
    n0 --> n6
    n0 --> n7
    n0 --> n8
    n8 --> n9
    n9 --> n10
    n9 --> n11
    n9 --> n12
    n9 --> n13
    n9 --> n14
    n9 --> n15
    n1 -.-> n3
    n2 -.-> n4
    n3 -.-> n4
    n3 -.-> n5
    n4 -.-> n6
    n5 -.-> n7
    n5 -.-> n8
    n6 -.-> n7
    n6 -.-> n8
    n10 -.-> n11
    n11 -.-> n12
    n12 -.-> n13
    n13 -.-> n14
    n14 -.-> n15
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-11x.1](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-11x.1/README.md) | [bob-cli-11x.1](bob-cli-11x.1.md) | 1 |
| [bbugyi200.athena.bob-cli-11x.2](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-11x.2/README.md) | [bob-cli-11x.2](bob-cli-11x.2.md) | 1 |
| [bbugyi200.athena.bob-cli-11x.3](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-11x.3/README.md) | [bob-cli-11x.3](bob-cli-11x.3.md) | 1 |
| [bbugyi200.athena.bob-cli-11x.4](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-11x.4/README.md) | [bob-cli-11x.4](bob-cli-11x.4.md) | 1 |
| [bbugyi200.athena.bob-cli-11x.5](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-11x.5/README.md) | [bob-cli-11x.5](bob-cli-11x.5.md) | 1 |
| [bbugyi200.athena.bob-cli-11x.6](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-11x.6.md) | [bob-cli-11x.6](bob-cli-11x.6.md) | 1 |
| [bbugyi200.athena.bob-cli-11x.7](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-11x.7.md) | [bob-cli-11x.7](bob-cli-11x.7.md) | 1 |
| [bbugyi200.athena.bob-cli-11x.8](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-11x.8.md) | [bob-cli-11x.8](bob-cli-11x.8.md) | 0 |
| [bbugyi200.athena.bob-cli-11x.8.1.1](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-11x.8.1.1/README.md) | [bob-cli-11x.8.1.1](bob-cli-11x.8.1.1.md) | 1 |
| [bbugyi200.athena.bob-cli-11x.8.1.2](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-11x.8.1.2/README.md) | [bob-cli-11x.8.1.2](bob-cli-11x.8.1.2.md) | 1 |
| [bbugyi200.athena.bob-cli-11x.8.1.3](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-11x.8.1.3/README.md) | [bob-cli-11x.8.1.3](bob-cli-11x.8.1.3.md) | 1 |
| [bbugyi200.athena.bob-cli-11x.8.1.4](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-11x.8.1.4/README.md) | [bob-cli-11x.8.1.4](bob-cli-11x.8.1.4.md) | 1 |
| [bbugyi200.athena.bob-cli-11x.8.1.5](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-11x.8.1.5/README.md) | [bob-cli-11x.8.1.5](bob-cli-11x.8.1.5.md) | 1 |
| [bbugyi200.athena.bob-cli-11x.8.1.6](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-11x.8.1.6/README.md) | [bob-cli-11x.8.1.6](bob-cli-11x.8.1.6.md) | 1 |
| [bbugyi200.athena.bob-cli-11x.8.1.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-11x.8.1.land.md) | [bob-cli-11x.8.1](bob-cli-11x.8.1.md) | 2 |
| [bbugyi200.athena.bob-cli-11x.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-11x.land.md) | [bob-cli-11x](README.md) | 3 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`c3725ff`](https://github.com/bobs-org/bob-cli/commit/c3725ff3d95e9ff334f655c4475e779476d210b4) | fix(capture): settle same-capture dependency state | [bob-cli-11x.2](bob-cli-11x.2.md) | 2026-12-21 08:55:50 EST |
| bob-cli | [`caaddf0`](https://github.com/bobs-org/bob-cli/commit/caaddf0b722c85177737bb80ddf8e276cbbf5c29) | fix(capture): refuse unknown, unfinished, and repeated item directives on list bullets | [bob-cli-11x.1](bob-cli-11x.1.md) | 2026-12-21 09:09:10 EST |
| bob-cli | [`3a27186`](https://github.com/bobs-org/bob-cli/commit/3a27186673ec27e73a64b63aafb8eff03806a7af) | feat(capture): add draft-grammar refs with DraftRef targets and local\_ref diagnostics | [bob-cli-11x.3](bob-cli-11x.3.md) | 2026-12-21 14:18:59 EST |
| bob-cli | [`f20b648`](https://github.com/bobs-org/bob-cli/commit/f20b648b08309465a0b4ccd6cdb90205c91dd3ef) | feat(capture): add draft-aware completion candidates | [bob-cli-11x.5](bob-cli-11x.5.md) | 2026-12-21 16:13:17 EST |
| bob-cli | [`9921b5d`](https://github.com/bobs-org/bob-cli/commit/9921b5d7e78fc8be30fb69a14c3bd0c73eb0ad86) | feat(capture)!: resolve backward draft edges in batch planner | [bob-cli-11x.4](bob-cli-11x.4.md) | 2026-12-21 17:13:18 EST |
| bob-cli | [`3f8c093`](https://github.com/bobs-org/bob-cli/commit/3f8c0935b1fcc0a6e817149830512df6c33869af) | feat(capture)!: resolve forward draft-local edges in Pass 2 | [bob-cli-11x.6](bob-cli-11x.6.md) | 2026-12-21 18:40:04 EST |
| bob-cli | [`e94d406`](https://github.com/bobs-org/bob-cli/commit/e94d406ed2f66b0663afafe7bad1e626d27499a5) | feat(capture): give project task rows their own relationship modifiers | [bob-cli-11x.8.1.1](bob-cli-11x.8.1.1.md) | 2026-12-21 20:24:22 EST |
| bob-cli | [`7b06d79`](https://github.com/bobs-org/bob-cli/commit/7b06d795069bcaabc84a9b6ff8fe1c79f5628325) | feat(capture): resolve draft references to and from project tasks | [bob-cli-11x.8.1.2](bob-cli-11x.8.1.2.md) | 2026-12-21 22:28:45 EST |
| bob-cli | [`9e69e91`](https://github.com/bobs-org/bob-cli/commit/9e69e910129d8934d9add11bb39b5d06537cda10) | feat(capture): write dependency edges for project task rows | [bob-cli-11x.8.1.3](bob-cli-11x.8.1.3.md) | 2026-12-22 00:02:51 EST |
| bob-mac-capture | [`bob-mac-capture@5fbaf5f`](https://github.com/bobs-org/bob-mac-capture/commit/5fbaf5fe37e39fdbc462655ebf8260d7f4c6d17a) | feat(capture): add In this capture picker rows for draft dependencies | [bob-cli-11x.7](bob-cli-11x.7.md) | 2026-12-22 00:57:27 EST |
| bob-cli | [`d160f5b`](https://github.com/bobs-org/bob-cli/commit/d160f5b6914fc8b73d288a4c9b593a07ce520031) | feat(capture): settle links and offers of project task rows | [bob-cli-11x.8.1.4](bob-cli-11x.8.1.4.md) | 2026-12-22 01:32:35 EST |
| bob-cli | [`53dada3`](https://github.com/bobs-org/bob-cli/commit/53dada3ff55fafaa6d352e2a9bb994482965ac88) | feat(capture): apply relations of project task rows with their effects | [bob-cli-11x.8.1.5](bob-cli-11x.8.1.5.md) | 2026-12-22 04:02:52 EST |
| bob-cli | [`70f7281`](https://github.com/bobs-org/bob-cli/commit/70f7281d697ea0ba910fc65c4ee3353d5a141842) | feat(capture): link the tasks of a new project from the pickers | [bob-cli-11x.8.1.6](bob-cli-11x.8.1.6.md) | 2026-12-22 05:08:16 EST |
| bob-cli | [`2bd48e3`](https://github.com/bobs-org/bob-cli/commit/2bd48e365ecf257849a51ce817e213e47a4e6ee7) | feat(capture): name the task on each relationship line of a project | [bob-cli-11x.8.1](bob-cli-11x.8.1.md) | 2026-12-22 06:09:23 EST |
| bob-cli--plans | [`bob-cli--plans@49007e4`](https://github.com/bobs-org/bob-cli--plans/commit/49007e489d99375315cc2f3c57f7aa8931ceb00e) | chore(plans): mark the project bullet relationships epic done | [bob-cli-11x.8.1](bob-cli-11x.8.1.md) | 2026-12-22 06:10:19 EST |
| bob-cli | [`684995b`](https://github.com/bobs-org/bob-cli/commit/684995b7835dffde2ccf8b892f8430c10bdc365b) | fix(capture): close the remaining same-capture dependency gaps | [bob-cli-11x](README.md) | 2026-12-22 08:59:44 EST |
| bob-mac-capture | [`bob-mac-capture@73bb5e6`](https://github.com/bobs-org/bob-mac-capture/commit/73bb5e6f0bb946e6af78f043ccc6ec8ee51bb463) | feat(capture): name the task that owns each relationship row of a project | [bob-cli-11x](README.md) | 2026-12-22 09:00:35 EST |
| bob-cli--plans | [`bob-cli--plans@1a9877c`](https://github.com/bobs-org/bob-cli--plans/commit/1a9877cf7b4fc017af33857cbd808aa22623a14e) | chore(plans): mark same\_capture\_dependencies done | [bob-cli-11x](README.md) | 2026-12-22 09:01:15 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-11x.3][1] | Need parent epic phases, decisions, and what earlier phases landed | 1 |
| read-by | [agent:bob-cli-11x.4][2] | epic context for backward edges | 1 |
| read-by | [agent:bob-cli-11x.8.1.1][3] | Need epic decisions | 1 |
| read-by | [agent:bob-cli-11x.8.1.land--code][4] | Confirm the parent stays open | 1 |
| read-by | [agent:bob-cli-11y.land][5] | Check whether draft rows are specified for the Closed scope | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-11x.3/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-11x.4/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-11x.8.1.1/README.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-11x.8.1.land.md
[5]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-11y.land/README.md

<!-- sase:referenced-by:end -->
