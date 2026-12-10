# raidtraps

Durable repository-local failure memory.

`raidtraps` stores bug families across runs, versions, and refactors so that future audits by `raidspray` start with context instead of zero. It **never** certifies a build. It **never** causes fresh verification to be skipped.

## What it remembers

A `TRAP` is a *failure family*, not a single bug. Multiple occurrences of the same root cause append to one trap. Across refactors the trap ID persists; source locations update; history is preserved.

## Storage

raidtraps/
├── manifest.json
├── history.jsonl
├── traps/
│   ├── TRAP-0001.json
│   └── ...
└── schema-version.json

`manifest.json` is reconstructible from `traps/` + `history.jsonl`.

## Trap states

`ACTIVE`, `RESOLVED`, `SUPERSEDED`, `RETIRED`, `FALSE_POSITIVE`, `STALE_REVERIFY`, `UNKNOWN`.

## Deduplication

Traps are deduplicated by **root cause + shared mechanism + affected component family + failure signature**. Not by title. Uncertain relatives are linked, not merged.

## Refactor migration

Trap ID is preserved when the mechanism is unchanged. Source locations are updated; historical locations are retained. If the mechanism materially changed, state moves to `STALE_REVERIFY` and re-verification is required.

## False positives

Preserved forever.

## How it interacts with raidspray

| raidspray phase | raidtraps interaction |
|---|---|
| 3. recover build intent | reads `manifest.json` |
| 5. requirement-to-implementation diff | cross-checks against `ACTIVE` traps |
| 8. second-path verification | may use `likely_sibling_locations` |
| 13. bug-hop | uses `shared_mechanism` and sibling locations |
| 18. update raidtraps | creates/appends traps per dedup algorithm |

**raidtraps never replaces evidence.**

## Cross-agent contracts

- Builder/reviewer agents: read-only during audit.
- raidspray phase 18: the writer.
- CI/router: read-only; may gate on trap states per policy.

## Non-goals

- Certify builds.
- Skip verification.
- Scan the repo unsupervised.
- Delete history.
