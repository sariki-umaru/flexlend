# FlexLend Protocol

A revolutionary DeFi protocol that transforms how users interact with their digital assets through intelligent collateral optimization, dynamic risk assessment, and automated yield generation strategies.

## 🌟 Overview

FlexLend bridges the gap between traditional lending and next-generation DeFi by offering:

- **Intelligent Collateral Allocation** with real-time risk scoring
- **Automated Position Management** with predictive liquidation protection  
- **Cross-chain Compatible Architecture** for seamless asset integration
- **Community-governed Parameters** with transparent fee distribution
- **Advanced Analytics Dashboard** for portfolio optimization

Built on Stacks blockchain with enterprise-grade security, mathematical precision, and gas-optimized operations for maximum capital efficiency.

## 🏗️ System Overview

FlexLend is a comprehensive lending protocol that enables users to:

1. **Deposit STX as collateral** to earn yield and access borrowing capacity
2. **Borrow against collateral** with competitive interest rates
3. **Manage loans efficiently** with flexible repayment options
4. **Participate in liquidations** to earn rewards while maintaining protocol health

### Key Features

- **Over-collateralized Lending**: 150% minimum collateral ratio ensures protocol stability
- **Dynamic Interest Calculation**: Block-based interest accrual for precise calculations
- **Automated Liquidation System**: Maintains protocol health with liquidator incentives
- **Protocol Fee Distribution**: Sustainable revenue model for long-term viability
- **Emergency Controls**: Admin functions for protocol security and governance

## 📊 Contract Architecture

### Core Data Structures

```clarity
;; User deposit tracking
user-deposits: principal -> uint

;; Comprehensive loan records
loans: { loan-id: uint } -> {
  borrower: principal,
  collateral-amount: uint,
  loan-amount: uint,
  interest-accumulated: uint,
  creation-height: uint,
  last-interest-height: uint,
  status: string-ascii
}

;; User loan portfolios (max 20 loans per user)
user-loans: principal -> (list 20 uint)

;; Protocol fee accumulation
protocol-fees: uint -> uint
```

### Risk Parameters

| Parameter | Value | Description |
|-----------|-------|-------------|
| **Collateral Ratio** | 150% | Minimum collateral required for borrowing |
| **Liquidation Threshold** | 130% | Point at which loans become liquidatable |
| **Annual Interest Rate** | 5.0% | Base lending rate |
| **Protocol Fee** | 1.0% | Fee taken from interest payments |
| **Liquidation Bonus** | 5% | Incentive for liquidators |

## 🔄 Data Flow

### 1. Deposit & Collateral Management

```mermaid
graph TD
    A[User Deposits STX] --> B[Update user-deposits]
    B --> C[Update total-collateral]
    C --> D[Track by block height]
    D --> E[Enable Borrowing Capacity]
```

### 2. Borrowing Process

```mermaid
graph TD
    A[Check Collateral Ratio] --> B{≥150%?}
    B -->|Yes| C[Lock Collateral]
    B -->|No| D[Reject - Insufficient Collateral]
    C --> E[Create Loan Record]
    E --> F[Transfer STX to Borrower]
    F --> G[Update Global Metrics]
```

### 3. Repayment & Interest

```mermaid
graph TD
    A[Repayment Request] --> B[Update Interest]
    B --> C[Calculate Total Owed]
    C --> D{Full Repayment?}
    D -->|Yes| E[Close Loan & Release Collateral]
    D -->|No| F[Partial Payment & Update Loan]
    E --> G[Update Protocol State]
    F --> G
```

### 4. Liquidation System

```mermaid
graph TD
    A[Monitor Loan Health] --> B{Ratio < 130%?}
    B -->|Yes| C[Liquidation Eligible]
    B -->|No| D[Loan Healthy]
    C --> E[Liquidator Pays Debt]
    E --> F[Transfer Collateral]
    F --> G[Distribute Liquidation Bonus]
    G --> H[Update Protocol Fees]
```

## 🛠️ Core Functions

