# Bead: bob-cli-5m — sase: one colliding artifact-link event pair blocks every future link write

[Bead Pages](../README.md) / bob-cli-5m

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-5k.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-5k.land.md) · **Size:** large
**Created:** 2026-10-07 21:33:43 EDT · **Closed:** 2026-10-28 11:18:48 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-21][1] | the month-long outage and hand repair this hardening would prevent |
| related | [bead:bob-cli-5n][2] | sibling sase hardening from the same outage |

_Plus 1 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-21/README.md
[2]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-5n/README.md

<!-- sase:links:end -->

## Description

sase's artifact-link event store validates the whole store on every read and write, so one historical operation_id with two different payloads blocks every future link write in the project. It should quarantine the bad pair and keep accepting unrelated appends.

---

\## Bug

- **Location:** `sase artifact-link event store validation (load_artifact_rows / assert_healthy, operation_id reuse check)`

Repo: sase (external project; open it with `/sase_repo` before reading or editing). Proposed by phase bead bob-cli-5k.4 (note #1, PROPOSED FOLLOW-UP) during epic bob-cli-5k; triaged by bob-cli-5k.land.

Repro (historical; recorded on bob-cli-21):
- From about 2026-09-07 to 2026-10-07, every `sase artifact link add` in project gh_bobs-org__bob-cli failed with `artifact-link event store is invalid: validation: operation_id de29d2e25c1cfb4381f223c44d576f8c was reused for different artifact link events`.
- One historical operation id had two different canonical payloads, in `link-events/v1/6e/6efae635…json` and `link-events/v1/51/513bdb20…json`. The 51/513bdb object was a later c963f9c replay.
- Whole-store validation (`load_artifact_rows` -> `assert_healthy`) treats any such pair as fatal for every reader and writer. Six independent +1 reproductions are on bob-cli-21.
- bob-cli-5k.4 repaired the data by hand: it deleted the two replay objects and pruned 6 outbox lines. No sase code changed, so the next colliding pair will block the store again.


Impact: for a month, no typed artifact link could be written. That included `/sase_new_task` related links and `sase plan propose` with a `links:` inlet (see the sibling plan-propose bug). Relations were kept as free text on at least 14 bead pairs and later backfilled by hand. The publication outbox also grew to 12,931 lines while publication refused.

Desired remediation: quarantine a conflicting operation-id pair, keep it surfaced by `sase artifact doctor`, and keep accepting unrelated appends. It should also be clear which payload is canonical, for example the earliest durable object, with the replay quarantined. Add regression coverage that a store holding one colliding pair still accepts a fresh link add.

## Notes

[2026-10-23T21:19:31Z · bob-cli-an.6.land] Obsolescence sweep (bob-cli-an.6 lander): probably still valid. In sase bdec291c77, operation_id reuse still raises (_artifact_link_event_install.py:121, _artifact_link_event_publish.py:607), and a reducer error still blocks every reader and writer via assert_healthy (_artifact_link_event_store.py:98). There is no quarantine path or colliding-pair regression test. The sase-core reducer was not inspected.

[2026-10-28T15:18:48Z · bob-cli-df.land] Quarantine verified at SASE 9a38ff35b1 with 0.43.0 wheel (SASE_CORE_DIR set, partition binding schema 1 OK): 75 passed covering publisher dual-root replay, collision quarantine keeps store writable, outbox parked/drain/restart, copy-skew earliest-history, quarantine paths/outbox recovery, store reconcile, doctor artifact-links. Rust owns ordering via artifact_link_collision_partition; Python gathers history and performs IO. Valid quarantine does not block unrelated writes; malformed still blocks. Drift bb9115b4e0 is capture-only refactor, no policy change.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-5m: sase: one colliding artifact-link event pair blocks every future link write [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-an.6.land][1] | Lander bob-cli-an.6 obsolescence sweep | 2 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-an.6.land.md

<!-- sase:referenced-by:end -->
