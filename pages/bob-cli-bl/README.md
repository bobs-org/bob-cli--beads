# Bead: bob-cli-bl — bob panics (exit 101) on EPIPE when a reader closes its stdout pipe early, e.g. bob stats -f json \| head

[Bead Pages](../README.md) / bob-cli-bl

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.research.2f.cld` · **Size:** small
**Created:** 2026-10-24 15:15:01 EDT · **Closed:** 2026-10-25 09:57:38 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-2m][1] | Also a broken-pipe panic, but in a test helper writing a child's stdin; different root cause, adjacent symptom |

_Plus 2 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-2m/README.md

<!-- sase:links:end -->

## Description

`bob` never restores default SIGPIPE handling and has no `BrokenPipe` handling anywhere in `src/` (grep for `SIGPIPE|BrokenPipe` is empty). Rust's runtime ignores SIGPIPE, so when a reader closes the pipe early, the next `print!`/`println!` returns EPIPE and std panics.

Root cause (confident): `src/native/stats/cli.rs:171-173` writes the report with `print!`/`println!`. Any `bob` subcommand whose stdout exceeds the pipe buffer (~64 KB) is affected. `bob stats -f json` (80–335 KB) reproduces it reliably. `bob plan -f json` (3 KB) does not, because its write completes before `head` exits.

Fix options: restore `SIGPIPE` to `SIG_DFL` at the start of `main` on unix, or route stdout writes through a helper that treats `ErrorKind::BrokenPipe` as a clean exit 0. Either way, add a regression test that pipes `bob stats -f json` into a reader that closes after 1 byte and asserts no panic text on stderr.

Found by research agent cld while measuring `bob stats` for the daily-note Day stats strip research (`research:202610/daily_note_day_stats_strip__cld.md`, §10).

---

\## Bug

- **Location:** `src/native/stats/cli.rs:171-173 (print!/println! of the report); no SIGPIPE/BrokenPipe handling in src/`

bob stats -f json -r 7d | head -c 10  # stderr: thread 'main' panicked ... failed printing to stdout: Broken pipe (os error 32); exit 101

Cosmetic but noisy: shell pipelines into head/jq-on-error/python print a panic and exit 101; the Obsidian plugin is unaffected because execFile reads all output.

## Notes

[2026-10-25T13:57:38Z · bob-cli-an.6.6.6.5.6.5.5.6.land] Baseline 6292c35b introduced two defects: silent hook for all panics (empty non-EPIPE branch + resume_unwind never runs hook, so unrelated panics exit 101 with no message; thread panics also silenced) and usage-error BrokenPipe mapped to 0 in route_help and run_bob_with_args. Fix: factored run_with_quiet_epipe in src/runner.rs that delegates non-EPIPE to previous hook at panic time and maps only EPIPE print panics to 0; changed both BrokenPipe branches to return clap exit_code (help/version stay 0, usage stays 2); applied same BrokenPipe-quiet-but-keep-exit-code guard to all native print_clap_error paths (notably stats/cli.rs, required for stats --bogus-flag). Tests: 10 lib runner tests green (3 new re-exec guard probes), 3 epipe CLI tests green (1 existing + 2 new closed-pipe usage/help), just check green. Hand checks on rebuilt CARGO_TARGET_DIR bob: stats -f json | head -c 10 pipefail 0 empty stderr; --help | head -c 1 0 empty stderr; (sleep 0.3; bob bogus-subcommand 2>&1)|true 2; (sleep 0.3; bob stats --bogus-flag 2>&1)|true 2.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-bl: bob panics (exit 101) on EPIPE when a reader closes its stdout pipe early, e.g. bob stats -f json | head [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-an.6.6.6.5.6.5.5.6.1][1] | Need defect details for epipe phase | 1 |
| read-by | [agent:bob-cli-an.6.6.6.5.6.5.5.land][2] | Scope batch-9 successor phases for bo, 8q, and bl | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-an.6.6.6.5.6.5.5.6.1/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-an.6.6.6.5.6.5.5.land.md

<!-- sase:referenced-by:end -->
