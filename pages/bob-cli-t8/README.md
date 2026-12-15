# Bead: bob-cli-t8 — Off-clock Live Preview lp-OR11-chip and lp-OR12-chip fail on the pre-editor baseline

[Bead Pages](../README.md) / bob-cli-t8

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ⚙ ci
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-s9.15.1.8.1.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-s9.15.1.8.1.land.md) · **Size:** large
**Created:** 2026-12-02 17:44:50 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-gi][1] | Related runner or renderer; separate failure scopes identified during bob-cli-s9.15.1.8.1 landing |
| related | [bead:bob-cli-t9][2] | Related runner or renderer; separate failure scopes identified during bob-cli-s9.15.1.8.1 landing |

_Plus 1 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-gi/README.md
[2]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-t9/README.md

<!-- sase:links:end -->

## Description

Proposed by bob-cli-s9.15.1.8.1.2 note #2 (surface-acceptance outcome table, 2026-12-02). The phase reports sequential runs with one retry, then identical failures on clean pre-editor bob-plugins 52934af1650fbb01060701047cf6e42ec8239ffd and cdba25d6, including its fixed-environment sweep. This lander reviewed the audited notes and current runner source; it did not re-run these CDP cases. Raw /tmp logs were not durable artifacts, so reproduce before changing behavior. Both off-clock-link-chips and event-link-times runners fail the shared lp-OR11-chip and lp-OR12-chip checks. Diagnose the shared Live Preview fixture/render path and restore the expected chip semantics. Existing bob-cli-gi is a Reading-view status/progress defect, not these LP chip assertions. Do not duplicate the shared OR checks in a second event-times task. Sized large because the cause is unlocalized and needs investigation/planning, not an assumed edit.

---

\## CI failure

- **Node:** `scripts/obsidian-off-clock-link-chips-e2e.cjs::lp-OR11-chip,lp-OR12-chip`

The proposing phase reports the same failures after retry and on both the pre-epic baseline and current tree.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-t8: Off-clock Live Preview lp-OR11-chip and lp-OR12-chip fail on the pre-editor baseline [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-s9.15.1.8.1.land][1] | Confirm the prior lander's follow-up dispositions for bob-cli-s9.15.1.8.1 still hold | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-s9.15.1.8.1.land.md

<!-- sase:referenced-by:end -->
