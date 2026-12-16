# Bead: bob-cli-za — Add same-line req and req-group dry-run lanes to scripts/dev/bench\_capture

[Bead Pages](../README.md) / bob-cli-za

**Status:** ○ open · **Type:** ◆ task · **Task type:** ✦ feature
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.bob-cli-z1.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-z1.land/README.md) · **Size:** small
**Created:** 2026-12-15 21:41:41 EST

## Description

Proposed by bob-cli-z1.5 (note #2, PROPOSED FOLLOW-UP), triaged by the bob-cli-z1 land agent.

---

\## Feature proposal

Add requirement lanes to scripts/dev/bench_capture. Today it has no `@route+id [ ] text` same-line req lane and no `@route+id` req-group dry-run lane. bob-cli-z1.5 had to time those drafts by hand for its A/B: same-line req p50 91.9→91.2 ms, req group p50 92.9→94.7 ms. A `dry-run-req` lane (and a req-group variant) would make decisions:capture-keystrokes-have-latency-budgets checks on req-capture changes reproducible. Fit the new lanes into whatever A/B ordering and warm-cache fixes bob-cli-yf and bob-cli-ww land.


bob-cli-z1.5's job was to gate req roots in capture and bench them, and it did, by hand. Extending the shared bench tool with new lanes is separate tooling work that serves every later req-capture change.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-za: Add same-line req and req-group dry-run lanes to scripts/dev/bench_capture [open]"]
```
