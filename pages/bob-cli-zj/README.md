# Bead: bob-cli-zj — Bob Mac Capture: show the task\_type row rewrite (%o:\<tag\>) in the # menu

[Bead Pages](../README.md) / bob-cli-zj

**Status:** ○ open · **Type:** ◆ task · **Task type:** ✦ feature
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-yz.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-yz.land/README.md) · **Size:** medium
**Created:** 2026-12-15 23:31:06 EST

## Description

\## Feature proposal

bob-cli-yz.3 (436161413) gave capture-complete task_type rows an optional `rewrite` {replacement, cursor_after, label, message}. Bob sets it when an edge #<word> names a catalog tag rather than a configured type (edge_configured_tag = teach), e.g. #hide teaches %o:hide. Bob Mac Capture's # menu should decode it with decodeIfPresent and render the teaching row/chip, so accepting it swaps the token for %o:<tag>. Today Mac users see only the capture-parse type_not_configured DiagnosticRewrite chip after typing, not in the menu. Keep the thin-client rule (decisions:mac-capture-is-a-thin-client): present Bob's fields, invent no grammar. Proposed by bob-cli-yz.3 (note #7).

The epic's Mac phase (bob-cli-yz.7) scoped the TAGS menu and span paint; the # menu teaching row is an additional Mac presentation of a field the existing rewrite chips already cover functionally.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-zj: Bob Mac Capture: show the task_type row rewrite (%o:&lt;tag&gt;) in the # menu [open]"]
```
