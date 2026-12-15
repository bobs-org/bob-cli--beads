# Bead: bob-cli-tv — Gap Notes follow their stretch

[Bead Pages](../README.md) / bob-cli-tv

**Status:** ✓ closed · **Resolution:** done · **Type:** ▸ plan · **Tier:** epic · **↺ Reopened:** ↺1
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.1jn](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.1jn.md) · **Assignee:** `bob-cli-tv.land`
**Created:** 2026-12-03 13:35:05 EST · **Closed:** 2026-12-03 17:33:25 EST
**Plan:** [202612/gap\_notes\_follow\_their\_stretch.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/gap_notes_follow_their_stretch.md)

## Previously Closed

> ↺ Closed 2026-12-03T21:50:38Z · done
>
> (none)
>
> Reopened 2026-12-03T21:53:22Z by an epic work preclaim

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202612/gap_notes_follow_their_stretch.md][1] | derived from the plan's `bead_id:` frontmatter field |

_Plus 2 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--plans/blob/main/202612/gap_notes_follow_their_stretch.md

<!-- sase:links:end -->

## Description

A Gap Note's time always reads where its stretch starts. When x= or any Bob write records part of a noted gap, the note moves to the rest of its stretch. bob gaps check reports every note that is off its gap, and bob task reconcile (the bob tick tasks step) corrects the ones the ledger proves.

## Notes

