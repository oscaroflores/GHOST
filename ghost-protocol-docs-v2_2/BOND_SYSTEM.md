# GHOST Protocol — Bond System & Shield Pool

## The Bond — Core Principles

A Ghost Bond is a performance deposit. Not a bet. Not a fee. A mutual security deposit that costs nothing if both people show up and costs everything if one disappears.

**The bond is self-funding. The protocol does not pay for successful dates.**

When both parties honor the date, each gets their deposit back — exactly what they put in, plus accrued yield in mainnet (principal only in MVP). The protocol earns the origination fee and the yield spread. Users get their money back. Nobody is subsidizing successful dates from reserves.

---

## Bond Amounts — Dynamic by Reputation Tier

Bond amounts are not fixed. They scale with trust history.

| Reputation Tier | Bond Required | Rationale |
|----------------|--------------|-----------|
| No SBT (new user) | 10 USDC | No track record, baseline required |
| Apprentice (0-5 dates) | 10 USDC | Building history |
| Trusted (6-15 dates, clean) | 7 USDC | Track record = lower collateral needed |
| Verified (16-30 dates, clean) | 5 USDC | Established reliability |
| Phantom Elite (31+, clean) | 3 USDC | Maximum trust, minimum friction |
| Any tier + 1 ghost event | +5 USDC above tier base | One-time penalty |
| Any tier + 2 ghost events | +10 USDC above tier base | Escalating consequence |
| Any tier + 3+ ghost events | 25 USDC, no Shield available | Persistent bad actor surcharge |

**How bond amounts are determined in practice:**
The higher bond amount between the two parties is used for both. If Party A needs 7 USDC and Party B needs 15 USDC, both post 15 USDC. This is displayed clearly before either party confirms. The reasoning: the bond is a mutual commitment — asymmetric amounts would feel unfair.

**MVP hardcoding:** In MVP, bond amount tiers are computed server-side using the reputation mirror in Supabase. The on-chain program accepts any amount above a minimum (3 USDC). The server enforces the tier logic before generating the transaction.

---

## The Origination Fee

Every bond posted incurs a fee taken at settlement, not at posting.

- Fee: 0.5 USDC per person per bond (1 USDC total per date)
- Timing: deducted at settlement, not when posting
- Both-honor settlement: each person gets back (bond_amount - 0.5 USDC)
- Ghost settlement: present party gets back (ghost_bond_amount - 0.5 USDC) + top-up
- The ghoster's fee is still collected before liquidation

**Why deduct at settlement not posting:**
Collecting at posting creates a situation where a mutual cancel refund gets complicated. Collecting at settlement means cancels before the event window are fully clean — both people get 100% back, no deduction. This reduces the friction of "what if we both decide to reschedule."

---

## The Yield Mechanic (MVP simulation, mainnet reality)

**MVP behavior:**
Bond USDC sits in the CommitBond PDA as raw USDC. No yield is generated. The UI shows an estimated yield display ("Your bond has been held for 18 hours — on mainnet this would have earned approximately $0.004 in yield"). This is a hardcoded estimate based on 8% APY calculation. It is labeled clearly as an estimate.

