# Bead: bob-cli-xr.1 — Teach bob-host-currency to read commit-stamped versions

[Bead Pages](../README.md) / [bob-cli-xr](README.md) / bob-cli-xr.1

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.research.97.plan` · **Assignee:** `bob-cli-xr.1` · **Size:** small
**Created:** 2026-12-13 15:54:41 EST · **Closed:** 2026-12-13 16:09:03 EST
**Plan:** [202612/version\_identity.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/version_identity.md)

## Description

host-currency: parse stamped versions, answer --commit by ancestry, and add the tool's first offline test.

## Notes

[2026-12-13T21:08:46Z · bob-cli-xr.1] PROPOSED FOLLOW-UP: install_ui live PTY test test_real_cargo_install_transcript_uses_correct_phases_and_hides_chatter fails identically on the clean base tree (StopIteration on "compiling dependencies 87/235" frame); unrelated to host-currency, needs triage as a flaky/brittle transcript test -r recording pre-existing check-scripts failure found during phase verification

[2026-12-13T21:09:03Z · bob-cli-xr.1] host-currency parses all stamped rows (7-40 hex, dirty noted), answers --commit by ancestry (current/behind-naming-missing/unknown-with-fetch-hint), adjusted Required release header, updated --help, added scripts/dev/test_bob_host_currency.py (11 offline tests, fake ssh+timeout, temp git repos) wired into just check-scripts; all green except pre-existing install_ui live failure confirmed identical on base (recorded as follow-up)

## Dependencies

- **Blocks:** [bob-cli-xr.2](bob-cli-xr.2.md) ✓ · ⧖ 2026-12-13

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-xr.1](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-xr.1/README.md) | [bob-cli-xr.1](bob-cli-xr.1.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`290939f`](https://github.com/bobs-org/bob-cli/commit/290939f0f71f1a2cfdbb53dd3c73e86a6881962d) | feat(dev): add bob-host-currency with commit-ancestry version checks | [bob-cli-xr.1](bob-cli-xr.1.md) | 2026-12-13 16:10:31 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-xr.1][1] | need full notes | 3 |
| read-by | [agent:bob-cli-xr.land][2] | Need the child scope and notes | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-xr.1/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-xr.land/README.md

<!-- sase:referenced-by:end -->
