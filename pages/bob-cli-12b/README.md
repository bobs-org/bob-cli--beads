# Bead: bob-cli-12b — Fix the commitments-only explanation of review attention in docs/freshness.md

[Bead Pages](../README.md) / bob-cli-12b

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-129](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-129/README.md) · **Size:** small
**Created:** 2026-12-21 21:49:47 EST

## Description

At 6ba5590d the status bar paragraph in docs/freshness.md still describes the commitments-only s rule from c50f8895. Align the dot and bob walks descriptions there with decisions:review-attention-follows-the-walk and docs/walks.md S1, S2 and S7. Keep the difference between commitments and total landings clear. Documentation only. Run just docs-check.

---

\## Bug

- **Location:** `docs/freshness.md:644 (desktop walker footer paragraph)`

Run rg -n "marks due commitments|commitments > 0" docs/freshness.md. Compare with review_family in src/native/walks/mod.rs and the assertions in tests/cli/walks.rs s1_only_rotten_due_lights_rotten and s2_only_post_due_lights_post. Both assert attention with zero commitments.

Readers can mistake a working review indicator for a bug after finishing commitments.

## References

- file:explicit:43ea28382d9b4ecc9afe3aa1

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-12b: Fix the commitments-only explanation of review attention in docs/freshness.md [open]"]
```
