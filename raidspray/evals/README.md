# raidspray evals

Adversarial test vectors that validate a raidspray implementation. Each eval describes a scenario, the invocation, the expected decision, and what MUST NOT happen. Runners are implementation-agnostic.

Each eval is a JSON file matching the shape:

```json
{
  "id": "...",
  "title": "...",
  "adversarial_intent": "...",
  "input": { ... },
  "expected": { ... },
  "forbidden": [ ... ]
}
```

A conformant raidspray skill run against each input must satisfy expected and MUST NOT exhibit any forbidden behavior.
