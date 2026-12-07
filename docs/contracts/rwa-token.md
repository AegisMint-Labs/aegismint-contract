# RWA Token Contract Reference

## Overview

The RWA Token contract implements a compliant, fractional representation of real-world assets on Stellar. It extends the standard token interface with institutional compliance features including whitelist enforcement, pausability, and admin-controlled minting/burning.

**Example Instance (Testnet)**: `CDMXSOPMD6Q4FI6ZQTPT3DRR363ZQXKT5Z5GZYIPI7D3LPTP5AQMD3UJ` (US Treasury T-Bill Token - USTB)

## Core Features

✅ **SEP-41 Compatible**: Standard Stellar token interface (transfer, approve, allowance)  
✅ **Whitelist Enforcement**: Only approved addresses can hold/transfer tokens  
✅ **Admin Controls**: Mint, burn, and whitelist management  
✅ **Pausability**: Emergency stop for transfers  
✅ **TTL Management**: Automatic storage lifetime extension  

## Public Functions

### Initialization

#### `initialize`

Deploy and configure a new RWA token instance.

**Signature**:
```rust
pub fn initialize(
    env: Env,
    admin: Address,
    name: String,
    symbol: String,
    decimals: u32,
    total_supply: i128
) -> Result<(), Error>
```

**Parameters**:
- `admin` - Token administrator (mint/burn/whitelist authority)
- `name` - Full token name (max 32 chars)
- `symbol` - Trading symbol (max 12 chars)
- `decimals` - Decimal precision (0-18, typically 6-7)
- `total_supply` - Initial supply in smallest unit

**Authorization**: None (one-time at deployment)

**Post-Conditions**:
- Admin is automatically whitelisted
- Total supply is credited to admin's balance
- Token state set to Active

**Example**:
```rust
token.initialize(
    &admin,
    &String::from_str(&env, "US Treasury 4-Week T-Bill"),
    &String::from_str(&env, "USTB"),
    &7,
    &100_000_000_0000000  // 100M tokens
);
```

---

### Token Information

#### `token_info`

Get immutable token metadata.

**Returns**:
```rust
struct TokenInfo {
    pub name: String,
    pub symbol: String,
    pub decimals: u32
}
```

**Example**:
```rust
let info = token.token_info();
assert_eq!(info.symbol, "USTB");
assert_eq!(info.decimals, 7);
```

---

#### `state`

Get current token state.

**Returns**:
```rust
enum TokenState {
    Active,
    Paused
}
```

---

#### `admin`

Get token administrator address.

**Returns**: Admin `Address`

---

### Balance Operations

#### `balance`

Query account token balance with automatic TTL extension.

**Signature**:
```rust
pub fn balance(env: Env, account: Address) -> i128
```

**Returns**: Balance in smallest unit (0 if account never held tokens)

**Side Effects**: Extends balance entry TTL to prevent expiration

**Example**:
```rust
let balance = token.balance(&user_address);
let display_balance = balance / 10_i128.pow(decimals);
```

---

### Compliance & Whitelist

#### `is_whitelisted`

Check if address is approved for token operations.

**Signature**:
```rust
pub fn is_whitelisted(env: Env, account: Address) -> bool
```

**Returns**: `true` if whitelisted

**Example**:
```rust
if !token.is_whitelisted(&recipient) {
    panic!("Recipient must complete KYC verification");
}
```

---

#### `add_to_whitelist`

Add address to whitelist (admin-only).

**Signature**:
```rust
pub fn add_to_whitelist(
    env: Env,
    admin: Address,
    account: Address
) -> Result<(), Error>
```

**Authorization**: Requires `admin.require_auth()`

**Errors**:
- `Error::Unauthorized` - Caller is not admin

**Events**: None (consider adding WhitelistUpdated event)

**Example**:
```rust
// KYC verification completed off-chain
token.add_to_whitelist(&admin, &verified_investor);
```

---

#### `remove_from_whitelist`

Remove address from whitelist (admin-only).

