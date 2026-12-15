# Bead: bob-cli-lz — Guided album schema field rename and choice merge migrations

[Bead Pages](../README.md) / bob-cli-lz

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ✦ feature
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.1cv](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.1cv.md) · **Size:** large
**Created:** 2026-11-15 19:55:07 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-lt][1] | Bank setup shares guarded update infrastructure; coordinate any extraction before the deferred album migration flow |
| related | [bead:bob-cli-m2][2] | Both concern choices-field ergonomics in album schemas; a choice rename/merge migration should keep label-based, declaration-ordered subgroups consistent |
| related | [bead:bob-cli-m4][3] | Album analogue of the same guarded span-preserving migration; share any rewrite extraction |

_Plus 2 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-lt/README.md
[2]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-m2/README.md
[3]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-m4/README.md

<!-- sase:links:end -->

## Description

Plan: plan:202611/album_schema_render_and_edit.md, Integration and land-agent acceptance item 4. Current v1 intentionally refuses stored field/choice key renames and merges. Add a separately planned migration flow for field.rename and choice.merge: preview complete affected-record counts, preserve unrelated record bytes, update dependent schema/index references, refuse stale or unsafe inputs atomically, and write album plus affected records plus rebuilt index in one guarded scoped commit with a reversible normal-edit path. Keep JavaScript presentation-only. This is deferred capability, not an unresolved v1 defect. Duplicate audit: feature and all-task searches for field.rename, choice.merge, album/schema migrations; all tasks created in the last week; and all active epic scopes found no matching owner. Active bank setup uses similar guarded infrastructure but does not implement album data migrations.

---

\## Feature proposal

Plan a guarded album field.rename and choice.merge migration flow, with complete dry-run impact counts and span-preserving record rewrites in one reversible transaction.

The approved bob-cli-kr v1 explicitly refuses these data-migrating operations and defers them to a separate v2 flow; completion of v1 does not depend on them.

## References

- [plan:202611/album\_schema\_render\_and\_edit.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202611/album_schema_render_and_edit.md)

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-lz: Guided album schema field rename and choice merge migrations [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-lt.land][1] | Check related bead for follow-up triage of bank setup epic | 1 |
| read-by | [agent:research.4w.cld][2] | Check whether guided album rename/merge task overlaps index_by label rendering | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-lt.land.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.4w.cld/README.md

<!-- sase:referenced-by:end -->
