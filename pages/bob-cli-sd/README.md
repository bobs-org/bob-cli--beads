# Bead: bob-cli-sd — Closing labels that move dependents

[Bead Pages](../README.md) / bob-cli-sd

**Status:** ✓ closed · **Resolution:** done · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.1ic](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.1ic.md) · **Assignee:** `bob-cli-sd.land`
**Created:** 2026-11-30 13:04:36 EST · **Closed:** 2026-12-02 07:10:53 EST
**Plan:** [202611/closing\_labels\_move\_dependents.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202611/closing_labels_move_dependents.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202611/closing_labels_move_dependents.md][1] | derived from the plan's `bead_id:` frontmatter field |

_Plus 3 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--plans/blob/main/202611/closing_labels_move_dependents.md

<!-- sase:links:end -->

## Description

Let a configured cancel or complete relation label hand the source task's open dependents to the target before the source closes, record every move on the closed source as a frozen MOVED line, and enable it for superseded by, implemented by, and verified by.

## Notes

[2026-11-30T20:00:40Z · bob-cli-s8.3.1.land] DISCOVERED ISSUE: Proposed by bob-cli-s8.3.1.4 note #2 and independently reproduced by bob-cli-s8.3.1.land on 392d62ed. aeb79b84 (phase bob-cli-sd.1) changed docs/README.md contract-table text without tools/docs/tests/test_contracts.py README_TABLE_SHA256. Focused uv pytest test_readme_table_matches_original_contract_index_snapshot fails: actual b312ee997621c35207ee87fef793c1b911cc5959ee1c56b0456df809bd187b55, expected cdb8f61718143f1225f9b30927e8b6347fea00620b67f32a6be024ba1c9e3b2c. Restore a meaningful contract-table assertion/baseline during this epic. Corroborated duplicate bob-cli-hs after its close; no new task.

[2026-12-01T15:29:19Z · bob-cli-sd.5.1.land] DISCOVERED ISSUE: bob-cli-sd.5.1.land audited glossary:task-relation via sase memory read on 2026-12-01. It contains three consecutive explanations of dependents: move / frozen MOVED records, beginning "For a cancel or complete label configured", "When a configured cancel or complete label carries", and "Configured close labels can also use". git log names aad4cf3b, a5493a3a, and 26388abd as its three latest moving-label edits, so this belongs to the active parent epic and its bob-cli-sd.10 memory scope. /sase_new_task search and the last-week task sweep found no semantic duplicate: bob-cli-ar covers duplicated title metadata; bob-cli-bu covers missing hide/rename vocabulary, not these repeated feature paragraphs. No new task created. Parent enable/land should reconcile this through /sase_memory_write under the already accepted memory_glossary_task_relation decision; the capture repair does not edit memory.

