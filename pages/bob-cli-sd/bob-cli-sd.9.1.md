# Bead: bob-cli-sd.9.1 — Delegate Obsidian moving relation closes to bob

[Bead Pages](../README.md) / [bob-cli-sd.9](bob-cli-sd.9.md) / bob-cli-sd.9.1

**Status:** ✓ closed · **Resolution:** done · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-sd.9](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-sd.9.md) · **Assignee:** `bob-cli-sd.9.1.land`
**Created:** 2026-12-01 16:41:14 EST · **Closed:** 2026-12-01 21:27:36 EST
**Plan:** [202612/obsidian\_moving\_relations.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/obsidian_moving_relations.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202612/obsidian_moving_relations.md][1] | derived from the plan's `bead_id:` frontmatter field |

_Plus 3 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--plans/blob/main/202612/obsidian_moving_relations.md

<!-- sase:links:end -->

## Description

Complete bob-cli-sd.9 with matching configuration, truthful consequences, guarded task-relate delegation, Undo, and review-walk behavior.

## Notes

[2026-12-01T23:24:16Z · bob-cli-sq.land] DISCOVERED ISSUE (from bob-cli-sq landing, 2026-12-01): just check is red on bob-cli origin/master 5b458653 at its first step, cargo fmt --all -- --check, in tests/cli/task_relate.rs (~lines 1080, 1114, 1138: a digest.chars().all(...) chain and two run_relate arg arrays rustfmt wants on one line). The file was last touched by 7a8834c7 'feat(tasks): emit planned_paths and write_images on task relate JSON' (SASE_BEAD bob-cli-sd.9.1.2). Fix: run cargo fmt on that file. Until then every agent's just check stops before clippy and tests.

[2026-12-02T01:22:38Z · bob-cli-sd.9.1.land] LAND AUDIT / FOLLOW-UP TRIAGE (2026-12-01): Read the epic and all four child beads and every note. The only PROPOSED FOLLOW-UP is bob-cli-sd.9.1.4 note #1: rustfmt failures in tests/cli/task_relate.rs introduced by phase .2 commit 7a8834c7, also recorded in this epic note #1. Reproduced with cargo fmt and just check on bob-cli 253ea959; check stops at formatting before lint/tests. Declined a separate task because this is unfinished epic work, not an unrelated base defect; include it in the remaining-work tale. No other non-epic proposal or new unrelated defect found, so no new task or duplicate corroboration is warranted. All four phases are closed and epic-symbols currently reports no entries. Parent is phase bob-cli-sd.9; successful closeout must close that phase normally and leave outer bob-cli-sd open.

[2026-12-02T01:23:48Z · bob-cli-sd.9.1.land] LAND AUDIT BLOCKERS (bob-cli 253ea959; bob-plugins 98c03eb4): Read actual .1-.4 implementations and commits (plugins 0c6e0935, 572e8336, 05cb6f08, 98c03eb4; CLI 7a8834c7, 253ea959). Policy parsing, four-list overlap, additive schema-1 images, mixin installation, and disk-based merge postimages are present. Reviewed intervening CLI clip/type/anatomy/schedule-log changes and plugin editor-facts/incremental-renderer/profiling/REOPEN-Gmail changes; both checkouts match fetched origin/master. No competing move planner or required consumer migration found; retain these changes in the repair. Existing focused config/bridge/merge/move suites pass 89/89, but direct probes of landed exports reproduce: (1) an armed two-mover preview then a changed one-mover report matching the estimate returns false,true and applies without fresh confirmation; (2) retained authoritative zero plus a zero estimate falls to legacy JS; (3) clearing confirmation while preview awaits still applies, and resets busy; (4) separate disk text/binary reads can pair old restore text with an intervening edit hash, and Undo accepts that wrong preimage; (5) an applied no-op with empty close/applied rows still creates Undo and settles the walk; (6) ledger decoder accepts ../outside.md in planned_paths/write_images. Source-contract fixture also proves (7) normal Rust successor offers are ignored: Rust emits relation_completes[].task_complete.unblocked/relation_successors/keep_moving with offer objects, while pull_in.groups holds metadata (rows is req-only); 428c only reads pull_in.groups[].rows or nonexistent pull_in.offers. One reported offer yielded zero parsed offers/picker calls and apply -p none. Existing complete tests invent a different report shape. These are epic-caused acceptance gaps, not follow-up tasks. A medium remaining-work tale will repair, add regression coverage plus a fresh-built real CLI bridge fixture, verify/deploy, and close this epic and only parent phase bob-cli-sd.9. Installed bob currently rejects task relate (outer enable phase owns host readiness); do not flip config here.

