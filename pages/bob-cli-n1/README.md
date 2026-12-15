# Bead: bob-cli-n1 — Record title rename as a bob records operation

[Bead Pages](../README.md) / bob-cli-n1

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ✦ feature
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.bob-cli-ms.land` · **Size:** large
**Created:** 2026-11-17 22:16:38 EST

## Description

\## Feature proposal

Add a guarded bob operation that renames a record's title (and optionally its stem/file) from the Record Card: update frontmatter title, move the file when the stem changes, rewrite inbound links and the album [!records] index in one guarded write, and return inverse ops for Undo. The Record Card then offers a title stage. Bryan's bob-cli-ms note #3 moves the record title into the sheet header, which makes an in-card rename the natural next step.

bob-cli-ms settled that identity (parent, type, title, created) is not editable in v1 and lists title or stem rename as out of scope; it needs its own bob contract (file moves and link rewrites), not a Record Card value edit.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-n1: Record title rename as a bob records operation [ready]"]
```
