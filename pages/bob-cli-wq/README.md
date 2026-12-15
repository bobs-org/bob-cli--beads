# Bead: bob-cli-wq — Retarget bob-plugins ref-card.md book link to the published bob-cli /books/ contract page

[Bead Pages](../README.md) / bob-cli-wq

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-wa.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-wa.land.md) · **Size:** xsmall
**Created:** 2026-12-10 13:03:32 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-wa][1] | Books epic whose docs/books.md contract the link should target |

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-wa/README.md

<!-- sase:links:end -->

## Description

Proposed by bob-cli-wa.8 (docs phase, note #4 item 1) and triaged by the bob-cli-wa land agent.

bob-plugins `docs/ref-card.md` line 55 links the Ref Card Chapters section to `https://bobs-org.github.io/highlights-create/#book-births`. The books contract now lives in bob-cli `docs/books.md` (landed in c5d3eaf7), whose published URL is `https://bobs-org.github.io/books/`. The plugin `npm run docs:check` validates external links against the published bob-cli site, and `/books/` was still 404 when bob-cli-wa landed (2026-12-10) because the docs site publishes through the release train, so the retarget could not ride the epic.

The current link still resolves (the `## Book births` section remains in highlights-create.md), so nothing is broken; this is a precision fix.

Fix, once `curl -sI https://bobs-org.github.io/books/` returns 200: point the ref-card.md link (and any other bob-plugins docs link to the book-births anchor, if one appears) at `https://bobs-org.github.io/books/`, run `npm run docs:check` in bob-plugins, and commit. No plugin code or deploy change is needed.

---

\## Bug

- **Location:** `bob-plugins docs/ref-card.md:55`

`grep -n book-births docs/ref-card.md` in bob-plugins shows the highlights-create anchor; `curl -s -o /dev/null -w '%{http_code}' https://bobs-org.github.io/books/` shows whether the books contract page has published yet.


Readers of the Ref Card doc land on the Book births birth section instead of the full books contract; low impact, link still resolves.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-wq: Retarget bob-plugins ref-card.md book link to the published bob-cli /books/ contract page [ready]"]
```
