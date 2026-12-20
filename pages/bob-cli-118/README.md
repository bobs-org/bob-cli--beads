# Bead: bob-cli-118 — sase bob claim reports attached but its in\_progress transition never publishes (bead stays OPEN)

[Bead Pages](../README.md) / bob-cli-118

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.1p1](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.1p1/README.md) · **Size:** large
**Created:** 2026-12-20 08:20:47 EST

## Description

\## Bug

- **Location:** `sase-bob claim transition publish (bob_sase.claim) via sase/bead/cli_common.py::auto_commit_bead_store and sase/workspace_provider/_ownership_authorize.py`

From a live root agent (1p1, bob-cli workspace #11, athena, 2026-12-20 08:16 EST), `sase bob claim "bob:fix-issue-bob-claim" --mode auto --if-writer -f json` returned `status: attached`, `bead_id: bob-cli-117`, exit 0, but stderr carried two failures:

1. `Failed to auto-commit SDD bead store changes` → `WorkspaceOwnershipError: machine mutation refused at <bob-cli workspace #12>/sase/repos/beads: checkout has no matching live workspace claim` (raised from `sase/workspace_provider/_ownership_authorize.py::_infer_machine_context` via `sase/bead/cli_common.py::auto_commit_bead_store`).
2. `Warning: Failed to publish bead claim transition for bead 'bob-cli-117' and agent 'bob-dispatch': SDD repository <bob-cli workspace #12>/sase/repos/beads needs integration but has tracked worktree changes`.

Afterwards `sase bead read bob-cli-117` shows the bead `[OPEN]` with no assignee, although the claim contract (sase-bob docs/commands.md) promises a bead "assigned in_progress to the live worker". The claim ran from workspace #11 yet its bead mutation targeted workspace #12's beads sidecar checkout.


`sase bob claim` reports success while the tracking bead stays OPEN and unassigned, so bead status and the Bob Agent Card disagree with reality, and an OPEN bob bead may be picked up or mis-triaged. Every claim on this host may hit it while the other workspace's beads checkout stays dirty.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-118: sase bob claim reports attached but its in_progress transition never publishes (bead stays OPEN) [open]"]
```
