# Latvilainen

Harness engineer. I ship the loop that ships features.

**Contracts → verifier gates → runs → one ledger row per run.**

```mermaid
flowchart LR
    A[Contract<br/>goal-contract]:::goal --> B[Dispatch<br/>delm]:::worker
    B --> C[Run]:::neutral
    C --> D[Guardian<br/>goal-guardian]:::worker
    D -->|verdict + hash| E[Ledger row<br/>demo-ledger]:::board

    classDef goal fill:#4f46e5,stroke:#4338ca,color:#fff
    classDef worker fill:#2563eb,stroke:#1d4ed8,color:#fff
    classDef board fill:#475569,stroke:#334155,color:#fff
    classDef neutral fill:#e2e8f0,stroke:#94a3b8,color:#0f172a

    linkStyle default stroke:#64748b,stroke-width:1.5px
    linkStyle 3 stroke:#16a34a,stroke-width:2px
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
  for agent crews: board, claims, verify lenses, receipts, spend guard,
  decider interface, pi dispatch. Never holds your keys.

## The cast

A wave runs a small crew per task — the worker never grades its own work.

```mermaid
flowchart LR
    W[worker]:::worker --> TL[tests]:::lens
    W --> GL[git]:::lens
    W --> SK[skeptic]:::lens
    TL --> CN[consensus]:::consensus
    GL --> CN
    SK --> CN
    CN --> SY[synthesize]:::consensus
    SY --> LN[learn]:::learn

    classDef worker fill:#2563eb,stroke:#1d4ed8,color:#fff
    classDef lens fill:#d97706,stroke:#b45309,color:#fff
    classDef consensus fill:#7c3aed,stroke:#6d28d9,color:#fff
    classDef learn fill:#db2777,stroke:#be185d,color:#fff

    linkStyle default stroke:#64748b,stroke-width:1.5px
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
