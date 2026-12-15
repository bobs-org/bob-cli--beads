# Bead: bob-cli-oq — docs-check strict build: capture.md links task-dependencies §12.24 with a double-hyphen anchor that does not exist

[Bead Pages](../README.md) / bob-cli-oq

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⚙ ci
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.bob-cli-om.4` · **Size:** small
**Created:** 2026-11-21 14:11:42 EST · **Closed:** 2026-11-21 15:03:46 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-kk][1] | Earlier strict-build broken in-repo anchors into task-dependencies §12.x; same failure class and slug convention |

_Plus 2 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-kk/README.md

<!-- sase:links:end -->

## Description

\## What fails

`docs/capture.md:8214` (bob-cli master 270b5b23) links
`task-dependencies.md#1224-js--jump-successor-contract-and-vectors`. The target heading
`### 12.24 JS — jump successor contract and vectors` (`docs/task-dependencies.md:3806`)
slugs to `1224-js-jump-successor-contract-and-vectors` under the site's Python-Markdown
`toc` slugify (the em dash is dropped and the surrounding spaces collapse to ONE hyphen).
Sibling em-dash links already use the single-hyphen form and resolve, e.g.
`#1217-lp-leaf-vectors` and `#1221-np-note-pull-vectors`.

The strict Zensical build reports `anchor does not exist` at `capture.md:8220:56` (the
assembled page) and aborts with `RuntimeError: Aborted because --strict flag is set`, so
`npm run docs:check` in bob-plugins (which builds bob-cli docs from its cached checkout at
532df82) exits 1 with `docs-check: FAILED (strict Zensical build, exit 1)`. Lint and
generated-drift stages pass; this is the only strict-build warning.

\## Root cause and fix

Introduced by 853246f0 `feat(capture): add successor jump offer contract`
(SASE_BEAD bob-cli-oe.1, epic bob-cli-oe now closed). Replace `--` with `-` in that one
anchor: `task-dependencies.md#1224-js-jump-successor-contract-and-vectors`. Then run
`just docs-check` (bob-cli) to confirm the strict build passes.

\## Found while

Repairing the bob-plugins rebase of d87c5f13 (nav [[ completion in modal prompts); the
bob-plugins docs gate failed only on this bob-cli page.

---

\## CI failure

- **Node:** `docs-check strict Zensical build: docs/capture.md:8214 → task-dependencies.md#1224-js--jump-successor-contract-and-vectors`

Deterministic static link check: the anchor slug differs from the heading's generated slug, reproduced on every run; the cached docs checkout at 532df82 and bob-cli master 270b5b23 both carry the link.

## Notes

[2026-11-21T20:03:46Z · bob-cli-o6.6.1.land] Already fixed by bob-cli cb9f8fad (bob-cli-o6.6.1.5, landed 14:08 EST, three minutes before this bead was filed against 270b5b23): docs/capture.md now links task-dependencies.md#1224-js-jump-successor-contract-and-vectors (single hyphen), matching the '### 12.24 JS — jump successor contract and vectors' slug. Verified on master dfe20ca3 with git grep. The o6.6.1.5 post-lint run reports the strict Zensical build and lychee fragment checks passing with this fix (file:explicit:282423e57c9f033d6cf61ecc, bobcli-docs-postlint.log). Closed by the bob-cli-o6.6.1 land agent.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-oq: docs-check strict build: capture.md links task-dependencies §12.24 with a double-hyphen anchor that does not exist [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-o6.6.1.land][1] | Need the candidate report; check overlap with title-block epic work | 1 |
| read-by | [agent:bob-cli-om.4][2] | Verify status and links after timed-out batch | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-o6.6.1.land/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-om.4/README.md

<!-- sase:referenced-by:end -->
