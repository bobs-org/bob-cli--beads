# Bead: bob-cli-rm — Narrow cabinet pick overlay: shed the ▸/▾ state glyphs before nouns truncate to one letter at 420 px

[Bead Pages](../README.md) / bob-cli-rm

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ✦ feature
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.bob-cli-qq.10.land` · **Size:** small
**Created:** 2026-11-27 18:15:51 EST

## Description

\## Feature proposal

At 420 px the armed `_` footer overlay (bob-plugins
`plugins/bob-ledger-tools/src/122-walker-footer-host.js` `walkerFooterOverlayFit` plus
the `Walker footer overlay` CSS region) correctly sheds `esc` first and keeps the
`▤ Cabinets` label and the keycaps whole. With four cabinets, though, each noun gets
about 6 px and renders as its first letter ("1 A▾ 2 N▾ …"). Proposal (bob-cli-qq.10.4
note #3): add a fit step that sheds the ▸/▾ state glyphs after `esc` and before nouns
truncate, so short nouns stay readable. Optionally abbreviate nouns only as the last
step. Extend `scripts/preview-walker-footer.cjs` and the
`420px cabinet overlay sheds esc …` runner self-test with a four-cabinet narrow
fixture. Evidence: the go-3/go-4 `footer-*-narrow-armed` captures in
file:explicit:36ae0363a0a42f0422dbe45c.


The shipped contract (label and keycaps never clip, esc sheds first, nouns truncate with an ellipsis) holds and acceptance recorded GO, so this readability refinement goes beyond the cabinets epic's acceptance bars.

## References

- file:explicit:36ae0363a0a42f0422dbe45c

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-rm: Narrow cabinet pick overlay: shed the ▸/▾ state glyphs before nouns truncate to one letter at 420 px [ready]"]
```