[2026-12-02T02:27:36Z · bob-cli-sd.9.1.land] LANDING COMPLETE (2026-12-01): All four children remain closed. Repaired the land-audit gaps without reimplementing policy/bridge/preview/commit.

Successor offers now come from relation_completes[].task_complete.{unblocked,relation_successors,keep_moving,note_pull} plus body.note_pull.successors, sorted by offer.n. pull_in.groups is copy/metadata only; group.rows are never treated as successor offers.

Confirmation is keyed by source/target/label/effect/named outcomes/offers nonce. In-flight txn {id,generation} is independent of visual confirm and of relationMoveBusy. clearRelationMoveConfirmation drops pending picks/jump and bumps generation without releasing busy. Delegated path is kept even for a retained authoritative zero. Success, Undo, and walk settle run only when relationMoveHasAppliedClose.

Undo images come from one readBinary UTF-8 roundtrip per path; the whole Undo is withheld on miss, mismatch, or unreadable bytes; created-file Undo is only when before.missing. Ledger rejects non-vault-relative planned_paths/write_images.

Rustfmt leftover in tests/cli/task_relate.rs (phase .2 / 9.1.4 proposed follow-up / epic note #1) is formatted. No separate task.

Gates: cargo fmt --all -- --check and clippy pass. just check still reports 10 lib + 2 CLI pomodoro_name_not_configured failures on origin/master after e440758a type completion (plan_budget.rs / task_toggle.rs fixtures vs host types). Corroborated on in-progress bob-cli-su rather than filing a new ci task. task_relate.rs is not among those failures.

Plugin focused suites 104 pass / 1 skip without BOB_BIN; with checkout bob, real-bob 16/16 (cancel, complete-move, recovered none/subset picks, images, reconcile). npm test, npm run validate (12/12), and BOB_CLI_DIR docs:check pass. Fragments stay under 1000 lines (428c 760, 429b 792, 429c 337, 174b 401).

Plugin origin fast-forwarded 98c03eb4..ecefecbd (warm-candidate/freshness/editor-facts). Protected deploy from the opened plugin checkout: bob plugins sync --repo --no-pull, no -F; 4 copied (ledger 1.184.0 + nav 2.113.0 manifests and main.js), 30 unchanged; backups 20261201-212400.

justfile has no symvision recipe. epic-symbols bob-cli-sd.9.1: none.

No memory, chezmoi, Cargo version, or CHANGELOG edits. Installed /home/bryan/.cargo/bin/bob still rejects task relate; enablement remains bob-cli-sd.10. Containing epic bob-cli-sd and plan 202611/closing_labels_move_dependents.md left open.

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-sd.9.1.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-sd.9.1.land.md) | [bob-cli-sd.9.1](bob-cli-sd.9.1.md) | 2 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-plugins | [`bob-plugins@e02ab2a`](https://github.com/bobs-org/bob-plugins/commit/e02ab2a0f47644840a63a3e4d47c27ed576660ef) | fix(nav): repair moving-relation offers, confirmation, and Undo | [bob-cli-sd.9.1](bob-cli-sd.9.1.md) | 2026-12-01 21:31:05 EST |
| bob-cli--plans | [`bob-cli--plans@9d563c9`](https://github.com/bobs-org/bob-cli--plans/commit/9d563c9085699540205988c6251f7c9fd6a2ac10) | docs(plans): mark the Obsidian moving relations epic done | [bob-cli-sd.9.1](bob-cli-sd.9.1.md) | 2026-12-01 21:31:55 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-sd.9.1.1][1] | Need parent epic scope for policy phase | 1 |
| read-by | [agent:bob-cli-sd.9.1.2][2] | Need DECISIONS field from parent epic | 2 |
| read-by | [agent:bob-cli-sd.9.1.4][3] | Need DECISIONS field from parent epic | 2 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-sd.9.1.1/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-sd.9.1.2/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-sd.9.1.4/README.md

<!-- sase:referenced-by:end -->
