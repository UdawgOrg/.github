<!--
Copyright 2026 Astitv Singh <https://github.com/astitvsingh>.
SPDX-License-Identifier: Apache-2.0
-->

<p align="center">
  <img src="assets/udawg-logo.png" alt="UpDawg logo" width="140" height="140">
</p>

<h1 align="center">UpDawg</h1>

<p align="center">
  <strong>Non-custodial Proof-of-Reserve DeFi on TRON.</strong><br>
  The UDAWG token, its contracts, and the services and apps built around it.
</p>

<p align="center">
  <a href="https://udawg.com">udawg.com</a> ·
  <a href="https://x.com/udawgorg">X</a> ·
  <a href="https://t.me/udawgorg">Telegram</a> ·
  <a href="https://tronscan.org/#/token20/TFLBD1LgA9aqeJqiiUnHAd9q3CUpqvop3k">UDAWG on Tronscan</a>
</p>

---

## 🐶 What UpDawg is

UpDawg is a decentralized, Proof-of-Reserve ecosystem on the TRON network. Every UDAWG in circulation is backed by TRX held by the token contract itself, and anyone can check the reserve on-chain at any time.

- **Non-custodial.** We never hold user funds or signing keys. Wallets sign; our servers only read the chain and serve data.
- **Crypto-only.** No fiat rails, no custodial accounts.
- **Verifiable.** Reserve, supply and price come from the chain, not from our database.

## 🪙 The UDAWG token

| Network      | Contract                             | Notes                              |
| :----------- | :----------------------------------- | :--------------------------------- |
| TRON mainnet | `TFLBD1LgA9aqeJqiiUnHAd9q3CUpqvop3k` | UDAWG v1, 6 decimals, immutable    |
| TRON Shasta  | `TBLUAJ22D6TagPUXjqi5UmqEYx9RdfkiAX` | Testnet copy of v1 for development |

New contracts only reach mainnet through a timelocked multisig proposal.

## 🧱 The platform

We build the platform as separate repositories, in three steps:

| Step | Area       | Repositories                                                                                                                                                                                                    |
| :--: | :--------- | :-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
|  1   | Foundation | infrastructure and specs, [`com-udawg-core`](https://github.com/UdawgOrg/com-udawg-core) (shared TypeScript library), [`com-udawg-contracts`](https://github.com/UdawgOrg/com-udawg-contracts) (TRON contracts) |
|  2   | Services   | identity and SSO (`auth.udawg.com`), the core API, the Telegram adapter, cookieless analytics                                                                                                                   |
|  3   | Apps       | the landing site (`udawg.com`), the operations console (`admin.udawg.com`), the DeFi portal (`dapp.udawg.com`)                                                                                                  |

Shared packages are published to npm under [`@udawgorg`](https://www.npmjs.com/org/udawgorg) with provenance.

## 🛠️ How we work

- **Node.js 26** and **TypeScript** in strict mode, ES modules.
- **Git Flow** branches (`feature/*`, `release/*`, `hotfix/*`) from `develop`, `v*` tags, and **Changesets** for versions.
- Every change starts from an **issue**, lands through a **pull request**, passes the same `npm run check` gate as CI, gets a review, and merges with a **merge commit**.
- Every command runs through an `npm run` script, so local runs and CI behave the same.
- Token and TRX amounts are always `bigint`, never floating point.
- [Conventional Commits](https://www.conventionalcommits.org/) and the Apache-2.0 license header on every source file.

## 🤝 Contributing

Read the `CONTRIBUTING.md` of the repository you want to change, then pick an issue from the [project board](https://github.com/orgs/UdawgOrg/projects/1). Please follow our [Code of Conduct](https://github.com/UdawgOrg/.github/blob/main/.github/CODE_OF_CONDUCT.md).

## 🔒 Security

Please don't open a public issue for a vulnerability. Use **Report a vulnerability** on the repository's **Security** tab, as described in our [security policy](https://github.com/UdawgOrg/.github/blob/main/.github/SECURITY.md).

## 📄 License

Our code is open source under the [Apache License 2.0](https://www.apache.org/licenses/LICENSE-2.0) unless a repository says otherwise.
