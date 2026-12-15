# Bead: bob-cli-l1 — Staged monitor carries an uncommitted opened-repo edit, so a deploy command depending on that commit runs against the old tree

[Bead Pages](../README.md) / bob-cli-l1

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-k3.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-k3.land.md) · **Size:** large
**Created:** 2026-11-12 13:52:29 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-dn][1] | Earlier opened-repo commit-obligation loss across a monitor handoff; adjacent root cause in the same final-declaration carry path |

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-dn/README.md

<!-- sase:links:end -->

## Description

\## Bug

- **Location:** `SASE /sase_final opened-repo obligation vs staged-monitor carry (carry_allowed / submission_required)`

Proposed by bob-cli-k3.9--1, note #4 (epic bob-cli-k3). The cutover phase edited the linked `chezmoi` checkout, removing the 77-line `records:` mapping, and needed `chezmoi update -a --force` to run after that edit was committed. It staged that deployment command through `/sase_monitor`.

- Before staging, the final-declaration context required a commit decision for the opened repo `repo-504883e0d683`.
- After an unprepared monitor was staged, the same context reported `carry_allowed=true` and `submission_required=false`, and the session forbade optional declarations. The opened-repo edit was therefore never committed before the host started the monitor.
- The monitor (`psav64nvq48b`) ran `chezmoi update -a --force` against the uncommitted checkout and restored the committed `records:` mapping, undoing the deployment. A follow-up turn needed explicit `/sase_git_commit` authorization (chezmoi `fd393a3d`) before the deployment would stick.

Impact: any agent that edits an opened repo and then stages a monitor whose command depends on that edit being committed loses the edit's effect. SASE should either require the opened-repo commit decision whenever a staged monitor is carried, or commit pending opened-repo work before the host adopts the monitor.


Any opened-repo edit plus a dependent staged monitor silently loses the edit's effect; it took an extra turn and explicit commit authorization to recover.

## Notes

[2026-11-17T16:12:16Z · 1dh] 2026-11-17 triage: a sase-tool bug filed in bob-cli; no fix found in sase as of 2026-11-17.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-l1: Staged monitor carries an uncommitted opened-repo edit, so a deploy command depending on that commit runs against the old tree [ready]"]
```
