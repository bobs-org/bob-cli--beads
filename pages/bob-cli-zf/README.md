# Bead: bob-cli-zf — Write identity tags (gtd/pre/post, stage tags) in the lead slot so checklist glyphs render

[Bead Pages](../README.md) / bob-cli-zf

**Status:** ○ open · **Type:** ◆ task · **Task type:** ✦ feature
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-yz.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-yz.land/README.md) · **Size:** large
**Created:** 2026-12-15 23:30:20 EST

## Description

\## Feature proposal

Add a per-tag `slot: lead` to capture.tags (src/native/config/capture.rs load_task_tags_config) so %o:<tag> can write identity tags such as #gtd, #pre, #post, and stage tags before the title. Obsidian's checklist glyphs read those tags in the lead position. Today the %o:<tag> splice in src/native/capture/plan.rs writes every tag after the title, and docs/capture.md 'Tags' carries the caveat that gtd/pre/post are allowed but not seeded. Plan follow-up 2 of plan:202612/percent_o_tag_family.md; proposed on bob-cli-yz.2 (note #2).

The epic's v1 writes tags only at the title end (byte-identical to a hand-typed trailing tag); a lead slot changes the splice contract and needs its own design.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-zf: Write identity tags (gtd/pre/post, stage tags) in the lead slot so checklist glyphs render [open]"]
```
