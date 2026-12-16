# Bead: bob-cli-zd — docs/capture.md tipped alias-id list omits record\_ref

[Bead Pages](../README.md) / bob-cli-zd

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-yz.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-yz.land/README.md) · **Size:** xsmall
**Created:** 2026-12-15 23:29:46 EST

## Description

AliasId::RecordRef is tipped: it returns true in AliasId::tipped() at src/native/capture_language/alias_tip.rs:105, and the alias_tip tests pin it. But the 'The tipped ids are …' sentence in docs/capture.md (~L11712-11716, the capture-rewrite reverse-check paragraph) lists route_after_text through blocked_task without record_ref. Fix: add `record_ref` beside `task_tag_colon`/`parent_task` in that list, then run just docs-gen and just docs-check. Pre-existing: it predates grammar 50. Proposed by bob-cli-yz.4 (note #4). Verified on master a2921b647 by the bob-cli-yz land agent.

---

\## Bug

- **Location:** `docs/capture.md (capture-rewrite 'The tipped ids are' list, ~L11712)`

Compare the tipped-id list in docs/capture.md (grep -n 'The tipped ids are' docs/capture.md) with AliasId::tipped() in src/native/capture_language/alias_tip.rs. RecordRef returns true in code, but record_ref is missing from the docs list.

Docs-only: editor clients (Bob Mac Capture, Obsidian) that build tip handling from the reference miss the record_ref tip on record-note commas.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-zd: docs/capture.md tipped alias-id list omits record_ref [open]"]
```
