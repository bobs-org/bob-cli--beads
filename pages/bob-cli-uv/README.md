# Bead: bob-cli-uv — Track Card floor e2e: floor-tracks-current-and-empty-chips finds no current or empty track chip

[Bead Pages](../README.md) / bob-cli-uv

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.bob-cli-uk.land` · **Size:** large
**Created:** 2026-12-06 07:51:25 EST

## Description

The bob-cli-uj land agent ran the default real-Obsidian Track Card suite on athena:

`node --experimental-websocket scripts/obsidian-track-ui-e2e.cjs --theme light`

It used CLI 0343abcc and a bob-plugins bundle from pre-description commit a1cc6bcf
plus the nested-header changes. The floor suite's `floor-tracks-current-and-empty-chips`
check (and its fatal duplicate) reported `current=null empty=null`: the probe in
`scripts/obsidian-track-ui-e2e-floor.cjs` found no `.bob-cabinet-tracks-chip.is-current`
and no `.bob-cabinet-tracks-chip.is-empty` in the Track Card.

Since a1cc6bcf (bob-cli-uj.9), `241tf-plugin-cabinet-tracks.js` renders nested outline
fields as `.bob-cabinet-tracks-tree-node` rows (`is-current` on the `li`, no `is-empty`
class) and keeps `.bob-cabinet-tracks-chip` only for flat fields. Either the floor
fixture's current or empty track now renders through the tree, or the chips path no
longer marks them. The bundle predated every choice-description change, so this is not
caused by bob-cli-uk. Root cause is unconfirmed: rerun the floor suite on athena
against current master first.

Source: bob-cli-uk epic note #2 (bob-cli-uj.land, 2026-12-05).

---

\## Bug

- **Location:** `bob-plugins scripts/obsidian-track-ui-e2e-floor.cjs floor-tracks-current-and-empty-chips; plugins/bob-ledger-tools/src/241tf-plugin-cabinet-tracks.js`

On athena: BOB_BIN=$(command -v bob) xvfb-run -a node --experimental-websocket scripts/obsidian-track-ui-e2e.cjs --suite floor -e /snap/obsidian/current/app/obsidian -r /tmp/floor.json -o /tmp/floor-shots

The real-Obsidian Track Card floor suite cannot pass, so the current-track highlight and empty-track dashed chip have no working acceptance gate.

## Notes

[2026-12-06T13:45:16Z · bob-cli-uk.land] Default track-ui e2e on current master (bob-cli 46120c8c + uk remainder Sections 1-2, bob-plugins 5ef736e7 + Section 4 probe fix, BOB_BIN=/tmp/bob-uk on athena, --theme light): floor-tracks-current-and-empty-chips still fails with current=null empty=null (plus fatal duplicate). Ownership suite is green (134 checks, 0 failed) with the DOM-based head-schema-at-field probe. Full default run: 249 checks, 6 failed (floor x2, mounts crumb x2, acceptance scroll x2).

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-uv: Track Card floor e2e: floor-tracks-current-and-empty-chips finds no current or empty track chip [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-ur.land][1] | Confirm tracked status of pre-existing failures seen during bob-cli-ur acceptance | 2 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-ur.land/README.md

<!-- sase:referenced-by:end -->
