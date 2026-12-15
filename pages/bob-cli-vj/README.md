# Bead: bob-cli-vj — Album Schema -1 fold misses the mixed Tracks+Schema stack

[Bead Pages](../README.md) / bob-cli-vj

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-v5.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-v5.land.md) · **Size:** medium
**Created:** 2026-12-06 23:20:53 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-v5][1] | classified as pre-existing during bob-cli-v5 landing step 7 |

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-v5/README.md

<!-- sase:links:end -->

## Description

\## Bug

- **Location:** `scripts/obsidian-album-ui-e2e.cjs` `fold-key-round-trip` / `fold-vim-motions`; live Schema fold on `.bob-album-schema-summary` under `cabinets: album: schema: open`

The album UI e2e opens eat.md with Schema already expanded (harness config `cabinets: album: schema: open`). In Live Preview it then sends `-1` to collapse Schema and `2-` / `d-` as vim heading motions.

Observed on current bob-ledger-tools **and** on pre-epic `8ec424f1` under the same harness with `BOB_ALBUM_E2E_SKIP_SUBTRACK=1`:

- `fold-key-round-trip`: `keycap:false` (no `.bob-property-card-fold-keycap` on `.bob-album-schema-summary`); `foldedByKey:"false"` (`aria-expanded` stays `"true"` after `-1`).
- `fold-vim-motions`: `2-` moves the cursor from line 14 to 13 (backwards); `d-` deletes `# E` from `# Eat`.

The mixed Tracks+Schema cabinet stack makes `-1` miss Schema (Tracks is a render-only ghost). `fold-command-reading` still passes via `bob-ledger-tools:toggle-card-details`.

Fix the product fold targeting for this stack, or retarget the two e2e checks at the cabinet that `-1` actually toggles. Do not treat a green `toggle-card-details` path as covering `-1`.

Proposer: epic `bob-cli-v5` landing tale step 7. Out of epic scope: classified pre-existing vs 8ec424f1.

Evidence:
- `file:explicit:3028fd44bc01c59398840041` (landing e2e, 179 checks, these 2 red)
- `file:explicit:eb557846d1cdcc4ebcbd0866` (pre-epic classification e2e)

---

\## Bug

- **Location:** `scripts/obsidian-album-ui-e2e.cjs fold-key-round-trip/fold-vim-motions; .bob-album-schema-summary under cabinets.album.schema.open`

xvfb-run -a node scripts/obsidian-album-ui-e2e.cjs (or BOB_ALBUM_E2E_SKIP_SUBTRACK=1 against 8ec424f1 main.js/styles.css); eat.md live, -1 does not collapse Schema, 2- moves backward, d- edits the H1

Album UI e2e stays red on two fold checks; live -1 does not collapse Schema when Tracks is also in the cabinet stack

## References

- file:explicit:3028fd44bc01c59398840041
- file:explicit:eb557846d1cdcc4ebcbd0866

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-vj: Album Schema -1 fold misses the mixed Tracks+Schema stack [ready]"]
```
