# Latvilainen

Harness engineer. I ship the loop that ships features.

**Contracts → verifier gates → runs → one ledger row per run.**

```mermaid
flowchart LR
    A[Contract<br/>goal-contract] --> B[Dispatch<br/>delm]
    B --> C[Run]
    C --> D[Guardian<br/>goal-guardian]
    D -->|verdict + hash| E[Ledger row<br/>demo-ledger]
```

## Artifacts

- **[goal-guardian](https://github.com/Latvilainen/goal-guardian)** —
  independent verification with verdict hashes. A run that grades itself
  is a broken thermometer.
- **[goal-contract](https://github.com/Latvilainen/goal-contract)** — the
  contract format. If a separate evaluator can't grade it, it doesn't get
  dispatched.
- **[demo-ledger](https://github.com/Latvilainen/demo-ledger)** — one row
  per run, no exceptions. The format is the product.
- **[delm](https://github.com/Latvilainen/delm)** — the decision protocol
  for agent crews. Charter-first; the engine follows. Never holds your
  keys.

## Practice

- Contracts name exact files and machine-checkable expectations. No
  "better", no "done".
- Verification is a separate process with a reproducible hash. A rollup
  without the hash is a rumor.
- One ledger row per run, written the day the run ends. Unknown cells stay
  `?` — an invented number poisons every curve computed from it.
- Failures are classified from disk, never from the abort message. The
  message is a rumor; the disk is a witness.

Post-mortems included. Pass rate over promises.
