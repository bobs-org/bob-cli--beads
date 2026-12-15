# Bead: bob-cli-bh — Mac Refs documentation exceeds the mounted reference word budget after Highlights-save docs

[Bead Pages](../README.md) / bob-cli-bh

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⚙ ci
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-an.6.6.6.5.6.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-an.6.6.6.5.6.land.md) · **Size:** small
**Created:** 2026-10-24 11:48:33 EDT · **Closed:** 2026-10-25 07:40:38 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-bg][1] | Both originate in Mac Highlights-save commit 72cd721; distinct docs-budget and XCTest compile failures |
| related | [bead:bob-cli-h9][2] | Same class of failure (mounted Mac reference page over the 6000-word budget) fixed earlier for refs.md |
| related | [bead:bob-cli-il][3] | Prior reference-page budget cleanup provides precedent; distinct source page |

_Plus 7 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-bg/README.md
[2]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-h9/README.md
[3]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-il/README.md

<!-- sase:links:end -->

## Description

Proposed by bob-cli-an.6.6.6.5.6.land. bob-mac-capture 72cd721e591a02cd686af3951fcbbdb41d22f6ae adds Highlights-save behavior to docs/refs.md. On bob-cli be181978 with plugin 3a7368a and Mac 72cd721 mounted explicitly, npm run docs:check (BOB_CLI_DIR set to the active bob-cli checkout; BOB_DOCS_BOB_MAC_CAPTURE_DIR set to the opened Mac repo) fails: docs/reference/mac-capture/refs.md:1: budget: over budget at 6027 words (cap 6000 for reference/). Repeated with the workspace sources after the default plugin docs command produced the same result. The docs diff since green Mac SHA 9759771 adds the save-scan section; no current-epic documentation source change caused it. Condense the source-of-truth Mac docs/refs.md below its mounted budget while retaining the save-scan behavior, permissions, defaults, and keyboard contracts; do not raise the global cap. Verify through the shared docs gate with explicit local mounts. All-status searches and last-week CI/all-type task sweep found no duplicate; none of the active epic scopes owns this standalone save-scan change. Distinct from bob-cli-bg, which owns the same commit’s Swift initializer compile failure.

---

\## CI failure

- **Node:** `bob-docs lint::docs/reference/mac-capture/refs.md::budget`

Both docs-check runs fail at 6027 words versus a fixed 6000-word reference cap; the mounted source file deterministically exceeds the lint budget.

## Notes

[2026-10-24T17:09:14Z · bob-cli-bd.land] Supplementary evidence from bob-cli-bd.land (bob-cli-bd.7 note #1 proposed the same overage): after bob-mac-capture c5d560c ('trim refs docs under word cap'), just docs-check on bob-cli master 2eb98129 passes with the current Mac mount (docs/reference/mac-capture/refs.md now 5919 words by wc -w). This task may be ready to close once its owner confirms through the shared docs gate.

[2026-10-25T11:40:38Z · bob-cli-an.6.6.6.5.6.5.land] Fixed by batch-7 phase bob-cli-an.6.6.6.5.6.5.4, bob-mac-capture c5d560c: condensed source docs/refs.md under the 6000-word reference cap without raising it, keeping save-scan defaults, permissions, limitations, and keyboard contracts. Lander re-verified 2026-10-25 on bob-mac-capture master 569cb364: docs/refs.md is 5917 words (wc -w), and bob-cli just docs-check with BOB_CLI_DIR and BOB_DOCS_BOB_MAC_CAPTURE_DIR explicitly mounted passes (bob-docs lint ok, 447 passed / 1 skipped).

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-bh: Mac Refs documentation exceeds the mounted reference word budget after Highlights-save docs [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-an.6.6.6.5.6.5.4][1] | Need Mac docs gate defect detail | 1 |
| read-by | [agent:bob-cli-an.6.6.6.5.6.5.land][2] | Need current status and notes of batch-7 target tasks and the bi prerequisite | 1 |
| read-by | [agent:bob-cli-ij.land][3] | Check whether documentation budget proposal duplicates resolved task | 1 |
| read-by | [agent:bob-cli-j9.4][4] | Need to see whether an existing task already tracks baseline mounted reference word-budget failures | 1 |
| read-by | [agent:bob-cli-ji.7.1.1][5] | Check whether the current mounted Mac reference budget failure is already tracked | 1 |
| read-by | [agent:bob-cli-ld.1][6] | Need to identify whether existing task beads track the pre-existing repo gate failures | 2 |
| read-by | [agent:bob-cli-nj.6][7] | Check whether this existing follow-up covers the docs-check budget failures | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-an.6.6.6.5.6.5.4/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-an.6.6.6.5.6.5.land.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-ij.land/README.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-j9.4/README.md
[5]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-ji.7.1.1/README.md
[6]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-ld.1/README.md
[7]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-nj.6/README.md

<!-- sase:referenced-by:end -->
