# Bead: bob-cli-11d.4 — bob-cli: managed relations and guarded --attachment-index export

[Bead Pages](../README.md) / [bob-cli-11d](README.md) / bob-cli-11d.4

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.7d.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.research.7d.plan.md) · **Assignee:** `bob-cli-11d.4` · **Size:** medium
**Created:** 2026-12-20 11:01:40 EST · **Closed:** 2026-12-20 12:23:30 EST
**Plan:** [202612/bob\_bead\_task\_mirror.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/bob_bead_task_mirror.md)

## Description

bob-requests-export: add snapshot.relations (managed link lines with resolved target facts) and `--attachment-index/-a N`, which carries the same writer-pin, digest, path-safety, TOCTOU, and 16 MiB guards as `--image-index`. Update completion, generated CLI docs, and the JSON reference.

## Notes

[2026-12-20T17:23:30Z · bob-cli-11d.4] Verified schema-2 snapshot.relations for all four managed kinds and origins, target resolution, and exclusions. Verified writer-pinned --attachment-index/-a for image, video, audio, PDF and text clips, source positions, all static refusals, and legacy --image-index shape and order. In a temporary vault the debug CLI returned exactly 16 MiB with matching bytes and SHA-256, refused 16 MiB + 1, and refused both a same-size file replacement and a task edit after open with no bytes. just docs-gen and just docs-check passed (450 docs tests). Full just check passed via sase tool run cae8b2b241be046213a5df490d17cb03 (16,778 passed, 6 ignored). No epic symbols remain.

## Dependencies

- **Depends on:** [bob-cli-11d.2](bob-cli-11d.2.md) ✓ · ⧖ 2026-12-20
- **Blocks:** [bob-cli-11d.6](bob-cli-11d.6.md) ✓ · ⧖ 2026-12-20
- **Blocks:** [bob-cli-11d.7](bob-cli-11d.7.md) ✓ · ⧖ 2026-12-20

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-11d.4](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-11d.4/README.md) | [bob-cli-11d.4](bob-cli-11d.4.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`7b267c7`](https://github.com/bobs-org/bob-cli/commit/7b267c781df61e1484c7aa8355056772c42ff187) | feat(agents): report managed task relations and export guarded request attachments | [bob-cli-11d.4](bob-cli-11d.4.md) | 2026-12-20 12:24:52 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-11d.4][1] | Need the phase scope and design file | 1 |
| read-by | [agent:bob-cli-11d.land][2] | Need the child scope and notes | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-11d.4/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-11d.land.md

<!-- sase:referenced-by:end -->
