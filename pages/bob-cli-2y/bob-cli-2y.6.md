# Bead: bob-cli-2y.6 — Remove

[Bead Pages](../README.md) / [bob-cli-2y](README.md) / bob-cli-2y.6

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.3n` · **Assignee:** `bob-cli-2y.6` · **Size:** medium
**Created:** 2026-09-30 16:42:00 EDT · **Closed:** 2026-09-30 18:04:22 EDT
**Plan:** [202609/retire\_now\_sticky\_lanes.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202609/retire_now_sticky_lanes.md)

## Description

capture-now-removal: delete the #now grammar, spans, completion context, picker group, now fields, and budget hint clause, then sweep bob-cli docs and README.

## Notes

[2026-09-30T21:59:33Z · bob-cli-2y.6] PROPOSED FOLLOW-UP: just lint fails on clean base too — clippy::overly_complex_bool_expr deny in tests/cli/capture/pomodoro_name.rs:808 (pre-existing `|| true` in undisclosed-dependency assertion), unrelated to #now removal

[2026-09-30T22:04:22Z · bob-cli-2y.6] Closed by explicit `sase stitch create -B close` after create_commit landed e57d33d ("feat(capture): remove the #now grammar, pickers, rows, and docs (bob-cli-2y.6)"). The commit author requested bead completion after verifying the bead scope. Reopen with `sase bead open bob-cli-2y.6` if more work remains.

## Dependencies

- **Blocks:** [bob-cli-2y.11](bob-cli-2y.11.md) ✓ · ⧖ 2026-09-30
- **Blocks:** [bob-cli-2y.12](bob-cli-2y.12.md) ✓ · ⧖ 2026-09-30
- **Depends on:** [bob-cli-2y.4](bob-cli-2y.4.md) ✓ · ⧖ 2026-09-30
- **Depends on:** [bob-cli-2y.5](bob-cli-2y.5.md) ✓ · ⧖ 2026-09-30

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-2y.6](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-2y.6/README.md) | [bob-cli-2y.6](bob-cli-2y.6.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`e57d33d`](https://github.com/bobs-org/bob-cli/commit/e57d33d6ef57da690aa1abf7d66506c16f63b0b7) | feat(capture): remove the #now grammar, pickers, rows, and docs (bob-cli-2y.6) | [bob-cli-2y.6](bob-cli-2y.6.md) | 2026-09-30 18:03:54 EDT |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-2y.6][1] | Need the phase scope and design file | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-2y.6/README.md

<!-- sase:referenced-by:end -->
