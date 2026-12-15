# Bead: bob-cli-3r — v2 dependency-id path codec for paths the current encoder cannot represent (ADJ-9)

[Bead Pages](../README.md) / bob-cli-3r

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ✦ feature
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-3n.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-3n.land.md) · **Size:** large
**Created:** 2026-10-02 23:16:13 EDT

## Description

\## Feature proposal

Design and ship a v2 dependency-id path codec so notes whose vault paths cannot be encoded by the current `note__path__blockid` encoder (`dependency_id`, now in bob-cli `src/native/task_dependencies/mod.rs`, mirrored as `tryDependencyId` in bob-plugins) — for example paths with spaces or dots — can be dependency targets without a pre-existing `[id::]`. Today the Depends on stage shows such targets disabled ("path can't be an id") and the hooks/writers refuse them (ADJ-9; docs/task-dependencies.md §3).

Scope would cover: the new encoding and its decode/collision rules, all four implementations (Rust hooks, nav, the migration script, any ledger-tools lookup), conformance vectors in docs/task-dependencies.md, and a dry-run-first migration for existing ids if the format changes.

Proposed by bob-cli-3n.11 (publish phase, PROPOSED FOLLOW-UP note #4); the epic plan defers the path codec under "Deliberately not doing" (ADJ-9: "No active note is affected today").


Epic bob-cli-3n's plan (ADJ-9) deliberately deferred a new codec because no active note needed one; the shipped contract handles unencodable paths by refusing them with a visible reason. It should be built only when a real note needs it.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-3r: v2 dependency-id path codec for paths the current encoder cannot represent (ADJ-9) [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-an.6.land][1] | Lander bob-cli-an.6 obsolescence sweep | 1 |
| read-by | [agent:research.3b.cdx][2] | Check high-cost workflow failures and data integrity alternatives before final ranking | 1 |
| read-by | [agent:research.3b.cld][3] | Ranking open task beads; list JSON omitted these descriptions | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-an.6.land.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.3b.cdx/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.3b.cld/README.md

<!-- sase:referenced-by:end -->
