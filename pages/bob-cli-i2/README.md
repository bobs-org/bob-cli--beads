# Bead: bob-cli-i2 — Capture writes the mail note and final Gmail link from a fresh peek cache

[Bead Pages](../README.md) / bob-cli-i2

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ✦ feature
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.bob-cli-hg.land` · **Size:** large
**Created:** 2026-11-06 17:48:58 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-hg][1] | Deferred follow-up from the Gmail epic plan §6; builds on what bob-cli-hg shipped |

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-hg/README.md

<!-- sase:links:end -->

## Description

\## Feature proposal

With a fresh `bob gmail peek` cache entry (the host-local, metadata-only cache under $XDG_CACHE_HOME/bob-cli/gmail/), `bob capture` could write the mail note and the final labelled link in its own capture batch instead of leaving the URL for the detached `bob gmail link` worker to swap about two seconds later.


Deferred by plan:202611/bob_gmail.md §6 (epic bob-cli-hg). The epic shipped invariant I2 (capture never touches the network) with the URL as its own placeholder plus a detached worker; writing notes from cache at submit changes that contract and needs its own design pass.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-i2: Capture writes the mail note and final Gmail link from a fresh peek cache [ready]"]
```
