# 🛡️ Boundless Identity SDK

### The Unified Wallet Abstraction & Auth Layer for Stellar

**Boundless Identity SDK** is a high-level TypeScript library designed to bridge the gap between traditional Web2 authentication and Web3 on-chain accountability. Built on top of the **Stellar Smart Account Kit**, it provides seamless **Passkey (WebAuthn)** onboarding and integrates directly with **Better-Auth** to keep your user sessions and smart wallets in perfect sync.

## ✨ Features

* **Zero-Seed Phrase Onboarding:** Uses FaceID/TouchID to create and manage Stellar Smart Accounts.
* **Better-Auth Integration:** A first-class plugin to sync Stellar addresses and credentials with your backend database.
* **Multi-Site Ready:** Designed to work across subdomains (e.g., `bounties.boundlessfi.xyz`, `boundlessfi.xyz`) with unified sessions.
* **Gasless Transactions:** Built-in relayer support to sponsor user fees for a truly frictionless experience.
* **On-Chain Accountability:** Native support for **TrustlessWork** escrow and milestone-based authorizations.

## 🚀 Quick Start

### 1. Installation

```bash
pnpm add @boundless/identity-sdk
```
```bash
npm install @boundless/identity-sdk
```

### 2. Client Setup

```typescript
import { BoundlessSDK } from "@boundless/identity-sdk";

const sdk = new BoundlessSDK({
  network: 'testnet',
  rpcUrl: process.env.NEXT_PUBLIC_STELLAR_RPC,
});

// Create wallet and sync with Better-Auth session
const { address } = await sdk.connect();

```

### 3. Better-Auth Plugin (Server)

```typescript
import { auth } from "./auth";
import { boundlessPlugin } from "@boundless/identity-sdk/plugins/better-auth";

export const auth = betterAuth({
    plugins: [
        boundlessPlugin() // Automatically extends user schema with stellarAddress
    ]
});

```

## 🛠️ Architecture

The SDK acts as an orchestration layer:

1. **Frontend:** Invokes `smart-account-kit` for Passkey ceremonies.
2. **Auth:** Communicates with **Better-Auth** to link the biometric credential to a standard user session.
3. **Blockchain:** Deploys and manages a Soroban-based Smart Account on the Stellar network.
