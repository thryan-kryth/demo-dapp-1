# Architecture

## Dependency Graph

```mermaid
graph TD
  ae669811["Stylus-rust-contract (stylus-rust-contract)"]
  3d7b2126["Erc1155-stylus (erc1155-stylus)"]
  a828a066["Frontend-scaffold (frontend-scaffold)"]
  01585943["Chainlink-price-feed (chainlink-price-feed)"]
  04abdab6["Smartcache-caching (smartcache-caching)"]
  9d59a4bd["Openclaw-agent (openclaw-agent)"]
  e605afe6["Wallet-auth (wallet-auth)"]
  635166fa["Rpc-provider (rpc-provider)"]
  e17e1682["Dune-transaction-history (dune-transaction-history)"]
  888131d4["Auditware-analyzing (auditware-analyzing)"]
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

## Execution / Implementation Order

1. **Stylus-rust-contract** (`ae669811`)
2. **Erc1155-stylus** (`3d7b2126`)
3. **Frontend-scaffold** (`a828a066`)
4. **Chainlink-price-feed** (`01585943`)
5. **Smartcache-caching** (`04abdab6`)
6. **Openclaw-agent** (`9d59a4bd`)
7. **Wallet-auth** (`e605afe6`)
8. **Rpc-provider** (`635166fa`)
9. **Dune-transaction-history** (`e17e1682`)
10. **Auditware-analyzing** (`888131d4`)
