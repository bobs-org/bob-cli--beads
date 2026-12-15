# Bead: bob-cli-n6 — macOS master CI: note\_catalog xlib tier and note\_goto vault\_root fail under the /var -\> /private/var temp symlink

[Bead Pages](../README.md) / bob-cli-n6

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⚙ ci
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-n5.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-n5.land.md) · **Size:** medium
**Created:** 2026-11-18 01:48:43 EST · **Closed:** 2026-11-18 18:08:36 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-kl][1] | Same red macos-latest master job; kl owns the setsid pipe-drain pair |
| related | [bead:bob-cli-l9][2] | Same red macos-latest master job; l9 owns the case-insensitive collision nodes, n6 the /var symlink path nodes |
| related | [bead:bob-cli-n9][3] | Compile timeout withheld the macOS regression verdict for the symlink fix |

_Plus 3 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-kl/README.md
[2]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-l9/README.md
[3]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-n9/README.md

<!-- sase:links:end -->

## Description

Found by the bob-cli-n5 land agent while re-triaging for the next backlog epic. Not caused by bob-cli-n5 or any active epic: the tests come from closed epics bob-cli-ly (7729a962, fc3d6eb4) and bob-cli-mb (430162f5).

Master's `test (macos-latest)` job fails three tests that pass on ubuntu, beyond the case-sensitivity nodes tracked in bob-cli-l9 and the setsid/pipe-drain pair in bob-cli-kl:

- `native::note_catalog::tests::golden_listed_set_and_canonical_order` (src/native/note_catalog/tests.rs:266): the macOS listed set includes `xlib/q.md`, which the golden expects to stay out of the listed set.
- `native::note_catalog::tests::shared_path_tiers_agree_with_the_living_walk` (tests.rs:347): `xlib/q.md` classifies `Living` on macOS but must be `Hidden`. `path_tier` in src/native/note_catalog/tiers.rs hides any path under `TierContext::library_roots`, so on macOS the `xlib` library root is apparently not derived for the temp vault.
- `capture::note_goto::capture_complete_note_goto_reports_shape_without_query` (tests/cli/capture/note_goto.rs:320): `note_goto.vault_root` is `/private/var/folders/.../vault` while the test expects the un-canonicalized `/var/folders/.../vault` (macOS `/var` is a symlink to `/private/var`).

The first two failed in run 44227364061 (2f14eef5); the golden one and note_goto also failed in run 43790156081 (fc3d6eb4). Likely shared cause: the macOS temp directory sits under a symlinked `/var`, so canonicalized and un-canonicalized vault roots diverge. That makes note_goto report the canonical root, and probably makes library-root derivation fail to strip the vault prefix. Decide per node whether the product should canonicalize consistently (a real bug for vaults reached through a symlink) or whether the test should compare canonical paths. Verify with `scripts/dev/macos-ci-check`, since Linux cannot reproduce this.

Impact: every completed master CI run is red or cancelled on macOS, so the release train has shipped nothing since v0.5.0 (2026-11-07).

---

\## CI failure

- **Node:** `native::note_catalog::tests::golden_listed_set_and_canonical_order; native::note_catalog::tests::shared_path_tiers_agree_with_the_living_walk; capture::note_goto::capture_complete_note_goto_reports_shape_without_query`

Fails on every completed macos-latest master run that reached the tests (43790156081 at fc3d6eb4, 44227364061 at 2f14eef5) with identical path assertions, and passes on ubuntu; the assertions compare filesystem paths/tier results, not timing.

## Notes

[2026-11-18T23:08:36Z · bob-cli-n7.land--a] Closed on exact-tree evidence: Linux job 135170175253 and macOS job 135170175416 in run 44408541155 at snapshot 2dfbcb85d861f5f73ef6da8b059f7e6b25651ade both pass golden_listed_set_and_canonical_order, shared_path_tiers_agree_with_the_living_walk, symlinked_vault_root_keeps_library_tiers_hidden, and capture_complete_note_goto_reports_shape_without_query. The complete Linux and macOS test steps passed.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-n6: macOS master CI: note_catalog xlib tier and note_goto vault_root fail under the /var -&gt; /private/var temp symlink [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-n5.land][1] | Confirm links and status after creation | 1 |
| read-by | [agent:bob-cli-n7.land][2] | Confirm source task status for n7 landing verification | 1 |
| read-by | [agent:bob-cli-n7.land--a][2] | Verify exact Linux and macOS proof for the symlink path repair | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-n5.land.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-n7.land.md

<!-- sase:referenced-by:end -->
