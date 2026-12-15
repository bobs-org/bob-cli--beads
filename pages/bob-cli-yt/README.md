# Bead: bob-cli-yt — Show the closed\_at minute on closed rows in Bob Mac Capture's (( and / pickers

[Bead Pages](../README.md) / bob-cli-yt

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ✦ feature
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-y6.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-y6.land/README.md) · **Size:** medium
**Created:** 2026-12-15 09:06:59 EST

## Description

Proposed by bob-cli-y6.6 (PROPOSED FOLLOW-UP note #3), triaged by the bob-cli-y6 land agent.

---

\## Feature proposal

Bob Mac Capture shows the additive `closed_at` minute on closed task rows in the `((` wikilink picker and the `/` picker (for example `✓ 19:42` for a close today), the way the Obsidian date marks now do. bob-cli already emits an optional `closed_at` beside `closed` on wikilink_task `-C` rows, task_goto closed rows, caret-goto landings, capture-related matches, and projects list (bob-cli-y6.6, docs/reference/json-outputs.md); the app decodes the key only when present and does not display it.


Proposed by bob-cli-y6.6 (PROPOSED FOLLOW-UP note #3), triaged by the bob-cli-y6 land agent. bob-cli-y6 was scoped to bob-cli and bob-plugins (storage, writers, Obsidian display); Mac Capture display polish is a bob-mac-capture change behind decisions:mac-capture-is-a-thin-client and needs its own macOS CI run.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-yt: Show the closed_at minute on closed rows in Bob Mac Capture's (( and / pickers [ready]"]
```
