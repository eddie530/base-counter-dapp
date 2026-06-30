# Base Counter dApp

A starter template for developing and deploying smart contracts to the Base network using Foundry. Includes a Counter contract example with tests and deployment scripts.

## Quick Start

### Prerequisites
- [Foundry](https://book.getfoundry.sh/) installed
- A funded wallet with Base Sepolia ETH (testnet) or Base ETH (mainnet)

### Installation

1. **Clone this repository:**
```bash
git clone https://github.com/eddie530/base-counter-dapp.git
cd base-counter-dapp
```

2. **Install Foundry** (if not already installed):
```bash
curl -L https://foundry.paradigm.xyz | bash
foundryup
```

3. **Set up environment variables:**
```bash
cp .env.example .env
```

Edit `.env` and add your RPC URLs and contract addresses:
```
BASE_RPC_URL="https://mainnet.base.org"
BASE_SEPOLIA_RPC_URL="https://sepolia.base.org"
COUNTER_CONTRACT_ADDRESS="0x..."
```

4. **Load environment variables:**
```bash
source .env
```

5. **Store your private key securely:**
```bash
cast wallet import deployer --interactive
```

When prompted, enter your private key and create a password. Your key will be stored in `~/.foundry/keystores` (not tracked by git).

## Project Structure

```
.
├── src/
│   └── Counter.sol              # Example smart contract
├── test/
│   └── Counter.t.sol            # Contract tests
├── script/
│   └── Counter.s.sol            # Deployment script
├── foundry.toml                 # Foundry configuration
├── .env.example                 # Environment variable template
├── .gitignore                   # Git ignore rules
└── README.md                    # This file
```

## Deployment

### Dry Run (Simulate deployment)
```bash
forge create ./src/Counter.sol:Counter \
  --rpc-url $BASE_SEPOLIA_RPC_URL \
  --account deployer
```

### Deploy to Base Sepolia (Testnet)
```bash
forge create ./src/Counter.sol:Counter \
  --rpc-url $BASE_SEPOLIA_RPC_URL \
  --account deployer \
  --broadcast
```

### Deploy to Base Mainnet
```bash
forge create ./src/Counter.sol:Counter \
  --rpc-url $BASE_RPC_URL \
  --account deployer \
  --broadcast
```

After successful deployment, save your contract address in `.env`:
```
COUNTER_CONTRACT_ADDRESS="0x..."
source .env
```

## Verification

### Verify on Basescan
Visit [Base Sepolia Basescan](https://sepolia.basescan.org/) or [Base Mainnet Basescan](https://basescan.org/) and search for your transaction hash.

### Interact with Your Contract
```bash
cast call $COUNTER_CONTRACT_ADDRESS "number()(uint256)" --rpc-url $BASE_SEPOLIA_RPC_URL
```

## Running Tests

```bash
forge test
```

## Building

```bash
forge build
```

## Get Test ETH

For Base Sepolia testnet, get free ETH from:
- [Base Sepolia Faucet](https://sepolia.base.org)
- [Alchemy Faucet](https://www.alchemy.com/faucets/base-sepolia)

## Resources

- [Foundry Book](https://book.getfoundry.sh/)
- [Base Documentation](https://docs.base.org)
- [Solidity Documentation](https://docs.soliditylang.org/)
- [Cast Command Reference](https://book.getfoundry.sh/reference/cast/)

## Security

⚠️ **Never commit your `.env` file with private keys!**
- Keep private keys in `~/.foundry/keystores`
- Use `.env.example` as a template
- Always review code before deploying to mainnet

## Next Steps

1. Review and customize the Counter contract in `src/Counter.sol`
2. Write additional tests in `test/` directory
3. Deploy to Base Sepolia testnet first
4. Test thoroughly before mainnet deployment
5. Connect a frontend using [wagmi](https://wagmi.sh/) or [viem](https://viem.sh/)

## License

MIT
