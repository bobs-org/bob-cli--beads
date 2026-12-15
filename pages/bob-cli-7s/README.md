# Bead: bob-cli-7s — Blocks (\*) picker disables non-^prj project residents the writer accepts (a project cannot depend on its own resident)

[Bead Pages](../README.md) / bob-cli-7s

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-7r.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-7r.land.md) · **Size:** small
**Created:** 2026-10-14 20:43:53 EDT · **Closed:** 2026-10-14 21:22:07 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-7r][1] | Epic bob-cli-7r's land tale fixes the identical over-disabling in the new +/@route+ parent-picker guard (project_resident_relation); reuse that helper |

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-7r/README.md

<!-- sase:links:end -->

## Description

\## Bug

- **Location:** `src/native/capture_complete/candidates.rs blocked_task_candidates internal_project guard`

Found by the bob-cli-7r land agent while verifying that epic's new parent-picker guard (which copied this rule).

Scratch vault: `project.md` (frontmatter `type: [[project]]`, `status: wip`) holds `- [ ] #task Project root ^prj` and `- [ ] #task Other resident ^other`; `resident.md` (frontmatter `parent: [[project]]`) holds `- [ ] #task Resident ^resident`.

\```
bob capture-complete -b VAULT -c 20 -f json -- '@resident+resident *'
  project.md prj   | a project cannot depend on its own resident   (correct: the writer refuses)
  project.md other | a project cannot depend on its own resident   (WRONG)
bob capture -b VAULT --dry-run -- '@resident+resident *project:other'
  [dry-run] ok would update  resident.md ... 🧱 would now block "Other resident" ...   (rc=0)
\```

Root cause: in `blocked_task_candidates` (`src/native/capture_complete/candidates.rs`, `let internal_project = recognized_project_paths.contains(&task.note_path) && (...)`, introduced in 78f1a69 by bob-cli-7n) the guard checks only whether the candidate lives in a recognized project note that contains (or is an ancestor of) the owner. The writer only refuses when the dependent is the project's own `^prj` line (`prj_context_for_dependent` + `refuse_internal_prj_targets` in `src/native/capture/dependencies.rs` / `project_deps.rs`). Fix: also require the candidate's block id to be that project's open `^prj` task. Epic bob-cli-7r's land tale fixes the same over-disabling in its new `+`/`@route+` parent-picker guard (`project_resident_relation`), so reuse that corrected helper here if it has landed.


Valid * picker rows are disabled with a false reason in bob capture-complete, shell completion, and Bob Mac Capture's Blocks picker; the user must hand-type the *note:id token. No vault corruption.

## Notes

[2026-10-15T01:22:07Z · bob-cli-7r.land] blocked_task_candidates now uses project_cannot_wait_on_resident, which disables only when the dependent is a recognized project's open ^prj line. @project+project-owner * still disables Project and enables Other resident (tests/cli/capture/complete_blocked_task.rs). *project:other + enables Project root; *project:prj + still disables Other resident and Resident (tests/cli/capture/complete_relationship_owner.rs). just check green.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-7s: Blocks (*) picker disables non-^prj project residents the writer accepts (a project cannot depend on its own resident) [closed]"]
```
