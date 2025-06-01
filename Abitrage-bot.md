Let me provide a clean, copyable version of the documentation:

# Arbitrage Smart Contract Documentation

## Overview
The Arbitrage Smart Contract is a DeFi protocol that automatically executes arbitrage trades between Uniswap V2 and PancakeSwap V2. It profits from price differences between these DEXes through automated trading.

## Technical Architecture

### Smart Contract Components

#### Core Contract
The main contract manages arbitrage execution between two DEXes:

    contract ArbitrageSmartContarct {
        address public owner;
        IUniswapV2Router public dex1;  // Uniswap V2 Router
        IUniswapV2Router public dex2;  // PancakeSwap V2 Router
        address public WETH;           // Wrapped Ether address
    }

#### Key Interfaces
1. IUniswapV2Router
   - Enables DEX router interaction
   - Implements swapExactTokensForTokens for token swaps

2. IERC20
   - Standard ERC20 token interface
   - Handles token transfers and approvals
   - Manages token balances

### Trading Mechanism

#### Arbitrage Process
1. Initial Setup
   - Contract receives tokens from owner (bot)
   - Tokens are approved for DEX interaction

2. Trading Flow
   Bot → Contract → DEX1 → Contract → DEX2 → Bot
   - Direction can be reversed (DEX2 → DEX1)
   - Supports any ERC20 token pair

3. Profit Generation
   - Exploits price differences between DEXes
   - Returns tokens to owner with profit
   - Example:
     Initial: 1 WETH
     DEX1: 1 WETH → 2000 DAI
     DEX2: 2000 DAI → 1.05 WETH
     Profit: 0.05 WETH

### Security Features

#### Access Control
- onlyOwner modifier restricts critical functions
- Only authorized bot can execute trades
- Secure token withdrawal mechanism

#### Token Management
- Required approvals for each trade
- Emergency withdrawal function
- Balance verification before operations

## Implementation Details

### Key Functions

#### Arbitrage Execution
    function executeArbitrageTransaction(
        address token0,    // Starting token
        address token1,    // Intermediate token
        uint256 amountIn,  // Trade amount
        bool directionDex1ToDex2  // Trade direction
    )

This function:
- Executes complete arbitrage cycle
- Handles token approvals
- Manages DEX interactions
- Returns tokens to owner

#### Token Withdrawal
    function withdrawToken(address token)

This function:
- Enables emergency token recovery
- Restricted to owner only
- Includes balance verification
- Implements secure transfer

### Technical Specifications

#### Network Compatibility
- Ethereum Mainnet
- Test Networks (Sepolia)
- Supports any EVM-compatible chain

#### Token Standards
- ERC20 compliant
- Supports WETH and other wrapped tokens
- Compatible with major DEX tokens

## Usage

### Prerequisites
1. Ethereum wallet with sufficient funds
2. Access to DEX liquidity pools
3. Off-chain arbitrage detection system

### Setup Process
1. Deploy contract with DEX router addresses
2. Approve token spending
3. Configure bot for trade execution
4. Monitor arbitrage opportunities

### Best Practices
1. Regular balance checks
2. Gas optimization
3. Slippage protection
4. Emergency withdrawal testing

## Development

### Testing
- Comprehensive test suite
- Mock DEX and token contracts
- Coverage for all critical functions
- Security vulnerability checks

### Deployment Example
    const Arbitrage = await ethers.getContractFactory("ArbitrageSmartContarct");
    const arbitrage = await Arbitrage.deploy(
        uniswapRouter,
        pancakeSwapRouter,
        wethAddress
    );

## Security Considerations

### Risk Mitigation
1. Owner access control
2. Token approval limits
3. Emergency withdrawal
4. Transaction verification

### Known Limitations
1. No on-chain arbitrage detection
2. Requires off-chain price monitoring
3. Gas cost considerations
4. DEX liquidity dependency

## Future Improvements

### Planned Features
1. Multi-DEX support
2. Automated arbitrage detection
3. Gas optimization
4. Advanced slippage protection

### Potential Enhancements
1. Flash loan integration
2. Cross-chain arbitrage
3. Automated profit distribution
4. Advanced trading strategies

## License
GPL-3.0

## Contributing
1. Fork the repository
2. Create feature branch
3. Submit pull request
4. Follow coding standards

---

Note: This documentation is for educational purposes. Always conduct thorough testing and security audits before deploying to mainnet.

Is this format more copyable for you? I've removed the complex markdown formatting and made it more straightforward. You can now easily copy and paste this into any documentation system.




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