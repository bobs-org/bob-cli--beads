# Bead: bob-cli-ev — bob gcal doctor prints the gog version as vv0.44.0

[Bead Pages](../README.md) / bob-cli-ev

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⨯ bug · **+1 reports:** +1
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.16l](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.16l/README.md) · **Size:** small
**Created:** 2026-10-31 10:57:48 EDT · **Closed:** 2026-11-17 11:07:24 EST

## Description

\## Bug

- **Location:** `src/native/gcal/doctor.rs:88 (gog check summary)`

Run `bob gcal doctor` on any host with gog installed. The gog row prints the version with a doubled `v`:

- athena: `✓ gog               vv0.44.0 · /home/bryan/bin/gog`
- Mac: `✓ gog               vv0.47.1 · /Users/bbugyi/bin/gog`

Root cause: `src/native/gcal/doctor.rs:88` formats `"v{version} · {}"`, but `Gog::version()` (`src/native/gcal/gog.rs:157`) returns gog's own version token, which already starts with `v` (`gog --version` → `v0.44.0 (cf42bb7c …)`). The `-f json` doctor summary carries the same string. docs/gcal.md § Doctor shows the intended `v0.44.0 · /opt/homebrew/bin/gog`.

Fix: drop the literal `v` prefix (or strip a leading `v` before formatting) and add a doctor test with a fake gog that reports `v0.44.0`.


Cosmetic only: human and JSON doctor output disagree with the documented `v0.44.0 · <path>` summary. No check result changes.

## Notes

[2026-11-17T16:07:24Z · 1dh] Obsolete: 809c0fc7 (2026-11-08) makes src/native/gcal/doctor.rs:66 call version.trim_start_matches('v'), so the gog version no longer prints as vv. Verified during 2026-11-17 bead triage.

## +1 Evidence

> **+1** by `bob-cli-hg.land` · 2026-11-06 17:47:58 EST
> **Observed since:** 2026-11-06 16:55:21 EST
>
> Gmail landing (bob-cli-hg.land) on master d5e49b17: the new src/native/gmail/doctor.rs copied the same "v{version} · {}" format, so bob gmail doctor printed '✓ gog vv0.44.0 · <path>' through real gog v0.44.0 (isolated throwaway client). The landing fixed only the Gmail copy (trim_start_matches('v') plus a fake-gog test with a v-prefixed version, tests/gmail_shell.rs doctor_prints_a_v_prefixed_gog_version_once); src/native/gcal/doctor.rs:59 still has the bug and can use the same one-line fix.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-ev: bob gcal doctor prints the gog version as vv0.44.0 [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-hg.land][1] | Check existing +1 reporters before corroborating from the Gmail landing | 2 |
| read-by | [agent:research.3b.cld][2] | Ranking open task beads; list JSON omitted these descriptions | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-hg.land/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.3b.cld/README.md

<!-- sase:referenced-by:end -->
