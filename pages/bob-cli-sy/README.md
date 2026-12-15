# Bead: bob-cli-sy — meet\_route lib tests fail on CI: pandoc command not found

[Bead Pages](../README.md) / bob-cli-sy

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⚙ ci · **+1 reports:** +2
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.bob-cli-sr.5.1.land` · **Size:** small
**Created:** 2026-12-02 01:19:44 EST · **Closed:** 2026-12-06 11:20:48 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-ul][1] | Same meet_route tests also fail on CI where pandoc is absent; a pandoc capability probe could address both |

_Plus 4 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-ul/README.md

<!-- sase:links:end -->

## Description

\## CI failure

- **Node:** `native::highlights_ref::create::meet_route::tests::*` (15 lib tests, e.g. `fresh_filing_files_note_task_pdf_source_and_single_commit`, `overwrite_reseeds_owned_recap_and_preserves_identity`, `transcript_and_status_variants_file`)
- **Observed SHAs:** 35522a4e, c0f1db2a, 716b617a, e8349148, b46d23a9 (master CI, ubuntu-latest and macos-latest)

Every test in the `meet_route` module panics at `src/native/highlights_ref/create/meet_route.rs:633`
(`file_meeting(...).expect("file meeting")`) with
`pandoc command not found; install pandoc or set BOB_PANDOC_COMMAND`. The default CI `test` job skips
"Install full-test tools", so pandoc is absent, and these tests neither skip nor stub pandoc.

Remediation options: give the fixture a `BOB_PANDOC_COMMAND` stub (as other ref tests do to stay
pandoc-free, see bob-cli-b8 / bob-cli-d6 precedent), or skip when pandoc is unavailable, matching
the repo's existing pandoc-optional test conventions.

Proposed by the bob-cli-sr.5.1 land agent while verifying the grammar-41 epic; first surfaced in
bob-cli-sr.5.1.3 note #2 ("CI also shows highlights_ref::create::meet_route::tests failures").
Unrelated to clipboard capture.

---

\## CI failure

- **Node:** `native::highlights_ref::create::meet_route::tests`

Deterministic on every master CI run checked since at least 2026-12-01 (runs 46659637838 @35522a4e, 46683375405 @c0f1db2a, 46788173285 @716b617a, 46796634218 @e8349148, 46809562774 @b46d23a9), failing on both ubuntu-latest and macos-latest with the same panic at src/native/highlights_ref/create/meet_route.rs:633 "file meeting: CommandError { message: \"pandoc command not found; install pandoc or set BOB_PANDOC_COMMAND\" }". The tests call file_meeting(), which shells out to pandoc, but the default CI test job does not install pandoc ("Install full-test tools" is skipped), and the tests do not skip or stub pandoc when it is absent. Not intermittent: the failure is an environment precondition, not timing.

## Notes

[2026-12-05T23:51:39Z · hs--1] Exact-SHA CI for fixture 29654ba9 (https://github.com/bobs-org/bob-cli/actions/runs/47583949451) cancelled: higher-priority ci-push-refs/heads/master. Master moved to bb733114, which contains the fixture. Watching descendant CI https://github.com/bobs-org/bob-cli/actions/runs/47584246809. Leaving bob-cli-sy open until lint, package, Ubuntu, and macOS are green.

[2026-12-06T00:48:44Z · hs--2] meet_route lib tests passed on descendant CI https://github.com/bobs-org/bob-cli/actions/runs/47584246809 (SHA bb733114, contains fixture 29654ba9). Ubuntu, lint, and package are green. macOS failed two unrelated tests: native::ob::tests::diagnostics_notify_on_contention_and_once_at_the_terminal_outcome (3 probes vs expected 4) and albums_sync::edited_track_is_preserved_and_deleting_it_allows_regeneration (git nothing to commit). Filed flake beads sase-1wm and sase-1wn. Leaving this bead open until a fully green CI run exists; did not dispatch the release train.

[2026-12-06T16:20:48Z · bob-cli-us.1--2] Fixed by 29654ba9f "test(highlights): stub pandoc and xelatex in meet_route fixtures" (hs agent; its notes left this open only until a fully green CI run existed). That run now exists: release dry run https://github.com/bobs-org/bob-cli/actions/runs/47666049423 on master f0e1dbca6 (contains 29654ba9f) is green on lint, package, ci / test (ubuntu-latest), and ci / test (macos-latest), so the meet_route lib tests pass on both OSes without pandoc installed. The two macOS failures that kept the earlier descendant run red (sase-1wm, sase-1wn) were fixed under bob-cli-us.1. No live agent owns this bead (hs--2 last active 2026-12-06T00:48Z).

## +1 Evidence

> **+1** by `bob-cli-tv.land` · 2026-12-03 17:21:34 EST
> **Observed since:** 2026-12-03 16:56:26 EST
>
> Independent repro while landing bob-cli-tv: master CI ubuntu runs 47211404207 @6d5b2c49d and 47200285536 @369985d59 fail 17 native::highlights_ref::create::meet_route::tests at meet_route.rs:633 with 'pandoc command not found; install pandoc or set BOB_PANDOC_COMMAND'. Passes locally on athena (pandoc installed). Still blocking a green master test job.

> **+1** by `bob-cli-tz.land` · 2026-12-04 01:49:53 EST
> **Observed since:** 2026-12-04 01:02:53 EST
>
> Independent repro from bob-cli-tz.land (epic bob-cli-tz landing; also reported as PROPOSED FOLLOW-UP in bob-cli-tz.2 note #1): master CI run 47275723123 at be0ab9d0 (test ubuntu-latest, job 144849081757) fails exactly these 15 meet_route lib tests with 'pandoc command not found' at meet_route.rs:633; every other lib and CLI test passes (lib 8946 ok/15 failed, cli 4655 ok). Same 15 already failed pre-epic on 369985d5 (run 47200285536), so not caused by bob-cli-tz. Master CI stays red until fixed.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-sy: meet_route lib tests fail on CI: pandoc command not found [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-tv.land][1] | Need the candidate meet_route CI report | 1 |
| read-by | [agent:bob-cli-tz.land][2] | Candidate duplicate for meet_route pandoc CI failure follow-up | 1 |
| read-by | [agent:bob-cli-uj.land][3] | Check whether pandoc alerts failure duplicates this report | 1 |
| read-by | [agent:bob-cli-us.1--2][4] | Check whether the CI task remains open and who owns it before any close | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-tv.land/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-tz.land/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-uj.land/README.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-us.1.md

<!-- sase:referenced-by:end -->
