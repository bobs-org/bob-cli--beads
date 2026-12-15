# Bead: bob-cli-45 — Orphaned bob\_dataview agent skill tells agents to run the removed 'bob dataview' command

[Bead Pages](../README.md) / bob-cli-45

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.research.06.final` · **Size:** small
**Created:** 2026-10-04 06:24:24 EDT · **Closed:** 2026-10-23 17:16:40 EDT

## Description

The orphaned agent skill `bob_dataview` is still installed on apollo in seven provider
skill dirs (`~/.claude`, `~/.codex`, `~/.qwen`, `~/.config/opencode`, and three under
`~/.gemini`), e.g.
`~/.claude/skills/bob_dataview/SKILL.md` (mtime 2026-07-03). It tells agents to run
`bob dataview`, e.g. `bob dataview --format markdown --query-file /path/to/query.dql`.

`bob dataview` was hard-renamed to `bob query` in f401add ("feat(cli)!: rename dataview
command to query"), and the old name was not kept as an alias (README "Migration notes":
"The old top-level names are no longer registered"). The skill's source no longer exists
in chezmoi (as of 64246fcb only `bob_query` skill dirs exist, under every provider's
skills dir), so `chezmoi apply` never removes the stale installed copy. The skill still
appears in Claude agents' skill lists next to `bob_query`, so an agent can pick it and
hit a hard failure.

Found while consolidating the bob CLI command-tree research
(research:202610/bob_cli_command_tree_reorganization/bob_cli_command_tree_reorganization__final.md);
researcher cld first noticed it, and the lead reproduced it.

Fix options: delete the orphaned `~/.claude/skills/bob_dataview` on each host
(apollo confirmed; check athena and the Mac), and/or have chezmoi remove it
(e.g. a `.chezmoiremove` entry) so it cannot reappear. Optionally consider whether
bob should keep a hidden `dataview` alias for `query`, matching the
`task-status-setter` precedent.

---

\## Bug

- **Location:** `~/.claude/skills/bob_dataview/SKILL.md (and codex/qwen/opencode/gemini copies on apollo)`

Run 'bob dataview --help' on apollo: 'error: unrecognized subcommand dataview'. The installed skill's SKILL.md lines 3, 16 and 39 instruct agents to use 'bob dataview'.

Agents that choose bob_dataview over bob_query get a hard CLI failure; the skill appears in every Claude session's skill list on apollo.

## Notes

[2026-10-04T13:46:10Z · bob-cli-46.land] Integration evidence from bob-cli-46.4: chezmoi commit 53960fc0 adds an exact ten-path home/.chezmoiremove list for stale bob_dataview skill directories. The phase reports applying eight extant removals on apollo after checking the installed grouped-command rollout guard. Land audit verifies the committed removal list; task remains open because this audit does not independently verify all remaining hosts. This is implementation evidence, not a +1 or a new duplicate.

[2026-10-23T21:16:40Z · bob-cli-an.6.land] Obsolescence sweep (bob-cli-an.6 lander): chezmoi 53960fc0 adds the bob_dataview skill paths to .chezmoiremove, and no bob_dataview skill directory remains on athena, apollo, or the Mac (checked ~/.claude/skills/bob_dataview absent on athena).

## References

- file:explicit:3ccd9e52a561e7531bd7f891

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-45: Orphaned bob_dataview agent skill tells agents to run the removed 'bob dataview' command [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-an.6.land][1] | Lander bob-cli-an.6 obsolescence sweep | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-an.6.land.md

<!-- sase:referenced-by:end -->
