# 👻 GHOST

> Dating app where games create matches, commitment bonds reduce ghosting, and on-chain reputation rewards people who actually show up.

Built for the **Dev3pack Global Hackathon** (May 8–10, 2026) — Solana × v0 × ElevenLabs.

---

## The Idea

Dating apps are broken. People match, chat, and ghost — no consequences.

GHOST fixes this with three layers:

1. **The Games** — Date Roulette, Risk Ladder, and Blackjack replace passive swiping with intentional play.
2. **The Ghost Bond** — Both users post a small USDC deposit before a date. Both show up → both refunded. One ghosts → ghoster's deposit goes to the person who showed up.
3. **The DeFi Engine** — Bonds earn yield in Kamino while escrowed. Origination fees + yield spread fund a Shield reserve that pays top-ups to people who get ghosted.

Long-term, the bond escrow is an open Solana primitive: **CommitBond**.

---

## How It Works

```
Date Roulette  →  Discovery Feed  →  Risk Ladder  →  Blackjack  →  Match
                                                                    ↓
                                                              Chat unlocks
                                                                    ↓
                                                              Date Planner
                                                                    ↓
                                                            Bond Proposal (USDC)
                                                                    ↓
                                                          Funds → Kamino (kUSDC)
                                                                    ↓
                                                            Date day arrives
                                                                    ↓
                                                         Proof of Presence (GPS + time)
                                                                    ↓
                                                              Oracle resolves
                                                                    ↓
                                                Both show: refund + SBT mint + reputation up
                                                One ghosts: transfer + Shield top-up + reputation down
```

---

## Tech Stack

| Layer | Stack |
|---|---|
| On-chain program | Anchor (Rust) on Solana |
| Stablecoin | USDC (devnet for MVP) |
| Yield | Kamino (kUSDC) |
| Oracle / resolver | Node.js + TypeScript backend |
| Frontend | Next.js + Solana Wallet Adapter |
| RPC | Helius |
| Reputation | Soulbound NFT (Metaplex) |

---

## Repo Structure

```
ghost/
├── programs/
│   └── ghost-bond/        # Anchor program (escrow, fees, resolution)
├── app/                   # Next.js frontend
├── backend/               # Oracle resolver + Date Planner logic
├── tests/                 # Anchor + integration tests
└── docs/
    └── SOURCE_OF_TRUTH.md # Product spec (binding)
```

---

## Quick Start

### Prerequisites

- Node.js ≥ 20
- Rust + Anchor CLI (`avm install latest`)
- Solana CLI (`solana --version` ≥ 1.18)
- A devnet wallet with airdropped SOL + USDC

### Install

```bash
git clone https://github.com/<your-org>/ghost.git
cd ghost
yarn install
anchor build
```

### Run locally

```bash
# Start local validator
solana-test-validator

# Deploy program
anchor deploy

# Run frontend
cd app && yarn dev

# Run resolver (separate terminal)
cd backend && yarn dev
```

### Test

```bash
anchor test
```

---

## Core On-Chain Instructions

| Instruction | Description |
|---|---|
| `create_bond` | Both users deposit USDC into a PDA escrow tied to `date_id`. Charges 0.50 USDC origination fee per user. |
| `cancel_bond` | Mutual cancel inside 2-hour window. Full refund, no penalty. |
| `resolve_bond` | Called by oracle authority. Refunds both, transfers to present party, or splits based on Proof of Presence. |
| `claim_shield` | Pays Shield top-up to ghosted user from reserve (capped at 10 USDC in MVP). |

---

## Bond Economics (MVP)

| User state | Bond required |
|---|---|
| New user | 10 USDC |
| 5+ honored dates | 7 USDC |
| 1+ ghost event | 15 USDC |
| 3+ ghost events | 25 USDC + Shield disabled |

- **Origination fee:** 0.50 USDC per user (1.00 USDC per bond)
- **Treasury rule:** ≥15% of reserve must remain instantly liquid in USDC
- **Shield subscription:** 12 USDC/month for 4 credits

---

## Reputation Tiers

| Tier | Honored dates | Perk |
|---|---|---|
| Ghost Apprentice | 0–5 | Default |
| Trusted Dater | 6–15 | Lower Shield cost |
| Verified Ghost | 16–30 | Priority in match pools |
| Phantom Elite | 31+ | First placement in Roulette |

Tiers cannot be bought. Reputation is earned through bonded, honored dates only.

---

## Glossary

- **Signal** — what we call a "Like"
- **Ghost Bond** — mutual USDC deposit before a date
- **Shield coverage** — commitment protection (don't call it insurance)
- **Proof of Presence** — GPS + time + wallet signature attendance verification
- **Bonded Date** — date with mutual deposit
- **CommitBond** — open protocol primitive (long-term vision)

---

## Roadmap

- [x] Core spec locked
- [ ] Anchor program: bond escrow + fee + resolve
- [ ] Kamino CPI integration (mocked first, live second)
- [ ] Backend oracle + Date Planner overlap algo
- [ ] Frontend: Roulette, Risk Ladder, Blackjack, chat, bond UI
- [ ] Proof of Presence: GPS + time-lock + wallet signature
- [ ] Shield reserve + payout logic
- [ ] Reputation SBT + tier upgrades
- [ ] Story Feed (anonymous, city-level)
- [ ] CommitBond as open primitive

---

## Team

Built by three students at the University of Puerto Rico, Mayagüez Campus, for Dev3pack Global Hackathon.

---

## License

MIT — see [LICENSE](./LICENSE)

---

*Risk disclosure: Yield comes from bond origination fees, Shield float earnings, and protocol yield spread. Principal is not guaranteed above the USDC level. In a catastrophic ghost wave, payouts may be prorated.*
