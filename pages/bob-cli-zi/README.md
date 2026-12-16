# Bead: bob-cli-zi — Drop the bare-%o transition rewrite to %o:off after a few release trains

[Bead Pages](../README.md) / bob-cli-zi

**Status:** ○ open · **Type:** ◆ task · **Task type:** ✦ feature
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-yz.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-yz.land/README.md) · **Size:** small
**Created:** 2026-12-15 23:30:58 EST

## Description

\## Feature proposal

Grammar 50 (485f2589f) made bare `%o` incomplete. To ease the change from v0.9.x, where bare %o wrote #off, it carries a transition rewrite: an Info incomplete_task_tag diagnostic in capture-parse (editor_parse.rs attach_incomplete_task_tag, ~L4687) plus strict capture/dry-run copy naming %o:off (directive.rs incomplete_task_tag_error, ~L641). Once several daily release trains have shipped grammar 50 and muscle memory has moved to `%o:of`, remove the %o:off rewrite. Bare %o stays incomplete with needs [task_tag] and opens the TAGS menu. Update docs/capture.md (Tags token table, grammar log), docs/reference/compatibility.md, the capture-parse tests, and the Mac fixtures if they pin the rewrite chip. Plan follow-up 7 of plan:202612/percent_o_tag_family.md (bare_percent_o = retire); proposed on bob-cli-yz.2 (note #7).

Time-gated: the rewrite must ship for a few release trains before removal is safe, so it cannot land inside the epic that introduced it.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-zi: Drop the bare-%o transition rewrite to %o:off after a few release trains [open]"]
```
