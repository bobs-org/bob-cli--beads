# Bead: bob-cli-vx — Make bank subscription candidate needles stable across payment IDs

[Bead Pages](../README.md) / bob-cli-vx

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.i2--code` · **Size:** medium
**Created:** 2026-12-08 09:35:14 EST · **Closed:** 2026-12-12 19:37:34 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-kt][1] | The subscriptions-album candidate feature established this finding surface; this bug narrows the candidate hint and grouping behavior. |

_Plus 4 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-kt/README.md

<!-- sase:links:end -->

## Description

On the plan's original bank state, `bob bank check -f json` proposed `match=Google Cloud 4l2t4` and grouped `GOOGLE *CLOUD KLCW` separately. The approved vault fix now uses stable match needles; this task tracks the candidate generator.

---

\## Bug

- **Location:** `src/native/bank/check_subscriptions.rs::candidate_needle`

With recurring Google Cloud rows `Google Cloud 4l2t4` and `GOOGLE *CLOUD KLCW`, run `bob bank check -f json`; the hint includes the per-payment ID and the descriptions are split into separate merchant groups.

Paste-ready candidate hints can create records that miss later charges, while grouping can hide earlier charges from the same subscription.

## Notes

[2026-12-13T00:37:34Z · bob-cli-x9.9] Fixed in phase bob-cli-x9.9. Before: four new unit tests failed on the old code. Four monthly Google Cloud charges in both spellings gave two candidates, with match "Google Cloud 4l2t4" and "Google Cloud Z7pm1"; the reported two-charge state also suggested "Google Cloud 4l2t4". After: the four charges give one candidate with match ["Google Cloud", "GOOGLE *CLOUD"]. A CLI test runs the suggested create command and the new record owns all four charges. The reported two-charge state is now listed with match null and no rule. merchant_key is unchanged, and bank check findings on the real vault were identical before and after. just check and just docs-check pass.

## References

- file:explicit:652e82adbe3fe73494fc1824

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-vx: Make bank subscription candidate needles stable across payment IDs [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-x9.9][1] | Confirm it is still unowned before closing | 2 |
| read-by | [agent:research.6i.cdx][2] | Compare candidate impact, known evidence, and scope for ranked bug research | 1 |
| read-by | [agent:research.6i.final][3] | Lead researcher: verify status/size of candidate beads for consolidated bug-fix ranking | 2 |
| read-by | [agent:research.6i.mus][4] | Review task beads to identify real bugs for ranked epic list | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-x9.9/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.6i.cdx/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.6i.final/README.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.6i.mus/README.md

<!-- sase:referenced-by:end -->
