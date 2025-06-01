```mermaid
flowchart TD
    Bot[Bot EOA]
    Contract[Arbitrage Contract]
    TokenA[Token A WETH]
    TokenB[Token B DAI]
    DEX1[Uniswap V2 Router]
    DEX2[PancakeSwap V2 Router]

    Bot -->|1. Approve| Contract
    Bot -->|2. Transfer| Contract
    Contract -->|3. Approve| DEX1
    Contract -->|4. Swap A->B| DEX1
    DEX1 -->|5. Send B| Contract
    Contract -->|6. Approve| DEX2
    Contract -->|7. Swap B->A| DEX2
    DEX2 -->|8. Send A + Profit| Bot
```