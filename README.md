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

## The cast

A wave runs a small crew per task — the worker never grades its own work.

```mermaid
flowchart LR
    W[worker] --> TL[tests]
    W --> GL[git]
    W --> SK[skeptic]
    TL --> CN[consensus]
    GL --> CN
    SK --> CN
    CN --> SY[synthesize]
    SY --> LN[learn]
```

## Use it with your harness

Three steps, stdlib Python, no framework:

```bash
# 1. write the contract — exact files, verifyCmds with expected output
#    (template: goal-contract) -> goal.json

# 2. run the guardian — exit 0 pass, 1 code failure, 2 infra failure
python3 scripts/wave_guardian.py --goals goal.json   # from a goal-guardian checkout

# 3. one ledger row, verdict_hash included
python3 scripts/fast_goal_closeout.py \
  --goal goal.json --run-id run-001 --ledger LEDGER.md
```

**Works with any loop** — no framework to adopt. The guardian is stdlib
Python 3.10+, zero dependencies, no network: anything that can run a shell
command can call it (Claude Code, a cron script, CI, your own runner). The
gates are whatever you write — `pytest`, `grep`, `curl`, a build command:
anything with an exit code or an output string.

[delm](https://github.com/Latvilainen/delm) is the one runtime-coupled
artifact: the orchestration engine is built on
[pi](https://github.com/earendil-works/pi) (Node ≥22).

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
