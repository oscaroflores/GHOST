# GHOST Protocol — Solana Programs (Anchor / Rust)

## Network

MVP: Solana Devnet
Mainnet: Solana Mainnet-Beta (post-hackathon, after legal review)

Program IDs are generated on first deploy. Store them in `.env.local` and in `src/lib/constants.ts`.

---

## Program 1 — CommitBond

### Account: BondEscrow

```rust
#[account]
pub struct BondEscrow {
    pub bond_id: [u8; 32],          // UUID as bytes — matches Supabase record
    pub party_a: Pubkey,            // wallet address
    pub party_b: Pubkey,
    pub amount_lamports: u64,       // bond amount (USDC lamports, 6 decimals)
    pub origination_fee_lamports: u64,
    pub status: BondStatus,
    pub event_timestamp: i64,       // Unix timestamp of the scheduled date
    pub venue_lat: i32,             // latitude * 1_000_000 (e.g. 18.466334 → 18466334)
    pub venue_lng: i32,             // longitude * 1_000_000
    pub party_a_presence_hash: [u8; 32],  // SHA-256(gps_hash + timestamp + wallet)
    pub party_b_presence_hash: [u8; 32],
    pub party_a_presence_time: i64,
    pub party_b_presence_time: i64,
    pub shield_party: ShieldParty,  // None | PartyA | PartyB
    pub created_at: i64,
    pub bump: u8,
}

#[derive(AnchorSerialize, AnchorDeserialize, Clone, PartialEq)]
pub enum BondStatus {
    Proposed,
    Active,
    PresencePending,
    SettledHonor,
    SettledGhostA,   // Party A ghosted
    SettledGhostB,   // Party B ghosted
    Cancelled,
}

#[derive(AnchorSerialize, AnchorDeserialize, Clone, PartialEq)]
pub enum ShieldParty {
    None,
    PartyA,
    PartyB,
}
```

### PDA Derivation

```rust
// BondEscrow PDA
let (escrow_pda, bump) = Pubkey::find_program_address(
    &[b"bond_escrow", bond_id.as_ref()],
    &program_id
);

// USDC token account held by the PDA (for actual USDC transfers)
let (vault_pda, vault_bump) = Pubkey::find_program_address(
    &[b"bond_vault", bond_id.as_ref()],
    &program_id
);
```

### Instructions

**initialize_bond**
```rust
pub fn initialize_bond(
    ctx: Context<InitializeBond>,
    bond_id: [u8; 32],
    amount_lamports: u64,
    event_timestamp: i64,
    venue_lat: i32,
    venue_lng: i32,
) -> Result<()>
```
- Called by Party A
- Creates BondEscrow PDA
- Transfers Party A's USDC to vault PDA
- Status → Proposed
- Emits: BondProposed event

**accept_bond**
```rust
pub fn accept_bond(ctx: Context<AcceptBond>, bond_id: [u8; 32]) -> Result<()>
```
- Called by Party B
- Validates caller is party_b on the escrow
- Validates status is Proposed
- Transfers Party B's USDC to vault PDA
- Status → Active
- Emits: BondAccepted event

**submit_presence**
```rust
pub fn submit_presence(
    ctx: Context<SubmitPresence>,
    bond_id: [u8; 32],
    presence_hash: [u8; 32],
    timestamp: i64,
) -> Result<()>
```
- Called by either party during the date window
- Validates: timestamp within (event_timestamp - 30min) to (event_timestamp + 45min)
- Validates: status is Active or PresencePending
- Stores presence_hash and timestamp for the calling party
- If both parties have submitted: status → PresencePending (oracle will settle)
- If first submission: status → PresencePending, wait for other party
- Emits: PresenceSubmitted event

**settle_honor**
```rust
pub fn settle_honor(ctx: Context<SettleHonor>, bond_id: [u8; 32]) -> Result<()>
```
- Called by oracle authority (a keypair the oracle cron job signs with)
- Validates: both presence hashes stored, status is PresencePending
- Validates: oracle authority signature
- Transfers (amount - fee) USDC back to each party
- Transfers (fee × 2) to protocol treasury
- Status → SettledHonor
- Calls record_honor on ReputationGraph for both parties (CPI)
- Emits: BondSettledHonor event

