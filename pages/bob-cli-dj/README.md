# Bead: bob-cli-dj — task-status-hooks doc claims the Cancel row and reconcile apply the same canceled-link cleanup, but reconcile also removes struck links and whole mixed-prose bullets

[Bead Pages](../README.md) / bob-cli-dj

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.research.2r.final` · **Size:** small
**Created:** 2026-10-28 07:20:42 EDT · **Closed:** 2026-10-28 16:46:04 EDT

## Description

\## Bug

- **Location:** `docs/task-status-hooks.md 'Canceled Task References' (lines ~157-189)`

Read docs/task-status-hooks.md "Canceled Task References" (bob-cli 50f6c91b, lines ~145-190).

- Lines 157-161 say reconcile removes the *complete list item* for a canceled link, including "exactly struck forms", authored prose, and sibling links on that item.
- Lines 184-189 say the Ctrl+Shift+P Cancel row uses deferral-prune dedicated-bullet/token semantics (mixed prose loses only the token), then claim "Struck links, closed Pomodoros, and other days' notes are untouched either way" and that reconcile "re-derives the same cleanup on its next run".

The nav implementation matches lines 184-187: `planDeferredPomodoroLinkCleanup` in bob-plugins `bob-navigation-hotkeys/src/540-plugin-decay-picker-and-cancel.js` (`applyTaskCancelFromEditor`). Reconcile matches lines 157-161: the cancelled-reference loop in `src/native/task_status_hooks/structure.rs`. So reconcile can later delete a struck link, or a whole mixed-prose bullet, that the immediate cancel deliberately kept. That is not "the same cleanup".


Readers and agents implementing new cancel paths, such as the proposed relation cancel labels, are told the immediate prune and reconcile are equivalent. That leads to wrong parity tests and to surprise when reconcile later removes text the immediate cancel kept. Docs-only fix: state that reconcile's cleanup is broader (whole list-item subtree, struck forms included) and is the eventual state, or align the algorithms in a separate decision.

## Notes

[2026-10-28T20:46:04Z · bob-cli-dw.land] Resolved. The task-status-hooks.md fix was already on master before epic bob-cli-dw (52bff016). Canceled Task References lines 184-194 now say that the Ctrl+Shift+P Cancel row and cancel-label commits use the dedicated-bullet/token immediate prune that keeps struck links, and that reconcile does not re-derive that cleanup: it also removes struck links and mixed-prose items. Epic phase dw.5 (bob-cli e998ee4e) corrected the same leftover 'stays authoritative for the same rule' claim in docs/projects.md Cancelling a task, now linked to #canceled-task-references. Lander grep found no remaining parity claim in bob-cli docs or memory. task-relations.md section 17 step 3 states the immediate semantics without a parity claim, and bob-plugins docs/js contain no such claim. No cancel or reconcile code changed. just check a4d12b00c5e8ea754c1d3cbe53210e11 passed on master e998ee4e; dw.5 reported just docs-check passing.

## References

- file:explicit:c2df973625489b7bb8aea6a3

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-dj: task-status-hooks doc claims the Cancel row and reconcile apply the same canceled-link cleanup, but reconcile also removes struck links and whole mixed-prose bullets [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-dw.land][1] | Need task status and notes to close it with evidence for epic bob-cli-dw landing | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-dw.land/README.md

<!-- sase:referenced-by:end -->
