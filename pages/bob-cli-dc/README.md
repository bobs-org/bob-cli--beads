# Bead: bob-cli-dc — Theme rename rewrites untouched CRLF note line endings

[Bead Pages](../README.md) / bob-cli-dc

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.bob-cli-db.land` · **Size:** small
**Created:** 2026-10-27 18:10:40 EDT · **Closed:** 2026-10-27 21:16:28 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-bc][1] | The closed themes epic introduced the global rename rewrite in phase bc.6 |
| related | [bead:bob-cli-db][2] | Landing found the same byte-loss pattern in the older rename path; db repair owns split only |

_Plus 3 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-bc/README.md
[2]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-db/README.md

<!-- sase:links:end -->

## Description

Discovered by bob-cli-db.land while auditing bob-cli-db.1. src/native/pomodoro_themes/rename.rs::rewrite_file_contents (introduced by 4a6f4494, bob-cli-bc.6) uses contents.lines() and join("\n"), stripping CR from every CRLF line. verify_rename also compares lines() so accepts the unwanted changes. Reproduced in a clean isolated Git fixture with core.autocrlf=false and a CRLF daily note containing ## Pomodoros, one JOB placeholder, and an untouched indented child: bob themes rename JOB WRITE -o -f json exits 0/ok=true but all three terminators become LF. Fix global rename with byte-preserving tail splicing and raw-byte verification; cover CRLF, mixed endings, trailing spaces, and no final newline while retaining transaction rollback and journal behavior. Do not redo the live JOB migration. Same-type/all-type searches and last-week task sweeps found no duplicate; all active epics reviewed, with bc already closed and db adding only split. Focused small scope with known root cause.

---

\## Bug

- **Location:** `src/native/pomodoro_themes/rename.rs::rewrite_file_contents and verify_rename`

In a clean Git test vault with core.autocrlf=false, write a CRLF daily note with one JOB Pomodoro and an untouched child. Run bob themes rename JOB WRITE -o -f json. It returns ok=true but converts every CRLF to LF, including the heading and child.

Global theme rename changes unrelated bytes and its verification incorrectly accepts the collateral rewrite.

## Notes

[2026-10-28T01:16:28Z · bob-cli-dd.land--3] Verified remaining-work rename verifier repair: verify_renamed now re-derives the expected after-image from rewrite_file_contents and rejects mismatched selected tails, so open/completed JOB rows with trailing spaces/tabs and mixed endings commit instead of rolling back a correct byte-preserving rename. Focused CLI: cargo test --test cli themes_rename (monitor 1j352jfv3m0r, tool 54e53431d3ae4b6bbc16c537ae35d8e4) exit 0; cargo test --test cli themes_split (monitor 0hqwq069dzd6, tool 88b15e0e70345a9ad613a5c2a570f497) 7/7 passed. just check (monitor m97qqcmn090r, tool ba90bfaa3a6cdb825202411ebcff45c1) exit 101 with the only failure catalog::protocol_1_parses_with_schema_version_one at tests/cli/catalog.rs:42 left=55 right=54; CLI target 2318 passed / 1 failed. All themes_rename and themes_split tests in that run passed, including themes_rename_preserves_trailing_whitespace_and_mixed_endings_offline. The catalog count stays with ready bob-cli-de; no B3 rename change caused it. Base SHA 0421192684d525f556f44aa35a6e5ff61ef3660b plus the remaining-work verifier/CLI tests.

[2026-10-29T02:08:51Z · sase-1ph.land] bob-cli TRUE ON MASTER AGAIN (sase-1ph.land, 2026-10-28). The rename-verifier repair that bob-cli-dd.land--3 reported (trailing spaces/tabs after a Pomodoro name no longer fail verify_renamed) was lost at an epic-plan handoff (bob-cli-e0) and never reached bob-cli master. Epic sase-1ph ported it onto current master as bob-cli 687375eb (sase-1ph.5). verify_renamed re-derives the after-image with plan_file and feeds it to the shared verify_raw_tail_splice instead of without_name_tail. bob themes split had the same defect and is fixed the same way, with regressions themes_rename_ and themes_split_preserves_trailing_whitespace_and_mixed_endings_offline plus verifier_fixture unit tests. Collateral, terminator, and mapping rewrites are still rejected. bob-cli check e715c6c9087292afa2adf720ef1953ac passed. The plans-sidecar tale 202610/backlog_b3_rename_closeout.md is now status: done. -P

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-dc: Theme rename rewrites untouched CRLF note line endings [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-db.land][1] | Check status of db-related rename CRLF follow-up | 1 |
| read-by | [agent:bob-cli-dd.3][2] | Need dc bug details for rename-bytes phase | 2 |
| read-by | [agent:bob-cli-hl.3.1.3--6][3] | Need to compare this candidate with exact clean-base and current gate failures before recording follow-up evidence | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-db.land/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-dd.3/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-hl.3.1.3.md

<!-- sase:referenced-by:end -->
