# My App

> A Web3 application composed with [N]skills.

**Network**: Arbitrum Sepolia (Chain ID: 421614) — Testnet
**Keywords**: 

---

## Architecture

```mermaid
graph TD
  ae669811["Stylus Rust Contract"]
  3d7b2126["ERC-1155 Multi-Token"]
  a828a066["Frontend"]
  01585943["Chainlink Price Feed"]
  04abdab6["SmartCache Caching"]
  9d59a4bd["OpenClaw"]
  e605afe6["Wallet Auth"]
  635166fa["RPC Provider"]
  e17e1682["Transaction History"]
  888131d4["Auditware Analyzer"]
  a828a066 --> 9d59a4bd
  ae669811 --> 04abdab6
  ae669811 --> 888131d4
  ae669811 --> a828a066
  04abdab6 --> 888131d4
  a828a066 --> e605afe6
  a828a066 --> 635166fa
  a828a066 --> e17e1682
  ae669811 --> 01585943
  3d7b2126 --> 04abdab6
```

## Components

| Component | Type | Category | User Prompt |
|-----------|------|----------|-------------|
| Stylus Rust Contract | `stylus-rust-contract` | contracts | (none) |
| ERC-1155 Multi-Token | `erc1155-stylus` | contracts | (none) |
| Frontend | `frontend-scaffold` | app | (none) |
| Chainlink Price Feed | `chainlink-price-feed` | protocols | (none) |
| SmartCache Caching | `smartcache-caching` | contracts | (none) |
| OpenClaw | `openclaw-agent` | agents | (none) |
| Wallet Auth | `wallet-auth` | app | (none) |
| RPC Provider | `rpc-provider` | app | (none) |
| Transaction History | `dune-transaction-history` | analytics | (none) |
| Auditware Analyzer | `auditware-analyzing` | contracts | (none) |

## Implementation Order

Build the project in this order (respects dependencies):

1. **Stylus Rust Contract** (`stylus-rust-contract`) — see `.nskills/components/stylus-rust-contract--ae669811.md`
2. **ERC-1155 Multi-Token** (`erc1155-stylus`) — see `.nskills/components/erc1155-stylus--3d7b2126.md`
3. **Frontend** (`frontend-scaffold`) — see `.nskills/components/frontend-scaffold--a828a066.md`
4. **Chainlink Price Feed** (`chainlink-price-feed`) — see `.nskills/components/chainlink-price-feed--01585943.md`
5. **SmartCache Caching** (`smartcache-caching`) — see `.nskills/components/smartcache-caching--04abdab6.md`
6. **OpenClaw** (`openclaw-agent`) — see `.nskills/components/openclaw-agent--9d59a4bd.md`
7. **Wallet Auth** (`wallet-auth`) — see `.nskills/components/wallet-auth--e605afe6.md`
8. **RPC Provider** (`rpc-provider`) — see `.nskills/components/rpc-provider--635166fa.md`
9. **Transaction History** (`dune-transaction-history`) — see `.nskills/components/dune-transaction-history--e17e1682.md`
10. **Auditware Analyzer** (`auditware-analyzing`) — see `.nskills/components/auditware-analyzing--888131d4.md`

## Environment Variables

| Key | Description | Required | Default |
|-----|-------------|----------|---------|
| `STYLUS_RPC_URL` | Arbitrum RPC URL for deployment | Yes | https://sepolia-rollup.arbitrum.io/rpc |
| `DEPLOYER_PRIVATE_KEY` | Private key for deployment | Yes |  |
| `NEXT_PUBLIC_ERC1155_ADDRESS` | Deployed ERC1155 multi-token address | No |  |
| `PRIVATE_KEY` | Private key for deployment and transactions | Yes |  |
| `ERC1155_DEPLOYMENT_API_URL` | URL of the ERC1155 deployment API | No | http://localhost:4002 |
| `NEXT_PUBLIC_WALLETCONNECT_PROJECT_ID` | WalletConnect Cloud project ID for wallet connections | Yes |  |
| `NEXT_PUBLIC_APP_NAME` | Application name displayed in wallet dialogs | No | My DApp |
| `CHAINLINK_FEED_ADDRESS` | Chainlink Data Feed contract address (AggregatorV3Interface) | Yes | 0x639Fe6ab55C921f74e7fac1ee960C0B6293ba612 |
| `CHAINLINK_CHAIN` | Chain for Chainlink feed (e.g. ARBITRUM or ARBITRUM_SEPOLIA) | Yes | ARBITRUM |
| `NEXT_PUBLIC_ALCHEMY_API_KEY` | Alchemy API key for RPC access | Yes |  |
| `DUNE_API_KEY` | Dune Analytics API key for blockchain data queries | Yes |  |

## Key Dependencies

| Package | Version |
|---------|---------|
| `next` | `^14.2.0` |
| `react` | `^18.3.0` |
| `react-dom` | `^18.3.0` |
| `wagmi` | `^2.12.0` |
| `viem` | `^2.21.0` |
| `@tanstack/react-query` | `^5.51.0` |
| `@rainbow-me/rainbowkit` | `^2.1.0` |
| `clsx` | `^2.1.0` |
| `tailwind-merge` | `^2.2.0` |
| `ethers` | `^6.13.0` |
| `lucide-react` | `^0.400.0` |
| `@radix-ui/react-select` | `^2.0.0` |
| `@types/node` | `^20.0.0` |
| `@types/react` | `^18.3.0` |
| `@types/react-dom` | `^18.3.0` |
| `typescript` | `^5.4.0` |
| `eslint` | `^8.57.0` |
| `eslint-config-next` | `^14.2.0` |
| `tailwindcss` | `^3.4.0` |
| `postcss` | `^8.4.0` |
| `autoprefixer` | `^10.4.0` |

## Detailed Component Specs

- [Stylus Rust Contract](.nskills/components/stylus-rust-contract--ae669811.md)
- [ERC-1155 Multi-Token](.nskills/components/erc1155-stylus--3d7b2126.md)
- [Frontend](.nskills/components/frontend-scaffold--a828a066.md)
- [Chainlink Price Feed](.nskills/components/chainlink-price-feed--01585943.md)
- [SmartCache Caching](.nskills/components/smartcache-caching--04abdab6.md)
- [OpenClaw](.nskills/components/openclaw-agent--9d59a4bd.md)
- [Wallet Auth](.nskills/components/wallet-auth--e605afe6.md)
- [RPC Provider](.nskills/components/rpc-provider--635166fa.md)
- [Transaction History](.nskills/components/dune-transaction-history--e17e1682.md)
- [Auditware Analyzer](.nskills/components/auditware-analyzing--888131d4.md)

## Additional Context

- [Project Configuration](.nskills/project.md)
- [Full Architecture Details](.nskills/architecture.md)
- [All Environment Variables](.nskills/environment.md)
- [Verified Dependencies](.nskills/dependencies.md)
- [Scripts Reference](.nskills/scripts.md)
- [Integration Map](.nskills/integration-map.md)

---

*Generated by [[N]skills](https://www.nskills.xyz) — Compose N skills for your Web3 project.*
