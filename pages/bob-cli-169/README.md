# Bead: bob-cli-169 — Keep the Mac destination menu after \`\>\` open while the name is typed

[Bead Pages](../README.md) / bob-cli-169

**Status:** ○ open · **Type:** ◆ task · **Task type:** ✦ feature
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.bob-cli-152.1.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-152.1.land/README.md) · **Size:** large
**Created:** 2026-12-24 16:49:01 EST

## Description

Proposed by bob-cli-152.1.7 (note #2), triaged by the bob-cli-152.1 land agent. bob-mac-capture's docs/capture-transfers.md documents the current behaviour: the route menu opens on the bare `@` and closes when you type a letter. It was the same before that epic.

---

\## Feature proposal

After `> @`, keep Bob's rows and filter them locally as the name is typed, so `> @q` still shows `❓ Questions` with what choosing it does. A faster Bob lane would also work.

The epic changed what rows say, not when they show. Asking Bob on every key would break decisions:capture-keystrokes-have-latency-budgets, because complete-transfer-route takes about 450 to 580 ms at p50, so this needs its own design.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-169: Keep the Mac destination menu after `&gt;` open while the name is typed [open]"]
```
