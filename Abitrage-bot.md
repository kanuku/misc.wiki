```mermaid
flowchart TD
    %% Main entities
    Bot[Bot (EOA)]
    Contract[Arbitrage Contract]
    TokenA[Token A\n(e.g., WETH)]
    TokenB[Token B\n(e.g., DAI)]
    DEX1[Uniswap V2\nRouter]
    DEX2[PancakeSwap V2\nRouter]

    %% Initial setup
    Bot -->|1. Approve Token A| Contract
    Bot -->|2. Transfer Token A| Contract

    %% First swap (DEX1)
    Contract -->|3. Approve Token A| DEX1
    Contract -->|4. Swap Token A → Token B| DEX1
    DEX1 -->|5. Send Token B| Contract

    %% Second swap (DEX2)
    Contract -->|6. Approve Token B| DEX2
    Contract -->|7. Swap Token B → Token A| DEX2
    DEX2 -->|8. Send Token A\n(with profit/loss)| Bot

    %% Styling
    classDef default fill:#f9f9f9,stroke:#333,stroke-width:2px;
    classDef contract fill:#e1f5fe,stroke:#0288d1,stroke-width:2px;
    classDef token fill:#f3e5f5,stroke:#7b1fa2,stroke-width:2px;
    classDef dex fill:#e8f5e9,stroke:#2e7d32,stroke-width:2px;

    class Contract contract;
    class TokenA,TokenB token;
    class DEX1,DEX2 dex;

    %% Add clickable link to contract
    click Contract "https://etherscan.io/address/YOUR_CONTRACT_ADDRESS" "View Contract on Etherscan"
```