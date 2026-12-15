# Bead: bob-cli-1v — sase stitch writes a wrong SASE\_PLAN trailer when the bead's plan is machine-local

[Bead Pages](../README.md) / bob-cli-1v

**Status:** ✓ closed · **Resolution:** canceled · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-1t.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-1t.land/README.md) · **Size:** large
**Created:** 2026-08-28 14:05:51 EDT · **Closed:** 2026-09-18 14:51:47 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-y][1] | Both concern hygiene of the bob-cli--plans SDD store; bob-cli-y migrates legacy prompt Markdown out of it, this one is about plans that never reach it. |

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-y/README.md

<!-- sase:links:end -->

## Description

Found by the bob-cli-1t land agent while verifying the epic's commits.

Every commit produced for epic bob-cli-1t carries a `SASE_PLAN` trailer naming the wrong
plan — `202608/highlights_annotation_tasks_section.md`, which belongs to the *previous*
epic — instead of the epic's own `202608/capture_named_pomodoro.md`:

\```
$ git log -4 --format='%h %s%n%b' | grep -E '^SASE_PLAN|^[0-9a-f]{7} '
50a69c3 feat(capture): complete pomodoro-name completions
SASE_PLAN=[202608/highlights_annotation_tasks_section.md][2]
a03bd58 feat(capture): add bob capture-pomodoro-name write command
SASE_PLAN=[202608/highlights_annotation_tasks_section.md][2]
9b7282d feat(capture): add @route:id#pomodoro named targeting
SASE_PLAN=[202608/highlights_annotation_tasks_section.md][2]
cc4c9a3 feat(capture): list pomodoro ledger entries
SASE_PLAN=[202608/highlights_annotation_tasks_section.md][2]
\```

The fifth commit, c9f2e9f in the linked `bob-mac-capture` repo, has the same wrong
trailer. Each trailer renders a markdown link to
`https://github.com/bobs-org/bob-cli--plans/blob/main/202608/highlights_annotation_tasks_section.md`,
so anyone following a bob-cli-1t commit's plan link lands on an unrelated epic's plan.
`sase bead show bob-cli-1t` resolves the correct plan, so the bead link and the commit
trailer disagree.

Likely root cause: this epic's plan exists only in the machine-local store —
`sase plan show 202608/capture_named_pomodoro.md` reports `source: local`, and
`git -C sase/repos/plans ls-tree --name-only origin/main 202608/` lists only
`highlights_annotation_tasks_section.md`. `sase stitch create` has no `--plan` flag, so
the trailer is derived automatically; when the bead's plan is absent from the SDD plans
store the derivation appears to fall back to some other plan in that store rather than
failing or omitting the trailer. Earlier commits whose plans *are* in the store
(9b534e3 → `block_scheduled_captures.md`, 86a0829 →
`resolve_archived_task_status_references.md`) got correct trailers, which is consistent
with that theory.

Fix should decide between: publishing machine-local plans into the project's plans store
when an epic launches; deriving the trailer from the bead's linked plan instead of the
store; or omitting `SASE_PLAN` when the plan cannot be resolved. A silently wrong link
is the one outcome to rule out.

---

\## Bug

- **Location:** `sase stitch create commit-trailer derivation (SASE_PLAN); observed on bob-cli commits cc4c9a3, 9b7282d, a03bd58, 50a69c3 and bob-mac-capture c9f2e9f`

1) Approve and launch an epic whose plan file lives only in ~/.sase/plans (`sase plan show <plan>` reports `source: local`, and the plan is absent from `git -C sase/repos/plans ls-tree origin/main 202608/`). 2) Let its phase agents commit through `sase stitch create`. 3) `git log --format=%b` on the resulting commits: every SASE_PLAN trailer names an unrelated plan that *is* in the store, not the bead plan reported by `sase bead show <epic>`.

Breaks commit-to-plan traceability for every epic whose plan never reached the SDD plans store: the rendered GitHub link points at a different epics plan, so a reader reviewing history is silently sent to the wrong design document. All five commits of epic bob-cli-1t are affected and cannot be corrected without rewriting published history.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-1v: sase stitch writes a wrong SASE_PLAN trailer when the bead's plan is machine-local [closed]"]
```
