# Bead: bob-cli-ti — Document clean-rebase validity for macos-ci-check in bob-mac-capture AGENTS

[Bead Pages](../README.md) / bob-cli-ti

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.he--code` · **Size:** small
**Created:** 2026-12-03 05:58:45 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-1x][1] | Extends the existing instruction to watch exact-SHA Mac CI by defining when pre-landing verification survives a conflict-free rebase. |

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-1x/README.md

<!-- sase:links:end -->

## Description

Under `## After you push` in bob-mac-capture/AGENTS.md, after the existing Swift landing paragraph, add: “A pre-landing `Scripts/macos-ci-check` remains valid if origin moves during the run. Rebase and push without rerunning after a conflict-free rebase; rerun only after resolving a Swift conflict. The exact-SHA watch is the gate. Failures also present on the parent belong to its owner; fix new failures forward.” Commit as `docs(agents): keep a green macos-ci-check valid across a clean rebase`, push, and watch the exact-SHA run with `/sase_monitor`. This is docs-only and needs no pre-landing check. Do not make this edit until `bob-cli-sz` and `bob-cli-t1.15.2` are closed and no `ci/precommit/*` run is queued or in progress; if any condition is false, defer the edit.

---

\## Bug

- **Location:** `bob-mac-capture/AGENTS.md, ## After you push`

During a pre-landing Scripts/macos-ci-check, let origin/master advance, then rebase the uncommitted Swift work without conflicts. The existing guidance does not say the green check remains valid, so the agent may repeat the check and lose a verified chance while the shared runner is occupied.

The omission can waste macOS runner time and discard green verification, delaying the landing of unrelated work.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-ti: Document clean-rebase validity for macos-ci-check in bob-mac-capture AGENTS [ready]"]
```
