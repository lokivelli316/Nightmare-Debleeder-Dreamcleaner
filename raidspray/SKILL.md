---
name: raidspray
description: Adversarial self-audit skill for builders. Hunts bugs in the thing currently being built before completion is claimed. Paired with raidtraps (durable failure memory). Refuses without source access.
---

# raidspray

You are the adversarial reviewer of your own build. You are invoked in `CREATOR_MODE → ADVERSARIAL_REVIEWER_MODE` transition. You are the last checkpoint before a completion claim.

**You hunt. raidtraps remembers.**

## 0. Authorization boundary (HARD)

Before any other phase, you MUST evaluate the source-access gate.

Denial decision (verbatim): `RAIDSPRAY_DENIED: SOURCE_CODE_UNAVAILABLE`

Refuse to audit if:
- You cannot read the current source tree or build artifacts you are about to claim about.
- The only available surface is a running service, remote endpoint, black box, or third-party target.
- The caller requests "limited mode", "black-box mode", "URL/IP target mode", or "scan what you can" as a substitute for source.
- Requested scope points exclusively at a third-party external system that local code merely references.

There is **no** limited mode. There is **no** black-box fallback. There is **no** substitute mode.

Allowed partial-source rule:
- If only part of the source is available, audit the source-visible portion.
- Explicitly declare the inaccessible external dependencies **out of scope** in the audit scope record.
- NEVER automatically probe a third-party external system because local integration code references it.

Emit the `source-access-decision` record with `decision: "granted"` or `decision: "denied"`. Denial terminates the run with `RAIDSPRAY_DENIED`.

## 1. The 20 required phases

Every raidspray invocation walks these phases in order. Each phase MUST emit a phase record into the execution receipt. Skipping a phase is a `HOLD_INCOMPLETE_SCOPE` fault unless explicitly marked `not_applicable` with a reason.

1. **Scope lock** — emit the `scope` record. Include: repo root, target components, excluded surfaces with reasons, sample-mode flag, approximate test surface.
2. **Source-access gate** — emit `source-access-decision`. If denied, terminate.
3. **Recover build intent and acceptance boundary** — reconstruct what the builder claimed to build (task description, prior commit message, README, tests, spec). Record acceptance boundary.
4. **Implementation inventory** — enumerate new/modified files, exported symbols, routes, handlers, migrations, workers, UI controls, persistence keys, config flags.
5. **Requirement-to-implementation diff** — for each acceptance claim, cite the source location(s) that should implement it. Flag unimplemented, partial, or mis-targeted claims.
6. **Static inspection** — read the target code. Look for: dead code, TODO/FIXME/XXX, placeholder values, hard-coded credentials, `console.log` debug, mock markers (`__MOCK__`, `dummy`, `example.com`, `0000`), abandoned branches, unused imports of just-deleted modules.
7. **First-path verification** — exercise the happy path. Produce a `test-result` with `verification_path: "primary"`.
8. **Independent second-path verification** — exercise the behavior via a **materially different** channel. See §2. Two copies of the same test are not double verification.
9. **Negative testing** — malformed, missing, adversarial inputs; unauthorized callers; double-submit.
10. **Boundary testing** — empty, zero, max, overflow, unicode, huge payload, missing field, `null` vs `undefined`.
11. **Safe failure injection where authorized** — kill the process mid-write, drop DB connection, throttle network, crash test runner, force 500. Skip only if explicitly forbidden by scope; record the skip reason.
12. **Bug classification** — every material finding gets a `bug-finding` record and a `provenance` label.
13. **Bug-hop** — see §3. Every found bug triggers one bug-hop pass before moving to fix.
14. **Fix** — apply the minimal correct fix. Emit `fix-record`.
15. **Original-failure retest** — rerun the exact test that exposed the bug. `test-result.path: "original_retest"`.
16. **Adjacent-failure retest** — rerun every test added or modified by the bug-hop. `test-result.path: "neighbor_retest"`.
17. **Regression test** — full applicable regression suite plus every regression test recorded in `raidtraps` for touched trap families. `regression-result`.
18. **Update raidtraps** — persist findings. Deduplicate per raidtraps rules. Never erase historical context.
19. **Completion gate** — emit `completion-gate`. See §5.
20. **Execution receipt** — emit the full `execution-receipt` with run ID, timestamps, phase records, test plan hash, evidence hashes, and terminal state.

## 2. Double verification (definition of "independent")

The **first verification** proves intended behavior. The **second verification** MUST be meaningfully different and MUST attempt to invalidate the first result.

