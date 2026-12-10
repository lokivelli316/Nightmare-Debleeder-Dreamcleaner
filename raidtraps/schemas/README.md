# raidtraps schemas

Machine contracts for a `raidtraps` implementation. JSON Schema Draft 2020-12.

| File | Purpose |
|---|---|
| `raidtrap.schema.json` | one trap record |
| `manifest.schema.json` | materialized active view |
| `history-event.schema.json` | one append-only line in `history.jsonl` |
| `dedup-decision.schema.json` | the four-signal dedup judgment |

Invariants that MUST hold for a conformant implementation:

1. `trap_id` is stable across refactors, versions, and dedup.
2. `history.jsonl` is append-only — event IDs are never reused, deleted, or reordered.
3. A trap with `state == SUPERSEDED` MUST have `superseded_by` set.
4. A trap with `state == FALSE_POSITIVE` MUST have at least one `false_positive_history` entry.
5. `dedup_decision.decision == append_existing` requires ALL four signals true.
6. `dedup_decision.decision == link_relative` requires `possible_relatives` non-empty.
7. `manifest.json` is reconstructible from `traps/` + `history.jsonl` and MUST NOT carry data not derivable from them.
