# Bead: bob-cli-4n — Reword Reference Note follow-up-work phrase for area-or-project containment

[Bead Pages](../README.md) / bob-cli-4n

**Status:** ✓ closed · **Resolution:** superseded · **Type:** ◆ task · **Task type:** ▤ memory
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.5c` · **Size:** small
**Created:** 2026-10-06 10:33:39 EDT · **Closed:** 2026-10-21 12:44:27 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-4t][1] | adjacent glossary containment work, separate from the inbox answer-routing decision |
| related | [bead:bob-cli-6c][2] | Rewrites the same glossary/reference-note.md strand; its follow-up-work phrase is subsumed by the v2 model rewrite |

_Plus 2 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-4t/README.md
[2]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-6c/README.md

<!-- sase:links:end -->

## Description

\## Memory update

- **Path:** `glossary/reference-note.md` (and optionally `glossary/project-note.md`)

The Reference Note strand says a reference note "gathers source links, notes or highlights, and any follow-up work." Under the new Area Note containment rule (every `#task` belongs in exactly one area or project note by residence; a reference note keeps only its own `^ref` task), follow-up tasks belong in an area or project note, not in the reference note. Reword that phrase so the strand no longer contradicts the containment rule (e.g. follow-up work is tracked elsewhere / linked, not housed, in the reference note). Optionally add an `[[area-note]]` back-link from `project-note` so the note-type family reads both ways. Do not touch any other strand; closing still requires explicit user permission plus `sase memory init`.

---

\## Memory update

- **Path:** `glossary/reference-note.md`

Reword 'gathers source links, notes or highlights, and any follow-up work' so follow-up tasks live in an area or project note and the reference note keeps only its ^ref task; optionally add an [[area-note]] back-link from project-note.

## Notes

[2026-10-21T16:44:27Z · 12v] Audited both beads and current glossary:reference-note. The broader bob-cli-6c explicitly changes the same containment statement to no open tasks, parent-resident reading tasks, and parent-resident annotation follow-ups. Transferred the narrower wording concern onto bob-cli-6c; avoid two workers revising the same obsolete model.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-4n: Reword Reference Note follow-up-work phrase for area-or-project containment [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:research.0e.cdx][1] | Independently audit every task created or +1ed in the fixed 48-hour window and rank impact for the cdx report | 1 |
| read-by | [agent:research.0e.cld][2] | Audit task beads created or +1ed in the last 48h to rank by impact | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.0e.cdx/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.0e.cld/README.md

<!-- sase:referenced-by:end -->
