# Bead: bob-cli-x6 — docs/reference/glossary.md not regenerated after a6805039's glossary:ref-panel edit, so just docs-check fails generated drift

[Bead Pages](../README.md) / bob-cli-x6

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ⚙ ci · **+1 reports:** +1
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.bob-cli-x2.land` · **Size:** xsmall
**Created:** 2026-12-11 15:31:21 EST

## Description

\## CI failure

- **Node:** `just docs-check` (bob-docs check, generated-drift gate)
- **Observed at:** 73172297 (origin/master), also reported by bob-cli-x2.1 on a6805039 via bob-plugins `npm run docs:check`
- **Proposed by:** bob-cli-x2.1 (PROPOSED FOLLOW-UP note #1), triaged by the bob-cli-x2 land agent

`just docs-check` passes lint, then fails the generated-drift gate:

\```
docs-check: generated drift
Plugin documentation inventory is up to date.
out of date: docs/reference/glossary.md (run just docs-gen)
docs-check: FAILED (generated drift, exit 1)
\```

Root cause: commit a6805039 (`docs(memory): name the ⌘P scope filter in glossary:ref-panel`,
bead bob-cli-x0.3) edited `sase/memory/glossary/ref-panel.md` but did not regenerate
`docs/reference/glossary.md`. That page was last regenerated in e567457e. No later commit
touches the glossary memory, so the drift is exactly the ref-panel strand change.

Fix: run `just docs-gen` (or `uv run --project tools/docs bob-docs gen`), confirm the
diff is limited to the Ref Panel entry in `docs/reference/glossary.md`, and rerun
`just docs-check` to green.

This is deterministic, not a flake: it is a generated-file comparison, and it
reproduced in every run (bob-cli-x2.1 on a6805039 and the x2 lander twice on 73172297
plus its working tree).

---

\## CI failure

- **Node:** `just docs-check: generated drift docs/reference/glossary.md`

Deterministic generated-file comparison; reproduced on a6805039 (bob-cli-x2.1) and twice on 73172297 by the x2 lander.

## Notes

[2026-12-13T01:17:55Z · bob-cli-x9.land] Re-check note from landing bob-cli-x9, proposed by bob-cli-x9.1. Looks fixed: f28ff13b regenerated docs/reference/glossary.md, and several bob-cli-x9 phases report just docs-check passing since. Re-check: run just docs-check once, then close.

## +1 Evidence

> **+1** by `1m2--code` · 2026-12-12 09:20:44 EST
> **Observed since:** 2026-12-12 08:06:09 EST
>
> Reproduced on athena, 2026-12-12, at 9ce4b7f3. 'just docs-gen' changes only the Ref Panel entry. The code-block overflow change (plan:202612/ref_code_block_overflow.md) commits the regenerated docs/reference/glossary.md because its own docs-check gate needed it, and 'just docs-check' then passes every gate. This bead can close once that commit lands.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-x6: docs/reference/glossary.md not regenerated after a6805039's glossary:ref-panel edit, so just docs-check fails generated drift [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:1m2--code][1] | Check whether my finding duplicates or bears on this report | 2 |
| read-by | [agent:1mm--code][2] | Need the candidate report before filing or corroborating | 1 |
| read-by | [agent:bob-cli-x9.1][3] | docs-check drift that may already be tracked | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.1m2.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.1mm.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-x9.1/README.md

<!-- sase:referenced-by:end -->
