# Bead: bob-cli-sf — Offer the semicolon task-picker alias in x= link tails

[Bead Pages](../README.md) / bob-cli-sf

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ✦ feature
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.bob-cli-s8.3.1.land` · **Size:** medium
**Created:** 2026-11-30 15:01:00 EST

## Description

Proposed by bob-cli-s8.3.1.3 note #3. Offer the editor-only semicolon-to-colon alias when an x= parent-line task-link tail is ready for a task picker (for example x=lunch~1130 ;). In src/native/capture_language/rewrite.rs, expand_semicolon_colon_alias deliberately excludes on_past_item_parent_line from TaskLinkItem because that alias lesson says at an item start. Add a distinct alias identity and accurate lesson copy, coordinate the Bob Mac Capture lesson map via the linked repo, and cover subsequent links, caret replacement ranges, literal log prose, and child logs. Keep raw capture grammar unchanged. The existing :query completion already works; only the typing shortcut is proposed. Size medium: a bounded CLI alias plus client lesson-map and regression update; no new placement or transaction engine.

---

\## Feature proposal

Proposed by bob-cli-s8.3.1.3 note #3. Offer the editor-only semicolon-to-colon alias when an x= parent-line task-link tail is ready for a task picker (for example x=lunch~1130 ;). In src/native/capture_language/rewrite.rs, expand_semicolon_colon_alias deliberately excludes on_past_item_parent_line from TaskLinkItem because that alias lesson says at an item start. Add a distinct alias identity and accurate lesson copy, coordinate the Bob Mac Capture lesson map via the linked repo, and cover subsequent links, caret replacement ranges, literal log prose, and child logs. Keep raw capture grammar unchanged. The existing :query completion already works; only the typing shortcut is proposed. Size medium: a bounded CLI alias plus client lesson-map and regression update; no new placement or transaction engine.


The approved clock_pin_fills plan requires :query, @ and ^ completion but does not require a semicolon typing alias. Existing task_link_item is explicitly item-start-only. This is an optional cross-client convenience, not a failure of clock-pin execution or a prerequisite for bob-cli-s8.3.1 landing.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-sf: Offer the semicolon task-picker alias in x= link tails [ready]"]
```
