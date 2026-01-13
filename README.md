# Foundry Smart Contract Lottery (Raffle)

A provably fair, decentralized lottery/raffle smart contract built with Solidity and Foundry, featuring Chainlink VRF v2.5 for verifiable randomness and Chainlink Automation for automated winner selection.

## Features

- **Provably Fair Randomness**: Uses Chainlink VRF v2.5 for cryptographically secure random number generation
- **Automated Winner Selection**: Leverages Chainlink Automation (formerly Keepers) for trustless, time-based lottery draws
- **Transparent & Immutable**: All lottery logic is on-chain and verifiable
- **Gas Optimized**: Efficient use of storage and gas-saving patterns
- **Comprehensive Testing**: Full test coverage with unit tests and fork tests
- **Multi-Network Support**: Deploy to local Anvil, Sepolia, or other networks

## How It Works

1. **Entry Phase**: Users enter the raffle by sending the entrance fee (0.01 ETH)
2. **Automated Check**: Chainlink Automation periodically checks if conditions are met:
   - Minimum time interval has passed (30 seconds)
   - Raffle has at least one player
   - Raffle has a balance
   - Raffle is in OPEN state
3. **Winner Selection**: When conditions are met, Chainlink VRF generates a random number
4. **Prize Distribution**: Winner is selected and automatically receives the entire prize pool

## Technologies Used

- **Solidity ^0.8.19**: Smart contract language
- **Foundry**: Development framework for testing, deployment, and interaction
- **Chainlink VRF v2.5**: Verifiable random number generation
- **Chainlink Automation**: Automated smart contract execution
- **OpenZeppelin**: Industry-standard smart contract libraries

## Prerequisites

Before you begin, ensure you have the following installed:

