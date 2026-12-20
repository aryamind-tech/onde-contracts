> ⚠️ **DECOMMISSIONED 2026-05-15.** Onde was retired as a product line; its
> architectural ideas and byte-identity cross-implementation harness were
> carried forward into [CarveTrace](https://github.com/aryamind-tech/carvetrace).
> This repo is preserved read-only for git-archaeology. No new work.

# Onde Contracts

Deterministic verifiable execution. Contract semantics with cryptographic
execution proofs, no blockchain required.

## Status

Post-MVP placeholder repository. Verifiable-execution design is sketched
in spec v3.0 §13.2; first paying customer driving this use case will
fund the implementation. Bootstrap placeholder originally delivered per
audit D1-CRIT-2 / Remediation 3 v3.

## License

Proprietary commercial license — see [`LICENSE`](LICENSE). Source-available
to paying customers under NDA; redistribution prohibited; no auto-conversion
to open source.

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
- **onde-contracts (this repo, proprietary commercial)** — verifiable execution
- onde-store (proprietary commercial) — common deployment companion for event storage;
  not required at runtime
