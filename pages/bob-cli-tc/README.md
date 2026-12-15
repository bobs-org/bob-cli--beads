# Bead: bob-cli-tc — Task-drawers requirement expansion and bold promotion fail on the pre-editor baseline

[Bead Pages](../README.md) / bob-cli-tc

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ⚙ ci
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-s9.15.1.8.1.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-s9.15.1.8.1.land.md) · **Size:** large
**Created:** 2026-12-02 17:45:14 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-tb][1] | Related runner or renderer; separate failure scopes identified during bob-cli-s9.15.1.8.1 landing |

_Plus 1 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-tb/README.md

<!-- sase:links:end -->

## Description

Proposed by bob-cli-s9.15.1.8.1.2 note #2 (surface-acceptance outcome table, 2026-12-02). The phase reports sequential runs with one retry, then identical failures on clean pre-editor bob-plugins 52934af1650fbb01060701047cf6e42ec8239ffd and cdba25d6, including its fixed-environment sweep. This lander reviewed the audited notes and current runner source; it did not re-run these CDP cases. Raw /tmp logs were not durable artifacts, so reproduce before changing behavior. Requirement expansion and promotion preserving bold drawer titles fail identically on the baseline and current builds. Retain exact case names and source bytes on reproduction, then fix the responsible fixture or renderer/writer while preserving true-case bold drawer titles and owner-derived requirements. This is distinct from the task-reqs file/drop key failures. Sized large because the cause is unlocalized and needs investigation/planning, not an assumed edit.

---

\## CI failure

- **Node:** `scripts/obsidian-task-drawers-e2e.cjs::requirement-expansion,promote-bold`

The proposing phase reports the same failures after retry and on both the pre-epic baseline and current tree.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-tc: Task-drawers requirement expansion and bold promotion fail on the pre-editor baseline [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-s9.15.1.8.1.land][1] | Confirm the prior lander's follow-up dispositions for bob-cli-s9.15.1.8.1 still hold | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-s9.15.1.8.1.land.md

<!-- sase:referenced-by:end -->
