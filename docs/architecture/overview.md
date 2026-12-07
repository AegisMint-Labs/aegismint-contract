# Architecture Overview

## System Design

AegisMint consists of three tightly integrated Soroban smart contracts that work together to provide end-to-end RWA tokenization and trading infrastructure.

## Contract Interaction Flow

```mermaid
sequenceDiagram
    participant Issuer as Asset Issuer
    participant Factory as Asset Factory
    participant Token as RWA Token
    participant Seller as Token Holder
    participant Escrow as Marketplace Escrow
    participant Buyer as Investor
    participant USDC as USDC Contract

    Note over Issuer,Factory: Phase 1: Asset Tokenization
    Issuer->>Factory: initialize(admin, wasm_hash)
    Issuer->>Factory: deploy_rwa_token(salt, params)
    Factory->>Token: deploy + initialize
    Factory-->>Issuer: token_address
    
    Note over Issuer,Token: Phase 2: Compliance & Minting
    Issuer->>Token: add_to_whitelist(investor1)
    Issuer->>Token: add_to_whitelist(investor2)
    Issuer->>Token: mint(treasury, initial_supply)
    Issuer->>Token: transfer(investor1, allocation)
    
    Note over Seller,Escrow: Phase 3: Marketplace Listing
    Seller->>Token: approve(escrow_address, amount)
    Seller->>Escrow: create_escrow(token, amount, price, timeout)
    Escrow->>Token: transfer_from(seller, escrow, amount)
    Escrow-->>Seller: escrow_id
    
    Note over Buyer,USDC: Phase 4: Order Fulfillment
    Buyer->>USDC: approve(escrow_address, payment)
    Buyer->>Escrow: fulfill_escrow(escrow_id)
    Escrow->>Token: check is_whitelisted(buyer)
    Escrow->>USDC: transfer_from(buyer, escrow, payment)
    Escrow->>Escrow: complete_escrow(escrow_id)
    Escrow->>Token: transfer(buyer, token_amount)
    Escrow->>USDC: transfer(seller, payment - fee)
    Escrow->>USDC: transfer(platform, fee)
```

## Contract Responsibilities

### Asset Factory Contract
**Purpose**: Deploy and track RWA token instances

**Core Responsibilities**:
- Verify WASM hash of deployed tokens
- Maintain on-chain asset registry
- Enable asset discovery by deployer or ID
- Support deterministic contract addresses

**Storage**:
- Admin address
- Approved WASM hash
- Asset counter (sequential IDs)
- Asset metadata (name, symbol, deployer, timestamp)
- Deployer → asset ID index

**Key Decision**: Why factory pattern?
- Prevents malicious token contracts claiming legitimacy
- Provides discovery mechanism for frontends
- Enables protocol-wide upgrades via WASM hash update
- Creates trust anchor for ecosystem

---

### RWA Token Contract
**Purpose**: Compliant fractional asset representation

**Core Responsibilities**:
- Store and transfer fractional balances
- Enforce whitelist on all transfers
- Enable admin mint/burn for supply management
- Implement standard token interface (SEP-41)

**Storage Per Token**:
- Token metadata (name, symbol, decimals)
- Admin address
- State (Active/Paused)
- Balance per address
- Whitelist status per address
- Allowances (owner → spender)

**Key Design Decisions**:

1. **Whitelist at Token Level**: Enforcement happens in token contract, not factory
   - **Why**: Allows per-token compliance rules (different jurisdictions)
   - **Tradeoff**: Each token maintains own whitelist (storage cost)

2. **Admin-Controlled Minting**: Only admin can mint/burn
   - **Why**: Prevents inflation attacks, enables supply management
   - **Alternative Considered**: Algorithmic supply (rejected due to RWA nature)

3. **Automatic TTL Extension**: Balances auto-extend on access
   - **Why**: Prevents balance expiration for active holders
   - **Cost**: Small instruction overhead per transfer

---

### Marketplace Escrow Contract
**Purpose**: Atomic P2P settlement with timeout protection

**Core Responsibilities**:
- Lock seller tokens and buyer payment
- Enforce atomic swap or refund (no partial completion)
- Implement timeout-based refunds
- Collect platform fees

**Storage Per Escrow**:
- Escrow ID (sequential)
- Seller and buyer addresses
- Token contract address
- Token amount and USDC price
- Status (Created/Fulfilled/Completed/Cancelled/Expired)
- Timeout deadline (ledger timestamp)
- Fee configuration

**Key Design Decisions**:

