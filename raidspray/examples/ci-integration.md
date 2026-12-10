# CI Integration — raidspray as a merge gate

This example shows how to gate merges on a `raidspray` `execution-receipt`.

## Router-level rules

1. Recompute evidence_hashes against current HEAD. Reject any mismatch.
2. Reject any receipt whose run_finished_at predates the last commit.
3. Reject terminal states outside branch policy.
4. Reject PASS when sample_mode=true.
5. Upload the receipt even on failure.

Recommended policies:
- feature/*: PASS, PASS_SAMPLED
- main: PASS
- release/*: PASS

CI MUST NOT:
- treat stale receipts as valid;
- accept PASS_SAMPLED where PASS is required;
- accept disagreement between completion_gate.result and terminal_state.
