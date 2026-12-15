# Bead: bob-cli-ah — Switch reader install docs to crates.io after the first bob-obsidian publish

[Bead Pages](../README.md) / bob-cli-ah

**Status:** ◈ snoozed · **Type:** ◆ task · **Task type:** ✦ feature
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.bob-cli-ac.land` · **Size:** small
**Created:** 2026-10-21 00:32:44 EDT

## Snooze

> **Until:** 2026-11-04 00:34:17 EST
> **Snoozed by:** `bob-cli-ac.land` · 2026-10-21 00:34:17 EDT
>
> Waits on Bryan's manual first crates.io publish after the 1-2 week git_only rehearsal; wake early if go-live happens sooner

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-ac][1] | Release-train epic whose go-live procedure (publish-to-crates-io.md step 7) this task completes |

_Plus 2 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-ac/README.md

<!-- sase:links:end -->

## Description

After Bryan's first manual crates.io publish of `bob-obsidian` (the go-live steps in
`docs/develop/releases/publish-to-crates-io.md`, step 7 "Update reader install
instructions"), switch the reader install docs from Git/GitHub-Release installs to the
registry: `cargo install bob-obsidian --locked` (and `cargo binstall bob-obsidian` for the
prebuilt archives). Files that currently describe the pre-registry state:
`README.md`, `docs/start/install.md`, `docs/completion.md`,
`docs/guides/install-everything.md`, `docs/guides/install-a-tagged-release.md`, and
`docs/reference/releases.md` (its "crates.io status: not yet published" row). Keep the
Git install as the "track HEAD" alternative, keep `cargo install bob-cli` warnings
(unrelated crate), and run `just docs-gen` then `just docs-check`.
Proposed by bob-cli-ac.8 (PROPOSED FOLLOW-UP note #2) during the release-train epic
bob-cli-ac.

---

\## Feature proposal

After Bryan's first manual crates.io publish of `bob-obsidian` (the go-live steps in
`docs/develop/releases/publish-to-crates-io.md`, step 7 "Update reader install
instructions"), switch the reader install docs from Git/GitHub-Release installs to the
registry: `cargo install bob-obsidian --locked` (and `cargo binstall bob-obsidian` for the
prebuilt archives). Files that currently describe the pre-registry state:
`README.md`, `docs/start/install.md`, `docs/completion.md`,
`docs/guides/install-everything.md`, `docs/guides/install-a-tagged-release.md`, and
`docs/reference/releases.md` (its "crates.io status: not yet published" row). Keep the
Git install as the "track HEAD" alternative, keep `cargo install bob-cli` warnings
(unrelated crate), and run `just docs-gen` then `just docs-check`.
Proposed by bob-cli-ac.8 (PROPOSED FOLLOW-UP note #2) during the release-train epic
bob-cli-ac.


It cannot start until the crate is live on crates.io, a manual step only Bryan can take,
so it is outside the release-train epic. It is the reader-docs half of that go-live.

## Notes

[2026-10-21T04:34:17Z · bob-cli-ac.land] Snoozed until 2026-11-04T00:34:17-05:00 (in 14d). Reason: Waits on Bryan's manual first crates.io publish after the 1-2 week git_only rehearsal; wake early if go-live happens sooner

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-ah: Switch reader install docs to crates.io after the first bob-obsidian publish [snoozed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-an.6.land][1] | Lander bob-cli-an.6 obsolescence sweep | 1 |
| read-by | [agent:bob-cli-xr.land][2] | Candidate duplicate for a bob-cli-xr proposed follow-up | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-an.6.land.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-xr.land/README.md

<!-- sase:referenced-by:end -->
