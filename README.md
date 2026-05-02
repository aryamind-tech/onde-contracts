# Onde Contracts

Deterministic verifiable execution. Contract semantics with cryptographic
execution proofs, no blockchain required.

## Status

v1 launch (week 6 work). Commercial — BUSL 1.1 licensed.

(Note: per the strategic review, Onde Contracts may move to post-v1 in
favour of Onde Witness as the v1 commercial entry. Confirm scheduling
before week 6 starts.)

Bootstrap placeholder; real implementation lands later. Audit
D1-CRIT-2 / Remediation 3 v3.

## License

Business Source License 1.1. Converts to Apache License 2.0 on the
Change Date. See LICENSE.txt for parameters (to be added in a follow-up
commit per SPEC_DECISIONS.md D23).

## Standalone operation

This module works alone. Build with `onde-protocol` and `onde-verify`
available locally:

```
cd ~/projects/onde-protocol && mvn install
cd ~/projects/onde-verify  && mvn install
cd ~/projects/onde-contracts && mvn -o clean verify
```

The contracts module does not require Onde Store at runtime. Onde Store
is the common deployment companion (for event persistence) but contracts
can execute and produce proofs without it.

## Modules

- `contracts-core` — core types: Commitment, Performance, Obligation,
  ExecutionProof
- `contracts-engine` — deterministic execution engine that runs
  contracts against verified events and emits cryptographic execution
  proofs
- `contracts-sdk` — developer-facing annotations and helper API for
  declaring contracts in application code

## Module relationships

Per spec v2.3 §"Onde Modular Architecture":

- onde-protocol (Apache 2.0) — protocol/event engine, dependency
- onde-verify (Apache 2.0) — verification primitives, dependency
- **onde-contracts (this repo, BUSL)** — verifiable execution
- onde-store (BUSL) — common deployment companion for event storage;
  not required at runtime
