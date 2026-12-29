# Bead: bob-cli-1a8 — gpg-agent and ssh-agent stop the SASE disk reaper from freeing finished runs' temp folders

[Bead Pages](../README.md) / bob-cli-1a8

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.bob-cli-19n.1.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-19n.1.land/README.md) · **Size:** large
**Created:** 2026-12-29 10:45:09 EST

## Description

Proposed by `bob-cli-19n.1.4` (note 1) and seen again by `bob-cli-19n.1.6` (note 1). Triaged by the `bob-cli-19n.1` land agent.

On apollo the `managed_tmp_reaper` pass of `sase disk reap` gave up with "16 required observation(s) incomplete". It then skipped every dead launch and size-pressure folder, about 15 GB of finished runs. `~/.cache/sase/tmp` reached 24.3 GiB and `/` fell below the 20 GiB floor `workspace.repo_clone_min_free_bytes`, so `sase repo open` refused to clone. That blocked two phases of the epic until Bryan approved a manual cleanup.

Cause: gpg-agent and ssh-agent make themselves unreadable, so `/proc/<pid>/environ` and `cwd` return "Permission denied" even to their own user. `crates/sase_core/src/launch_scratch_liveness.rs` in sase-core treats an unreadable process as a possible holder. It exempts processes older than the scratch folder, zombies and system services. An agent started later by a user shell gets none of these. I confirmed on 2026-12-29 that gpg-agent's `environ` is unreadable on apollo and that the code still has only those three exemptions.

Settle first: how to recognize such a process safely. Its name alone can be faked, but its parent, start time and executable are readable. One unreadable process should at most hold the folders it could have inherited, and the result should name the process that blocked the pass.

---

\## Bug

- **Location:** `sase-core: crates/sase_core/src/launch_scratch_liveness.rs, used by managed_tmp_reaper`

On Linux, start gpg-agent from a user shell after a launch, let the launch finish, then run sase disk reap -j: managed_tmp_reaper reports incomplete observations and skips every folder.

About 15 GB stayed on apollo and sase repo open refused to clone.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-1a8: gpg-agent and ssh-agent stop the SASE disk reaper from freeing finished runs' temp folders [open]"]
```
