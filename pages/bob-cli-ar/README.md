# Bead: bob-cli-ar — Successor Offer glossary strand repeats its own title block

[Bead Pages](../README.md) / bob-cli-ar

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ▤ memory
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.55.cld](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.55.cld/README.md) · **Size:** xsmall
**Created:** 2026-10-23 06:46:02 EDT

## Description

The glossary:successor-offer strand body begins with a stray '# Successor Offer' heading followed by '*Requested · project*' — it looks like pasted 'sase memory read' output. Evidence: (1) 'sase memory read glossary:successor-offer' prints the title and the '*Requested · project*' line twice; (2) the generated docs/reference/glossary.md shows '### Successor Offer {#successor-offer}' followed by a level-one '# Successor Offer' and an italic '*Requested · project*' line (around L208–212), so the public glossary page has an extra H1 in the middle. Fix: use /sase_memory_write to delete the two stray lines from the strand body so it starts at 'aka offer, pull-in offer', then republish (sase memory init) and regenerate the docs glossary.

---

\## Memory update

- **Path:** `glossary/successor-offer.md`

Delete the stray '# Successor Offer' heading and '*Requested · project*' line at the top of the strand body so the body starts with 'aka offer, pull-in offer'; then republish memory and regenerate docs/reference/glossary.md.

## Notes

[2026-10-27T18:42:47Z · 14v] TRIAGE 2026-10-27: still unfixed (sase memory read glossary:successor-offer prints '# Successor Offer' and '*Requested · project*' twice). glossary:task-relation has the same defect: its body repeats '# Task Relation' and '*Requested · project*' after the alias line. Fix both strands in one memory edit; bob-cli-bu also edits glossary/task-relation.md, so coordinate.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-ar: Successor Offer glossary strand repeats its own title block [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-an.6.land][1] | Lander bob-cli-an.6 obsolescence sweep | 1 |
| read-by | [agent:bob-cli-e6.12][2] | Determine whether the active glossary generation issue already covers the clean-base docs-check drift before adding a follow-up note | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-an.6.land.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-e6.12/README.md

<!-- sase:referenced-by:end -->
