# Bead: bob-cli-tk.2 — Mac Capture: item-start \`.\` opens the type menu with its escapes

[Bead Pages](../README.md) / [bob-cli-tk](README.md) / bob-cli-tk.2

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.1jd](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.1jd.md) · **Assignee:** `bob-cli-tk.2` · **Size:** medium
**Created:** 2026-12-03 06:42:52 EST · **Closed:** 2026-12-03 11:46:54 EST
**Plan:** [202612/slash\_goto\_dot\_hash\_alias.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/slash_goto_dot_hash_alias.md)

## Description

mac_capture: arm the item-start restore from bob's echoed alias key, keep the fast `..` literal after `#`, regenerate fixtures, rework alias tests and mounted docs, and land through macOS CI.

## Notes

[2026-12-03T14:55:51Z · bob-cli-tk.2] Correction to tk.1 note #1: Mac commit fde82116 (open Go To with backslash) is from 2026-11-04 and was reversed by later commits (df08e6f5 et al.); Mac origin/master b05e8c2f still opens Go To on a blank / and // with Notes, so there was no backslash Go To to revert here. The Mac master did hardcode the grammar-41 item-start backslash restore arm; this phase generalizes it to bob's echoed alias.key. Verified so far (uncommitted, bob-mac-capture on b05e8c2f): just portable-check green (3049 tests); scratch bundle.sh + Scripts/typecheck-tests.sh green on the mac (all 4 test targets); bob-cli just docs-check green with BOB_DOCS_BOB_MAC_CAPTURE_DIR pointing at this checkout; fixtures regenerated from a grammar-43 bob built from bob-cli 2cd09bff. Base master CI run 47121576929 was cancelled for hosted-runner capacity, not a failure; its identical-tree precommit snapshot 456265f4 passed.

[2026-12-03T16:46:54Z · bob-cli-tk.2--3] Mac Capture phase landed and verified. bob-mac-capture 58b5cfd5 'feat(mac-capture)!: type # from an item-start dot' is on origin/master. Its exact-SHA push run 47139700828 is green on attempt 2: Lint, Build, Test, Bundle, plist/signature, launch smoke, and install/reinstall all passed. Attempt 1 failed in Test on one unexpected failure, BobProcessClientTests.testBackgroundCompletionLaneDoesNotKillKeystrokeCompletion (boundedValue expired, 7.165s). That test exercises BobProcessClient completion lanes, which this commit did not touch, and it passed on the unchanged SHA, so it is a flake. It is recorded as a DISCOVERED ISSUE on bob-cli-t1.15, the in-progress epic whose t1.9 phase added the test and its lane code. Pre-push: Scripts/macos-ci-check passed on snapshot 131cc8e4 (run 47132745988, every gate ok), and the work fast-forwarded conflict-free onto bc20dd87, whose push run 47139029251 was green. Local: just portable-check passed (lint clean, 3049 tests, 0 failures). The Mac scratch copy built with bundle.sh and passed typecheck-tests for all four test targets. bob-cli just docs-check passed with the mounted Mac pages. bob-cli itself was not changed in this phase. No epic-symbol entries.

## Dependencies

- **Depends on:** [bob-cli-tk.1](bob-cli-tk.1.md) ✓ · ⧖ 2026-12-03

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-tk.2](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-tk.2.md) | [bob-cli-tk.2](bob-cli-tk.2.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-mac-capture | [`bob-mac-capture@58b5cfd`](https://github.com/bobs-org/bob-mac-capture/commit/58b5cfd5e3ede0fda4200cfd650e6e6840d34237) | feat(mac-capture)!: type # from an item-start dot | [bob-cli-tk.2](bob-cli-tk.2.md) | 2026-12-03 10:32:03 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-tk.land][1] | Need the child scope and notes | 1 |
| read-by | [agent:bob-cli-ur.land][2] | Check prior notes on testBackgroundCompletionLaneDoesNotKillKeystrokeCompletion flake | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-tk.land/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-ur.land/README.md

<!-- sase:referenced-by:end -->
