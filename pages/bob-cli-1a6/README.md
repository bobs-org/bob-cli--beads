# Bead: bob-cli-1a6 — sase rebase --continue fails when the agent runtime sets GIT\_EDITOR=false

[Bead Pages](../README.md) / bob-cli-1a6

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.bob-cli-19n.1.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-19n.1.land/README.md) · **Size:** small
**Created:** 2026-12-29 10:44:41 EST

## Description

Proposed by `bob-cli-19n.1.3` (note 1), triaged by the `bob-cli-19n.1` land agent.

SASE continues a rebase with `git -c core.editor=true rebase --continue`, so that no editor opens. Git reads the `GIT_EDITOR` variable before `core.editor`. When the agent's runtime sets `GIT_EDITOR=false`, the editor is `false` and the continue fails.

Seen on 2026-12-28 at sase `ca13106c9f`: 43 bead, sdd_store, rebase and fakey tests failed in one `sase tool run check`. All 43 passed as soon as `GIT_EDITOR` was unset. The same call is in four places on current master, so real bead and plans publication can fail the same way inside such an agent, not only the tests:

- `src/sase/vcs_provider/plugins/_git_commit_sync.py`
- `src/sase/vcs_provider/plugins/_git_sync_ops.py`
- `src/sase/sdd/_repository_integration_repair.py`
- `src/sase/agents_sync/publication_diverged_replay.py`

Fix: set `GIT_EDITOR=true` in the child's environment at those calls, ideally in one shared helper, and test with `GIT_EDITOR=false` in the parent. The skill texts that tell agents to run the same command (`sase_git_commit.md`, `sync.yml`) need the same change.

---

\## Bug

- **Location:** `sase: src/sase/vcs_provider/plugins/_git_sync_ops.py and three more callers of git -c core.editor=true rebase --continue`

GIT_EDITOR=false git -c core.editor=true var GIT_EDITOR prints false, so rebase --continue runs false as its editor and fails.

Bead and plan publication that has to continue a rebase, and 43 tests, under any runtime that sets GIT_EDITOR=false.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-1a6: sase rebase --continue fails when the agent runtime sets GIT_EDITOR=false [open]"]
```