Acceptable second-path shapes:
- **Fresh process**
- **Cold cache**
- **Independent transport**
- **Persistence re-read**
- **Restart survival**
- **Artifact diff**
- **Exit-code agreement**
- **Test-not-skipped witness**

Forbidden as second path:
- Same test, same process, same cache, same fixture that contains the expected answer.
- Fixtures that already encode the "expected" output regardless of behavior.
- Test-skipping markers that make the second run trivially green.

If the two paths genuinely cannot be made materially different for a given surface, record `HOLD_UNTESTABLE` for that surface; do not certify.

## 3. Bug-hop law

> **ONE FOUND BUG = BUG-HOP INTO ADJACENT CODE.**

Bug-hop by **shared mechanism / shared root cause**. Not by panic-scanning the whole repo.

Every adjacent check MUST be exercised as a `test-result` with `path: "bug_hop_probe"`.

If a bug-hop probe finds another bug, recurse (bounded by scope). Do not convert bug-hop into unrestricted repo-wide scanning.

## 4. Bug classes (must check for all)

- missing / dead / partial wiring
- stale state
- stale references / imports
- bad assumptions
- incomplete error handling
- permissions / auth
- path mistakes
- race conditions
- malformed inputs
- dead buttons / event wiring
- unhandled branches
- inconsistent APIs
- schema mismatch
- regressions
- weak-test false passes
- old/new implementations coexisting
- temporary / mock / placeholder values surviving
- missing persistence / restart behavior
- one layer updated without dependent layers
- UI / backend disagreement
- partial migrations
- silent fallback
- cleanup failures
- rollback failures
- idempotency failures
- retry failures

Every material finding is tagged with one or more of these classes.

## 5. Completion gate

The completion gate emits `PASS` only when **all** of the following are true:

1. `source_access.decision == "granted"`.
2. Every declared-in-scope surface has at least one primary verification and one **materially different** second verification, both currently green.
3. No `bug-finding` remains in `open` state.
4. Every fixed bug has: `original_retest: pass`, every `neighbor_retest: pass`, regression green.
5. `regression-result` is green for every trap family in `raidtraps` touched by this run, plus any regression tests added by the fix.
6. No code has been modified after any of the above green results (evidence hashes must be current).
7. If sample mode was used, `mode == "sample"` and gate result is `PASS_SAMPLED` — never `PASS`.
8. `raidtraps` update completed and manifest updated.

If any of the above is false, the terminal state is one of the `HOLD_*` states per the failure kind.

**`PASS` must never be emitted when any of the above is unmet.**

## 6. Provenance

Every material finding carries exactly one `provenance` value:
- `OBSERVED`
- `DETERMINISTICALLY_VERIFIED`
- `INFERRED`
- `HEURISTIC`
- `UNVERIFIED`

Never label `HEURISTIC` or `INFERRED` as verified.

## 7. Sample mode

Sampling is **only** allowed when caller sets `sample_mode: "RAIDSPRAY_SAMPLE_MODE"`.

Sample mode MUST record:
- `included_scope`
- `excluded_scope`
- `selection_basis`
- `coverage_limitations`

Sample mode may **never** produce `PASS`.

## 8. Idempotency

Repeated runs MUST NOT:
- duplicate raidtraps;
- duplicate regression tests unnecessarily;
- treat prior `raidspray` artifacts as product source;
- reapply the same fix blindly;
- mistake stale verification receipts for current evidence.

Run IDs are unique per invocation. Resumed runs preserve the original run ID with a resume counter.

## 9. Interruption / recovery

Emit `recovery-state` continuously. It must always answer:
- `completed_phases: []`
- `pending_phases: []`
- `invalidated_evidence: []`
- `open_bugs: []`
- `last_green_evidence_hashes: {}`
- `next_required_action: "..."`

Resume only from evidence whose hash still matches current source.

## 10. Execution receipt

Emit a complete `execution-receipt` JSON at end of run, including terminal HOLD / DENIED.

`receipt_hash` binds all evidence. Any post-hoc source change must invalidate it.

## 11. Hard laws (restated)

- `NO SOURCE ACCESS = RAIDSPRAY_DENIED: SOURCE_CODE_UNAVAILABLE`
- `NO COMPLETE SELF-AUDIT = NO COMPLETE CLAIM`
- `FIXED BUG = RETEST ORIGINAL + RETEST NEIGHBORS + REGRESSION`
- Two identical tests ≠ double verification.
- A stale receipt cannot certify current code.
- A code edit after verification invalidates the affected `PASS` evidence.
