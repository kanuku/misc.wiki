```mermaid
sequenceDiagram
    participant Bot as Bot (EOA)
    participant Arbitrage as Arbitrage Contract
    participant DEX1 as Uniswap V2 Router
    participant DEX2 as PancakeSwap V2 Router

    Bot->>Arbitrage: transfer TokenA (e.g., WETH)
    Bot->>Arbitrage: approve TokenA for spending

    Arbitrage->>DEX1: approve TokenA
    Arbitrage->>DEX1: swap TokenA → TokenB
    DEX1-->>Arbitrage: send TokenB

    Arbitrage->>DEX2: approve TokenB
    Arbitrage->>DEX2: swap TokenB → TokenA
    DEX2-->>Arbitrage: send TokenA (with profit)

    Arbitrage-->>Bot: transfer TokenA (result)

```