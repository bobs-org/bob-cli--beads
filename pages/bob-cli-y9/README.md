# Bead: bob-cli-y9 — Album choice labels that start with a non-ASCII letter split into a fake icon on choice.set ("Été" → "É té")

[Bead Pages](../README.md) / bob-cli-y9

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-y7.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-y7.land/README.md) · **Size:** small
**Created:** 2026-12-15 00:32:32 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-y0][1] | Both are albums-update rewrite/inverse fidelity defects in src/native/albums/update/ops.rs |

_Plus 1 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-y0/README.md

<!-- sase:links:end -->

## Description

Proposed by bob-cli-y7.1 (note #2, PROPOSED FOLLOW-UP) and triaged by the bob-cli-y7
land agent, which confirmed the root cause on bob-cli master 222c6df2. It predates the
epic: the `bob albums update` path has always gone through `split_icon`.

Root cause: `split_icon` in src/native/albums/output.rs (line ~179) treats any first
character that is not ASCII-alphanumeric as the start of an icon and stops the icon at
the next ASCII-alphanumeric character. For "Été" the icon becomes "É" and the rest "té",
so a label-only or parent-only `choice.set` (and its inverse) writes the label back as
"É té". Every non-Latin or accented label that starts with a letter outside ASCII hits it
(Ölçü, Ñandú, Ελλάδα, 東京).

Callers: albums/index.rs:399, albums/output.rs:168, albums/projection.rs:385, and
albums/update/ops.rs:1601, 1944, 1977, 2241. The Schema Card reparent and Align's
reorder parent-sets plus every inverse go through them. Align relabels pass an explicit
emoji, so they avoid it.

Fix: decide an icon by Unicode alphanumeric (`char::is_alphanumeric`), not ASCII,
for both the first character and the loop's stop condition. Then add a unit test for
accented, Greek, and CJK labels with and without a leading emoji, and a CLI round trip
(`choice.set` parent-only on an "Été" choice, then its inverse_ops) that keeps the
label bytes.

---

\## Bug

- **Location:** `src/native/albums/output.rs split_icon (ASCII-only alphanumeric test) and its callers in albums/update/ops.rs`

In a scratch git vault, give album `z` a choice field with a choice labelled `Été`
(no emoji). Run `bob albums update z -i a.json -f json` with a parent-only
`{"op":"choice.set","field":"section","value":"ete","set":{"parent":"<other>"}}`.
The album's label is rewritten as `É té`. Reading the code is enough to confirm it:
`split_icon("Été")` returns `(Some("É"), "té")`.


Any album choice label starting with an accented or non-Latin letter is corrupted by a label- or parent-only choice.set, a Schema Card reparent, an Align reorder, or an Undo. No live album label hits it today.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-y9: Album choice labels that start with a non-ASCII letter split into a fake icon on choice.set (\"Été\" → \"É té\") [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-y7.land][1] | Confirm triage links and status | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-y7.land/README.md

<!-- sase:referenced-by:end -->
