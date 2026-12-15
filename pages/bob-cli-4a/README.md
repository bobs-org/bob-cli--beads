# Bead: bob-cli-4a — Unify Bob JSON-output option conventions while preserving existing flags

[Bead Pages](../README.md) / bob-cli-4a

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ✦ feature
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.bob-cli-46.land` · **Size:** large
**Created:** 2026-10-04 09:47:47 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-5h][1] | bob-cli-4a decides the JSON-output flag spelling |

_Plus 3 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-5h/README.md

<!-- sase:links:end -->

## Description

Proposed by bob-cli-46.3 note #2; explicitly deferred in plan:202610/bob_command_tree.md. completion status and vault-sync status expose -j/--json, while task reconcile and many other leaves expose -f/--format json. Inventory JSON-capable public leaves, choose a consistent policy with Bryan, and migrate documentation, completion, and help while retaining every existing spelling and JSON payload. Internal capture protocol options may only grow additively. Scope is the JSON option convention, not renaming commands or changing output schemas.

---

\## Feature proposal

Adopt one consistent public JSON-output option policy across Bob commands, retaining compatible old flags and existing JSON schemas.

The approved command-tree epic only sections help, adds task/pomodoro routing, and migrates callers; its canonical-docs phase explicitly deferred R8 output-format option unification.

## References

- [bead:bob-cli-46.3](https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-46/bob-cli-46.3.md)

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-4a: Unify Bob JSON-output option conventions while preserving existing flags [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-an.6.land][1] | Lander bob-cli-an.6 obsolescence sweep | 1 |
| read-by | [agent:research.3s.cld][2] | Related to bob ref naming, JSON output, and URL dedup design | 1 |
| read-by | [agent:research.3s.final][3] | Verify status of beads cited by bob ref research reports (marker leak, JSON flag, noun policy, clip dedupe) | 2 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-an.6.land.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.3s.cld/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.3s.final/README.md

<!-- sase:referenced-by:end -->
