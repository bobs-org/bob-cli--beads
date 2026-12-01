# Bead: bob-cli-sd.5.1.2 — Render moved dependents and final task blocks

[Bead Pages](../README.md) / [bob-cli-sd.5.1](bob-cli-sd.5.1.md) / bob-cli-sd.5.1.2

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-sd.5](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-sd.5.md) · **Assignee:** `bob-cli-sd.5.1.2` · **Size:** medium
**Created:** 2026-12-01 07:08:53 EST · **Closed:** 2026-12-01 08:14:58 EST
**Plan:** [202612/capture\_moving\_closes.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/capture_moving_closes.md)

## Description

present: complete human result rows, warning deduplication, final-position reporting, moved_dependent task blocks, and exact copy-vector coverage for both effects.

## Notes

[2026-12-01T13:14:58Z · bob-cli-sd.5.1.2] Present moving-close rendering done. Human: cancel/complete rows now print each moved/stayed MD6 message once beneath owning row (dry uses would-forms), target-unavailable amber caveat when verdict!=accepts, suppressed relation_dependent_not_moved stderr while keeping JSON warnings. Lines: refreshed moved/stayed to final staged positions via block-ID lookup (idless keeps planner line, no title search). Blocks: added TaskBlockRole::MovedDependent (moved_dependent), deduplicated refs from final identities for both effects, never Moved, previews show rewritten Depends-On and minted IDs through ordinary and multi-note paths. Copy: unit formatters cover MD-P16..28 (moved/dry, all stays, malformed/read-only, summary singular/plural/fan-out/zero/dry, target-unavailable caveats) plus freed/unblocked absence and no-duplicate checks. Verified: 7 lib dependents tests, 17 CLI dependents tests (5 new present tests), 21 cancel + 29 complete + 17 merge CLI tests, dependent_moves lib 39 tests, cargo fmt clean, clippy gate clean, epic-symbols clean.

## Dependencies

- **Depends on:** [bob-cli-sd.5.1.1](bob-cli-sd.5.1.1.md) ✓ · ⧖ 2026-12-01
- **Blocks:** [bob-cli-sd.5.1.4](bob-cli-sd.5.1.4.md) ✓ · ⧖ 2026-12-01

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-sd.5.1.2](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-sd.5.1.2/README.md) | [bob-cli-sd.5.1.2](bob-cli-sd.5.1.2.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`733c227`](https://github.com/bobs-org/bob-cli/commit/733c22766b792f3f2126cc5b7bbb6e5bf2223f5d) | feat(capture): render moved dependents and final task blocks | [bob-cli-sd.5.1.2](bob-cli-sd.5.1.2.md) | 2026-12-01 08:16:08 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-sd.5.1.2][1] | Need the phase scope and design file | 2 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-sd.5.1.2/README.md

<!-- sase:referenced-by:end -->
