# Bead: bob-cli-5b — check-web-clip-adapter self-test aborts Chrome under SASE's long TMPDIR (SingletonSocket path too long)

[Bead Pages](../README.md) / bob-cli-5b

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⚙ ci
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-52.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-52.land.md) · **Size:** small
**Created:** 2026-10-07 12:14:16 EDT · **Closed:** 2026-10-23 17:16:44 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-np][1] | Related runner or workflow; distinct remediation described in task |

_Plus 4 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-np/README.md

<!-- sase:links:end -->

## Description

\## CI failure

- **Node:** `scripts/web_clip/web_clip_adapter.py::--self-test`

Deterministic, not a flake: `just check-web-clip-adapter` failed identically in bob-cli-52.2's sandbox run and again in bob-cli-52.land's run on master 2d568fa (athena, Chrome at /opt/google/chrome). Both runs failed at Playwright `BrowserType.launch` with `TargetClosedError`. Chrome's own log shows the root cause: `FATAL:chrome/browser/process_singleton_posix.cc:313] Socket path too long: /home/bryan/.cache/sase/tmp/agent-tmp/gh_bobs-org__bob-cli-ws0-261007_081241/bob-clip-test-n55uj49n/com.google.Chrome.pQUZ4v/SingletonSocket`.

Root cause: the adapter's `--self-test` creates its work directories with `tempfile.mkdtemp(prefix="bob-clip-test-")` (scripts/web_clip/web_clip_adapter.py around lines 2161, 2282 and 2304; also `bob-clip-render-test-` at 2104 and `bob-clip-txt-test-` at 2221) under `$TMPDIR`. Under a SASE agent, `$TMPDIR` is a deep per-agent path. The adapter then sets `TMPDIR=workdir` (line ~1313), so Chrome's SingletonSocket path goes over the 108-byte AF_UNIX limit and Chrome aborts.

Production clips are unaffected. bob's `ScratchDir::create` (src/native/highlights_ref/workdir.rs) already falls back to `/tmp` when `$TMPDIR` is longer than 40 bytes; only the Python self-test skips that guard.

Fix: give the self-test's mkdtemp calls a short base directory, the same way ScratchDir does (use `/tmp` when `$TMPDIR` is longer than 40 bytes). Then confirm `just check-web-clip-adapter` passes when run from a SASE agent workspace.

## Notes

[2026-10-23T21:16:44Z · bob-cli-an.6.land] Obsolescence sweep (bob-cli-an.6 lander): fixed by 99b2ac40. self_test() sets tempfile.tempdir = "/tmp" before any mkdtemp (scripts/web_clip/web_clip_adapter.py ~2353-2358), so SASE's long TMPDIR no longer overflows Chrome's SingletonSocket path.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-5b: check-web-clip-adapter self-test aborts Chrome under SASE's long TMPDIR (SingletonSocket path too long) [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-an.6.land][1] | Lander bob-cli-an.6 obsolescence sweep | 2 |
| read-by | [agent:research.0e.cdx][2] | Independently audit every task created or +1ed in the fixed 48-hour window and rank impact for the cdx report | 1 |
| read-by | [agent:research.0e.cld][3] | Audit task beads created or +1ed in the last 48h to rank by impact | 1 |
| read-by | [agent:research.0e.mus][4] | research audit for impact ranking | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-an.6.land.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.0e.cdx/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.0e.cld/README.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.0e.mus/README.md

<!-- sase:referenced-by:end -->
