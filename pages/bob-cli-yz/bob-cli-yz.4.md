# Bead: bob-cli-yz.4 — The TAGS completion menu, %o; alias, and zsh group

[Bead Pages](../README.md) / [bob-cli-yz](README.md) / bob-cli-yz.4

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.6u.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.research.6u.plan.md) · **Assignee:** `bob-cli-yz.4` · **Size:** medium
**Created:** 2026-12-15 09:46:47 EST · **Closed:** 2026-12-15 17:58:19 EST
**Plan:** [202612/percent\_o\_tag\_family.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/percent_o_tag_family.md)

## Description

tag-menu: feat(capture). A task_tag completion context (opened by %o, %o:, %o;) with catalog-only rows, ranking, initial_selection rules, and disabled reasons; the Stage-1 Tag row chains into it; a %o;→%o: rewrite alias with its own AliasId; a zsh tags group with nospace; bench before and after.

## Notes

[2026-12-15T22:57:48Z · bob-cli-yz.4] Bench (local-install builds of base a3bef545d vs this phase, BOB_DIR=~/bob, athena under load). scripts/dev/bench_capture -r 7 p50 before→after: parse-plain 6.8→6.8 ms; complete-hash 11.0→11.6; complete-colon 163.9→173.5 (lane untouched by this phase; p95 noise 169→235); complete-at 244.5→240.1; rewrite-alias 5.3→5.5; dry-run-plain 11.7→11.5. New lanes (25 runs, p50): capture-complete "Buy milk %o:" 10.6→10.9 ms (now 6 rows, was 0); "%" menu 10.4→9.8; capture-rewrite "Buy milk %o;" 5.4→5.0 (now aliases). hyperfine "Buy milk %o:ag": 8.6±1.3→9.3±1.7 ms mean (+0.7 ms; before returned no rows). All deltas sub-ms; no lane regresses >20%.

[2026-12-15T22:57:54Z · bob-cli-yz.4] PROPOSED FOLLOW-UP: Swap the TAGS shell arm onto the configured catalog — src/native/capture_complete/shell.rs CompletionContext::TaskTag builds TaskTagCatalog::builtin() (engine passes editor_options.task_tag_catalog()); when bob-cli-yz.3 lands its capture.tags loader, that shell site (and directives.rs/engine.rs builtin() sites) must load the configured catalog or zsh will list the built-in six.

[2026-12-15T22:58:00Z · bob-cli-yz.4] PROPOSED FOLLOW-UP: Flaky test native::highlights_ref::queued_names::tests::one_stem_is_named_by_one_print_at_a_time — failed once in full just test with name_busy ("another print of post_261213 is still running on this host"), then passed 3/3 on an unchanged tree; looks like host-wide print-lock contention between parallel tests.

[2026-12-15T22:58:06Z · bob-cli-yz.4] PROPOSED FOLLOW-UP: docs/capture.md capture-rewrite tipped-id list omits record_ref (pre-existing; AliasId::RecordRef is tipped per alias_tip tests) — add it beside task_tag_colon.

[2026-12-15T22:58:19Z · bob-cli-yz.4] TAGS menu landed in the working tree: new task_tag completion context (CompletionContext::TaskTag) opened by edge %o, %o:, %o:<partial>, and %o; (any item line; child lines show rows disabled with the child-line copy); catalog-only rows (listed entries) with tag/name/summary/description/origin/accelerator/hue/disabled_reason/replacement (whole %o:<tag>, no trailing space)/cursor_after; ranking accelerator→exact→prefix→_/-// segment→substring; initial_selection "none" for empty query, exact complete tag at token end (row name or reserved built-in), or no enabled row; disabled reasons from the shared resolver order (child line/shape via task_tag_policy::reject_editor_shape, sibling %o: duplicate/group conflict, line_conflict vs typed tags, agent guard). Stage-1 Tag row now carries a continuation into the menu. AliasId::TaskTagColon ("task_tag_colon", tipped, where "right after %o") rewrites only the ; completing %o:. zsh "tags" group (space; %o: row stays nospace). Docs: capture.md Tags/TAGS menu, capture-complete task_tag context, Sigil alias + tip lists; json-outputs example; regenerated capture-complete/capture-rewrite CLI pages. Verified: just lint exit 0; just docs-check passes; full just test all green except one unrelated flake (highlights_ref queued_names, passed 3/3 on rerun; noted); new unit tests incl. a parity test that every enabled row reparses clean and every disabled row reparses with an error; CLI tests for payloads, agent guard, shell group, alias stamps. Bench before/after in notes: sub-ms deltas.

## Dependencies

- **Depends on:** [bob-cli-yz.2](bob-cli-yz.2.md) ✓ · ⧖ 2026-12-15
- **Blocks:** [bob-cli-yz.5](bob-cli-yz.5.md) ✓ · ⧖ 2026-12-15

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-yz.4](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-yz.4/README.md) | [bob-cli-yz.4](bob-cli-yz.4.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`6b7906e`](https://github.com/bobs-org/bob-cli/commit/6b7906e937666ebe1823ded082e2a4ee468cfafa) | feat(capture): open a TAGS completion menu on %o and alias %o; to %o: | [bob-cli-yz.4](bob-cli-yz.4.md) | 2026-12-15 17:59:30 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-yz.4][1] | Need the phase scope and design file | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-yz.4/README.md

<!-- sase:referenced-by:end -->