1. **Two-Step Fulfillment**: `fulfill_escrow()` → `complete_escrow()`
   - **Why**: Separates buyer payment lock from atomic settlement
   - **Benefit**: Gas-efficient cancellation before completion
   - **Alternative Rejected**: Single-step settlement (can't cancel after buyer pays)

2. **Whitelist Check on Fulfillment**: Escrow verifies buyer is whitelisted
   - **Why**: Prevents payment lock by non-compliant buyers
   - **Implementation**: Cross-contract `is_whitelisted()` call

3. **Configurable Timeout Range**: Min/max timeout enforced
   - **Why**: Balances liquidity (short timeout) vs. settlement time (long timeout)
   - **Values**: Min 1 hour, Max 30 days (configurable by admin)

4. **Basis Point Fees**: Fee precision to 0.01%
   - **Why**: Enables competitive marketplace fee structures
   - **Example**: 50 bps = 0.5% platform fee

## Cross-Contract Communication

### Token → Escrow Transfers

```rust
// Escrow contract code
let token = RwaTokenContractClient::new(&env, &escrow.rwa_token_address);

// Verify buyer compliance before accepting payment
if !token.is_whitelisted(&buyer) {
    return Err(Error::BuyerNotWhitelisted);
}

// Execute atomic settlement
token.transfer(&escrow_address, &buyer, &escrow.rwa_token_amount);
usdc.transfer(&escrow_address, &seller, &payment_to_seller);
```

**Authorization Flow**:
1. Seller approves escrow contract: `token.approve(escrow, amount)`
2. Escrow pulls tokens on listing: `token.transfer_from(seller, escrow, amount)`
3. Escrow pushes tokens on settlement: `token.transfer(buyer, amount)` (escrow owns tokens)

### USDC Payment Flow

```rust
// Buyer approves USDC payment
usdc.approve(&escrow_address, &total_payment);

// Escrow pulls USDC on fulfillment
usdc.transfer_from(&buyer, &escrow_address, &total_payment);

// Escrow distributes USDC on completion
let platform_fee = (total_payment * fee_bps) / 10_000;
let seller_payment = total_payment - platform_fee;

usdc.transfer(&escrow_address, &seller, &seller_payment);
usdc.transfer(&escrow_address, &platform_fee_recipient, &platform_fee);
```

## State Machines

### RWA Token State

```mermaid
stateDiagram-v2
    [*] --> Uninitialized
    Uninitialized --> Active: initialize()
    Active --> Paused: admin pause
    Paused --> Active: admin unpause
    Active --> [*]: (no burn state, tokens removable via burn())
```

**State Transitions**:
- **Uninitialized → Active**: One-time initialization at deployment
- **Active ↔ Paused**: Admin emergency stop toggle
- **No Terminal State**: Tokens can be burned but contract remains active

### Escrow Order State

```mermaid
stateDiagram-v2
    [*] --> Created: create_escrow()
    Created --> Fulfilled: fulfill_escrow() [buyer pays]
    Created --> Cancelled: cancel_escrow() [timeout not reached]
    Created --> Expired: timeout reached
    Fulfilled --> Completed: complete_escrow() [atomic settlement]
    Fulfilled --> Cancelled: cancel_escrow() [refunds both parties]
    Expired --> [*]: refund_expired_escrow()
    Cancelled --> [*]
    Completed --> [*]
```

**State Transition Rules**:
- **Created**: Seller tokens locked in escrow
- **Fulfilled**: Seller tokens + buyer USDC locked in escrow
- **Completed**: Tokens → buyer, USDC → seller (minus fee), terminal
- **Cancelled**: All assets returned to original owners, terminal
- **Expired**: Timeout reached, seller can reclaim tokens, terminal

## Storage Architecture

### Persistent vs Instance Storage

AegisMint uses Soroban's tiered storage model:

| Data Type | Storage Tier | Reason |
|-----------|-------------|---------|
| Contract Config | Instance | High-frequency reads, tied to contract instance |
| Token Balances | Persistent | Per-user data, needs independent TTL |
| Whitelist Status | Persistent | Per-user, infrequent updates |
| Escrow Orders | Persistent | Per-order lifecycle, independent expiration |
| Asset Registry | Persistent | Growing list, needs pagination |

### TTL Strategy

**Instance Storage**: Automatically extended by contract usage, no manual management

**Persistent Storage**: Active entries auto-extend, inactive entries expire:
- **Balances**: 30-day TTL, extended on any balance check/transfer
- **Whitelist**: 90-day TTL, extended on whitelist status change
- **Escrows**: TTL = order timeout + 7 days (cleanup grace period)
- **Asset Registry**: 365-day TTL (long-lived protocol data)

## Security Architecture

### Authorization Model

```mermaid
graph TD
    A[Function Call] --> B{Requires Auth?}
    B -->|Yes| C[Address.require_auth]
    B -->|No| D[Public Read]
    C --> E{Authorized?}
    E -->|No| F[Error: Unauthorized]
    E -->|Yes| G[Execute Function]
    D --> G
    G --> H{Storage Writes?}
    H -->|Yes| I[Extend TTL]
    H -->|No| J[Return Result]
    I --> J
```

**Authorization Layers**:
1. **Admin-Only**: Factory WASM updates, token mint/burn, escrow config
2. **User-Authorized**: Token transfers, escrow creation, fulfillment
3. **Public**: Balance queries, whitelist status, escrow details

### Attack Surface Analysis

| Attack Vector | Mitigation |
|---------------|------------|
| Reentrancy | Soroban execution model prevents reentrancy |
| Integer Overflow | Rust checked arithmetic + i128 range safety |
| Unauthorized Minting | Admin-only mint with `require_auth()` |
| Front-Running | Deterministic execution order (no MEV on Stellar) |
| Oracle Manipulation | No external price oracles (p2p quoted prices) |
| Whitelist Bypass | Enforced at token contract transfer layer |
| Escrow Griefing | Timeout mechanisms force resolution |
| Fee Bypass | Fee calculation in escrow contract (trustless) |

## Upgrade Strategy

### WASM Hash Rotation

```mermaid
graph LR
    A[New Token Code] --> B[Build WASM]
    B --> C[Calculate Hash]
    C --> D[Admin Reviews]
    D --> E[Update Factory]
    E --> F[New Deployments Use New WASM]
    
    G[Existing Tokens] -.->|Not Affected| G
```

**Upgrade Process**:
1. Develop and test new token contract version
2. Build optimized WASM binary
3. Calculate SHA-256 hash: `stellar contract install --wasm token.wasm`
4. Factory admin calls `update_wasm_hash(new_hash)`
5. Future deployments use new implementation
6. **Existing tokens unchanged** (no forced migration)

### Data Migration

**No Automatic Migration**: Existing tokens remain on old WASM indefinitely

**Manual Migration Path** (if needed):
1. Deploy new token with factory
2. Snapshot old token balances
3. Whitelist all holders in new token
4. Mint equivalent balances in new token
5. Burn old tokens
6. Update frontend/integrations to new address

**Cost**: High coordination overhead, only for critical bugs

## Performance Characteristics

### Instruction Costs

| Operation | Approx Instructions | Notes |
|-----------|---------------------|-------|
| Token Transfer | ~500K | Includes TTL extension |
| Escrow Creation | ~800K | Includes token transfer_from |
| Escrow Fulfillment | ~1.2M | USDC + token transfers + fee calc |
| Factory Deployment | ~5-10M | Contract instantiation overhead |
| Whitelist Update | ~200K | Simple storage write |

### Storage Growth

| Entity | Storage/Unit | Growth Pattern |
|--------|--------------|----------------|
| Token Instance | ~2KB base | Fixed per deployment |
| Token Balance | ~100B | Grows with holder count |
| Whitelist Entry | ~80B | Grows with KYC approvals |
| Escrow Order | ~300B | Grows with marketplace activity |
| Asset Registry | ~200B/asset | Unbounded (consider pruning) |

### Scalability Limits

**Theoretical Limits**:
- **Tokens per Factory**: Unlimited (registry is paginated)
- **Holders per Token**: ~1M before pagination issues
- **Active Escrows**: ~100K concurrent orders per escrow contract

**Practical Limits** (testnet observed):
- **Assets Query**: Returns up to 100 per call (use pagination)
- **Deployer Assets**: No hard limit (small result set expected)
- **Escrow Lists**: Returns all escrows per user (consider pagination for high-volume traders)

## Deployment Topology

```
Testnet:
  Factory: CB7VZ...AJ5NP
      ├── USTB Token: CDMXS...MD3UJ
      ├── AUSD Token: CCGIT...QHJX3
      └── CRE Token: CANWJ...THQU7
  
  Escrow: CAEZQ...UFIIG
      ├── Accepts: Any factory-deployed token
      └── Payment: USDC (native Stellar asset)
```

## Next Steps

- [Asset Factory Reference](../contracts/asset-factory.md) - Detailed function docs
- [RWA Token Reference](../contracts/rwa-token.md) - Token interface specification
- [Marketplace Escrow Reference](../contracts/marketplace-escrow.md) - Escrow mechanics
- [Integration Guide](../guides/integration.md) - Build with AegisMint
