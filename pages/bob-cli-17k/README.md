# Bead: bob-cli-17k — athena's epic\_liveness job fails every minute since the tailnet project was split into fleet

[Bead Pages](../README.md) / bob-cli-17k

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-16u.1.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-16u.1.land/README.md) · **Size:** large
**Created:** 2026-12-26 04:48:15 EST

## Description

Proposed by `bob-cli-16u.1.14` (note 4) and triaged by the bob-cli-16u.1 land agent. This is in the sase repository.

On athena the scheduler job `epic_liveness` has failed on every run, about once a minute, since at least 2026-12-25 19:05 EST. Its log says:

`gh_bbugyi200__fleet: recovery is disabled: recovery activation project_id gh_bbugyi200__tailnet does not match gh_bbugyi200__fleet`

So the fleet project kept a recovery record under its old name, tailnet. While the job fails, epics on athena are not recovered. Decide whether a rename should carry the record over or whether the job should report one bad project and go on. bob-cli-16j is about another leftover of a renamed repository.

---

\## Bug

- **Location:** `src/sase/scripts/_epic_recovery_activation.py and sase_chop_epic_liveness.py (sase repo)`

Read the log of the epic_liveness job on athena.

The job never ends well, so interrupted epics on athena may not be picked up again.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-17k: athena's epic_liveness job fails every minute since the tailnet project was split into fleet [open]"]
```
