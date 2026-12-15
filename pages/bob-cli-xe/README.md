# Bead: bob-cli-xe — bob periods brief panics on a Work Log row whose italic lead has an early multi-byte character

[Bead Pages](../README.md) / bob-cli-xe

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-x9.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-x9.land.md) · **Size:** small
**Created:** 2026-12-12 20:15:20 EST

## Description

Proposed by bob-cli-x9.3 (PROPOSED FOLLOW-UP note #1), reproduced and triaged by the bob-cli-x9 land agent. Predates that epic (also reproduced on c137627b).

**Root cause.** `dated_entry_text` (`src/native/periods/brief.rs`) slices `stamp[..4]` by byte. A Work Log row whose italic lead has a multi-byte character inside the first four bytes panics. The caller is `work_log_entries` / `stamped_entry`; the Rotten Log reader is safe because it checks the stamp with `parse_task_log_stamp` first.

**Fix.** Parse the stamp with `parse_task_log_stamp` (`src/native/task_log_stamp.rs`) there too, and treat anything else as undated text. Look for other byte slices of stamps in the same file. Add a unit test with an em dash and an emoji in the first four bytes.

---

\## Bug

- **Location:** `src/native/periods/brief.rs dated_entry_text
`

At e697024a, a one-note vault with `- [ ] #task Live ^live`, a `**WORK LOG**` child, and the row `- *the—italic lead* then prose`. Run `bob periods brief 2026-W29 -f json`: "end byte index 4 is not a char boundary; it is inside '—'", exit 101.


One such row anywhere in the vault makes every brief that reads it crash, with no output.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-xe: bob periods brief panics on a Work Log row whose italic lead has an early multi-byte character [ready]"]
```
