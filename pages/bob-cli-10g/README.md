# Bead: bob-cli-10g — Bake &page= into obsidian://bob-ref links from the target reference's heading anchors

[Bead Pages](../README.md) / bob-cli-10g

**Status:** ○ open · **Type:** ◆ task · **Task type:** ✦ feature
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.bob-cli-10a.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-10a.land/README.md) · **Size:** large
**Created:** 2026-12-17 00:29:55 EST

## Description

\## Feature proposal

Proposed by the bob-cli-10a plan's 'Follow-ups (not in this epic)' list; triaged by the bob-cli-10a land agent. When rung 4 (src/native/highlights_ref/local_links/reference.rs) matches a link like sibling.md#heading to a reference, look up the heading in that reference's stored code.json page anchors (decisions:code-copy-reads-render-time-catalog) and bake obsidian://bob-ref?src=<hash12>&id=<id>&page=<n>. Keep dropping the fragment when no anchor matches, and keep recording the fragment in files[]. The bob-navigation-hotkeys bob-ref handler must already pass page through to openReferencePdfPath (bob-cli-10a child epic, phase bob-ref-handler). Extend the link gate so bob_ref still validates with a page parameter.

bob-cli-10a's plan deliberately deferred &page= (phase reference: '&page= is a follow-up'); the epic's goal is that links open at all, not that they land on the right page.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-10g: Bake &page= into obsidian://bob-ref links from the target reference's heading anchors [open]"]
```
