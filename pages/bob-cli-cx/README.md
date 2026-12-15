# Bead: bob-cli-cx — Run the Bob Mac Capture link-copy acceptance (⌘Y L ↵) once a released bob ships bob ref links

[Bead Pages](../README.md) / bob-cli-cx

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ✦ feature
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-ct.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-ct.land/README.md) · **Size:** small
**Created:** 2026-10-26 21:52:16 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-ct][1] | epic whose Mac acceptance this completes |

_Plus 1 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-ct/README.md

<!-- sase:links:end -->

## Description

\## Feature proposal

Proposed by phase bead bob-cli-ct.5 (note #2) and recorded by epic bob-cli-ct's land agent.

Run the Mac acceptance from plan:202610/ref_link_copy.md, phase mac-ui, "Acceptance on the Mac". It needs a bob that ships `bob ref links` on the Mac: the next release-train build after v0.3.1, which contains 96793fda, 82716a64, and 42abfa70.

1. On athena, `bob ref create` a fixture report with: a written link and a reference link, an autolink in a Sources list, a bare URL, a mailto, a link wrapping across a page break, a heading link, a repeated URL, a URL with a query and a fragment, and about 30 filler links in later sections.
2. Let the vault sync. Open the PDF in Highlights at a later page.
3. Type `⌘Y L ↵` fast and paste. Compare against `bob ref links <ref> <n>` on athena and against the URL Highlights opens on click.
4. Repeat with a digit, `⌥↵`, `A`, and `⌥A`.
5. Open a backfilled reference (athena recatalog wrote 235 stores) and check that its pages and `●` look right.
6. On a web article with a source URL, check that `L` still copies the Markdown link (l_key = shared), and that Option-U copies the same text.

Report any mismatch as a failure, not a caveat.


Epic bob-cli-ct closes with this acceptance unverified, as the plan allows ("report the acceptance as unverified rather than skipping silently"). No released bob ships `ref links` yet (latest is v0.3.1), and the steps need interactive Highlights keystrokes on the Mac. Unit tests, portable-check, macOS CI (runs 40403165310 and 40407215560), and the design renders all passed.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-cx: Run the Bob Mac Capture link-copy acceptance (⌘Y L ↵) once a released bob ships bob ref links [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:research.3b.cld][1] | Ranking open task beads; list JSON omitted these descriptions | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.3b.cld/README.md

<!-- sase:referenced-by:end -->
