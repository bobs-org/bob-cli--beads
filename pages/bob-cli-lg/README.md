# Bead: bob-cli-lg — Deploy the bank Category card plugins (bob-ledger-tools, task-status-cycler, bob-navigation-hotkeys) to the Mac before Bryan's next Monday bank walk

[Bead Pages](../README.md) / bob-cli-lg

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ✦ feature · **+1 reports:** +1
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-lc.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-lc.land.md) · **Size:** small
**Created:** 2026-11-13 16:43:16 EST · **Closed:** 2026-11-17 11:08:03 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-li][1] | Both unblock bank plugin rollout, but li is apollo configuration convergence and lg is Mac deployment after SSH recovery |

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-li/README.md

<!-- sase:links:end -->

## Description

Athena already has the Category-card landing-fixes in `bob-ledger-tools` (`bob-bank-category-card`, save-before-refresh, amount-first header). Vault git ignores `.obsidian/plugins/bob-ledger-tools/`, so every host needs its own `bob plugins sync`.

`ssh -o ConnectTimeout=8 -o BatchMode=yes mac` timed out to `kellys-macbook-pro.tail297af1.ts.net` during this remaining-work tale (same as `bob-cli-lc.7` and landing).

When the Mac is reachable:

1. Update its bob-plugins checkout to the commit that contains class `bob-bank-category-card` (parent `274f1db` plus this tale's stitch on bob-plugins).
2. Run `bob plugins sync` for `bob-ledger-tools`, `task-status-cycler`, and `bob-navigation-hotkeys`. Never `-F` unless Bryan approves dropping a protected deploy.
3. Confirm the Mac vault `bob-ledger-tools` `main.js` / `styles.css` contain `bob-bank-category-card`, and that cycler still delegates `claimRowClose` and nav still exposes `recordJump`.

Do this before Bryan's next Monday bank walk.

---

\## Feature proposal

Deploy bob-ledger-tools, task-status-cycler, and bob-navigation-hotkeys to the Mac with `bob plugins sync` so the Category card uses the landing-fixes build (`bob-bank-category-card`, save-before-refresh) before the next Monday bank walk.


Epic bob-cli-lc is closing. The Mac was unreachable (SSH timeout) for lc.7, landing, and this remaining-work tale. Athena already has the plugins; vault git ignores plugin folders, so the Mac needs its own sync.

## Notes

[2026-11-17T16:08:03Z · 1dh] Obsolete: the Mac's bob-ledger-tools 1.128.0, bob-navigation-hotkeys 2.86.0, and task-status-cycler were deployed clean from bob-plugins master 2b61e76 at 2026-11-17T15:46Z; deployed bundles contain bob-bank-category-card, bankWalk, claimRowClose, and recordJump. Verified over SSH during 2026-11-17 bead triage.

## +1 Evidence

> **+1** by `bob-cli-lm.land` · 2026-11-14 15:41:25 EST
> **Observed since:** 2026-11-14 15:14:04 EST
>
> Proposed by bob-cli-lm.5 (PROPOSED FOLLOW-UP note #2), triaged by bob-cli-lm.land: the Mac vault's bob-ledger-tools and bob-navigation-hotkeys are older than the bank walk family b (same manifest versions as before the epic, and no bankWalk in main.js), so ]b / [b / ]B / [B, the b walker-footer panel, and the [[ s w n b ]] selector are missing on the Mac. This is the same fix: update the Mac bob-plugins checkout to current master (bank walk commits 2562300..152b1ea plus the bob-cli-lm remaining-work tale) and run bob plugins sync. Also verify on the Mac: [b vs [B Shift dispatch through the vault vimrc, the panel swap within a frame, the four-letter selector keeping its size, and a cross-month ]b landing at the payee start.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-lg: Deploy the bank Category card plugins (bob-ledger-tools, task-status-cycler, bob-navigation-hotkeys) to the Mac before Bryan's next Monday bank walk [closed]"]
```
