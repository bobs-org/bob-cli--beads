# Bead: bob-cli-11d.5 — sase-bob: one canonical fail-closed renderer for every task projection

[Bead Pages](../README.md) / [bob-cli-11d](README.md) / bob-cli-11d.5

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.7d.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.research.7d.plan.md) · **Assignee:** `bob-cli-11d.5` · **Size:** medium
**Created:** 2026-12-20 11:01:40 EST · **Closed:** 2026-12-20 12:09:16 EST
**Plan:** [202612/bob\_bead\_task\_mirror.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/bob_bead_task_mirror.md)

## Description

bob-sase-renderer: parse the new bob fields and add one render_task_mirror(request, policy). Dispatch, redo, claim, and the #bob macro prompt all use it. Rows render in source order with req-owned notes, drawers, checklists, code, metadata, and attachment labels, with caps removed. Typed holds replace every silent drop, and a parity-oracle test proves nothing reported is lost. Link handling stays as today until bob-sase-links.

## Notes

[2026-12-20T17:05:27Z · bob-cli-11d.5] PROPOSED FOLLOW-UP: Align the default sase-bob dev environment with the source-backed check — on clean main 94d0d9a the default install selected sase 0.18.1 and failed six mypy checks in sase_api.py (b9177fa4baacc838a8cf50a8cbe31964). Source SASE with the packaged core also lacked validate_task_dispatch. Source SASE plus the source Rust binding and research provider passed the clean baseline (33e97f2a0c2fed4d03ad158bc5df33c4). Related bob-cli-11a covers missing research-provider tests.

[2026-12-20T17:09:16Z · bob-cli-11d.5] Implemented the shared task mirror in sase-bob on main 94d0d9a, including the landed 117.1 claim repair. Dispatch, redo, claim and #bob consume ordered parts, nested rows, metadata and labelled attachments. Verified the parity oracle, full-length requirements, retired stubs, path-safe image ordering, typed holds and retry behavior. Source-backed sase tool run check 7417c39596f26cc84423e27942b28068 passed with 1483 passed, 79 skipped and 90.40% coverage. Debug Bob 430bab8b passed 23 end-to-end cases (privacy timing, crashes, real store image acceptance), including an embed-only MP4 held as attachment_unsupported with zero uploads or drafts. Media import and surgical links stay with the next phases. No epic symbols remain.

## Dependencies

- **Depends on:** [bob-cli-11d.2](bob-cli-11d.2.md) ✓ · ⧖ 2026-12-20
- **Blocks:** [bob-cli-11d.6](bob-cli-11d.6.md) ✓ · ⧖ 2026-12-20

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-11d.5](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-11d.5/README.md) | [bob-cli-11d.5](bob-cli-11d.5.md) | 0 |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-11d.5][1] | Need the phase scope and design file | 1 |
| read-by | [agent:bob-cli-11d.land][2] | Need the child scope and notes | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-11d.5/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-11d.land.md

<!-- sase:referenced-by:end -->
