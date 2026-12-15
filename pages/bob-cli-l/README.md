# Bead: bob-cli-l — Clear the retired agent-hood publication requests blocking commit-link publication

[Bead Pages](../README.md) / bob-cli-l

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** · untyped
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-j.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-j.land/README.md) · **Assignee:** `bob-cli-l` · **Size:** small
**Created:** 2026-08-14 08:16:47 EDT · **Closed:** 2026-08-14 11:03:43 EDT

## Description

sase agent sync reports publication requests that were retired as unpublishable and never cleared, and the retirement now degrades commit traceability: every sase_git_commit into bobs-org/bob-mac-capture warns 'this project already has 2 retired agent-hood publication requests. The link written to this commit may remain unavailable until the outbox is cleared.' The SASE_AGENT link in those commit messages therefore points at an agent page that may never materialize.

Not specific to one project. sase agent sync --check --json also shows the same class of quarantine diagnostic under project actstat: "publication request bbugyi200.athena.sase-js.9@9f51c7b86c58 retired as unpublishable: published agent page for 'bbugyi200.athena.sase-js.9' did not materialize during full sync; run 'sase agent sync --drop-retired' to drop it".

The tool names its own remedy: sase agent sync --drop-retired, which drops retired publication requests and reports how many were dropped and why. Scope: run it, confirm the outbox clears for every affected project, re-run a commit (or sase agent sync --check) to confirm the warning is gone, and confirm whether the affected commits' SASE_AGENT links now resolve or need a republish. Left unrun by agents so far because the flagless sync also drains publication retries, publishes commit-eligible hoods, and pushes across projects — a cross-cutting action outside any one phase's scope.

Proposed as a PROPOSED FOLLOW-UP note by epic phase bead bob-cli-j.4, and re-observed by the bob-cli-j land agent on commit f59ab74.

## Notes

[2026-08-14T15:03:43Z · bob-cli-l] Ran sase agent sync --drop-retired: actstat dropped 1 retired publication request and bob-cli dropped 2. Verified sase agent sync --check --json reports actstat, bob-cli, and sase all ready with quarantine=0 and pending=0. Checked recent bob-mac-capture SASE_AGENT URLs, including f59ab74, and all returned HTTP 200; no republish needed.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-l: Clear the retired agent-hood publication requests blocking commit-link publication [closed]"]
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-l](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-l/README.md) | [bob-cli-l](README.md) | 0 |
