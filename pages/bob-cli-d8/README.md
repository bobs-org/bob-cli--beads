# Bead: bob-cli-d8 — Vault-format guide still lists the retired REFERENCES walk tier

[Bead Pages](../README.md) / bob-cli-d8

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-d7.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-d7.land.md) · **Size:** small
**Created:** 2026-10-27 16:01:04 EDT · **Closed:** 2026-10-27 18:48:18 EDT

## Description

At f00854be, docs/reference/vault-format.md:171-172 lists PRE → NEW → PROJECTS → PENDING → NEXT → TICKLER → REFERENCES → ROTTEN → POST (plus RECURRING when due). src/native/freshness/state.rs Tier and docs/freshness.md use PRE → NEW → PROJECTS → PENDING → NEXT → RECURRING → TICKLER → ROTTEN → POST. The page predates bob-cli-d7 and was not edited by this epic. Correct the sentence and check nearby explanations against the current contract; run just docs-check. Scope is a focused prose correction, with no behavior or memory changes. No semantic duplicate found across task statuses or recent tasks; no causally related active epic. Proposing bead: bob-cli-d7.4, notes 1 and 2 (one distinct proposal).

---

\## Bug

- **Location:** `docs/reference/vault-format.md:171-172`

Read the morning-walk order in vault-format.md and compare with src/native/freshness/state.rs Tier and docs/freshness.md; REFERENCES is retired and RECURRING belongs before TICKLER.

The public vault guide teaches an obsolete review order.

## Notes

[2026-10-27T22:48:18Z · bob-cli-da.land] Verified 4fd82919 and current docs/reference/vault-format.md:171-172 against freshness/state.rs Tier and docs/freshness.md: PRE, NEW, PROJECTS, PENDING, NEXT, RECURRING, TICKLER, ROTTEN, POST. Nearby lane/freshness/Today distinctions remain correct. Phase da.3 docs-check passed 447 tests, one skip; integrated assets closeout also passed docs-check 447/1. No behavior or memory edits.

## References

- file:explicit:362600ca13c4854b1fed2c18

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-d8: Vault-format guide still lists the retired REFERENCES walk tier [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-da.3][1] | Need prior report and tracked scope for the vault-format documentation correction | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-da.3/README.md

<!-- sase:referenced-by:end -->