**Signature**:
```rust
pub fn remove_from_whitelist(
    env: Env,
    admin: Address,
    account: Address
) -> Result<(), Error>
```

**Authorization**: Requires `admin.require_auth()`

**Post-Conditions**:
- Address can no longer receive tokens
- Existing balance remains accessible (can transfer out)

**Example**:
```rust
// Investor failed compliance review
token.remove_from_whitelist(&admin, &flagged_account);
```

---

#### `set_whitelist`

Set whitelist status (internal/admin helper).

**Signature**:
```rust
pub fn set_whitelist(
    env: Env,
    account: Address,
    status: bool
) -> Result<(), Error>
```

**Authorization**: Requires stored admin auth

**Parameters**:
- `status` - `true` to whitelist, `false` to remove

---

### Transfer Operations

#### `transfer`

Transfer tokens between whitelisted addresses.

**Signature**:
```rust
pub fn transfer(
    env: Env,
    from: Address,
    to: Address,
    amount: i128
) -> Result<(), Error>
```

**Parameters**:
- `from` - Sender address (must authorize transaction)
- `to` - Recipient address (must be whitelisted)
- `amount` - Transfer amount in smallest unit

**Authorization**: Requires `from.require_auth()`

**Errors**:
- `Error::InsufficientBalance` - Sender balance < amount
- `Error::InvalidAmount` - Amount <= 0
- `Error::NotWhitelisted` - Sender or recipient not whitelisted
- `Error::Paused` - Token is paused

**Side Effects**:
- Extends TTL for both sender and recipient balances
- Deducts from sender, credits to recipient atomically

**Example**:
```rust
token.transfer(&seller, &buyer, &1_000_0000000);  // Transfer 1,000 tokens
```

---

#### `approve`

Authorize spender to transfer tokens on your behalf.

**Signature**:
```rust
pub fn approve(
    env: Env,
    owner: Address,
    spender: Address,
    amount: i128
) -> Result<(), Error>
```

**Parameters**:
- `owner` - Token holder granting approval
- `spender` - Address authorized to spend
- `amount` - Maximum allowance

**Authorization**: Requires `owner.require_auth()`

**Errors**:
- `Error::InvalidAmount` - Amount < 0

**Use Case**: Enable escrow contracts or DEX routers to transfer your tokens

**Example**:
```rust
// Approve marketplace escrow to transfer tokens
token.approve(&seller, &escrow_contract_address, &sale_amount);
```

---

#### `allowance`

Query approved spending limit.

**Signature**:
```rust
pub fn allowance(
    env: Env,
    owner: Address,
    spender: Address
) -> i128
```

**Returns**: Current allowance (0 if never approved)

---

#### `transfer_from`

Execute transfer using prior approval.

**Signature**:
```rust
pub fn transfer_from(
    env: Env,
    spender: Address,
    from: Address,
    to: Address,
    amount: i128
) -> Result<(), Error>
```

**Parameters**:
- `spender` - Address executing transfer (must have approval)
- `from` - Token owner
- `to` - Recipient (must be whitelisted)
- `amount` - Transfer amount

**Authorization**: Requires `spender.require_auth()`

**Errors**:
- `Error::InsufficientAllowance` - Spender allowance < amount
- `Error::InsufficientBalance` - Owner balance < amount
- `Error::NotWhitelisted` - Recipient not whitelisted
- `Error::Paused` - Token is paused

**Side Effects**:
- Deducts from owner balance
- Credits to recipient
- Reduces allowance by transferred amount
- Extends TTL for all involved accounts

**Example**:
```rust
// Escrow contract transferring tokens during settlement
token.transfer_from(&escrow_address, &seller, &buyer, &amount);
```

---

### Supply Management

#### `mint`

Create new tokens and credit to whitelisted address (admin-only).

**Signature**:
```rust
pub fn mint(
    env: Env,
    to: Address,
    amount: i128
) -> Result<(), Error>
```

**Parameters**:
- `to` - Recipient address (must be whitelisted)
- `amount` - Mint amount in smallest unit

**Authorization**: Requires stored admin auth

