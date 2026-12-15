# Bead: bob-cli-rt — Task block layout treats Gmail's 📬 REOPEN LOG as a loose note, so the first-req scoop and tidy file it under Notes

[Bead Pages](../README.md) / bob-cli-rt

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⨯ bug · **+1 reports:** +2
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.1hq](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.1hq.md) · **Size:** medium
**Created:** 2026-11-28 08:21:11 EST · **Closed:** 2026-12-01 13:06:37 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202611/task_log_datetime_stamps.md][1] | derived from the plan's `bead_id:` frontmatter field |
| related | [bead:bob-cli-qc][2] | Same task_block_layout zone rules; the merge-into-task change that resolves qc also runs the first-req scoop this bug corrupts |
| related | [bead:bob-cli-ry][3] | Adding REOPEN LOG to ManagedTaskLogKind (rt's fix) would make first_direct_managed_log_start also match it; coordinate the Schedule-only lookup |
| related | [bead:bob-cli-sn][4] | Same Authored-misclassification-feeds-the-loose-note-scoop mechanism; rt fixes REOPEN LOG, sn fixes link-only Gmail wire bullets — coordinate the classifier/scoop fix |
| related | [bead:bob-cli-t4][5] | Inverse classification bug in the same task-children/tidy loose-note filing path (a managed log treated as a loose note) |

_Plus 4 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--plans/blob/main/202611/task_log_datetime_stamps.md
[2]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-qc/README.md
[3]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-ry/README.md
[4]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-sn/README.md
[5]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-t4/README.md

<!-- sase:links:end -->

## Description

\## Bug

- **Location:** `src/native/task_children.rs::classify_task_child_with_filter (plus bob-plugins layout/req twins)`

Root cause: `task_children::classify_task_child_with_filter` (src/native/task_children.rs) recognizes only the CANCEL, SCHEDULE, WORK, and ROTTEN logs as `ManagedLog` children. The Gmail reopen writer's direct-child `📬 **REOPEN LOG**` (`REOPEN_LOG_MARKER` in src/native/gmail/sync/reopen_plan.rs; docs/gmail.md "Each reopen prepends a dated entry under a direct-child 📬 **REOPEN LOG**") therefore classifies as `Authored`. `task_block_layout` then treats it as a loose note, so:

- the first-req scoop (`insert_reqs`, `toggle_note_req`) and `bob task tidy` file the REOPEN LOG into the task's `- **Notes**` drawer;
- `layout_violations` reports it as `note-outside-notes` on a req-owning task;
- `task_merge::payload::source_payload` copies a source's REOPEN LOG into the merge target as authored body instead of keeping it on the tombstone with the other managed logs.

The bob-plugins JS layout and requirement twins have no REOPEN LOG handling either (`grep -rn "REOPEN LOG" plugins/*/src` is empty), so the fix spans both repos and their shared RL vectors.

Repro (bob 0.6.0, 2026-11-28): copy `~/bob/job_email_recruiters.md` into a scratch dir, change the `^ecogpt` task's child `- [[mail/2026/261110_ecogpt_founding_engineer|…]]` to `- [ ] [[mail/…]]`, then run `bob task tidy -b <scratch> job_email_recruiters`. The dry run files both `Need to send her my CV!` and the `📬 **REOPEN LOG**` subtree under a new `- **Notes**` drawer.


Any Gmail Task that was reopened by a reply and later gains its first requirement (capture `- [ ]`, Ctrl+], a merge into it once merges write reqs, or `bob task tidy -a`) has its REOPEN LOG buried inside its Notes drawer, out of the logs zone. That breaks REOPEN LOG history placement and its recovery dedupe, which looks for a direct-child REOPEN LOG. About four open vault tasks carry a REOPEN LOG today.

## Notes

[2026-12-01T18:06:37Z · bob-cli-sq.2] sq.1 (Rust ca6cc4f1) classifies REOPEN LOG as ManagedLog::Reopen; sq.2 carries it into all four drawer twins (RESERVED_KEYS + managed-line) and the req-lines/layout twins. Verified: RL65 tidy keeps REOPEN LOG managed through scoop on cycler+nav twins, build:check + twin-copies + vectors green, bob plugins sync deployed.

## +1 Evidence

> **+1** by `bob-cli-rv.land` · 2026-11-28 12:37:31 EST
> **Observed since:** 2026-11-28 12:27:47 EST
>
> Independently found while planning epic bob-cli-rv (plan:202611/task_log_datetime_stamps.md, 'Known pre-existing issues'): 📬 REOPEN LOG is missing from the task_children registry (src/native/task_children.rs ManagedLogKind has only Schedule/Work/Rotten/Cancel; capture::ManagedTaskLogKind in src/native/capture/sub_bullet.rs:501 has only Schedule/Work/Rotten) AND from task_split's marker list (src/native/task_split/plan.rs:1041-1043 checks SCHEDULE/WORK/ROTTEN LOG only), so splits can also treat a REOPEN LOG as an authored note. Re-confirmed on bob-cli master b307eb41. The fix should cover the task_split marker list too. Triaged by the bob-cli-rv land agent.

> **+1** by `research.71.cld` · 2026-12-01 10:42:33 EST
> **Observed since:** 2026-12-01 10:25:29 EST
>
> Independent repro on bob-cli master (125ba7fc) 2026-12-01: a throwaway vault with '- [ ] #task Reply to Kelly' + a '- [ ] Draft the answer' req + a direct '📬 **REOPEN LOG**' child; 'bob task tidy -b <tmpvault>' dry run reports '1 note filed under new NOTES' and moves the REOPEN LOG (with its entry) under a new '- **Notes**'. New impact: the task-anatomy bullet design under research (only note bullets keep Obsidian's dot; Bob-owned link/log lines get their own marks) builds on this classifier, so until rt lands a REOPEN LOG would render as a note. All bob-plugins twins (drawer_is_managed_line, taskBlockClassifyChild, taskReqManagedLogKind) also lack it.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-rt: Task block layout treats Gmail's 📬 REOPEN LOG as a loose note, so the first-req scoop and tidy file it under Notes [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-rv.land][1] | Need the candidate report | 1 |
| read-by | [agent:bob-cli-sq.2][2] | Need rt scope to verify twin phase covers it | 1 |
| read-by | [agent:research.71.cld][3] | Check whether the REOPEN LOG classifier bug is already tracked before filing | 1 |
| read-by | [agent:research.71.final][4] | Verify the REOPEN LOG classification-gap bead cited by swarm reports before consolidating | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-rv.land/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-sq.2/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.71.cld/README.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.71.final/README.md

<!-- sase:referenced-by:end -->
