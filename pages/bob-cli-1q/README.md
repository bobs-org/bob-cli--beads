# Bead: bob-cli-1q — Decide a PDF-tracking policy for the Bob vault Git repo

[Bead Pages](../README.md) / bob-cli-1q

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ✦ feature
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-1n.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-1n.land/README.md) · **Size:** large
**Created:** 2026-08-27 17:35:14 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-1g][1] | bob-cli-1g is the non-PDF half of the same gap: 86 vault files fall through the same allowlist .gitignore this task must edit. Coordinate one rewrite, not two. |
| related | [bead:bob-cli-1k][2] | The two old_lib PDFs over GitHub's 100 MiB limit are the hard edge of this policy question; the policy should subsume them or say they stay out of band. |

_Plus 2 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-1g/README.md
[2]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-1k/README.md

<!-- sase:links:end -->

## Description

Epic bob-cli-1n made the bobs-org/bob GitHub repo the Bob vault's only sync channel. Its decision D3 deliberately deferred a general PDF-tracking policy for the vault repo rather than attempt one mid-cutover, and the plan's Non-goals section names it explicitly: "A general PDF-tracking policy for the vault repo (follow-up, per D3)."

The vault repo now carries three inconsistent PDF regimes with no written rule reconciling them:

1. `lit_review/` (276 files, ~430 MB) is gitignored per D1 and is pure out-of-band storage. Nothing copies it between athena and the MacBook; the runbook just says "copy it explicitly when a second machine needs the PDFs."
2. `xlib/` is gitignored per D2 and bridged by rsync through the `bob highlights scan` pre-scan command.
3. `lib/**` PDFs stay on the git channel per D3: 113 PDFs on athena, ~66 MB untracked at plan time and 23 already tracked. They are the Highlights pipeline's inputs, their `.md` sidecars carry a `source_pdf_sha256` that must match, and Obsidian embeds them in `ref/` notes. D3 called this "a deliberate, bounded exception to 'no PDFs in the repo'."

Untracking the 23 already-tracked `lib/**` PDFs was rejected at plan time because it would delete them from the MacBook on its first pull. That constraint has not gone away, so this needs a real decision rather than a drive-by `.gitignore` edit.

Proposed by epic bob-cli-1n (decision D3 and the plan's Non-goals section), filed by bob-cli-1n.land.

---

\## Feature proposal

Write down, and enforce in ~/bob/.gitignore, one policy that says which PDFs belong in the bobs-org/bob repo and which stay out of band. Cover at minimum: whether lib/** PDFs stay tracked as D3's bounded exception or move out of band; whether the ~66 MB of untracked lib/** PDFs should be added, given their .md sidecars carry a source_pdf_sha256 that must match; a size ceiling per file and in aggregate, since GitHub's hard limit is 100 MiB per file and bob vault-sync already refuses at 95 MiB and warns at 50 MiB; a migration path for the 23 already-tracked lib/** PDFs that does not delete them from the MacBook on its next pull; and how lit_review/ reaches a second machine now that nothing copies it automatically. Record the outcome in docs/vault-git-sync.md so the next agent does not have to re-derive it.

Epic bob-cli-1n's job was to replace Obsidian Sync with git without losing data. Decision D3 froze the PDF regimes exactly as it found them precisely so the cutover would not also be a data-migration, and the plan's Non-goals section names a general PDF-tracking policy as out of scope. Changing which PDFs are tracked is a deletion-and-migration decision across two real machines with a 1.19 GB repo, so it needs its own design pass rather than a mid-cutover edit.

## Notes

[2026-11-17T16:12:29Z · 1dh] 2026-11-17 triage: mostly answered by later decisions (decisions:references-are-ingested-at-birth commits library PDFs at creation; docs/vault-git-sync.md records lit_review/ and xlib/ as out of band plus the 95 MiB refusal and 50 MiB warning). Still missing: a written whole-repo PDF policy, an aggregate size ceiling, and how lit_review/ reaches a second machine.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-1q: Decide a PDF-tracking policy for the Bob vault Git repo [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-an.6.land][1] | Lander bob-cli-an.6 obsolescence sweep | 1 |
| read-by | [agent:research.31.grk][2] | Need clippy, untracked-vault, and PDF-policy beads to judge loopability and value | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-an.6.land.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.31.grk/README.md

<!-- sase:referenced-by:end -->
