<div align="center">

# AssetFlow

### Tokenize real-world assets. Trade fractional shares with instant, on-chain liquidity.

[![Live Demo](https://img.shields.io/badge/Live_Demo-assetflow--wheat.vercel.app-000000?style=for-the-badge&logo=vercel)](https://assetflow-wheat.vercel.app)
[![Network](https://img.shields.io/badge/Network-Ethereum_Sepolia-627EEA?style=for-the-badge&logo=ethereum&logoColor=white)](https://sepolia.etherscan.io/address/0xc936f9ea3866B3c4da21FBB25509db74197503A9)

![Next.js](https://img.shields.io/badge/Next.js-16-000000?logo=nextdotjs)
![React](https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=black)
![TypeScript](https://img.shields.io/badge/TypeScript-5.9-3178C6?logo=typescript&logoColor=white)
![Solidity](https://img.shields.io/badge/Solidity-0.8.20-363636?logo=solidity)
![Hardhat](https://img.shields.io/badge/Hardhat-2.27-FFF100?logo=hardhat&logoColor=black)
![OpenZeppelin](https://img.shields.io/badge/OpenZeppelin-5.4-4E5EE4)
![Tailwind](https://img.shields.io/badge/Tailwind-4-06B6D4?logo=tailwindcss&logoColor=white)
![Playwright](https://img.shields.io/badge/Tested_with-Playwright-2EAD33?logo=playwright&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-green)

</div>

---

## Table of Contents

- [Overview](#overview)
- [Key Features](#key-features)
- [Architecture](#architecture)
- [How It Works](#how-it-works)
- [Bonding-Curve Pricing](#bonding-curve-pricing)
- [Tech Stack](#tech-stack)
- [Smart Contract API](#smart-contract-api)
- [Application Routes](#application-routes)
- [Project Structure](#project-structure)
- [Getting Started](#getting-started)
- [Testing and CI](#testing-and-ci)
- [Deployment](#deployment)
- [Security Notes and Known Limitations](#security-notes-and-known-limitations)
- [Roadmap](#roadmap)
- [Contributing](#contributing)
- [License](#license)

---

## Overview

High-value assets such as real estate, art and private equity are expensive, illiquid and hard to sell. **AssetFlow** is a full-stack Web3 dApp that lets anyone launch an asset as an ERC-20 token and lets investors buy and sell fractional shares at any time.

Instead of an order book, each asset has its own **linear bonding curve**: the smart contract is always the counterparty, quotes a deterministic price for any trade size, and mints or burns shares against an ETH reserve. Rental income can be deposited into the asset contract and claimed by shareholders pro-rata.

> **Status:** working prototype deployed on **Ethereum Sepolia testnet**. It is a portfolio and learning project, not audited and not for real funds.

## Key Features

| For asset owners | For investors |
| --- | --- |
| Launch an asset in one transaction through a factory contract | Connect with MetaMask, Coinbase Wallet or WalletConnect (RainbowKit), with no sign-up |
| Upload a cover image to IPFS (Pinata) and store its URI on-chain | Buy and sell shares 24/7 with live price quotes |
| Deposit rental income in ETH for distribution | Track holdings and portfolio value in a dashboard |
| Pause or resume trading from an owner-only admin panel | Claim pro-rata rental income on demand |

**Also included:** command palette (`Cmd/Ctrl + K`), toast notifications, animated landing page, responsive dark UI, Dockerfile, and a Playwright end-to-end test workflow.

## Architecture

```mermaid
flowchart LR
    U["Investor or asset owner"] --> W["Wallet via RainbowKit<br/>MetaMask, Coinbase, WalletConnect"]
    W --> F["Next.js 16 frontend<br/>React 19, wagmi, viem"]
    F -->|"read and write"| AF
    F -->|"image upload"| P["Pinata IPFS"]
    F -.->|"JSON-RPC"| R["Alchemy Sepolia RPC"]
    subgraph S["Ethereum Sepolia"]
        AF["AssetFactory"] -->|"deploys one per asset"| AT["AssetToken<br/>ERC-20 + bonding curve + rent"]
    end
```

**Design in one line:** a factory deploys an independent `AssetToken` contract per asset, so every asset has its own supply, price curve, ETH reserve and owner.

## How It Works

```mermaid
sequenceDiagram
    actor Owner
    actor Investor
    participant UI as Next.js dApp
    participant F as AssetFactory
    participant T as AssetToken

    Owner->>UI: Name, symbol, base price, cover image
    UI->>UI: Upload image to Pinata (IPFS)
    UI->>F: createAsset(name, symbol, basePrice, metadataURI)
    F-->>T: deploy new AssetToken (owner = caller)
    Investor->>UI: Choose number of shares
    UI->>T: getBuyPrice(amount) [view]
    Investor->>T: buyShares(amount) + ETH
    T-->>Investor: mint shares, refund excess ETH
    Owner->>T: depositRent() + ETH
    Investor->>T: claimRent()
    T-->>Investor: pro-rata ETH payout
    Investor->>T: sellShares(amount)
    T-->>Investor: burn shares, refund ETH from reserve
```

## Bonding-Curve Pricing

Each token uses a linear price curve over its current supply `S`:

```
price(S) = basePrice + slope * S          where slope = basePrice / 1000
```

The cost of buying `A` shares is the area under the curve between `S` and `S + A`:

```
buyCost(A)   = A * basePrice + slope * ((S + A)^2 - S^2) / 2
sellRefund(A) = A * basePrice + slope * (S^2 - (S - A)^2) / 2
```

Because buy and sell integrate the same curve, selling shares returns exactly what buying them cost.

**Worked example** (`basePrice = 0.001 ETH`, so `slope = 0.000001 ETH`, supply starts at 0):

| Action | Calculation | Result |
| --- | --- | --- |
| Buy 100 shares | 100 x 0.001 + 0.000001 x 100^2 / 2 | **0.105 ETH** |
| Spot price afterwards | 0.001 + 0.000001 x 100 | **0.0011 ETH** |
| Sell the same 100 shares | same integral in reverse | **0.105 ETH** |

## Tech Stack

| Layer | Technologies |
| --- | --- |
| Smart contracts | Solidity 0.8.20, OpenZeppelin Contracts 5.4 (`ERC20`, `Ownable`) |
| Contract tooling | Hardhat 2, Hardhat Toolbox, Ignition, Verify, TypeChain, gas reporter, solidity-coverage |
| Frontend | Next.js 16 (App Router), React 19, TypeScript 5.9, Tailwind CSS 4 |
| Web3 client | wagmi 2, viem 2, RainbowKit 2, TanStack Query 5 |
| UI libraries | framer-motion, cmdk, sonner, lucide-react |
| Storage | Pinata / IPFS for asset images, on-chain state for ownership |
| Testing and CI | Playwright (Chromium, Firefox, WebKit), GitHub Actions |
| Packaging and hosting | Docker (Node 20 Alpine), Vercel |

## Smart Contract API

**`AssetFactory`**

| Function | Description |
| --- | --- |
| `createAsset(name, symbol, basePrice, metadataURI)` | Deploys a new `AssetToken` owned by the caller and emits `AssetCreated` |
| `getDeployedAssets()` | Returns the addresses of all deployed assets |

**`AssetToken`** (ERC-20 + `Ownable`)

| Function | Access | Description |
| --- | --- | --- |
| `getBuyPrice(amount)` / `getSellPrice(amount)` | view | Quote the ETH cost or refund for a trade |
| `spotPrice()` | view | Current marginal price per share |
| `buyShares(amount)` | payable | Mint shares; excess ETH is refunded |
| `sellShares(amount)` | public | Burn shares and receive ETH from the reserve |
| `depositRent()` | payable | Add rental income for shareholders |
| `getClaimableRent(user)` / `claimRent()` | view / public | Check and withdraw pro-rata rental income |
| `toggleSale()` | owner | Pause or resume buying |

Events: `AssetBought`, `AssetSold`, `RentDeposited`, `DividendClaimed`, `AssetCreated`.

**Deployed factory (Sepolia):** [`0xc936f9ea3866B3c4da21FBB25509db74197503A9`](https://sepolia.etherscan.io/address/0xc936f9ea3866B3c4da21FBB25509db74197503A9)

## Application Routes

| Route | Purpose |
| --- | --- |
| `/` | Landing page: hero, how it works, categories, live-style feed, FAQ |
| `/market` | Browse all assets read from the factory |
| `/asset/[id]` | Asset detail with buy/sell panel and live quotes |
| `/dashboard` | Portfolio holdings, value, performance chart and activity |
| `/create` | Launch a new asset (image to IPFS, then `createAsset`) |
| `/admin` and `/admin/[id]` | Owner-only controls: pause trading, deposit rent |
| `/protocol` and `/company` | Documentation and about pages |

## Project Structure

```
assetflow/
├── contracts/            # AssetFactory.sol, AssetToken.sol
├── scripts/deploy.js     # Deploys the factory
├── src/
│   ├── app/              # Next.js routes (market, asset, dashboard, create, admin, ...)
│   ├── components/       # UI components and dashboard widgets
│   ├── constants/        # Contract addresses and ABIs (viem parseAbi)
│   ├── providers/        # Wagmi, RainbowKit and React Query provider
│   └── utils/
├── tests/flow.spec.ts    # Playwright end-to-end tests
├── .github/workflows/    # Playwright CI workflow
├── hardhat.config.js     # Solidity 0.8.20, localhost and Sepolia networks
├── Dockerfile            # Production image (Node 20 Alpine)
└── next.config.ts
```

## Getting Started

### Prerequisites

- Node.js 20 or newer and npm
- A browser wallet (MetaMask or Coinbase Wallet) set to **Sepolia**
- Sepolia test ETH from a faucet, and a **throwaway wallet** (never use a wallet that holds real funds)
- An Alchemy (or other) Sepolia RPC URL, and a Pinata JWT for image uploads

### 1. Clone and install

```bash
git clone https://github.com/Ayushkaranth/assetflow.git
cd assetflow
npm install --legacy-peer-deps
```

### 2. Configure environment

Create a `.env` file (it is git-ignored):

| Variable | Used by | Purpose |
| --- | --- | --- |
| `ALCHEMY_SEPOLIA_URL` | Hardhat | RPC endpoint for deploying |
| `PRIVATE_KEY` | Hardhat | Deployer wallet (test wallet only) |
| `NEXT_PUBLIC_ALCHEMY_SEPOLIA_URL` | Frontend | RPC endpoint for reads and writes |
| `NEXT_PUBLIC_PINATA_JWT` | Frontend | Pinata token for image uploads |

Also replace the placeholder WalletConnect project ID in `src/providers/Web3Provider.tsx`.

### 3. Compile and deploy the contracts (optional)

```bash
npx hardhat compile
npx hardhat run scripts/deploy.js --network sepolia
```

Copy the printed factory address into `FACTORY_ADDRESS` in `src/constants/contracts.ts`. You can skip this step to use the already deployed Sepolia factory.

### 4. Run the app

```bash
npm run dev          # http://localhost:3000
```

Production build: `npm run build && npm start`.

### Docker

```bash
docker build -t assetflow .
docker run -p 3000:3000 assetflow
```

## Testing and CI

- **End-to-end:** Playwright tests in `tests/flow.spec.ts` cover landing page load, navigation to the market, and wallet protection on the create page.

```bash
npx playwright install
npm run build && npm start &      # the tests expect the app on localhost:3000
npx playwright test
```

- **CI:** `.github/workflows/playwright.yml` runs on every push and pull request to `main`.
- **Planned:** Hardhat unit tests and fuzz tests for the bonding curve and rent logic (see [Roadmap](#roadmap)).

## Deployment

The frontend is deployed on **Vercel** (framework preset: Next.js). Add the `NEXT_PUBLIC_*` variables in the Vercel project settings. Contracts live on Ethereum Sepolia.

## Security Notes and Known Limitations

This project is an educational prototype and has **not been audited**. Known design limitations, listed openly so reviewers can see what is planned:

- **Rent accounting:** claimable rent is computed from the holder's *current* balance and cumulative deposits, so entitlement changes when shares are traded. A reward-per-share accumulator is the planned fix.
- **Shared ETH balance:** curve reserves and deposited rent sit in the same contract balance, so large claims can reduce the reserve available for sell-backs. Separate accounting is planned.
- **No slippage guards:** buy and sell do not take a maximum price or minimum return.
- **No reentrancy guard / pull-payment pattern:** payouts use `transfer` after state updates. OpenZeppelin `ReentrancyGuard` and `call` with checks are planned.
- **Open `depositRent`:** any address can deposit rent.
- **No asset verification or KYC:** tokens are not legally tied to a physical asset. A real deployment would need a legal wrapper (for example an SPV) and compliance controls.
- **Client-side Pinata JWT:** `NEXT_PUBLIC_PINATA_JWT` is exposed to the browser. Uploads should move to a server route.
- **Illustrative content:** landing-page statistics, the activity ticker and parts of the `/protocol` page are demo content, not live protocol data.

## Roadmap

- [x] Factory + per-asset ERC-20 bonding-curve token
- [x] Wallet connection, market, asset, dashboard, create and admin pages
- [x] IPFS image upload, Sepolia deployment, Docker and Playwright CI
- [ ] Hardhat unit and fuzz tests, coverage report
- [ ] Reward-per-share rent accounting and separated reserves
- [ ] Slippage protection, `ReentrancyGuard`, owner withdrawal flow
- [ ] Server-side uploads and an event indexer (subgraph) for history and charts
- [ ] External audit, asset verification, KYC and legal wrapper
- [ ] Multi-chain support, governance and real-world data oracles

## Contributing

1. Fork the repository
2. Create a branch: `git checkout -b feature/your-feature`
3. Commit your changes: `git commit -m "Add your feature"`
4. Push and open a Pull Request

## License

Released under the MIT License (see the SPDX headers in `contracts/`). Add a `LICENSE` file at the repository root to make this explicit.

---

<div align="center">

Built by [Ayushkaranth](https://github.com/Ayushkaranth) | [Live demo](https://assetflow-wheat.vercel.app)

</div>
