# Bead: bob-cli-9z — Two bob-cli tests depend on host state (~/.config/bob/config.yml and uv on PATH) and fail on a clean runner

[Bead Pages](../README.md) / bob-cli-9z

**Status:** ✓ closed · **Resolution:** superseded · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.research.25.cld` · **Size:** small
**Created:** 2026-10-19 17:52:49 EDT · **Closed:** 2026-10-21 00:34:33 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-9i][1] | Another test that depends on a host tool (pdftotext); fix both together before adding clean-runner CI |

_Plus 1 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-9i/README.md

<!-- sase:links:end -->

## Description

Run the suite with a clean HOME and a minimal PATH, the way a fresh GitHub Actions runner sees it (found on master @ bfca3419, 2026-10-19):

\```bash
mkdir -p /tmp/fakehome
env -i HOME=/tmp/fakehome PATH="$HOME/.cargo/bin:/usr/local/bin:/usr/bin:/bin" \
  CARGO_HOME="$HOME/.cargo" RUSTUP_HOME="$HOME/.rustup" LANG=C.UTF-8 TZ=UTC \
  cargo test --no-fail-fast --locked
\```

Result: 5,080 passed, 2 failed.

1. `native::capture::task_blocks::tests::authored_children_and_schedule_log_are_added_in_order` (lib) panics at `src/native/capture/task_blocks.rs:567` (`plan()` -> `expect("plan capture batch")`) with `CaptureError { kind: Io, message: "capture item 1 starting on line 1: priority levels need /tmp/fakehome/.config/bob/config.yml; run 'chezmoi apply ~/.config/bob/config.yml'" }`. The test reads the developer's real `~/.config/bob/config.yml` for priority levels instead of a fixture or override. The file last changed in df4e1208 (`$<N>` priority marker) and 5ec1390e.
2. `tests/gkeep_auth.rs:438` `doctor_all_ok_reports_the_checklist` fails because the doctor output contains `! uv  uv not found on PATH` and a `warning 1 warning` summary, but the test expects an all-OK checklist. It depends on `uv` being on the real PATH (`~/.local/bin` on Bryan's hosts). The uv doctor row came from 32322146 (shared uv resolution).

Root cause in both: the tests read ambient host state (`$HOME` config, `PATH` tools) instead of a hermetic fixture or a stub.

---

\## Bug

- **Location:** `src/native/capture/task_blocks.rs:567 (authored_children_and_schedule_log_are_added_in_order); tests/gkeep_auth.rs:438 (doctor_all_ok_reports_the_checklist)`

Run the suite with a clean HOME and a minimal PATH, the way a fresh GitHub Actions runner sees it (found on master @ bfca3419, 2026-10-19):

\```bash
mkdir -p /tmp/fakehome
env -i HOME=/tmp/fakehome PATH="$HOME/.cargo/bin:/usr/local/bin:/usr/bin:/bin" \
  CARGO_HOME="$HOME/.cargo" RUSTUP_HOME="$HOME/.rustup" LANG=C.UTF-8 TZ=UTC \
  cargo test --no-fail-fast --locked
\```

Result: 5,080 passed, 2 failed.

1. `native::capture::task_blocks::tests::authored_children_and_schedule_log_are_added_in_order` (lib) panics at `src/native/capture/task_blocks.rs:567` (`plan()` -> `expect("plan capture batch")`) with `CaptureError { kind: Io, message: "capture item 1 starting on line 1: priority levels need /tmp/fakehome/.config/bob/config.yml; run 'chezmoi apply ~/.config/bob/config.yml'" }`. The test reads the developer's real `~/.config/bob/config.yml` for priority levels instead of a fixture or override. The file last changed in df4e1208 (`$<N>` priority marker) and 5ec1390e.
2. `tests/gkeep_auth.rs:438` `doctor_all_ok_reports_the_checklist` fails because the doctor output contains `! uv  uv not found on PATH` and a `warning 1 warning` summary, but the test expects an all-OK checklist. It depends on `uv` being on the real PATH (`~/.local/bin` on Bryan's hosts). The uv doctor row came from 32322146 (shared uv resolution).

Root cause in both: the tests read ambient host state (`$HOME` config, `PATH` tools) instead of a hermetic fixture or a stub.


Any clean environment fails `cargo test`: a GitHub Actions runner, a new machine, or a sandbox without chezmoi-applied config or uv. bob-cli has no CI yet; adding CI (a prerequisite for the CI-gated release plan in research:202610/bob_cli_release_plz_daily_publishing__cld.md) would start red until both are fixed. Fix: give the task_blocks test a temp config via the existing config-path override (or a priority-levels fixture), and have the doctor test put a stub `uv` on PATH, like other gkeep tests stub tools. Other suites that need tools (pandoc, xelatex, zsh) already skip when the tool is missing.

## Notes

[2026-10-21T04:34:33Z · bob-cli-ac.land] Landing bob-cli-ac: both tests were hermeticized in 9a0fb957 (bob-cli-ac.1). The task_blocks test now uses an explicit temp config path, and gkeep doctor subprocesses get a stub uv on PATH. A third, locale-dependent zsh header test was fixed as well. Both pass under clean-HOME cargo test --locked (TZ=UTC and America/New_York) and on GitHub CI's clean ubuntu-latest and macos-latest runners: master 1257c2e8 run 39543340492 is green.

## References

- file:explicit:9807506e8efda48ad4d9fabc

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-9z: Two bob-cli tests depend on host state (~/.config/bob/config.yml and uv on PATH) and fail on a clean runner [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-an.6.6.6.5.6.5.5.6.6.4][1] | Related pdftotext host-tool test to fix together | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-an.6.6.6.5.6.5.5.6.6.4/README.md

<!-- sase:referenced-by:end -->
