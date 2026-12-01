# Stellar Raise

    ![Stellar](https://img.shields.io/badge/Stellar-Soroban-7D00FF?style=flat-square&logo=stellar)
    ![Rust](https://img.shields.io/badge/Rust-Smart_Contracts-orange?style=flat-square&logo=rust)
    ![TypeScript](https://img.shields.io/badge/TypeScript-SDK_%26_Frontend-3178C6?style=flat-square&logo=typescript)
    ![License: MIT](https://img.shields.io/badge/License-MIT-green?style=flat-square)

    **Decentralized, transparent crowdfunding built on the [Stellar](https://stellar.org/) network with Soroban smart contracts.**

    Stellar Raise empowers creators to raise funds globally with near-instant finality and minimal fees, while protecting backers through on-chain escrow,
    milestone-based fund releases, and pull-based refunds.

    ---

    ## Repositories

    | Repository | Stack | Description |
    | --- | --- | --- |
    | [`stellar-raise-contracts`](https://github.com/stellar-raise/stellar-raise-contracts) | Rust · Soroban SDK 25.3 | Core on-chain smart contracts (`crowdfund`,
    `factory`, `soroban_sdk_minor`), property-based tests, and deployment scripts |
    | [`stellar-raise-sdk`](https://github.com/stellar-raise/stellar-raise-sdk) | TypeScript · `@stellar/stellar-sdk` | Framework- and signer-agnostic TypeScript SDK
    (`@stellar-raise/sdk`) with typed `CrowdfundClient`, `FactoryClient`, ScVal helpers, and contract error mapping |
    | [`Stellar-raise--frontend`](https://github.com/stellar-raise/Stellar-raise--frontend) | Next.js 16 · React 19 · Tailwind v4 | Web application with Freighter &
    mobile wallet connect, creator analytics, admin moderation console, KYC gating, privacy-first notifications, and `en`/`ar` i18n |

    ---

    ## Architecture

    ```text
    ┌──────────────────────────────────────────────────────────┐
    │  Stellar-raise--frontend  (Next.js App Router + Freighter)│
    └────────────────────────────┬─────────────────────────────┘
                                 ▼
    ┌──────────────────────────────────────────────────────────┐
    │  stellar-raise-sdk        (@stellar-raise/sdk)           │
    │  CrowdfundClient · FactoryClient · SorobanClient         │
    └────────────────────────────┬─────────────────────────────┘
                                 ▼
    ┌──────────────────────────────────────────────────────────┐
    │  stellar-raise-contracts  (Soroban / Stellar Network)    │
    │  FactoryContract ──▶ CrowdfundContract (Escrow & Votes)  │
    └──────────────────────────────────────────────────────────┘
    ```

    ---

    ## Protocol Highlights

    - **On-Chain Escrow & Pull-Based Refunds:** Funds are held securely by Soroban smart contracts. If a campaign is cancelled or misses its funding goal, backers can
    independently claim their refunds on-chain.
    - **Milestone Governance:** Creators can propose milestone schedules where backers vote proportionally to their contributions before tranches are released.
    - **Pluggable KYC Gate:** Optional, admin-configurable compliance gating using external attestation contracts without storing personal data on-chain.
    - **Upgradeable & Audited Patterns:** Admin-authorized WASM upgrades with rollback support, instance/persistent TTL management, and property-based testing via
    `proptest`.
    - **Developer-First SDK:** Any web app, mobile client, indexer, or bot can integrate Stellar Raise campaigns using `@stellar-raise/sdk`.

    ---

    ## Contributing

    We welcome contributions across smart contracts, the TypeScript SDK, and the frontend!

    1. Pick a repository above and check its `README.md` and `CONTRIBUTING.md` for local setup instructions.
    2. Follow [Conventional Commits](https://www.conventionalcommits.org/) (`feat:`, `fix:`, `docs:`, `test:`, `chore:`) when opening pull requests.
    3. Run the repository's build and test checks before submitting your PR.

    ---

    ## License

    All repositories under **Stellar Raise** are open source and licensed under the **MIT License**.

