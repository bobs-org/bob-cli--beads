# Bead: bob-cli-y7.2 — bob prose align command and prose\_align\_v1 (bob-cli)

[Bead Pages](../README.md) / [bob-cli-y7](README.md) / bob-cli-y7.2

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.6q.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.research.6q.plan.md) · **Assignee:** `bob-cli-y7.2` · **Size:** medium
**Created:** 2026-12-14 20:28:12 EST · **Closed:** 2026-12-14 22:48:46 EST
**Plan:** [202612/merge\_beats\_outline.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/merge_beats_outline.md)

## Description

align-cli: preview-by-default command with per-item action overrides, a guarded album-only write through the existing albums-update transaction, the capability, the Command Mode row, docs, and integration tests including idempotence and unchanged post bytes.

## Notes

[2026-12-15T03:48:40Z · bob-cli-y7.2] PROPOSED FOLLOW-UP: docs/reference/json-outputs.md sits at exactly its 6000-word reference cap — adding the `bob prose align` row (folded into the extract/inline row to fit) left 0 words of headroom, so the next JSON command documented there fails `just docs-check` budget lint; split the page (e.g. per command family) or trim it before then.

[2026-12-15T03:48:46Z · bob-cli-y7.2] align-cli done. New `bob prose align NOTE` (src/native/prose/align.rs, wired in prose/cli.rs): preview by default; -a/--action ID=ACTION and -d/--describe ID=TEXT (repeatable) override defaults via AlignPlan::choose; -s/--section narrows to one section subtree (cues find_section: number, heading words, or key; drops s:structure); -e/--expect TOKEN = sha256 of [album schema fingerprint, note bytes], refusing align_stale; -w sends one envelope through albums::update::run::run_standalone and reports its inverse_ops; a preview with ops runs the read-only update dry_run so it names track pages that move and surfaces refusals. NOTE resolves as the prose note, else an album stem with a prose block; two albums naming one note -> held. States aligned|plan|applied|held|refused, exits 0/1(runtime write failure)/2. Never writes the note. Planner gained heading()/label()/narrow()/description() and Chosen::action(); op_to_json now pub(crate). Advertised prose_align_v1 (capability assertions updated). Command Mode reads row prose-align "Align outline (preview)"; completion entries added. Docs: records.md Heading alignment (extra headings now reported), new "Aligning sections with headings" section (items table, refusals, exit codes, JSON), prose object new keys, capability list; prose.md CLI row; json-outputs rows; just docs-gen + just docs-check pass. Verified: 10 integration tests in tests/cli/prose_align.rs (preview JSON+human, -w adds sections with parent/position/description, idempotence incl. a no-op -w, post SHA-256 unchanged after every write, inverse_ops replay restores album bytes exactly, align_stale after editing post or album schema, -a skip/map/relabel:c:/remove-refused-with-records/unknown/conflict, -d set and clear, -s narrowing of plan and write, album-stem target, held and unbound exit 2, reorder with track-page moves); read-only preview on the real sase_blog_contents reports zero items. Full just check exit 0 (53 test binaries). The full run before the final edits hit the known Mermaid swap flake (bob-cli-s6), which passed alone and did not recur. No Cargo.toml/CHANGELOG edits; additive, no !.

## Dependencies

- **Depends on:** [bob-cli-y7.1](bob-cli-y7.1.md) ✓ · ⧖ 2026-12-14
- **Blocks:** [bob-cli-y7.5](bob-cli-y7.5.md) ✓ · ⧖ 2026-12-14

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-y7.2](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-y7.2/README.md) | [bob-cli-y7.2](bob-cli-y7.2.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`d68a131`](https://github.com/bobs-org/bob-cli/commit/d68a131d785de0475917a75cd49b0ca0e6f8fcc6) | feat(prose): align an album's sections with its note's headings | [bob-cli-y7.2](bob-cli-y7.2.md) | 2026-12-14 22:49:52 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-y7.2][1] | Need the phase scope and design file | 1 |
| read-by | [agent:bob-cli-y7.5][2] | Read handoff notes from prerequisite phases for merged outline | 1 |
| read-by | [agent:bob-cli-y7.6][3] | Need align-cli/align-model close notes for the bob prose align JSON contract | 2 |
| read-by | [agent:bob-cli-y7.land][4] | Need the child scope and notes | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-y7.2/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-y7.5/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-y7.6/README.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-y7.land/README.md

<!-- sase:referenced-by:end -->
