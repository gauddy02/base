# Post-Quantum Readiness Checklist

> Contributor research draft. This checklist is intended to support discussion and planning. It does not claim that Base is currently vulnerable, recommend an immediate cryptographic migration, or define Base protocol policy.

## Purpose

Prepare teams to evaluate the long-term impact of cryptographically relevant quantum computers on systems that rely on elliptic-curve cryptography. The practical first step is inventory and crypto-agility, not an uncoordinated change to account or transaction signatures.

## 1. Build a cryptographic inventory

For each component, record:

- The algorithm and library used for key generation, signing, verification, and key agreement.
- Where public keys, signatures, certificates, and long-lived secrets are stored or transmitted.
- Whether the component is consensus-critical, user-facing, operational infrastructure, or an external dependency.
- The protocol or data format that would need to change if the algorithm were replaced.
- The responsible team, upstream maintainer, and upgrade path.

Include wallets, account abstraction systems, transaction authorization, validator or operator infrastructure, RPC authentication, bridges, signing services, deployment tooling, and backup/recovery procedures where applicable.

## 2. Classify exposure and migration constraints

For each inventory item, assess:

- **Confidentiality lifetime:** could encrypted information captured today need to remain secret for many years?
- **Forgery impact:** could a future attacker use a broken signature scheme to impersonate an account, service, or operator?
- **Upgradeability:** can keys or algorithms be rotated without changing user-visible identifiers or deployed contracts?
- **Coordination needs:** does migration require wallet, client, contract, sequencer, bridge, or ecosystem-wide support?
- **Recovery path:** what happens to users or services that cannot upgrade promptly?

Prioritize systems based on impact, exposure, and realistic migration lead time rather than treating every dependency as equally urgent.

## 3. Track standards and ecosystem work

Maintain a reviewed reference list instead of selecting algorithms ad hoc. Relevant NIST standards include:

- FIPS 203 (ML-KEM), for post-quantum key encapsulation.
- FIPS 204 (ML-DSA), for post-quantum digital signatures.
- FIPS 205 (SLH-DSA), for stateless hash-based digital signatures.

These standards solve different problems; key encapsulation is not a drop-in replacement for transaction signatures. Track Ethereum ecosystem research and wallet/client proposals separately, and record the date and version of every reviewed reference.

## 4. Design for crypto-agility

Where architecture permits:

- Avoid hard-coding one signature algorithm into interfaces that could reasonably support versioning.
- Define explicit algorithm and key-version identifiers in new formats.
- Plan how verification rules, address derivation, hardware wallets, signing APIs, and recovery flows would evolve.
- Keep migration paths backward-compatible where safe, with clear deprecation and cutoff procedures.
- Test larger public keys and signatures against transaction-size limits, calldata costs, RPC limits, hardware constraints, and latency budgets.
- Document which layers can be upgraded independently and which require coordinated protocol changes.

Do not introduce a new signature scheme into consensus-critical paths without formal security review, interoperability analysis, and maintainer approval.

## 5. Define migration and incident planning

A readiness plan should identify:

- Decision owners and criteria for initiating a migration.
- How users would learn that keys or accounts need upgrading.
- How legacy and upgraded signatures would coexist, if coexistence is safe.
- How lost, dormant, or inaccessible accounts would be handled.
- How signing infrastructure, backups, and recovery materials would be rotated.
- How emergency changes would be tested, communicated, and rolled back where possible.

Avoid promising that every existing account can be migrated automatically; account and contract designs may impose different constraints.

## 6. Validate assumptions with tests

Useful research and test tasks include:

- Dependency scans for cryptographic primitives and transitive libraries.
- Benchmarks for candidate signature sizes, verification cost, memory use, and throughput.
- Compatibility tests across wallets, clients, RPC services, and hardware signers.
- Threat-model reviews for downgrade, algorithm-confusion, key-substitution, and recovery attacks.
- A documented process for periodically refreshing the inventory and standards review.

## Suggested first deliverable

Start with a table listing each cryptographic use, its current algorithm, owner, upgrade constraints, and review status. This makes unknowns visible without implying that a protocol change has already been selected.

## Maintainer review questions

1. Which repository or team should own a public-facing readiness inventory?
2. Are there existing Base or Ethereum ecosystem documents that should be linked instead of duplicated?
3. Which components, if any, are appropriate for an external contributor to assess?
4. Would maintainers prefer this checklist as a standalone guide, or as a section in existing security documentation?

## References

- [NIST FIPS 203: Module-Lattice-Based Key-Encapsulation Mechanism Standard](https://csrc.nist.gov/pubs/fips/203/final)
- [NIST FIPS 204: Module-Lattice-Based Digital Signature Standard](https://csrc.nist.gov/pubs/fips/204/final)
- [NIST FIPS 205: Stateless Hash-Based Digital Signature Standard](https://csrc.nist.gov/pubs/fips/205/final)
- [NIST Post-Quantum Cryptography project](https://www.nist.gov/pqcrypto)
