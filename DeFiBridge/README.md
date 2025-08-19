# DeFiBridge - Cross-Chain Liquidity Bonding Protocol

A secure and efficient cross-chain liquidity bonding protocol built on the Stacks blockchain. DeFiBridge enables users to bond STX liquidity for specified timeframes while earning fees through bridge operations.

## 🌉 Overview

DeFiBridge provides a decentralized bridge infrastructure where liquidity providers can bond their STX tokens to facilitate cross-chain operations. The protocol features:

- **Timeframe-based Bonding**: Lock liquidity for 3-24 timeframes (approximately 3-24 months)
- **Fee Accumulation**: Earn fees based on bonded liquidity and bridge activity
- **Emergency Mechanisms**: Emergency unbonding with penalty for urgent situations
- **Maintenance Periods**: Cooldown periods between bonding cycles
- **Pool Management**: Dynamic pool limits and capacity management

## 🚀 Key Features

### For Liquidity Providers
- **Flexible Bonding**: Choose bonding periods from 3 to 24 timeframes
- **Continuous Earnings**: Accumulate fees based on bonded amount and time
- **Emergency Exit**: Option to unbond early (with 20% penalty)
- **Transparent Tracking**: Monitor position status and accumulated fees

### For Bridge Operations
- **Secure Operations**: Multi-layer validation and safety checks
- **Dynamic Parameters**: Adjustable fee rates and pool limits
- **Maintenance Windows**: Built-in cooldown periods for system stability
- **Authorization System**: Controlled access for bridge operators

## 📊 Protocol Parameters

| Parameter | Value | Description |
|-----------|-------|-------------|
| **Minimum Bond** | 3 STX | Minimum liquidity amount |
| **Maximum Bond** | 300M STX | Maximum liquidity amount |
| **Timeframes** | 3-24 | Bonding period range |
| **Pool Limit** | 2B STX | Maximum total bonded liquidity |
| **Base Fee Rate** | 0.95% | Fee accumulation rate |
| **Emergency Penalty** | 20% | Early unbonding penalty |
| **Maintenance Period** | 96 hours | Cooldown between positions |

## 🔧 Core Functions

### Liquidity Provider Functions

#### `bond-liquidity`
```clarity
(bond-liquidity (amount uint) (timeframes uint))
```
Bond STX liquidity for a specified timeframe period.

**Parameters:**
- `amount`: Amount of STX to bond (minimum 3 STX)
- `timeframes`: Number of timeframes to bond (3-24)

**Requirements:**
- Bridge must be operational
- Provider not in maintenance period
- Sufficient STX balance
- Pool capacity available
- No active position

#### `claim-bridge-fees`
```clarity
(claim-bridge-fees)
```
Claim accumulated fees from bonded liquidity.

**Returns:** Transfers accumulated fees to provider

#### `unbond-liquidity`
```clarity
(unbond-liquidity)
```
Unbond liquidity after the bonding timeframe has ended.

**Process:**
1. Claims any pending fees
2. Removes liquidity position
3. Initiates maintenance period
4. Returns bonded STX

#### `emergency-unbond`
```clarity
(emergency-unbond)
```
Emergency unbonding with 20% penalty for urgent situations.

**Warning:** Results in 20% penalty on bonded amount

### Read-Only Functions

#### Position Information
- `get-liquidity-position(provider)`: Get detailed position data
- `calculate-pending-fees(provider)`: Calculate unclaimed fees
- `is-in-maintenance(provider)`: Check maintenance status
- `get-maintenance-remaining(provider)`: Get remaining maintenance blocks

#### Protocol Status
- `get-total-bonded-liquidity()`: Total STX bonded in protocol
- `is-bridge-operational()`: Check if bridge is active
- `get-pool-capacity()`: Available bonding capacity

## 🛡️ Security Features

### Access Control
- **Bridge Operator**: Designated administrator with protocol management rights
- **Authorization System**: Controlled bridge authorization mechanism
- **Multi-layer Validation**: Comprehensive parameter validation

### Safety Mechanisms
- **Minimum/Maximum Limits**: Prevents excessive or insufficient bonding
- **Pool Saturation Protection**: Prevents over-allocation
- **Maintenance Periods**: Cooldown between bonding cycles
- **Emergency Controls**: Bridge suspension capabilities

