# Bead: bob-cli-xm — bob bank check suggests match text that fails once saved: masked digits and commas

[Bead Pages](../README.md) / bob-cli-xm

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-x9.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-x9.land.md) · **Size:** medium
**Created:** 2026-12-12 20:16:09 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-xn][1] | The create form shows the match text that bank check suggests |

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-xn/README.md

<!-- sase:links:end -->

## Description

Proposed by bob-cli-x9.9 (PROPOSED FOLLOW-UP note #1), triaged by the bob-cli-x9 land agent. Both cases predate that epic, and the phase reproduced both with a throwaway CLI test.

`bob bank check` now proves each suggested text against the journal, but that proof does not cover what happens when the text is saved and used.

1. **Masked number.** Monthly charges named `ACME HOSTING 48213`, `48999`, and so on suggest `Acme Hosting ••••`. The journal is masked, so check matches it. `bob bank import` matches the raw statement text, so the next imported row gets no subscription link.
2. **Comma.** `Boxwood, Inc Media` is suggested as one text, but `bob records new` splits list values on commas (`split_list_members`, `src/native/records/schema.rs`) and writes two: `Boxwood` and `Inc Media`.

**Fix.** In `candidate_needle` and `shared_needles` (`src/native/bank/check_subscriptions.rs`), refuse a needle that holds `•` or a comma and try the longest safe part instead. Run it through the existing journal proof, and fall back to `match: null` as the epic's `uncertain_needle = omit_needle` decision requires. Add a CLI test that runs the suggested command and then imports a further charge.

---

\## Bug

- **Location:** `src/native/bank/check_subscriptions.rs candidate_needle
`

Import three monthly charges named `ACME HOSTING 48213`, `ACME HOSTING 48999`, `ACME HOSTING 47001`; run `bob bank check`; run the suggested command; import a fourth. The fourth row is not linked. Repeat with `BOXWOOD, INC MEDIA` and read the new record: `match` has two entries.


A pasted suggestion silently misses later charges, or matches another merchant that shares one half of the name.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-xm: bob bank check suggests match text that fails once saved: masked digits and commas [ready]"]
```
