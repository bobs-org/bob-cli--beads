# Bead: bob-cli-1c4 — Two bob-plugins prose task band tests fail since the year changed to 2027

[Bead Pages](../README.md) / bob-cli-1c4

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⚙ ci
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.bob-cli-1bq.1.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-1bq.1.land/README.md) · **Size:** small
**Created:** 2027-01-02 01:44:46 EST

## Description

Proposed by bob-cli-1bq.1.6, 1bq.1.9 and 1bq.1.13 (note 1). Reproduced by the bob-cli-1bq.1 land agent on a clean bob-plugins checkout at 2bf13175.

'scope helpers: empty copy, key label, close badges, done/ paths' (line 733) and 'closed rows wear close badges and Archived, and stay full contrast' (line 819) expect 'Done Dec 14'. The badge names the year once the closed row is from another year, so since January 1 it says 'Done Dec 14, 2026'. The product is right.

**Fix.** Pin the clock in these tests, or build the row's date from the current year. Look for other tests in the folder that compare a fixed 2026 date with the real clock.

---

\## CI failure

- **Node:** `scripts/test-navigation-prose-task-band.cjs::scope-helpers-and-close-badges`

Both fail on every run since 2027-01-01, on clean trees, on apollo. They compare a fixed date with the real clock.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-1c4: Two bob-plugins prose task band tests fail since the year changed to 2027 [open]"]
```