### Error Handling
The protocol includes comprehensive error handling:

| Error | Code | Description |
|-------|------|-------------|
| `ERR-ACCESS-FORBIDDEN` | 400 | Unauthorized access attempt |
| `ERR-POSITION-ACTIVE` | 401 | Active position already exists |
| `ERR-NO-POSITION` | 402 | No active position found |
| `ERR-INVALID-LIQUIDITY` | 403 | Invalid liquidity amount |
| `ERR-INSUFFICIENT-FUNDS` | 404 | Insufficient STX balance |
| `ERR-BRIDGE-SUSPENDED` | 405 | Bridge operations suspended |
| `ERR-INVALID-TIMEFRAME` | 406 | Invalid bonding timeframe |
| `ERR-POOL-SATURATED` | 407 | Pool capacity exceeded |
| `ERR-BRIDGE-MAINTENANCE` | 408 | Provider in maintenance period |

## 📋 Usage Examples

### Bonding Liquidity
```clarity
;; Bond 100 STX for 6 timeframes (~6 months)
(contract-call? .defibridge bond-liquidity u100000000 u6)
```

### Claiming Fees
```clarity
;; Claim accumulated bridge fees
(contract-call? .defibridge claim-bridge-fees)
```

### Checking Position
```clarity
;; Get your liquidity position details
(contract-call? .defibridge get-liquidity-position 'SP1ABC...XYZ)
```

### Emergency Unbonding
```clarity
;; Emergency unbond (20% penalty applies)
(contract-call? .defibridge emergency-unbond)
```

## 🎯 Integration Guide

### For DApps
1. **Check Bridge Status**: Verify `is-bridge-operational` before operations
2. **Validate Parameters**: Ensure amounts and timeframes meet requirements
3. **Monitor Pool Capacity**: Check `get-pool-capacity` for availability
4. **Handle Errors**: Implement proper error handling for all contract calls

### For Wallets
1. **Position Tracking**: Display active positions and accumulated fees
2. **Maintenance Alerts**: Notify users when maintenance period ends
3. **Fee Optimization**: Help users optimize fee claiming frequency

### For Analytics
1. **TVL Monitoring**: Track `get-total-bonded-liquidity` for protocol health
2. **Utilization Rates**: Monitor pool capacity usage
3. **Fee Distribution**: Analyze fee accumulation patterns

## 🔒 Admin Functions

### Bridge Management
- `toggle-bridge-operations()`: Enable/disable bridge operations
- `update-pool-limit(new-limit)`: Adjust maximum pool capacity
- `update-bridge-fee-rate(new-rate)`: Modify fee accumulation rate (6%-18%)

### Authorization Control
- `authorize-bridge(bridge)`: Grant bridge authorization
- `deauthorize-bridge(bridge)`: Revoke bridge authorization

## 🚨 Important Considerations

### For Liquidity Providers
- **Timeframe Commitment**: Bonded liquidity is locked for the specified timeframes
- **Emergency Penalty**: Early unbonding incurs a 20% penalty
- **Maintenance Periods**: 96-hour cooldown between bonding cycles
- **Fee Accumulation**: Fees accumulate continuously but must be claimed manually

### For Developers
- **Block Height Dependency**: Functions depend on `stacks-block-height`
- **Gas Optimization**: Consider batching operations where possible
- **Error Handling**: Always handle potential errors in contract calls
- **State Management**: Position state changes with each interaction

## 📈 Economics

### Fee Structure
- Base fee rate: 0.95% of bonded liquidity
- Fees accumulate per block based on bonded amount
- Emergency unbonding penalty: 20% of bonded amount

### Incentive Alignment
- Longer bonding periods increase total fee accumulation
- Larger liquidity positions generate proportionally higher fees
- Emergency penalties discourage early exits

## 🛠️ Development

### Prerequisites
- Clarity smart contract development environment
- Stacks blockchain testnet/mainnet access
- Understanding of Stacks blockchain mechanics

### Testing
Comprehensive testing should cover:
- Valid bonding scenarios
- Edge cases for parameters
- Emergency unbonding flows
- Admin function access control
- Fee calculation accuracy

## 📞 Support

For technical support, integration assistance, or reporting issues:
- Review error codes in contract responses
- Check protocol parameters against requirements
- Verify bridge operational status
- Ensure sufficient STX balance for operations