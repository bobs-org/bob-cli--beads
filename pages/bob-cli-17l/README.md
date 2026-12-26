# Bead: bob-cli-17l — apollo's epic\_liveness job retries bob-cli-w6 every minute though its one recovery is spent

[Bead Pages](../README.md) / bob-cli-17l

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-16u.1.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-16u.1.land/README.md) · **Size:** large
**Created:** 2026-12-26 04:48:31 EST

## Description

Proposed by `bob-cli-16u.1.14` (note 7) and triaged by the bob-cli-16u.1 land agent. This is in the sase repository.

On apollo the scheduler job `epic_liveness` fails on every run, about once a minute, and for another reason than on athena. Its log says:

`gh_bobs-org__bob-cli/bob-cli-w6: close token already has proc epic-recovery-45d52ce0...`

The message has been there since at least 2026-12-21 16:33 EST. bob-cli-w6 is still IN_PROGRESS: its three phases are closed, and its land agent wrote an audit on 2026-12-09 that lists defects still to fix. The one recovery that sase allows per close token was already spent, so the job reports the same error for good and never gets the epic landed.

Two things to settle: what `sase_chop_epic_liveness.py` should do once the token is used (tell a person once, then stay quiet), and starting the landing of bob-cli-w6 again.

---

\## Bug

- **Location:** `src/sase/scripts/sase_chop_epic_liveness.py, close token already has proc (sase repo)`

Read the log of the epic_liveness job on apollo, and sase bead read bob-cli-w6.

A finished epic waits unlanded and nobody is told, while the job logs an error every minute.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-17l: apollo's epic_liveness job retries bob-cli-w6 every minute though its one recovery is spent [open]"]
```
