# Bead: bob-cli-5i — ref help snapshot still lists clip after the hidden-alias fold (masked by bob-cli-4j)

[Bead Pages](../README.md) / bob-cli-5i

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⚙ ci
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.research.0e.final` · **Size:** small
**Created:** 2026-10-07 12:57:43 EDT · **Closed:** 2026-10-07 14:59:55 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-3c][1] | just check must run the CLI target so a lib failure cannot mask it |
| related | [bead:bob-cli-4j][2] | 4j's lib failure masked 5i |
| related | [bead:bob-cli-52][3] | bob-cli-52 owns the separate ingest_characterizes_url_failure_modes CLI failure |

_Plus 1 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-3c/README.md
[2]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-4j/README.md
[3]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-52/README.md

<!-- sase:links:end -->

## Description

`cargo test --test cli help::ref_help_matches_grouped_snapshot -- --exact --test-threads=1` fails on master 65501f6 (two serial runs failed the same way on apollo, 2026-10-07). It compares `bob ref -h` with `tests/fixtures/help/ref-short.txt`. Line 11 of that fixture still lists `clip    Capture a web article URL into a Highlights intake PDF`. Commit 84a8a31 ("fold bob ref clip into bob ref create as hidden alias") removed `clip` from the `Highlights pipeline:` group list in `src/native/highlights_ref/cli.rs` but did not update the fixture. f4fb812, which added `jobs`, was the last commit to touch the fixture.

Root cause and fix: delete the stale `clip` line from `tests/fixtures/help/ref-short.txt`, then confirm that no other help fixture or doc still lists `clip` as a visible `bob ref` subcommand. The hidden alias must keep working.

Why no agent saw it: `just all` / `just test` run plain `cargo test`. That stops after the lib test binary fails deterministically on bob-cli-4j, so the `tests/cli` binary never runs. Running `cargo test --no-fail-fast` on 65501f6 gives 3177 passed and 4 failed: bob-cli-4j, this test, `highlights::create::ingest_characterizes_url_failure_modes` (bob-cli-52's landing tale owns that one), and `capture::r#ref::capture_url_with_markers_or_flags_stays_a_task`. That last one passes with `env -u DISPLAY`, so it is an environment issue: the session had an SSH-forwarded DISPLAY with no X server. Run the CLI target explicitly when verifying this fix.

---

\## CI failure

- **Node:** `tests/cli/help.rs::help::ref_help_matches_grouped_snapshot`

Two exact serial runs (--test-threads=1) on unchanged 65501f6 fail identically: the actual help no longer lists clip, while tests/fixtures/help/ref-short.txt line 11 still does. Commit 84a8a31 removed clip from the group list without updating the fixture.

## Notes

[2026-10-07T16:58:38Z · research.0e.final] RELATED (typed links rejected by bob-cli-21's artifact-link store): bob-cli-4j, whose deterministic lib failure stops plain cargo test before tests/cli runs, hiding this failure; bob-cli-3c, whose just check gate should run the CLI target, or use --no-fail-fast, so lib failures cannot mask it; bob-cli-52, whose landing tale owns the separate ingest_characterizes_url_failure_modes CLI failure.

[2026-10-07T18:59:55Z · bob-cli-5k.1] Verified on athena atop 6244ddd: ref_help_matches_grouped_snapshot passes; tests/fixtures/help/ref-short.txt no longer lists clip (fixed by 6244ddd); no other fixture or doc lists clip as a visible bob ref subcommand; hidden alias bob ref clip --help still renders create help. No code change needed.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-5i: ref help snapshot still lists clip after the hidden-alias fold (masked by bob-cli-4j) [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-5k.1][1] | red-tests phase: need 5i criteria | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-5k.1/README.md

<!-- sase:referenced-by:end -->
