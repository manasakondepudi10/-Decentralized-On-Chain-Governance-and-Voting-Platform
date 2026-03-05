# Decentralized Governance & On-Chain Voting Platform

A **full-stack Web3 governance system** that enables communities and decentralized organizations to make transparent decisions directly on the blockchain.

The platform combines **Solidity smart contracts (Hardhat)** with a **Next.js frontend** to provide a seamless decentralized governance experience where users can create proposals, vote securely, and participate in DAO decision-making.

---

## Project Overview

Traditional governance systems lack transparency and trust.
This project demonstrates how blockchain technology can enable decentralized and verifiable decision-making.

The application allows token holders to participate in governance using two voting mechanisms:

- Token Weighted Voting – One token represents one vote.
- Quadratic Voting – Voting power increases quadratically to promote fairer participation.

All voting data and proposal outcomes are stored on-chain, ensuring complete transparency and tamper-proof records.

---

## Project Architecture

The repository is organized into the following components:

```
contracts/     → Solidity smart contracts for governance logic
frontend/      → Next.js Web3 interface with Tailwind CSS
scripts/       → Hardhat deployment scripts
test/          → Automated contract tests
```

---

## Core Features

### Governance Token (ERC-20)

The platform uses a governance token that provides voting rights to holders.

Features include:

- Vote delegation to other addresses
- Snapshot-based voting to prevent manipulation
- Secure and transparent vote accounting

---

## Dual Voting Models

The platform supports two governance models.

#### Standard Voting

Each governance token represents one vote.
```
1 Token = 1 Vote
```
This model is commonly used in DAO governance systems.

#### Quadratic Voting

Quadratic voting reduces the dominance of large token holders by increasing vote cost quadratically.
```
Vote Cost = (Votes Cast)²
```
This encourages participants to vote only on proposals they strongly support.

---

## Web3 Governance Dashboard

The frontend application allows users to interact with the governance contracts through an intuitive interface.

Users can:

- Connect their crypto wallet
- Create governance proposals
- Select the voting model
- Track active proposals
- Cast votes securely on-chain
- Monitor voting outcomes

---

## Technology Stack

#### Blockchain

- Solidity
- Hardhat
- Ethereum Local Network

#### Frontend

- Next.js
- Tailwind CSS
- Ethers.js

#### Development Tools

- Node.js
- Docker

---

## Installation & Setup

Follow the steps below to run the project locally.

1. Install Dependencies
```
npm install
```

2. Start the Local Ethereum Network
```
npx hardhat node
```
This launches a local blockchain for development.

3. Deploy Smart Contracts

Open a new terminal and run:
```
npx hardhat run scripts/deploy.js --network localhost
```
After deployment, copy the generated contract addresses.

4. Configure Frontend

Update the contract addresses inside:
```
frontend/config.ts
```

5. Start the Frontend Application
```
cd frontend
npm install
npm run dev
```

6. Open the Application

Visit:
```
http://localhost:3000
```

---

## Troubleshooting

If you encounter issues while running the project:

- Ensure Node.js v18+ is installed.
- Verify that the deployed contract addresses are correctly added to the frontend configuration.
- Reinstall dependencies if Hardhat build errors occur.

```
rm -rf node_modules
npm install
```

---

## Learning Outcomes

This project demonstrates practical skills in:
- Smart contract development
- DAO governance system design
-  Web3 frontend integration
- Full-stack decentralized application development
- Blockchain-based voting mechanisms

---

## Future Improvements

Possible enhancements include:
- Multi-chain deployment support
- Proposal discussion forums
- Gas-optimized voting contracts
- Token staking based governance
- Off-chain vote aggregation