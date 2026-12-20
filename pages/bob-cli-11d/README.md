# Bead: bob-cli-11d — Bob beads become intent-complete, fail-closed mirrors of their Obsidian task

[Bead Pages](../README.md) / bob-cli-11d

**Status:** ◐ in_progress · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.7d.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.research.7d.plan.md) · **Assignee:** `bob-cli-11d.land`
**Created:** 2026-12-20 11:01:38 EST
**Plan:** [202612/bob\_bead\_task\_mirror.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/bob_bead_task_mirror.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202612/bob_bead_task_mirror.md][1] | derived from the plan's `bead_id:` frontmatter field |

_Plus 1 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--plans/blob/main/202612/bob_bead_task_mirror.md

<!-- sase:links:end -->

## Description

A bead drafted from a Bob task by dispatch, redo, or claim carries all of the task's authored content: structure, requirements, notes, drawers, checklists, code, links, relations, metadata, and every embedded attachment, video included. Each item is rendered by meaning or shown as a labelled placeholder. Anything the bridge cannot mirror safely holds the request with a typed reason instead of shipping a silent `·`.

## Notes

[2026-12-20T18:51:12Z · dev-z.3.1.land] DISCOVERED ISSUE: (from dev-z.3.1 lander) sase-bob real-binary E2E node tests/e2e/test_real_sase_privacy.py::test_real_privacy_sentinels_cover_return_redo_grants_and_logs fails on CLEAN sase-bob origin/main 0b03780 (bob-cli-11d.5) with a debug bob built from bob-cli 430bab8b (bob-cli-11d.2): 'tasks drafted: privacy scan found 84 hit(s)', every hit on Bob's own CLI responses' new snapshot leaves (shared.bob_cli[*].response.request(s)[*].snapshot.title_parts[].text, snapshot.rows[].parts[].text, snapshot.attachments[].path) that the privacy helper's allowed Bob-input leaf set does not yet know. With a debug bob from 746677ae (pre-snapshot) the same file instead fails 2 nodes earlier ('private direct task has no Launch gate', 'request areas/sase-two-notes.md has no bead') because 0b03780 holds image tasks as media_capability without a snapshot, so no bob revision passes the node on current main. Repro: in sase-bob with source SASE_PYTHON_PATH/SASE_RUST_CORE_PATH venv + sase-research-artifacts, BOB_E2E_BIN=<debug bob 430bab8b> just e2e tests/e2e/test_real_sase_privacy.py -> 1 failed, 4 passed. Full suite on 0b03780 + dev-z.3.1 landing edits: 72 passed, 6 skipped, 1 failed (only this node). The 11d.5 note's 23-case E2E run did not include this sentinel node. Expected fix in the 11d E2E-proofs phase (11d.8): allow the snapshot input leaves the way sase_block.text / task leaves are allowed, without widening any output surface.

