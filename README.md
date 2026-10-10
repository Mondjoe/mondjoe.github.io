# Charm Capsule — Multi-Chain Wallet & DeFi System

Status: Production  
Control: On-Chain Verified  
Repository Type: Public Wallet Registry and Metadata

---

## Overview

Charm Capsule is a sovereign multi-chain wallet and DeFi system built around public on-chain wallet identities, token activity, and governance metadata.

This repository is a public registry and documentation layer. It does not store private keys or secret values. The live system state is proven on-chain through public wallet addresses and blockchain transaction history.

---

## Public Wallet Registry

### TON
- Primary wallet: `UQCPDtyUU2dTRfCVwav9ZFBWBHlW20l1xSTf5wCrrgOF7IaP`
- Versioned wallets: `w2r1`, `w2r2`, `w3r1`, `w3r2`, `w4r2`, `w5`, `v5r1`
- Secondary TON wallet: `UQB0DYZ_eGKnunsHa0O4DDrwZ_Fn2Io1WfapGrsNG9Wksnyh`

### Ethereum
- Wallet: `0x8dAc7abeB90807DC548d75d3F9dEC2f29E79B484`

### Tron
- Wallet 1: `TQPnAZe5eys7NU65ve5ucFqUVTMDxjX1ec`
- Wallet 2: `TFfiXvQVS61fS4PxNhg3ofVvLs8J1RzkiN`

### Solana
- Wallet: `UQCPDtyUU2dTRfCVwav9ZFBWBHlW20l1xSTf5wCrrgOF7IaP`

---

## On-Chain Proof

All wallet activity and ownership are verifiable on the public blockchain explorers:

- Ethereum: https://etherscan.io
- TON: https://tonscan.org
- Solana: https://explorer.solana.com
- Tron: https://tronscan.org

This repository is a registry and identity layer. The actual proof of ownership, balances, token movement, and account history live on-chain.

---

## Contract & Wallet Versions

Based on the canonical TON reference contract:

- TON Wallet Contract v5: https://github.com/ton-blockchain/wallet-contract-v5

Supported wallet versions:

- w2r1
- w2r2
- w3r1
- w3r2
- w4r2
- w5
- v5r1

---

## Core Features

- Multi-wallet management
- Swap and staking flows
- Multisig support
- NFT and collectible handling
- Gas / battery management
- Governance metadata
- Cross-chain asset visibility

---

## Registry Files

- `wallet-registry.json` — public wallet registry
- `capsule.json` — metadata and protocol registry
- `manifest.json` — PWA metadata
- `Assets/` — related graphics and identity assets

---

## Security Policy

- Private keys are never stored in this repository.
- Only public wallet addresses and public contract references are kept here.
- All verification is done via public blockchain explorers.

---

## Status

Public wallet registry active.  
On-chain proof active.  
No third-party service dependency required.
