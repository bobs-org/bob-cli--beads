# Bead: bob-cli-51 — Record the decision that reference reading state is derived and the library verbs are read-only

[Bead Pages](../README.md) / bob-cli-51

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ▤ memory
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-4w.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-4w.land.md) · **Size:** small
**Created:** 2026-10-07 00:29:55 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-5u][1] | Adjacent decisions record: bob ref library verbs are read-only; this one covers the Mac Refs panel client |
| related | [bead:bob-cli-6d][2] | Sibling ref-library decision record; its derived-reading-state claim must agree with the parent-residence record |

_Plus 5 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-5u/README.md
[2]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-6d/README.md

<!-- sase:links:end -->

## Description

\## Memory update

- **Path:** `decisions/ref-reading-state-is-derived.md`

Add an accepted record to the `decisions` memory web (for example `decisions/ref-reading-state-is-derived.md`): "Reference reading state is derived and the library verbs are read-only". Proposed by phase bob-cli-4w.11 (note #3) of epic bob-cli-4w, recorded by bob-cli-4w.land.

Claim: `bob ref find`, `list`, and `show` never write, run hooks, or open PDFs (the one exception is `find -i`, which reads intake PDF markers). `reading_state` (queued/started/finished/dropped/unknown) is derived at read time from the `^ref` tracker mark, the frontmatter `status`, or `legacy_status`, each row carries `reading_state_source` as evidence, and no field ever asserts "never read". The `^ref` checkbox plus `bob ref scan`/`sync` stay the only writers of reading state. Supersession of a PDF-less note by a PDF-backed note with a shared identity key is inferred, not stored.

Evidence: plan `plan:202610/bob_ref_reference_library.md` design decisions 2, 3, and 5; research `research:202610/bob_ref_reference_library_migration/bob_ref_reference_library_migration.md`; commits 7b60ded, 87498c7, 3642b4a, e3e69df; `docs/ref.md`. Rejected alternatives in the plan: a stored review/reading field, `supersedes:` marker fields, and write verbs (mark/track/adopt/set-status). Ask Bryan for anything the plan does not record.

## Notes

[2026-10-10T02:39:10Z · bob-cli-5y.land] Context from bob-cli-5y.land: epic bob-cli-5y moved open reading state off the in-note ^ref tracker. For v2 refs, reading_state now derives from the located '#task #ref' reading task in the parent area/project note (or its done/ archive), selected by the RefTaskIndex locator (src/native/ref_tasks/); v1 frozen notes keep the ^ref tracker rule. ref list/show/find rows carry an additive task object {path, block_id, link, mark, archived}. Word the record's 'derived from the ^ref tracker mark' clause against docs/ref.md as it stands now.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-51: Record the decision that reference reading state is derived and the library verbs are read-only [ready]"]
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

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-an.6.land.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.0e.cdx/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.0e.cld/README.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.0e.mus/README.md
[5]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.3b.cld/README.md

<!-- sase:referenced-by:end -->
