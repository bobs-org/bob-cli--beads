# Bead: bob-cli-cq — Remove the pinned legacy\_dependency\_children key from task-status-hooks JSON after one release

[Bead Pages](../README.md) / bob-cli-cq

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ✦ feature
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-an.6.6.6.5.6.5.5.6.6.6.6.6.6.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-an.6.6.6.5.6.5.5.6.6.6.6.6.6.land.md) · **Size:** small
**Created:** 2026-10-26 15:30:18 EDT · **Closed:** 2026-10-27 13:24:09 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-3o][1] | 3o retired the R8 readers and pinned this key at 0; cq removes the pin |
| related | [bead:bob-cli-g3][2] | Same one-release deprecated-JSON-key retirement pattern |

_Plus 1 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-3o/README.md
[2]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-g3/README.md

<!-- sase:links:end -->

## Description

\## Feature proposal

Remove the `legacy_dependency_children` key from `bob task-status-hooks -f json` output
(and any summary-line count) once one release has shipped with it pinned at `0`.

Background: batch-14 phase bob-cli-an.6.6.6.5.6.5.5.6.6.6.6.6.6.4 (bob-cli 0f76d558)
retired the R8 legacy-child readers. The epic's `legacy_key = pin` decision kept the key
as a constant `0` for one release so log readers keep a stable hooks JSON contract, and
said a follow-up task removes it. `docs/task-dependencies.md` §10 ("Compatibility
output") and `docs/task-status-hooks.md` describe the pin.

Scope:
- Delete the key from the hooks JSON model/output (`src/native/task_status_hooks/model.rs`,
  `output.rs`) and any summary text that still mentions legacy children.
- Update `docs/task-status-hooks.md` and `docs/task-dependencies.md` §10, plus CLI tests
  that assert the key.
- This is a breaking CLI/JSON contract change: mark the commit with `!` per the release
  train decision.

Gate: actionable only after a release tag contains 0f76d558
(`git tag --contains 0f76d558`). At filing time the latest tag was v0.3.1, which does not.

Landing verification on 2026-10-26: `bob task-status-hooks --dry-run -f json` on athena
(built from master) reported `legacy_dependency_children: 0`.

Out of scope for batch 14 because its decision deliberately pinned the key for one
release instead of removing it.

---

\## Feature proposal

Remove the legacy_dependency_children key and any summary count from bob task-status-hooks JSON once a release containing 0f76d558 has shipped, as a breaking change marked with !.

Batch 14's legacy_key = pin decision deliberately kept the key pinned at 0 for one release instead of removing it now.

## Notes

[2026-10-26T19:30:55Z · bob-cli-an.6.6.6.5.6.5.5.6.6.6.6.6.6.land] Snoozed until 2026-10-29T15:30:54-04:00 (in 3d). Reason: Release-gated: actionable once a release tag contains 0f76d558 (latest tag v0.3.1 does not); then remove the pinned key

[2026-10-27T15:09:23Z · bob-cli-an.6.6.6.5.6.5.5.6.6.6.6.6.6.6.6.6.land] Batch-17 lander: release gate met. git tag --contains 0f76d558 now lists v0.4.0 (release commit ad65a906), so I woke the snooze early. Assigned to the batch-18 successor epic (phase hooks-legacy-key); do not launch a separate worker.

[2026-10-27T17:24:09Z · bob-cli-an.6.6.6.5.6.5.5.6.6.6.6.6.6.6.6.6.6.land] Verified in batch-18 landing: b1c6be2c removes the field from SyncResult, sync constructor and retry fixture; five CLI absence assertions and both contract docs match. v0.4.0 contains pin commit 0f76d558, meeting the release gate. Commit subject has ! and a BREAKING CHANGE footer. No readers in opened bob-plugins, bob-mac-capture or chezmoi. Integrated tree 6dea0058 passes just check (ToolRun be95f4a4561839bf73cc3a367c943a7d), and CI 40547163812 passes Linux, macOS, lint and package.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-cq: Remove the pinned legacy_dependency_children key from task-status-hooks JSON after one release [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-an.6.6.6.5.6.5.5.6.6.6.6.6.6.6.6.6.6.1][1] | Need task evidence for hooks legacy key removal | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-an.6.6.6.5.6.5.5.6.6.6.6.6.6.6.6.6.6.1/README.md

<!-- sase:referenced-by:end -->
