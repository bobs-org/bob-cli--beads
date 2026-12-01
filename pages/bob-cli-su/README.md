# Bead: bob-cli-su — Unique-prefix task-type expansion in the capture panel

[Bead Pages](../README.md) / bob-cli-su

**Status:** ◐ in_progress · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.1io](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.1io.md) · **Assignee:** `bob-cli-su.land`
**Created:** 2026-12-01 14:58:16 EST
**Plan:** [202612/capture\_type\_unique\_prefix\_expansion.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/capture_type_unique_prefix_expansion.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202612/capture_type_unique_prefix_expansion.md][1] | derived from the plan's `bead_id:` frontmatter field |

[1]: https://github.com/bobs-org/bob-cli--plans/blob/main/202612/capture_type_unique_prefix_expansion.md

<!-- sase:links:end -->

## Description

In the capture panel, typing the shortest unique prefix of a configured task type after `#`, `=`, or `x=` expands it in place (`#f` → `#fix `, `=f` → `=fix`, `x=f` → `x=fix`). One Backspace undoes the expansion and reopens the menu. When a `types:` vocabulary is configured, Pomodoro names can only be minted from that vocabulary, in bob-cli and in the Obsidian pickers alike.

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [bob-cli-su.1](bob-cli-su.1.md) | Close Pomodoro-name minting to the configured vocabulary | ✓ closed | medium | 2026-12-01 | 1 | 1 |
| [bob-cli-su.2](bob-cli-su.2.md) | Additive auto\_apply and accelerator on capture-complete | ◐ in_progress | medium | 2026-12-01 | 1 | 0 |
| [bob-cli-su.3](bob-cli-su.3.md) | Obsidian Pomodoro pickers stop offering non-type names | ✓ closed | medium | 2026-12-01 | 1 | 1 |
| [bob-cli-su.4](bob-cli-su.4.md) | Mac applies auto\_apply, peels on Backspace, and guards Return | ◐ in_progress | medium | 2026-12-01 | 1 | 0 |
| [bob-cli-su.5](bob-cli-su.5.md) | Mac armed-expansion keys and accelerator underlines | ◐ in_progress | medium | 2026-12-01 | 1 | 0 |

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-su: Unique-prefix task-type expansion in the capture panel [in_progress]"]
    n1["bob-cli-su.1: Close Pomodoro-name minting to the configured vocabulary [closed]"]
    n2["bob-cli-su.2: Additive auto_apply and accelerator on capture-complete [in_progress]"]
    n3["bob-cli-su.3: Obsidian Pomodoro pickers stop offering non-type names [closed]"]
    n4["bob-cli-su.4: Mac applies auto_apply, peels on Backspace, and guards Return [in_progress]"]
    n5["bob-cli-su.5: Mac armed-expansion keys and accelerator underlines [in_progress]"]
    n0 --> n1
    n0 --> n2
    n0 --> n3
    n0 --> n4
    n0 --> n5
    n1 -.-> n2
    n1 -.-> n3
    n2 -.-> n4
    n4 -.-> n5
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-su.1](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-su.1/README.md) | [bob-cli-su.1](bob-cli-su.1.md) | 1 |
| [bbugyi200.athena.bob-cli-su.2](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-su.2/README.md) | [bob-cli-su.2](bob-cli-su.2.md) | 0 |
| [bbugyi200.athena.bob-cli-su.3](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-su.3/README.md) | [bob-cli-su.3](bob-cli-su.3.md) | 1 |
| [bbugyi200.athena.bob-cli-su.4](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-su.4/README.md) | [bob-cli-su.4](bob-cli-su.4.md) | 0 |
| [bbugyi200.athena.bob-cli-su.5](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-su.5/README.md) | [bob-cli-su.5](bob-cli-su.5.md) | 0 |
| [bbugyi200.athena.bob-cli-su.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-su.land/README.md) | [bob-cli-su](README.md) | 0 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`e812f1b`](https://github.com/bobs-org/bob-cli/commit/e812f1b1f35bb0b3196a4ce0b08592604092bdab) | feat(capture)!: close Pomodoro-name minting to configured types | [bob-cli-su.1](bob-cli-su.1.md) | 2026-12-01 15:55:35 EST |
| bob-plugins | [`bob-plugins@52934af`](https://github.com/bobs-org/bob-plugins/commit/52934af1650fbb01060701047cf6e42ec8239ffd) | feat(pickers): close Pomodoro-name minting to the configured vocabulary | [bob-cli-su.3](bob-cli-su.3.md) | 2026-12-01 16:21:55 EST |
