# Bead: bob-cli-i3 — Send a newsletter thread's web version to the bob ref reading queue

[Bead Pages](../README.md) / bob-cli-i3

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ✦ feature
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.bob-cli-hg.land` · **Size:** large
**Created:** 2026-11-06 17:49:04 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-hg][1] | Deferred follow-up from the Gmail epic plan §6; builds on what bob-cli-hg shipped |

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-hg/README.md

<!-- sase:links:end -->

## Description

\## Feature proposal

For a bulletin-mode thread (newsletter: List-Unsubscribe, List-Id, Precedence: bulk, or a promotions/updates/forums category), offer to send its web version ("view in browser" link) to `bob ref` so it lands in the reading queue as a reference instead of (or beside) an inert mail note.


Deferred by plan:202611/bob_gmail.md §6 (epic bob-cli-hg). The epic only renders bulletins as text-and-links mail notes; routing them into bob ref crosses into the reference-ingest pipeline and needs its own scope.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-i3: Send a newsletter thread's web version to the bob ref reading queue [ready]"]
```
