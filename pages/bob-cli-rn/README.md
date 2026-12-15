# Bead: bob-cli-rn — Prune unreachable pre-cabinet Properties-foot CSS (foot-chevron, legacy fold rows) with a screenshot diff

[Bead Pages](../README.md) / bob-cli-rn

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ✦ feature
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.bob-cli-qq.10.land` · **Size:** small
**Created:** 2026-11-27 18:16:50 EST

## Description

\## Feature proposal

Prune the pre-cabinet Properties-foot CSS that switch-on (bob-plugins 64268af9) left
unreachable in `plugins/bob-ledger-tools/styles.css`. Proposed by bob-cli-qq.10.5
note #1. The land agent narrowed the scope:

- `.bob-property-card-foot-disclosure` is **still live**. `240wk-plugin-cabinet-chrome.js:251`
  builds the Properties cabinet button with `PROPERTY_CARD_FOOT_CLASS + "-disclosure"`,
  and the card-foot, property-editor, record-card, ref-card, bank-ui, and
  frontmatter-takeover runners and `test-ledger-tools-record-sheet.cjs` select it. Keep
  it, or move its rules into the Cabinets region on purpose.
- `.bob-property-card-foot-chevron` (styles.css ~12346-12350) has no emitter in
  `src/`, so it is dead.
- Audit the legacy fold-row and foot rules that only unmapped fold kinds (`240s`
  fallback) can reach. Remove what is unreachable, and confirm there are no visual
  changes with a light/dark, narrow/wide screenshot diff from the cabinets runner.


Dead CSS has no user-visible effect, and proving the removal safe needs a real-Obsidian screenshot diff. The cabinets epic closed on its acceptance and smoke evidence, so this is post-go-live maintenance.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-rn: Prune unreachable pre-cabinet Properties-foot CSS (foot-chevron, legacy fold rows) with a screenshot diff [ready]"]
```
