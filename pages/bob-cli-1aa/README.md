# Bead: bob-cli-1aa — SASE reopens an escalated question although the follow-up of its replacement gate is already running

[Bead Pages](../README.md) / bob-cli-1aa

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.bob-cli-19n.1.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-19n.1.land/README.md) · **Size:** large
**Created:** 2026-12-29 10:45:34 EST

## Description

Proposed by `bob-cli-19n.1.4` (note 5), triaged by the `bob-cli-19n.1` land agent.

An escalation successor may replace the question it was given with a gate of its own. In session `bob-cli-19n.1.4` that worked, and SASE still declared the escalation failed and asked Bryan the old question:

- 22:27:46Z, 2026-12-28: the custom gate raised by `bob-cli-19n.1.4--esc` was answered.
- 22:30:02Z: its follow-up `bob-cli-19n.1.4--1` started (artifacts `20261228173002`). It finished the phase.
- 22:31:27Z: the fallback raised the old question as gate `c758b410-2d6d-56c0-8e84-7ce9e4e6d246`, with the reason "escalation failed: gate follow-up never launched" (incident `ee2ec97e-d110-480a-abd7-77bec4779910`).
- 13:04:36Z, 2026-12-29: Bryan answered it, twelve hours after the bead closed, and that started a needless turn, `bob-cli-19n.1.4--2`.

The reason comes from `src/sase/scripts/_escalation_chop_reconcile.py`, where `chain_followup_disposition()` still read `pending` after the settlement grace although the follow-up was running. The cause of that stale answer is not known yet. A second gap: the old question's gate stayed open after its phase bead closed.

---

\## Bug

- **Location:** `sase: src/sase/scripts/_escalation_chop_reconcile.py, chain_followup_disposition reads pending`

Escalate a turn that carries questions, let the successor raise a custom gate instead, and answer that gate. The reconcile job can then fail the incident although the follow-up runs. Seen once; see the timeline.

A stale question for Bryan and a wasted agent turn after the bead was closed.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-1aa: SASE reopens an escalated question although the follow-up of its replacement gate is already running [open]"]
```
