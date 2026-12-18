# Bead: bob-cli-10v — Choice-Field Rules and Root Albums

[Bead Pages](../README.md) / bob-cli-10v

**Status:** ◐ in_progress · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.research.9r.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.research.9r.plan.md) · **Assignee:** `bob-cli-10v.land`
**Created:** 2026-12-18 16:14:03 EST
**Plan:** [202612/choice\_field\_rules\_and\_root\_albums.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/choice_field_rules_and_root_albums.md)

## Description

Ship choice-field rules (`album_choice_rules_v1`), `FieldKind::Area` (`album_area_field_v1`), and root albums (`root_albums_v1`) across `bob-cli`, `bob-plugins`, `bob-mac-capture`, documentation, host-currency probes, and approved glossary strands.

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [bob-cli-10v.1](bob-cli-10v.1.md) | Parse, validate, and evaluate choice-field rules in bob-cli | ◐ in_progress | medium | 2026-12-18 | 0 | 0 |
| [bob-cli-10v.2](bob-cli-10v.2.md) | Wire choice rules into capture, completion, and album update ops | ◐ in_progress | medium | 2026-12-18 | 0 | 0 |
| [bob-cli-10v.3](bob-cli-10v.3.md) | Add FieldKind::Area, root-album identity, create, and completion | ◐ in_progress | medium | 2026-12-18 | 0 | 0 |
| [bob-cli-10v.4](bob-cli-10v.4.md) | Add automatic area walks, slice reports, CLI filters, and currency probes | ◐ in_progress | medium | 2026-12-18 | 0 | 0 |
| [bob-cli-10v.5](bob-cli-10v.5.md) | Add choice rules, area picker, and area walks to Schema and Record Cards | ◐ in_progress | medium | 2026-12-18 | 0 | 0 |
| [bob-cli-10v.6](bob-cli-10v.6.md) | Add render-time ROOT album slices to Area Cards, marker, and plugin docs | ◐ in_progress | medium | 2026-12-18 | 0 | 0 |
| [bob-cli-10v.7](bob-cli-10v.7.md) | Render rule-set fields and area candidates in Bob Mac Capture | ◐ in_progress | medium | 2026-12-18 | 0 | 0 |
| [bob-cli-10v.8](bob-cli-10v.8.md) | Update bob-cli documentation and approved memory notes | ◐ in_progress | small | 2026-12-18 | 0 | 0 |

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-10v: Choice-Field Rules and Root Albums [in_progress]"]
    n1["bob-cli-10v.1: Parse, validate, and evaluate choice-field rules in bob-cli [in_progress]"]
    n2["bob-cli-10v.2: Wire choice rules into capture, completion, and album update ops [in_progress]"]
    n3["bob-cli-10v.3: Add FieldKind::Area, root-album identity, create, and completion [in_progress]"]
    n4["bob-cli-10v.4: Add automatic area walks, slice reports, CLI filters, and currency probes [in_progress]"]
    n5["bob-cli-10v.5: Add choice rules, area picker, and area walks to Schema and Record Cards [in_progress]"]
    n6["bob-cli-10v.6: Add render-time ROOT album slices to Area Cards, marker, and plugin docs [in_progress]"]
    n7["bob-cli-10v.7: Render rule-set fields and area candidates in Bob Mac Capture [in_progress]"]
    n8["bob-cli-10v.8: Update bob-cli documentation and approved memory notes [in_progress]"]
    n0 --> n1
    n0 --> n2
    n0 --> n3
    n0 --> n4
    n0 --> n5
    n0 --> n6
    n0 --> n7
    n0 --> n8
    n1 -.-> n2
    n2 -.-> n3
    n3 -.-> n4
    n4 -.-> n5
    n4 -.-> n7
    n4 -.-> n8
    n5 -.-> n6
    n6 -.-> n8
    n7 -.-> n8
```
