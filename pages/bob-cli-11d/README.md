# Bead: bob-cli-11d — Bob beads become intent-complete, fail-closed mirrors of their Obsidian task

[Bead Pages](../README.md) / bob-cli-11d

**Status:** ✓ closed · **Resolution:** done · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.7d.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.research.7d.plan.md) · **Assignee:** `bob-cli-11d.land`
**Created:** 2026-12-20 11:01:38 EST · **Closed:** 2026-12-20 15:55:09 EST
**Plan:** [202612/bob\_bead\_task\_mirror.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/bob_bead_task_mirror.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202612/bob_bead_task_mirror.md][1] | derived from the plan's `bead_id:` frontmatter field |

_Plus 2 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--plans/blob/main/202612/bob_bead_task_mirror.md

<!-- sase:links:end -->

## Description

A bead drafted from a Bob task by dispatch, redo, or claim carries all of the task's authored content: structure, requirements, notes, drawers, checklists, code, links, relations, metadata, and every embedded attachment, video included. Each item is rendered by meaning or shown as a labelled placeholder. Anything the bridge cannot mirror safely holds the request with a typed reason instead of shipping a silent `·`.

## Notes

[2026-12-20T18:51:12Z · dev-z.3.1.land] DISCOVERED ISSUE: (from dev-z.3.1 lander) sase-bob real-binary E2E node tests/e2e/test_real_sase_privacy.py::test_real_privacy_sentinels_cover_return_redo_grants_and_logs fails on CLEAN sase-bob origin/main 0b03780 (bob-cli-11d.5) with a debug bob built from bob-cli 430bab8b (bob-cli-11d.2): 'tasks drafted: privacy scan found 84 hit(s)', every hit on Bob's own CLI responses' new snapshot leaves (shared.bob_cli[*].response.request(s)[*].snapshot.title_parts[].text, snapshot.rows[].parts[].text, snapshot.attachments[].path) that the privacy helper's allowed Bob-input leaf set does not yet know. With a debug bob from 746677ae (pre-snapshot) the same file instead fails 2 nodes earlier ('private direct task has no Launch gate', 'request areas/sase-two-notes.md has no bead') because 0b03780 holds image tasks as media_capability without a snapshot, so no bob revision passes the node on current main. Repro: in sase-bob with source SASE_PYTHON_PATH/SASE_RUST_CORE_PATH venv + sase-research-artifacts, BOB_E2E_BIN=<debug bob 430bab8b> just e2e tests/e2e/test_real_sase_privacy.py -> 1 failed, 4 passed. Full suite on 0b03780 + dev-z.3.1 landing edits: 72 passed, 6 skipped, 1 failed (only this node). The 11d.5 note's 23-case E2E run did not include this sentinel node. Expected fix in the 11d E2E-proofs phase (11d.8): allow the snapshot input leaves the way sase_block.text / task leaves are allowed, without widening any output surface.

[2026-12-20T19:05:16Z · dev-z.3.1.land] DISCOVERED ISSUE: (from dev-z.3.1 lander) sase-bob origin/main is red after 47fe0d3 (bob-cli-11d.6) + aa39db5 (bob-cli-11d.7). On CLEAN aa39db5 with source sase 76a9dce932 (bob-cli-11d.3 attachment entrypoints) + source core 50ef7144 + sase-research-artifacts: sase tool run check fails with 42 failed / 1555 passed — e.g. tests/test_store.py builds ProjectedImage(mime_type=...) but draft.ProjectedAttachment has kind/ext and no mime_type (TypeError), tests/test_config.py::test_packaged_config_schema_matches_the_config_contract expects 'attached images' in the public_ok description, and claim/reactions image and incomplete-mirror tests. With sase before 76a9dce932, mypy also fails 5x on sase_api.py (prepare_task_attachment_import & co.). Real-binary E2E on clean aa39db5 with debug bob 430bab8b: test_real_sase_fixture.py (3), test_real_sase_redo.py and test_real_sase_authority.py nodes fail with 'real tagged dispatch did not settle' / 'expected a pending gate' — the plain tagged request sits held at generation 1 with no bead. dev-z.3.1's landing diff adds no failures on that base (identical 42-node failing set with and without it) and fixes test_recorded_submit_attempts_survive_a_fresh_process (leftover sandbox gh responder). On the earlier base 0b03780 the same landing was fully green (1551 passed; E2E 72 passed, 1 failed = the snapshot-leaf privacy node noted above).

[2026-12-20T20:23:25Z · bob-cli-11d.land] LAND TRIAGE (bob-cli-11d.land) of every PROPOSED FOLLOW-UP: 11d.1#2 rustfmt drift: declined, already fixed by the at_reference.rs rewrap in core-media-policy commit 50ef7144. 11d.1#4 clippy.toml inheritance in nested external checkouts: new bob-cli-11l. 11d.3#2 TUI startup budget: new bob-cli-11i (correct node path in its note). 11d.3#3 xprompt terminology literal: new bob-cli-11j. 11d.3#4: corroborated existing bob-cli-jn with +1. 11d.3#5 AXE chop flake: new bob-cli-11k. 11d.5#1 + 11d.7#2 (default sase-bob venv lacks the sase/core APIs main calls): one new bob-cli-11m, related to bob-cli-11a. 11d.8#2 live sync: new bob-cli-11n. 11d.8#3 open-bead refresh: new bob-cli-11o, related to 11n. Declined as separate tasks because the epic caused them, so they stay epic work in the landing tale: 11d.7#1 (stale 11d.6 unit tests) and epic DISCOVERED ISSUE notes #1 (snapshot-leaf privacy node) and #2 (sase-bob red). Nothing was deferred by media_scope (=all) or by BeadDraft link support (11d.7 wrote related links). NO COMMIT notes on 11d.1 and 11d.2 (agent killed) were superseded by their later successful commits 50ef7144 and 430bab8b.

