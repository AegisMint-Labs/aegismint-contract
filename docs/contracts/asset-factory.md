# Asset Factory Contract Reference

## Overview

The Asset Factory contract manages the deployment and registry of RWA token instances. It enforces cryptographic WASM hash verification to ensure only approved token implementations can be deployed, and maintains an on-chain registry of all created assets.

**Contract ID (Testnet)**: `CB7VZCJWUBZZFAFYZYSPATZEOFUZKP2PJ2DNRA6KVC5HYN3FFY5AJ5NP`

## Core Concepts

### Deterministic Deployment
The factory uses Stellar's deterministic contract instantiation, combining:
- Deployer address
- Salt (32-byte unique identifier)
- WASM hash

This ensures the same parameters always produce the same contract address, enabling verifiable deployments.

### WASM Hash Verification
Only token contracts matching the approved WASM hash can be deployed. This prevents:
- Malicious contract deployment under factory registry
- Unauthorized token implementations claiming factory legitimacy
- Supply chain attacks through compromised builds

## Public Functions

### `initialize`

Initialize the factory contract with admin and approved token WASM hash.

**Signature**:
```rust
pub fn initialize(
    env: Env,
    admin: Address,
    approved_wasm_hash: BytesN<32>
) -> Result<(), Error>
```

**Parameters**:
- `admin` - Administrator address with upgrade/pause authority
- `approved_wasm_hash` - SHA-256 hash of approved RWA token WASM binary

**Authorization**: None required (called once at deployment)

**Errors**:
- `Error::AlreadyInitialized` - Factory already initialized

**Events**: None

**Example**:
```rust
let factory = AssetFactoryContractClient::new(&env, &factory_id);
factory.initialize(
    &admin_address,
    &BytesN::from_array(&env, &token_wasm_hash)
);
```

---

### `deploy_rwa_token`

Deploy a new RWA token instance through the factory.

**Signature**:
```rust
pub fn deploy_rwa_token(
    env: Env,
    deployer: Address,
    salt: BytesN<32>,
    token_admin: Address,
    name: String,
    symbol: String,
    decimals: u32,
    total_supply: i128
) -> Result<Address, Error>
```

**Parameters**:
- `deployer` - Address initiating deployment (pays deployment cost)
- `salt` - Unique 32-byte salt for deterministic address generation
- `token_admin` - Administrator of the deployed token (can mint/burn/whitelist)
- `name` - Token name (e.g., "US Treasury 4-Week T-Bill Token")
- `symbol` - Token symbol (e.g., "USTB")
- `decimals` - Decimal precision (typically 6-7 for fractional assets)
- `total_supply` - Initial token supply (in smallest unit, e.g., 1000000 = 1.0 with 6 decimals)

**Authorization**: Requires `deployer.require_auth()`

**Returns**: Contract address of deployed RWA token

**Errors**:
- `Error::NotInitialized` - Factory not initialized
- `Error::InvalidDecimals` - Decimals > 18
- `Error::InvalidSupply` - Total supply < 0 or > i128::MAX / 10^decimals

**Events**: None (deployment emits Stellar core events)

**Storage Impact**:
- Increments global asset counter
- Stores AssetInfo in registry
- Adds asset to deployer's index

**Example**:
```rust
let token_address = factory.deploy_rwa_token(
    &deployer,
    &salt,
    &token_admin,
    &String::from_str(&env, "Commercial Real Estate Fund"),
    &String::from_str(&env, "CRE"),
    &7,
    &10_000_000_0000000  // 10M tokens with 7 decimals
);
```

---

### `update_wasm_hash` / `update_approved_wasm_hash`

Update the approved RWA token WASM hash (admin-only).

**Signature**:
```rust
pub fn update_wasm_hash(
    env: Env,
    admin: Address,
    new_wasm_hash: BytesN<32>
) -> Result<(), Error>

pub fn update_approved_wasm_hash(
    env: Env,
    new_wasm_hash: BytesN<32>
) -> Result<(), Error>
```

**Parameters**:
- `admin` - Current factory administrator
- `new_wasm_hash` - New approved token WASM hash

**Authorization**: 
- `update_wasm_hash`: Requires `admin.require_auth()`
- `update_approved_wasm_hash`: Requires stored admin auth

**Errors**:
- `Error::NotInitialized` - Factory not initialized
- `Error::Unauthorized` - Caller is not admin

**Use Case**: Upgrade to new token contract version while maintaining factory registry

**Example**:
```rust
let new_hash = BytesN::from_array(&env, &updated_wasm_hash);
factory.update_wasm_hash(&admin, &new_hash);
```

---

### `get_asset`

Retrieve asset information by sequential asset ID.

**Signature**:
```rust
pub fn get_asset(env: Env, asset_id: u64) -> Result<AssetInfo, Error>
```

**Parameters**:
- `asset_id` - Sequential ID assigned at deployment (starts at 0)

**Returns**:
```rust
struct AssetInfo {
    pub asset_id: u64,
    pub contract_address: Address,
    pub deployer: Address,
    pub deployed_at: u64,  // Ledger timestamp
    pub name: String,
    pub symbol: String
}
```

