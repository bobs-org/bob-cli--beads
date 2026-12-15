# Bead: bob-cli-3k — task-status-cycler: Alt+\]/Alt+\[ closing a task skips finalizeClosedTasks (no immediate Blocked-dependent recovery)

[Bead Pages](../README.md) / bob-cli-3k

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.3f.cld](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.3f.cld/README.md) · **Size:** small
**Created:** 2026-10-02 15:15:20 EDT · **Closed:** 2026-10-09 13:31:52 EDT

## Description

In bob-plugins `plugins/task-status-cycler/main.js` (verified at bob-plugins `ede89d3`, task-status-cycler 1.19.0), the Alt+] / Alt+[ status cycle (`handleCycleCommand`, line ~8226) writes the new checkbox through `setActiveCheckboxStatus` and, when leaving `[?]`, runs `applyBlockedStatusRetirementInEditor`. It never calls `finalizeClosedTasks` (line ~6841), which is the hook every Ctrl+Enter close path uses (call sites ~8960, 9000, 9133, 9171, 9613, 9709) to:

1. recover Blocked `[?]` dependents whose last open `[dependsOn::]` target just closed (`recoverBlockedDependents`), and
2. retire closed-task references (strike `![[…]]` → `~~[[…]]~~`).

The cycle order is `? → ' ' → / → * → x → -`, so Alt+] from Next `[*]` lands on Done `[x]`, and Alt+[ from Blocked lands on Cancelled `[-]`. A prerequisite closed this way leaves its dependents `[?]` until the next `bob task-status-hooks` run (every 15 minutes on the MacBook), while the same close through Ctrl+Enter recovers them immediately. A code survey suggests the counted and transcluded cycle paths (around lines 8605, 8708–8746, 9254, and `cycleResolvedTranscludedTaskLink`) have the same gap; confirm before changing them.

Suggested fix: when a cycle (bare, counted, or transcluded-target) moves a task into a DONE or CANCELLED type, collect the closed identities and call `finalizeClosedTasks` exactly as the Ctrl+Enter paths do. Check the README row and docs/task-status-hooks.md ("Ctrl+Enter recovery in the Task Status Cycler plugin is intentionally narrower and immediate") first, in case cycling was deliberately left out of immediate recovery. If it was, record that decision in the README instead.

---

\## Bug

- **Location:** `bob-plugins plugins/task-status-cycler/main.js handleCycleCommand (~8226) → setActiveCheckboxStatus; missing finalizeClosedTasks (~6841)`

In Obsidian, give task B [id:: x__b] ^b and task A [dependsOn:: x__b] status [?]. Put the cursor on B (status [*]) and press Alt+]; B becomes [x]. A stays [?] until bob task-status-hooks runs. Repeat with Ctrl+Enter on B: A is reopened to [ ] immediately.

A dependent task looks Blocked for up to 15 minutes after its last prerequisite is closed by cycling; closed-task embeds are not retired until the hooks run. Low severity: the hooks backstop it.

## Notes

[2026-10-09T17:31:52Z · bob-cli-5w.10] Alt+]/Alt+[ closes now route through finalizeClosedTasks via finalizeCycledClosedTasks (bare, counted, transcluded-target; Cancelled uses closeKind cancelled, recover-only with not_linked cancelled). Verified: new scripts/test-task-status-cycler-successor-polish.cjs (7 tests incl. Alt+] links successor, Alt+[ recovers without linking), all 265 task-status-cycler tests green, npm run validate green. Work in bob-plugins working tree (cycler 1.29.0), synced via bob plugins sync.

## References

- research:202610/task\_dep\_links/task\_dep\_links\_\_cld.md

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-3k: task-status-cycler: Alt+]/Alt+[ closing a task skips finalizeClosedTasks (no immediate Blocked-dependent recovery) [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-5w.10][1] | cycler_polish needs Alt+] routing context | 1 |
| read-by | [agent:research.0p.cld][2] | Related close gesture skipping dependent recovery; may bear on the auto-link design | 1 |
| read-by | [agent:research.0p.final][3] | Check related Alt+] close recovery bug cited by cld | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-5w.10/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.0p.cld/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.0p.final/README.md

<!-- sase:referenced-by:end -->
