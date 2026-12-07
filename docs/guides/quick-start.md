# Quick Start Guide

Deploy your first compliant RWA token on Stellar in under 5 minutes.

## Prerequisites

- **Rust**: 1.81+ with `wasm32v1-none` target
- **Stellar CLI**: Latest version (`stellar --version`)
- **Testnet Account**: Funded with XLM for deployment costs

```bash
# Install Rust target
rustup target add wasm32v1-none

# Install Stellar CLI
cargo install --locked stellar-cli

# Generate and fund testnet identity
stellar keys generate deployer --network testnet
stellar keys fund deployer --network testnet
```

## Step 1: Clone and Build Contracts

```bash
git clone https://github.com/AegisMint-Labs/aegismint-contract.git
cd aegismint-contract

# Build all contracts
stellar contract build

# Verify WASM files exist
ls -la target/wasm32v1-none/release/*.wasm
```

## Step 2: Deploy Asset Factory

```bash
# Deploy factory contract
FACTORY_ID=$(stellar contract deploy \
  --wasm target/wasm32v1-none/release/asset_factory.wasm \
  --source deployer \
  --network testnet)

echo "Factory deployed at: $FACTORY_ID"
```

## Step 3: Install RWA Token WASM

```bash
# Install token WASM and get hash
TOKEN_WASM_HASH=$(stellar contract install \
  --wasm target/wasm32v1-none/release/rwa_token.wasm \
  --source deployer \
  --network testnet)

echo "Token WASM hash: $TOKEN_WASM_HASH"
```

## Step 4: Initialize Factory

```bash
# Initialize factory with approved WASM hash
stellar contract invoke \
  --id $FACTORY_ID \
  --source deployer \
  --network testnet \
  -- initialize \
  --admin deployer \
  --approved_wasm_hash $TOKEN_WASM_HASH
```

## Step 5: Deploy Your First RWA Token

```bash
# Generate unique salt for deterministic address
SALT=$(openssl rand -hex 32)

# Deploy token through factory
TOKEN_ID=$(stellar contract invoke \
  --id $FACTORY_ID \
  --source deployer \
  --network testnet \
  -- deploy_rwa_token \
  --deployer deployer \
  --salt $SALT \
  --token_admin deployer \
  --name "Commercial Real Estate Fund" \
  --symbol "CRE" \
  --decimals 7 \
  --total_supply "10000000000000")

echo "RWA Token deployed at: $TOKEN_ID"
```

## Step 6: Whitelist an Investor

```bash
# Generate investor account
stellar keys generate investor --network testnet

# Add investor to whitelist
stellar contract invoke \
  --id $TOKEN_ID \
  --source deployer \
  --network testnet \
  -- add_to_whitelist \
  --admin deployer \
  --account investor
```

## Step 7: Transfer Tokens

```bash
# Transfer tokens to whitelisted investor
stellar contract invoke \
  --id $TOKEN_ID \
  --source deployer \
  --network testnet \
  -- transfer \
  --from deployer \
  --to investor \
  --amount "1000000000"  # 100 tokens (7 decimals)

# Check investor balance
stellar contract invoke \
  --id $TOKEN_ID \
  --network testnet \
  -- balance \
  --account investor
```

## Step 8: Deploy Marketplace Escrow (Optional)

```bash
# Deploy escrow contract
ESCROW_ID=$(stellar contract deploy \
  --wasm target/wasm32v1-none/release/marketplace_escrow.wasm \
  --source deployer \
  --network testnet)

# Initialize escrow
stellar contract invoke \
  --id $ESCROW_ID \
  --source deployer \
  --network testnet \
  -- initialize \
  --admin deployer \
  --platform_fee_recipient deployer \
  --platform_fee_bps 50 \
  --min_timeout 3600 \
  --max_timeout 2592000

echo "Escrow deployed at: $ESCROW_ID"
```

## Verification

Verify your deployment on Stellar Expert:

```bash
echo "Factory: https://stellar.expert/explorer/testnet/contract/$FACTORY_ID"
echo "Token: https://stellar.expert/explorer/testnet/contract/$TOKEN_ID"
echo "Escrow: https://stellar.expert/explorer/testnet/contract/$ESCROW_ID"
```

## Save Contract IDs

```bash
# Save for future use
cat > .env.contracts << EOF
FACTORY_CONTRACT_ID=$FACTORY_ID
RWA_TOKEN_ID=$TOKEN_ID
ESCROW_CONTRACT_ID=$ESCROW_ID
TOKEN_WASM_HASH=$TOKEN_WASM_HASH
EOF

echo "Contract IDs saved to .env.contracts"
```

## Next Steps

- [Integration Guide](integration.md) - Integrate contracts into your dApp
- [Asset Factory Reference](../contracts/asset-factory.md) - Full API documentation
- [RWA Token Reference](../contracts/rwa-token.md) - Token functions
- [Testing Guide](testing.md) - Write comprehensive tests

## Troubleshooting

### "insufficient balance" error
Fund your deployer account with more XLM:
```bash
stellar keys fund deployer --network testnet
```

### "contract already exists" error
Contract with same WASM + salt already deployed. Change salt:
```bash
SALT=$(openssl rand -hex 32)
```

### "not whitelisted" error on transfer
Ensure both sender and recipient are whitelisted:
```bash
stellar contract invoke --id $TOKEN_ID --source deployer --network testnet \
  -- add_to_whitelist --admin deployer --account <ADDRESS>
```

## Need Help?

- [FAQ](faq.md)
- [Telegram Community](https://t.me/aegismintlabs)
- [GitHub Issues](https://github.com/AegisMint-Labs/aegismint-contract/issues)
