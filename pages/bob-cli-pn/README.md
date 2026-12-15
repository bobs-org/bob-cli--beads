# Bead: bob-cli-pn — Plain Task Split writes LINKED FROM after the moved children, outside the task\_block\_layout managed-link zone

[Bead Pages](../README.md) / bob-cli-pn

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-on.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-on.land.md) · **Size:** medium
**Created:** 2026-11-23 01:42:23 EST · **Closed:** 2026-11-25 09:37:43 EST

## Description

Proposed by bob-cli-on.7 (req-split) note #2 as a PROPOSED FOLLOW-UP; triaged by the bob-cli-on land agent.

Plain (non-requirement) Task Split still writes the new task's `🪢 **LINKED FROM:**` back-link *after* the moved children, at the end of the new block. Since bob-cli-on.3, `task_block_layout` defines the canonical zone order (Cancel Log, managed links, reqs, authored notes, drawers, logs). Requirement carries (`task_split/carry.rs`) already place the back-link in the managed-link zone through `insertion_offset(ChildKind::ManagedLink)` and the note's indent unit. Plain splits do not, so a fresh split produces a block that `bob task tidy` would immediately report as out of zone.

Evidence (master 2b626d01): `tests/fixtures/task_split/vectors.json` SP2 expects
`- [ ] #task Write the rollback runbook … ^write-rollback\n  - include pg_dump timing\n  - 🪢 **LINKED FROM:** [[#^upgrade]] (💬 mentions)\n`, with the LINKED FROM line after the authored note. SP17 and SP18 have the same shape.

Fix: route the plain-split back-link through `task_block_layout::insertion_offset(.., ChildKind::ManagedLink, ..)` and the note's indent unit, as the req-carry path does. Then update the SP1–SP31 expected bytes. Change bob-cli first, then re-copy `tests/fixtures/task_split/vectors.json` into the bob-plugins split twin (`256-task-split-plan.js` / `257-task-split-apply.js`) and align it. A byte change to split output is a contract change; mark the commit with `!`.

---

\## Bug

- **Location:** `src/native/task_split (plain split back-link placement); tests/fixtures/task_split/vectors.json SP2/SP17/SP18; bob-plugins 256/257 split twin`

Read SP2 in tests/fixtures/task_split/vectors.json: the expected new block ends with '  - include pg_dump timing' followed by '  - 🪢 **LINKED FROM:** [[#^upgrade]] (💬 mentions)'. Run bob task tidy on a vault after such a split and the LINKED FROM child sits after an authored note (out-of-zone).

Low: cosmetic block-order drift. Fresh splits disagree with the canonical layout every other writer follows, and a later tidy has to move the back-link.

## Notes

[2026-11-25T14:37:43Z · bob-cli-q4.5] Fixed by bob-cli-q4.5: plain Task Split back-link now goes through task_block_layout::insertion_offset (ChildKind::ManagedLink) with the note indent unit (carry.rs insert_managed_back_link, shared with req-carry); SP2/SP4-6/SP8/SP17-19/SP51/SP52 vectors updated and tidy-clean; JS twin aligned in 256/257 and vectors re-copied byte-identical; BLOCKS-before-Depends-On divergence was real and fixed in nav 081 (new test pins after-Depends-On placement per docs/task-dependencies.md §14)

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-pn: Plain Task Split writes LINKED FROM after the moved children, outside the task_block_layout managed-link zone [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:research.66.final][1] | Consolidating swarm research on better-o: verify drawer-epic phase states and the pn/po writer-gap beads the reports cite | 1 |
| read-by | [agent:research.66.gem][2] | Related task_block_layout and canonical requirement block ordering task beads | 1 |
| read-by | [agent:research.66.grk][3] | Need the known layout-writer gap that all-ops would cover | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.66.final/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.66.gem/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.66.grk/README.md

<!-- sase:referenced-by:end -->
