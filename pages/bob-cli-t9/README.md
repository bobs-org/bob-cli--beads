# Bead: bob-cli-t9 — Event-link-times shared-pill looks and row-height assertions fail on the pre-editor baseline

[Bead Pages](../README.md) / bob-cli-t9

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ⚙ ci
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-s9.15.1.8.1.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-s9.15.1.8.1.land.md) · **Size:** large
**Created:** 2026-12-02 17:44:56 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-gi][1] | Related runner or renderer; separate failure scopes identified during bob-cli-s9.15.1.8.1 landing |
| related | [bead:bob-cli-t8][2] | Related runner or renderer; separate failure scopes identified during bob-cli-s9.15.1.8.1 landing |

_Plus 1 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-gi/README.md
[2]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-t8/README.md

<!-- sase:links:end -->

## Description

Proposed by bob-cli-s9.15.1.8.1.2 note #2 (surface-acceptance outcome table, 2026-12-02). The phase reports sequential runs with one retry, then identical failures on clean pre-editor bob-plugins 52934af1650fbb01060701047cf6e42ec8239ffd and cdba25d6, including its fixed-environment sweep. This lander reviewed the audited notes and current runner source; it did not re-run these CDP cases. Raw /tmp logs were not durable artifacts, so reproduce before changing behavior. The event-link-times sweep fails shared-pill looks, row-height, and progress-link checks on baseline and current trees. Preserve appearance and geometry contracts while deciding whether fixtures or product are wrong. Track the shared lp-OR11/12 chip cases separately. The progress-link symptom may overlap bob-cli-gi (Reading ledger progress); establish its exact surface and link to gi rather than assuming a common root. Sized large because the cause is unlocalized and needs investigation/planning, not an assumed edit.

---

\## CI failure

- **Node:** `scripts/obsidian-event-link-times-e2e.cjs::EP6-shared-pill-look,toggle-row-height`

The proposing phase reports the same failures after retry and on both the pre-epic baseline and current tree.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-t9: Event-link-times shared-pill looks and row-height assertions fail on the pre-editor baseline [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-s9.15.1.8.1.land][1] | Confirm the prior lander's follow-up dispositions for bob-cli-s9.15.1.8.1 still hold | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-s9.15.1.8.1.land.md

<!-- sase:referenced-by:end -->
