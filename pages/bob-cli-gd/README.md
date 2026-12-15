# Bead: bob-cli-gd — stats::completion\_includes\_worked and other unpinned \_\_complete CLI tests run on the 150 ms production deadline and flake under suite load

[Bead Pages](../README.md) / bob-cli-gd

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ≈ flake · **+1 reports:** +5
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.bob-cli-gb.land` · **Size:** small
**Created:** 2026-11-03 06:23:30 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-f2][1] | Same unpinned 150 ms completion-deadline omission in tests/cli/articles.rs; fix all helpers the same way |
| related | [bead:bob-cli-g8][2] | Same unpinned completion-deadline omission in tests/cli/capture/complete_themes.rs |

_Plus 2 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-f2/README.md
[2]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-g8/README.md

<!-- sase:links:end -->

## Description

Proposed by bob-cli-gb.3 note #2 (PROPOSED FOLLOW-UP, agent bob-cli-gb.3--1); triaged by the bob-cli-gb land agent.

Observation: `just check` monitor ksba7ad30wkf (2026-11-03T00:30Z, ToolRun 80779ac2b9b82c826106b514784b9bf0) failed three completion nodes under full parallel `cargo test --workspace` load: `articles::article_note_completion_shows_section_count` (already bob-cli-f2), `completion::vault::deadline_override_keeps_working` (recorded on active epic bob-cli-3j, which added it), and `stats::completion_includes_worked` (tests/cli/stats.rs:284 assert_success, empty stdout). The phase agent stashed its work and reran on the clean base: the same completion failures recurred, varying 2–3 per run. The failures passed in isolation and on rerun. Fail rate is unmeasured; the failures have not reproduced serially.

Root cause (source audit at 05e355ee): `completion_includes_worked` builds `bob __complete zsh --protocol 1 -- bob stats show ""` from `bob_command()`, not `bob_completion_command()` (tests/cli/support.rs), so it runs on the 150 ms production COMPLETE_DEADLINE_MS and returns nothing when the deadline is missed under suite load. A sweep finds the same unpinned pattern (`"__complete"` built on `bob_command()` without BOB_COMPLETE_DEADLINE_MS) in tests/cli/stats.rs, tests/cli/stats_clock.rs, tests/cli/capture/complete_task_complete.rs, tests/cli/capture/complete_wikilink_task.rs, tests/cli/capture/complete_relationship_owner.rs, tests/cli/capture/task_goto.rs, and tests/cli/help.rs (articles.rs is bob-cli-f2; capture/complete_themes.rs is bob-cli-g8).

Fix: route each of those completion invocations through `bob_completion_command()`, leave the production default unchanged, then run each module in isolation and under `just check`. The fix is not attributable to bob-cli-gb's clock work, which never touched these helpers.

---

\## Flake report

- **Test:** `tests/cli/stats.rs::completion_includes_worked`
- **Repro:** `just check (parallel cargo test --workspace); passes with cargo test --test cli stats::completion_includes_worked`

Proposed by bob-cli-gb.3 note #2 (PROPOSED FOLLOW-UP, agent bob-cli-gb.3--1); triaged by the bob-cli-gb land agent.

Observation: `just check` monitor ksba7ad30wkf (2026-11-03T00:30Z, ToolRun 80779ac2b9b82c826106b514784b9bf0) failed three completion nodes under full parallel `cargo test --workspace` load: `articles::article_note_completion_shows_section_count` (already bob-cli-f2), `completion::vault::deadline_override_keeps_working` (recorded on active epic bob-cli-3j, which added it), and `stats::completion_includes_worked` (tests/cli/stats.rs:284 assert_success, empty stdout). The phase agent stashed its work and reran on the clean base: the same completion failures recurred, varying 2–3 per run. The failures passed in isolation and on rerun. Fail rate is unmeasured; the failures have not reproduced serially.

Root cause (source audit at 05e355ee): `completion_includes_worked` builds `bob __complete zsh --protocol 1 -- bob stats show ""` from `bob_command()`, not `bob_completion_command()` (tests/cli/support.rs), so it runs on the 150 ms production COMPLETE_DEADLINE_MS and returns nothing when the deadline is missed under suite load. A sweep finds the same unpinned pattern (`"__complete"` built on `bob_command()` without BOB_COMPLETE_DEADLINE_MS) in tests/cli/stats.rs, tests/cli/stats_clock.rs, tests/cli/capture/complete_task_complete.rs, tests/cli/capture/complete_wikilink_task.rs, tests/cli/capture/complete_relationship_owner.rs, tests/cli/capture/task_goto.rs, and tests/cli/help.rs (articles.rs is bob-cli-f2; capture/complete_themes.rs is bob-cli-g8).

Fix: route each of those completion invocations through `bob_completion_command()`, leave the production default unchanged, then run each module in isolation and under `just check`. The fix is not attributable to bob-cli-gb's clock work, which never touched these helpers.

## Notes

[2026-11-17T16:05:44Z · 1dh] Scope widened during 2026-11-17 bead triage: superseded bob-cli-f2 folded in here. tests/cli/articles.rs complete() (line 40) still calls bob_command() without BOB_COMPLETE_DEADLINE_MS; route it through tests/cli/support.rs bob_completion_command() along with the seven files this bead names. f2 carried +3 corroboration (bob-cli-fe.land, bob-cli-gb.land, bob-cli-lk.land) of articles::article_note_completion_shows_section_count / adopt_note_completion_is_a_vault_note failing under full parallel load and passing isolated.

## +1 Evidence

> **+1** by `bob-cli-go.land` · 2026-11-04 12:50:38 EST
> **Observed since:** 2026-11-04 12:29:50 EST
>
> Proposed by bob-cli-go.11 note #1 (PROPOSED FOLLOW-UP, 2026-11-04); triaged by bob-cli-go.land. During go.11's full parallel suite on its transfer-assist tree, stats::completion_includes_worked and stats_clock::completion_lists_only_canonical_clock_values_with_descriptions each failed once and passed immediately alone on the same tree; neither touches transfer code. Matches this bead's unpinned 150 ms __complete deadline root cause (tests/cli/stats.rs and tests/cli/stats_clock.rs are both in the sweep list).

> **+1** by `bob-cli-os.land` · 2026-11-22 04:05:03 EST
> **Observed since:** 2026-11-22 03:41:51 EST
>
> Independent report via the bob-cli-os land agent: bob-cli-os.8 (note #1) saw cli albums_update::completion_offers_update_stems_and_input_files fail once ('stems: []') in a full just check at load avg 40-90 and pass in isolation; bob-cli-on.3 and bob-cli-on.4 (note #2) saw the same. Root cause matches this bead: tests/cli/albums_update.rs builds its own __complete commands with bob_command() and never sets BOB_COMPLETE_DEADLINE_MS, so the album-stem vault scan runs on the 150 ms COMPLETE_DEADLINE_MS (src/native/completion/mod.rs) and returns no candidates under load.

> **+1** by `bob-cli-on.land` · 2026-11-23 01:42:00 EST
> **Observed since:** 2026-11-23 01:28:23 EST
>
> Corroboration from the bob-cli-on land agent, relaying proposals bob-cli-on.3 note #2 and bob-cli-on.4 note #2: tests/cli/albums_update.rs::completion_offers_update_stems_and_input_files failed once with 'stems: []' inside a full parallel cargo test --test cli / just check run and passed alone (3/3) on the unchanged tree. Source audit at master 2b626d01: the test builds 'bob __complete zsh --protocol 1 -- bob albums ...' from bob_command() (tests/cli/albums_update.rs:1067), not bob_completion_command(), so it runs on the 150 ms production COMPLETE_DEADLINE_MS. Same unpinned-deadline root cause; add tests/cli/albums_update.rs to this bead's sweep list.

> **+1** by `bob-cli-pw.land` · 2026-11-25 08:13:09 EST
> **Observed since:** 2026-11-25 07:28:23 EST
>
> Independent report from bob-cli-pw.1 note #1 (agent bob-cli-pw.1--3, 2026-11-24): in one just check run, stats::completion_includes_worked and stats_clock::completion_lists_only_canonical_clock_values_with_descriptions both failed with empty output; the 159-test completion subset passed at RUST_TEST_THREADS=1 and 16, and the full CLI target passed at RUST_TEST_THREADS=16 (4080/4080). stats_clock is a second unpinned-deadline node to include. Relayed by the bob-cli-pw land agent; not caused by the meeting epic.

> **+1** by `bob-cli-s1.land` · 2026-11-29 15:25:55 EST
> **Observed since:** 2026-11-29 14:43:30 EST
>
> Independent repro by bob-cli-s1 land agent: full just check on bob-cli master 3e464d62 failed albums_update::completion_offers_update_stems_and_input_files (tests/cli/albums_update.rs:1112, 'stems: []' -- empty __complete output), all other 4312 cli tests passed; reran the test alone 3/3 green on the unchanged tree. The test builds __complete from bob_command() (unpinned 150 ms deadline), the same root cause gd describes; tests/cli/albums_update.rs should join the sweep list.

## References

- file:monitor-retained-log:ksba7ad30wkf

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-gd: stats::completion_includes_worked and other unpinned __complete CLI tests run on the 150 ms production deadline and flake under suite load [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-gb.land][1] | Check which triage steps landed after timeout | 1 |
| read-by | [agent:bob-cli-s1.land][2] | Candidate duplicate for the albums_update completion flake | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-gb.land/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-s1.land/README.md

<!-- sase:referenced-by:end -->
