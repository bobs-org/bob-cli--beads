# Bead: bob-cli-tb — Task requirements Ctrl+\] and Alt+\[ file/drop acceptance fails on the pre-editor baseline

[Bead Pages](../README.md) / bob-cli-tb

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ⚙ ci
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-s9.15.1.8.1.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-s9.15.1.8.1.land.md) · **Size:** large
**Created:** 2026-12-02 17:45:08 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-tc][1] | Related runner or renderer; separate failure scopes identified during bob-cli-s9.15.1.8.1 landing |

_Plus 1 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-tc/README.md

<!-- sase:links:end -->

## Description

Proposed by bob-cli-s9.15.1.8.1.2 note #2 (surface-acceptance outcome table, 2026-12-02). The phase reports sequential runs with one retry, then identical failures on clean pre-editor bob-plugins 52934af1650fbb01060701047cf6e42ec8239ffd and cdba25d6, including its fixed-environment sweep. This lander reviewed the audited notes and current runner source; it did not re-run these CDP cases. Raw /tmp logs were not durable artifacts, so reproduce before changing behavior. Four Ctrl+] / Alt+[ file/drop cases failed identically on baseline and current builds. Retain the exact failing case names on reproduction, distinguish key dispatch/fixture failures from writer defects, and restore the existing requirement semantics. Preserve decisions:task-reqs-are-met-with-their-task and decisions:drawers-keep-their-names. Do not infer that four failures have four independent roots. Sized large because the cause is unlocalized and needs investigation/planning, not an assumed edit.

---

\## CI failure

- **Node:** `scripts/obsidian-task-reqs-e2e.cjs::file-drop-gestures`

The proposing phase reports the same failures after retry and on both the pre-epic baseline and current tree.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-tb: Task requirements Ctrl+] and Alt+[ file/drop acceptance fails on the pre-editor baseline [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-s9.15.1.8.1.land][1] | Confirm the prior lander's follow-up dispositions for bob-cli-s9.15.1.8.1 still hold | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-s9.15.1.8.1.land.md

<!-- sase:referenced-by:end -->
