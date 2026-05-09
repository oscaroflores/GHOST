# GHOST Protocol — Architecture

## The Core Division

Everything in GHOST lives in one of three places. This division is sacred. Do not move things between layers without a team decision.

```
SOLANA (source of truth for money and identity)
    ↕ RPC calls via @solana/web3.js
NEXT.JS API ROUTES (orchestration layer)
    ↕ Supabase client
SUPABASE (display state, user data, game state)
    ↕ Supabase Realtime
NEXT.JS FRONTEND (what users see)
```

---

## What Lives On Solana (Anchor Programs)

These are the things that involve real money, reputation identity, or verifiable commitment. If it needs to be trustless, it goes on-chain.

### Program 1 — CommitBond Program

**Account: BondEscrow PDA**
Derived from: `[bond_id_bytes, "escrow"]`
Holds: USDC and, for the eligible yield-deployed portion, kUSDC receipt tokens (Kamino)
Controlled by: the program, not either user

**Instructions:**
- `initialize_bond(amount, event_timestamp, venue_lat, venue_lng)` — called by Party A to propose
- `accept_bond()` — called by Party B to confirm and lock funds
- `submit_presence(gps_hash, timestamp, signature)` — called by both parties on date day
- `settle_honor()` — called by oracle after both presence proofs verified → returns funds
- `settle_ghost(ghosted_party)` — called by oracle after timeout → liquidates to present party or enters `PENDING_LIQUIDITY` during liquidity stress
- `cancel_mutual()` — both parties sign within 2-hour window → full refund

**What is stored on-chain:**
- Bond amount (u64, in lamports equivalent of USDC)
- Both wallet addresses
- Event timestamp (i64 Unix)
- Venue coordinates (stored as scaled integers: lat * 1e6, lng * 1e6)
- Bond status (enum: Proposed | Active | Presence_Pending | PENDING_LIQUIDITY | Settled_Honor | Settled_Ghost | Cancelled)
- Presence proof hashes for both parties

**What is NOT stored on-chain:**
- Names, photos, any personal data
- Chat messages
- Game results
- Which app they met through

---

### Program 2 — ReputationGraph Program

**Account: ReputationSBT PDA**
Derived from: `[wallet_address, "reputation"]`
One per wallet. Non-transferable (Soulbound).

**Fields:**
- honored_dates: u16
- ghost_events: u16
- reputation_score: u16 (computed: honored * 10 - ghost * 15, floor 0)
- tier: u8 (0=Apprentice, 1=Trusted, 2=Verified, 3=Phantom)
- last_updated: i64

**Instructions:**
- `mint_sbt(wallet)` — called by CommitBond program on first bond, creates the SBT
- `record_honor(wallet)` — called by CommitBond settle_honor instruction
- `record_ghost(wallet)` — called by CommitBond settle_ghost instruction
- `update_tier()` — called after any record instruction, recomputes tier

**Public CPI:**
Any Solana program can call `get_reputation_score(wallet)` as a Cross-Program Invocation. Returns (score: u16, tier: u8, honored: u16, ghost_events: u16). This is what makes reputation composable.

---

### Program 3 — ShieldPool Program (simplified for MVP)

**Account: ProtectionReserve PDA**
Holds: USDC in reserve for Shield top-up payouts

**Instructions:**
- `deposit_subscription(amount, user_wallet, credits)` — user pays 12 USDC, receives 4 credits
- `apply_shield(bond_id, user_wallet)` — user applies a credit to an active bond
- `pay_topup(bond_id, recipient_wallet)` — called by CommitBond settle_ghost → transfers top-up from reserve
- `redeem_unused_credit(user_wallet)` — user redeems unused credits at month end

**Solvency constraint (hardcoded in program):**
Before every Shield top-up payout and yield allocation, the program enforces a liquidity floor:
```
liquid_floor = total_active_liabilities * 0.25
if reserve_liquid < liquid_floor:
    prorate_topup()
```
In MVP, top-ups are capped at MAX_TOPUP_AMOUNT = 10 USDC.

If the liquidity floor would be violated, the top-up amount is prorated. If a valid bond liquidation cannot be paid immediately because aggregate correlated resolutions exceed liquid reserves, the bond moves to `PENDING_LIQUIDITY`; attendance adjudication does not reopen.

---

## DeFi Engine Circuit Breaker

The DeFi Engine preserves a 25% liquid solvency floor across active Ghost Bond liabilities and Shield obligations. This floor exists for correlated resolution risk: individual 10-25 USDC bonds are not expected to be the primary withdrawal failure mode, but a natural disaster, transit shutdown, public-health incident, venue cancellation, or platform-wide event can create many valid resolutions at once.

**Circuit breaker rules:**
- New yield allocations pause when liquid reserves are below the 25% floor.
- New Ghost Bond creation may continue only if it does not reduce liquid reserve coverage below the floor.
- Valid settlements that cannot be paid immediately enter `PENDING_LIQUIDITY`.
- Pending settlements are processed deterministically when sufficient liquid reserves return.

Kamino is the MVP primary yield provider. v2 may add a secondary provider such as MarginFi, Save, Jupiter Lend, or Drift only after security and operational monitoring review.

---

## What Lives In Supabase (Off-Chain)

These are things that need fast queries, user privacy, complex filtering, or do not require trustless verification.

### User Data
- Profiles (photos, bio, preferences) — never goes on-chain
- Auth sessions — Supabase Auth + Privy wallet connection
- Location (neighborhood-level only — precise GPS never stored)
- Notification preferences

