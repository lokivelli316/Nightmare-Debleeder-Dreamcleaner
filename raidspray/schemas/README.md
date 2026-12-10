# raidspray schemas

Machine contracts for a `raidspray` implementation. All are JSON Schema Draft 2020-12.

| File | Purpose |
|---|---|
| `invocation.schema.json` | input to raidspray |
| `scope.schema.json` | scope lock record (phase 1) |
| `source-access-decision.schema.json` | gate decision (phase 2) |
| `test-plan.schema.json` | hashed plan of all tests |
| `test-result.schema.json` | per-test evidence |
| `verification-pair.schema.json` | primary vs second-path pairing |
| `bug-finding.schema.json` | one material finding |
| `bug-family.schema.json` | grouped findings by shared root cause |
| `bug-hop-graph.schema.json` | the adjacency probe graph |
| `fix-record.schema.json` | fix + mandatory retest refs |
| `regression-result.schema.json` | regression suite outcome |
| `completion-gate.schema.json` | the gate decision |
| `execution-receipt.schema.json` | full run receipt |
| `recovery-state.schema.json` | resume state |

Validation rules that MUST be enforced by a conformant implementation:

1. `completion-gate.schema.json` forbids `result == PASS` when `sample_mode == true`.
2. `completion-gate.schema.json` forbids `result == PASS` when any boolean guard is false.
3. `verification-pair.schema.json` requires `materially_different == true` to carry two result IDs.
4. `execution-receipt.schema.json` requires `terminal_state` to match `completion_gate.result` under the DENIED conditional; implementations SHOULD also assert equality in all states.
5. `fix-record.schema.json` requires `neighbor_retest_test_ids` non-empty — a fix with no neighbor retest is schema-invalid.
6. `bug-hop-graph.schema.json` requires at least 2 nodes — a graph with only the origin bug is schema-invalid.
