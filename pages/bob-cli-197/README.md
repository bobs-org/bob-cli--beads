# Bead: bob-cli-197 — bob-obsidian package is days away from CI's 9 MiB limit, which would stop releases again

[Bead Pages](../README.md) / bob-cli-197

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.bob-cli-196](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-196/README.md) · **Size:** large
**Created:** 2026-12-27 23:15:30 EST

## Description

`tools/release/package_check.py` fails above 9 MiB (9,437,184 bytes). The `bob-obsidian` package measured 9,113,299 bytes at 7aece5868 on 2026-12-28 (CI run 52220761535, job `package`), so 323,885 bytes are left.

It is growing quickly. Sizes from the `package` job on master:

- 2026-12-22 d28bf06f2: 8,422,896
- 2026-12-24 bc3e99733: 8,923,288
- 2026-12-26 e72c21618: 8,969,705
- 2026-12-28 7aece5868: 9,113,299

That is about 60 KB a day since December 24 and about 130 KB a day since December 22, so the limit is roughly 2 to 6 days away. Once it is passed, the `package` job fails and the release train cannot ship. This already happened around 2026-12-21, at 9,437,924 bytes. bob-cli-125.1.1 then removed test-only files.

There is little left to trim that way. By compressed size, about 15% is `src/native/highlights_ref` and about 16% is the two capture modules.

Options to weigh: treat the limit as a warning while `git_only = true`, because GitHub Releases have no 10 MiB cap; find more files that need not ship; or let bob-cli-13j's crate split carry it. The 10 MiB crates.io cap is real once bob-cli publishes there. See `docs/develop/releases/keep-the-package-under-the-size-cap.md`.

---

\## Bug

- **Location:** `tools/release/package_check.py (FAIL_BYTES)`

Read the package job of CI run 52220761535, or run just package-check and compare the bob-obsidian size with 9,437,184 bytes.

The package job fails, so the release train cannot ship until the package is smaller or the limit changes.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-197: bob-obsidian package is days away from CI's 9 MiB limit, which would stop releases again [open]"]
```
