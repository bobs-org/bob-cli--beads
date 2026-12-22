# Bead: bob-cli-11y.8 — Cross-surface copy and docs reconciliation

[Bead Pages](../README.md) / [bob-cli-11y](README.md) / bob-cli-11y.8

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.research.9y.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.research.9y.plan.md) · **Assignee:** `bob-cli-11y.8` · **Size:** small
**Created:** 2026-12-21 10:35:46 EST · **Closed:** 2026-12-21 23:38:00 EST
**Plan:** [202612/task\_picker\_closed\_scope.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/task_picker_closed_scope.md)

## Description

scope-contract-sweep: walk CS1–CS10 against the shipped docs in all three repos, fix copy drift, run every docs gate, and handle the optional decision record per record_scope_decision.

## Notes

[2026-12-22T04:35:17Z · bob-cli-11y.8] PROPOSED FOLLOW-UP: Obsidian Linked from Closed misses lack the contract copy — bob-plugins plugins/bob-navigation-hotkeys/src/305-relation-stage-copy.js relationStageEmptyCopy has no Linked-from branch, so a miss reads "No closed tasks match" or "No tasks match" instead of "No editable closed tasks match “q” · archived tasks are read-only (~ flips to Links To)"; and 304-relation-stage-view.js planLinkedFromStageView adds the zero-match row only when CURRENT is empty (ordered.length === 0 && out.length === 0). Found by reading the code; left alone because this phase covers docs only in bob-plugins.

[2026-12-22T04:35:35Z · bob-cli-11y.8] PROPOSED FOLLOW-UP: Mac Capture still says "Completed history" for closed rows — bob-mac-capture Sources/CaptureCore/DependencyPickerPresentation.swift (~line 573) uses it as the detail summary of a closed ~ / ~~ row, where scope_copy = closed calls for Closed. Found by reading the code; Swift is outside this docs phase.

[2026-12-22T04:35:44Z · bob-cli-11y.8] PROPOSED FOLLOW-UP: On apollo the vault copies of bob-ledger-tools and task-status-cycler differ from bob-plugins master 58aabc22; sync --dry-run refuses bob-ledger-tools because it was deployed from an uncommitted build in bob-cli_11 (0afb53a, 2026-12-21T23:41:27Z). Not forced. For epic note #3: block-id-prompt and bob-navigation-hotkeys in the apollo vault match master byte for byte; athena was not checked.

[2026-12-22T04:38:00Z · bob-cli-11y.8] Walked CS1-CS10 against the docs in all three repos and the shipped picker code, and fixed the drift. bob-cli: Task picker scope in docs/capture.md gains the copy table, CURRENT/selection/repeat rules, and links to every surface reference. bob-plugins: taskLinks is listed as v2, the retired history group is gone, miss copy and the Linked from Closed pool are documented, and bob-navigation-hotkeys.md (5984) and bob-ledger-tools.md (5986) are back under the 6000-word cap. bob-mac-capture: Completed history, toggle selection, miss copy, (( footer, and the Command-X Cut rule match the code. Completed decisions:task-pickers-toggle-closed-with-cmd-x (already created by 11y.2): eligible/open-only lists, CURRENT rule, missing rejected alternatives, research and commit evidence, and aliases that now resolve; this also removes its docs/block-id-prompt.md citation, which broke the published-URL gate on bob-cli master. Verified: just docs-check in bob-cli and bob-mac-capture and npm run docs:check in bob-plugins all passed (449 tests each), the sibling gates run against this bob-cli tree. After then merging bob-cli f466f6f7c, re-ran lint, strict build, and URL checks only: all OK. The sibling gates on bob-cli master need this bob-cli change landed. Docs only: no Swift, JS, or Rust changed. The Mac master CI run for the docs push has not been watched. No epic symbols.

## Dependencies

- **Depends on:** [bob-cli-11y.4](bob-cli-11y.4.md) ✓ · ⧖ 2026-12-21
- **Depends on:** [bob-cli-11y.7](bob-cli-11y.7.md) ✓ · ⧖ 2026-12-21

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-11y.8](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-11y.8/README.md) | [bob-cli-11y.8](bob-cli-11y.8.md) | 3 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`9edcd7e`](https://github.com/bobs-org/bob-cli/commit/9edcd7e5e5bd79e7d06f8970afc630461db4ce65) | docs(capture): reconcile the task picker scope contract | [bob-cli-11y.8](bob-cli-11y.8.md) | 2026-12-21 23:39:11 EST |
| bob-mac-capture | [`bob-mac-capture@ddd17ef`](https://github.com/bobs-org/bob-mac-capture/commit/ddd17efbf0d6f3ccd7e610b008cdeb41d1bcfbab) | docs(pickers): match the shipped Open and Closed task scope | [bob-cli-11y.8](bob-cli-11y.8.md) | 2026-12-21 23:39:55 EST |
| bob-plugins | [`bob-plugins@5b6fb99`](https://github.com/bobs-org/bob-plugins/commit/5b6fb996d7e6745b23820d9690f4b3679d13de74) | docs(task-picker): reconcile scope docs and restore page budgets | [bob-cli-11y.8](bob-cli-11y.8.md) | 2026-12-21 23:40:34 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-11y.8][1] | Need the phase scope and design file | 1 |
| read-by | [agent:bob-cli-11y.land][2] | Need the child scope and notes | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-11y.8/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-11y.land.md

<!-- sase:referenced-by:end -->