- [Git](https://git-scm.com/)
- [Foundry](https://book.getfoundry.sh/getting-started/installation)

## Installation

1. Clone the repository:
```bash
git clone <repository-url>
cd foundry-smart-contract-lottery
```

2. Install dependencies:
```bash
forge install
```

3. Build the project:
```bash
forge build
```

## Project Structure

```
.
├── src/
│   └── Raffle.sol              # Main raffle/lottery contract
├── script/
│   ├── DeployRaffle.s.sol      # Deployment script
│   ├── HelperConfig.s.sol      # Network configuration helper
│   └── Interactions.s.sol      # Scripts for VRF subscription management
├── test/
│   ├── unit/
│   │   └── RaffleTest.t.sol   # Unit tests for Raffle contract
│   └── mocks/
│       └── LinkToken.sol       # Mock LINK token for testing
├── lib/                        # External dependencies
└── foundry.toml               # Foundry configuration
```

## Smart Contract Details

### Raffle.sol

The main lottery contract implementing:

- **State Variables**:
  - `i_entranceFee`: Minimum ETH required to enter (immutable)
  - `i_interval`: Time between lottery draws (immutable)
  - `s_players`: Dynamic array of participant addresses
  - `s_raffleState`: Current state (OPEN or CALCULATING)
  - `s_recentWinner`: Address of the most recent winner

- **Key Functions**:
  - `enterRaffle()`: Allows users to enter the raffle by sending entrance fee
  - `checkUpkeep()`: View function for Chainlink Automation to check if upkeep is needed
  - `performUpkeep()`: Triggers VRF request for random number when conditions are met
  - `fulfillRandomWords()`: Callback function that receives random number and selects winner

- **Events**:
  - `RaffleEntered(address indexed player)`: Emitted when a player enters
  - `RequestedRaffleWinner(uint256 indexed requestId)`: Emitted when VRF is requested
  - `WinnerPicked(address indexed winner)`: Emitted when winner is selected

## Configuration

### Network Configurations

The project supports multiple networks via `HelperConfig.s.sol`:

- **Sepolia Testnet**:
  - Entrance Fee: 0.01 ETH
  - Interval: 30 seconds
  - VRF Coordinator: Pre-configured Chainlink VRF address
  - Gas Lane: 200 gwei key hash

- **Local Anvil**:
  - Automatically deploys mock contracts
  - Uses mock VRF Coordinator and LINK token
  - Same parameters as testnet for consistency

### Account Management with Cast Wallet (Recommended)

For better security, use Foundry's built-in keystore instead of plain-text private keys:

1. Import your account (encrypted with password):
```bash
cast wallet import <account-name> --interactive
```

2. List your accounts:
```bash
cast wallet list
```

3. Use the account in deployments and transactions:
```bash
forge script script/DeployRaffle.s.sol --rpc-url <RPC_URL> --account <account-name> --sender <address> --broadcast
```

```bash
cast send <CONTRACT_ADDRESS> "enterRaffle()" --value 0.01ether --rpc-url <RPC_URL> --account <account-name>
```

### Alternative: Environment Variables

If you prefer using environment variables, create a `.env` file (not committed to git):

```bash
SEPOLIA_RPC_URL=<your-sepolia-rpc-url>
PRIVATE_KEY=<your-private-key>
ETHERSCAN_API_KEY=<your-etherscan-api-key>
```

**Note**: Using `cast wallet` is more secure as keys are encrypted and never stored in plain text.

## Testing

Run the full test suite:
```bash
forge test
```

Run tests with verbosity:
```bash
forge test -vv
```

Run specific test:
```bash
forge test --match-test testRaffleInitializesInOpenState
```

Generate gas report:
```bash
forge test --gas-report
```

Generate coverage report:
```bash
forge coverage
```

### Test Coverage

The test suite includes:
- Initialization tests
- Entry validation tests
- Upkeep condition tests
- Random word fulfillment tests
- State transition tests
- Winner selection and prize distribution tests

## Deployment

### Deploy to Local Anvil

1. Start local Anvil node:
```bash
anvil
```

2. Deploy contract (in a new terminal):

Using cast wallet (recommended):
```bash
forge script script/DeployRaffle.s.sol --rpc-url http://localhost:8545 --account <account-name> --sender <address> --broadcast
```

Or using .env file:
```bash
source .env
forge script script/DeployRaffle.s.sol --rpc-url http://localhost:8545 --private-key $PRIVATE_KEY --broadcast
```

### Deploy to Sepolia Testnet

1. Ensure you have Sepolia ETH and LINK tokens
2. Update `HelperConfig.s.sol` with your VRF subscription ID
3. Deploy:

Using cast wallet (recommended):
```bash
forge script script/DeployRaffle.s.sol --rpc-url <SEPOLIA_RPC_URL> --account <account-name> --sender <address> --broadcast --verify --etherscan-api-key <API_KEY>
```

Or using .env file:
```bash
source .env
forge script script/DeployRaffle.s.sol --rpc-url $SEPOLIA_RPC_URL --private-key $PRIVATE_KEY --broadcast --verify --etherscan-api-key $ETHERSCAN_API_KEY
```

## Interacting with the Contract

### Enter the Raffle

Using cast wallet (recommended):
```bash
cast send <RAFFLE_ADDRESS> "enterRaffle()" --value 0.01ether --rpc-url <RPC_URL> --account <account-name>
```

Or using .env file:
```bash
source .env
cast send <RAFFLE_ADDRESS> "enterRaffle()" --value 0.01ether --rpc-url $SEPOLIA_RPC_URL --private-key $PRIVATE_KEY
```

### Check Raffle State

```bash
cast call <RAFFLE_ADDRESS> "getRaffleState()" --rpc-url <RPC_URL>
```

### Get Recent Winner

```bash
cast call <RAFFLE_ADDRESS> "getRecentWinner()" --rpc-url <RPC_URL>
```

### Get Player at Index

```bash
cast call <RAFFLE_ADDRESS> "getPlayer(uint256)" <INDEX> --rpc-url <RPC_URL>
```

## Chainlink Setup

### VRF Subscription

1. Create a subscription at [vrf.chain.link](https://vrf.chain.link/)
2. Fund your subscription with LINK tokens
3. Add your deployed Raffle contract as a consumer

### Automation Setup

1. Register a new Upkeep at [automation.chain.link](https://automation.chain.link/)
2. Select "Custom logic" trigger
3. Provide your Raffle contract address
4. Fund the Upkeep with LINK tokens

## Security Considerations

- Contract uses custom errors for gas efficiency
- CEI (Checks-Effects-Interactions) pattern implemented to prevent reentrancy
- State locked during winner calculation to prevent manipulation
- VRF callback only callable by authorized VRF Coordinator
- Comprehensive input validation on all external functions