**Mainnet behavior:**
On bond acceptance (both parties confirmed), the PDA keeps settlement authority over principal. Eligible idle USDC may be routed to Kamino after the protocol preserves the 25% liquid solvency floor across active Ghost Bond liabilities and Shield obligations. Raw USDC converts to kUSDC (Kamino's interest-bearing receipt token) only for the deployed portion. On settlement, the protocol pays from liquid reserves or redeems kUSDC to USDC + accrued interest. The interest goes to the protocol treasury. The principal goes back to users (minus origination fee).

**Liquidity stress behavior:**
If a valid settlement cannot be paid immediately because correlated resolutions exceed immediately liquid reserves, the bond enters `PENDING_LIQUIDITY`. This is not a failed resolution and does not reopen Proof of Presence. It preserves the resolved entitlement until liquidity is available.

**The yield math at scale:**
- 1,000 active bonds at any time × $20 average (10 USDC each) = $20,000 in active bond liabilities
- With a 25% liquid floor, up to $15,000 is eligible for Kamino deployment before provider-specific limits
- At 8% APY = $1,200/year from bond yield alone under maximum 75% deployment
- Average bond duration 48 hours = $15,000 × 0.08 / 365 × 2 = ~$6.58/day
- At 10,000 bonds: ~$65.80/day from bond yield → ~$24,000/year from yield alone

---

## Ghost Shield — The Protection Pool

### What It Is

Ghost Shield is an optional subscription that covers the gap between what the bond pays (the ghoster's deposit) and what feels like fair compensation (the deposit plus a top-up). The protocol funds the top-up from subscription revenue, not from its own operational capital.

### What It Is Not

- Not insurance (never use this word in UI, marketing, or legal docs)
- Not a guarantee of a specific payout amount (payouts are capped and prorated)
- Not a profit center (Shield is a user protection feature — margin is minimal)

### Subscription Structure

- Price: 12 USDC per month
- Credits issued: 4 Shield credits per cycle
- Credit cost equivalent: 3 USDC per date protected
- Top-up payout per ghost event: up to 10 USDC in MVP (up to 15 USDC in mainnet when reserve is mature)
- Total payout per ghost event: ghoster's bond (variable by tier) + top-up (up to 10 USDC MVP)

### Where the Subscription Money Goes

```
12 USDC subscription received
├── Eligible portion → deployed to Kamino only after 25% liquid floor is preserved
│   ├── Available for top-up payouts
│   └── Excess yield → protocol treasury
└── Protocol fee / treasury allocation per active policy
```

Unused credits at month end: user can redeem the USDC principal allocated to the credit plus any accrued yield from the eligible deployed portion. They are not losing money by over-subscribing.

### Solvency Model — How We Do Not Go Bankrupt

**The constraint:** The Shield pool can only pay top-ups that the subscription revenue supports. It never pays from operational reserves.

**The math:**
- Active subscribers: N
- Monthly revenue: N × 12 USDC
- Expected ghost rate: G (historical, starts at 20% as estimate)
- Expected top-up payments: N subscribers × 4 credits × G ghost rate × 10 USDC per event
- For N = 500 subscribers: 500 × 12 = 6,000 USDC revenue
- Expected payouts: 500 × 4 × 0.20 × 10 = 4,000 USDC
- Net margin: 2,000 USDC before Kamino yield

**The solvency check (hardcoded in on-chain program):**
```
// Always keep at least 25% of active bond liabilities and Shield obligations instantly liquid in USDC.
liquid_floor = total_active_liabilities * 0.25

if reserve_liquid < liquid_floor:
    prorate_topup()  // pay less than MAX_TOPUP
else
    pay up to MAX_TOPUP
```

**What this means in practice:** If the reserve is thin (liquidity floor would be violated), the top-up is reduced proportionally. If the bond payout is valid but temporarily delayed by aggregate liquidity stress, the bond moves to `PENDING_LIQUIDITY` rather than failing. Only the Shield top-up is variable. This is disclosed clearly to users: "Top-up amount may vary based on pool conditions."

### What We Do NOT Do

- We do not pay a reward for successful dates (this would bankrupt us)
- We do not promise a fixed top-up amount in the smart contract (it is always "up to X")
- We do not let the top-up draw from operational treasury (pool is self-contained)
- We do not allow Shield credits on bonds where the user has 3+ ghost events on record

---

## Payout Scenarios — Complete Decision Tree

```
Bond resolves →

Did both parties submit presence proofs?
├── YES, both within time window and proximity →
│   settle_honor()
│   ├── Both wallets receive: bond_amount - origination_fee
│   ├── record_honor() called on both SBTs
│   ├── Yield (mainnet only) added to treasury
│   └── Shield credits expire unused (user can redeem for principal)
│
├── ONE party submitted proof, one did not →
│   Wait for grace period (15 additional minutes)
│   ├── Missing party submits in grace period → treat as both honored
│   └── Still missing after grace →
│       settle_ghost(missing_party)
│       ├── Missing party's bond → present party wallet
│       ├── If present party has Shield credit applied →
│       │   ShieldPool.pay_topup() → up to 10 USDC additional (MVP)
│       ├── record_ghost() on missing party SBT
│       ├── record_honor() on present party SBT
│       └── Ghost event recorded in Supabase mirror
│
└── NEITHER party submitted proof →
    Both receive back bond_amount - origination_fee (no penalty)
    No SBT records updated (treated as mutual no-show)
    Shield credits expire unused (redeemable for principal)
```

---

## Cancel Policy

**Mutual cancel before event window opens (more than 30 min before scheduled date):**
Full refund to both. No fee. No SBT impact. The bond simply closes.

**Unilateral cancel before event window:**
Canceling party forfeits origination fee (0.5 USDC). Other party gets full refund. No ghost record — this is not a ghost event, it is a cancellation with notice.

**No-show during event window:**
Ghost resolution. Full ghost logic applies.

**The 2-hour mutual cancel window:**
Immediately after bond acceptance, there is a 2-hour window during which either party can propose a mutual cancel. If both confirm the cancel proposal within 1 hour of it being sent, full refund. This handles: "we texted and decided to reschedule" without penalty. After 2 hours from bond acceptance, this window closes.

---

## Bond Amount Display in UI

The UI must always show:

```
You are posting: X USDC
If both of you show up: you get back Y USDC
If they ghost you: you receive Z USDC + up to W USDC from the Shield pool (if active)
If you ghost them: you lose X USDC

[Your reputation tier badge] determines your bond amount.
```

Where:
- X = bond_amount (determined by higher tier between both parties)
- Y = bond_amount - origination_fee (0.50 USDC)
- Z = ghoster's bond_amount - origination_fee (may differ from yours)
- W = current Shield top-up amount (fetched from ShieldPool reserve check)

This display is mandatory. No bond can be confirmed without the user seeing all four numbers.
