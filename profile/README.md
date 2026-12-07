# DocSpecialCare

**Care pathways on Stellar.** A patient books a physician, gets referred to a specialist, runs lab tests and collects medication. Every fee is held in escrow by a Soroban smart contract until the service is delivered, and every medical record is end-to-end encrypted in the browser. The patient decides who can open it.

**[Try the live demo on testnet →](https://docspecialcare-web.vercel.app)** (demo personas, no wallet needed, or connect Freighter)

![A 45-second walkthrough of the live demo](https://github.com/docspecialcare/docspecialcare-web/raw/main/docs/demo.gif)

| Repo | What it is | |
| --- | --- | --- |
| [docspecialcare-contracts](https://github.com/docspecialcare/docspecialcare-contracts) | Soroban contract: consult-fee escrow, referrals, lab orders, single-use prescriptions, record access lists | Rust |
| [docspecialcare-sdk](https://github.com/docspecialcare/docspecialcare-sdk) | Typed contract client and browser encryption for records and chat | TypeScript |
| [docspecialcare-web](https://github.com/docspecialcare/docspecialcare-web) | Patient, clinician, lab and pharmacy dashboards; Freighter; video consults | Next.js |

```
 browser ── Freighter signs ──▶ Soroban contract ── escrow (XLM / USDC), referrals, prescriptions,
    │                                                access lists, sha-256 of every record
    └── encrypts with the SDK ──▶ ciphertext store (records, chat), gated by the contract's access lists
```

**What stays off-chain:** all medical content. The chain holds only ids, hashes, payments and who may read what. Read the [design and threat model](https://github.com/docspecialcare/docspecialcare-sdk/blob/main/docs/design.md).

## Contributing

We take part in the [Drips Stellar Wave](https://www.drips.network/wave/stellar). Look for issues labelled `good first issue` and the `complexity:` labels in each repo, read the repo's CONTRIBUTING.md, and ask questions in Discussions. See the [roadmap](https://github.com/docspecialcare/.github/blob/main/ROADMAP.md).

Testnet prototype, not audited, not for real medical use. Licensed Apache-2.0.
