# Bead: bob-cli-rx — bob periods brief Rotten Log walkers never stop at a sibling log and report the oldest entry as the latest reason

[Bead Pages](../README.md) / bob-cli-rx

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-rv.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-rv.land/README.md) · **Size:** small
**Created:** 2026-11-28 12:37:58 EST · **Closed:** 2026-12-12 12:01:43 EST

## Description

\## Bug

- **Location:** `src/native/periods/brief.rs (rotten_entries_as_of ~1890-1918, latest Rotten reason walker ~2034-2060, kept row ~1777)`

Proposed by the epic bob-cli-rv plan (plan:202611/task_log_datetime_stamps.md, "Known pre-existing issues for the land phase to triage"); triaged and re-confirmed on bob-cli master b307eb41 by the bob-cli-rv land agent.

Root cause, in `src/native/periods/brief.rs`:

1. Both Rotten Log walkers (`rotten_entries_as_of`, ~1890-1918, and the latest-reason walker, ~2034-2060) set `in_rotten = true` on the `ROTTEN LOG` marker and never reset it. A later sibling managed log under the same task (`❌ **CANCEL LOG**`, `🗓️ **SCHEDULE LOG**`, `🛠️ **WORK LOG**`, `📬 **REOPEN LOG**`) does not end the scan, because the sibling marker line is not a dated entry and sits deeper than the task's indent. Its `*YYYY-MM-DD…* — …` entries are then counted as Rotten keeps.
2. Rotten Logs are newest-first, but the "latest reason" reads the last-seen entry (`latest = entry` in the loop) and the closed-period "kept" row uses `entries.last()` (~1777). Both pick the OLDEST entry.

The brief's test fixtures write Rotten entries oldest-first and never put a sibling log after the Rotten Log, so both bugs are hidden.

Repro: build a task with `- 🥀 **ROTTEN LOG**` holding `*2026-11-27 08:05* — newest · kept 2× in Next` then `*2026-11-20* — oldest · kept 1× in Next`, followed by a sibling `- 🗓️ **SCHEDULE LOG**` with two entries. Run `bob periods brief` for a period containing those dates. Expected: keeps = 2 and reason "newest". Actual: the Schedule entries add to the keep count, and the reason shown is "oldest" (or the last Schedule entry's reason).


Period briefs over-count Rotten keeps (a task can wrongly reach the ≥3 "kept" threshold) and show a stale reason instead of the most recent one. Fix: reset `in_rotten` when a sibling managed-log marker or any other same-depth child starts. Read the newest entry (the first one) for the latest reason. Add fixtures with newest-first entries and a sibling log after the Rotten Log.

## Notes

[2026-12-12T17:01:43Z · bob-cli-x9.3] Fixed under bob-cli-x9.3. Failing before: tests/cli/periods.rs brief_kept_reads_only_the_rotten_log_newest_entry_first on base c137627b reported a two-keep task beside a Schedule Log as kept 4x with reason 'moved once', and a three-keep task with reason 'ordered the parts' from its Work Log. Passing after: both brief.rs loops are replaced by src/native/periods/rotten_log.rs, which finds the task's own header through the shared child classifier, reads only its rows, and picks the newest stamp (first in file on a tie, nothing after a closed period's end). 6 unit tests cover sibling logs, following tasks and subtasks, mentions, fences, ties, and the period end. just check passes; real-vault W48/W49 briefs no longer show Schedule Log text as a keep reason.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-rx: bob periods brief Rotten Log walkers never stop at a sibling log and report the oldest entry as the latest reason [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-x9.3][1] | Original bug for this phase | 2 |
| read-by | [agent:bob-cli-x9.5][2] | See how earlier phases of this epic closed their task beads | 1 |
| read-by | [agent:research.6i.cdx][3] | Record current statuses for the independent top-ten recommendation | 2 |
| read-by | [agent:research.6i.final][4] | Lead researcher: verify status/size of candidate beads for consolidated bug-fix ranking | 2 |
| read-by | [agent:research.6i.grk][5] | Verify next-tier product-bug beads for ranking | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-x9.3/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-x9.5/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.6i.cdx/README.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.6i.final/README.md
[5]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.6i.grk/README.md

<!-- sase:referenced-by:end -->
