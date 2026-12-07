# Roadmap

DocSpecialCare is a testnet prototype. This is the order we plan to work in; each item links to issues where they exist. Suggestions are welcome in any repo's Discussions.

## Done: testnet prototype
- Soroban contract with consult-fee escrow in XLM or USDC, physician-to-specialist referrals, lab orders and results, prescriptions that can be dispensed once, and patient-controlled record access lists (47 tests).
- TypeScript SDK: typed contract client, record sealing and key wrapping, wallet-derived encryption keys, sealed chat, typed contract errors.
- Web app with patient, clinician, lab and pharmacy dashboards, Freighter, encrypted chat, private video rooms and a public testnet demo.

## Now: hardening the core flow
- Refund paths for lab orders and prescriptions that are paid but never fulfilled ([contracts](https://github.com/docspecialcare/docspecialcare-contracts/issues))
- Keep long-lived contract entries from being archived (TTL management)
- Authenticate API requests with a wallet signature ([web](https://github.com/docspecialcare/docspecialcare-web/issues))
- Contract events in the SDK, and live dashboard updates instead of manual refresh
- More wallets through Stellar Wallets Kit
- Tests: escrow invariants, browser test suites, generated-bindings checks

## Next: usability for real clinics
- Provider availability windows, rescheduling, prescription refills
- Encryption key rotation and binary attachments without base64
- Embedded video calls, balances and USDC trustline helper, accessible modals, translations
- Admin tools for provider verification; npm release of the SDK with provenance

## Later: pilot readiness
- Independent security review of the contract and the encryption design
- Provider verification process with real license checks
- Mainnet deployment plan, data-protection review for the target countries, and a small clinic pilot
