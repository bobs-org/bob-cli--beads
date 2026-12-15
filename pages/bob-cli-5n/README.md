# Bead: bob-cli-5n — sase plan propose archives the scratch plan before publishing its links: inlet

[Bead Pages](../README.md) / bob-cli-5n

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-5k.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-5k.land.md) · **Size:** medium
**Created:** 2026-10-07 21:34:03 EDT · **Closed:** 2026-10-28 11:18:55 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-21][1] | the store outage that exposed the half-done propose path |
| related | [bead:bob-cli-5m][2] | sibling sase hardening from the same outage |

_Plus 2 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-21/README.md
[2]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-5m/README.md

<!-- sase:links:end -->

## Description

`sase plan propose` moves the scratch plan into the plans archive before publishing its `links:` inlet. When publication fails, the plan is archived with no approval gate and no handoff. Validate or publish the inlet first, or roll the move back on failure.

---

\## Bug

- **Location:** `sase plan propose: move_plan_to_sase runs before publish_plan_artifact_link_inlet`

Repo: sase (external project; open it with `/sase_repo` before reading or editing). Proposed by phase bead bob-cli-5k.4 (note #2, PROPOSED FOLLOW-UP) during epic bob-cli-5k; triaged by bob-cli-5k.land.

Repro:
- Agent 0wk reproduced this on 2026-10-04 (sase checkout aeccf84357, recorded as a +1 on bob-cli-21). It ran `sase plan propose` on a tale plan whose frontmatter has a `links:` inlet, while the artifact-link store was invalid.
- The command crashed in `publish_plan_artifact_link_inlet` -> `load_artifact_rows` -> `assert_healthy`.
- That crash happens after `move_plan_to_sase` has already consumed the scratch file into `~/.sase/plans/YYYYMM/`, and before the pending-handoff marker is written.
- The proposal is left half-done: the plan is archived, there is no approval gate, and the runner is not handed off.
- Workaround used: move the archived file back to the scratch path, drop `links:`, and re-propose.
- The store is valid again since bob-cli-5k.4's repair, but any other inlet-publication failure (an invalid ref, a lock timeout, or a future store problem) still takes this path, because the ordering is unchanged.


Impact: an agent's plan proposal silently stops halfway. The scratch plan is gone, no approval notification is raised, and the turn does not hand off, so the agent has to discover and hand-repair the archive.

Desired remediation: validate (or publish) the `links:` inlet before consuming the scratch plan. Alternatively, roll the archive move back when inlet publication fails, so a failure leaves the scratch plan in place with a clear error. Add regression coverage with a store or inlet that fails publication.

## Notes

[2026-10-28T15:18:55Z · bob-cli-df.land] Inlet rollback verified at SASE 9a38ff35b1: plan formatting/metadata/handler suite passed (67-test recovery+plan set includes test_plan_command_handler_formatting, metadata, handler). Inlet error, generic store/lock error, and absent canonical ref restore original scratch and unlink archive before gate/handoff. Regression tests in tests/test_plan_command_handler_formatting.py pass. No facade change; close_provenance API intact.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-5n: sase plan propose archives the scratch plan before publishing its links: inlet [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-an.6.land][1] | Lander bob-cli-an.6 obsolescence sweep | 1 |
| read-by | [agent:bob-cli-df.3][2] | Need original task scope for inlet failure | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-an.6.land.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-df.3/README.md

<!-- sase:referenced-by:end -->
