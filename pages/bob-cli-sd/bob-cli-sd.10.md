# Bead: bob-cli-sd.10 — Enable moving labels in chezmoi and verify end to end

[Bead Pages](../README.md) / [bob-cli-sd](README.md) / bob-cli-sd.10

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.1ic](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.1ic.md) · **Assignee:** `bob-cli-sd.10` · **Size:** small
**Created:** 2026-11-30 13:04:36 EST · **Closed:** 2026-12-02 06:32:06 EST
**Plan:** [202611/closing\_labels\_move\_dependents.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202611/closing_labels_move_dependents.md)

## Description

enable: after every surface ships, switch superseded by, implemented by, verified by (and duplicate of when accepted) to dependents: move in chezmoi, apply it, verify each surface on a scratch vault, and land accepted memory changes.

## Notes

[2026-12-02T02:37:44Z · bob-cli-sd.10] Enable gate blocked: installed bob 0.6.0 on athena (tagged 2026-11-22, 328 commits behind HEAD) parses dependents:move config (relations list reports moves_dependents) but has no `bob task relate` subcommand, so the flip must wait for the daily release train to ship sd.5+sd.6. Deployed Obsidian plugins already carry the feature (nav taskRelate delegation, ledger taskRelate API, MOVED chips in nav/ledger/cycler; deployed builds match or supersede source master). Mac unreachable over tailnet SSH (timed out), skipped per plan. Workspace-binary verification on scratch-vault harnesses passes: capture relations_dependents 32/32, task_relate 21/21, relations incl. ⛓ cue 90/90. Glossary triplication reconciled to two sentences under memory_glossary_task_relation=yes. DO NOT flip chezmoi until `bob task relate --help` exits 0 on the installed bob; then convert superseded by/implemented by/verified by/duplicate of to dependents:move, run chezmoi update -a --force, and verify each surface on a scratch vault.

[2026-12-02T11:31:49Z · bob-cli-sd.10] PROPOSED FOLLOW-UP: Moving-close dependent rewrite stamps synthesized note__block ids instead of the target's existing [id::] — src/native/dependent_moves/rewrite.rs:155 (and the twin at policy.rs:1829) rebuild a moved dependent's [dependsOn::] from task_dependencies::dependency_id(path, block), while stamp_target_dependency_id keeps T's existing id. Repro (installed bob, scratch vault): T `- [ ] #task GraphQL API [id:: graphql] ^graphql`, S `[id:: rest] ^rest` with BLOCKS → D `[dependsOn:: rest]`; `bob capture '@work+rest ~work:graphql|"superseded by"'` writes D `[dependsOn:: work__graphql]`, so the next `bob task reconcile --dry-run` plans 1 dependency_projection_update and warns dependency_field_ids_dropped (violates MD4 "rebuild [dependsOn::]" per R1 and the reconcile-no-op invariant). Canonical note__id targets (523 of 524 sampled live ids) are unaffected; fix by resolving each kept target's actual [id::] and add a bare-id vector.

[2026-12-02T11:32:06Z · bob-cli-sd.10] Enable gate now passes: installed bob on athena (local-install 2026-12-02 05:59) and mac (06:19) both exit 0 on `bob task relate --help` and report moves_dependents for a scratch long-form label; deployed nav 2.113.0 / ledger 1.184.0 / cycler carry taskRelate delegation, update-bob copy, and MOVED chips. Flipped chezmoi home/dot_config/bob/config.yml: duplicate of, superseded by (cancel) and implemented by, verified by (complete) are now `{label, dependents: move}` with a 3-line comment; applied the file on athena via targeted chezmoi apply (live `bob relations list` shows ⛓ moves dependents on all 4, warnings []). Scratch vaults (never ~/bob), live config, installed bob — athena: capture --dry-run writes nothing then commit moves D to T and writes 🧱 MOVED on cancelled S with no [unblocked::]; `bob task relate` dry/live (one scoped commit) identical; same for implemented by / verified by / duplicate of; `bob task reconcile --dry-run` plans zero changes after each; relations list shows 4 move. Mac: same capture dry/commit, relate, reconcile "already in sync, no changes", relations list 4 move. Moving vs free label leaves S task-line bytes identical (invariant 6). Glossary task-relation change landed earlier (e8349148); no decisions record per decision. Updated docs/task-relations.md §23/CL2/CP2 status lines from contract-only to implemented + enabled; just docs-check passes. One follow-up noted (bare-id targets get synthesized dependsOn ids).

## Dependencies

- **Depends on:** [bob-cli-sd.5](bob-cli-sd.5.md) ✓ · ⧖ 2026-11-30
- **Depends on:** [bob-cli-sd.6](bob-cli-sd.6.md) ✓ · ⧖ 2026-11-30
- **Depends on:** [bob-cli-sd.7](bob-cli-sd.7.md) ✓ · ⧖ 2026-11-30
- **Depends on:** [bob-cli-sd.8](bob-cli-sd.8.md) ✓ · ⧖ 2026-11-30
- **Depends on:** [bob-cli-sd.9](bob-cli-sd.9.md) ✓ · ⧖ 2026-11-30

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-sd.10](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-sd.10/README.md) | [bob-cli-sd.10](bob-cli-sd.10.md) | 3 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`e834914`](https://github.com/bobs-org/bob-cli/commit/e83491481cfb38bdb31e4080821525305f86b6d0) | docs(glossary): reconcile dependents-move paragraphs into one statement | [bob-cli-sd.10](bob-cli-sd.10.md) | 2026-12-01 21:38:50 EST |
| bob-cli | [`6dc6c9f`](https://github.com/bobs-org/bob-cli/commit/6dc6c9f375b09f9ddbe7d4ddc1d8bd4039c32f28) | docs(task-relations): mark moving dependents implemented and enabled | [bob-cli-sd.10](bob-cli-sd.10.md) | 2026-12-02 06:33:38 EST |
| chezmoi | [`chezmoi@87c70e6`](https://github.com/bbugyi200/dotfiles/commit/87c70e6fcd0cad5a681e64311b8ec03f65f7e7a2) | feat(bob): move dependents on closing relation labels | [bob-cli-sd.10](bob-cli-sd.10.md) | 2026-12-02 06:34:31 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-sd.10][1] | Need the phase scope and design file | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-sd.10.md

<!-- sase:referenced-by:end -->