[2026-12-03T20:48:44Z · bob-cli-tv.land] FOLLOW-UP TRIAGE: Reviewed both notes on each of tv.1, tv.2, tv.3, including every PROPOSED FOLLOW-UP (#1 on each). Used sase_new_task, searched CI tasks across all statuses, swept last-week CI tasks, and inspected all 20 active epic scopes. The three collapsible_if failures in pomodoro_close.rs:368/385 and clip_placement.rs:489 duplicate bob-cli-tf; added one corroboration with all proposing beads and current git-blame evidence (07aef50cf, closed bob-cli-sr). No causally responsible active epic and no new task. Declined tv.2’s needless_borrow proposal as already resolved by tv.3 commit 00dae03b3, which removes the extra borrow in follow.rs; that lint was epic-caused, not unrelated baseline work. The correctness and performance gaps found in this landing remain tv work and will be covered by the remaining-work tale.

[2026-12-03T20:52:16Z · bob-cli-tv.land] LAND AUDIT: Read the epic, all six notes on tv.1/tv.2/tv.3, approved plan, governing decisions, epic commits dad913291/00dae03b3/19fa60964, and actual follow/writer/capture/CLI/reconcile/tick code and tests. Memory decisions were implemented as approved. Source audit finds remaining epic work: ledger_proven checks only exact destination pins, allowing repair to steal a gap already owned by a later first pin; exact floor uses pre-write end and can move into a newly split two-minute gap; move_pin rebuilds from trimmed text and forces final newline instead of preserving authored bytes; apply_moves unconditionally recomputes DaySpan, contrary to promised reuse; phase-1 benchmarks used the same binary twice and do not validate lane cost; check fixes can target an unwritable duplicate-section row or omit the inspected -b vault. These are source-proven findings, not fresh runtime reproductions. Fetched origin/master equals 834b97481. Reviewed all post-start commits: PDF callouts/album creation and record restamps are separate; the latest start-now writer/projection change remains upstream of apply_follow, so follow sees final staged timing. No further drift or integration conflict found. Follow-up dispositions are in the preceding triage note. epic-symbols is empty; justfile has no symvision recipe; no parent_bead. Remaining-work medium tale sase_plan_gap_note_follow_finish.md passed validation and requires the coder to finish this epic closeout itself before finalization. No Rust source changed and no fresh just check or check-full run in this audit.

[2026-12-03T21:50:38Z · bob-cli-tv.land] Finish Gap Note following and close bob-cli-tv.

Audited phases/notes/commits: phases tv.1, tv.2, tv.3 all CLOSED; phase follow-up notes triaged (tv.1/tv.2/tv.3 #1 duplicate bob-cli-tf, tv.2 needless_borrow declined as fixed by 00dae03b3); land audit notes #1 (triage) and #2 (audit) on bob-cli-tv; epic commits dad913291, 00dae03b3, 19fa60964 plus audited tree 834b97481; rechecked post-audit HEAD 369985d59 (test-only records tidy, no Gap Note caller).

Repairs: ledger repair rejects any destination gap with attached notes anywhere inside (later first pin owning head, live-tail notes) and any taken destination pin; write basis bounds the owned slice by next session, next attached pin, and pre-write stretch end, requires 5 minutes of that post-write slice, exempts only a continuing original live-edge stretch into the actual post-write live tail, never skips short gaps or moves past old stretch; write wins on duplicate destinations; move_pin replaces only the bold token preserving suffix/children/CRLF/final-newline; apply_moves reuses the caller day (no new compute, early return on empty), plus thread-local compute counter guard; check fixes verify first-section unique writable rows, omit fix with line-specific hand-edit guidance for duplicates/later sections, include -b vault with shell quoting and date qualification; removed phase-only allows, deleted _date, CoveredNote comment updated, test-only mods gated.

Regression results: lib gap_notes 53 pass; follow/move vectors 20 follow + 10 move pass (5 new follow, 3 new move); capture gap_note 18 pass; gaps check 11 pass (4 new); task-reconcile gap_notes 4 pass (1 new mid-gap); tick 40 pass; start-now 5 CLI + 8 lib pass; capture spent warning preserved.

Benchmark (athena Linux, debug profile, same toolchain; NOT Mac acceptance): baseline d127f550a (dad913291^, worktree /tmp/bob-baseline-worktree, target /tmp/bob-baseline-target, /tmp/bob-baseline) vs repaired (working tree, cache target, /tmp/bob-repaired); pre-repair HEAD 369985d59 (/tmp/bob-prerepair) vs repaired. Command: BOB_DIR=~/bob scripts/dev/bench_capture -b <a> -b <b> -o dry-run-plain,dry-run-routed,dry-run-typed,dry-run-start,dry-run-link -r 5 -w 1 -j. Epic delta medians: plain 40.3->42.4 (+5.2%), typed 78.1->81.7 (+4.6%), start 97.0->104.9 (+8.1%), link 137.6->142.0 (+3.2%), routed 56.4->61.2 (+8.5%). Repair delta medians: plain 42.7->43.5 (+1.9%), typed 82.2->84.4 (+2.7%), start 100.4->101.4 (+1.0%), link 147.2->140.0 (-4.9%), routed 61.6->61.7 (+0.2%). Noted-gap dry-run (temp vault, capture -b <vault> --dry-run --format json -- x=READ3~1155, 5 runs +1 warmup): 41.2/43.4 -> 39.6/40.6 (-3.9%). All <20%, no budget miss, no fix.

Drift: 369985d59 is test-only; capture still calls apply_follow after the complete batch so -g/offer see the followed ledger; ordering and metric invariance kept; no new Gap Note caller.

Gates: cargo fmt clean after cargo fmt --all; clippy project gate stops on the 3 pre-existing collapsible_if errors (pomodoro_close.rs:368,385, clip_placement.rs:489) tracked by bob-cli-tf, identical on clean base, no new defects, relevant tests run independently; just docs-check 450 passed; just check not run to completion due to baseline gate (attributed); just check-full never run; sase bead epic-symbols empty; just symvision has no recipe.

Follow-ups: triage complete, no new beads; three collapsible_if duplicate bob-cli-tf with +1 corroboration; needless_borrow declined; no causally responsible active epic.

[2026-12-03T21:53:22Z · bob-cli-tv.land] STITCH FAILED: host finalization failed (stitch_failed) for run 20261203155334 (bob-cli-tv.land); reopening this run's still-current done closes.
Repositories without landing proof: plans (/home/bryan/.local/state/sase/workspaces/bobs-org/bob-cli/bob-cli_10/sase/repos/plans; commit 7fbba09821ac is unpushed).
Repositories landed or discharged: main (commit 1df9faa94db9).
Preserved commit-message paths: /home/bryan/.local/state/sase/workspaces/bobs-org/bob-cli/bob-cli_10/.sase/finalizers/commit-message-2363742-1796334742497663871.txt; /home/bryan/.local/state/sase/workspaces/bobs-org/bob-cli/bob-cli_10/sase/repos/plans/.sase/finalizers/commit-message-2363742-1796334781473552657.txt.
Failure evidence: finalizer 'commit' exhausted 2 mutating attempt(s).
Evidence locations: /home/bryan/.sase/projects/gh_bobs-org__bob-cli/artifacts/ace-run/202612/03/20261203155334.
Bead: bob-cli-tv
Close event: bob-cli-tv:000030:issue_closed:bob-cli-tv:decd2fa34a1f8a5acef07620804593f04b076623a7126361a3302b73ee3530c5

[2026-12-03T22:33:25Z · bob-cli-tv.land] Second land pass (prior close reopened after a plans-repo stitch failure; main commit 1df9faa94 had landed). Verified: epic + 4 epic notes, all 6 phase notes on tv.1/tv.2/tv.3 (three PROPOSED FOLLOW-UPs), approved plan + tale gap_note_follow_finish.md, governing decisions, epic commits dad913291/00dae03b3/19fa60964/1df9faa94 and the actual follow/write/cli/capture/reconcile source. Tale repairs confirmed in source: ownership-aware ledger repair, post-write slice floor with live-tail-only exemption, write-wins destination dedupe, byte-preserving move_pin, caller-day reuse with compute-counter guard, exact-row check fixes with quoted -b vault.

Remaining epic work found and finished here: (1) capture moved[].line went stale when -g sorted a row above the moved note (red: both receipts reported line 7, moved row on line 8); capture now re-resolves move lines from the final staged file, with a CLI assertion and a docs sentence. (2) Two epic-caused lib failures, masked because clippy stopped just check before tests in every earlier phase/land run: catalog public_leaves (gaps check unregistered) -> new gaps-check reads/Report row modeled on gaps-list (counts 116->117); completion every_value_arg (gaps note --move-to) -> FreeText kind like --at. (3) Cleanup: removed leftover let _ suppressions/unused params in follow.rs (plan_with_joins policy, ledger_proven session_start, cover_line day, policy_past), made COMPUTE_CALLS cfg(test).

Drift: no commits after 6d5b2c49d; 48400385c (clippy fixes) and 6d5b2c49d (host-catalog guarded removals) have no Gap Note caller; capture still follows before -g. Included the behavior-identical fix for tz.3's redundant_closure at host_catalog/txn.rs:945 that stopped just check and master lint (noted on bob-cli-tz).

Gates: just check fmt + clippy pass; tests 14454 passed, 6 failed -> catalog document_shape (second count assert) fixed and catalog/completion/gap_notes/day_span/capture lib tests rerun green (151); remaining 5 failures are non-epic note_snapshot goldens (below). just docs-check 450 passed. just check-full not run. epic-symbols empty; no symvision recipe in justfile.

Follow-ups: tv.1/tv.2/tv.3 collapsible_if proposals duplicated bob-cli-tf (prior +1), now cleared by 48400385c (evidence noted on bob-cli-tf); tv.2 needless_borrow declined (fixed by 00dae03b3). Non-epic failures: meet_route x17 CI-only pandoc -> +1 bob-cli-sy; serializer contract + pandoc_maps escaping and album index_by_subgroups -> DISCOVERED ISSUE on active epic bob-cli-ts (ts.1/ts.4); syntax_coverage + projects_catalog callout goldens stale since 617149f80 (closed bob-cli-tt.2) -> new task bob-cli-u0 (ci, small). No parent_bead.

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [bob-cli-tv.1](bob-cli-tv.1.md) | Follow engine, pin mover, vectors, capture, contract docs, and memory | ✓ closed | medium | 2026-12-03 | 1 | 1 |
| [bob-cli-tv.2](bob-cli-tv.2.md) | bob gaps check, bob gaps note -m, and list hints | ✓ closed | medium | 2026-12-03 | 1 | 1 |
| [bob-cli-tv.3](bob-cli-tv.3.md) | Reconcile follows and repairs today's Gap Notes | ✓ closed | medium | 2026-12-03 | 1 | 1 |

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-tv: Gap Notes follow their stretch [closed]"]
    n1["bob-cli-tv.1: Follow engine, pin mover, vectors, capture, contract docs, and memory [closed]"]
    n2["bob-cli-tv.2: bob gaps check, bob gaps note -m, and list hints [closed]"]
    n3["bob-cli-tv.3: Reconcile follows and repairs today's Gap Notes [closed]"]
    n0 --> n1
    n0 --> n2
    n0 --> n3
    n1 -.-> n2
    n1 -.-> n3
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-tv.1](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-tv.1/README.md) | [bob-cli-tv.1](bob-cli-tv.1.md) | 1 |
| [bbugyi200.athena.bob-cli-tv.2](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-tv.2/README.md) | [bob-cli-tv.2](bob-cli-tv.2.md) | 1 |
| [bbugyi200.athena.bob-cli-tv.3](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-tv.3/README.md) | [bob-cli-tv.3](bob-cli-tv.3.md) | 1 |
| [bbugyi200.athena.bob-cli-tv.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-tv.land/README.md) | [bob-cli-tv](README.md) | 3 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`dad9132`](https://github.com/bobs-org/bob-cli/commit/dad9132916866c1991a032d7d24fd76db890b7cd) | feat(gap-notes): Gap Notes follow their stretch (follow-core) | [bob-cli-tv.1](bob-cli-tv.1.md) | 2026-12-03 14:51:11 EST |
| bob-cli | [`00dae03`](https://github.com/bobs-org/bob-cli/commit/00dae03b32ed2131b79a73409466a6b0bb00828b) | feat(task-reconcile): follow and repair Gap Notes | [bob-cli-tv.3](bob-cli-tv.3.md) | 2026-12-03 15:30:32 EST |
| bob-cli | [`19fa609`](https://github.com/bobs-org/bob-cli/commit/19fa60964e03d716818c6d8174dff3fe9073713e) | feat(gaps): add range diagnostics and note moves | [bob-cli-tv.2](bob-cli-tv.2.md) | 2026-12-03 15:42:21 EST |
| bob-cli | [`1df9faa`](https://github.com/bobs-org/bob-cli/commit/1df9faa94db9ca940ece687e4946df225c5a3d1f) | feat(gaps): finish Gap Note following and close bob-cli-tv | [bob-cli-tv](README.md) | 2026-12-03 16:52:31 EST |
| bob-cli | [`5249f18`](https://github.com/bobs-org/bob-cli/commit/5249f187ce44398cff0a787c2ac0d41c0f97e8b0) | fix(gaps): land Gap Note following with exact -g move lines and catalog wiring | [bob-cli-tv](README.md) | 2026-12-03 17:39:16 EST |
| bob-cli--plans | [`bob-cli--plans@7e8a9db`](https://github.com/bobs-org/bob-cli--plans/commit/7e8a9dbbe53b1dc887cb5df68e0c7a93ed5de394) | docs(plans): mark gap\_notes\_follow\_their\_stretch and gap\_note\_follow\_finish done after bob-cli-tv close | [bob-cli-tv](README.md) | 2026-12-03 17:39:43 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-tv.1][1] | epic context | 1 |
| read-by | [agent:bob-cli-tv.land][2] | Need the parent link | 2 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-tv.1/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-tv.land/README.md

<!-- sase:referenced-by:end -->
