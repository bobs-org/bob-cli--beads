# Bead: bob-cli-k2 — Ledger Tools pill tooltip: "from your private note" for note-derived Event Task fields

[Bead Pages](../README.md) / bob-cli-k2

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ✦ feature
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.bob-cli-ji.land` · **Size:** large
**Created:** 2026-11-10 22:21:57 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-ji][1] | Epic that added gcal.row note provenance the tooltip would read |

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-ji/README.md

<!-- sase:links:end -->

## Description

Proposed by bob-cli-ji.6 (note #5) as a planned follow-up of epic bob-cli-ji (plan 202611/private_gcal_event_notes.md § Follow-ups); triaged by the bob-cli-ji land agent.

\## Proposal
In bob-plugins' Ledger Tools, give the Event Task buffer/root pill a tooltip "from your private note" when the row's `[buffer::]`, `[root::]`, or clock tag came from a private event note. The vault row deliberately carries no provenance glyph (titles can forge glyphs), so the plugin needs a provenance source: bob-cli already journals `gcal.row` records with an additive `note: {hash, fields}` provenance object (hardening phase, commit 7ff24c82). The plugin would read that (or a bob JSON surface exposing it) keyed by block id.

---

\## Feature proposal

Show a 'from your private note' tooltip on Ledger Tools buffer/root pills when gcal.row provenance says a private note contributed that field

bob-plugins UI work listed as an explicit follow-up of the bob-cli-ji plan; the epic kept plugins unchanged by design

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-k2: Ledger Tools pill tooltip: \"from your private note\" for note-derived Event Task fields [ready]"]
```
