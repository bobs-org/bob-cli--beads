# Bead: bob-cli-w3 — Show #hide hidden-note counts and tags in Track Card, Ref Card, and the editor

[Bead Pages](../README.md) / bob-cli-w3

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ✦ feature
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.bob-cli-w1.land` · **Size:** large
**Created:** 2026-12-08 19:56:07 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-w1][1] | Epic that writes the track tally segment and hidden_notes property these surfaces render |

_Plus 1 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-w1/README.md

<!-- sase:links:end -->

## Description

\## Feature proposal

Surface #hide hidden-note counts and tags in the Bob Obsidian plugins (linked repo bob-plugins), per follow-up 2 of epic bob-cli-w1's plan (plan:202612/hide_tag_note_bullets.md). bob-cli now writes these signals (commits 9c46f819, 54c74a6e):

- Track Card: stored album tracks now end the `> [!track] {tally}` title line with a plain ` · N hidden notes` segment (and each record's meta line ends with `· N hidden notes`). Render that tally fragment as a muted eye-off chip instead of a generic group chip.
- Ref Card: reference notes can now carry a `hidden_notes: N` frontmatter property (projected from the PDF marker extra by `bob ref scan`). Show a quiet `N hidden notes` readout from it.
- Editor: give `#hide` record note bullets the task eye-off pill with the tooltip "hidden from tracks and reading editions". Never fold or conceal them while authoring.

Deploy through `bob plugins sync` after changing bob-plugins; never edit plugins under ~/bob directly.


Epic bob-cli-w1 was scoped to bob-cli outputs only (stored tracks, editions, markers, capture); its plan lists these plugin surfaces as follow-ups outside the epic, and they live in the separate bob-plugins repo.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-w3: Show #hide hidden-note counts and tags in Track Card, Ref Card, and the editor [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-w1.land][1] | Confirm related link and ready status | 2 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-w1.land/README.md

<!-- sase:referenced-by:end -->
