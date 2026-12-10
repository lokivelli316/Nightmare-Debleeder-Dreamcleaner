# raidtraps acceptance

- Same root cause occurrence updates an existing trap instead of duplicating it.
- Different root causes do not merge merely because titles are similar.
- Resolved history is preserved.
- Refactors migrate source locations without erasing lineage.
- False positives remain recorded.
- Repeated receipt ingestion is idempotent.
- Material mechanism changes mark affected traps STALE_REVERIFY.
- raidtraps never certifies a build by itself.
