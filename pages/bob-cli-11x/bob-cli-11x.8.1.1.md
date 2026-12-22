# Bead: bob-cli-11x.8.1.1 — Identify the project task that owns each modifier

[Bead Pages](../README.md) / [bob-cli-11x.8.1](bob-cli-11x.8.1.md) / bob-cli-11x.8.1.1

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-11x.8](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-11x.8.md) · **Assignee:** `bob-cli-11x.8.1.1` · **Size:** medium
**Created:** 2026-12-21 18:48:29 EST · **Closed:** 2026-12-21 20:23:12 EST
**Plan:** [202612/project\_bullet\_relationships.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/project_bullet_relationships.md)

## Description

owners: Keep the four relationship families on their first-level project task rows in both parsers. Share the renderer’s eligibility and source coordinates. Cover structural exclusions, diagnostics and unchanged drafts.

## Notes

[2026-12-22T01:22:55Z · bob-cli-11x.8.1.1] PROPOSED FOLLOW-UP: agent-dispatch tests are red on clean base 3f8c0935 — reproduced on an untouched checkout: 14 lib tests in native::agents (anchor_tests 1, claim_tests 6, requests_tests 7; most fail with not_writer "agents.writer is unset", json_schema_snapshot lacks the new machine field), cli agents::requests_attachment_export_requires_one_index_digest_writer_and_json, agents_cache fenced_request_facts_are_rebuilt_and_match_warm_and_uncached_scans, and a stale docs/reference/cli/agents.md (docs_reference::cli_reference_is_current; needs just docs-gen). Last commits touching that code are 203dbe4a and f32d54b7 under epic bob-cli-122, so its land agent may already own this.

[2026-12-22T01:23:01Z · bob-cli-11x.8.1.1] PROPOSED FOLLOW-UP: just docs-check stops at its first gate on clean base 3f8c0935 — three reference pages are over the 6000-word cap (mac-capture/capture-panel.md 6022, plugins/bob-ledger-tools.md 6029, plugins/bob-navigation-hotkeys.md 6026). Behind it, generated drift reports glossary.md and develop/decisions.md, and published URLs reports decisions.md linking docs/block-id-prompt.md with no built page. All reproduce unchanged without this phase.

[2026-12-22T01:23:07Z · bob-cli-11x.8.1.1] HANDOVER for targets/writes/picker: rows carry AuthoredSubBullet.relationships (RowRelationships, set by assign_row_relationships in project_relationships.rs in both parsers); editor entries carry an internal owner (RelationshipOwner Item/ProjectRow/Misplaced). attach_draft_ref_diagnostics skips every non-Item entry, so row-owned draft refs have no resolution yet, and capture-complete -D shows draft rows on a project bullet as disabled ("the inserted reference did not resolve to the target item") until targets resolves them. The planner accepts these drafts and records the first modifier in PlannedCaptureBatch.unwired_row_relationship; refuse_unwired_row_relationships in capture() is the only gate to remove (code project_relationships_unsupported; docs in capture.md#project-task-relationships and json-capture.md).

[2026-12-22T01:23:12Z · bob-cli-11x.8.1.1] Both parsers keep the four modifier families per line and give them to the first-level task row that shares the source line, through one classifier shared with the renderer. Project-line modifiers still refuse; nested, section, move, choice, slot and textless lines are diagnosed (misplaced_project_relationship). A seal followed by modifiers now counts as a seal. Live capture and dry-run refuse with project_relationships_unsupported and write nothing. Verified: 10636 lib and 5336 CLI tests pass, including 14 new parser tests, 2 unit tests and 3 CLI tests; all other test binaries, fmt and the clippy gate pass. The remaining failures (14 lib, 2 CLI, agents_cache, docs-check word budgets, generated drift, one URL) reproduce identically on clean base 3f8c0935 and are noted. 600 parse, dry-run and completion runs on unaffected drafts match the base binary except the intended drop of the dependency_target need on project rows. Parse p95 stays 9 to 11 ms.

## Dependencies

- **Blocks:** [bob-cli-11x.8.1.2](bob-cli-11x.8.1.2.md) ✓ · ⧖ 2026-12-21

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-11x.8.1.1](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-11x.8.1.1/README.md) | [bob-cli-11x.8.1.1](bob-cli-11x.8.1.1.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`e94d406`](https://github.com/bobs-org/bob-cli/commit/e94d406ed2f66b0663afafe7bad1e626d27499a5) | feat(capture): give project task rows their own relationship modifiers | [bob-cli-11x.8.1.1](bob-cli-11x.8.1.1.md) | 2026-12-21 20:24:22 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-11x.8.1.1][1] | Need the phase scope and design file | 2 |
| read-by | [agent:bob-cli-11x.8.1.2][2] | Need notes from the preceding phase | 2 |
| read-by | [agent:bob-cli-11x.8.1.3][3] | Need foundation notes | 1 |
| read-by | [agent:bob-cli-11x.8.1.5][4] | Sibling phase notes and boundaries for relations phase | 1 |
| read-by | [agent:bob-cli-11x.8.1.6][5] | Need earlier phase handover notes | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-11x.8.1.1/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-11x.8.1.2/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-11x.8.1.3/README.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-11x.8.1.5/README.md
[5]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-11x.8.1.6/README.md

<!-- sase:referenced-by:end -->
