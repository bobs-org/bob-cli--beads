# Bead: bob-cli-to — Bank Card tile overlaps the species word at 375 px in preview-property-cards

[Bead Pages](../README.md) / bob-cli-to

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-t6.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-t6.land/README.md) · **Size:** large
**Created:** 2026-12-03 07:42:09 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-r6][1] | Adjacent narrow-width property-card title-block layout work; a fix could collide. |

_Plus 1 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-r6/README.md

<!-- sase:links:end -->

## Description

Found by the bob-cli-t6 land agent while triaging bob-cli-t6.2 (PROPOSED FOLLOW-UP note #2).

`scripts/preview-property-cards.cjs` (bob-plugins) fails its structural gate for the Bank Card at
375 px in both themes: "tile overlaps the species word" for bank-light-375-expanded,
bank-light-375-collapsed, bank-dark-375-expanded, and bank-dark-375-collapsed. The assertion
(added by f16ddeaa, bob-cli-o6.4.1.3) requires the tile's right edge to sit left of the species
word. It reproduces on bob-plugins master 27bd635c and on the pre-vault-root tree 8655c7f0, so the
vault-root epic did not cause it (the Root Card's 8/8 preview cases pass). Root cause not yet
identified: it may be a real narrow-pane layout overlap in the Bank Card title block or a
harness geometry issue specific to the bank fixture.

---

\## Bug

- **Location:** `bob-plugins scripts/preview-property-cards.cjs bank-*-375-* cases; Bank Card title block (bob-ledger-tools 248b/241m, styles.css)`

In bob-plugins: xvfb-run -a node scripts/preview-property-cards.cjs -e /snap/obsidian/current/app/obsidian -o $(mktemp -d) -> Error: Visual changes in bank-light-375-expanded, bank-light-375-collapsed, bank-dark-375-expanded, bank-dark-375-collapsed (tile overlaps the species word). Reproduced on 27bd635c and 8655c7f0.

Bank Card title block may overlap at narrow pane widths, and the shared property-card visual gate cannot pass for any card work.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-to: Bank Card tile overlaps the species word at 375 px in preview-property-cards [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-t6.land][1] | Confirm links | 2 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-t6.land/README.md

<!-- sase:referenced-by:end -->
