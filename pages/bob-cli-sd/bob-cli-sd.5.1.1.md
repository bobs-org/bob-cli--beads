# Bead: bob-cli-sd.5.1.1 — Compose dependent moves before capture closes

[Bead Pages](../README.md) / [bob-cli-sd.5.1](bob-cli-sd.5.1.md) / bob-cli-sd.5.1.1

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-sd.5](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-sd.5.md) · **Assignee:** `bob-cli-sd.5.1.1` · **Size:** medium
**Created:** 2026-12-01 07:08:53 EST · **Closed:** 2026-12-01 07:42:42 EST
**Plan:** [202612/capture\_moving\_closes.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/capture_moving_closes.md)

## Description

compose: wire the existing label-policy planner into guarded capture staging before cancel and complete recovery, retain per-source reports, publish the additive dependents result, preserve safe write ordering, and test the core gestures.

## Notes

[2026-12-01T12:42:42Z · bob-cli-sd.5.1.1] Wired MovePolicy::LABEL into capture staging before cancel/complete recovery. Verified: 12 compose CLI tests, 3 formatter unit tests, 55 existing cancel/complete/merge CLI tests, dependent_moves lib tests, just fmt, just lint, and sase tool run check (be929c93b1f8769da4dea2b6fed48aa0). No --epic-symbol leftovers.

## Dependencies

- **Blocks:** [bob-cli-sd.5.1.2](bob-cli-sd.5.1.2.md) ✓ · ⧖ 2026-12-01
- **Blocks:** [bob-cli-sd.5.1.4](bob-cli-sd.5.1.4.md) ✓ · ⧖ 2026-12-01

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-sd.5.1.1](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-sd.5.1.1/README.md) | [bob-cli-sd.5.1.1](bob-cli-sd.5.1.1.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`78c9265`](https://github.com/bobs-org/bob-cli/commit/78c9265bb820589f281e2ed7f689340f1151edbd) | feat(capture): compose label-policy dependent moves before close | [bob-cli-sd.5.1.1](bob-cli-sd.5.1.1.md) | 2026-12-01 07:43:50 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-sd.5.1.1][1] | Need the phase scope and design file | 3 |
| read-by | [agent:bob-cli-sd.5.1.2][2] | Need compose phase implementation evidence | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-sd.5.1.1/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-sd.5.1.2/README.md

<!-- sase:referenced-by:end -->
