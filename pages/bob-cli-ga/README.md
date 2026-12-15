# Bead: bob-cli-ga — Qualify unresolved \[\[task-drawer\]\] and \[\[task-type\]\] links in decisions:capture-sigils-say-where-what-how

[Bead Pages](../README.md) / bob-cli-ga

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ▤ memory · **+1 reports:** +2
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-fv.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-fv.land/README.md) · **Size:** xsmall
**Created:** 2026-11-02 16:49:17 EST

## Description

Reproduced on master 4422abcc by bob-cli-fv.land: `sase memory init --no-commit` warns 'unresolved memory link [[task-drawer]] (did you mean glossary:task-drawer)' and '[[task-type]] (did you mean ... glossary:task-type ...)' for sase/memory/decisions/capture-sigils-say-where-what-how.md lines 19-20. The bare links were introduced by e660c8d8 (glued #drawer capture); inside a decisions strand an unqualified [[...]] resolves within the decisions web, so they must name the glossary web. Fix is mechanical link qualification only, no change to the record's claim; because decision records are immutable once accepted, get Bryan's explicit OK via /sase_memory_write, then run sase memory init and just docs-gen/docs-check if docs/develop/decisions.md regenerates.

---

\## Memory update

- **Path:** `decisions/capture-sigils-say-where-what-how.md`

Replace [[task-drawer]] with [[glossary:task-drawer]] and [[task-type]] with [[glossary:task-type]] on lines 19-20; change nothing else in the accepted body.

## +1 Evidence

> **+1** by `bob-cli-pf.6.1.land` · 2026-11-24 09:10:07 EST
> **Observed since:** 2026-11-24 09:03:47 EST
>
> Relayed by bob-cli-pf.6.1 land from bob-cli-pf.6.1.5 note #1, reconfirmed on bob-cli master e3e437ba: sase memory init --check still warns that the bare [[task-drawer]] and [[task-type]] links in decisions/capture-sigils-say-where-what-how.md (now lines 21-22) are unresolved, suggesting glossary:task-drawer and glossary:task-type. Unrelated to the frontmatter takeover epic, which was authorized to edit only the Property Card and Record Card glossary strands.

> **+1** by `bob-cli-t6.8.1.land` · 2026-12-03 06:14:43 EST
> **Observed since:** 2026-12-03 06:08:14 EST
>
> Triaged bob-cli-t6.8.1.3 note #6. Audited sase memory read -d 0 decisions:capture-sigils-say-where-what-how on 9a592c469 independently reports Unresolved: task-drawer, task-type and shows both bare links in the claim. Same existing link-qualification issue; outside the four memory strands authorized for areas re-root. No duplicate task.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-ga: Qualify unresolved [[task-drawer]] and [[task-type]] links in decisions:capture-sigils-say-where-what-how [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-pf.6.1.land][1] | Candidate duplicate for capture-sigils unresolved links follow-up | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-pf.6.1.land/README.md

<!-- sase:referenced-by:end -->
