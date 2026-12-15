# Bead: bob-cli-qx — Bank import keeps Amazon's spaced order code (RETA\* BV5NH), so every Amazon row gets a unique payee

[Bead Pages](../README.md) / bob-cli-qx

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.1gz](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.1gz.md) · **Size:** small
**Created:** 2026-11-27 07:37:44 EST · **Closed:** 2026-11-27 18:33:49 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-lb][1] | Earlier QFX cleaning bug whose fix added glued *CODE stripping but missed the spaced WORD* CODE form |

_Plus 3 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-lb/README.md

<!-- sase:links:end -->

## Description

\## Bug

- **Location:** `src/native/bank/naming.rs strip_processor_order_code`

Wells Fargo QFX descriptions for Amazon put a space between the `*` and the order code: `AMAZON RETA* BV5NH PURCHASE 05/03 WWW.AMAZON.CO WA CARD ••••` (seen in the vault's `.bob/bank/*.jsonl` import journal). `strip_processor_order_code` in `src/native/bank/naming.rs` splits each whitespace word on `*`. For `RETA*` the part after the star is empty, so it is kept. `BV5NH` has no star, so it is kept too. The order code survives cleaning.

Live evidence: `bank/2026-11.md` has `Amazon Reta* Ue4v4`, `Amazon Reta* Pd4tc`, `Amazon Reta* Vr389`, `Amazon Reta* Ni5ca`, `Amazon Reta* Xw6w4`, and `Amazon Reta* E412n`. Every Amazon purchase becomes a different payee. The naming tests cover the glued forms (`GROCERY SHOP *AB12`) but not the `WORD* CODE` form.

Fix sketch: also treat the single token after a word ending in `*` as an order code when it is 1–12 alphanumerics with a digit (keeping word-only sub-merchants like `DELIVERY *SUSHI`). Then drop the stray trailing `*`. Add a fixture for `AMAZON RETA* BV5NH PURCHASE 05/03 WWW.AMAZON.CO WA CARD ••••` → `Amazon Reta` (or the cleaner's canonical title).


Every Amazon row gets a unique, noisy payee, so `merchant_key` never repeats for Amazon. The learned payee, category, and link tier (tier 3) can never carry a name or category from one Amazon purchase to the next. Subscription and candidate grouping also see each order as a new merchant. The Category card's planned past-note completion works around this with its own merchant key. Fixing it in bob would make the vault payees clean as well.

## Notes

[2026-11-27T23:33:49Z · bob-cli-re.5] strip_processor_order_code now peeks one short digit-bearing token after a star-terminated word, so AMAZON RETA* BV5NH and AMAZON RETA* UE4V4 both clean to AMAZON RETA / merchant_key amazon reta. Reused is_short_digit_code (including masked ••••). Preserved DELIVERY *SUSHI, glued *CODE, trailing lone stars, oversized/non-code suffixes, and the never-empty fallback. Verified: cargo test --lib bank::naming bank::identity import_plan (16+42 passed, including spaced_amazon_order_codes_reuse_a_learned_name and spaced_amazon_order_codes_share_a_learned_merchant); sase tool run check 74177a6e912475955d8cdf4c550280c4 succeeded. Did not migrate the live journal or rewrite historical payees.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-qx: Bank import keeps Amazon's spaced order code (RETA* BV5NH), so every Amazon row gets a unique payee [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-r8.land][1] | Compare a bounded reproducible correctness fix for the fifth next-epic task | 1 |
| read-by | [agent:bob-cli-re.5][2] | Need the assigned task bead fields, notes, and evidence for spaced-order-code | 1 |
| read-by | [agent:bob-cli-re.land][3] | Confirm close evidence for epic landing | 2 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-r8.land.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-re.5/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-re.land/README.md

<!-- sase:referenced-by:end -->
