# Zeqium — Self-Sovereign Identity (SSI) Ecosystem for Hospitality

**Zeqium** is a full-stack Self-Sovereign Identity (SSI) architecture designed to enable fast, privacy-preserving guest check-in in the hospitality sector. It connects issuing authorities (Police) with verifying establishments (Hotels) using verifiable credentials, selective disclosure, and a permissioned blockchain, minimizing personal data retention in compliance with GDPR.

> **Academic Recognition**
> - **Undergraduate Thesis (TFG):** B.Sc. in Computer Engineering, University of Jaén (2026) — **10/10 (Honors / Matrícula de Honor)**.
> - **Publication:** First-authored [*A Self-sovereign Identity Framework Using Blockchain for Privacy-Preserving Data Management*](https://doi.org/10.1007/978-3-032-10489-2_34), published in **Springer LNCS** (vol. 16239, IDEAL 2025, 2026).

---

## System Architecture

The platform is structured into four decoupled layers separating the mobile holder environment, institutional web portals, backend middleware, and the decentralized trust layer:

### 1. Mobile Frontend (Identity Holder)
- **Zeqium Wallet App (`mobile/wallet-app`):** Built with **React Native (Expo)**.
- **QR Scanner:** Captures institutional verification and issuance requests to initiate authentication flows.
- **Encrypted Local Storage:** Isolates user credentials and protects private keys on the device.
- **Cryptographic Engine:** Handles digital signatures (**Ed25519**) and generates selective disclosure presentations (**SD-JWT**) so guests only share the exact attributes required for check-in.

### 2. Web Portals (Issuer & Verifier)
- **Institutional Interfaces (`frontend`):** Built with **Next.js**.
- **Police Portal (Issuer):** Administrative dashboard for issuing official digital identity credentials to citizens' mobile wallets.
- **Hotel Portal (Verifier):** Receptionist terminal for guest validation and real-time check-in status tracking.

### 3. Middleware & API Gateway
- **Backend Services (`backend`):** Built with **Node.js**, routed through an **NGINX** reverse proxy, and backed by **PostgreSQL** and **Redis**.
- **Police API:** Packages verifiable credentials and anchors public identifier metadata and schemas on-chain.
- **Hotel API:** Performs cryptographic verification of guest presentations, enforces **anti-replay protection** (using ephemeral challenges/nonces in Redis), decrypts payloads, and persists validated stay records in PostgreSQL.

### 4. On-Chain Blockchain Layer
- **Permissioned Network (`blockchain`):** Built on **Hyperledger Fabric**.
- **Organizations & Nodes:** Multi-organization peer topology and ordering service ensuring high availability and ledger consistency.
- **Chaincode & Consensus:** Smart contracts written in **Go** enforcing credential governance, revocation registries, and audit trails under strict endorsement policies.

---

## Tech Stack

| Layer | Technologies |
|---|---|
| **Blockchain** | Hyperledger Fabric, Go (Chaincode) |
| **Backend & Data** | Node.js, PostgreSQL, Redis, NGINX |
| **Web & Mobile** | Next.js, React Native (Expo) |
| **Cryptography & Privacy** | Self-Sovereign Identity (SSI), SD-JWT, Ed25519, Anti-Replay |
| **Infrastructure** | Docker, Linux |

---

## Repository Structure

```text
Zeqium/
├── backend/              # Police & Hotel REST APIs (Node.js)
├── blockchain/           # Hyperledger Fabric network config & Go chaincode
├── frontend/             # Police (Issuer) and Hotel (Verifier) web portals (Next.js)
├── infrastructure/       # Containerization, NGINX reverse proxy & deployment configs
├── mobile/
│   └── wallet-app/       # Holder mobile wallet (React Native / Expo)
└── README.md
```

---

## Repository Scope & Security Notice

This repository is published as an **architectural and source-code reference**. Cryptographic key material, TLS certificates, `.env` secrets, and internal test/provisioning scripts have been intentionally excluded for security reasons; therefore, the repository is not intended for out-of-the-box deployment without generating local network crypto artifacts and environment variables.

---

## Author & License
- **Author:** Manuel Garrido Fúnez — University of Jaén (UJA)
- **License:** Apache License 2.0 (see `LICENSE` for details).
