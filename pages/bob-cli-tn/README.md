# Bead: bob-cli-tn — Scoped every-note-reaches-root report and one quiet Root Card chip

[Bead Pages](../README.md) / bob-cli-tn

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ✦ feature
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-t6.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-t6.land/README.md) · **Size:** large
**Created:** 2026-12-03 07:42:03 EST

## Description

Proposed by bob-cli-t6.7 (PROPOSED FOLLOW-UP note #2); triaged by the bob-cli-t6 land agent.

The Root Card (bob-plugins docs/root-card.md, glossary:root-card) deliberately ships with no
tree-health chip: plan:202612/vault_root_card.md says "No tree-health chip until a scoped
reach report exists to give that number a contract." Research Phase E in
research:202612/root_card/root_card.md proposes that report: a scoped bob report of notes whose
`parent:` chain does not reach `root.md` (dangling, cyclic, or unparented notes, with exclusions
such as `_templates/`, `_conflicts/`, `done/`, generated tag pages), plus one quiet attention
chip on the Root Card that reads the cached report and opens the offending notes.

This needs its own design: the report's scope and exclusions, its JSON contract, how the plugin
reads it passively (no per-paint spawn or vault scan), and how it interacts with
`bob areas check` / `bob periods list -p`. Read decisions:vault-root-is-path-canonical and
decisions:cabinets-absorb-catalogs-at-render-time first.

---

\## Feature proposal

Add a scoped bob report of notes whose parent chain does not reach root.md, with a JSON contract, and one quiet passive Root Card attention chip that reads the cached report.

plan:202612/vault_root_card.md explicitly excluded a tree-health chip from v1 until a reach report exists; it needs its own design and contract.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-tn: Scoped every-note-reaches-root report and one quiet Root Card chip [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-t6.land][1] | Confirm task bead state after creation | 2 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-t6.land/README.md

<!-- sase:referenced-by:end -->
