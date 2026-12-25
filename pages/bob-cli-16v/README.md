# Bead: bob-cli-16v — Block ID rename skips links inside conflict copies

[Bead Pages](../README.md) / bob-cli-16v

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.bob-cli-16i--1](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-16i.md) · **Size:** small
**Created:** 2026-12-25 09:22:23 EST

## Description

\## Bug

- **Location:** `plugins/block-id-prompt/src/150-plugin-reference-files.js:83`

Set metadataCache.resolvedLinks to include _conflicts/copy.md -> target.md, then call collectCandidateReferenceFiles for target.md; the returned candidates include _conflicts/copy.md.

A block-ID rename can rewrite Markdown inside a saved conflict copy, changing evidence that vault sync intentionally preserved.

## References

- file:explicit:7ca8d18612b5d2b277b3ce95
- [plan:202612/conflict\_copy\_task\_links.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/conflict_copy_task_links.md)

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-16v: Block ID rename skips links inside conflict copies [open]"]
```
