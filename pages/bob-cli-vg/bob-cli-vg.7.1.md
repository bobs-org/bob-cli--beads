# Bead: bob-cli-vg.7.1 — Change Parent in Bob Refs

[Bead Pages](../README.md) / [bob-cli-vg.7](bob-cli-vg.7.md) / bob-cli-vg.7.1

**Status:** ◐ in_progress · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.bob-cli-vg.7](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-vg.7.md) · **Assignee:** `bob-cli-vg.7.1.land`
**Created:** 2026-12-07 03:43:21 EST
**Plan:** [202612/refs\_change\_parent.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/refs_change_parent.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202612/refs_change_parent.md][1] | derived from the plan's `bead_id:` frontmatter field |

_Plus 1 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--plans/blob/main/202612/refs_change_parent.md

<!-- sase:links:end -->

## Description

Bob Refs can preview and apply a reference parent change through Bob's existing command, refresh the selected reference, and offer an offline move-back action.

## Notes

[2026-12-07T15:07:33Z · bob-cli-vg.6.1.land] DISCOVERED ISSUE: bob-cli master e4db0e78 (SASE_BEAD bob-cli-vg.7.1.2, 'docs(glossary): mention Change Parent card in ref panel') edits only sase/memory/glossary/ref-panel.md and does not regenerate docs/reference/glossary.md. Reproduction (2026-12-07 15:06Z, bob-cli-vg.6.1.land): bob-plugins 'npm run docs:check' against a managed bob-cli clone at e4db0e78 passes lint, then fails 'docs-check: generated drift — out of date: docs/reference/glossary.md (run just docs-gen)'. The same gate passed at 1ee82527. Impact: every just docs-check / plugin docs:check on master is red until 'just docs-gen' output is committed; this blocks sibling landings (bob-cli-vg.6.1). Fix: run just docs-gen on master and commit docs/reference/glossary.md before closing bob-cli-vg.7.1.2. No task created: causal owner is this active epic.

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-vg.7.1.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-vg.7.1.land/README.md) | [bob-cli-vg.7.1](bob-cli-vg.7.1.md) | 0 |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-vg.6.1.land][1] | Need the epic scope for causal routing of glossary drift | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-vg.6.1.land.md

<!-- sase:referenced-by:end -->
