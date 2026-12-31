# hOUR Solana Consent Kit (`hour-chain-solana`)

**Open-source passkey consent and creator-rights attestations on Solana.** Part of [hOUR Chain](https://github.com/witchinghourartcollective/hOUR-Chain), the creator-rights, provenance, approvals, and settlement protocol from Witching Hour Music (Savannah, GA).

This repository is the Solana workstream: a native `hour-consent` program, a TypeScript SDK, a draft specification, and shared test vectors. A collaborator can approve a specific split version with a P-256 signature; the program records that approval on Solana after checking the native secp256r1 precompile result.

> **Status: pre-alpha (Milestone 1 scaffold).** Not audited. Not deployed to devnet or mainnet. The program ID in the code is a placeholder. Do not use it for real rights decisions or funds.

[![CI](https://github.com/witchinghourartcollective/hour-chain-solana/actions/workflows/github-actions-ci.yml/badge.svg)](https://github.com/witchinghourartcollective/hour-chain-solana/actions/workflows/github-actions-ci.yml)

## Summary

When a song comes out, who agreed to which credits and splits usually lives in text threads. Most collaborators do not have crypto wallets. This kit is meant to let a collaborator approve a specific split version with a **passkey** (Face ID / Touch ID / security key) and record that approval **verifiably on Solana**.

Milestone 1 implements the raw-digest consent path used by software P-256 keys. Browser WebAuthn assertions, a rotatable contributor registry, SAS attestations, and any cluster deployment are later milestones.

## hOURs and real creative time

**Spending hOURS like currency: make the real hours behind creative work visible, attributable, and compensable.**

The hOUR Chain (HBC) product model connects hOURs to actual hours spent producing, engineering, rehearsing, performing, designing, and doing other creative work. Participants should be able to document their time, attach supporting evidence, mutually approve contributions, and connect approved records to agreed fees, rights splits, or revenue-sharing terms.

An approved hour is a contribution record. Its monetary value and any associated rights depend on the participants' agreement. The time record, rights agreement, payment obligation, and settlement receipt must remain distinct and traceable. This concept does not establish a token conversion rate or change the current token model.

This is a product and implementation requirement; the complete time-recording and approval workflow is not claimed as implemented. See [Real-hours contribution model](https://github.com/witchinghourartcollective/hOUR-Chain/blob/main/docs/TIME-CONTRIBUTIONS.md) for the workflow, integration boundaries, and future GCUL adapter requirements.

GCUL status: accounts and a test transfer are verified on the no-value `integration-testing` network; the adapter is not implemented. See [GCUL integration-testing status](https://github.com/witchinghourartcollective/hOUR-Chain/blob/main/docs/GCUL-INTEGRATION-TESTING.md).

## Why this kit exists

- **Passkey consent:** P-256 signatures verified by Solana's native `Secp256r1SigVerify` precompile ([SIMD-0075](https://github.com/solana-foundation/solana-improvement-documents/blob/main/proposals/0075-precompile-for-secp256r1-sigverify.md)). No seed phrase, wallet, or custodial key.
- **Solana Attestation Service records:** open schemas (contributor credit, split version, consent receipt, settlement receipt) so any app can verify them. Schema drafts live in this repo; no SAS credential has been created on any cluster.
- **Links to hOUR post-quantum-signed records:** each record can commit to an hOUR Chain event signed off-chain with ML-DSA-65 (FIPS 204). The boundary is explicit: Solana, secp256r1, and Base are not quantum-safe.
- **USDC split reference flow:** deterministic payout math producing settlement instructions for **Base** (the existing external settlement reference), whose receipts are attested back on Solana. This repository does not execute payments.

**Chain roles:** [ADR-0008](https://github.com/witchinghourartcollective/hOUR-Chain/blob/main/docs/ADR-0008-solana-filecoin-ibc.md) restores Solana consent/attestations as an active major workstream. Cosmos EVM remains the sovereign hOUR Chain L1, Filecoin archives evidence, and existing Base integrations remain separate. The development pause is lifted; program deployment, real browser WebAuthn, and verified Cosmos ingestion remain gates. See [Launch gates](docs/LAUNCH-GATES.md).

## What works today

| Component | Status |
| --- | --- |
| `programs/hour-consent` (native Rust, `solana-program` component crates; no Anchor) | `RecordConsent`: reads the preceding secp256r1 precompile instruction via the instructions sysvar; enforces single signature, no cross-instruction references, digest match, passkey-bound contributor ID, expiry, PDA address, and replay protection; creates a 235-byte consent record PDA. Embeds `security.txt`. Builds to SBF with `cargo build-sbf`. |
| End-to-end tests (LiteSVM with Agave precompiles) | 6 tests send real transactions: valid consent recorded; replay rejected; invalid signature rejected by the precompile; signature over different fields rejected; missing precompile rejected; expired consent rejected. |
| Rust unit tests | 9 tests, including cross-language test vectors. |
| `sdk/ts` TypeScript SDK (`@solana/kit`, `@noble/*`) | Consent digest, contributor key ID, secp256r1 instruction builder, DER→compact low-S conversion (for WebAuthn signatures), RecordConsent encoding, PDA derivation, instruction pair builder, USDC split allocation, Base settlement-instruction builder, and `prepareSocialFiConsent`. 11 tests. Not published to npm. |
| Shared test vectors | `spec/test-vectors/consent-v1.json` (documented test key only), checked by both Rust and TS. |
| Spec | `docs/spec.md` Draft 0.1 |
| SocialFi consent helper | `prepareSocialFiConsent` maps a registered work ID and independently reviewed split document to the existing raw-digest consent fields. See [SocialFi consent boundary](docs/SOCIALFI.md). |

## What is not implemented

| Component | Status |
| --- | --- |
| **WebAuthn assertion format** (browser passkeys) | M1 signs the raw consent digest (software P-256 keys). Real browser passkeys sign `authenticatorData ‖ SHA-256(clientDataJSON)`. On-chain clientData/challenge/origin/rpId checks are M2. |
| Rotatable contributor registry | M2 (M1 binds contributor ID to one passkey; no rotation). |
| SAS credential/schemas on-chain, attestation issuing | M2 (drafts in `docs/spec.md` §5, `sdk/ts/src/sas.ts`). |
| Devnet/mainnet deployment, audit | M2 / M3. |
| Executing payments | Out of scope here; the split flow only computes instructions. |
| Full creative-time recording and approval workflow | Product requirement of hOUR Chain; not implemented in this repository. |

## Roadmap

Planned milestones, as previously documented for a pending Solana Foundation grant proposal:

1. **M1: Open spec + repo + passkey spike.** Spec, schemas, threat model, ADR-0004, scaffold program/SDK/CI. This repository covers the scaffold, spec, and tests. Still to do: a real browser-passkey devnet spike and a written threat model.
2. **M2: Devnet program + SDKs.** WebAuthn assertion verification, contributor registry, SAS attestations, TS SDK + CLI, React/WebAuthn helpers, Rust client crate, ≥90% SDK coverage.
3. **M3: Audit + mainnet + PQC commitments + first pilot.** Independent audit, mainnet with multisig upgrade authority, ML-DSA-65 commitment verification, Base settlement-receipt loop, first real release with ≥3 collaborators approving by passkey (≥2 without a crypto wallet).
4. **M4: Adoption, reference app, docs.** Free reference app for independent artists, three tutorials, external integrations.
5. **M5: Six months of maintenance.**

## Layout

```
programs/hour-consent/                 native Solana program (Rust)
tests/litesvm/                         end-to-end tests against the compiled .so in LiteSVM
sdk/ts/                                TypeScript SDK + tests
spec/test-vectors/                     shared cross-language vectors
docs/spec.md                           consent & attestation specification
docs/LAUNCH-GATES.md                   remaining deployment and WebAuthn gates
docs/SOCIALFI.md                       SocialFi consent boundary
.github/workflows/github-actions-ci.yml
.well-known/security.txt               security contacts (also embedded in the program)
```

## Build and test

Requirements: Rust stable, [Agave CLI](https://docs.anza.xyz/cli/install) (`cargo build-sbf`), Node ≥ 20. LiteSVM's precompile support builds OpenSSL, so `make`, `perl`, and `pkg-config` are needed. On Debian/Ubuntu, `libssl-dev` is also required.

```sh
cargo fmt --all -- --check
cargo clippy --workspace --all-targets -- -D warnings
cargo build-sbf --manifest-path programs/hour-consent/Cargo.toml   # builds target/deploy/hour_consent.so
cargo test --workspace                                             # unit + LiteSVM e2e (e2e skips if .so missing)
cd sdk/ts && npm ci && npm test
```

To regenerate the shared vectors after a layout change:

```sh
cd sdk/ts && npm run vectors
```

## CI

GitHub Actions runs fmt, clippy, `cargo build-sbf`, Rust unit + LiteSVM tests, and the TypeScript SDK tests on Ubuntu. The workflow is [`.github/workflows/github-actions-ci.yml`](.github/workflows/github-actions-ci.yml). Passing CI is not deployment evidence.

## Related repositories

- hOUR Chain protocol: https://github.com/witchinghourartcollective/hOUR-Chain
- hOUR Chain Filecoin evidence module: https://github.com/witchinghourartcollective/hour-chain-filecoin
- Witching Hour SocialFi app prototype: https://github.com/witchinghourartcollective/witching-hour-socialfi

## Contributing and security

See [CONTRIBUTING.md](CONTRIBUTING.md) and [SECURITY.md](SECURITY.md). Report vulnerabilities privately; do not open a public issue for anything that could expose creator data, credentials, or keys.

## License

Licensed under either of [Apache License 2.0](LICENSE-APACHE) or [MIT](LICENSE-MIT), at your option. `SPDX-License-Identifier: MIT OR Apache-2.0`