[2026-12-20T19:05:16Z · dev-z.3.1.land] DISCOVERED ISSUE: (from dev-z.3.1 lander) sase-bob origin/main is red after 47fe0d3 (bob-cli-11d.6) + aa39db5 (bob-cli-11d.7). On CLEAN aa39db5 with source sase 76a9dce932 (bob-cli-11d.3 attachment entrypoints) + source core 50ef7144 + sase-research-artifacts: sase tool run check fails with 42 failed / 1555 passed — e.g. tests/test_store.py builds ProjectedImage(mime_type=...) but draft.ProjectedAttachment has kind/ext and no mime_type (TypeError), tests/test_config.py::test_packaged_config_schema_matches_the_config_contract expects 'attached images' in the public_ok description, and claim/reactions image and incomplete-mirror tests. With sase before 76a9dce932, mypy also fails 5x on sase_api.py (prepare_task_attachment_import & co.). Real-binary E2E on clean aa39db5 with debug bob 430bab8b: test_real_sase_fixture.py (3), test_real_sase_redo.py and test_real_sase_authority.py nodes fail with 'real tagged dispatch did not settle' / 'expected a pending gate' — the plain tagged request sits held at generation 1 with no bead. dev-z.3.1's landing diff adds no failures on that base (identical 42-node failing set with and without it) and fixes test_recorded_submit_attempts_survive_a_fresh_process (leftover sandbox gh responder). On the earlier base 0b03780 the same landing was fully green (1551 passed; E2E 72 passed, 1 failed = the snapshot-leaf privacy node noted above).

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [bob-cli-11d.1](bob-cli-11d.1.md) | sase-core: ISOBMFF/MP3 classification and the task-attachment import decision | ✓ closed | medium | 2026-12-20 | 1 | 0 |
| [bob-cli-11d.2](bob-cli-11d.2.md) | bob-cli: ordered rows, inline parts, attachments, and metadata in agents requests | ✓ closed | medium | 2026-12-20 | 1 | 1 |
| [bob-cli-11d.3](bob-cli-11d.3.md) | sase: generalized task-attachment import entrypoints | ✓ closed | medium | 2026-12-20 | 1 | 0 |
| [bob-cli-11d.4](bob-cli-11d.4.md) | bob-cli: managed relations and guarded --attachment-index export | ✓ closed | medium | 2026-12-20 | 1 | 1 |
| [bob-cli-11d.5](bob-cli-11d.5.md) | sase-bob: one canonical fail-closed renderer for every task projection | ✓ closed | medium | 2026-12-20 | 1 | 0 |
| [bob-cli-11d.6](bob-cli-11d.6.md) | sase-bob: attachment lane through the generalized import, audience = bead store | ✓ closed | medium | 2026-12-20 | 1 | 0 |
| [bob-cli-11d.7](bob-cli-11d.7.md) | sase-bob: link policy, Related section, locator header, and harvest leak trip | ✓ closed | medium | 2026-12-20 | 1 | 0 |
| [bob-cli-11d.8](bob-cli-11d.8.md) | sase-bob: sase bob mirror preview, persisted mirror digest, E2E proofs, and docs | ✓ closed | medium | 2026-12-20 | 1 | 0 |

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-11d: Bob beads become intent-complete, fail-closed mirrors of their Obsidian task [in_progress]"]
    n1["bob-cli-11d.1: sase-core: ISOBMFF/MP3 classification and the task-attachment import decision [closed]"]
    n2["bob-cli-11d.2: bob-cli: ordered rows, inline parts, attachments, and metadata in agents requests [closed]"]
    n3["bob-cli-11d.3: sase: generalized task-attachment import entrypoints [closed]"]
    n4["bob-cli-11d.4: bob-cli: managed relations and guarded --attachment-index export [closed]"]
    n5["bob-cli-11d.5: sase-bob: one canonical fail-closed renderer for every task projection [closed]"]
    n6["bob-cli-11d.6: sase-bob: attachment lane through the generalized import, audience = bead store [closed]"]
    n7["bob-cli-11d.7: sase-bob: link policy, Related section, locator header, and harvest leak trip [closed]"]
    n8["bob-cli-11d.8: sase-bob: sase bob mirror preview, persisted mirror digest, E2E proofs, and docs [closed]"]
    n0 --> n1
    n0 --> n2
    n0 --> n3
    n0 --> n4
    n0 --> n5
    n0 --> n6
    n0 --> n7
    n0 --> n8
    n1 -.-> n3
    n2 -.-> n4
    n2 -.-> n5
    n3 -.-> n6
    n4 -.-> n6
    n4 -.-> n7
    n5 -.-> n6
    n6 -.-> n7
    n7 -.-> n8
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-11d.1](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-11d.1/README.md) | [bob-cli-11d.1](bob-cli-11d.1.md) | 0 |
| [bbugyi200.athena.bob-cli-11d.2](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-11d.2/README.md) | [bob-cli-11d.2](bob-cli-11d.2.md) | 1 |
| [bbugyi200.athena.bob-cli-11d.3](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-11d.3/README.md) | [bob-cli-11d.3](bob-cli-11d.3.md) | 0 |
| [bbugyi200.athena.bob-cli-11d.4](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-11d.4/README.md) | [bob-cli-11d.4](bob-cli-11d.4.md) | 1 |
| [bbugyi200.athena.bob-cli-11d.5](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-11d.5/README.md) | [bob-cli-11d.5](bob-cli-11d.5.md) | 0 |
| [bbugyi200.athena.bob-cli-11d.6](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-11d.6/README.md) | [bob-cli-11d.6](bob-cli-11d.6.md) | 0 |
| [bbugyi200.athena.bob-cli-11d.7](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-11d.7/README.md) | [bob-cli-11d.7](bob-cli-11d.7.md) | 0 |
| [bbugyi200.athena.bob-cli-11d.8](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-11d.8/README.md) | [bob-cli-11d.8](bob-cli-11d.8.md) | 0 |
| [bbugyi200.athena.bob-cli-11d.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-11d.land/README.md) | [bob-cli-11d](README.md) | 0 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`430bab8`](https://github.com/bobs-org/bob-cli/commit/430bab8bbc108860a1dd26825371e88613f1290f) | feat(agents): include ordered task rows, inline parts, attachments and metadata in request snapshots | [bob-cli-11d.2](bob-cli-11d.2.md) | 2026-12-20 11:48:35 EST |
| bob-cli | [`7b267c7`](https://github.com/bobs-org/bob-cli/commit/7b267c781df61e1484c7aa8355056772c42ff187) | feat(agents): report managed task relations and export guarded request attachments | [bob-cli-11d.4](bob-cli-11d.4.md) | 2026-12-20 12:24:52 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-11d.7][1] | Need parent epic scope, phases, and notes for link policy work | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-11d.7/README.md

<!-- sase:referenced-by:end -->
