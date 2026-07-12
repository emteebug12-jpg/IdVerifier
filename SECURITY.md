# Security Policy

## Project status

IdVerifier is a **Testnet-only proof of concept**. It has **not been audited**, is **not production-hardened**, and the deployed contract should be treated as disposable. Do not:

- Submit real identity documents, personal data, or anything sensitive through the frontend
- Deploy this contract to Stellar Mainnet
- Rely on this project to protect real user data or funds

Given that context, most findings here are about *hardening a PoC before it becomes production software*, rather than active exploitation of a live system handling real assets.

## Supported versions

There are no tagged releases yet — only `main` is maintained. Security reports should be filed against the current state of `main`.

| Component                      | Status         |
| ------------------------------- | -------------- |
| `contracts/idverifier` (Rust)   | Actively maintained, Testnet only |
| `app/`, `lib/` (Next.js frontend) | Actively maintained |

## Known limitations

These are open, tracked issues rather than secrets — filing a duplicate report for one of these isn't necessary, but linking to relevant code is always welcome:

- `register_id` does not currently call `require_auth()`, meaning any caller can overwrite another address's stored hash. Do not rely on write-protection of stored records until this is resolved.
- The contract has not undergone a third-party security audit.
- The frontend has no automated test suite yet.

Check the repository's [open issues](https://github.com/emteebug12-jpg/Soroban-IdVerify-It/issues) for the current list.

## Reporting a vulnerability

If you find a security issue — in the Soroban contract (`contracts/idverifier/`), the frontend (`app/`, `lib/`), or the deployment/config around them — please report it privately rather than opening a public issue, so there's time to land a fix before details are public.

**Preferred: GitHub Security Advisories**
Use the ["Report a vulnerability"](https://github.com/emteebug12-jpg/Soroban-IdVerify-It/security/advisories/new) button under this repository's Security tab. This opens a private advisory visible only to maintainers.

**Alternative: Email**
If you can't use GitHub Advisories, email **chriseze0@gmail.com** with:

- A description of the issue and its potential impact
- Steps to reproduce (a minimal repro is ideal — e.g. a failing `cargo test` case or a script against Testnet)
- Any suggested fix or mitigation, if you have one

Please **do not** include real identity data or PII in your report, even as an example — synthetic/dummy payloads only.

### What to expect

- Acknowledgement of your report within a few days
- An honest assessment of severity and whether it's in scope (contract logic, auth, transaction handling, and key/credential handling are all in scope; social engineering, and issues requiring physical access to a user's device or unlocked Freighter wallet, are generally out of scope)
- Credit in the fix's commit/release notes, if you'd like it

### Disclosure

Please give maintainers a reasonable window to ship a fix before any public disclosure. Since this is a Testnet PoC, that window can be short — but coordinated disclosure is still appreciated so downstream forks aren't caught off guard.

## Scope

**In scope:**
- `contracts/idverifier/` — Soroban contract logic, storage, and authorization
- `lib/stellar.ts` — transaction building, signing flow, RPC interaction
- `app/` — frontend handling of wallet connections, payload hashing, and rendering of on-chain data

**Out of scope:**
- The Freighter browser extension itself (report to the [Freighter project](https://github.com/stellar/freighter))
- The Stellar network / Soroban RPC infrastructure (report to [Stellar](https://github.com/stellar))
- Issues that only reproduce with a compromised browser, OS, or an already-unlocked wallet
