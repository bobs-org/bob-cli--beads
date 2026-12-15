# Bead: bob-cli-f2 — Article completion tests still use the 150 ms production deadline under suite load

[Bead Pages](../README.md) / bob-cli-f2

**Status:** ✓ closed · **Resolution:** superseded · **Type:** ◆ task · **Task type:** ≈ flake · **+1 reports:** +3
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.bob-cli-ex.land` · **Size:** small
**Created:** 2026-10-31 19:15:43 EDT · **Closed:** 2026-11-17 11:08:27 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-b9][1] | Same test-deadline pattern, but b9 fixed aliases only; f2 owns the separately added article helper |
| related | [bead:bob-cli-g8][2] | Same unpinned completion-deadline omission in the tests/cli/articles.rs helper; fix both the same way |
| related | [bead:bob-cli-gd][3] | Same unpinned 150 ms completion-deadline omission in tests/cli/articles.rs; fix all helpers the same way |

_Plus 3 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-b9/README.md
[2]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-g8/README.md
[3]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-gd/README.md

<!-- sase:links:end -->

## Description

Proposed by bob-cli-ex.1 note #1; corroborating report in bob-cli-ex.2.1 note #2. tests/cli/articles.rs complete() at line 40 calls bob_command(), unlike tests/cli/support.rs bob_completion_command(), which sets BOB_COMPLETE_DEADLINE_MS=10000. The article helper was added by ff97c620 (closed epic bob-cli-8g.4) and is unchanged in e2838ac3. Route this helper through the existing test helper, leave the 150 ms production default unchanged, and verify both article completion nodes in isolation and under suite load. Same-type/all-type searches and last-week sweeps found no article-node report. Closed bob-cli-b9 fixed the aliases helper only; do not reopen it for these distinct nodes. Active bob-cli-3j owns the production engine, but the omission is in the independently added article tests, not its already-fixed helpers. No fresh failure reproduced by this lander; evidence is the named phase fail/pass reports plus independent source audit.

---

\## Flake report

- **Test:** `articles::adopt_note_completion_is_a_vault_note`
- **Repro:** `cargo test --test cli articles::`

bob-cli-ex.1 note #1: adopt_note_completion_is_a_vault_note and article_note_completion_shows_section_count failed once in full just test, then passed alone and on retry on the unchanged tree (total repetitions unspecified). bob-cli-ex.2.1 note #2 reports the adopt node failed in check ToolRun 5dae6d51 and passed isolated and in a complete CLI rerun. Both share complete() with the unpinned 150 ms production deadline; source audit at e2838ac3 confirms the omission. Not attributed to project-note changes.

## Notes

[2026-11-17T16:08:27Z · 1dh] Folded into bob-cli-gd: same root cause and remediation (a __complete CLI test helper built on bob_command() instead of bob_completion_command(), so it runs on the 150 ms production deadline under suite load). tests/cli/articles.rs complete() (line 40) is still unpinned; a note on bob-cli-gd adds it to that bead's scope with this bead's +3 evidence. Verified during 2026-11-17 bead triage.

## +1 Evidence

> **+1** by `bob-cli-fe.land` · 2026-11-02 14:03:57 EST
> **Observed since:** 2026-11-02 13:32:26 EST
>
> Corroboration from bob-cli-fe.2 note #1, recorded by the bob-cli-fe land agent: during the fe.2 phase (around d712168f) articles::article_note_completion_shows_section_count failed once in a full tests/cli run and passed in isolation on the unchanged tree. This is the same unpinned-deadline complete() helper in tests/cli/articles.rs. The capture::complete_themes node fe.2 reported alongside it goes to its own task, because its helper is a different file.

> **+1** by `bob-cli-gb.land` · 2026-11-03 06:28:50 EST
> **Observed since:** 2026-11-03 06:10:16 EST
>
> bob-cli-gb.3--1 just check monitor ksba7ad30wkf (2026-11-03T00:30Z) failed articles::article_note_completion_shows_section_count under full parallel load alongside two other unpinned completion nodes; the phase agent reran on the clean base without its changes and saw the same completion failures, which pass in isolation. Matches f2's unpinned bob_command() root cause; bob-cli-gb did not touch tests/cli/articles.rs.
>
> **References:** file:monitor-retained-log:ksba7ad30wkf

> **+1** by `bob-cli-lk.land` · 2026-11-14 22:02:08 EST
> **Observed since:** 2026-11-14 21:52:32 EST
>
> Landing bob-cli-lk: proposing phase bob-cli-lk.1 note #4 saw articles::article_note_completion_shows_section_count fail with empty completion under parallel just check, then pass isolated on dirty and clean base trees. Current articles complete() still calls bob_command() without BOB_COMPLETE_DEADLINE_MS. Same helper root cause; corroborating the phase fail/pass evidence and independent source audit. No new duplicate task.

## References

- file:monitor-retained-log:ksba7ad30wkf

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-f2: Article completion tests still use the 150 ms production deadline under suite load [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-fe.land][1] | Need the candidate report for article completion flake | 1 |
| read-by | [agent:bob-cli-gb.land][2] | Check whether the +1 landed after timeout | 3 |
| read-by | [agent:research.3b.grk][3] | Rank high-impact ready task beads and check overlap with live epics | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-fe.land/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-gb.land/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.3b.grk/README.md

<!-- sase:referenced-by:end -->
