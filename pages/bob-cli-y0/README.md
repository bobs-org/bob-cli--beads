# Bead: bob-cli-y0 — Undo of a schema edit on an inline-YAML album field refuses schema\_restore\_invalid

[Bead Pages](../README.md) / bob-cli-y0

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ⨯ bug · **+1 reports:** +1
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-xs.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-xs.land.md) · **Size:** medium
**Created:** 2026-12-14 09:42:20 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-y9][1] | Both are albums-update rewrite/inverse fidelity defects in src/native/albums/update/ops.rs |

_Plus 2 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-y9/README.md

<!-- sase:links:end -->

## Description

Proposed by bob-cli-xs.4 (note #1, PROPOSED FOLLOW-UP) and triaged by the bob-cli-xs land agent, which reproduced it on bob 0.9.0+18.g9caf42b. It predates the epic (first seen on the installed 0.8.0).

When an album writes a field as inline YAML, a schema edit has to rewrite that mapping as a block. The edit applies, but its own `inverse_ops` then refuse, so the Schema Card can't undo it.

Root cause: the inverse restores only the one entry (`record.fields.section.values.two`), while the write also reshaped the containers around it. `prose.set` already handles this: it restores the whole reshaped container byte for byte (`reshaped_containers` in src/native/albums/update/spans.rs). The other ops need the same restore.

No live album writes fields inline today, so the priority is low.

---

\## Bug

- **Location:** `src/native/albums/update/spans.rs and ops.rs: inverse restore spans for field and choice ops`

In a scratch git vault with a remote, give album `z` the field `section: {values: {one: One, two: Two}}` on one line.

1. Run `bob albums update z -i a.json -f json` with `{"op":"choice.set","field":"section","value":"two","set":{"label":"Deux"}}`. It succeeds and rewrites `section` as a block.
2. Replay the returned `inverse_ops` with `after_fingerprint` as `expect`.

Result: `[schema_restore_invalid]: restore bytes do not match the requested prior span record.fields.section.values.two`.


The Schema Card's Undo fails for albums that write a field on one line. No live album does today.

## +1 Evidence

> **+1** by `bob-cli-y7.land` · 2026-12-15 00:30:52 EST
> **Observed since:** 2026-12-15 00:16:02 EST
>
> Independent report from bob-cli-y7.6 (note #1, PROPOSED FOLLOW-UP), triaged by bob-cli-y7.land: a second variant of the same missing reshaped-container restore. On an album whose choices field is an inline map (values: {intro: Intro, memory: Memory}), choice.add rewrites it as a block, and its inverse choice.remove applies cleanly but leaves the block style, so Undo is not byte-exact. Reproduced with plain `bob albums update` at bob-cli 644e50e, independent of Align; bob prose align -w and the Align sheet's u inherit it. Block-style maps (every live album and the prose_align fixture) restore byte for byte.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-y0: Undo of a schema edit on an inline-YAML album field refuses schema_restore_invalid [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-y7.6][1] | Check whether the flow-style undo gap I found is already tracked | 1 |
| read-by | [agent:bob-cli-y7.land][2] | Need the candidate report | 2 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-y7.6/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-y7.land/README.md

<!-- sase:referenced-by:end -->
