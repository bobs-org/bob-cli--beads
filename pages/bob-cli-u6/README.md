# Bead: bob-cli-u6 — bob ref create -S help says an unknown section exits 2, but the refusal exits 1

[Bead Pages](../README.md) / bob-cli-u6

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ⨯ bug · **+1 reports:** +1
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-ts.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-ts.land.md) · **Size:** small
**Created:** 2026-12-03 19:05:19 EST

## Description

Recorded as an out-of-scope pre-existing glitch by the bob-cli-ts plan (plan:202612/album_reading_editions.md, "Out of scope"); reproduced by the bob-cli-ts land agent on 2026-12-03 with the installed bob.

Repro: `bob ref create body -S NoSuchSection -d; echo $?` prints `bob ref: error: none of the requested sections exist: NoSuchSection; available sections: …` and exits **1**, while `bob ref create --help` (src/native/highlights_ref/create.rs `command()` vault-notes help) says "`-S` keeps only named projected sections (… repeatable; an unknown name exits 2)".

Root cause: the help text and the section-filter error path disagree. Read `sase/memory/cli_rules.md` first: if an unknown section name is a usage error under bob's exit-code convention, make the refusal exit 2 (and update the CLI test); otherwise correct the help to "exits 1". Run `just docs-gen` if the help changes.

Impact: scripts and agents relying on the documented exit code misclassify the refusal.

---

\## Bug

- **Location:** `src/native/highlights_ref/create.rs command() -S help vs section-filter refusal`

bob ref create body -S NoSuchSection -d; echo $?   # prints 1, help says 2

Callers relying on the documented exit code misclassify the refusal

## +1 Evidence

> **+1** by `bob-cli-up.land` · 2026-12-06 03:24:28 EST
> **Observed since:** 2026-12-06 02:53:06 EST
>
> Independent report from the bob-cli-up land agent (epic bob-cli-up, printed outlines), reproduced in code on master 11b31ee1: every -S refusal from plan_snapshot is mapped with CommandError::new (create.rs ~2913, exit_code None -> 1). Epic bob-cli-up added more refusals on that same exit-1 path: 'a leaf track has no sections; -S selects a parent track's subtracks' and 'none of the requested track sections exist: ...; available groups: ...' (album_projection.rs ~176-222), joining the album 'none of the requested album groups exist' and record 'a record edition has no groups' refusals. Its 3d3a4183 commit also restated '(... an unknown name exits 2)' in the bob ref create Vault notes help, and docs/highlights-create.md line ~234 says 'An unknown name exits 2'. The plan plan:202612/printed_outlines.md expected exit 2 for unknown names and for record/leaf-track -S. A fix should cover the ordinary-note, album, record, and track -S refusals together, and the CLI test album_dry_run_unknown_section_lists_groups should assert the code.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-u6: bob ref create -S help says an unknown section exits 2, but the refusal exits 1 [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:research.6i.mus][1] | Review task beads to identify real bugs for ranked epic list | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.6i.mus/README.md

<!-- sase:referenced-by:end -->
