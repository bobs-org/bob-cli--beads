# Bead: bob-cli-50 — Durable ever-finished reading history for reference notes

[Bead Pages](../README.md) / bob-cli-50

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ✦ feature
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-4w.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-4w.land.md) · **Size:** large
**Created:** 2026-10-07 00:29:51 EDT

## Description

\## Feature proposal

Record a durable "ever finished" reading history for references, so a reference that was finished and later reopened (or whose `^ref` tracker was edited) still counts as read. Proposed by phase bob-cli-4w.11 (note #6) of epic bob-cli-4w, recorded by bob-cli-4w.land.

`bob ref` derives `reading_state` from the current `^ref` checkbox, the frontmatter `status`, or `legacy_status` (`src/native/ref_library/status.rs`), and design decision 3 deliberately stores nothing new. A reopen therefore erases "finished": the row shows `queued`/`started`, `finished` dates come only from the current tracker's `[completion::]`/`[cancelled::]` field or `list -g` Git history, and the bob_ref skill cannot tell an agent "Bryan already read this once". Options include append-only history fields stamped by `bob ref sync` (which already stamps `[completion::]` on close, from phase bob-cli-4w.8), or a derived Git-history pass extending `list -g`.


Epic bob-cli-4w's design decision 3 says reading state is derived and nothing new is stored, and its library verbs are strictly read-only. A durable history needs a new stored field or a new writer, so it needs its own design.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-50: Durable ever-finished reading history for reference notes [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-an.6.land][1] | Lander bob-cli-an.6 obsolescence sweep | 1 |
| read-by | [agent:research.0e.cdx][2] | Independently audit every task created or +1ed in the fixed 48-hour window and rank impact for the cdx report | 1 |
| read-by | [agent:research.0e.cld][3] | Audit task beads created or +1ed in the last 48h to rank by impact | 1 |
| read-by | [agent:research.0e.mus][4] | research audit for impact ranking | 1 |
| read-by | [agent:research.3b.cld][5] | Ranking open task beads; list JSON omitted these descriptions | 1 |
| read-by | [agent:research.6l.cld][6] | Check open ref reading-history bead overlapping ref card readouts | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-an.6.land.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.0e.cdx/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.0e.cld/README.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.0e.mus/README.md
[5]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.3b.cld/README.md
[6]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.6l.cld/README.md

<!-- sase:referenced-by:end -->
