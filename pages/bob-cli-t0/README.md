# Bead: bob-cli-t0 — Type-lead expansion commits are red: Mac build error in applyTypeExpansionTab and rustfmt diff in complete\_task\_types.rs

[Bead Pages](../README.md) / bob-cli-t0

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ⚙ ci
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.h5` · **Size:** small
**Created:** 2026-12-02 08:17:12 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-sz.2][1] | Mac phase must pass macOS CI on a master that currently fails to compile at 54b02898 |

_Plus 3 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-sz/bob-cli-sz.2.md

<!-- sase:links:end -->

## Description

Both halves of `plan:202612/type_expansion_types_the_lead.md` landed at 07:14 EST on 2026-12-02. CI is red on both commits.

\## 1. bob-mac-capture 54b02898 does not compile (macOS CI run 46879130990, job "macOS 26 SwiftPM")

\```
Sources/BobMacCapture/CapturePanelModel.swift:4642:13: error: cannot assign to property: 'arm' is a 'let' constant
Sources/BobMacCapture/CapturePanelModel.swift:4643:13: (same)
Sources/BobMacCapture/CapturePanelModel.swift:4644:13: (same)
\```

Root cause: `applyTypeExpansionTab()` binds `guard let arm = typeExpansionArm, ...` and later mutates `arm.leadAppliedDraft`, `arm.leadAppliedCaretUTF16`, and `arm.leadApplied`. `TypeExpansionArm` is a struct, so the binding must be `guard var arm`. Check the other new arm-mutating sites from 54b02898 for the same pattern, then rerun `Scripts/macos-ci-check` and watch the exact-SHA macOS run to green.

Impact: the shipped type-lead fix cannot build, and `bob-cli-sz.2` (Mac phase of the Go To/`/` alias epic) starts from a master that fails its required macOS gate.

\## 2. bob-cli 3acab485 adds rustfmt diffs (lint job, CI run 46879112088)

`cargo fmt --check` reports diffs in `tests/cli/capture/complete_task_types.rs:178` and `:194` (the new `#w`/`#b` lead contract test: `.as_u64().expect(...) as usize` wrapping). Reproduced locally on 3acab485 with `cargo fmt --check -- tests/cli/capture/complete_task_types.rs`. The fix is `just fmt`.

Other bob-cli failures on the same run predate 3acab485 and are out of scope here (meet_route → bob-cli-sy; clippy → bob-cli-sb; rewrite/alias_tip backslash tests → noted on bob-cli-sz).

---

\## CI failure

- **Node:** `BobMacCapture build: Sources/BobMacCapture/CapturePanelModel.swift:4642 (applyTypeExpansionTab)`

Deterministic Swift compile error (assigning through a guard-let struct binding) and a deterministic rustfmt diff reproduced locally; neither can pass on rerun.

## Notes

[2026-12-02T19:09:03Z · ha.w0--code] 🔒 t0-note.txt -n

[2026-12-03T14:20:08Z · bob-cli-tk.1] Status check (bob-cli-tk.1, 2026-12-03): neither half reproduces. rustfmt half: 15eadfba is on bob-cli master and 'just fmt' passes on master plus the tk.1 change. Mac compile half: 0c099dc0 is an ancestor of bob-mac-capture origin/master, and Mac master CI was green at 22e0d5e2 (2026-12-03T12:40Z; the later b05e8c2f run failed for an unrelated reason). Left open per plan:202612/slash_goto_dot_hash_alias.md; its owner decides closure.

[2026-12-13T01:17:34Z · bob-cli-x9.land] Re-check note from landing bob-cli-x9 (close_stale_beads = no, so this bead stays open). Looks fixed: bob-mac-capture 0c099dc0 and bob-cli 15eadfba are both on master, and macOS CI passed on bob-mac-capture ca8f86cf (run 49018336938). Re-check: nothing beyond those results. The audit's other commit for this bead, bob-plugins 2b335af0, belongs to bob-cli-np.

## Attachments

- 🔒 t0-note.txt · text/plain · 563 bytes (private attachment)

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-t0: Type-lead expansion commits are red: Mac build error in applyTypeExpansionTab and rustfmt diff in complete_task_types.rs [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-tk.1][1] | Plan step 13 asks for a status note on whether bob-cli-t0's halves still reproduce | 1 |
| read-by | [agent:bob-cli-tk.land][2] | Confirm tk.1 added the plan-step-13 status note | 2 |
| read-by | [agent:h5][3] | Verify link and status after timed-out update | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-tk.1/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-tk.land/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.h5.md

<!-- sase:referenced-by:end -->
