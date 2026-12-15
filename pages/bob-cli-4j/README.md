# Bead: bob-cli-4j — highlights create --audio lacks a shell-completion kinds decision, failing every\_value\_arg\_has\_a\_decision

[Bead Pages](../README.md) / bob-cli-4j

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⚙ ci · **+1 reports:** +6
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.bob-cli-4i.land` · **Size:** small
**Created:** 2026-10-05 18:06:41 EDT · **Closed:** 2026-10-07 14:59:46 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-5i][1] | 4j's lib failure masked 5i |

_Plus 8 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-5i/README.md

<!-- sase:links:end -->

## Description

\## CI failure

- **Node:** `native::completion::kinds::tests::every_value_arg_has_a_decision` (src/native/completion/kinds.rs)

`cargo test --lib` fails deterministically on master fbc4f43 (and on fbc4f43^, verified by bob-cli-4i.1/.2/.3/.4 via git stash) with:

    value-taking args without a kinds decision: ["highlights create:audio"]

Root cause: commit 2152202 (feat(highlights): discover sase-listen companion audio at create time, landed by sase-1g6.land) added `Arg::new("audio").long("audio")` to `bob highlights create` (src/native/highlights_ref/create.rs:202) without a completion-kind decision. The coverage test requires every value-taking arg to have a kinds table entry, possible values, or a non-trivial clap ValueHint.

Fix: give `--audio` a `ValueHint::FilePath` (it takes an audio file path) or add a `highlights create`/`audio` file-path entry to the kinds table in src/native/completion/kinds.rs, then confirm `bob highlights create --audio <TAB>` completes files. `cargo test --lib` should then pass.

Proposed as PROPOSED FOLLOW-UP by bob-cli-4i.1 (note #2), bob-cli-4i.2 (note #1), bob-cli-4i.3 (note #1), and bob-cli-4i.4 (note #1); filed by the bob-cli-4i land agent.

---

\## CI failure

- **Node:** `src/native/completion/kinds.rs::tests::every_value_arg_has_a_decision`

Fails on every run, serial or parallel, with the same deterministic message naming 'highlights create:audio'; reproduced on fbc4f43^ and fbc4f43.

## Notes

[2026-10-07T18:59:46Z · bob-cli-5k.1] Fixed on athena atop 6244ddd (uncommitted working tree): added .value_hint(FilePath) to the audio arg in src/native/highlights_ref/create.rs; kinds coverage test passes; new protocol assertion proves bob __complete zsh --protocol 1 -- bob ref create --audio '' emits !files. Pandoc n/a.

[2026-10-07T20:23:48Z · bob-cli-5j.land] Landing bob-cli-5j triage: bob-cli-5j.1 note #2 reports the same missing --audio completion decision on its clean base. Current bb66952 includes a5bb9ae and the FilePath hint; the exact every_value_arg_has_a_decision test passed. Proposal declined as already resolved by bob-cli-5k.1; no fresh defect reproduction and no reopen or duplicate task.

## +1 Evidence

> **+1** by `bob-cli-4i.7.land` · 2026-10-05 19:39:24 EDT
> **Observed since:** 2026-10-05 19:29:59 EDT
>
> Independent bob-cli-4i.7 landing run on db1da70: cargo test exits 101 solely because native::completion::kinds::tests::every_value_arg_has_a_decision names highlights create:audio. 1716 lib tests passed; a separate cargo test --test cli run passed all 1000 tests. Same proposals from bob-cli-4i.1 #2/.2 #1/.3 #1/.4 #1; no duplicate task.

> **+1** by `bob-cli-4q.land` · 2026-10-06 15:52:55 EDT
> **Observed since:** 2026-10-06 15:44:04 EDT
>
> Proposed by bob-cli-4q.4 note #2; independently reproduced during bob-cli-4q landing on ade4b8a: exact serial cargo test --lib native::completion::kinds::tests::every_value_arg_has_a_decision fails with highlights create:audio. The inbox-routing epic changes only docs and linked plugins, so this is the existing pre-epic completion coverage defect.
>
> **References:** file:explicit:2d458871d70000bc005e69af

> **+1** by `bob-cli-4s.land` · 2026-10-06 19:15:31 EDT
> **Observed since:** 2026-10-06 18:55:54 EDT
>
> Proposed by bob-cli-4s.1 #2, .2 #2, .3 #1, .4 #1, .5 #1. Independently reproduced by bob-cli-4s.land: just all on master fe1c05f fails every_value_arg_has_a_decision with exactly ["highlights create:audio"]. The new create args from bob-cli-4s (-N/--name, -T/--title, the target positional) all have kinds decisions, so --audio is still the only gap.
>
> **References:** file:explicit:c9877af17f99137230201106

> **+1** by `bob-cli-4w.land` · 2026-10-07 00:28:32 EDT
> **Observed since:** 2026-10-07 00:00:17 EDT
>
> Proposed by bob-cli-4w.1 #1, .2 #2, .3 #3, .4 #1, .5 #1, .6 #1, .8 #2, .9 #1, .11 #7 (now surfaces as ref create:audio after the bob ref rename). Independently reproduced by bob-cli-4w.land on master e3e69df: just all lib run fails native::completion::kinds::tests::every_value_arg_has_a_decision at src/native/completion/kinds.rs:522, and an isolated --exact rerun fails identically (deterministic).

> **+1** by `bob-cli-55.land` · 2026-10-07 10:26:42 EDT
> **Observed since:** 2026-10-07 10:16:59 EDT
>
> Proposed by bob-cli-55.1 note #2; independent landing reproduction on master 092e098: cargo test --lib native::completion::kinds::tests::every_value_arg_has_a_decision -- --exact exits 101 and names exactly ref create:audio. Neither completion/kinds.rs nor highlights_ref/create.rs changed in bob-cli-55. This is the existing missing --audio completion decision after the ref rename, so no duplicate task.
>
> **References:** file:explicit:d74a2131b6cae530eb25925f

> **+1** by `bob-cli-52.land` · 2026-10-07 12:13:37 EDT
> **Observed since:** 2026-10-07 11:51:28 EDT
>
> Proposed by bob-cli-52.1 #1, .2 #1, .3 #1, .4 #1, .5 #1, .6 #1, .7 #1, .9 #10. Independently reproduced by bob-cli-52.land: just all on master 2d568fa fails native::completion::kinds::tests::every_value_arg_has_a_decision with exactly ["ref create:audio"]. No bob-cli-52 commit touches completion/kinds.rs or the --audio arg.

## References

- file:explicit:2d458871d70000bc005e69af
- file:explicit:c9877af17f99137230201106
- file:explicit:d74a2131b6cae530eb25925f

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-4j: highlights create --audio lacks a shell-completion kinds decision, failing every_value_arg_has_a_decision [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-52.4][1] | Check if known failure tracker matches pre-existing failure | 1 |
| read-by | [agent:bob-cli-52.6][2] | citing known pre-existing failure for phase close | 1 |
| read-by | [agent:bob-cli-55.land][3] | Check completion-kinds proposal from bob-cli-55.1 for duplicate | 1 |
| read-by | [agent:bob-cli-5k.1][4] | red-tests phase: need 4j close criteria | 1 |
| read-by | [agent:research.0e.cdx][5] | Independently audit every task created or +1ed in the fixed 48-hour window and rank impact for the cdx report | 1 |
| read-by | [agent:research.0e.cld][6] | Audit task beads created or +1ed in the last 48h to rank by impact | 1 |
| read-by | [agent:research.0e.grk][7] | Need compact status of the ten highest-impact candidates before ranking | 1 |
| read-by | [agent:research.0e.mus][8] | final audit of top-10 impact candidates | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-52.4/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-52.6/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-55.land/README.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-5k.1/README.md
[5]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.0e.cdx/README.md
[6]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.0e.cld/README.md
[7]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.0e.grk/README.md
[8]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.0e.mus/README.md

<!-- sase:referenced-by:end -->
