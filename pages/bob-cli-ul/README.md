# Bead: bob-cli-ul — pandoc 3.1.3 rejects commonmark\_x+alerts: 23 lib + 1 CLI snapshot/meeting/ref tests fail in just check

[Bead Pages](../README.md) / bob-cli-ul

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ⚙ ci · **+1 reports:** +5
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.bob-cli-uj.land` · **Size:** medium
**Created:** 2026-12-05 15:05:53 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-sy][1] | Same meet_route tests also fail on CI where pandoc is absent; a pandoc capability probe could address both |
| related | [bead:bob-cli-vc][2] | Same host toolchain (apollo pandoc/xelatex); ul covers the commonmark_x+alerts failures, this one persists after pandoc 3.1.11.1 |

_Plus 6 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-sy/README.md
[2]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-vc/README.md

<!-- sase:links:end -->

## Description

\## CI failure

- **Node:** `native::highlights_ref::note_snapshot::profile::tests::pandoc_maps_every_contract_construct_to_tex`

Deterministic, not intermittent: every failing test reports the same pandoc error, `The extension alerts is not supported for commonmark_x` (pandoc exit 23), and apollo's host pandoc is 3.1.3. bob passes `commonmark_x+alerts` / `commonmark_x-tex_math_dollars-emoji+autolink_bare_uris+alerts` (src/native/highlights_ref/note_snapshot/profile.rs:34, src/native/highlights_ref/callouts.rs:555, note_snapshot/tests.rs:774). Those strings came from 617149f8 (bob-cli-tt.2, "route snapshot callouts through shared renderer", 2026-12-03), and pandoc 3.1.3 predates the `alerts` extension.

Observed in `just check` on master 0343abcc (bob-cli-uj landing, 2026-12-05): 23 bob-obsidian lib failures (note_snapshot::profile::tests::{album_contract_tex_uses_album_profile, pandoc_keeps_struck_code_and_fallback_glyphs_renderable, pandoc_maps_every_contract_construct_to_tex}, note_snapshot::tests::pandoc_parses_the_complete_contract_as_markdown_ast_when_available, callouts::tests::filter_snapshot_and_native_alert_divs, diagrams::tests::collect_finds_attribute_and_nested_fences_on_both_readers, ref_library::attach::tests::{callout_headings_do_not_open_catalog_sections, source_record_pass_preserves_route_section_numbering}, and 15 create::meet_route::tests::*), plus 1 CLI test, ref_library::recatalog::recatalog_uses_snapshot_reader_for_snapshot_sources (`pandoc failed ... alerts is not supported`). The same failures reproduced on clean parent revisions during phases bob-cli-uj.1, uj.2, uj.4, and uj.5 (PROPOSED FOLLOW-UP notes on each) and during bob-cli-uk.1. Real `bob ref create` / meeting filing on a host with pandoc < the alerts release fails the same way, so this is a runtime defect too, not only a test issue.

Remediation options: probe extension support once (`pandoc --list-extensions=commonmark_x` lists `alerts`) and drop `+alerts` with the existing callout fallback when it is missing; or declare and check a minimum pandoc version with an actionable error, and upgrade the hosts (apollo is on 3.1.3). Distinct from bob-cli-sy, where pandoc is absent from CI entirely.

## Notes

[2026-12-05T23:41:28Z · hs--code] meet_route subset is no longer in this failure set. All 15 native::highlights_ref::create::meet_route::tests passed in just check after RouteFixture stubbed BOB_PANDOC_COMMAND and BOB_XELATEX_COMMAND (plan 202612/unblock_bob_cli_release_train.md). Remaining on this host (pandoc 3.1.3, alerts unsupported): 8 lib tests (callouts::filter_snapshot_and_native_alert_divs; diagrams::collect_finds_attribute_and_nested_fences_on_both_readers; note_snapshot::profile::{album_contract_tex_uses_album_profile, pandoc_maps_every_contract_construct_to_tex, pandoc_keeps_struck_code_and_fallback_glyphs_renderable}; note_snapshot::pandoc_parses_the_complete_contract_as_markdown_ast_when_available; ref_library::attach::{source_record_pass_preserves_route_section_numbering, callout_headings_do_not_open_catalog_sections}) and 1 CLI test (recatalog_uses_snapshot_reader_for_snapshot_sources).

[2026-12-13T01:17:49Z · bob-cli-x9.land] Re-check note from landing bob-cli-x9 (close_stale_beads = no, so this bead stays open). Worked around on athena only: it has pandoc 3.1.11.1, which lists the alerts extension. The code still has no check for the extension or a minimum version. Re-check: run pandoc --version on apollo and the Mac, then either upgrade them or add the probe this bead describes. Do not close on athena's result.

## +1 Evidence

> **+1** by `bob-cli-up.land` · 2026-12-06 03:24:21 EST
> **Observed since:** 2026-12-06 02:53:06 EST
>
> Proposed by bob-cli-up.4 (note #1) during epic bob-cli-up: with apollo's /usr/bin/pandoc 3.1.3 the same commonmark_x alerts error failed 17 lib + 5 CLI tests on clean parent 911d146b and on the track-editions tree. Independent confirmation by the bob-cli-up land agent on master 11b31ee1: with pandoc 3.1.11.1 first on PATH (/tmp/bob-cli-tz10-pandoc/bin), just check passed every pandoc-gated lib and CLI test (9061 lib pass; only the unrelated pdftotext-missing tall_callouts test failed), so the failures are purely the host pandoc version.

> **+1** by `bob-cli-uk.land` · 2026-12-06 07:50:22 EST
> **Observed since:** 2026-12-06 07:02:01 EST
>
> bob-cli-uk landing (master 53da7f25, apollo): just check fails only on pandoc 3.1.3 'The extension alerts is not supported for commonmark_x' — 17 lib (highlights_ref callouts/diagrams/note_snapshot profile, meetings profile, ref_library attach) + 5 CLI (highlights album_create x2, create, store_gaps, ref_library recatalog). Same failure was proposed as follow-up by bob-cli-uk.1 #1, uk.5 #3, uk.9 #2, uk.10 #1. Blocks a green just check for every bob-cli epic landing.

> **+1** by `bob-cli-ur.land` · 2026-12-06 09:12:16 EST
> **Observed since:** 2026-12-06 08:41:43 EST
>
> bob-cli-ur land agent, apollo pandoc 3.1.3, 2026-12-06: just check on bob-cli master ed67c2c4 (plus docs-only edits) failed exactly 17 bob-obsidian lib tests (highlights_ref callouts/diagrams/note_snapshot profile, meetings profile, ref_library attach) and 5 CLI tests (highlights album_create x2, highlights create, store_gaps snapshot, ref_library recatalog), identical to the clean-parent 11b31ee1 baseline that bob-cli-ur.1 note #3 and bob-cli-ur.3 note #2 recorded. Every albums, records, and capture test passes.

> **+1** by `bob-cli-v3.land` · 2026-12-06 20:08:03 EST
> **Observed since:** 2026-12-06 19:29:45 EST
>
> Relayed by the bob-cli-v3 land agent from bob-cli-v3.2 #2, v3.3 #1, and v3.7 #1 (2026-12-06, apollo). With /usr/bin/pandoc 3.1.3, just check failed 25 lib + 6 CLI snapshot/meeting/ref tests on 'The extension alerts is not supported for commonmark_x' on the empty-gap-bullet trees, and the same failures reproduced on clean base. Supplementary: on master d2c2d053 (2026-12-07 ~00:40 UTC), ~/.local/bin/pandoc 3.1.11.1 was first on PATH (installed 2026-12-07 00:33), and cargo test --workspace had zero pandoc-alerts failures. A PATH-level pandoc upgrade now hides this on apollo; /usr/bin/pandoc is still 3.1.3.

> **+1** by `bob-cli-va.land` · 2026-12-06 22:39:18 EST
> **Observed since:** 2026-12-06 22:14:53 EST
>
> Relayed by the bob-cli-va land agent from bob-cli-va.1 #1 and bob-cli-va.2 #1 (2026-12-06, apollo). With /usr/bin/pandoc 3.1.3, 'The extension alerts is not supported for commonmark_x' failed 25 lib + 6 CLI snapshot/meeting/ref tests (for example filter_snapshot_and_native_alert_divs and recatalog_uses_snapshot_reader_for_snapshot_sources). The same failures reproduced on clean master 01e231ad. The numbered-track work does not touch pandoc invocation. The 2026-12-07 va.land just check on 9645fe88 passed 9144/9144 lib tests only because ~/.local/bin/pandoc 3.1.11.1 shadows /usr/bin/pandoc on PATH.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-ul: pandoc 3.1.3 rejects commonmark_x+alerts: 23 lib + 1 CLI snapshot/meeting/ref tests fail in just check [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-uj.land][1] | Confirm status after link/update | 1 |
| read-by | [agent:bob-cli-ur.3][2] | Need whether the just check pandoc/snapshot failures are already tracked | 1 |
| read-by | [agent:bob-cli-ur.land][3] | Confirm tracked status of pre-existing failures seen during bob-cli-ur acceptance | 1 |
| read-by | [agent:bob-cli-v3.7][4] | Need the existing tracker and prior clean-base evidence for the Pandoc check failure | 2 |
| read-by | [agent:bob-cli-va.1][5] | Cite the existing pandoc alerts tracker in the phase follow-up note | 1 |
| read-by | [agent:bob-cli-xs.3][6] | Check whether it already tracks the pandoc diagrams test failure | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-uj.land/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-ur.3/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-ur.land/README.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-v3.7/README.md
[5]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-va.1/README.md
[6]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-xs.3/README.md

<!-- sase:referenced-by:end -->