[2026-12-20T20:24:55Z · bob-cli-11d.land] LAND AUDIT (bob-cli-11d.land). Source-backed sase-bob venv: source sase 76a9dce932 (=master, pins core 50ef7144) + source sase-core 8263c2a2 (master, contains 50ef7144) + sase-research-artifacts, with a debug bob from bob-cli master 3cdda7cd (contains 430bab8b and 7b267c78). Unit suite on sase-bob main 15ad1bf: 42 failed / 1564 passed / 80 skipped, all epic-caused. 31 in test_store, 9 test_claim, 1 test_config, 1 test_reactions: ProjectedAttachment(mime_type=), image_capability/agent_task_image_import_available probes, the agent_uploader_for(project, visibility, config) signature, the retired claim publish-gate reminder, public agent audience, video no longer attachment_unsupported, and the public_ok schema description. 11d.6 changed no tests. sase-bob CI run 50668207839 shows those 42 plus 5 pre-epic CI-only nodes (3 = bob-cli-11a; new bob-cli-11p, bob-cli-11q). Real-binary E2E: 15 failed / 59 passed / 6 skipped. Fake-sase crash suite (5) + privacy_timing (4): sentinel expectations predate link_policy=surgical and A8. ZX9Q_AncestorPrivate now appears in the Task: locator header and the vetted https URL zx9q.example.invalid is kept; the title keeps link display 'secret'; the video-only note now drafts instead of holding. Real: test_real_sase_mirror never ran because 11d.8 handled the mirror_proofs driver mode but never registered it, and its mp4/m4a fixtures declared a 24-byte ftyp holding 20 bytes. Lander fixed both, so flicker now drafts, and the next stop is a bead read of gh_e2e-org__sase-lab-1 without a store refresh. test_real_privacy_sentinels is the snapshot-leaf input allowance (epic note #1) still unfixed. test_real_privacy_mirror_acceptance flags 'areas/sase-two-notes.md' from the decided Task: <locator> header. 3 capture nodes need BOB_E2E_RESEARCH_CAPTURE (env only). Integration since the epic start: bob-cli 12d87974/65791d44/f7a3798d/d26dbba6/3cdda7cd (gcal/vault-sync) and sase-core 8263c2a2 (git-object-sharing) do not touch requests or mirrors. sase-bob f9051cb (dev-z.3.1 sase_block landing) predates 11d.8, which was built on it. sase is unchanged since 76a9dce932. No epic-symbol entries. No parent bead.

[2026-12-20T20:55:09Z · bob-cli-11d.land--code] Verified the landing in sase-bob 490f3ba8d5c2a87dab4e6216b08cad7bcd2ec6bb on top of 6a43247, preserving the lander's driver and media fixture fixes. The source-backed unit check went from 42 failed / 1564 passed / 80 skipped to 0 failed / 1616 passed / 85 skipped with 90.27% coverage. Ruff, formatting and strict mypy passed. Real-binary E2E went from 15 failed / 59 passed / 6 skipped to 0 failed / 79 passed / 6 skipped with debug bob 959327b3 and the research capture script. Only the six gateway cases skipped because SASE_GATEWAY_BIN was unset.

Rewrote stale importer fakes, capability checks, claims, redo and schema expectations for verified public or private attachments, retirement of the publish reminder and supported video. Updated fake and real privacy proofs for exact task headers, vetted links and matched schema-2 inputs. Verified byte-identical public media for dispatch and marked-agent claim, and refusals for secrets, unsupported files and oversized media.

Product fixes in 490f3ba8d5c2a87dab4e6216b08cad7bcd2ec6bb reject missing writers, number attachment labels by kind, bind preview and ledger digests to the same bytes, and require the original note's mirror files and MIME types to match the current roster on recovery while allowing unrelated later additions.

The lander's integration review found nothing to integrate. The lander filed bob-cli-11i through bob-cli-11q and the bob-cli-jn +1. There are no epic-symbol entries for bob-cli-11d.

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
    n0["bob-cli-11d: Bob beads become intent-complete, fail-closed mirrors of their Obsidian task [closed]"]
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
| [bbugyi200.athena.bob-cli-11d.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-11d.land.md) | [bob-cli-11d](README.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`430bab8`](https://github.com/bobs-org/bob-cli/commit/430bab8bbc108860a1dd26825371e88613f1290f) | feat(agents): include ordered task rows, inline parts, attachments and metadata in request snapshots | [bob-cli-11d.2](bob-cli-11d.2.md) | 2026-12-20 11:48:35 EST |
| bob-cli | [`7b267c7`](https://github.com/bobs-org/bob-cli/commit/7b267c781df61e1484c7aa8355056772c42ff187) | feat(agents): report managed task relations and export guarded request attachments | [bob-cli-11d.4](bob-cli-11d.4.md) | 2026-12-20 12:24:52 EST |
| bob-cli--plans | [`bob-cli--plans@f61013d`](https://github.com/bobs-org/bob-cli--plans/commit/f61013d96f572383ec50b8647b926ce0c11c5b4b) | docs(plans): mark the Bob task mirror epic done | [bob-cli-11d](README.md) | 2026-12-20 15:56:32 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-11d.7][1] | Need parent epic scope, phases, and notes for link policy work | 1 |
| read-by | [agent:bob-cli-11d.land][2] | Need the epic scope, children, and linked plan file | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-11d.7/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-11d.land.md

<!-- sase:referenced-by:end -->
