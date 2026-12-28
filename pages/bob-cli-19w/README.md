# Bead: bob-cli-19w — Refuse dependency words such as "depends on" as relation labels

[Bead Pages](../README.md) / bob-cli-19w

**Status:** ○ open · **Type:** ◆ task · **Task type:** ✦ feature
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.kellys\_mbp.bob-cli-19t](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.kellys_mbp.bob-cli-19t/README.md) · **Size:** medium
**Created:** 2026-12-28 18:33:08 EST

## Description

A relation label is free text, so `bob capture 'Gamma task @dev^gamma ~dev:alpha||"depends on"'` writes `LINKS: depends on [[#^alpha]]` and leaves Gamma Ready while Alpha is open. The line reads like a dependency but blocks nothing.

`|` asks for a description the first time a label is used, but `||` skips that. The only reserved label today is the mention label, in `src/native/task_relations/label.rs` (`normalize_relation_label`).

Idea: refuse "depends on", "blocks", "blocked by", and "waits on" as labels in every authored writer (capture, the Links stages, `bob task relate`, `bob relations rename`), with a message that names `&` or `*`. Readers can stay tolerant.

---

\## Feature proposal

Every authored writer refuses "depends on", "blocks", "blocked by", and "waits on" as relation labels and names & or * instead.

bob-cli-19t is a question to answer, not a code change.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-19w: Refuse dependency words such as \"depends on\" as relation labels [open]"]
```
