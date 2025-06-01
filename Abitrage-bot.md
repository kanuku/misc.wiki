```mermaid
flowchart TD
    Bot[Bot EOA]
    Contract[Arbitrage Contract]
    TokenA[Token A WETH]
    TokenB[Token B DAI]
    DEX1[Uniswap V2 Router]
    DEX2[PancakeSwap V2 Router]

    %% Initial setup
    Bot -->|1. Approve| Contract
    Bot -->|2. Transfer| Contract

    %% First swap
    Contract -->|3. Approve| DEX1
    Contract -->|4. Swap A->B| DEX1
    DEX1 -->|5. Send B| Contract

    %% Second swap
    Contract -->|6. Approve| DEX2
    Contract -->|7. Swap B->A| DEX2
    DEX2 -->|8. Send A + Profit| Bot

    %% Styling
    classDef default fill:#f9f9f9,stroke:#333,stroke-width:1px
    classDef contract fill:#e1f5fe,stroke:#0288d1,stroke-width:1px
    classDef token fill:#f3e5f5,stroke:#7b1fa2,stroke-width:1px
    classDef dex fill:#e8f5e9,stroke:#2e7d32,stroke-width:1px

    class Contract contract
    class TokenA,TokenB token
    class DEX1,DEX2 dex
```