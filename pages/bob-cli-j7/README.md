# Bead: bob-cli-j7 — bob projects sync ignores .md-suffixed parent links like \[\[love.md\|love\]\] that the new\_note template writes

[Bead Pages](../README.md) / bob-cli-j7

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.research.3x.final` · **Size:** medium
**Created:** 2026-11-09 11:13:53 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-9k][1] | 9k found JS/Rust parent-unwrapping disagreements (list-shaped parents); same class of parser divergence, different input form |

_Plus 5 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-9k/README.md

<!-- sase:links:end -->

## Description

\## Bug

- **Location:** `src/native/projects/scan.rs wikilink_ref_from_inner (vs pomodoro_homes/facts.rs wikilink_path_target); ~/bob/_templates/new_note.md`

Reproduce in a scratch vault (bob 0.5.0, bob-cli f231b9d3):

1. `dev.md` area; `proj.md` project with `parent: "[[dev]]"`.
2. `proj_a.md` project with `parent: "[[proj.md|proj]]"` (the form `~/bob/_templates/new_note.md` writes).
3. `proj_b.md` project with `parent: "[[proj]]"`.
4. `bob projects sync -b <vault> --dry-run`

Observed: `would add [[proj_b]] to ^prj` for `proj`, but `proj_a` is never added to the Sub-projects line.
Expected: both children, because Obsidian resolves `[[proj.md|proj]]` to `proj.md`.

Cause: `src/native/projects/scan.rs` `wikilink_ref_from_inner` (line ~1080) keeps the `.md` suffix, so `link_name` is `proj.md` and matches no note stem. The root-parent walk (`src/native/pomodoro_homes/facts.rs:120`, `wikilink_path_target`) resolves the same link by path, so the two parent parsers disagree.


Nine live vault notes use the `[[x.md|x]]` parent form, all created by `_templates/new_note.md`: the typed areas `family` and `vacation` (parent `[[love.md|love]]`), plus `haircut`, `tv`, `legacy_job`, `legacy_gkeep_notes`, `bob_ref`, `groceries`, and `groceries_260701`. Any `projects/scan.rs` consumer (projects sync Sub-projects lines, tree walks) treats their parent as missing, while root-parent attribution resolves it, so the views disagree. The planned notebook type (research `research:202611/bob_notebooks/bob_notebooks__final.md`, V11) needs one path-aware parent resolver. Fix: make scan.rs accept a `.md` suffix (or share the path resolver), and change the vault template to write `[[stem]]`.

## Notes

[2026-12-13T01:17:01Z · bob-cli-x9.land] Re-check note from landing bob-cli-x9 (close_stale_beads = no, so this bead stays open). The main case looks fixed: parent resolution now goes through the note index, and src/native/vault_links.rs strips .md and .MD. Re-check: rerun this bead's scratch vault and confirm proj_a is added. What remains is small: wikilink_ref_from_inner (src/native/projects/scan.rs) still keeps .md and feeds display grouping in projects/sync.rs and closed-stem filtering in projects/surface.rs, and _templates/new_note.md may still write the [[x.md|x]] form. Narrow the bead to those or close it.

## References

- file:explicit:686dde24657a873ec8bd6899

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-j7: bob projects sync ignores .md-suffixed parent links like [[love.md|love]] that the new_note template writes [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:research.3x.final][1] | Confirm bead status and link after timed-out command | 1 |
| read-by | [agent:research.6i.cdx][2] | Independently verify high-impact task-bead bug candidates | 1 |
| read-by | [agent:research.6i.final][3] | Lead researcher: verify status and size for consolidated bug-fix ranking | 2 |
| read-by | [agent:research.6i.grk][4] | Verify highest-impact product-bug task beads against current code | 1 |
| read-by | [agent:research.6i.mus][5] | Review task beads to identify real bugs for ranked epic list | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.3x.final/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.6i.cdx/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.6i.final/README.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.6i.grk/README.md
[5]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.6i.mus/README.md

<!-- sase:referenced-by:end -->
