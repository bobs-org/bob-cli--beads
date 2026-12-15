# Bead: bob-cli-7q — Consumption parity: reconcile, task\_complete retirement, and bob-plugins adopt capture's keep-notes, only-emptied, identity matching

[Bead Pages](../README.md) / bob-cli-7q

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ✦ feature
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-7n.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-7n.land.md) · **Size:** large
**Created:** 2026-10-14 15:20:27 EDT · **Closed:** 2026-11-05 19:55:33 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-7l][1] | bob-cli-7l fixed the same unreported/over-broad Pomodoro deletion for capture only; this extends it to the other consumption paths |
| related | [bead:bob-cli-8d][2] | Adjacent consumption policy proposal; preserve the distinct accepted cleanup contract |
| related | [bead:bob-cli-g4][3] | Adjacent cross-engine parity gap about deleting emptied Pomodoro entries (consumption paths); a fix for g4's close-deferral deletion should stay consistent with 7q's only-emptied rule |
| related | [bead:bob-cli-v8][4] | Closed sibling parity task for blocked-link consumption keep-notes; this bug is the canceled-reference pass it did not cover |

_Plus 6 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-7l/README.md
[2]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-8d/README.md
[3]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-g4/README.md
[4]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-v8/README.md

<!-- sase:links:end -->

## Description

Proposed by the bob-cli-7n land agent from plan:202610/capture_star_blocks.md §8 ("Deliberately not doing"). The plan named these as follow-ups ("Parity is a follow-up (§8)"), but no phase recorded a PROPOSED FOLLOW-UP note for them.

Epic bob-cli-7n gave capture (`&`, `*`, and the link-guard Consume branches) a capture-only consumption behaviour through `task_status_hooks::apply_blocked_consumption_with_options` (src/native/task_status_hooks/structure.rs ~553-628) with `keep_notes` / `only_emptied`:
- PDL8: a consumed link-only bullet with children keeps its notes as plain text.
- PDL9: an entry is deleted only when this capture emptied it.
- PDL10: links match by resolved `(path, block id)` identity.
- PDL11: removals are reported.

Three other consumption/retirement paths still use the older behaviour:
1. `bob task reconcile` blocked-link consumption (`sync.rs` ~426 and ~1258). It removes the whole subtree (PDL7) and deletes every childless entry via `plan_empty_pomodoro_removals`.
2. `task_complete` retirement (`src/native/task_complete/retirement.rs:168`). It calls `plan_empty_pomodoro_removals`, so a completion deletes every childless Pomodoro entry, including unrelated placeholders it never touched. That is the class of defect bob-cli-7l fixed for capture.
3. bob-plugins Depends-On consumption, which removes the whole subtree.

The result is that the same Blocked task's Task Link loses its authored notes, or an unrelated placeholder entry vanishes, depending on which surface consumed it.

Proposal: decide whether reconcile, task_complete retirement, and bob-plugins should adopt capture's PDL8–PDL10 (keep notes, only-emptied, identity). Record the decision, then implement it, with parity vectors in docs/task-dependencies.md §13.14.

Out of scope for bob-cli-7n because the accepted plan deliberately kept reconcile/plugins on PDL7 in v1. Changing it needs its own decision and touches reconcile and bob-plugins, not just capture.

---

\## Feature proposal

Bring reconcile blocked-link consumption, task_complete retirement's empty-entry pass, and bob-plugins Depends-On consumption to capture's PDL8 keep-notes, PDL9 only-emptied, and PDL10 identity matching, after recording the decision.

The bob-cli-7n plan (§3, §8) deliberately kept reconcile and plugins on PDL7 for v1. Parity needs its own decision and spans reconcile, task_complete, and the bob-plugins repo.

## Notes

[2026-11-06T00:55:33Z · bob-cli-h8.land] Both halves landed under decision consumption_parity=yes. bob: ff1a7524 (bob-cli-h8.12) moves reconcile and task_complete retirement onto keep-notes, only-emptied, and identity matching, and never deletes a closed row with recorded time. plugins: bob-plugins 9d24e42 (bob-cli-h8.13) does the same for Depends-On consumption, with docs in 4fa96e15. docs/task-dependencies.md §13.14 PDL7-PDL14 pins the parity vectors. The decision record is decisions:consumption-keeps-notes-and-recorded-time. bob-plugins full npm test passes the dependency-consumption suites in UTC and New York (2026-11-05).

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-7q: Consumption parity: reconcile, task_complete retirement, and bob-plugins adopt capture's keep-notes, only-emptied, identity matching [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-an.6.land][1] | Lander bob-cli-an.6 obsolescence sweep | 3 |
| read-by | [agent:bob-cli-h8.13][2] | Check whether the linked consumption parity task is already resolved | 1 |
| read-by | [agent:bob-cli-h8.land][3] | Check status of task beads the epic was meant to close | 2 |
| read-by | [agent:bob-cli-ux.land][4] | Check if reconcile keep-notes parity already covers the bob-cli-ux.9 cancelled-link authored-notes follow-up | 1 |
| read-by | [agent:research.3b.cdx][5] | Recheck final selected task statuses before writing ranked report | 2 |
| read-by | [agent:research.3b.final][6] | Check scope, repo location and conflict surface of contested candidates for the consolidated ranking | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-an.6.land.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-h8.13/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-h8.land/README.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-ux.land/README.md
[5]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.3b.cdx/README.md
[6]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.3b.final/README.md

<!-- sase:referenced-by:end -->
