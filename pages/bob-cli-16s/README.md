# Bead: bob-cli-16s — SASE host completion reports no commits and only the last turn's launch time, so Bob agent notes lack host\_commits

[Bead Pages](../README.md) / bob-cli-16s

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.research.bob-cli-16m.final](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.research.bob-cli-16m.final/README.md) · **Size:** large
**Created:** 2026-12-25 09:04:13 EST

## Description

SASE's host completion verdict reports no commits and only the last turn's launch time, so Bob agent notes never carry `host_commits` and show a wrong run time.

Root cause, read in source: `host_completion_verdict_with_probes` in sase-core `crates/sase_core/src/agent_scan/host_completion.rs` picks the newest record of the session and fills
- `commits` from `latest.agent_meta.commit_result` only. SASE writes commits to `commit_results.json` (`src/sase/workflows/commit/commit_tracking.py`), and I found no writer of `commit_result` in `agent_meta.json`.
- `launched_at` from `latest.timestamp`, the start of the last turn, not of the session.

sase-bob `src/bob_sase/harvest.py::_completion_facts` copies both onto the agent note.

A fix needs a session-wide rollup in sase-core. Clearing the false "no evidence" label on runs whose commits land after the turn ends would also need sase-bob to use those commits.

Found while consolidating research for bob-cli-16m. That design reads run time from the note's timeline, so it does not depend on this fix. bob-cli-139 (closed) fixed a different launch-time bug, the New York/UTC label.

Duplicate check covered the bob-cli bead store only; SASE's own store was not searched.

---

\## Bug

- **Location:** `sase-core crates/sase_core/src/agent_scan/host_completion.rs: host_completion_verdict_with_probes`

Run 'bob agents list -f json' and count host_commits on review and review_thin notes: 0 of 89 on 2026-12-25. On apollo, of 316 bob-cli run records dated 2026-12-22 to 12-25, 175 have commit_results.json and 0 have agent_meta.commit_result. bob-cli-15y shows a 20m span while its timeline shows 1h46m running.

Agent Cards and the Agents Dash never show a host-verified commit count and understate multi-turn runs. 7 of 15 'review · no evidence' notes are runs whose commit landed after the turn ended.

## References

- file:explicit:4246ca6b853492b8b97762fa

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-16s: SASE host completion reports no commits and only the last turn's launch time, so Bob agent notes lack host_commits [open]"]
```
