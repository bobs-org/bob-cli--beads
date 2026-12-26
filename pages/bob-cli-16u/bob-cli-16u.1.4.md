# Bead: bob-cli-16u.1.4 — Let a bridge update a bead's task text

[Bead Pages](../README.md) / [bob-cli-16u.1](bob-cli-16u.1.md) / bob-cli-16u.1.4

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.bob-cli-16u.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.research.bob-cli-16u.plan.md) · **Assignee:** `bob-cli-16u.1.4` · **Size:** medium
**Created:** 2026-12-25 10:16:19 EST · **Closed:** 2026-12-25 12:56:36 EST
**Plan:** [202612/bob\_task\_live\_updates.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/bob_task_live_updates.md)

## Description

fields: in sase-core and sase, add a mutable mark to task-type fields that only host and bridge origins may use, and a structured answer to how far one change got.

## Notes

[2026-12-25T16:17:36Z · bob-cli-16u.1.4] PROPOSED FOLLOW-UP: `just check` in a sase-core checkout opened from a bob-cli workspace fails on code nobody changed — Clippy looks for its config in parent folders and finds bob-cli's clippy.toml, whose disallowed-methods rule bans std::env::set_var. sase-core's own tests use it (crates/sase_macro_lsp/src/catalog_cache.rs, crates/sase_core/src/macro_catalog/tests/snippets.rs). Workaround used here: CLIPPY_CONF_DIR set to an empty folder outside the workspace. A lasting fix is a clippy.toml in the sase-core root, or scripts/check.sh setting CLIPPY_CONF_DIR.

[2026-12-25T17:50:38Z · bob-cli-16u.1.4] PROPOSED FOLLOW-UP: sase test tests/ace/tui/test_agent_archive_reader.py::test_files_dispatch_skips_active_and_workspace_fallback depends on test order — it fails when tests/ace/tui/widgets/test_agent_deltas_live.py runs before it in the same worker. Those tests leave two linked repos in _selected_agent_linked_delta_cache (src/sase/ace/tui/widgets/file_panel/_linked_deltas.py) for the default test agent, so the Files deck reports 2 pages instead of none. Reproduces on clean sase base 87312d3816 with: pytest -n0 tests/ace/tui/widgets/test_agent_deltas_live.py <that test>. Clearing the cache first makes it pass. A lasting fix is to reset that cache between tests. SASE triage called it NEW with no owner; I did not find a bead for it among the bob-cli beads.

[2026-12-25T17:50:45Z · bob-cli-16u.1.4] PROPOSED FOLLOW-UP: sase test tests/test_commit_workflow_publication_outcomes.py::test_publication_without_target_warns_but_keeps_primary_successful still fails in long checkout paths because the printed repository path is wrapped — already tracked by bob-cli-jn; seen again in this phase, in the full check and alone.

[2026-12-25T17:50:51Z · bob-cli-16u.1.4] PROPOSED FOLLOW-UP: move the sase core pin past the sase-core commit that adds the mutable field mark — sase-core-revision.txt could not be moved in this phase because that commit lands only after the turn ends. Run just ratchet-core-revision in sase, or wait for the six-hourly ratchet. Field edits do not wait for it: sase reads the mark from the task type as the plugin wrote it, and the related tests pass on the current pin 022cbcdc, which does not know the mark. Until the pin moves, the mark does not count in a type digest and is missing from snapshots parsed by the core.

[2026-12-25T17:56:36Z · bob-cli-16u.1.4] Done in sase-core and sase; both are committed when this turn ends. sase-core: task-type fields can be marked mutable (false by default and left out when false, so existing digests do not change). sase: task_type_fields can change when only mutable fields differ and the origin is bridge or host; anything else refuses the whole edit and names the field. bead_followers(bead_id).deliveries(beads_dir, change_ids) says per agent whether a change was saved, shown, read (and when) or came too late. Tests cover the origin and key rules, the unchanged digest, a commit with a host field edit and a bridge note (one reminder, about the note), and two agents of which one has read the change. Docs updated. Verified: the sase-core check passed, run with CLIPPY_CONF_DIR set to an empty folder (note 1). The sase check did not pass: all lint, docs and validation gates passed and 70,737 scoped tests passed, but 2 failed. Neither comes from this change: one depends on test order and fails the same way on the clean base (note 2), the other is the known long-path failure bob-cli-jn (note 3). 1,079 related sase tests also pass on the current core pin, which does not know the mark. The pin still has to move (note 4).

## Dependencies

- **Blocks:** [bob-cli-16u.1.8](bob-cli-16u.1.8.md) ✓ · ⧖ 2026-12-25

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-16u.1.4](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-16u.1.4/README.md) | [bob-cli-16u.1.4](bob-cli-16u.1.4.md) | 0 |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-16u.1.14][1] | Rollout needs what this phase shipped and left off | 1 |
| read-by | [agent:bob-cli-16u.1.4][2] | Need the phase scope and design file | 5 |
| read-by | [agent:bob-cli-16u.1.8][3] | Check sibling phase notes for the live phase | 1 |
| read-by | [agent:bob-cli-16u.1.9][4] | Sibling phase notes that this phase builds on | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-16u.1.14.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-16u.1.4/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-16u.1.8/README.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-16u.1.9/README.md

<!-- sase:referenced-by:end -->
