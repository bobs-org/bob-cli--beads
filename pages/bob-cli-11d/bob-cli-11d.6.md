# Bead: bob-cli-11d.6 — sase-bob: attachment lane through the generalized import, audience = bead store

[Bead Pages](../README.md) / [bob-cli-11d](README.md) / bob-cli-11d.6

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.7d.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.research.7d.plan.md) · **Assignee:** `bob-cli-11d.6` · **Size:** medium
**Created:** 2026-12-20 11:01:40 EST · **Closed:** 2026-12-20 13:16:41 EST
**Plan:** [202612/bob\_bead\_task\_mirror.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/bob_bead_task_mirror.md)

## Description

bob-sase-media: export every attachment through `--attachment-index` and import it through the new sase entrypoints. Host and agent uploaders take their audience from bead-store visibility under the mirror_audience decision. Retire the claim publish-gate reminder for mirror attachments, drop the Python MIME guessing and its image/png default, and scope draft_manifest_matches to the mirror's initial note.

## Notes

[2026-12-20T18:16:41Z · bob-cli-11d.6] Implemented generalized attachment export/import via --attachment-index, destination visibility handling, claim reminder removal, MIME-guessing removal, and initial-note manifest matching. Verified with ruff format, ruff check, and git diff --check; tests were not run.

## Dependencies

- **Depends on:** [bob-cli-11d.3](bob-cli-11d.3.md) ✓ · ⧖ 2026-12-20
- **Depends on:** [bob-cli-11d.4](bob-cli-11d.4.md) ✓ · ⧖ 2026-12-20
- **Depends on:** [bob-cli-11d.5](bob-cli-11d.5.md) ✓ · ⧖ 2026-12-20
- **Blocks:** [bob-cli-11d.7](bob-cli-11d.7.md) ✓ · ⧖ 2026-12-20

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-11d.6](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-11d.6/README.md) | [bob-cli-11d.6](bob-cli-11d.6.md) | 0 |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-11d.6][1] | Need the phase scope, design file, and prior notes before completing the bead | 2 |
| read-by | [agent:bob-cli-11d.7][2] | Need prior media-phase notes for remaining link work and BeadDraft link support | 1 |
| read-by | [agent:bob-cli-11d.land][3] | Need the child scope and notes | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-11d.6/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-11d.7/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-11d.land.md

<!-- sase:referenced-by:end -->
