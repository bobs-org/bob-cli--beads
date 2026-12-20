# Bead: bob-cli-11d.2 — bob-cli: ordered rows, inline parts, attachments, and metadata in agents requests

[Bead Pages](../README.md) / [bob-cli-11d](README.md) / bob-cli-11d.2

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.7d.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.research.7d.plan.md) · **Assignee:** `bob-cli-11d.2` · **Size:** medium
**Created:** 2026-12-20 11:01:39 EST · **Closed:** 2026-12-20 11:47:37 EST
**Plan:** [202612/bob\_bead\_task\_mirror.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/bob_bead_task_mirror.md)

## Description

bob-requests-rows: add additive schema-2 fields to `bob agents requests` (snapshot.title_parts, rows, attachments, metadata) built from the existing anatomy classifier. Managed rows and the SASE fence stay excluded, and legacy title/reqs/notes/images stay byte-identical. Docs land in the same commit; no `!` and no version or CHANGELOG edits.

## Notes

[2026-12-20T16:10:24Z · bryanbugyi34@gmail.com] NO COMMIT (unexplained): ended at agent killed (agent bob-cli-11d.2)

[2026-12-20T16:47:37Z · bob-cli-11d.2] Added schema-2 title_parts, ordered rows, attachments and metadata, plus the JSON and agents docs. Verified the video-only reproduction, ordinary vs direct SASE fences, managed subtree exclusions, retired requirements, target and clip resolution, source-order owners, cap and byte-identical legacy fields. No NoteFacts change or fingerprint bump. Compiled CLI produced identical list/task/note-line requests with cache disabled, cold and warm. just docs-check passed (450 tests). sase tool run check 465a613481b787c192410a1a39ad0b34 passed (16,773 passed, 6 ignored, 31 request tests). No epic symbols remain.

## Dependencies

- **Blocks:** [bob-cli-11d.4](bob-cli-11d.4.md) ✓ · ⧖ 2026-12-20
- **Blocks:** [bob-cli-11d.5](bob-cli-11d.5.md) ✓ · ⧖ 2026-12-20

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-11d.2](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-11d.2/README.md) | [bob-cli-11d.2](bob-cli-11d.2.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`430bab8`](https://github.com/bobs-org/bob-cli/commit/430bab8bbc108860a1dd26825371e88613f1290f) | feat(agents): include ordered task rows, inline parts, attachments and metadata in request snapshots | [bob-cli-11d.2](bob-cli-11d.2.md) | 2026-12-20 11:48:35 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-11d.2][1] | Need the phase scope and design file | 1 |
| read-by | [agent:bob-cli-11d.land][2] | Need the child scope and notes | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-11d.2/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-11d.land.md

<!-- sase:referenced-by:end -->
