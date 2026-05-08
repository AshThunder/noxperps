# NoxPerps

**Stealth-first perpetuals on Solana.**

NoxPerps is a privacy-native perps interface where sensitive trade data stays sealed by default. Position sizing, leverage, and unrealized PnL are handled through Arcium MXE flows so your strategy is not publicly broadcast to the market.

## Why NoxPerps

Most on-chain perps make every position legible to anyone watching the ledger. That transparency is great for auditability, but terrible for execution privacy.

NoxPerps is designed for traders who want:

- Private exposure and leverage details
- Hidden liquidation boundaries
- Controlled PnL disclosure
- A familiar perps workflow without strategy leakage

## Privacy Flow

NoxPerps integrates Arcium MXE for three core operations:

### 1) Open and seal

When a position is opened, the client encrypts trade payloads before submission. The chain stores encrypted bytes, not human-readable position details.

### 2) Private liquidation checks

Liquidation logic runs via encrypted compute paths. The app receives the result state without exposing your exact liquidation threshold publicly.

### 3) Reveal on your terms

Unrealized PnL is shown as sealed until the trader explicitly requests a reveal. Only then is final output decrypted for display.

## What Is Public vs Hidden

| Data Field                  | Visibility                     |
| --------------------------- | ------------------------------ |
| Position size               | Hidden                         |
| Entry price                 | Hidden                         |
| Leverage                    | Hidden                         |
| Unrealized PnL              | Hidden until reveal            |
| Liquidation threshold       | Not directly disclosed         |
| Market direction (long/short) | Public execution context     |
| Revealed PnL                | Visible to the position owner  |

## Stack

| Layer         | Technology                           |
| ------------- | ------------------------------------ |
| Execution     | Solana Devnet                        |
| Privacy       | Arcium MXE (3-node setup)            |
| Contracts     | Anchor 0.32.1                        |
| Crypto client | `@arcium-hq/client` (RescueCipher)   |
| Frontend      | React + TypeScript + Tailwind CSS    |
| Pricing       | Pyth Hermes SSE                      |
| Charts        | lightweight-charts v5                |
| Wallets       | Solana Wallet Adapter                |

## Program Info

| Key                       | Value                                          |
| ------------------------- | ---------------------------------------------- |
| Program name              | `noxperps_program`                             |
| Program ID                | `8RK5m1rte3iKwJ2eJxoLXaxMmYyq3moAaTov72KqtgdG` |
| Network                   | Solana Devnet                                  |
| Arcium cluster offset     | `456`                                          |

### Main instructions

- `open_position`: creates a new encrypted position account
- `close_position`: closes an active position
- `check_liquidation`: submits a private liquidation check job
- `reveal_pnl`: submits a private PnL reveal job

## Local Development

### Requirements

- Node.js 18+
- Yarn
- Phantom (or compatible Solana wallet)
- Devnet SOL

### Install and run

```bash
git clone <your-repo-url>
cd NoxPerps
yarn install
yarn dev
```

Create `.env` in the project root:

```env
VITE_ARCIUM_CLUSTER_OFFSET=456
VITE_PROGRAM_ID=8RK5m1rte3iKwJ2eJxoLXaxMmYyq3moAaTov72KqtgdG
VITE_RPC_URL=https://api.devnet.solana.com
```

### Anchor build/deploy (optional)

```bash
cd noxperps-program
cargo build-sbf
anchor deploy --provider.cluster devnet
```

## Product Features

- Sealed position metadata
- Manual PnL reveal flow
- Private liquidation check path
- Market/limit/stop order modes
- TP/SL configuration
- Live market data via Pyth
- Wallet-scoped local persistence
- Desktop and mobile layouts
