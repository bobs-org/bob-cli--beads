# Bead: bob-cli-x2 — Agent-signed record notes

[Bead Pages](../README.md) / bob-cli-x2

**Status:** ◐ in_progress · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.research.91.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.research.91.plan.md) · **Assignee:** `bob-cli-x2.land`
**Created:** 2026-12-11 11:58:27 EST
**Plan:** [202612/agent\_signed\_record\_notes.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/agent_signed_record_notes.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202612/agent_signed_record_notes.md][1] | derived from the plan's `bead_id:` frontmatter field |

_Plus 2 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--plans/blob/main/202612/agent_signed_record_notes.md

<!-- sase:links:end -->

## Description

When an agent adds a first-level note to a dated album record through bob, the note's italic lead names the agent right after the write minute (`*2026-12-11 11:22 · 🤖 research.91.grk* — body`). Bob takes the name from environment variables listed in host config and ships with the list empty, so bob has no SASE coupling. Human notes keep today's exact bytes. Every reader (bob-cli, Bob Ledger Tools, Bob Mac Capture) understands the signed lead before Bryan's config turns the feature on.

## Notes

[2026-12-11T17:28:56Z · bryanbugyi34@gmail.com] Sase agent names are only unique on a single machine, so we need to prepend the agent name with '<machine_name>.'. We don't need the username (we can assume it is always mine). The epic lander agent should make this improvement/correction before landing.

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [bob-cli-x2.1](bob-cli-x2.1.md) | Ledger Tools reads signed record-note leads | ✓ closed | small | 2026-12-11 | 1 | 0 |
| [bob-cli-x2.2](bob-cli-x2.2.md) | Mac Capture previews render signed leads | ✓ closed | small | 2026-12-11 | 1 | 0 |
| [bob-cli-x2.3](bob-cli-x2.3.md) | bob-cli signer config, resolver, lead grammar, and records CLI | ✓ closed | medium | 2026-12-11 | 1 | 1 |
| [bob-cli-x2.4](bob-cli-x2.4.md) | bob-cli capture surfaces sign record notes | ✓ closed | medium | 2026-12-11 | 1 | 1 |
| [bob-cli-x2.5](bob-cli-x2.5.md) | Turn the feature on in Bryan's config | ✓ closed | small | 2026-12-11 | 1 | 2 |

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-x2: Agent-signed record notes [in_progress]"]
    n1["bob-cli-x2.1: Ledger Tools reads signed record-note leads [closed]"]
    n2["bob-cli-x2.2: Mac Capture previews render signed leads [closed]"]
    n3["bob-cli-x2.3: bob-cli signer config, resolver, lead grammar, and records CLI [closed]"]
    n4["bob-cli-x2.4: bob-cli capture surfaces sign record notes [closed]"]
    n5["bob-cli-x2.5: Turn the feature on in Bryan's config [closed]"]
    n0 --> n1
    n0 --> n2
    n0 --> n3
    n0 --> n4
    n0 --> n5
    n1 -.-> n5
    n2 -.-> n5
    n3 -.-> n4
    n4 -.-> n5
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-x2.1](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-x2.1/README.md) | [bob-cli-x2.1](bob-cli-x2.1.md) | 0 |
| [bbugyi200.apollo.bob-cli-x2.2](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-x2.2.md) | [bob-cli-x2.2](bob-cli-x2.2.md) | 0 |
| [bbugyi200.apollo.bob-cli-x2.3](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-x2.3/README.md) | [bob-cli-x2.3](bob-cli-x2.3.md) | 1 |
| [bbugyi200.apollo.bob-cli-x2.4](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-x2.4/README.md) | [bob-cli-x2.4](bob-cli-x2.4.md) | 1 |
| [bbugyi200.apollo.bob-cli-x2.5](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-x2.5/README.md) | [bob-cli-x2.5](bob-cli-x2.5.md) | 2 |
| [bbugyi200.apollo.bob-cli-x2.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-x2.land/README.md) | [bob-cli-x2](README.md) | 0 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`f3b20fd`](https://github.com/bobs-org/bob-cli/commit/f3b20fdc17bba32f9db1f877436fd04d64a1a960) | feat(records): sign dated record notes with the configured agent name | [bob-cli-x2.3](bob-cli-x2.3.md) | 2026-12-11 13:32:50 EST |
| bob-cli | [`f969bc3`](https://github.com/bobs-org/bob-cli/commit/f969bc3bacb68f113b571a1608542a125d6f7930) | feat(capture): sign record notes with the configured agent name | [bob-cli-x2.4](bob-cli-x2.4.md) | 2026-12-11 14:38:46 EST |
| bob-cli | [`7317229`](https://github.com/bobs-org/bob-cli/commit/73172297db6167b81e589312c80e26681d9c139e) | docs(config): match the agent name grammar to its 64-character limit | [bob-cli-x2.5](bob-cli-x2.5.md) | 2026-12-11 14:50:52 EST |
| chezmoi | [`chezmoi@ccac579`](https://github.com/bbugyi200/dotfiles/commit/ccac579c6a93dbb620adc9ad6fc9d1b757dddb6b) | feat(bob-config): sign agent record notes with SASE\_AGENT\_NAME or AI\_AGENT | [bob-cli-x2.5](bob-cli-x2.5.md) | 2026-12-11 14:51:35 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-x0.land][1] | Check x2 epic status | 2 |
| read-by | [agent:bob-cli-x2.4][2] | Need epic context and notes | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-x0.land/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-x2.4/README.md

<!-- sase:referenced-by:end -->
