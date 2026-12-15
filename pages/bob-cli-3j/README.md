# Bead: bob-cli-3j — Excellent shell completion for bob, plus just install

[Bead Pages](../README.md) / bob-cli-3j

**Status:** ◐ in_progress · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.46` · **Assignee:** `bob-cli-3j.land`
**Created:** 2026-10-02 11:06:15 EDT
**Plan:** [202610/bob\_shell\_completion.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202610/bob_shell_completion.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202610/bob_shell_completion.md][1] | derived from the plan's `bead_id:` frontmatter field |
| related | [bead:bob-cli-5o][2] | same full-suite load flake runs also failed 3j's completion timing tests (3j note #8) |
| related | [bead:bob-cli-b9][3] | In-progress shell-completion epic owns the dynamic completion engine this test exercises |

_Plus 13 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--plans/blob/main/202610/bob_shell_completion.md
[2]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-5o/README.md
[3]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-b9/README.md

<!-- sase:links:end -->

## Description

Pressing TAB after `bob` in zsh (and bash) offers grouped, described, vault-aware completions computed live by the installed bob binary, so completion can never drift from the CLI; `bob completion` installs, inspects, and removes the shell adapter safely and honestly; and `just install` installs bob from source and keeps its shell completion current in one step.

## Notes

[2026-10-02T18:25:47Z · bob-cli-3j.land] LAND AUDIT (bob-cli-3j.land, master 81b45eb): Read all 8 closed phases and their notes, the plan, and the epic commits 71d57da b9a067d eafe65c ba48629 6b272e4 a9fc134 5a60bd8 81b45eb. cargo fmt --check is clean. cargo test is green (1522 lib + 810 cli + the integration binaries). clippy: the only error is the pre-existing pomodoro_name.rs:808 deny; the epic adds 1 warning (needless_option_as_deref, completion/verify.rs:257). No epic-symbol entries. INTEGRATION: the non-epic commits since the epic started are 74f47d4 (inline =x entry), 0791fb6 (task-block order) and f589d07 (=*/=! shorthands). Shell completion inherits 74f47d4 and f589d07 through the shared capture_language completion_field_at: '=x done @', '=*' and '=!' offer nothing, and '=x wired it =#' offers start names. 0791fb6 does not touch completion. The goldens and docs for these cases are planned. REMAINING EPIC WORK, all confirmed against the built binary, a real pty-driven interactive bash, and a sandboxed HOME: (1) body-bearing '<text> @route:' offers existing task IDs that then fail as duplicates, while capture-complete says intent new; (2) bash adapter: '=#' becomes '==#…', an open-quote word loses its text, values with spaces split, attached --opt= !files-in completes nothing; (3) ValueHints are ignored (completion install -t gets free text, completion zsh -o gets *.pdf), positional md-file slots are unreachable, stale capture-complete TEXT hint; (4) lifecycle: probes stall 8 s each under a controlling tty (status -v took 24 s, all timed out) because of process_group without setsid; status -v fails not-installed shells; $SHELL is ignored once any adapter is owned; a not-registered install shows ✓ and exits 0 against the plan; dry run prints 'Completion is live'; probe compinit -D hides stale dumps; unrecorded stamped files get adopted; plus missing plan-required tests. Planned as child epic plan shell_completion_landing_fixes (phases results, lifecycle). DECLINED as non-defects: the context.rs hand walker instead of ignore_errors (behaviour verified by the goldens); the docs transcripts being raw __complete output rather than zpty menus; the 89-line bash adapter versus the 40-70 guideline; engine Candidate having no tag field; vault.rs chmod scope; the ':' task-link group name.

[2026-10-02T18:25:54Z · bob-cli-3j.land] FOLLOW-UP TRIAGE: The only PROPOSED FOLLOW-UP, filed by bob-cli-3j.1/.2/.3/.5/.6/.7/.8, is the clippy deny overly_complex_bool_expr at tests/cli/capture/pomodoro_name.rs:808 ('|| true'). It predates this epic (7d1c8dd, 2026-09-28). /sase_new_task found that in-progress epic bob-cli-28 caused it and owns its closeout; bob-cli-v covers warnings only. Recorded as a DISCOVERED ISSUE corroboration note on bob-cli-28. No new task was created.

[2026-10-02T19:39:31Z · bob-cli-3j.9.land] LANDING BLOCKER after bob-cli-3j.9 (do not close yet): completion::zsh_adapter::default_styles_use_green_headers fails when the runner exports NO_COLOR=1. Reproduced 2026-10-02 on master 712d277: cargo test --test cli completion::zsh_adapter::default_styles_use_green_headers exits failed and the stub prints `format '── %d ──'` with no %B%F{green}. env -u NO_COLOR makes that same test pass. no_color_uses_plain_header passed in the NO_COLOR=1 run. Cause: _bob.zsh sets the plain header when NO_COLOR is set, and run_stubbed inherits the process environment. Neither _bob.zsh nor default_styles_use_green_headers was changed by 8f01f33 or 712d277. Fix: in that test's pre script, unset NO_COLOR before _bob, then re-run the completion cli tests. The rest of the 3j.9 recheck is in the child close note. Eight phases are closed, there are no --epic-symbol entries, and there are no non-epic commits after 81b45eb besides the child epic's own two commits.

[2026-10-03T06:49:08Z · bob-cli-3n.12.9.land] DISCOVERED ISSUE (from bob-cli-3n.12.9 landing; proposed by bob-cli-3n.12.9.2 note #2 and bob-cli-3n.12.9.4 note #2): completion CLI tests flake under parallel cargo test. (a) completion::vault plugins_come_from_the_repo_checkout and task_sections_offer_exact_titles failed once with empty stdout under a parallel just test, passing alone and on rerun. Likely cause: tests/cli/completion/vault.rs complete() runs bob __complete with no BOB_COMPLETE_DEADLINE_MS, so the 150 ms COMPLETE_DEADLINE_MS vault-scan deadline (src/native/completion/mod.rs) expires under load and completion prints nothing by design. (b) completion::bash::bash_readline_inserts_what_bob_returned fails in a full parallel run, passing alone: the zpty READLINE_DRIVER relies on fixed sleep 0.3/0.5/1 delays and the same unset 150 ms deadline. Suggested fix: set a generous BOB_COMPLETE_DEADLINE_MS in the test helpers (keep the one test that pins the deadline), and make the zpty driver wait for output rather than sleep. These tests and the deadline come from this epic (eafe65c, 5a60bd8, 712d277), not from bob-cli-3n.12.9.

[2026-10-03T20:17:18Z · 0vv] DISCOVERED ISSUE: Independent reproduction on 2026-10-03 during just all from a shell with NO_COLOR=1: completion::zsh_adapter::default_styles_use_green_headers failed because the zsh description style was plain -- %d -- without bold green formatting. The unchanged test passes with env -u NO_COLOR cargo test --test cli completion::zsh_adapter::default_styles_use_green_headers -- --exact. This corroborates the same environment-inheritance failure tracked by bob-cli-3j.9 note #3; no separate task filed.

[2026-10-03T22:45:52Z · bob-cli-41.land] DISCOVERED ISSUE: (corroboration from bob-cli-41.land; proposed by bob-cli-41.1 note #1) completion::zsh_adapter::default_styles_use_green_headers still fails when NO_COLOR=1. Phase bob-cli-41.1 saw zstyle -L omit %B%F{green} on a clean base during full cargo test and thought no task bead tracked it. That is the same environment-inheritance failure already recorded on this epic's notes #3 and #5: _bob.zsh emits a plain header when NO_COLOR is set, and run_stubbed inherits the process environment. This land agent's shell has NO_COLOR=1. env -u NO_COLOR passes the unchanged test. The plus-picker commits do not touch the adapter or this test. No new task filed; this epic's landing owns the unset-NO_COLOR test fix.

[2026-10-07T04:31:08Z · bob-cli-4w.land] DISCOVERED ISSUE: (relayed by bob-cli-4w.land) phase bob-cli-4w.9 note #1 saw one 'completion bash readline PTY test' in tests/cli/completion/bash.rs (authored by this epic's 5a60bd8/712d277) fail in a full parallel cargo test run and pass in isolation on an unchanged tree; the exact test name was not recorded. Not reproduced: bob-cli-4w.land's cargo test --test cli on master e3e69df passed 1107/1107. Weak evidence; file a flake bead with the node ID if it recurs.

[2026-10-08T01:31:31Z · bob-cli-5k.land] DISCOVERED ISSUE: (relayed by bob-cli-5k.land from phase bob-cli-5k.5--2 notes #2 and #3) completion CLI tests this epic authored still flake under full-suite load on athena, 2026-10-07. A 21:02 just check run failed the two bash readline PTY tests in tests/cli/completion/bash.rs (bash_readline_* driven by the fixed-sleep zpty READLINE_DRIVER). A later run failed completion::capture_text::wikilinks_return_nothing_quickly instead (tests/cli/completion/capture_text.rs:383, wall-clock assert under 150 ms around a whole bob process spawn; observed 152 ms; authored by 6b272e4 / bob-cli-3j.6) plus a completion::vault task-completion test. The 20:39 run was green. Every implicated test passed isolated, on both the phase tree and a stashed clean base. Same cause as note #4: the unset 150 ms BOB_COMPLETE_DEADLINE_MS, the wall-clock budgets, and the zpty sleeps under load. bob-cli-5k.land's two just check runs on master 74c2afc (load ~76-82) passed 1180/1180 CLI. No separate task filed; this epic owns the fix.

[2026-10-08T01:56:54Z · bob-cli-5k.land] CORROBORATION (bob-cli-5k landing, 2026-10-07, athena): completion::zsh_adapter::real_zsh_first_tab_completes failed once under full just check load (1180 passed, 1 failed; zpty driver failed after FIRST-TAB OK) and passed in isolation (cargo test --test cli ... -- --exact, 4.2s). Same load-timing signature as note #8.

[2026-10-08T02:01:06Z · bob-cli-5k.land] SUPPLEMENT (bob-cli-5k landing, 2nd just check): real_zsh_first_tab_completes failed again under load (1180 passed, 1 failed; zpty driver failed after FIRST-TAB OK) and passed in isolation (4.39s). Same signature as the run-1 corroboration above.

[2026-10-09T15:54:06Z · bob-cli-5s.10.land] DISCOVERED ISSUE: (relayed by bob-cli-5s.10.land; proposed by bob-cli-5s.10.1 note #1) completion CLI tests still flake run-to-run under a full just check. The phase saw bash, readline, protocol, and vault subsets fail with disjoint sets on the clean base and on the bob-cli-5s.10.1 tree, with zero references to ref_library. Same signature as this epic's notes #4, #7, #8, #9, and #10 (unset 150 ms BOB_COMPLETE_DEADLINE_MS, wall-clock budgets, and zpty sleeps). bob-cli-5s.10 did not touch completion. No new task filed; this epic still owns the fix.

[2026-10-17T23:44:45Z · bob-cli-87.13.land] DISCOVERED ISSUE: Triaging bob-cli-87.13.2 PROPOSED FOLLOW-UP #1 for bob-cli-87.13 landing. Both completion::zsh_adapter::real_zsh_first_tab_completes and completion::bash::bash_readline_inserts_what_bob_returned failed under load1=81 in monitor 1p75wv4yv9cr and passed unchanged in other phase monitors and isolated (~21s), per phase note. Source still uses fixed sleeps and inherits completion deadlines. bob-cli-3j.3 and .7 authored these drivers; this corroborates notes #4/#8-#11. Added evidence to existing bob-cli-8q for the bash node; no new task for the zsh node because this active epic already owns it. Snapshot code does not cause either flake.

[2026-10-27T20:01:54Z · bob-cli-d7.land] COORDINATION: bob-cli-d7.3 landed completion load fixes in f00854be. Source review confirms test-only 10000 ms completion deadlines (production default unchanged), bounded zpty/readlin

… and 3761 more characters

## References

- file:explicit:0c4dc059c8790862a0975820

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [bob-cli-3j.1](bob-cli-3j.1.md) | One composed clap command tree for completion | ✓ closed | medium | 2026-10-02 | 1 | 1 |
| [bob-cli-3j.2](bob-cli-3j.2.md) | Hidden \_\_complete endpoint, protocol 1, and static value kinds | ✓ closed | medium | 2026-10-02 | 1 | 1 |
| [bob-cli-3j.3](bob-cli-3j.3.md) | The bob-owned zsh adapter | ✓ closed | medium | 2026-10-02 | 1 | 1 |
| [bob-cli-3j.4](bob-cli-3j.4.md) | bob completion command, adapter lifecycle, and just install | ✓ closed | medium | 2026-10-02 | 1 | 1 |
| [bob-cli-3j.5](bob-cli-3j.5.md) | Vault-aware value kinds with partial-parse context | ✓ closed | medium | 2026-10-02 | 1 | 1 |
| [bob-cli-3j.6](bob-cli-3j.6.md) | Capture markers inside capture TEXT | ✓ closed | medium | 2026-10-02 | 1 | 1 |
| [bob-cli-3j.7](bob-cli-3j.7.md) | bash adapter and bash lifecycle support | ✓ closed | medium | 2026-10-02 | 1 | 1 |
| [bob-cli-3j.8](bob-cli-3j.8.md) | End-to-end polish, performance record, and docs finish | ✓ closed | small | 2026-10-02 | 1 | 1 |

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-3j: Excellent shell completion for bob, plus just install [in_progress]"]
    n1["bob-cli-3j.1: One composed clap command tree for completion [closed]"]
    n2["bob-cli-3j.2: Hidden __complete endpoint, protocol 1, and static value kinds [closed]"]
    n3["bob-cli-3j.3: The bob-owned zsh adapter [closed]"]
    n4["bob-cli-3j.4: bob completion command, adapter lifecycle, and just install [closed]"]
    n5["bob-cli-3j.5: Vault-aware value kinds with partial-parse context [closed]"]
    n6["bob-cli-3j.6: Capture markers inside capture TEXT [closed]"]
    n7["bob-cli-3j.7: bash adapter and bash lifecycle support [closed]"]
    n8["bob-cli-3j.8: End-to-end polish, performance record, and docs finish [closed]"]
    n9["bob-cli-3j.9: Finish shell completion — correct results, bash insertion, and an honest lifecycle [closed]"]
    n10["bob-cli-3j.9.1: Completion results, bash insertion, and capture-grammar integration [closed]"]
    n11["bob-cli-3j.9.2: Honest, fast bob completion lifecycle [closed]"]
    n0 --> n1
    n0 --> n2
    n0 --> n3
    n0 --> n4
    n0 --> n5
    n0 --> n6
    n0 --> n7
    n0 --> n8
    n0 --> n9
    n9 --> n10
    n9 --> n11
    n1 -.-> n2
    n2 -.-> n3
    n2 -.-> n5
    n3 -.-> n4
    n4 -.-> n7
    n5 -.-> n6
    n6 -.-> n7
    n7 -.-> n8
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-3j.1](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-3j.1/README.md) | [bob-cli-3j.1](bob-cli-3j.1.md) | 1 |
| [bbugyi200.apollo.bob-cli-3j.2](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-3j.2/README.md) | [bob-cli-3j.2](bob-cli-3j.2.md) | 1 |
| [bbugyi200.apollo.bob-cli-3j.3](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-3j.3/README.md) | [bob-cli-3j.3](bob-cli-3j.3.md) | 1 |
| [bbugyi200.apollo.bob-cli-3j.4](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-3j.4/README.md) | [bob-cli-3j.4](bob-cli-3j.4.md) | 1 |
| [bbugyi200.apollo.bob-cli-3j.5](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-3j.5/README.md) | [bob-cli-3j.5](bob-cli-3j.5.md) | 1 |
| [bbugyi200.apollo.bob-cli-3j.6](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-3j.6/README.md) | [bob-cli-3j.6](bob-cli-3j.6.md) | 1 |
| [bbugyi200.apollo.bob-cli-3j.7](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-3j.7/README.md) | [bob-cli-3j.7](bob-cli-3j.7.md) | 1 |
| [bbugyi200.apollo.bob-cli-3j.8](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-3j.8/README.md) | [bob-cli-3j.8](bob-cli-3j.8.md) | 1 |
| [bbugyi200.apollo.bob-cli-3j.9.1](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-3j.9.1/README.md) | [bob-cli-3j.9.1](bob-cli-3j.9.1.md) | 1 |
| [bbugyi200.apollo.bob-cli-3j.9.2](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-3j.9.2/README.md) | [bob-cli-3j.9.2](bob-cli-3j.9.2.md) | 1 |
| [bbugyi200.apollo.bob-cli-3j.9.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-3j.9.land/README.md) | [bob-cli-3j.9](bob-cli-3j.9.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`71d57da`](https://github.com/bobs-org/bob-cli/commit/71d57da42a940afaa6c3fe26fb4c59cbe5b82c5c) | feat(completion): land one-tree composed clap command tree for completion | [bob-cli-3j.1](bob-cli-3j.1.md) | 2026-10-02 11:26:18 EDT |
| bob-cli | [`b9a067d`](https://github.com/bobs-org/bob-cli/commit/b9a067da5c8a55ca5e153c6469df06fdc3c0efa2) | feat(completion): add native shell completion engine with protocol and presenter | [bob-cli-3j.2](bob-cli-3j.2.md) | 2026-10-02 11:59:11 EDT |
| bob-cli | [`eafe65c`](https://github.com/bobs-org/bob-cli/commit/eafe65c5ccbbb4e631704068ce20b0b69f276c10) | feat(completion): add vault value completion with context and providers | [bob-cli-3j.5](bob-cli-3j.5.md) | 2026-10-02 12:32:46 EDT |
| bob-cli | [`ba48629`](https://github.com/bobs-org/bob-cli/commit/ba48629f5d2d43d1e3f45c1d4d1ee104c2b0d4ad) | feat(completion): land bob-owned zsh adapter with stubbed-compsys and real-zpty tests | [bob-cli-3j.3](bob-cli-3j.3.md) | 2026-10-02 12:44:08 EDT |
| bob-cli | [`6b272e4`](https://github.com/bobs-org/bob-cli/commit/6b272e4af604242aa2dad2148ff20cf18a455b5b) | feat(completion): complete capture markers inside capture TEXT | [bob-cli-3j.6](bob-cli-3j.6.md) | 2026-10-02 13:09:58 EDT |
| bob-cli | [`a9fc134`](https://github.com/bobs-org/bob-cli/commit/a9fc13454ce9a6bbe0644d3be79385e0a87a9939) | feat(completion): land bob completion command, adapter lifecycle, and just install | [bob-cli-3j.4](bob-cli-3j.4.md) | 2026-10-02 13:23:37 EDT |
| bob-cli | [`5a60bd8`](https://github.com/bobs-org/bob-cli/commit/5a60bd8f7e91c94838166f8823155b22e8deab27) | feat(completion): add bash adapter and bash lifecycle support | [bob-cli-3j.7](bob-cli-3j.7.md) | 2026-10-02 13:51:29 EDT |
| bob-cli | [`81b45eb`](https://github.com/bobs-org/bob-cli/commit/81b45eb9a1a653b9a217625603fb60919abfca7a) | docs(completion): finish live transcripts, performance section; fix subcommand order | [bob-cli-3j.8](bob-cli-3j.8.md) | 2026-10-02 14:02:48 EDT |
| bob-cli | [`8f01f33`](https://github.com/bobs-org/bob-cli/commit/8f01f331c4f81d3f2c0a1866b82f9ed161a377ef) | feat(completion): bounded probes, probe-free status, and lifecycle polish | [bob-cli-3j.9.2](bob-cli-3j.9.2.md) | 2026-10-02 15:16:32 EDT |
| bob-cli | [`712d277`](https://github.com/bobs-org/bob-cli/commit/712d27773fcb4b207887a3b7f332766d2e5f60e8) | feat(completion): body-bearing @route, TEXT hints, ValueHints, positional slots, bash adapter | [bob-cli-3j.9.1](bob-cli-3j.9.1.md) | 2026-10-02 15:25:26 EDT |
| bob-cli--plans | [`bob-cli--plans@2517d71`](https://github.com/bobs-org/bob-cli--plans/commit/2517d712c79cacc372160cb3b8537d0606910c27) | docs(plan): mark shell completion landing fixes done | [bob-cli-3j.9](bob-cli-3j.9.md) | 2026-10-02 15:40:59 EDT |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:0vx][1] | Need to check whether the prior NO_COLOR completion-test report is already owned by an active epic | 2 |
| read-by | [agent:0we--1][2] | Check whether the active completion epic caused this unit-test environment race | 1 |
| read-by | [agent:bob-cli-3j.9.land][3] | Need the parent link, scope, children, and landing notes | 1 |
| read-by | [agent:bob-cli-an.6.6.6.5.6.5.5.6.6.6.6.6.6.6.6.6.land][4] | Batch-18 planning: check ownership status of deferred candidates | 1 |
| read-by | [agent:bob-cli-an.6.6.6.5.6.5.5.6.6.6.6.6.6.6.6.land][5] | Lander: re-check ownership of deferred flakes 8q/b9 for the successor ranking | 1 |
| read-by | [agent:bob-cli-an.6.6.6.5.6.5.5.6.6.6.6.6.6.6.land][6] | Batch-16 ranking: recheck ownership of flakes 8q/b9 | 2 |
| read-by | [agent:bob-cli-an.6.6.6.5.6.5.5.6.6.6.6.6.6.land][7] | Re-check 3j ownership of flakes 8q and b9 | 2 |
| read-by | [agent:bob-cli-an.6.6.6.5.6.5.5.6.6.6.6.6.land][8] | Check for open phases colliding with batch-14 candidates | 1 |
| read-by | [agent:bob-cli-an.6.6.6.5.6.5.5.6.6.6.land][9] | Check plan ownership overlap with batch-12 candidates | 2 |
| read-by | [agent:bob-cli-gb.4.1.1--3][10] | Check whether the active shell completion epic owns the two failing capture theme shell completion tests | 2 |
| read-by | [agent:research.0e.cld][11] | Check whether the active completion epic already owns the kinds-test CI failure bob-cli-4j | 1 |
| read-by | [agent:research.3b.cld][12] | Check whether stale in_progress epics still own open phases that could conflict with candidate beads | 1 |
| read-by | [agent:research.6i.cdx][13] | Check active epic ownership overlap with selected completion and reference-source bug candidates | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.0vx/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.0we.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-3j.9.land/README.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-an.6.6.6.5.6.5.5.6.6.6.6.6.6.6.6.6.land.md
[5]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-an.6.6.6.5.6.5.5.6.6.6.6.6.6.6.6.land.md
[6]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-an.6.6.6.5.6.5.5.6.6.6.6.6.6.6.land.md
[7]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-an.6.6.6.5.6.5.5.6.6.6.6.6.6.land.md
[8]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-an.6.6.6.5.6.5.5.6.6.6.6.6.land.md
[9]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-an.6.6.6.5.6.5.5.6.6.6.land.md
[10]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-gb.4.1.1.md
[11]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.0e.cld/README.md
[12]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.3b.cld/README.md
[13]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.6i.cdx/README.md

<!-- sase:referenced-by:end -->
