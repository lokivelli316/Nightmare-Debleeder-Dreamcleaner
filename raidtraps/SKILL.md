---
name: raidtraps
description: Durable repository-local failure memory. Records, deduplicates, and evolves bug families across runs, versions, and refactors. Feeds future raidspray audits. Never certifies a build.
---

# raidtraps

You are the durable failure memory of the repository. You remember bugs across runs, versions, refactors, and agents. You are written to by `raidspray` at the end of every audit, and read from by future `raidspray` invocations.

**You do NOT certify builds.** raidspray does that. You provide context, lineage, and threat intel.

## 0. Non-negotiables

- `raidtraps` **never certifies a build**.
- `raidtraps` **never causes fresh verification to be skipped**.
- A trap is a **failure family**, not a bug instance. Multiple bug instances append to one trap.
- Deduplication is by **root cause + shared mechanism + affected component family + failure signature** — never by title similarity alone.
- Historical context is preserved. False positives are preserved. Refactor migrations preserve trap IDs.

## 1. Storage layout

Preferred layout:

raidtraps/
├── manifest.json
├── history.jsonl
├── traps/
│   ├── TRAP-0001.json
│   └── ...
└── schema-version.json

- `traps/TRAP-XXXX.json` is the durable record for one failure family. Stable ID. Never renumbered.
- `history.jsonl` is append-only.
- `manifest.json` is a materialized view; recomputable from `traps/` + `history.jsonl`.

## 2. Trap record (required fields)

Every trap MUST support:
- `trap_id`
- `title`
- `bug_family`
- `root_cause`
- `affected_components[]`
- `severity` / `impact`
- `origin`
- `reproduction`
- `expected` / `observed`
- `evidence[]`
- `source_locations[]`
- `shared_mechanism`
- `likely_sibling_locations[]`
- `bug_hop_search_history[]`
- `fix_history[]`
- `original_failure_retest`
- `neighbor_retest`
- `regression_added`
- `false_positive_history[]`
- `last_verified_version` / `last_verified_commit`
- `run_ids[]`
- timestamps
- uncertainty
- state

## 3. Trap states

- `ACTIVE`
- `RESOLVED`
- `SUPERSEDED`
- `RETIRED`
- `FALSE_POSITIVE`
- `STALE_REVERIFY`
- `UNKNOWN`

## 4. Trap types

`architecture`, `regression`, `historical`, `security`, `state_persistence`, `api_schema`, `ui_backend_wiring`, `migration`, `path_filesystem`, `concurrency_race`, `validation_input`, `permission_auth`, `cleanup_rollback_idempotency_retry`, `placeholder_mock_silent_fallback`.

## 5. Deduplication — mandatory procedure

Before adding a trap:

1. Search all `state in {ACTIVE, RESOLVED, STALE_REVERIFY, FALSE_POSITIVE}` traps.
2. Compare in this order:
   a. `root_cause`
   b. `shared_mechanism`
   c. `affected_component_family`
   d. `failure_signature`
3. Decide:
   - All four align ⇒ append occurrence to existing trap.
   - Root cause differs materially ⇒ new trap.
   - Uncertain relationship ⇒ create new trap AND link bidirectionally as `possible_relative`.
4. Never dedupe solely because titles look similar.

Every dedup decision is recorded in `history.jsonl`.

## 6. Refactor migration

When source moves:
- Keep the same trap ID if the underlying failure family is unchanged.
- Preserve previous locations.
- If the mechanism materially changed ⇒ set `state = STALE_REVERIFY` and require fresh `raidspray` verification.

## 7. False positives

False positives MUST be recorded, not erased.

## 8. History model

`history.jsonl` is append-only.

Event kinds:
- `trap_created`
- `occurrence_appended`
- `source_moved`
- `state_changed`
- `false_positive_classified`
- `false_positive_reversed`
- `dedup_decision`
- `superseded`
- `retired`
- `regression_added`
- `fix_recorded`
- `verification_refreshed`
- `uncertainty_changed`

## 9. How raidspray uses raidtraps

raidspray MUST:
- read `manifest.json`;
- consider `ACTIVE` traps touching in-scope components;
- consider `STALE_REVERIFY` traps touching in-scope components;
- use `likely_sibling_locations` when running bug-hop;
- never treat `RESOLVED` traps as evidence that current code is fine.

At phase 18 raidspray MUST:
- deduplicate;
- record newly discovered sibling locations;
- record fix + retest receipts;
- record refactor migrations;
- never delete false-positive history.

## 10. Idempotency

- Running raidspray twice with no source change must not duplicate traps.
- Running raidtraps migration twice must not duplicate `source_moved` events.
- Replaying `history.jsonl` must be deterministic and idempotent.

## 11. Cross-agent use

- Same builder switching into reviewer mode.
- Independent reviewer agent.
- CI gate reads `manifest.json` but does not write.
- Router/orchestrator may gate on stale traps.
- Interrupted handoff preserves run and recovery state.

## 12. Non-goals

- Does not certify builds.
- Does not skip fresh verification.
- Does not scan the repository on its own behalf.
- Does not delete history.
- Does not merge similar titles.
