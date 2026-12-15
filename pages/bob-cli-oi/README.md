# Bead: bob-cli-oi — Successor card refusal shake never plays: successorShakeRow's querySelector guard is inverted

[Bead Pages](../README.md) / bob-cli-oi

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.bob-cli-oe.land` · **Size:** small
**Created:** 2026-11-20 21:28:59 EST

## Description

\## Bug

- **Location:** `bob-plugins plugins/bob-navigation-hotkeys/src/206d (successorShakeRow) and its callers in 206c/206e`

Found by the bob-cli-oe land agent while verifying bob-cli-oe.2 (bob-plugins master 570c3a10).

`successorShakeRow` in `plugins/bob-navigation-hotkeys/src/206d-*.js` starts with:

\```js
if (!modal || !modal.resultsEl || typeof modal.resultsEl.querySelector === "function") {
  return;
}
\```

The guard is inverted: in a real DOM `querySelector` is a function, so the helper always returns before adding `is-shake`. The callers in 206c (verdict refusals, around line 520) and 206e (Ctrl+J jump refusal, around lines 369-376) also shake before the modal's full re-render, which would replace the shaken row element anyway. To reproduce: open the successor card on a model with a muted row, highlight it, and press Ctrl+X (or Ctrl+J). The refusal status line appears but the row never shakes. It has been broken since 8a16ebea (2026-11-05).


Every refusal on the Obsidian successor card shows only its status line, with no motion cue: verdict refusals since picker v4, and the new Ctrl+J "Jump works on offer rows only" refusal. This is cosmetic, but it is the feedback the design specifies. Fix: flip the guard to `typeof ... !== "function"`, and run the shake after the re-render, for example on the next frame against the new row element. Respect reduced motion as the code already does.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-oi: Successor card refusal shake never plays: successorShakeRow's querySelector guard is inverted [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:research.6i.grk][1] | Verify next-tier product-bug beads for ranking | 1 |
| read-by | [agent:research.6i.mus][2] | Review task beads to identify real bugs for ranked epic list | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.6i.grk/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.6i.mus/README.md

<!-- sase:referenced-by:end -->