### User Functions

#### `deposit(amount: uint)`

Deposit STX as collateral to enable borrowing and earn on protocol usage.

#### `withdraw(amount: uint)`

Withdraw available STX collateral (not locked in active loans).

#### `borrow(collateral-amount: uint, loan-amount: uint)`

Create a new loan by locking collateral and borrowing STX.

#### `repay-loan(loan-id: uint, repay-amount: uint)`

Make partial or full repayments on existing loans.

#### `liquidate(loan-id: uint)`

Liquidate under-collateralized loans for rewards.

### Read-Only Functions

#### `get-user-deposit(user: principal)`

Check user's available collateral balance.

#### `get-loan-details(loan-id: uint)`

Retrieve comprehensive loan information.

#### `get-loan-health(loan-id: uint)`

Assess loan health and liquidation risk.

#### `get-protocol-stats()`

View protocol-wide statistics and metrics.

## 🔐 Security Features

### Access Controls

- **Contract Owner**: Emergency pause and protocol fee withdrawal
- **Borrower Authorization**: Only loan creators can repay their loans
- **Pause Mechanism**: Emergency stop for all protocol functions

### Risk Management

- **Collateral Ratio Validation**: Prevents under-collateralized loans
- **Interest Rate Limits**: Prevents excessive interest accumulation
- **Liquidation Incentives**: Maintains protocol health through economic incentives

### Mathematical Precision

- **Overflow Protection**: Safe arithmetic operations throughout
- **Block-based Calculations**: Precise interest accrual using block heights
- **Ratio Calculations**: Scaled arithmetic for accurate collateral ratios

## 📈 Economic Model

### Interest Calculation

```clarity
interest-per-block = (principal × annual-rate × 100000) / (blocks-per-year × 1000000)
total-interest = interest-per-block × blocks-elapsed
```

### Liquidation Economics

- **Liquidation Bonus**: 5% of collateral value
- **Protocol Share**: 50% of liquidation bonus (2.5% of collateral)
- **Liquidator Reward**: 50% of liquidation bonus (2.5% of collateral)
- **Remaining Collateral**: 95% goes to liquidator

### Fee Structure

- **Protocol Fee**: 1% of interest payments
- **No Deposit/Withdrawal Fees**: Maximize capital efficiency
- **Liquidation Fees**: Built into bonus structure

## 🚀 Getting Started

### Prerequisites

- Stacks blockchain access
- STX tokens for collateral and gas fees
- Clarinet for local development and testing

### Local Development

```bash
# Clone the repository
git clone <repository-url>
cd flexlend

# Install dependencies
npm install

# Run contract checks
clarinet check

# Run tests
npm test
```

### Contract Deployment

```bash
# Deploy to testnet
clarinet integrate

# Deploy to mainnet (ensure proper configuration)
clarinet deploy --network mainnet
```

## 🧪 Testing

The protocol includes comprehensive test coverage:

```bash
# Run all tests
npm test

# Check contract syntax
clarinet check

# Interactive contract testing
clarinet console
```

## 📊 Analytics & Monitoring

### Key Metrics

- **Total Value Locked (TVL)**: Sum of all collateral deposits
- **Total Borrowed**: Outstanding loan amounts
- **Protocol Revenue**: Accumulated fees from operations
- **Liquidation Activity**: Health of the lending ecosystem

### User Analytics

- **Individual Loan Health**: Real-time collateral ratio monitoring
- **Portfolio Overview**: Multi-loan management interface
- **Interest Tracking**: Transparent cost calculation

## 🔮 Future Enhancements

- **Multi-asset Collateral**: Support for additional token types
- **Dynamic Interest Rates**: Market-responsive rate adjustments
- **Governance Integration**: Community parameter control
- **Cross-chain Bridges**: Enhanced asset mobility
- **Yield Farming**: Additional reward mechanisms

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 🤝 Contributing

We welcome contributions to improve FlexLend Protocol. Please read our contributing guidelines and submit pull requests for review.