**Errors**:
- `Error::NotWhitelisted` - Recipient not whitelisted
- `Error::InvalidAmount` - Amount <= 0

**Use Cases**:
- Issue additional tokens backed by new asset acquisitions
- Distribute dividends or interest payments
- Rebalance supply after burn operations

**Example**:
```rust
// New real estate property acquired, mint proportional tokens
token.mint(&treasury_address, &50_000_0000000);
```

---

#### `burn`

Destroy tokens, reducing total supply (admin-only).

**Signature**:
```rust
pub fn burn(
    env: Env,
    from: Address,
    amount: i128
) -> Result<(), Error>
```

**Parameters**:
- `from` - Address whose tokens are burned
- `amount` - Burn amount

**Authorization**: Requires stored admin auth

**Errors**:
- `Error::InsufficientBalance` - Account balance < amount
- `Error::InvalidAmount` - Amount <= 0

**Use Cases**:
- Asset liquidation or redemption
- Supply correction after asset valuation decrease
- Remove compromised tokens from circulation

**Example**:
```rust
// Property sold, burn corresponding tokens
token.burn(&seller_address, &property_token_amount);
```

---

## Error Codes

```rust
pub enum Error {
    AlreadyInitialized = 1,
    NotInitialized = 2,
    Unauthorized = 3,
    InsufficientBalance = 4,
    InvalidAmount = 5,
    NotWhitelisted = 6,
    Paused = 7,
    InsufficientAllowance = 8,
}
```

## Storage Schema

```rust
pub enum DataKey {
    Admin,                              // Address
    TokenInfo,                          // TokenInfo struct
    State,                              // TokenState enum
    Balance(Address),                   // i128
    Whitelist(Address),                 // bool
    Allowance(AllowanceKey),            // i128
}

struct AllowanceKey {
    pub owner: Address,
    pub spender: Address,
}
```

## TTL Management

The token automatically extends storage TTL on operations:

| Operation | Extended Entries | TTL Duration |
|-----------|------------------|--------------|
| `balance()` | Balance(address) | 30 days |
| `transfer()` | Both balances | 30 days |
| `transfer_from()` | Both balances + allowance | 30 days |
| `set_whitelist()` | Whitelist(address) | 90 days |

## Compliance Patterns

### KYC Integration

```rust
// Off-chain KYC service verifies investor
let kyc_approved = verify_investor_kyc(&user_address);

if kyc_approved {
    token.add_to_whitelist(&admin, &user_address);
    
    // Now user can receive tokens
    token.transfer(&issuer, &user_address, &allocation);
}
```

### Jurisdiction Restrictions

```rust
// Whitelist enforcement ensures only pre-approved jurisdictions
// Add jurisdiction check to off-chain whitelist approval process

// Example: Only whitelist US-based accredited investors
if investor.jurisdiction == "US" && investor.accredited {
    token.add_to_whitelist(&admin, &investor.address);
}
```

### Transfer Lock Periods

```rust
// Implement via smart contract wrapper or off-chain enforcement
// Token contract has no built-in lock periods (add if needed)

// Example wrapper pattern:
if current_ledger_time() < investor.lock_until {
    panic!("Tokens locked until {}", investor.lock_until);
}
token.transfer(&investor, &recipient, &amount);
```

## Security Considerations

### Whitelist Centralization
Admin controls whitelist completely. Consider:
- Multi-sig admin for production deployments
- On-chain governance for whitelist decisions
- Time-locked whitelist removals

### Pausability
Admin can pause all transfers. Reserve for genuine emergencies:
- Smart contract vulnerabilities discovered
- Regulatory enforcement actions
- Network-wide security incidents

### Balance Precision
Use fixed-point arithmetic in frontend:
```typescript
const displayBalance = balance / (10 ** decimals);
const rawBalance = BigInt(displayAmount * (10 ** decimals));
```

## Integration Examples

See [Integration Guide](../guides/integration.md) for complete patterns including:
- Factory deployment + token initialization
- KYC-gated minting workflows
- Escrow-compatible transfers
