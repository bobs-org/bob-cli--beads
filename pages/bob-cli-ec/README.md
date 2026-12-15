# Bead: bob-cli-ec — After bob types ships: spell chezmoi's vocabulary types: and preview bob types migrate on the live vault

[Bead Pages](../README.md) / bob-cli-ec

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ✦ feature
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.bob-cli-e6.land` · **Size:** small
**Created:** 2026-10-30 02:29:52 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-e6][1] | Deferred closeout steps of the task-types epic (phase closeout, bob-cli-e6.16 note #1) |

_Plus 1 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-e6/README.md

<!-- sase:links:end -->

## Description

\## Feature proposal

After the daily release train ships a bob that has `bob types` (the installed bob 0.4.0 still rejects `bob types` and reads only `themes:`), finish the two post-release steps from the bob-cli-e6 task-types closeout (plan:202610/task_types.md, phase `closeout`), proposed by bob-cli-e6.16 note #1:

1. **chezmoi vocabulary spelling.** Confirm the installed bob reads `types:`: run `bob types list -f json` against a temp config whose vocabulary block is spelled `types:` and check that `configured_themes` is populated. If it is, open the chezmoi repo with `/sase_repo`, rename `themes:` to `types:` in `home/dot_config/bob/config.yml` (keep the entries and comments), and commit `bob: spell the type vocabulary types:`. Never run `chezmoi apply`; Bryan applies it.
2. **Live-vault migrate preview.** Run `bob types migrate -d` against Bryan's live vault (dry-run, read-only) and report the per-file field/default counts, `needs_repair`, and `conflicts` to Bryan in a bead note. Bryan runs the write himself (`bob types migrate`, undo with `git revert` plus `bob vault-sync`).

Done when the chezmoi commit exists (or a note explains why `types:` still is not read) and the dry-run preview is recorded.


Both steps need an installed bob that already has `bob types` and reads `types:`. bob-cli ships only through the daily release train (decisions:bob-cli-releases-ride-a-daily-train), so the bob-cli-e6 epic cannot finish them before it closes. Switching chezmoi earlier would make the installed 0.4.0 drop the vocabulary block.

## Notes

[2026-11-17T16:11:41Z · 1dh] 2026-11-17 triage (re-scope): step 1 is done (chezmoi 5389ff9f spells types:, installed bob 0.5.0 has bob types). Only the bob types migrate -d live-vault preview remains; legacy theme spellings are still in the vault ([theme:: in sase.md, theme: frontmatter in sase_blog.md). Unblocks bob-cli-e3.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-ec: After bob types ships: spell chezmoi's vocabulary types: and preview bob types migrate on the live vault [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:research.3b.cld][1] | Ranking open task beads; list JSON omitted these descriptions | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.3b.cld/README.md

<!-- sase:referenced-by:end -->