### Game State
- All discovery game sessions (roulette pools, risk ladder plays, blackjack results)
- All connection game sessions (this or that, two truths, date planner)
- Behavioral archetype computation (running average of ladder plays)
- 12-hour cycle management

### Match State
- Signals sent and received
- Match records (when both signal)
- Chat messages (E2E encrypted via Supabase Vault)
- Date Planner results and venue suggestions

### Bond Mirror
- A mirror of on-chain bond state for fast UI queries
- Updated by a webhook listener on Solana program events
- Never used as financial source of truth — only for display
- Schema: `bond_id, party_a, party_b, status, amount, event_timestamp, venue_name, created_at, resolved_at`

### Reputation Mirror  
- Mirrors on-chain SBT data for display purposes
- Same update mechanism as bond mirror
- Used for: feed filtering, archetype display, tier badges

---

## Data Flow — Bond Creation

```
1. User taps "Post Bond" in chat (or from Date Planner)
2. Next.js API route: POST /api/bonds/propose
   - Validates both users have wallet connected
   - Fetches bond parameters from Supabase (venue, timestamp from Date Planner)
   - Returns unsigned transaction
3. Frontend: Privy wallet signs transaction
4. Frontend: Submits signed transaction to Solana devnet
5. Solana: CommitBond program executes initialize_bond
   - Creates BondEscrow PDA
   - Does NOT move funds yet (only Party A proposed)
6. Solana event → Webhook → Supabase bond_mirror updated (status: Proposed)
7. Supabase Realtime → Party B's frontend notified
8. Party B taps "Accept Bond"
9. Same flow for Party B — accept_bond instruction
10. Solana: Both deposits locked in PDA; eligible idle capital may convert to kUSDC via Kamino CPI in mainnet after the 25% liquid floor is preserved, simulated in devnet
11. Bond status: Active
```

---

## Data Flow — Date Resolution (Honor)

```
1. Date window opens (event_timestamp - 30 min)
2. Both users' apps prompt "Check in now"
3. App collects: GPS coordinates (client-side), current timestamp
4. App hashes GPS + timestamp + wallet address together
5. Next.js API: POST /api/bonds/presence
   - Validates timestamp is within window
   - Validates GPS hash format
   - Returns unsigned submit_presence transaction
6. User signs and submits
7. Solana: presence proof stored on BondEscrow PDA
8. After both proofs received, oracle check runs (simulated in MVP as API cron job)
9. If both proofs valid and within 100m of venue: settle_honor called
10. Funds return to both wallets + yield (mainnet) or principal only (devnet), or enter `PENDING_LIQUIDITY` if aggregate liquidity stress prevents immediate payout
11. record_honor called on both ReputationSBT accounts
12. SBT data updated on-chain
13. Webhook → Supabase mirrors updated
14. Supabase Realtime → both frontends show success state
15. Optional: story post prompt appears
```

---

## What Is Simulated in MVP (Devnet)

| Feature | Mainnet behavior | MVP simulation |
|---------|-----------------|---------------|
| Kamino yield | kUSDC receipt, real APY | Bond holds raw USDC, yield display is hardcoded estimate |
| GPS oracle | Pyth Push oracle feed | API route validates GPS hash server-side, no real oracle |
| Shield top-up | On-chain ShieldPool program | On-chain ShieldPool program (simplified) |
| Venue verification | On-chain venue registry | Hardcoded venue table in Supabase |
| Proximity check | On-chain program math | Server-side haversine formula in API route |
| JitoSOL staking | Real liquid staking | Not implemented in MVP |
| Dynamic bond amount | On-chain reputation check | Supabase query, server-side calculation |

---

## Solana Program Dependencies

```toml
[dependencies]
anchor-lang = "0.29.0"
anchor-spl = "0.29.0"
solana-program = "1.18.0"

# Mainnet integrations (stubbed in devnet)
# kamino-lending = { git = "https://github.com/Kamino-Finance/klend-sdk" }
# jito-sdk = "0.1.0"
```

---

## Next.js API Routes That Talk to Solana

```
/api/bonds/propose      POST  — create unsigned initialize_bond transaction
/api/bonds/accept       POST  — create unsigned accept_bond transaction
/api/bonds/presence     POST  — create unsigned submit_presence transaction
/api/bonds/cancel       POST  — create unsigned cancel_mutual transaction
/api/reputation/score   GET   — fetch SBT data for a wallet (queries mirror first, falls back to RPC)
/api/shield/subscribe   POST  — create unsigned deposit_subscription transaction
/api/shield/apply       POST  — create unsigned apply_shield transaction
/api/shield/redeem      POST  — create unsigned redeem_unused_credit transaction
/api/oracle/cron        POST  — internal cron job, checks presence proofs, triggers settlement
```

All routes that return unsigned transactions follow the same pattern:
1. Validate inputs server-side
2. Build the transaction using @solana/web3.js + Anchor IDL
3. Return base64-encoded transaction
4. Client decodes, wallet signs, client submits

The server never holds private keys.

---

## Security Boundaries

**Never expose on-chain:**
- Profile photos or any PII
- Chat content
- Exact GPS coordinates (hash only)
- Wallet balances beyond what is needed for the bond

**Never trust the client for:**
- Crash probability in Risk Ladder
- Card dealing in Blackjack
- Timestamp validation for presence
- Bond amount calculation

**Never let the frontend:**
- Submit bond transactions without API route validation first
- Access another user's chat without Supabase Row Level Security check
- See another user's wallet address unless they are in an active bond together