**settle_ghost**
```rust
pub fn settle_ghost(
    ctx: Context<SettleGhost>,
    bond_id: [u8; 32],
    ghost_party: GhostParty,
) -> Result<()>
```
- Called by oracle authority after timeout
- Validates: one or both presence hashes missing, timestamp past window + grace
- Transfers ghost party's bond to present party
- Transfers origination fees to protocol treasury
- Status → SettledGhostA or SettledGhostB
- Calls record_ghost on ReputationGraph for ghost party (CPI)
- Calls record_honor for present party (CPI)
- Emits: BondSettledGhost event (includes ghost_party identifier)

**cancel_mutual**
```rust
pub fn cancel_mutual(ctx: Context<CancelMutual>, bond_id: [u8; 32]) -> Result<()>
```
- Requires both party signatures (multi-sig via remaining_accounts)
- Validates: within 2-hour cancel window
- Returns full amounts to both parties (no fee)
- Status → Cancelled
- Emits: BondCancelled event

### Events (for webhook listener)

```rust
#[event]
pub struct BondProposed { pub bond_id: [u8; 32], pub party_a: Pubkey, pub party_b: Pubkey }

#[event]
pub struct BondAccepted { pub bond_id: [u8; 32] }

#[event]
pub struct PresenceSubmitted { pub bond_id: [u8; 32], pub party: Pubkey }

#[event]
pub struct BondSettledHonor { pub bond_id: [u8; 32] }

#[event]
pub struct BondSettledGhost { pub bond_id: [u8; 32], pub ghost_party: Pubkey, pub present_party: Pubkey }

#[event]
pub struct BondCancelled { pub bond_id: [u8; 32] }
```

---

## Program 2 — ReputationGraph

### Account: ReputationSBT

```rust
#[account]
pub struct ReputationSBT {
    pub wallet: Pubkey,
    pub honored_dates: u16,
    pub ghost_events: u16,
    pub reputation_score: u16,    // max(0, honored*10 - ghost*15)
    pub tier: u8,                 // 0=Apprentice 1=Trusted 2=Verified 3=Phantom
    pub last_updated: i64,
    pub bump: u8,
}
```

### PDA Derivation

```rust
let (sbt_pda, bump) = Pubkey::find_program_address(
    &[b"reputation_sbt", wallet.as_ref()],
    &program_id
);
```

### Instructions

**mint_sbt**
```rust
pub fn mint_sbt(ctx: Context<MintSbt>, wallet: Pubkey) -> Result<()>
```
- Creates ReputationSBT PDA for wallet
- Can be called by CommitBond program (CPI) or by the wallet owner
- Idempotent: if SBT already exists, returns Ok without error
- Initializes all fields to 0

**record_honor**
```rust
pub fn record_honor(ctx: Context<RecordHonor>, wallet: Pubkey) -> Result<()>
```
- Requires: caller is CommitBond program (authority check)
- honored_dates += 1
- Calls update_score() internally

**record_ghost**
```rust
pub fn record_ghost(ctx: Context<RecordGhost>, wallet: Pubkey) -> Result<()>
```
- Requires: caller is CommitBond program (authority check)
- ghost_events += 1
- Calls update_score() internally

**update_score** (internal, not a public instruction)
```rust
fn update_score(sbt: &mut ReputationSBT) {
    let raw = (sbt.honored_dates as i32 * 10) - (sbt.ghost_events as i32 * 15);
    sbt.reputation_score = raw.max(0) as u16;
    sbt.tier = match sbt.reputation_score {
        300.. => 3,
        150..=299 => 2,
        50..=149 => 1,
        _ => 0,
    };
    sbt.last_updated = Clock::get().unwrap().unix_timestamp;
}
```

### CPI Interface (for other programs to query)

