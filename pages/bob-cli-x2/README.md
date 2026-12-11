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
| [bob-cli-x2.2](bob-cli-x2.2.md) | Mac Capture previews render signed leads | ◐ in_progress | small | 2026-12-11 | 1 | 3 |
| [bob-cli-x2.3](bob-cli-x2.3.md) | bob-cli signer config, resolver, lead grammar, and records CLI | ◐ in_progress | medium | 2026-12-11 | 1 | 0 |
| [bob-cli-x2.4](bob-cli-x2.4.md) | bob-cli capture surfaces sign record notes | ◐ in_progress | medium | 2026-12-11 | 1 | 0 |
| [bob-cli-x2.5](bob-cli-x2.5.md) | Turn the feature on in Bryan's config | ◐ in_progress | small | 2026-12-11 | 1 | 0 |

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-x2: Agent-signed record notes [in_progress]"]
    n1["bob-cli-x2.1: Ledger Tools reads signed record-note leads [closed]"]
    n2["bob-cli-x2.2: Mac Capture previews render signed leads [in_progress]"]
    n3["bob-cli-x2.3: bob-cli signer config, resolver, lead grammar, and records CLI [in_progress]"]
    n4["bob-cli-x2.4: bob-cli capture surfaces sign record notes [in_progress]"]
    n5["bob-cli-x2.5: Turn the feature on in Bryan's config [in_progress]"]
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
| [bbugyi200.apollo.bob-cli-x2.2](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-x2.2.md) | [bob-cli-x2.2](bob-cli-x2.2.md) | 3 |
| [bbugyi200.apollo.bob-cli-x2.3](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-x2.3/README.md) | [bob-cli-x2.3](bob-cli-x2.3.md) | 0 |
| [bbugyi200.apollo.bob-cli-x2.4](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-x2.4/README.md) | [bob-cli-x2.4](bob-cli-x2.4.md) | 0 |
| [bbugyi200.apollo.bob-cli-x2.5](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-x2.5/README.md) | [bob-cli-x2.5](bob-cli-x2.5.md) | 0 |
| [bbugyi200.apollo.bob-cli-x2.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-x2.land/README.md) | [bob-cli-x2](README.md) | 0 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-mac-capture | [`bob-mac-capture@25def3e`](https://github.com/bobs-org/bob-mac-capture/commit/25def3e797e61eb084f707dcaeb6c2bf6bf7e87c) | feat(capture): render signed record note leads | [bob-cli-x2.2](bob-cli-x2.2.md) | 2026-12-11 12:09:39 EST |
| bob-mac-capture | [`bob-mac-capture@0602b3e`](https://github.com/bobs-org/bob-mac-capture/commit/0602b3e62a0b0c240e4ffb486efc8801862a6945) | fix(capture): build signed record note previews | [bob-cli-x2.2](bob-cli-x2.2.md) | 2026-12-11 12:25:28 EST |
| bob-mac-capture | [`bob-mac-capture@b2e9b35`](https://github.com/bobs-org/bob-mac-capture/commit/b2e9b35e9f5fdb543bd23d7d0ce1bdc462d2feed) | fix(capture): use shape style for actor lead | [bob-cli-x2.2](bob-cli-x2.2.md) | 2026-12-11 12:37:28 EST |
