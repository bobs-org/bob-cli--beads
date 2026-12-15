# Bead: bob-cli-xp — Release train's full Ubuntu CI job sometimes hangs until its 45-minute limit

[Bead Pages](../README.md) / bob-cli-xp

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ≈ flake
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-x9.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-x9.land.md) · **Size:** large
**Created:** 2026-12-12 20:16:29 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-v1][1] | Both concern whether the daily release train can ship |

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-v1/README.md

<!-- sase:links:end -->

## Description

Found by the bob-cli-x9 land agent while confirming that the release train gets past its CI gate. Not caused by that epic: the first hang was on 9ce4b7f3, before it started.

The release train's full CI (`full: true`, which adds pandoc, TeX Live, poppler, and zsh) sometimes hangs in the Ubuntu job's `Run tests` step until the 45-minute limit. The release then cannot ship.

**What is known**
- Both hung jobs ended 55 minutes after they started, 10 minutes past the limit. Their `Run tests` step never recorded an end, and GitHub has no log for either job (BlobNotFound). That suggests the runner itself stopped responding, for example from memory or disk exhaustion, and not only one stuck test.
- Ordinary CI, without the extra tools, finishes the whole Ubuntu job in 12 to 17 minutes.

**What to do.** Run the full job on a `ci/full/**` branch with a per-binary timeout, periodic `free`/`df`/`ps` output, and a step limit below the job limit so the log survives. Then fix the cause; do not only raise the limit. Suspects to check first are the tests that only run when pandoc and xelatex are present.

Related: bob-cli-v1 (when the train is dispatched).

---

\## Flake report

- **Test:** `.github/workflows/ci.yml::test(ubuntu-latest,full)
`
- **Repro:** `gh workflow run / push to ci/full/** (full: true); 2 of the 8 full Ubuntu jobs checked
`

"The job has exceeded the maximum execution time of 45m0s":
- Release run 48913216365 on 9ce4b7f3 (2026-12-12 01:30 UTC): Ubuntu hung. Release run 48926996429 on the same commit, about two hours later, finished its Ubuntu tests in 19 minutes.
- Release run 49043841581 on b2439dd3 (2026-12-13 00:07 UTC): Ubuntu hung. Ordinary CI run 49038139423 on the same commit passed on Ubuntu and macOS.
The six other full Ubuntu jobs checked since 2026-12-07 took 17 to 20 minutes.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-xp: Release train's full Ubuntu CI job sometimes hangs until its 45-minute limit [ready]"]
```