**Errors**:
- `Error::AssetNotFound` - Invalid asset ID

**Example**:
```rust
let asset = factory.get_asset(&0);
log!(&env, "First asset: {} ({})", asset.name, asset.symbol);
```

---

### `get_asset_by_address`

Retrieve asset information by contract address.

**Signature**:
```rust
pub fn get_asset_by_address(
    env: Env,
    contract_address: Address
) -> Result<AssetInfo, Error>
```

**Parameters**:
- `contract_address` - Deployed RWA token contract address

**Returns**: `AssetInfo` struct

**Errors**:
- `Error::AssetNotFound` - Address not found in factory registry

**Example**:
```rust
let asset = factory.get_asset_by_address(&token_address);
assert_eq!(asset.symbol, "USTB");
```

---

### `get_assets`

Retrieve paginated list of all assets.

**Signature**:
```rust
pub fn get_assets(
    env: Env,
    start: u64,
    limit: u64
) -> Vec<AssetInfo>
```

**Parameters**:
- `start` - Starting asset ID (inclusive)
- `limit` - Maximum number of results to return

**Returns**: Vector of `AssetInfo` (may be shorter than limit if fewer assets exist)

**Example**:
```rust
// Get first 10 assets
let assets = factory.get_assets(&0, &10);

// Pagination pattern
let page_size = 50;
let mut page = 0;
loop {
    let assets = factory.get_assets(&(page * page_size), &page_size);
    if assets.is_empty() { break; }
    // Process assets...
    page += 1;
}
```

---

### `get_assets_by_deployer`

Retrieve all assets deployed by a specific address.

**Signature**:
```rust
pub fn get_assets_by_deployer(
    env: Env,
    deployer: Address
) -> Vec<AssetInfo>
```

**Parameters**:
- `deployer` - Address to query

**Returns**: Vector of all assets deployed by this address

**Example**:
```rust
let my_assets = factory.get_assets_by_deployer(&deployer_address);
log!(&env, "I have deployed {} assets", my_assets.len());
```

---

### `asset_count`

Get total number of deployed assets.

**Signature**:
```rust
pub fn asset_count(env: Env) -> u64
```

**Returns**: Total asset count

**Example**:
```rust
let total = factory.asset_count();
```

---

### `is_factory_deployed`

Check if a contract address was deployed through this factory.

**Signature**:
```rust
pub fn is_factory_deployed(
    env: Env,
    contract_address: Address
) -> bool
```

**Parameters**:
- `contract_address` - Address to verify

**Returns**: `true` if address exists in factory registry

**Example**:
```rust
if factory.is_factory_deployed(&token_address) {
    log!(&env, "This token is factory-verified");
}
```

---

### `admin`

Get current factory administrator address.

**Signature**:
```rust
pub fn admin(env: Env) -> Result<Address, Error>
```

**Returns**: Admin address

**Errors**:
- `Error::NotInitialized` - Factory not initialized

---

### `approved_wasm_hash`

Get currently approved RWA token WASM hash.

**Signature**:
```rust
pub fn approved_wasm_hash(env: Env) -> Result<BytesN<32>, Error>
```

**Returns**: 32-byte WASM hash

**Errors**:
- `Error::NotInitialized` - Factory not initialized

---

### `token_registry`

Get list of all deployed token addresses (legacy, prefer `get_assets`).

**Signature**:
```rust
pub fn token_registry(env: Env) -> Vec<Address>
```

**Returns**: Vector of all token contract addresses

---

## Error Codes

```rust
pub enum Error {
    AlreadyInitialized = 1,
    NotInitialized = 2,
    Unauthorized = 3,
    InvalidDecimals = 4,
    InvalidSupply = 5,
    AssetNotFound = 6,
}
```

## Storage Keys

```rust
pub enum DataKey {
    Admin,                      // Address
    ApprovedWasmHash,          // BytesN<32>
    AssetCounter,              // u64
    Asset(u64),                // AssetInfo
    AssetAddress(Address),     // u64 (asset ID)
    DeployerAssets(Address),   // Vec<u64>
    TokenRegistry,             // Vec<Address> (legacy)
}
```

## Gas & Resource Considerations

- **Deployment Cost**: ~5-10M instructions (varies by network)
- **Registry Growth**: Each deployment adds ~300 bytes to storage
- **Pagination**: Query up to 100 assets per call to stay within instruction limits

## Security Considerations

### WASM Hash Trust
The approved WASM hash is the security foundation. Verify hash matches official releases:
```bash
stellar contract install --wasm rwa_token.wasm --network testnet
# Compare output hash to factory's approved_wasm_hash
```

### Admin Key Management
Factory admin can:
- Update approved WASM hash (effectively upgrade token implementation)
- Future: Add pause/unpause functionality

Secure admin keys with hardware wallets or multisig in production.

### Registry Reliability
Asset registry is append-only. Factory cannot remove or modify historical deployments, ensuring immutable audit trail.

## Integration Examples

See [Integration Guide](../guides/integration.md) for complete factory usage patterns.
