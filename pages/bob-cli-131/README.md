# Bead: bob-cli-131 — Bank UI e2e marks-visible checks miss rows when the cursor is at the top of the month note

[Bead Pages](../README.md) / bob-cli-131

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⚙ ci
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.bob-cli-12t--code](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-12t.md) · **Size:** large
**Created:** 2026-12-22 10:05:56 EST

## Description

`scripts/obsidian-bank-ui-e2e.cjs` in bob-plugins fails four cases in real Obsidian
(athena, `xvfb-run`, 2026-12-22): `marks-visible-flagged`, `marks-visible-after-checked`,
`marks-visible-after-just-left` and `marks-visible-after-untouched`, each with
"no visible line for <payee>". Found while verifying bob-cli-12t.

The same four cases failed on the bob-ledger-tools build of 4ffa0c52 without that work and
on the build with it, run side by side, so bob-cli-12t did not cause them.

The rows are fine whenever the editor is scrolled to them: with the cursor on the
ShopRite row, `marks-visible-untouched-smashburger` and `-flagged` pass, and the file
bytes never change. The failing checks run with the cursor on line 0 or just after opening
the note. Likely cause, not proven: `assertBankAmountVisible` reads `.cm-line` nodes, and
CodeMirror only renders lines near the viewport, so rows below the month card are missing
from the DOM. If so, scroll the row into view before each check.

---

\## CI failure

- **Node:** `scripts/obsidian-bank-ui-e2e.cjs::marks-visible-after-checked`

The same four cases failed in both live runs, one on the unmodified bob-ledger-tools build and one on the bob-cli-12t build.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-131: Bank UI e2e marks-visible checks miss rows when the cursor is at the top of the month note [open]"]
```
