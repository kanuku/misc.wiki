```mermaid
flowchart TD
    subgraph EOA [Bot (Externally Owned Account)]
        Bot
    end

    subgraph Contract [Arbitrage Smart Contract]
        Arbitrage
    end

    subgraph Tokens [Tokens]
        TokenA[TokenA (e.g., WETH)]
        TokenB[TokenB (e.g., DAI)]
    end

    subgraph DEX1 [Uniswap V2 Router]
        DEX1Router
    end

    subgraph DEX2 [PancakeSwap V2 Router]
        DEX2Router
    end

    %% Token Approvals and Transfers
    Bot -- approve TokenA --> Arbitrage
    Bot -- transfer TokenA --> Arbitrage

    %% Arbitrage flow direction: Dex1 to Dex2
    Arbitrage -- approve TokenA --> DEX1Router
    Arbitrage -- swap TokenA → TokenB --> DEX1Router
    DEX1Router -- send TokenB --> Arbitrage

    Arbitrage -- approve TokenB --> DEX2Router
    Arbitrage -- swap TokenB → TokenA --> DEX2Router
    DEX2Router -- send TokenA (with profit/loss) --> Bot

    %% Optional: flow for reverse arbitrage
    click Arbitrage href "https://etherscan.io/address/YOUR_CONTRACT_ADDRESS" _blank

```