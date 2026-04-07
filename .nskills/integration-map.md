# Integration Map

How components connect and what data flows between them.

### Frontend-scaffold --> Openclaw-agent

- **Source**: Frontend-scaffold (`a828a066`)
  - Output ports: App Context (config)
- **Target**: Openclaw-agent (`9d59a4bd`)
  - Input ports: Agent Prompt (config)

### Stylus-rust-contract --> Smartcache-caching

- **Source**: Stylus-rust-contract (`ae669811`)
  - Output ports: Contract Code (contract)
- **Target**: Smartcache-caching (`04abdab6`)
  - Input ports: Contract Input (contract)

### Stylus-rust-contract --> Auditware-analyzing

- **Source**: Stylus-rust-contract (`ae669811`)
  - Output ports: Contract Code (contract)
- **Target**: Auditware-analyzing (`888131d4`)
  - Input ports: Contract Input (contract)

### Stylus-rust-contract --> Frontend-scaffold

- **Source**: Stylus-rust-contract (`ae669811`)
  - Output ports: Contract Code (contract)
- **Target**: Frontend-scaffold (`a828a066`)
  - Input ports: Contract ABI (contract), Network Config (config)

### Smartcache-caching --> Auditware-analyzing

- **Source**: Smartcache-caching (`04abdab6`)
  - Output ports: Cached Contract (contract)
- **Target**: Auditware-analyzing (`888131d4`)
  - Input ports: Contract Input (contract)

### Frontend-scaffold --> Wallet-auth

- **Source**: Frontend-scaffold (`a828a066`)
  - Output ports: App Context (config)
- **Target**: Wallet-auth (`e605afe6`)
  

### Frontend-scaffold --> Rpc-provider

- **Source**: Frontend-scaffold (`a828a066`)
  - Output ports: App Context (config)
- **Target**: Rpc-provider (`635166fa`)
  

### Frontend-scaffold --> Dune-transaction-history

- **Source**: Frontend-scaffold (`a828a066`)
  - Output ports: App Context (config)
- **Target**: Dune-transaction-history (`e17e1682`)
  

### Stylus-rust-contract --> Chainlink-price-feed

- **Source**: Stylus-rust-contract (`ae669811`)
  - Output ports: Contract Code (contract)
- **Target**: Chainlink-price-feed (`01585943`)
  

### Erc1155-stylus --> Smartcache-caching

- **Source**: Erc1155-stylus (`3d7b2126`)
  - Output ports: Multi-Token Contract (contract)
- **Target**: Smartcache-caching (`04abdab6`)
  - Input ports: Contract Input (contract)