```rust
// Any Solana program can read the SBT account data directly
// No CPI instruction needed — just read the account:

let sbt_account = ReputationSBT::try_from_account_info(sbt_info)?;
let score = sbt_account.reputation_score;
let tier = sbt_account.tier;
```

---

## What Is NOT Built On-Chain in MVP

These are explicitly deferred to mainnet. Do not attempt to build on-chain for the hackathon.

| Feature | MVP approach | On-chain eventually |
|---------|-------------|-------------------|
| Kamino yield integration | Display estimate only | CPI to Kamino lending program |
| ShieldPool program | Built on-chain (simplified) | Third Anchor program |
| PresenceOracle (Pyth Push) | Server-side GPS validation | Pyth Push oracle feed |
| Dynamic bond pricing | Server-side calculation | On-chain constraint in CommitBond |
| JitoSOL staking | Not implemented | CPI to JitoSOL stake program |
| DAO governance | Not implemented | SPL Governance |

---

## Anchor.toml Configuration

```toml
[features]
seeds = true
skip-lint = false

[programs.devnet]
commit_bond = "PROGRAM_ID_HERE_AFTER_FIRST_DEPLOY"
reputation_graph = "PROGRAM_ID_HERE_AFTER_FIRST_DEPLOY"

[registry]
url = "https://api.apr.dev"

[provider]
cluster = "devnet"
wallet = "~/.config/solana/id.json"

[scripts]
test = "yarn run ts-mocha -p ./tsconfig.json -t 1000000 tests/**/*.ts"
```

---

## Deployment Steps

```bash
# 1. Build programs
anchor build

# 2. Get program IDs
solana-keygen pubkey target/deploy/commit_bond-keypair.json
solana-keygen pubkey target/deploy/reputation_graph-keypair.json

# 3. Update Anchor.toml and declare_id! in lib.rs with the above IDs

# 4. Get devnet SOL
solana airdrop 2 --url devnet

# 5. Deploy
anchor deploy --provider.cluster devnet

# 6. Copy IDLs to frontend
cp target/idl/commit_bond.json ../src/lib/solana/idl/
cp target/idl/reputation_graph.json ../src/lib/solana/idl/

# 7. Initialize oracle authority keypair
solana-keygen new -o oracle-keypair.json
# Store oracle-keypair.json securely — this is the authority for settle_honor/settle_ghost
# Add public key to .env.local as ORACLE_AUTHORITY_PUBLIC_KEY
```

---

## Oracle Cron Job (Next.js API route)

The oracle is simulated in MVP as a Next.js cron job. In production this would be a dedicated off-chain oracle service.

```typescript
// src/app/api/oracle/cron/route.ts
// Called every 5 minutes by Vercel Cron

export async function POST(req: Request) {
  // Verify internal secret
  const authHeader = req.headers.get('authorization');
  if (authHeader !== `Bearer ${process.env.ORACLE_CRON_SECRET}`) {
    return new Response('Unauthorized', { status: 401 });
  }

  // Query Supabase for bonds in 'presence_pending' status
  // where event_timestamp + 45min has passed
  const expiredBonds = await supabase
    .from('bonds_mirror')
    .select('*')
    .eq('status', 'presence_pending')
    .lt('event_timestamp', new Date(Date.now() - 45 * 60 * 1000).toISOString());

  for (const bond of expiredBonds.data ?? []) {
    const bothPresent = bond.party_a_presence_submitted && bond.party_b_presence_submitted;
    
    if (bothPresent) {
      // In MVP: validate GPS hashes server-side (always passes in demo mode)
      // Build and submit settle_honor transaction
      await settleHonor(bond.on_chain_bond_id);
    } else {
      // Determine which party ghosted
      const ghostParty = !bond.party_a_presence_submitted ? 'party_a' : 'party_b';
      await settleGhost(bond.on_chain_bond_id, ghostParty);
    }
  }
}
```

Vercel Cron configuration (vercel.json):
```json
{
  "crons": [
    {
      "path": "/api/oracle/cron",
      "schedule": "*/5 * * * *"
    }
  ]
}
```
