# Bead: bob-cli-h5 — Investigate note-pull CLI preview fixture mismatch

[Bead Pages](../README.md) / bob-cli-h5

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.185--3](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.185.md) · **Size:** large
**Created:** 2026-11-04 15:23:33 EST · **Closed:** 2026-11-04 16:43:46 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-h6][1] | Other master Rust test failure filed today (note_pull fixture, likely h0 drift); both keep master CI red |

_Plus 6 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-h6/README.md

<!-- sase:links:end -->

## Description

The integration test capture::note_pull::np_move_groups_follow_requested_sources_in_cli_fixtures fails at tests/cli/capture/note_pull.rs:117 because CLI output differs from preview.json. Investigate the actual-versus-expected preview difference and repair the implementation or fixture according to the intended contract.

---

\## Bug

- **Location:** `tests/cli/capture/note_pull.rs: np_move_groups_follow_requested_sources_in_cli_fixtures`

cargo test --test cli capture::note_pull::np_move_groups_follow_requested_sources_in_cli_fixtures -- --exact (fails repeatedly with CLI output differs from preview.json)

The Rust CLI integration suite and just test gate remain red.

## Notes

[2026-11-04T21:43:46Z · bob-cli-h0.land] Fixed by the bob-cli-h0 lander. The original h0 drift (moved_tasks[].via) was already in the fixtures via h4.1 decd465c. The remaining failure came from h4.2 029b4266 adding four fields (destination_line, destination_section, status_name, status_symbol) to transfer moves[] records. Regenerated np-move/preview.json and picked.json with tests/fixtures/note_pull/generate.py (only those additive fields changed); cargo test --test cli capture::note_pull passes 11/11.

## References

- file:explicit:9a230faf1bf5838cdee42574

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-h5: Investigate note-pull CLI preview fixture mismatch [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:185--3][1] | Verify the newly filed independent note-pull failure and its evidence before readying it | 1 |
| read-by | [agent:bob-cli-h0.land][2] | Discovered issue assigned to h0 lander: note_pull fixture via field | 1 |
| read-by | [agent:bob-cli-h8.land][3] | Check status of task beads the epic was meant to close | 1 |
| read-by | [agent:bob-cli-hl.3.1.3--6][4] | Need to compare this candidate with exact clean-base and current gate failures before recording follow-up evidence | 1 |
| read-by | [agent:bob-cli-q5.3.1.2][5] | Identify existing task beads covering unchanged full-check failures before recording phase follow-up evidence | 1 |
| read-by | [agent:research.3b.final][6] | Check whether new bead h5 covers the note_pull CI fixture failure seen in master CI | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.185.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-h0.land/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-h8.land/README.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-hl.3.1.3.md
[5]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-q5.3.1.2/README.md
[6]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.3b.final/README.md

<!-- sase:referenced-by:end -->