[2026-12-02T04:59:33Z · bob-cli-s9.16.1.land] DISCOVERED ISSUE (from bob-cli-s9.16.1 landing, proposed by bob-cli-s9.16.1.6 note #2): e8349148 (phase bob-cli-sd.10) rewrote sase/memory/glossary/task-relation.md (reconciling the three dependents-move paragraphs) but did not regenerate docs/reference/glossary.md, so bob-cli docs-check fails 'out of date: docs/reference/glossary.md (run just docs-gen)' at b46d23a9; bob-plugins npm run docs:check with BOB_CLI_DIR fails the same way. Reproduced by the s9.16.1 land agent: uv run --project tools/docs bob-docs gen changes only docs/reference/glossary.md (+7/-15, exactly the task-relation paragraph). The sd landing should run just docs-gen and commit the regenerated glossary. No new task created.

[2026-12-02T11:37:50Z · bob-cli-sd.land] LANDING TRIAGE (bob-cli-sd.land): PROPOSED FOLLOW-UP outcomes. (1) bob-cli-sd.1 note #1 docs-check published-URL /idle-agenda/ gate: duplicate of bob-cli-sc (closed fixed 2026-12-01); +1 recorded for provenance (stale window, no reopen). (2) bob-cli-sd.2 note #1 README contract-table hash: declined as resolved; 8f6d648e (bob-cli-s8.6) refreshed the snapshot, test_readme_table_matches_original_contract_index_snapshot passes on 6dc6c9f3, and epic note #1 already corroborated bob-cli-hs. (3) bob-cli-sd.3 note #1 september_shaped_vault_finishes_fast wall-clock flake: duplicate of ready bob-cli-gz; +1 recorded (now +5). (4) bob-cli-sd.10 note #2 bare-id dependsOn: NOT a separate task; caused by this epic's label path (src/native/dependent_moves/policy.rs apply_label_repoint rebuilds [dependsOn::] from task_dependencies::dependency_id instead of each kept target's existing [id::], and drops R4 unresolved-link breadcrumbs), violating MD4 and invariant 1. Remaining epic work, planned as a lander tale that closes this epic. Epic notes #1-#3 verified resolved: README hash fixed (8f6d648e), glossary triplication reconciled (e8349148), glossary.md regenerated (a218a177; bob-docs gen shows no drift at 6dc6c9f3). sd.4 dead_code allowance handoff done (no allow(dead_code) left in src/native/dependent_moves).

[2026-12-02T12:10:53Z · bob-cli-sd.land] All ten phases closed (sd.1 contract through sd.10 enable). Landing triage on epic note #4 stands: bob-cli-gz +1, bob-cli-sc +1, README-hash declined (8f6d648e), notes #1–#3 resolved (README hash, glossary triplication, glossary.md regen). Integration review: post-epic task-anatomy, clip-site, preview-row, cache, and bob-plugins shared-config-snapshot already handle MOVED and long-form labels; no extra changes.

Lander tale plan:202612/land_moving_close_dependson_ids.md: shared R1/R4 rebuild (`projected_dependency_id` + `rebuild_depends_on_ids` in rewrite.rs) used by apply_label_repoint and merge repoint_dependents. Moved dependents keep each target's existing `[id::]` (not synthesized `note__block`); extra-prereq bare ids preserved; MERGE keeps R4 breadcrumbs while any link is unresolved; LABEL classification still stays on unresolved/ambiguous. Vector runner now expects post-image `task_id`; vectors.json untouched. Docs MD3 moves row and MD4 step 2: rebuild `[dependsOn::]` as reconcile R1/R4 would. No Cargo.toml/CHANGELOG.md; no memory edits.

Verification: cargo fmt --all -- --check passed. `just docs-gen && just docs-check` passed (pre-existing word-budget warning docs/develop/plugins/validation.md 8866/8000, also on clean base). `cargo test --lib native::dependent_moves` 43 passed. CLI: moving_close_onto_bare_id_target_is_reconcile_noop, moving_close_preserves_extra_prerequisite_bare_id, moving_relate_onto_bare_id_target_is_reconcile_noop, merge_into_bare_id_destination_is_reconcile_noop, moving_close_is_reconcile_noop_and_moved_is_history_only passed.

`just check` did not go green: clippy -D fails on HEAD-pre-existing capture_language files this tale did not touch (close_log.rs collapsible-if, editor_parse.rs question-mark, editor_pomodoro.rs needless-borrow). `cargo test --lib` then 8715 passed / 3 failed, all three also fail on clean HEAD in isolation (alias_tip `"x foo %"`, move_bullet `%c` draft, rewrite backslash alias). Recorded as DISCOVERED ISSUE on in-progress epic bob-cli-sr; not this tale's work (plan analogue: clean-base gate failure is a note). Known flake september_shaped_vault_finishes_fast skipped (bob-cli-gz).

`sase bead epic-symbols bob-cli-sd`: none. `just symvision`: no recipe. Epic plan status set to done. No parent_bead.

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [bob-cli-sd.1](bob-cli-sd.1.md) | Docs contract and shared vectors for moving closes | ✓ closed | medium | 2026-11-30 | 1 | 1 |
| [bob-cli-sd.10](bob-cli-sd.10.md) | Enable moving labels in chezmoi and verify end to end | ✓ closed | small | 2026-11-30 | 1 | 2 |
| [bob-cli-sd.2](bob-cli-sd.2.md) | Long-form close labels in Rust config and label surfaces | ✓ closed | medium | 2026-11-30 | 1 | 1 |
| [bob-cli-sd.3](bob-cli-sd.3.md) | MOVED managed line in Rust grammar and registry | ✓ closed | medium | 2026-11-30 | 1 | 1 |
| [bob-cli-sd.4](bob-cli-sd.4.md) | Shared dependent-move planner extracted from task merge | ✓ closed | large | 2026-11-30 | 0 | 0 |
| [bob-cli-sd.5](bob-cli-sd.5.md) | Capture composes moving closes before cancel and complete | ✓ closed | large | 2026-11-30 | 1 | 0 |
| [bob-cli-sd.6](bob-cli-sd.6.md) | bob task relate explicit relation gesture command | ✓ closed | large | 2026-11-30 | 1 | 0 |
| [bob-cli-sd.7](bob-cli-sd.7.md) | Mac Capture presents moving closes | ✓ closed | small | 2026-11-30 | 1 | 0 |
| [bob-cli-sd.8](bob-cli-sd.8.md) | MOVED line across Obsidian recognisers and chips | ✓ closed | medium | 2026-11-30 | 1 | 2 |
| [bob-cli-sd.9](bob-cli-sd.9.md) | Obsidian config, cue, and bob task relate delegation | ✓ closed | large | 2026-11-30 | 1 | 0 |

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-sd: Closing labels that move dependents [closed]"]
    n1["bob-cli-sd.1: Docs contract and shared vectors for moving closes [closed]"]
    n2["bob-cli-sd.10: Enable moving labels in chezmoi and verify end to end [closed]"]
    n3["bob-cli-sd.2: Long-form close labels in Rust config and label surfaces [closed]"]
    n4["bob-cli-sd.3: MOVED managed line in Rust grammar and registry [closed]"]
    n5["bob-cli-sd.4: Shared dependent-move planner extracted from task merge [closed]"]
    n6["bob-cli-sd.4.1: Shared dependent-move planner [closed]"]
    n7["bob-cli-sd.4.1.1: Extract the dependency move core without changing merge [closed]"]
    n8["bob-cli-sd.4.1.2: Implement moving-label planning and frozen MOVED records [closed]"]
    n9["bob-cli-sd.4.1.3: Complete rule vectors and prove planner invariants [closed]"]
    n10["bob-cli-sd.5: Capture composes moving closes before cancel and complete [closed]"]
    n11["bob-cli-sd.5.1: Complete capture moving-close composition and previews [closed]"]
    n12["bob-cli-sd.5.1.1: Compose dependent moves before capture closes [closed]"]
    n13["bob-cli-sd.5.1.2: Render moved dependents and final task blocks [closed]"]
    n14["bob-cli-sd.5.1.3: Add note-local moving-close completion estimates [closed]"]
    n15["bob-cli-sd.5.1.4: Prove capture moving-close invariants and update its docs [closed]"]
    n16["bob-cli-sd.6: bob task relate explicit relation gesture command [closed]"]
    n17["bob-cli-sd.6.1: Ship bob task relate through capture's shared relation planner [closed]"]
    n18["bob-cli-sd.6.1.1: Expose capture relation batch planning and guarded write inputs [closed]"]
    n19["bob-cli-sd.6.1.2: Ship the transactional relate CLI, completion, and documentation [closed]"]
    n20["bob-cli-sd.7: Mac Capture presents moving closes [closed]"]
    n21["bob-cli-sd.8: MOVED line across Obsidian recognisers and chips [closed]"]
    n22["bob-cli-sd.9: Obsidian config, cue, and bob task relate delegation [closed]"]
    n23["bob-cli-sd.9.1: Delegate Obsidian moving relation closes to bob [closed]"]
    n24["bob-cli-sd.9.1.1: Parse moving closing-label policies in both plugin consumers [closed]"]
    n25["bob-cli-sd.9.1.2: Supply the task-relate bridge and disk-based Undo snapshots [closed]"]
    n26["bob-cli-sd.9.1.3: Show moving-close consequences and confirmation state [closed]"]
    n27["bob-cli-sd.9.1.4: Complete moving-label delegation and integration coverage [closed]"]
    n0 --> n1
    n0 --> n2
    n0 --> n3
    n0 --> n4
    n0 --> n5
    n5 --> n6
    n6 --> n7
    n6 --> n8
    n6 --> n9
    n0 --> n10
    n10 --> n11
    n11 --> n12
    n11 --> n13
    n11 --> n14
    n11 --> n15
    n0 --> n16
    n16 --> n17
    n17 --> n18
    n17 --> n19
    n0 --> n20
    n0 --> n21
    n0 --> n22
    n22 --> n23
    n23 --> n24
    n23 --> n25
    n23 --> n26
    n23 --> n27
    n1 -.-> n3
    n1 -.-> n4
    n1 -.-> n21
    n3 -.-> n10
    n4 -.-> n5
    n5 -.-> n10
    n7 -.-> n8
    n8 -.-> n9
    n10 -.-> n2
    n10 -.-> n16
    n10 -.-> n20
    n12 -.-> n13
    n12 -.-> n15
    n13 -.-> n15
    n14 -.-> n15
    n16 -.-> n2
    n16 -.-> n22
    n18 -.-> n19
    n20 -.-> n2
    n21 -.-> n2
    n21 -.-> n22
    n22 -.-> n2
    n24 -.-> n25
    n25 -.-> n26
    n26 -.-> n27
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-sd.1](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-sd.1/README.md) | [bob-cli-sd.1](bob-cli-sd.1.md) | 1 |
| [bbugyi200.athena.bob-cli-sd.10](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-sd.10.md) | [bob-cli-sd.10](bob-cli-sd.10.md) | 2 |
| [bbugyi200.athena.bob-cli-sd.2](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-sd.2/README.md) | [bob-cli-sd.2](bob-cli-sd.2.md) | 1 |
| [bbugyi200.athena.bob-cli-sd.3](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-sd.3/README.md) | [bob-cli-sd.3](bob-cli-sd.3.md) | 1 |
| [bbugyi200.athena.bob-cli-sd.4.1.1](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-sd.4.1.1.md) | [bob-cli-sd.4.1.1](bob-cli-sd.4.1.1.md) | 1 |
| [bbugyi200.athena.bob-cli-sd.4.1.2](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-sd.4.1.2/README.md) | [bob-cli-sd.4.1.2](bob-cli-sd.4.1.2.md) | 1 |
| [bbugyi200.athena.bob-cli-sd.4.1.3](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-sd.4.1.3.md) | [bob-cli-sd.4.1.3](bob-cli-sd.4.1.3.md) | 1 |
| [bbugyi200.athena.bob-cli-sd.4.1.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-sd.4.1.land/README.md) | [bob-cli-sd.4.1](bob-cli-sd.4.1.md) | 4 |
| [bbugyi200.athena.bob-cli-sd.5](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-sd.5.md) | [bob-cli-sd.5](bob-cli-sd.5.md) | 0 |
| [bbugyi200.athena.bob-cli-sd.5.1.1](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-sd.5.1.1/README.md) | [bob-cli-sd.5.1.1](bob-cli-sd.5.1.1.md) | 1 |
| [bbugyi200.athena.bob-cli-sd.5.1.2](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-sd.5.1.2/README.md) | [bob-cli-sd.5.1.2](bob-cli-sd.5.1.2.md) | 1 |
| [bbugyi200.athena.bob-cli-sd.5.1.3](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-sd.5.1.3/README.md) | [bob-cli-sd.5.1.3](bob-cli-sd.5.1.3.md) | 1 |
| [bbugyi200.athena.bob-cli-sd.5.1.4](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-sd.5.1.4.md) | [bob-cli-sd.5.1.4](bob-cli-sd.5.1.4.md) | 1 |
| [bbugyi200.athena.bob-cli-sd.5.1.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-sd.5.1.land.md) | [bob-cli-sd.5.1](bob-cli-sd.5.1.md) | 2 |
| [bbugyi200.athena.bob-cli-sd.6](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-sd.6.md) | [bob-cli-sd.6](bob-cli-sd.6.md) | 0 |
| [bbugyi200.athena.bob-cli-sd.6.1.1](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-sd.6.1.1.md) | [bob-cli-sd.6.1.1](bob-cli-sd.6.1.1.md) | 1 |
| [bbugyi200.athena.bob-cli-sd.6.1.2](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-sd.6.1.2.md) | [bob-cli-sd.6.1.2](bob-cli-sd.6.1.2.md) | 1 |
| [bbugyi200.athena.bob-cli-sd.6.1.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-sd.6.1.land.md) | [bob-cli-sd.6.1](bob-cli-sd.6.1.md) | 1 |
| [bbugyi200.athena.bob-cli-sd.7](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-sd.7.md) | [bob-cli-sd.7](bob-cli-sd.7.md) | 0 |
| [bbugyi200.athena.bob-cli-sd.8](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-sd.8/README.md) | [bob-cli-sd.8](bob-cli-sd.8.md) | 2 |
| [bbugyi200.athena.bob-cli-sd.9](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-sd.9.md) | [bob-cli-sd.9](bob-cli-sd.9.md) | 0 |
| [bbugyi200.athena.bob-cli-sd.9.1.1](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-sd.9.1.1/README.md) | [bob-cli-sd.9.1.1](bob-cli-sd.9.1.1.md) | 1 |
| [bbugyi200.athena.bob-cli-sd.9.1.2](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-sd.9.1.2/README.md) | [bob-cli-sd.9.1.2](bob-cli-sd.9.1.2.md) | 2 |
| [bbugyi200.athena.bob-cli-sd.9.1.3](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-sd.9.1.3.md) | [bob-cli-sd.9.1.3](bob-cli-sd.9.1.3.md) | 1 |
| [bbugyi200.athena.bob-cli-sd.9.1.4](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-sd.9.1.4/README.md) | [bob-cli-sd.9.1.4](bob-cli-sd.9.1.4.md) | 2 |
| [bbugyi200.athena.bob-cli-sd.9.1.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-sd.9.1.land.md) | [bob-cli-sd.9.1](bob-cli-sd.9.1.md) | 2 |
| [bbugyi200.athena.bob-cli-sd.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-sd.land.md) | [bob-cli-sd](README.md) | 2 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`aeb79b8`](https://github.com/bobs-org/bob-cli/commit/aeb79b84426fb041505d55967a164ab279191846) | docs(relations): contract closing labels that move dependents | [bob-cli-sd.1](bob-cli-sd.1.md) | 2026-11-30 13:28:38 EST |
| bob-cli | [`aad4cf3`](https://github.com/bobs-org/bob-cli/commit/aad4cf3bf158e998fa13872ef286d51b4166f8fa) | feat(relations): support dependent-moving close labels | [bob-cli-sd.2](bob-cli-sd.2.md) | 2026-11-30 13:59:19 EST |
| bob-cli | [`a5493a3`](https://github.com/bobs-org/bob-cli/commit/a5493a3a79022fe21707476279d1acf2c3758e4b) | feat(task-deps): add frozen MOVED line parser, formatter, and slot | [bob-cli-sd.3](bob-cli-sd.3.md) | 2026-11-30 13:59:45 EST |
| bob-cli | [`26388ab`](https://github.com/bobs-org/bob-cli/commit/26388abdd27eef999f5bba8652756a023820634b) | docs(task-relations): document MOVED relation records | [bob-cli-sd.8](bob-cli-sd.8.md) | 2026-11-30 14:33:13 EST |
| bob-plugins | [`bob-plugins@9569c9e`](https://github.com/bobs-org/bob-plugins/commit/9569c9e0ad97d478e6eeb866dbfb311fe0141fe9) | feat(plugins): support frozen MOVED lines | [bob-cli-sd.8](bob-cli-sd.8.md) | 2026-11-30 14:33:49 EST |
| bob-cli | [`7266182`](https://github.com/bobs-org/bob-cli/commit/72661824c4e98edb5d55e32e84ae38dda3bfd02b) | refactor(task-merge): extract shared dependent-move planner | [bob-cli-sd.4.1.1](bob-cli-sd.4.1.1.md) | 2026-11-30 19:38:26 EST |
| bob-cli | [`a831177`](https://github.com/bobs-org/bob-cli/commit/a831177ce432fc75949afa3d814f3c12e70556ed) | feat(dependent-moves): implement moving-label planning and frozen MOVED records | [bob-cli-sd.4.1.2](bob-cli-sd.4.1.2.md) | 2026-11-30 20:42:38 EST |
| bob-cli | [`7c1e3a1`](https://github.com/bobs-org/bob-cli/commit/7c1e3a18044ce6a832d3beb2b5f222f411651a1c) | test(dependent-moves): complete rule vector coverage | [bob-cli-sd.4.1.3](bob-cli-sd.4.1.3.md) | 2026-11-30 22:00:23 EST |
| bob-cli | [`713503d`](https://github.com/bobs-org/bob-cli/commit/713503d335a3a17f161231276220ab8f67e288e9) | fix(dependent-moves): repair stayed reports, inverse mirrors, and canonical indent | [bob-cli-sd.4.1](bob-cli-sd.4.1.md) | 2026-11-30 22:59:40 EST |
| bob-cli | [`c207dda`](https://github.com/bobs-org/bob-cli/commit/c207dda5f5ada0225c9abc13722a2236d1634651) | fix(completion): suppress vault-cache writes during completion providers | [bob-cli-sd.4.1](bob-cli-sd.4.1.md) | 2026-11-30 23:17:01 EST |
| bob-cli | [`1d05649`](https://github.com/bobs-org/bob-cli/commit/1d05649ca98d75a6a2c6e753824dc59ef2b952a5) | test(dependent-moves): cover mirror and stayed-identity landing gaps | [bob-cli-sd.4.1](bob-cli-sd.4.1.md) | 2026-12-01 06:58:49 EST |
| bob-cli--plans | [`bob-cli--plans@4afb8ff`](https://github.com/bobs-org/bob-cli--plans/commit/4afb8ff8f8ac21fc56afcf0a6e1eb86bf8825d4b) | docs(plans): mark shared dependent-move planner epic done | [bob-cli-sd.4.1](bob-cli-sd.4.1.md) | 2026-12-01 06:59:22 EST |
| bob-cli | [`78c9265`](https://github.com/bobs-org/bob-cli/commit/78c9265bb820589f281e2ed7f689340f1151edbd) | feat(capture): compose label-policy dependent moves before close | [bob-cli-sd.5.1.1](bob-cli-sd.5.1.1.md) | 2026-12-01 07:43:50 EST |
| bob-cli | [`733c227`](https://github.com/bobs-org/bob-cli/commit/733c22766b792f3f2126cc5b7bbb6e5bf2223f5d) | feat(capture): render moved dependents and final task blocks | [bob-cli-sd.5.1.2](bob-cli-sd.5.1.2.md) | 2026-12-01 08:16:08 EST |
| bob-cli | [`9dae9e6`](https://github.com/bobs-org/bob-cli/commit/9dae9e68cea119d6aeb92e99bb4f3e912d3cfcd4) | feat(capture-complete): estimate dependents moved by moving close labels | [bob-cli-sd.5.1.3](bob-cli-sd.5.1.3.md) | 2026-12-01 08:26:15 EST |
| bob-cli | [`125ba7f`](https://github.com/bobs-org/bob-cli/commit/125ba7fce9e8f9f6eae184b8a85ab3939c7d1b66) | test(capture): prove moving-close invariants | [bob-cli-sd.5.1.4](bob-cli-sd.5.1.4.md) | 2026-12-01 10:21:26 EST |
| bob-cli | [`8df1f58`](https://github.com/bobs-org/bob-cli/commit/8df1f580f67ffee3fc359f01a972de6d76cc2e78) | fix(capture): repair moving-close cross-note ordering and final report lines | [bob-cli-sd.5.1](bob-cli-sd.5.1.md) | 2026-12-01 11:33:07 EST |
| bob-cli--plans | [`bob-cli--plans@6c3fee7`](https://github.com/bobs-org/bob-cli--plans/commit/6c3fee7bd68f49379be7cbb88f9d3f77bfda35df) | docs(plans): mark moving-close composition and landing repair done | [bob-cli-sd.5.1](bob-cli-sd.5.1.md) | 2026-12-01 11:33:58 EST |
| bob-cli | [`39fb71c`](https://github.com/bobs-org/bob-cli/commit/39fb71cb902ad04d7ef960cb2df1cca19957cbd5) | feat(capture): expose crate-internal relate planner adapter | [bob-cli-sd.6.1.1](bob-cli-sd.6.1.1.md) | 2026-12-01 12:45:13 EST |
| bob-cli | [`c56a120`](https://github.com/bobs-org/bob-cli/commit/c56a1203209e063ad6ca936a1db7ff5ab3f63145) | feat(tasks): add transactional task relate command | [bob-cli-sd.6.1.2](bob-cli-sd.6.1.2.md) | 2026-12-01 14:54:20 EST |
| bob-cli | [`7963364`](https://github.com/bobs-org/bob-cli/commit/79633645cceb0b8933811dfab8827f936bbe63af) | fix(tasks): repair task relate input, reporting, and landing tests | [bob-cli-sd.6.1](bob-cli-sd.6.1.md) | 2026-12-01 16:47:15 EST |
| bob-plugins | [`bob-plugins@0c6e093`](https://github.com/bobs-org/bob-plugins/commit/0c6e0935692766a4239f498426683fac7a6f54ca) | feat(plugins): parse moving closing-label policies with fail-closed guard | [bob-cli-sd.9.1.1](bob-cli-sd.9.1.1.md) | 2026-12-01 17:02:00 EST |
| bob-cli | [`7a8834c`](https://github.com/bobs-org/bob-cli/commit/7a8834c7df0e347bb2c41b50d1618ca9fc5b1065) | feat(tasks): emit planned\_paths and write\_images on task relate JSON | [bob-cli-sd.9.1.2](bob-cli-sd.9.1.2.md) | 2026-12-01 17:48:58 EST |
| bob-plugins | [`bob-plugins@572e833`](https://github.com/bobs-org/bob-plugins/commit/572e83369d92c111e539188cc7c9aa08e7053acd) | feat(plugins): add taskRelate API and disk Undo snapshots | [bob-cli-sd.9.1.2](bob-cli-sd.9.1.2.md) | 2026-12-01 17:49:54 EST |
| bob-plugins | [`bob-plugins@05cb6f0`](https://github.com/bobs-org/bob-plugins/commit/05cb6f08e9e0ce6cf978941c887e4b551df9bfa2) | feat(navigation): preview moving-close consequences | [bob-cli-sd.9.1.3](bob-cli-sd.9.1.3.md) | 2026-12-01 18:44:47 EST |
| bob-cli | [`253ea95`](https://github.com/bobs-org/bob-cli/commit/253ea959b7a21c56469e046df5f75a9f60acdbf2) | docs(task-relations): mark Obsidian moving-label delegation as implemented | [bob-cli-sd.9.1.4](bob-cli-sd.9.1.4.md) | 2026-12-01 20:12:32 EST |
| bob-plugins | [`bob-plugins@98c03eb`](https://github.com/bobs-org/bob-plugins/commit/98c03eb476c5c9cb3bd7797c3234cbfe01162c15) | feat(nav): delegate moving cancel and complete to bob task relate | [bob-cli-sd.9.1.4](bob-cli-sd.9.1.4.md) | 2026-12-01 20:13:17 EST |
| bob-plugins | [`bob-plugins@e02ab2a`](https://github.com/bobs-org/bob-plugins/commit/e02ab2a0f47644840a63a3e4d47c27ed576660ef) | fix(nav): repair moving-relation offers, confirmation, and Undo | [bob-cli-sd.9.1](bob-cli-sd.9.1.md) | 2026-12-01 21:31:05 EST |
| bob-cli--plans | [`bob-cli--plans@9d563c9`](https://github.com/bobs-org/bob-cli--plans/commit/9d563c9085699540205988c6251f7c9fd6a2ac10) | docs(plans): mark the Obsidian moving relations epic done | [bob-cli-sd.9.1](bob-cli-sd.9.1.md) | 2026-12-01 21:31:55 EST |
| bob-cli | [`e834914`](https://github.com/bobs-org/bob-cli/commit/e83491481cfb38bdb31e4080821525305f86b6d0) | docs(glossary): reconcile dependents-move paragraphs into one statement | [bob-cli-sd.10](bob-cli-sd.10.md) | 2026-12-01 21:38:50 EST |
| bob-cli | [`6dc6c9f`](https://github.com/bobs-org/bob-cli/commit/6dc6c9f375b09f9ddbe7d4ddc1d8bd4039c32f28) | docs(task-relations): mark moving dependents implemented and enabled | [bob-cli-sd.10](bob-cli-sd.10.md) | 2026-12-02 06:33:38 EST |
| bob-cli | [`e847538`](https://github.com/bobs-org/bob-cli/commit/e84753803a4083bbef69e4078ee5ad6f5a6e1f35) | fix(task-relations): rebuild moved dependents' dependsOn as reconcile R1/R4 | [bob-cli-sd](README.md) | 2026-12-02 07:12:18 EST |
| bob-cli--plans | [`bob-cli--plans@bad43dc`](https://github.com/bobs-org/bob-cli--plans/commit/bad43dc23d561f2cb7409588a3ba7441dcd137ae) | docs(plans): mark closing-labels-move-dependents epic done | [bob-cli-sd](README.md) | 2026-12-02 07:13:16 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-sd.10][1] | Need parent epic enable-phase remainder and land expectations | 1 |
| read-by | [agent:bob-cli-sd.3][2] | epic scope for moved-line | 1 |
| read-by | [agent:bob-cli-sd.6.1.land--1][3] | confirm nested close: 6.1 and 6 closed, containing epic open | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-sd.10.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-sd.3/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-sd.6.1.land.md

<!-- sase:referenced-by:end -->
