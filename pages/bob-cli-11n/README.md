# Bead: bob-cli-11n — One-way live content sync for Bob bead mirrors on a mirror-digest change

[Bead Pages](../README.md) / bob-cli-11n

**Status:** ○ open · **Type:** ◆ task · **Task type:** ✦ feature
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-11d.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-11d.land/README.md) · **Size:** large
**Created:** 2026-12-20 15:18:35 EST

## Description

Proposed by bob-cli-11d.8 (note #2, PROPOSED FOLLOW-UP; plan:202612/bob_bead_task_mirror.md requirement A2 "live sync is out of scope") and triaged by the bob-cli-11d land agent.

bob-cli-11d made Bob beads intent-complete mirrors of their Obsidian task at draft/redo/claim time and persists a content-bound mirror digest on the ledger request row (schema v11). Edits to the task after drafting never reach the bead. Add one-way live content sync: when a request's live mirror digest differs from the stored one, re-render the drafted generation after a settle window, then rewrite the bead description and add an attributed delta note, with history kept through bead events. Lane changes must still never close or edit bead status (A9), and attachments must keep the bead-store audience rules.

---

\## Feature proposal

Settle-windowed re-render of a drafted generation when its live mirror digest diverges from the stored ledger digest, rewriting the bead description and adding an attributed delta note with history through bead events

plan:202612/bob_bead_task_mirror.md A2 excludes live sync from bob-cli-11d; the epic only persisted the digest so sync could be built later

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-11n: One-way live content sync for Bob bead mirrors on a mirror-digest change [open]"]
```
