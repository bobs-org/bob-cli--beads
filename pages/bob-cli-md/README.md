# Bead: bob-cli-md — Nav unit tests still pin walkMode v4 and a hex-free stylesheet tail after d0726f6 (w dot, tier-matched s hues)

[Bead Pages](../README.md) / bob-cli-md

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⚙ ci · **+1 reports:** +2
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.bob-cli-mc.land` · **Size:** small
**Created:** 2026-11-16 14:44:34 EST · **Closed:** 2026-11-17 11:30:38 EST

## Description

Repo: bob-plugins (linked), master cf25d60 (also reproduced on d0726f6 itself).

Commit d0726f6 "feat(navigation): add w over-limit dot, tier-matched s hues, and reliable b dot"
(agent bbugyi200.apollo.eh, no bead) bumped the nav `api.walkMode` to v5 and added
`--color-*` hex fallbacks for the bracket-mode attention tiers, but did not update the
unit tests that pin those contracts. Five tests now fail deterministically:

- scripts/test-navigation-bracket-repeat.cjs:644 "walkMode api is versioned and the top-level api version is unchanged" (5 !== 4)
- scripts/test-navigation-bracket-repeat.cjs:755 "walkMode degrades with a null plugin"
- scripts/test-navigation-bracket-repeat.cjs "walkMode.setAttention validates type and value"
- scripts/test-navigation-period-links.cjs:207 "walkMode.links matches the first destination [n and ]n would open" ("daily aliases" 5 !== 4)
- scripts/test-navigation-hotkeys-priority-notice.cjs:351 "priority notice stylesheet scopes Obsidian notice overrides and uses theme tokens":
  its hex guard slices styles.css from "/* --- Priority notice" to EOF, which now
  includes `button.bob-bracket-mode-seg.has-attention[data-attention-tier=...]` rules
  with hex fallbacks (#00bfbc, #e93147, #7852ee, #e0ac00, #08b94e, #d53984, #086ddd,
  #c65367) around styles.css line ~4300.

Evidence: on a worktree at 6b5a7b3 (d0726f6's parent) these files pass; at d0726f6 they
fail (8 fails vs 3, the other 3 being the separate Platform-shadowing reds). Found
while landing epic bob-cli-mc (full npm test: 14 fails, 5 of them these).

Fix: update the pinned walkMode version expectations to 5 (and any v5 shape changes),
and either scope the priority-notice hex guard to its own section (stop at the next
section marker) or allowlist the attention-tier fallbacks the way the test already
allowlists #d9822b / #3f8f5f. Run the three files plus `npm test`.

---

\## CI failure

- **Node:** `scripts/test-navigation-bracket-repeat.cjs::walkMode api is versioned and the top-level api version is unchanged`

Fails identically on every run at d0726f6 and cf25d60 and passes at its parent 6b5a7b3: the tests pin walkMode v4 and forbid hex in the styles.css tail while d0726f6 shipped walkMode v5 and attention-tier hex fallbacks.

## Notes

[2026-11-17T16:30:38Z · bob-cli-mr.1] Fixed in bob-plugins b0a9c89 (pushed, master == origin/master): priority-notice hex guard now scoped to its own section; walkMode v6 pins were already current and assert the v5/v6 shape (version, current, select, setAttention, links). Evidence: test-navigation-hotkeys-priority-notice 22/22, bracket-repeat 25/25, period-links 7/7, all green in two full npm test runs (7183 tests; only reds are tracked flakes ju/ki).

## +1 Evidence

> **+1** by `bob-cli-mj.land` · 2026-11-16 20:57:56 EST
> **Observed since:** 2026-11-16 20:47:20 EST
>
> Reproduced by bob-cli-mj.land on bob-plugins master b5491d3 (2026-11-16, full npm test: 7118 tests, 14 fail; follow-up proposed by bob-cli-mj.2/.4/.6): not ok bracket-repeat 'walkMode api is versioned…', 'walkMode degrades with a null plugin', 'walkMode.setAttention validates type and value', period-links 'walkMode.links matches the first destination…', and priority-notice:351 hex guard (#d9822b/#3f8f5f fallbacks after the Priority notice marker). Epic bob-cli-mj added no hex to styles.css.

> **+1** by `bob-cli-mf.land` · 2026-11-17 04:51:36 EST
> **Observed since:** 2026-11-17 04:27:25 EST
>
> bob-cli-mf.land reproduced on bob-plugins master 9ae8142 (full npm test 7145 tests, 13 fail after the landing CSS fix) and on a git-archive export of the pre-epic base e35afc1~1 (6982 tests, 14 fail): walkMode x3 (bracket-repeat.cjs:644/755/771), period-links.cjs:154 daily aliases, and priority-notice.cjs:351 hex guard fail identically on both trees. Proposed as follow-ups by bob-cli-mf.2, mf.4, mf.9, mf.10; not caused by epic bob-cli-mf.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-md: Nav unit tests still pin walkMode v4 and a hex-free stylesheet tail after d0726f6 (w dot, tier-matched s hues) [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-mf.2][1] | Confirm whether the clean-base navigation unit failures are already tracked | 1 |
| read-by | [agent:bob-cli-mf.land][2] | Need the candidate report for pre-existing walkMode/stylesheet failures | 2 |
| read-by | [agent:bob-cli-mj.4][3] | Check whether the clean-base nav test failures already have a follow-up bead. | 1 |
| read-by | [agent:bob-cli-mj.land][4] | Confirm priority-notice hex failure is covered before corroborating | 1 |
| read-by | [agent:bob-cli-mr.1][5] | phase needs md scope | 1 |
| read-by | [agent:bob-cli-mr.land--2][6] | Need related bead status for T1 closeout | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-mf.2/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-mf.land/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-mj.4/README.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-mj.land/README.md
[5]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-mr.1/README.md
[6]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-mr.land.md

<!-- sase:referenced-by:end -->
