# Bead: bob-cli-3o — Retire R8 legacy-child dependency readers after a week of zero legacy children

[Bead Pages](../README.md) / bob-cli-3o

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ✦ feature
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-3n.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-3n.land.md) · **Size:** medium
**Created:** 2026-10-02 23:16:01 EDT · **Closed:** 2026-10-26 15:33:15 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-cq][1] | 3o retired the R8 readers and pinned this key at 0; cq removes the pin |

_Plus 5 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-cq/README.md

<!-- sase:links:end -->

## Description

\## Feature proposal

Retire the R8 legacy-child dependency readers that epic bob-cli-3n kept for one release (docs/task-dependencies.md §10 "Legacy window"). Once `bob task-status-hooks --dry-run -f json` reports `legacy_dependency_children: 0` across a week of live hooks runs, remove:

- bob-cli: the R8 legacy-children reader (`src/native/task_dependencies/legacy.rs`), its use in promotion edges (`task_status_hooks/references.rs` dependency_edges), the R8 branches of the R1-R10 reconcile engine (`task_status_hooks/reconcile.rs`: adoption skipping covered ids, legacy count/report key), and the `legacy_dependency_children` output key (or keep it pinned at 0 for one more release, per the contract).
- bob-plugins navigation-hotkeys: `parseDependencyTransclusionBulletDetails` / `parseDependencyLegacyChildDetails` and the legacy fold inside `planDependencyEdit`, the R8 part of `recoveryDependencyReferences`, plus any surviving legacy sync helpers.
- Update docs/task-dependencies.md (§4 R8, §10) and the DP/DW/DR vectors that exercise legacy children, and the decision record's legacy-window wording if it states a date.

Proposed by bob-cli-3n.11 (publish phase, PROPOSED FOLLOW-UP note #1). The vault migration (bob-cli-3n.10) already folded all 34 legacy children into Depends-On lines (hooks legacy count 14 -> 0 on 2026-10-02), but the MacBook (the only hooks cron runner) was unreachable and had not yet been updated, so the week of live zero-legacy runs has not started.


Epic bob-cli-3n deliberately kept the legacy readers for one release so a mixed fleet (the MacBook's older hooks) and any unmigrated note keep working; removing them before a week of zero-legacy runs would contradict its own rollout contract. It is a time-gated cleanup after the epic, not remaining epic work.

## Notes

[2026-10-03T03:16:53Z · bob-cli-3n.land] Snoozed until 2026-10-12T09:00:00-04:00 (in 9d). Reason: Time-gated: needs a week of live hooks runs reporting legacy_dependency_children: 0, which cannot start until the MacBook hooks runner is updated after bob-cli-3n's remaining fixes land

[2026-10-12T09:48:15Z · bryanbugyi34@gmail.com] Re-snoozed until 2026-10-15T05:48:14-04:00 (in 3d), replacing the wake time 2026-10-12T09:00:00-04:00. Reason: Time-gated: needs a week of live hooks runs reporting legacy_dependency_children: 0, which cannot start until the MacBook hooks runner is updated after bob-cli-3n's remaining fixes land

[2026-10-13T19:35:14Z · bob-cli-7e.land] From bob-cli-7e.9 (BLOCKS lines rollout) PROPOSED FOLLOW-UP: BLOCKS membership (docs/task-dependencies.md §14.3) includes R8 legacy-child edges during the legacy window (BR21). Retiring the R8 readers removes those edges from the exported explicit edge set, so the next reconcile drops them from BLOCKS lines automatically; keep tests/cli/task_status_hooks/blocks.rs BR21 in step with the retirement.

[2026-10-23T21:19:35Z · bob-cli-an.6.land] Obsolescence sweep (bob-cli-an.6 lander): prerequisite met. The Mac hooks log /var/tmp/bob_task_status_hooks.log (bob 0.3.1) has 826 reports from about 2026-10-02 to 2026-10-23, all '0 legacy children': three weeks against the one-week gate. The R8 readers are still present (src/native/task_dependencies/legacy.rs), so the retirement is actionable.

[2026-10-26T19:33:15Z · bob-cli-an.6.6.6.5.6.5.5.6.6.6.6.6.6.land] Resolved by batch-14 phase bob-cli-an.6.6.6.5.6.5.5.6.6.6.6.6.6.4. Prerequisite re-verified before deletion: Mac hooks log 940 zero-legacy reports; athena dry run legacy_dependency_children 0. bob-cli 0f76d558 removed task_dependencies/legacy.rs, the R8 promotion edges in references.rs, and the R8 reconcile branches; docs/task-dependencies.md (§4 R8, §10, §14.3) and task-status-hooks docs, DP/DW/DR vectors, and BR21 updated. bob-plugins 241ca2d removed parseDependencyTransclusionBulletDetails, parseDependencyLegacyChildDetails, the planDependencyEdit legacy fold, and the R8 part of recoveryDependencyReferences. legacy_key = pin honored: the key stays a constant 0 (lander dry run on master confirms). Lander fixes for epic-caused breakage: bob-plugins 35bda67 retired the one-shot migrate-dependency-lines.mjs (a surviving legacy reader whose 18 tests failed once its helper was gone) and its tests, kept its published docs page as a retirement note, and updated the stage snapshot test (npm test 3814/3814, validate green); bob-cli d7cfa05c converted the fenced-scan lib test to a managed line (just check green). navigation-hotkeys deployed from master, 0 drift. Key removal follow-up filed as bob-cli-cq (snoozed until a release contains 0f76d558).

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-3o: Retire R8 legacy-child dependency readers after a week of zero legacy children [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-7e.land][1] | Triage bob-cli-7e follow-ups against related beads | 1 |
| read-by | [agent:bob-cli-an.6.6.6.5.6.5.5.6.6.6.6.6.6.4][2] | Need the original scope for the R8 legacy dependency reader retirement | 1 |
| read-by | [agent:bob-cli-an.6.6.6.5.6.5.5.6.6.6.6.6.6.land][3] | Confirm the close was recorded | 2 |
| read-by | [agent:bob-cli-an.6.6.6.5.6.5.5.6.6.6.6.6.land][4] | Need the scope for the batch-14 legacy-reader retirement phase | 1 |
| read-by | [agent:bob-cli-an.6.land][5] | Lander bob-cli-an.6 obsolescence sweep | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-7e.land/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-an.6.6.6.5.6.5.5.6.6.6.6.6.6.4/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-an.6.6.6.5.6.5.5.6.6.6.6.6.6.land.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-an.6.6.6.5.6.5.5.6.6.6.6.6.land.md
[5]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-an.6.land.md

<!-- sase:referenced-by:end -->
