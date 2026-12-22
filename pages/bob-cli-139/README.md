# Bead: bob-cli-139 — sase-bob \_rfc3339 labels New York artifact timestamps as UTC, so Agent Cards show launched\_at five hours early

[Bead Pages](../README.md) / bob-cli-139

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.bob-cli-122.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-122.land/README.md) · **Size:** small
**Created:** 2026-12-22 11:46:35 EST

## Description

Found by `bob-cli-122.11` (note 9) and confirmed in source by the bob-cli-122 land agent.
It predates that epic: `_rfc3339` arrived in sase-bob 961188a on 2026-12-17.

`_rfc3339` turns a 14-digit artifact timestamp into RFC 3339 by labeling it UTC. Artifact
directories are named in New York local time, so every converted `launched_at` is five
hours early (four during daylight time). `ended_at` comes from another field and is
right, so the card shows a run of about a minute as five hours.

Parse the 14-digit form as America/New_York, as `new_york_day` in the ledger already does
for days, and cover both sides of a daylight-time change. The comparison at
`harvest.py:2857` converts both sides the same way, so it should keep working; include it
in the tests. Decide whether existing notes are corrected by a later harvest or left.

---

\## Bug

- **Location:** `sase-bob src/bob_sase/harvest.py::_rfc3339 (lines 3216-3226 at 83255e9)`

Harvest any returned run. body-b, artifact run 20261222105920, has launched_at 2026-12-22T10:59:20+00:00 beside ended_at 2026-12-22T16:00:47+00:00 for a run of about one minute.

Every Agent Card and agent note overstates how long a run took by five hours, on both athena and apollo.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-139: sase-bob _rfc3339 labels New York artifact timestamps as UTC, so Agent Cards show launched_at five hours early [open]"]
```
