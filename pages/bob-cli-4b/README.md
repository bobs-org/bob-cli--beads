# Bead: bob-cli-4b — Choose a consistent singular or plural noun policy for Bob command groups

[Bead Pages](../README.md) / bob-cli-4b

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ✦ feature
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.bob-cli-46.land` · **Size:** large
**Created:** 2026-10-04 09:47:57 EDT

## Description

Proposed by bob-cli-46.3 note #3; explicitly deferred in plan:202610/bob_command_tree.md. projects and plugins are plural, task and pomodoro singular. Inventory current groups, choose a noun policy with Bryan, and implement only an approved compatible migration. Preserve all old command spellings as permanent silent aliases, section and completion parity, and the stated narrow task membership rule. Frozen capture-* subprocess names are excluded. The current names are accepted behavior, not a regression introduced by bob-cli-46.

---

\## Feature proposal

Choose and document a singular/plural policy for Bob noun groups and, if approved, migrate affected groups with permanent silent aliases.

Noun-policy normalization is an R8 recommendation explicitly deferred by bob-cli-46.3; changing the accepted projects/plugins/task tree was not part of this epic.

## Notes

[2026-10-07T03:56:41Z · bob-cli-4w.11] verify (bob-cli-4w.11): the singular noun ref was chosen for the reference-library group per research:202610/bob_ref_reference_library_migration, with permanent silent hidden aliases bob highlights and bob highlights-ref. Alias byte-equivalence proven live on athena (highlights doctor == ref doctor, stdout+stderr identical).

## References

- [bead:bob-cli-46.3](https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-46/bob-cli-46.3.md)

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-4b: Choose a consistent singular or plural noun policy for Bob command groups [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-an.6.land][1] | Lander bob-cli-an.6 obsolescence sweep | 1 |
| read-by | [agent:research.2c.final][2] | Command-group noun policy bears on naming the proposed bob theme(s) group | 1 |
| read-by | [agent:research.3s.cld][3] | Related to bob ref naming, JSON output, and URL dedup design | 1 |
| read-by | [agent:research.3s.final][4] | Verify status of beads cited by bob ref research reports (JSON flag, noun policy, clip dedupe) | 2 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-an.6.land.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.2c.final/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.3s.cld/README.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.3s.final/README.md

<!-- sase:referenced-by:end -->
