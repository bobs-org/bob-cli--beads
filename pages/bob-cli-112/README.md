# Bead: bob-cli-112 — Today Walk (\]t) in Obsidian

[Bead Pages](../README.md) / bob-cli-112

**Status:** ◐ in_progress · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.research.9u.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.research.9u.plan.md) · **Assignee:** `bob-cli-112.land`
**Created:** 2026-12-19 06:49:47 EST
**Plan:** [202612/today\_walk.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/today_walk.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202612/today_walk.md][1] | derived from the plan's `bead_id:` frontmatter field |

_Plus 1 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--plans/blob/main/202612/today_walk.md

<!-- sase:links:end -->

## Description

Add Today Walk (t) as a first-class, read-only, attention-free fifth bracket-walk family in Obsidian across bob-ledger-tools and bob-navigation-hotkeys, complete with api.todayWalk v1, the t walker footer, Pomodoro-hue landing toasts, [[ s t w n b ]] selector (walkMode v8), TW1-TW16 verification, docs, vimrc bindings, and authorized SASE memory updates.

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [bob-cli-112.1](bob-cli-112.1.md) | bob-ledger-tools Today Walk queue engine and api.todayWalk v1 | ✓ closed | medium | 2026-12-19 | 1 | 1 |
| [bob-cli-112.2](bob-cli-112.2.md) | bob-ledger-tools t walker footer panel and OKLCH hue styling | ✓ closed | medium | 2026-12-19 | 1 | 1 |
| [bob-cli-112.3](bob-cli-112.3.md) | bob-navigation-hotkeys \]t/\]T walk, toast, and 5-family selector | ✓ closed | medium | 2026-12-19 | 1 | 1 |
| [bob-cli-112.4](bob-cli-112.4.md) | Chromium preview, docs, bundle budgets, sync, vimrc, and memory | ✓ closed | medium | 2026-12-19 | 1 | 2 |

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-112: Today Walk (]t) in Obsidian [in_progress]"]
    n1["bob-cli-112.1: bob-ledger-tools Today Walk queue engine and api.todayWalk v1 [closed]"]
    n2["bob-cli-112.2: bob-ledger-tools t walker footer panel and OKLCH hue styling [closed]"]
    n3["bob-cli-112.3: bob-navigation-hotkeys ]t/]T walk, toast, and 5-family selector [closed]"]
    n4["bob-cli-112.4: Chromium preview, docs, bundle budgets, sync, vimrc, and memory [closed]"]
    n0 --> n1
    n0 --> n2
    n0 --> n3
    n0 --> n4
    n1 -.-> n2
    n1 -.-> n3
    n2 -.-> n3
    n3 -.-> n4
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-112.1](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-112.1/README.md) | [bob-cli-112.1](bob-cli-112.1.md) | 1 |
| [bbugyi200.apollo.bob-cli-112.2](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-112.2/README.md) | [bob-cli-112.2](bob-cli-112.2.md) | 1 |
| [bbugyi200.apollo.bob-cli-112.3](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-112.3/README.md) | [bob-cli-112.3](bob-cli-112.3.md) | 1 |
| [bbugyi200.apollo.bob-cli-112.4](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-112.4/README.md) | [bob-cli-112.4](bob-cli-112.4.md) | 2 |
| [bbugyi200.apollo.bob-cli-112.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-112.land/README.md) | [bob-cli-112](README.md) | 0 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-plugins | [`bob-plugins@ed9e496`](https://github.com/bobs-org/bob-plugins/commit/ed9e496b0bcf62f34e257d39f2e56d1d18fb9534) | feat(ledger-tools): add api.todayWalk v1 queue engine | [bob-cli-112.1](bob-cli-112.1.md) | 2026-12-19 07:19:20 EST |
| bob-plugins | [`bob-plugins@1909931`](https://github.com/bobs-org/bob-plugins/commit/190993173b4f523634c22757fa067037a9377f05) | feat(ledger-tools): add Today Walk footer panel | [bob-cli-112.2](bob-cli-112.2.md) | 2026-12-19 08:18:56 EST |
| bob-plugins | [`bob-plugins@ef7b447`](https://github.com/bobs-org/bob-plugins/commit/ef7b44721d260f168da404bb1afc9ad7884c4b64) | feat(nav-hotkeys): add \]t/\]T Today walk, Pomodoro-hue toast, and 5-family selector | [bob-cli-112.3](bob-cli-112.3.md) | 2026-12-19 09:03:46 EST |
| bob-cli | [`397ad04`](https://github.com/bobs-org/bob-cli/commit/397ad0450b5223adbd281aaaf56c23df9bf911b9) | docs(walks): document today walk and update glossary memory | [bob-cli-112.4](bob-cli-112.4.md) | 2026-12-19 09:29:45 EST |
| bob-plugins | [`bob-plugins@507c573`](https://github.com/bobs-org/bob-plugins/commit/507c57368882912d7e7e49867fecdbed68cb03ba) | docs(plugins): verify previews, bump manifests, and document today walk | [bob-cli-112.4](bob-cli-112.4.md) | 2026-12-19 09:32:42 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-112.4][1] | Verify parent epic title and decisions before closing child bob-cli-112.4 | 2 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-112.4/README.md

<!-- sase:referenced-by:end -->
