# Bead: bob-cli-t7 — Bank UI queue-card-live and queue-card-reading fail on the pre-editor baseline

[Bead Pages](../README.md) / bob-cli-t7

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ⚙ ci
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-s9.15.1.8.1.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-s9.15.1.8.1.land.md) · **Size:** large
**Created:** 2026-12-02 17:44:43 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-m6][1] | Related runner or renderer; separate failure scopes identified during bob-cli-s9.15.1.8.1 landing |
| related | [bead:bob-cli-m7][2] | Related runner or renderer; separate failure scopes identified during bob-cli-s9.15.1.8.1 landing |

_Plus 1 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-m6/README.md
[2]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-m7/README.md

<!-- sase:links:end -->

## Description

Proposed by bob-cli-s9.15.1.8.1.2 note #2 (surface-acceptance outcome table, 2026-12-02). The phase reports sequential runs with one retry, then identical failures on clean pre-editor bob-plugins 52934af1650fbb01060701047cf6e42ec8239ffd and cdba25d6, including its fixed-environment sweep. This lander reviewed the audited notes and current runner source; it did not re-run these CDP cases. Raw /tmp logs were not durable artifacts, so reproduce before changing behavior. The queue-card-live and queue-card-reading assertions fail identically on both plugin trees and both tested environments. Investigate the card selection / expected queue rendering before assuming product or harness cause. The invalid-fence and walk-learn failures from the same sweep are separate existing tasks bob-cli-m6 and bob-cli-m7; do not duplicate them. Sized large because the cause is unlocalized and needs investigation/planning, not an assumed edit.

---

\## CI failure

- **Node:** `scripts/obsidian-bank-ui-e2e.cjs::queue-card-live,queue-card-reading`

The proposing phase reports the same failures after retry and on both the pre-epic baseline and current tree.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-t7: Bank UI queue-card-live and queue-card-reading fail on the pre-editor baseline [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-s9.15.1.8.1.land][1] | Confirm the prior lander's follow-up dispositions for bob-cli-s9.15.1.8.1 still hold | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-s9.15.1.8.1.land.md

<!-- sase:referenced-by:end -->
