# Bead: bob-cli-12e — gotchas.md says bob-cli ships only through the release train, but Mac builds of master are now published too

[Bead Pages](../README.md) / bob-cli-12e

**Status:** ○ open · **Type:** ◆ task · **Task type:** ▤ memory
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-12a--code](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-12a.md) · **Size:** xsmall
**Created:** 2026-12-21 22:49:50 EST

## Description

`sase/memory/gotchas.md` opens with "bob-cli ships only through the scheduled release train". Since plan `plan:202612/mac_ci_install.md`, `.github/workflows/mac-build.yml` also publishes per-commit Mac builds of `master` to the rolling `mac-builds` prerelease, and `just install` downloads them on Apple silicon. Those builds are not versions, so the train rule still holds, but the always-loaded sentence now reads as false.

`decisions:bob-cli-releases-ride-a-daily-train` is already marked superseded in part for this wording, by `decisions:mac-bob-comes-from-ci-builds`. The approved plan did not authorize an edit to `gotchas.md`, because its validator does not accept an always-loaded note in a memory decision, and asked for this bead instead.

---

\## Memory update

- **Path:** `gotchas.md`

Say that versions of bob-cli ship only through the scheduled release train, add that the per-commit Mac builds in the mac-builds prerelease are not versions, and link [[decisions/mac-bob-comes-from-ci-builds]] next to the existing decision link. Then run sase memory init.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-12e: gotchas.md says bob-cli ships only through the release train, but Mac builds of master are now published too [open]"]
```
